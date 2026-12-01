# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** … · **MSSV:** … · **Provider / model:** `LLM_PROVIDER=…`, `MODEL_STRONG=…`, `MODEL_FAST=…`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41,246 chars) / `examples-teammessages` (105 chars) · Số cặp gần trùng: 15 cặp (Jaccard ≥ 0.5 trên shingle 5 từ, khác section, đều giữa `timeline-js` và `timeline-react`) · Top symbol: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Graph.neighbours` (6), `Chart.merge` (6).

Nhận xét: The corpus presents several challenges for chunk-level retrieval. The 15 near-duplicate pairs between timeline-js and timeline-react may cause retrieval ambiguity, because similar chunks can contain overlapping information while referring to different implementations or contexts. The document length varies dramatically from 105 to 41,246 characters (approximately 393x), making it difficult to choose a single chunk size that works well for both short pages and long API documentation. Furthermore, frequently referenced API symbols are distributed across 5–12 pages, meaning that relevant information may be fragmented across multiple chunks and require the retriever to retrieve evidence from different locations.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q04` | `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | Có (2/2) | Có (2/2) |
| `q06` | `graph-nexus-features-self-links`, `graph-nexus-features-graph-centrality` | Có (2/2) | Có (2/2) |
| `q08` | `graph-nexus-basics-map-mode` | Có (1/1) | Có (1/1) |
| `q11` | `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries` | Thiếu (2/3, recall 0.67) | Có đủ (3/3, recall 1.00) |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?
- **Breadcrumb (`Title > H2 > H3`)**: Gắn ngữ cảnh trang và mục cha vào đầu mỗi chunk giúp các đoạn ngắn hoặc chỉ chứa code/bảng (như `## Dependencies` trong `pdf-export`) vẫn mang đủ từ khóa chủ đề để BM25 khớp đúng với câu hỏi, đồng thời tránh cắt ngang giữa một section hay code block như `fixed_chunks`.
- **Tokenizer tách `camelCase` và `dotted.names`**: Các câu hỏi thường dùng ngôn ngữ tự nhiên (ví dụ `"webGL support"` hay `"map mode"`) trong khi tài liệu dùng định danh API (`GraphNexus.webGLSupport()`, `setMapMode`). Việc tách `GraphNexus.webGLSupport()` thành cả token gốc lẫn các thành phần (`graphnexus`, `webglsupport`, `web`, `gl`, `support`) giúp BM25 khớp được cả truy vấn tự nhiên lẫn tên hàm chính xác.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| (dừng ngay bước 1) | | | |
| (phải `follow_links`) | | | |
| q24 hoặc q25 | | | |

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: …
- Chi phí index wiki (`out/index_costs.json`): … lời gọi, … token vào / … token ra.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| … | … | … |

- Tỉ lệ triple bị loại: sai ontology …%, sai evidence …%.
- 3 triple hữu ích nhất: …
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: …

## 6. GraphRAG

- q11: trang nào lọt vào subgraph? So với top-6 của flat: …
- Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời): …

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)
