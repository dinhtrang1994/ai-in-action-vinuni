---
name: rag-agent-eval-playbook
description: Thiết kế, lập trình và đánh giá định lượng (Evaluation & Benchmarking) hệ thống LLM, RAG và AI Agents theo chuẩn năng lực SFIA L3-L5 của VinUni AI in Action. Kích hoạt khi xây dựng chatbot LLM API, pipeline RAG, multi-step AI Agent, structured output, hoặc thiết lập bộ dataset benchmark/evals cho dự án #build.
---

# Playbook Xây dựng & Đánh giá RAG / AI Agents (Chuẩn SFIA L3–L5)

Phục vụ trụ cột **AI Application** và dự án nhóm **`#build`**, đáp ứng chuẩn đầu ra **L4–L5** trong Sổ tay Học viên 20K (*"MVP ứng dụng đầy đủ; các module ứng dụng agentic hoàn chỉnh; RAG; xây dựng dataset, benchmark và đánh giá mô hình"*).

## 1. Kiến trúc chuẩn cho Dự án RAG / Agent (`02_build_project/`)
Tách dự án thành 5 lớp độc lập, dễ test và dễ thay đổi model:
1. **`ingestion/`**: Làm sạch tài liệu, chunking có chiến lược (semantic / recursive + metadata nguồn, trang, tiêu đề).
2. **`retrieval/`**: Kết hợp **Hybrid Search** (Dense Embedding + BM25/Keyword) và **Reranker** khi tài liệu phức tạp; luôn trả kèm trích dẫn nguồn (`citations`).
3. **`agent/`**: Quản lý luồng suy luận & gọi công cụ (Tool Calling / State Graph), ép đầu ra chuẩn bằng `Pydantic` Structured Output, giới hạn số vòng lặp (`max_steps`) và timeout để chống treo/đốt token.
4. **`api/` & `ui/`**: Backend `FastAPI` bất đồng bộ (hỗ trợ SSE streaming) + giao diện demo gọn (`Streamlit` / `Gradio` / Web).
5. **`evals/` *(Bắt buộc cho chuẩn L4)*:** Bộ dữ liệu Golden Test Set (tối thiểu 20–50 cặp câu hỏi – đáp án chuẩn – ngữ cảnh chuẩn).

## 2. Khung Đánh giá Định lượng (Benchmark & Evals)
Không bao giờ đánh giá hệ thống AI chỉ bằng cảm tính ("thấy trả lời cũng ổn"). Luôn đo lường 4 nhóm chỉ số:
- **Chất lượng Truy xuất (Retrieval):** `Hit Rate@k`, `MRR` hoặc `Context Recall`.
- **Chất lượng Sinh câu trả lời (Generation):** `Faithfulness / Groundedness` (chống bịa đặt ngoài tài liệu) và `Answer Relevance`.
- **Thực thi Công cụ (Agent Tool-Use):** Tỷ lệ chọn đúng tool & truyền đúng tham số schema.
- **Vận hành Thực tế (Ops):** Độ trễ trung vị/`P95 Latency` (giây) và `Chi phí ước tính / 1.000 truy vấn`.

## 3. Quy trình nâng cấp từng bước
Luôn đi từ **Baseline đơn giản chạy thông suốt 100% + đo điểm Baseline** → sau đó mới thêm kỹ thuật nâng cao (Hybrid search, Rerank, Query rewriting, Guardrails) và chứng minh điểm Eval tăng bao nhiêu % trong bảng kết quả báo cáo nhóm.
