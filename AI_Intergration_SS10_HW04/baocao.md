## 1. Cơ chế tính toán chi phí và giám sát độ trễ

### Cơ chế tự động đếm token (Token Tracking)

- **Thu thập dữ liệu:** Khi ứng dụng Spring AI gọi LLM, phản hồi trả về từ API chứa đối tượng `Usage` (bao gồm `promptTokens`, `generationTokens`, `totalTokens`).
- **Truyền tải:** Langfuse SDK tự động bắt lấy thông tin này và đính kèm vào các observation dạng `GENERATION` trong mỗi Trace.

### Thiết lập bảng giá tùy chỉnh (Custom Model Prices)

1. Truy cập mục **Settings** -> **Models** trên Langfuse Dashboard.
2. Chọn **Add Model Definition**.
3. Điền các thông số:
   - **Model Name:** Tên mô hình (ví dụ: `gemini-2.5-flash` hoặc `deepseek-v3`).
   - **Match Pattern:** Chuỗi ký tự để hệ thống nhận diện mô hình từ API.
   - **Unit Prices:** Bảng giá trên mỗi 1,000,000 tokens (Input Price, Output Price).
4. Hệ thống tự động nhân số lượng token nhận được từ ứng dụng với bảng giá đã cài đặt để tính ra chi phí giao dịch.

---

## 2. Hướng dẫn phân tích biểu đồ Latency xác định Bottleneck RAG

1. Mở chi tiết một **Trace** của truy vấn RAG trên giao diện Langfuse.
2. Quan sát thanh thời gian (Timeline View) chứa các **Span** và **Generation**:
   - **Bước Retrieval (Tìm kiếm Vector):** Xem thời gian thực thi của Span gọi sang Vector Database (ví dụ: PgVector, Pinecone). Nếu thanh thời gian này kéo dài chiếm phần lớn tổng thời gian, nghẽn mạng hoặc truy vấn cơ sở dữ liệu là nguyên nhân gây chậm.
   - **Bước Generation (Sinh văn bản):** Xem thời gian của Generation gọi sang LLM. Nếu thanh thời gian này chiếm thời gian chủ yếu, tốc độ xử lý của mô hình ngôn ngữ hoặc độ dài văn bản tạo ra là nguyên nhân gây chậm.

---

## 3. Mã nguồn Java gửi Token Usage thủ công

```java
package com.rikkei.crm.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Generation;
import io.langfuse.client.model.Trace;
import io.langfuse.client.model.Usage;
import org.springframework.stereotype.Service;

@Service
public class CustomModelTraceService {

    private final LangfuseClient langfuseClient;

    public CustomModelTraceService(LangfuseClient langfuseClient) {
        this.langfuseClient = langfuseClient;
    }

    public void logCustomModelExecution(String promptText, String responseText, int inputTokens, int outputTokens) {
        // 1. Khởi tạo Trace cho luồng xử lý
        Trace trace = langfuseClient.trace(new Trace().name("custom-llm-execution"));

        // 2. Tạo đối tượng đếm token thủ công
        Usage usage = new Usage();
        usage.setInput(inputTokens);
        usage.setOutput(outputTokens);
        usage.setTotal(inputTokens + outputTokens);

        // 3. Gửi thông tin Generation chứa token usage sang Langfuse
        trace.generation(new Generation()
                .name("custom-model-generation")
                .model("custom-deepseek-v3")
                .input(promptText)
                .output(responseText)
                .usage(usage));
    }
}
```
