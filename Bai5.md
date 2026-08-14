# Bài 5: Kiến trúc & Code — Thiết kế Loosely Coupled

## Bối cảnh

Hệ thống CSKH của R-Logistics cần gọi LLM phân tích ý kiến khách hàng. Yêu cầu: đổi mô hình AI (Ollama local / OpenAI cloud) **mà không sửa code Service logic nghiệp vụ**.

---

## 1. Mã nguồn lớp `FeedbackAnalysisService`

```java
package com.rlogistics.csks.service;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.stereotype.Service;

@Service
public class FeedbackAnalysisService {

    private final ChatModel chatModel;

    public FeedbackAnalysisService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public String analyzeFeedback(String feedbackText) {
        String prompt = """
                Bạn là chuyên viên phân tích CSKH.
                Hãy phân tích ý kiến khách hàng sau đây, chỉ rõ:
                - Mức độ hài lòng (tích cực / trung lập / tiêu cực)
                - Các vấn đề chính được khách hàng nêu ra
                - Gợi ý hành động xử lý

                Ý kiến khách hàng:
                %s
                """.formatted(feedbackText);

        ChatResponse response = chatModel.call(new Prompt(prompt));
        return response.getResult().getOutput().getText();
    }
}
```

**Giải thích mã:**
- Dùng **constructor injection** (tốt hơn `@Autowired` field — dễ test, rõ ràng dependency).
- `ChatModel` là interface SPI của Spring AI — đại diện cho "khả năng gọi một model chat" bất kỳ.
- `analyzeFeedback` chỉ phụ thuộc vào hợp đồng `ChatModel.call(Prompt)` → trả về `ChatResponse` → lấy text kết quả. Service **không hề biết** model đang chạy là Ollama hay OpenAI.

---

## 2. Vì sao inject `ChatModel` thể hiện đúng tư duy Loosely Coupled?

### Lập trình hướng giao diện (Programming to Interface)

- `ChatModel` là **interface (hợp đồng)**, còn `OllamaChatModel` và `OpenAiChatModel` là **hai implementation** của cùng một hợp đồng, được Spring AI cung cấp.
- Service phụ thuộc vào **abstraction** (`ChatModel`) thay vì **concrete class** (`OllamaChatModel` / `OpenAiChatModel`) → đây chính là nguyên tắc **Dependency Inversion (DIP)** trong SOLID.

### Lợi ích cụ thể cho hệ thống CSKH

1. **Đổi model không sửa code nghiệp vụ:** thay đổi mô hình AI chỉ là thay đổi **cấu hình** (đổi active profile, đổi properties) hoặc đăng ký bean khác — `FeedbackAnalysisService` không đổi một dòng nào.
2. **Giảm ràng buộc (coupling):** Service không import class của vendor cụ thể → không bị "dính" vào API riêng của Ollama hay OpenAI → dễ nâng cấp, dễ di chuyển.
3. **Dễ kiểm thử:** có thể inject `MockChatModel` (Spring AI cung cấp sẵn) hoặc mock tùy biến trong unit test, không cần chạy thật Ollama/OpenAI.
4. **Dễ mở rộng:** thêm nhà cung cấp mới (Anthropic, Gemini...) chỉ cần một implementation mới của `ChatModel`, hệ thống cũ không đổi.

> Tư duy: **"Depend upon abstractions, not concretions"** — Service chỉ cần biết "gọi model chat" chứ không cần biết "model chat đó là gì".

---

## 3. Giải quyết xung đột bean khi nạp cả 2 starter

Khi cả `spring-ai-starter-model-ollama` và `spring-ai-starter-model-openai` cùng trên classpath, Spring có thể tạo ra **2 bean `ChatModel`** (`OllamaChatModel` + `OpenAiChatModel`). Lúc inject `ChatModel` sẽ gặp lỗi:

```
NoUniqueBeanDefinitionException: expected single matching bean but found 2
```

### Cách 1 — Dùng `@Profile` (khuyến nghị)

Khai báo bean tường minh theo profile — **chỉ đúng 1 bean tồn tại trong context tại một thời điểm**:

```java
package com.rlogistics.csks.config;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.model.ollama.OllamaChatModel;
import org.springframework.ai.model.ollama.OllamaApi;
import org.springframework.ai.model.ollama.OllamaChatOptions;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.openai.OpenAiApi;
import org.springframework.ai.openai.OpenAiChatOptions;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Profile;

@Configuration
public class ChatModelConfig {

    @Bean
    @Profile("local")
    public ChatModel ollamaChatModel(OllamaApi api, OllamaChatOptions options) {
        return new OllamaChatModel(api, options);
    }

    @Bean
    @Profile("cloud")
    public ChatModel openAiChatModel(OpenAiApi api, OpenAiChatOptions options) {
        return new OpenAiChatModel(api, options);
    }
}
```

- Ở profile `local` → chỉ bean `ollamaChatModel` được tạo.
- Ở profile `cloud` → chỉ bean `openAiChatModel` được tạo.
- Không bao giờ có 2 bean cùng lúc → **inject `ChatModel` luôn rõ ràng, không cần `@Qualifier`**.

### Cách 2 — Dùng `@Primary`

Nếu vẫn muốn 2 bean tồn tại song song, đánh dấu 1 bean là **ưu tiên mặc định**:

```java
@Bean
@Primary
@Profile("cloud")
public ChatModel openAiChatModel(OpenAiApi api, OpenAiChatOptions options) {
    return new OpenAiChatModel(api, options);
}
```

Spring khi inject `ChatModel` sẽ tự chọn bean có `@Primary`. (Bean thứ hai vẫn có thể truy cập qua `@Qualifier("ollamaChatModel")` nếu cần.)

### Cách 3 — Tắt autoconfiguration không cần thiết (tùy chọn)

Với profile setup (Cách 1), có thể chủ động tắt autoconfig để tránh tạo bean thừa:

```properties
# application-local.properties — tắt autoconfig OpenAI
spring.ai.model.chat=ollama
```

hoặc loại trừ class:

```java
@SpringBootApplication(exclude = {
    org.springframework.ai.openai.OpenAiChatAutoConfiguration.class
})
public class CsksApplication { }
```

> **Lưu ý quan trọng:** với cấu hình profile chuẩn ở Bài 4 (mỗi profile chỉ có property của 1 nhà cung cấp), autoconfiguration thường chỉ tạo đúng 1 bean. Tuy nhiên, khai báo tường minh bằng `@Profile` (Cách 1) là cách an toàn nhất và thể hiện đúng intent — luôn luôn khuyến nghị để tránh `NoUniqueBeanDefinitionException`.

---

## 4. Kết luận

- `FeedbackAnalysisService` inject **interface `ChatModel`** → Loosely Coupled: Service chỉ phụ thuộc hợp đồng, đổi Ollama ↔ OpenRouter chỉ là đổi cấu hình/profile, **không đổi code nghiệp vụ**.
- Xung đột 2 bean `ChatModel` được giải quyết bằng `@Profile` (tạo đúng 1 bean theo môi trường) hoặc `@Primary` (chỉ định bean mặc định) — kết hợp với profile-specific properties ở Bài 4 tạo thành hệ thống hybrid AI hoàn chỉnh.