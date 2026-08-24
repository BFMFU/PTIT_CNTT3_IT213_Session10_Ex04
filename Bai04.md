# BÀI 4: GIÁM SÁT CHI PHÍ & PHÂN TÍCH LATENCY BẰNG LANGFUSE

## 1. Cơ Chế Token & Cost Tracking Trực Tiếp Trên Langfuse

### 1.1. Cơ Chế Tự Động Đếm Token (Automatic Token Usage Tracking)
Khi ứng dụng Spring Boot sử dụng **Spring AI** để gọi các dịch vụ LLM (như OpenAI, Google Gemini, Anthropic, Ollama), phản hồi trả về từ Provider chứa trường đối tượng metadata phản ánh lượng Token tiêu thụ (như `Usage`, `PromptTokens`, `CompletionTokens`).

Langfuse SDK tự động lắng nghe và trích xuất dữ liệu này thông qua 3 thuộc tính chính:
* **`inputTokens` (Prompt Tokens):** Số lượng token chứa trong câu lệnh (System Prompt, User Input, Few-shot Examples, Context RAG).
* **`outputTokens` (Completion Tokens):** Số lượng token do mô hình AI sinh ra trong câu trả lời.
* **`totalTokens`:** Tổng số token tiêu thụ (`inputTokens + outputTokens`).

Nếu sử dụng **Spring AI Langfuse Integration / OpenTelemetry Auto-Instrumentation**, mỗi đối tượng `Generation` tạo ra trên Langfuse sẽ tự động được gán các chỉ số này mà lập trình viên không cần viết thêm mã thủ công.

---

### 1.2. Hướng Dẫn Cấu Hình Bảng Giá Model Tùy Chỉnh (Custom Model Prices) Trên Langfuse Dashboard

Langfuse cho phép quản lý chi phí bằng cách định nghĩa **Model Price List** trực tiếp trên giao diện quản trị (Dashboard UI).

#### Các bước thiết lập Model Price List:
1. Truy cập vào **Langfuse Dashboard** -> Chọn **Settings** -> **Models**.
2. Nhấn nút **+ Add Model Definition**.
3. Điền các thông tin chi tiết:
   * **Model Name / Pattern:** Tên nhận diện model khớp với tham số truyền từ SDK (ví dụ: `gemini-2.5-flash`, `deepseek-v3`, `gpt-4o-mini`).
   * **Match Pattern:** Chuỗi Regex để khớp tên model (ví dụ: `(?i)^gemini-2\.5-flash.*`).
   * **Input Unit Price:** Giá cho mỗi 1,000,000 Input Tokens (USD / 1M tokens).
   * **Output Unit Price:** Giá cho mỗi 1,000,000 Output Tokens (USD / 1M tokens).
   * **Effective From Date:** Ngày bắt đầu áp dụng bảng giá.

#### Bảng So Sánh Chi Phí Thực TếGiữa Gemini-2.5-Flash & DeepSeek-V3:

| Thông số mô hình | Gemini-2.5-Flash | DeepSeek-V3 |
| :--- | :--- | :--- |
| **Giá Input (1M Tokens)** | $0.075 / 1M tokens | $0.14 / 1M tokens |
| **Giá Output (1M Tokens)** | $0.300 / 1M tokens | $0.28 / 1M tokens |
| **Giá Cache Hit (Input)** | $0.01875 / 1M tokens | $0.014 / 1M tokens |
| **Đặc điểm chi phí** | Cực rẻ ở chiều Input, phù hợp cho các prompt RAG có ngữ cảnh dài. | Rất tối ưu ở chiều Output dài và truy vấn suy luận phức tạp. |
| **Chi phí trung bình (Ước tính / 1,000 giao dịch)**<br>*(1k input + 200 output tokens)* | **$0.135 USD** (~3,400 VND) | **$0.196 USD** (~4,900 VND) |

> **Nhận xét từ Báo cáo Chi phí:**
> Đối với trợ lý giao dịch RikkeiPay (chèn ngữ cảnh RAG dài nhưng trả về chuỗi JSON ngắn), mô hình **Gemini-2.5-Flash** giúp giảm khoảng **31% tổng chi phí vận hành** so với DeepSeek-V3 nhờ giá Input Token siêu rẻ.

---

## 2. Phân Tích Biểu Đồ Latency & Xác Định Bottleneck Trong RAG Pipeline

Một truy vấn RAG (Retrieval-Augmented Generation) chuẩn cho trợ lý RikkeiPay bao gồm 2 giai đoạn chính:
1. **Giai đoạn Retrieval (Truy vấn Vector DB):** Embedding câu hỏi -> Tìm kiếm Semantic Search trên Vector Database (Milvus/Pgvector/Pinecone) -> Trả về Top-K tài liệu liên quan.
2. **Giai đoạn Generation (LLM Sinh câu trả lời):** Ghép tài liệu vào Context -> Gọi LLM -> LLM suy luận và trả về kết quả.

---

### 2.1. Cấu Trúc Trace Tree Hierarchy Trên Langfuse

Để đo đạc độ trễ độc lập của từng bước, hạ tầng giám sát thiết lập mô hình cây Trace (Waterfall Diagram) như sau:

```text
[Trace] bank-assistant-rag-query (Total Latency: 1,850 ms)
   │
   ├── [Span] vector-db-retrieval (Duration: 350 ms)  <-- Bước 1: Retrieval
   │      ├── Metadata: top_k = 5, distance_metric = "cosine"
   │      └── Output: 5 documents fetched
   │
   └── [Generation] llm-generation-step (Duration: 1,500 ms) <-- Bước 2: Generation
          ├── Model: gemini-2.5-flash
          ├── TTFT (Time To First Token): 280 ms
          ├── Input Tokens: 1,200 | Output Tokens: 180
          └── Output: JSON Result
```

---

### 2.2. Phương Pháp Xác Định Bottleneck Qua Langfuse Waterfall View

Khi truy cập vào chi tiết 1 Trace trên Langfuse UI:

#### Trường hợp A: Bottleneck nằm tại bước **Retrieval (Vector DB)**
* **Dấu hiệu:** `Span: vector-db-retrieval` chiếm > 60% tổng thời gian thực thi (ví dụ: Duration = 1,400ms trên tổng 1,800ms).
* **Nguyên nhân phổ biến:**
  * Chưa đánh chỉ mục Index thích hợp (HNSW / IVF_FLAT) trên Vector DB.
  * Kích thước Vector Embedding quá lớn hoặc số lượng Top-K tài liệu lấy ra quá nhiều (`Top-K > 20`).
  * Hạ tầng Vector DB bị thiếu RAM / CPU hoặc nằm ở đĩa HDD thay vì NVMe SSD.
* **Giải pháp khắc phục:**
  * Bổ sung chỉ mục HNSW Index cho bảng Vector.
  * Áp dụng **HyDE (Hypothetical Document Embeddings)** hoặc **Reranking** nhẹ hơn.
  * Bật Caching tầng Semantic Search cho các câu hỏi thường gặp (Redis Semantic Cache).

#### Trường hợp B: Bottleneck nằm tại bước **Generation (LLM Execution)**
* **Dấu hiệu:** `Generation: llm-generation-step` chiếm > 70% tổng thời gian thực thi (ví dụ: Duration = 2,500ms trên tổng 2,800ms).
* **Nguyên nhân phổ biến:**
  * Mô hình LLM có thông số tham số lớn (70B+) hoặc Server LLM bị quá tải.
  * Chỉ số **TTFT (Time To First Token)** cao do Prompt quá dài (quá nhiều token trong RAG Context).
  * Mô hình sinh văn bản đầu ra quá dài (Output Tokens cao).
* **Giải pháp khắc phục:**
  * Chuyển sang mô hình nhẹ và nhanh hơn (chuyển từ GPT-4o sang `gemini-2.5-flash` hoặc `deepseek-v3`).
  * Áp dụng kỹ thuật **Streaming Response** để hiển thị từng token cho khách hàng, giảm cảm giác chờ đợi.
  * Cắt giảm bớt tài liệu thừa trong Context (Prompt Compression).

---

## 3. Mã Nguồn Java Minh Họa Gửi Token Usage Thủ Công (Manual Token Reporting)

Trong một số trường hợp sử dụng mô hình AI tự host (như Ollama, vLLM custom model trên Server On-Premises của Ngân hàng) hoặc custom Spring AI connector không tự động trả về Token usage metadata, lập trình viên cần tính toán và gửi dữ liệu `inputTokens`, `outputTokens` thủ công sang Langfuse SDK.

### 3.1. Class Service Gửi Token Thủ Công: `CustomModelTracingService.java`

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Generation;
import io.langfuse.client.model.Trace;
import io.langfuse.client.model.Usage;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

@Service
public class CustomModelTracingService {

    private static final Logger log = LoggerFactory.getLogger(CustomModelTracingService.class);
    private final LangfuseClient langfuseClient;

    public CustomModelTracingService(LangfuseClient langfuseClient) {
        this.langfuseClient = langfuseClient;
    }

    /**
     * Thực thi gọi Custom LLM và báo cáo dữ liệu Token + Latency thủ công cho Langfuse
     */
    public String executeCustomLlmWithManualTracing(String userId, String sessionId, String promptText) {
        String traceId = "trc_" + UUID.randomUUID().toString().substring(0, 8);
        Instant startTime = Instant.now();

        // 1. Khởi tạo Trace tổng thể
        Trace trace = langfuseClient.trace(new Trace()
                .id(traceId)
                .name("rikkeipay-custom-llm-call")
                .userId(userId)
                .sessionId(sessionId));

        log.info("Bắt đầu khởi tạo Trace [ID: {}]", traceId);

        String generatedResponseText = "";
        int estimatedInputTokens = 0;
        int estimatedOutputTokens = 0;

        try {
            // 2. Tính toán số lượng Input Token thủ công (Ví dụ: Ước tính 1 token ≈ 4 ký tự)
            estimatedInputTokens = countTokensManually(promptText);

            // 3. Giả lập gọi Custom Model / On-Premises vLLM Endpoint
            log.info("Đang gửi Prompt tới Custom Model...");
            generatedResponseText = callCustomOnPremisesModel(promptText);

            // 4. Tính toán số lượng Output Token thủ công từ câu trả lời
            estimatedOutputTokens = countTokensManually(generatedResponseText);

            Instant endTime = Instant.now();

            // 5. Khởi tạo đối tượng Usage báo cáo số Token thủ công
            Usage manualUsage = new Usage();
            manualUsage.setInputTokens(estimatedInputTokens);
            manualUsage.setOutputTokens(estimatedOutputTokens);
            manualUsage.setTotalTokens(estimatedInputTokens + estimatedOutputTokens);

            // 6. Đóng gói Metadata cho Generation
            Map<String, Object> metadata = new HashMap<>();
            metadata.put("provider", "RikkeiPay On-Premises vLLM");
            metadata.put("quantization", "INT8");
            metadata.put("estimated_by", "CustomCharacterTokenizer");

            // 7. Tạo đối tượng Generation và cập nhật telemetry lên Langfuse
            Generation generation = trace.generation(new Generation()
                    .name("on-premise-generation")
                    .model("deepseek-v3-custom-int8")
                    .input(promptText)
                    .output(generatedResponseText)
                    .startTime(startTime)
                    .endTime(endTime)
                    .usage(manualUsage)
                    .metadata(metadata));

            log.info("Gửi thành công Token Telemetry sang Langfuse: Input={}, Output={}, Total={}",
                    estimatedInputTokens, estimatedOutputTokens, (estimatedInputTokens + estimatedOutputTokens));

            trace.output(generatedResponseText);
            return generatedResponseText;

        } catch (Exception e) {
            log.error("Lỗi trong quá trình gọi Custom LLM: {}", e.getMessage(), e);
            trace.output("Lỗi thực thi Custom LLM: " + e.getMessage());
            throw e;
        }
    }

    /**
     * Tiện ích ước tính số Token dựa trên độ dài văn bản (Fallback Tokenizer)
     */
    private int countTokensManually(String text) {
        if (text == null || text.trim().isEmpty()) {
            return 0;
        }
        // Quy tắc ước tính chuẩn: 1 Token ≈ 4 ký tự tiếng Anh / 2.5 ký tự tiếng Việt
        return (int) Math.ceil(text.length() / 3.0);
    }

    /**
     * Giả lập hàm gọi Custom Model On-Premises
     */
    private String callCustomOnPremisesModel(String prompt) throws InterruptedException {
        Thread.sleep(850); // Giả lập độ trễ xử lý 850ms
        return "Giao dịch chuyển khoản của quý khách đã được ghi nhận trên hệ thống RikkeiPay.";
    }
}
```

---

## 4. Tóm Tắt Kết Quả Đạt ĐƯỢC

1. **Minh Bạch Chi Phí (Cost Visibility):** Thiết lập được cơ chế tự động đếm token và áp dụng bảng giá Model Custom (`gemini-2.5-flash` vs `deepseek-v3`) trên Langfuse Dashboard, giúp Ban Giám Đốc RikkeiPay kiểm soát chi phí từng giao dịch.
2. **Xác Định Nghẽn RAG (Bottleneck Identification):** Xây dựng cấu trúc cây Trace (Trace -> Span Retrieval -> Generation LLM) giúp nhận biết chính xác độ trễ phát sinh do đĩa I/O của Vector DB hay do tốc độ sinh token của LLM.
3. **Linh Hoạt Cho Mọi Mô Hình (Manual Token Fallback):** Code Java minh họa giúp xử lý triệt để các mô hình tự host On-Premises (Ollama/vLLM) không hỗ trợ auto-token usage reporting.
