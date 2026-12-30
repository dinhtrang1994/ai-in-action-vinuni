---
name: ai-data-pipeline-vectordb-mlops
description: Thiết kế và lập trình Data Pipeline (ETL, làm sạch dữ liệu, chống Data Leakage), cơ sở dữ liệu SQL & Vector Database (pgvector, Qdrant, Chroma), bất đồng bộ & caching (FastAPI + Redis), và giám sát vận hành MLOps (logging, latency P95, healthcheck). Kích hoạt khi học viên làm bài hoặc dự án thuộc Track AI Infrastructure & Data, xử lý dataset lớn, nạp vector embedding, tối ưu tốc độ API AI, hoặc xây dựng pipeline dữ liệu thực chiến.
---

# Data Pipeline, Vector Database & MLOps (Track AI Infrastructure & Data)

Phục vụ trụ cột **AI Infrastructure & Data** (Trang 9, 19 Sổ tay 20K), đạt chuẩn năng lực **SFIA L3–L5** về xây dựng hệ thống dữ liệu và hạ tầng phục vụ ứng dụng AI quy mô doanh nghiệp.

## Cây quyết định lựa chọn hạ tầng dữ liệu

```text
Bài toán dữ liệu cần xử lý là gì?
├── Dữ liệu bảng / giao dịch + tìm kiếm ngữ nghĩa vừa phải (< 1 triệu bản ghi)
│   └── Dùng PostgreSQL + pgvector (1 database duy nhất, hỗ trợ ACID + lọc SQL + vector)
├── Tìm kiếm ngữ nghĩa chuyên sâu, lọc metadata phức tạp, Hybrid Search quy mô lớn
│   └── Dùng Qdrant (chạy Docker trên Máy Dev Server; thử nghiệm nhỏ trên Laptop dùng chế độ local path)
├── Prototype nhanh trong 1 buổi Lab chiều (14h–18h) không cần cài Docker
│   └── Dùng ChromaDB / SQLite local lưu file trên ổ D:
└── Giảm chi phí gọi LLM API & tăng tốc phản hồi (Semantic / Exact Cache)
    └── Dùng Redis hoặc SQLite cache theo hash(model + prompt + params)
```

## 1. Quy chuẩn Data Pipeline & Chống Data Leakage
- **Tách tập dữ liệu trước mọi bước biến đổi:** Luôn chia `train / val / test` (hoặc chia theo thời gian `time-based split` với chuỗi thời gian) **trước khi** `fit` bộ chuẩn hóa (`StandardScaler`), `Imputer`, hay chọn đặc trưng — vì `fit` trên toàn bộ tập dữ liệu sẽ gây rò rỉ thông tin (Data Leakage) làm điểm thực tế sập nặng khi đi thi hoặc chạy production.
- **Idempotent Ingestion (Nạp dữ liệu an toàn nhiều lần):** Khi nạp tài liệu vào Vector DB, luôn tạo `doc_id` tất định từ `SHA256(source_path + chunk_index + content_hash)` để chạy lại script không bị nhân đôi bản ghi.
- **Schema Validation:** Kiểm tra dữ liệu đầu vào/ra bằng `Pydantic` hoặc kiểm định tỷ lệ null, kiểu dữ liệu, phân phối ngoại lai trước khi đưa vào mô hình.

## 2. Quy chuẩn MLOps & Production API (`FastAPI`)
1. **Endpoint `/health` & `/ready`:** Kiểm tra kết nối DB/VectorDB và trạng thái model trước khi nhận request thật.
2. **Structured Logging (JSON):** Ghi lại `request_id`, `model_version`, `latency_ms`, `input_tokens`, `output_tokens`, `status` (không bao giờ log nội dung nhạy cảm PII hay API key).
3. **Timeout & Retry có kiểm soát:** Mọi lời gọi tới LLM hoặc VectorDB bên ngoài phải có `timeout` rõ ràng và cơ chế Exponential Backoff cho lỗi tạm thời (`429`, `502`, `503`).
