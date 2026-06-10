# BÁO CÁO KẾT QUẢ BÀI LAB - DAY 10
## Đề tài: Data Pipeline And Data Observability for RAG System
**Họ và tên:** Phạm Triều Dương (Mã học viên: 2A202600833 | Lớp: E402 | GitHub: [fishperson113](https://github.com/fishperson113))  
**Thời gian thực hiện:** 10/06/2026

---

## 1. Giới thiệu & Mục tiêu

Bài lab hướng đến việc xây dựng một đường ống xử lý dữ liệu (ETL Pipeline) hoàn chỉnh phục vụ hệ thống RAG (Retrieval-Augmented Generation), kết hợp cơ chế giám sát chất lượng dữ liệu (Data Observability) nhằm phát hiện sớm các lỗi hỏng hóc dữ liệu (data corruption) gây ảnh hưởng tới chất lượng phản hồi của LLM Agent, đồng thời tự động hóa quy trình phục hồi (Repair) từ nguồn dữ liệu gốc.

Công nghệ sử dụng:
*   **LLM Provider:** OpenAI (`gpt-4o-mini`) — cấu hình qua file `.env`.
*   **Vector Database:** ChromaDB — lưu trữ chỉ mục vector cho tài liệu.
*   **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2` từ Hugging Face.
*   **Runtime:** Môi trường Python 3.13, quản lý gói bằng `uv`.

---

## 2. Các Module đã triển khai

Hệ thống được tổ chức theo kiến trúc module hóa, mỗi module đảm nhận một nhiệm vụ riêng biệt:

### 2.1. Module Data Ingestion ([crossref.py](src/ingestion/crossref.py))
*   **`fetch_source_records`:** Truy vấn API Crossref (`https://api.crossref.org/works`) để tải dữ liệu nghiên cứu theo từ khóa đã cấu hình. Tích hợp cơ chế retry với exponential backoff khi gặp lỗi HTTP 429 hoặc 503. Lưu cache phản hồi gốc thành `crossref_response.json` và danh sách bản ghi đã parse thành `crossref_records.json`.
*   **`parse_crossref_payload`:** Xử lý phản hồi thô từ API, dùng regex để loại bỏ thẻ XML (ví dụ `<jats:p>`) trong phần tóm tắt, chuẩn hóa thành danh sách đối tượng `PaperRecord`.
*   **`load_raw_records`:** Đọc dữ liệu từ file JSON cache để tái tạo danh sách `PaperRecord` mà không cần gọi API lại trong quá trình debug.

### 2.2. Module Data Cleaning & Modeling ([cleaning.py](src/ingestion/cleaning.py))
*   **`build_clean_dataframe`:** Làm sạch và chuyển dữ liệu thô sang Pandas DataFrame qua các bước:
    1.  Chuẩn hóa khoảng trắng trong tiêu đề và nội dung.
    2.  Tính độ tuổi tài liệu (`age_days` từ ngày xuất bản đến hiện tại).
    3.  Xây dựng chuỗi `text_for_embedding` chất lượng cao theo mẫu:
        `Title: {title}\nAuthors: {authors}\nCategories: {categories}\nSummary: {summary}`
    4.  Lọc bỏ bản ghi không hợp lệ (thiếu ID, tiêu đề quá ngắn, tóm tắt rỗng).
    5.  Khử trùng lặp theo `paper_id` và `title`.
    6.  Sắp xếp theo ngày xuất bản giảm dần (ưu tiên bài viết mới).

### 2.3. Module Test Set Generation ([testset.py](src/evaluation/testset.py))
*   **`build_test_set`:** Tự động sinh bộ 20 câu hỏi đánh giá từ dữ liệu sạch, chia đều 4 nhóm: Tác giả (`Who authored...`), Ngày xuất bản (`When was...`), Thể loại (`What categories...`), và Tóm tắt nội dung. Ground truth được ánh xạ trực tiếp từ metadata sạch để đảm bảo độ tin cậy khi chấm điểm.

### 2.4. Module Data Quality & Observability ([quality.py](src/observability/quality.py))
*   **`run_data_quality_checks`:** Thực thi 5 bài kiểm tra chất lượng:
    1.  *Row count check:* Đảm bảo số bản ghi $\ge 3$.
    2.  *Unique IDs check:* Không có ID trùng lặp hoặc rỗng.
    3.  *No null titles check:* Tiêu đề không được thiếu.
    4.  *Summary length check:* Tóm tắt không được dưới 30 ký tự.
    5.  *Freshness check:* Dữ liệu không quá 180 ngày tuổi.
*   **`build_freshness_report`:** Xuất báo cáo độ tươi mới (ngày xuất bản gần nhất, xa nhất, số bản ghi quá hạn).

### 2.5. Module Reporting ([reporting.py](src/observability/reporting.py))
*   **`generate_phase1_report`:** Tạo file markdown báo cáo baseline cho pha dữ liệu sạch.
*   **`generate_corruption_report`:** Tạo file markdown báo cáo so sánh đa trạng thái kèm biểu đồ SVG trực quan.

### 2.6. Module Data Corruption ([corruption.py](src/ingestion/corruption.py))
*   **`corrupt_clean_dataframe`:** Mô phỏng 6 dạng lỗi dữ liệu thường gặp:
    1.  Xóa 20% bản ghi mới nhất.
    2.  Làm trống một số trường tóm tắt.
    3.  Chèn ký tự nhiễu vào tóm tắt.
    4.  Cắt ngắn tiêu đề còn 15 ký tự.
    5.  Đẩy lùi ngày xuất bản về năm 2010.
    6.  Nhân đôi hàng gây trùng lặp dữ liệu.
    7.  Tái sinh cột `text_for_embedding` từ dữ liệu đã hỏng nhằm phá vỡ chỉ mục vector.

### 2.7. Module Pipelines Orchestration ([phase1.py](src/pipelines/phase1.py) & [corruption_flow.py](src/pipelines/corruption_flow.py))
*   Kết nối tất cả các bước thành luồng tự động hóa, vận hành chỉ với một lệnh duy nhất.

---

## 3. Kết quả thực nghiệm

### 3.1. Bảng so sánh chỉ số qua 3 pha

Bảng dưới đây đối chiếu hiệu năng hệ thống RAG và các chỉ số chất lượng dữ liệu qua ba giai đoạn:

| Chỉ số | Baseline (Sạch) | Corrupted (Lỗi) | Repaired (Đã sửa) | Tác động của lỗi |
| :--- | :---: | :---: | :---: | :---: |
| **Tổng bản ghi sạch** | 23 | 21 | 23 | Mất 2 bản ghi |
| **Data Quality Check** | **PASSED** | **FAILED** | **PASSED** | DQ không đạt |
| **Freshness** | **FRESH** | **STALE** | **FRESH** | Dữ liệu quá hạn |
| **Retrieval Hit Rate** | 100.0% | 80.0% | 100.0% | **Giảm 20.0%** |
| **Mean Token F1** | 100.0% | 76.6% | 100.0% | **Giảm 23.4%** |
| **LLM Judge Accuracy** | 100.0% | 80.0% | 100.0% | **Giảm 20.0%** |
| **Mean Judge Score (1-5)** | 5.00 | 4.25 | 5.00 | **Giảm 0.75đ** |

### 3.2. Biểu đồ so sánh trực quan

![Metrics Comparison Plot](data/reports/metrics_comparison.svg)

---

## 4. Kết luận

1.  **Tác động của dữ liệu hỏng lên RAG:** Khi dữ liệu đầu vào gặp lỗi (tiêu đề bị cắt xén, tóm tắt thiếu hoặc nhiễu), khả năng tìm kiếm ngữ nghĩa của ChromaDB suy giảm đáng kể. RAG Agent truy xuất sai ngữ cảnh, kéo độ chính xác câu trả lời xuống 80% và Token F1 giảm 23.4%.

2.  **Vai trò của Data Observability:** Nhờ các kiểm tra DQ và độ tươi mới tự động, hệ thống phát hiện ngay lập tức khi dữ liệu không đạt chuẩn (trạng thái **FAILED/STALE**), cho phép cảnh báo sớm trước khi sự cố ảnh hưởng đến người dùng cuối.

3.  **Hiệu quả của quy trình tự phục hồi:** Cơ chế Repair đã chứng tỏ khả năng tự động kéo lại dữ liệu gốc, xây dựng lại chỉ mục vector và khôi phục tuyệt đối 100% hiệu năng RAG như ban đầu.

---

## 5. Hướng dẫn tái hiện (Reproduce)

Chỉ cần hai lệnh dưới đây để chạy lại toàn bộ hệ thống:

1.  **Baseline Flow — dữ liệu sạch:**
    ```bash
    uv run python script/run_phase1.py
    ```
    *Báo cáo kết quả:* `data/reports/phase1_report.md`

2.  **Corruption & Recovery Flow — mô phỏng lỗi và tự sửa:**
    ```bash
    uv run python script/run_corruption_flow.py
    ```
    *Báo cáo so sánh:* `data/reports/corruption_report.md`
