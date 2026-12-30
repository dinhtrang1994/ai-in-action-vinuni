---
name: ai-product-prd-ethics
description: Phân tích bài toán doanh nghiệp, viết tài liệu đặc tả sản phẩm AI (AI PRD), tính toán chi phí - hiệu quả (ROI & Unit Economics), đánh giá Đạo đức & An toàn AI (Bias, Privacy, Hallucination) và soạn kịch bản Pitch/Demo 5 phút. Kích hoạt cho trụ cột AI Business & Product hoặc khi nhóm chuẩn bị đề xuất đề tài và thuyết trình dự án #build.
---

# Tư duy Sản phẩm, Đạo đức AI & Kịch bản Demo Doanh nghiệp

Phục vụ trụ cột **AI Business & Product** và phần bảo vệ dự án `#build` / đề xuất giải pháp tại các P&L của Vingroup.

## 1. Khung Đặc tả Sản phẩm AI Gọn & Thực chiến (1-Page AI PRD)
Khi chọn đề tài hoặc phân tích bài toán thực tế, luôn làm rõ 6 điểm:
1. **Nỗi đau nghiệp vụ & Người dùng mục tiêu:** Ai đang tốn bao nhiêu giờ/chi phí vì quy trình thủ công hiện tại?
2. **Tại sao cần AI (và cấp độ nào đủ dùng)?** Phân biệt rõ phần nào dùng Rule-based/SQL deterministic, phần nào mới cần LLM/ML/Agent.
3. **Luồng dữ liệu & Nguồn sự thật (Ground Truth):** Dữ liệu lấy từ đâu, sạch đến mức nào, có dính dữ liệu cá nhân (PII) không?
4. **Chỉ số Thành công Kép:** Chỉ số Kỹ thuật (`F1`, `Recall@k`, `Faithfulness`, `P95 Latency`) gắn chặt với Chỉ số Kinh doanh (giảm % thời gian xử lý, tăng % độ chính xác QC, tiết kiệm chi phí/đơn vị).
5. **Unit Economics:** Ước tính chi phí token / GPU trên mỗi tác vụ thực tế.
6. **Human-in-the-Loop (HITL) & Fallback:** Khi độ tự tin của AI thấp hoặc gặp ca biên, hệ thống chuyển cho con người duyệt như thế nào?

## 2. Danh mục Kiểm tra Đạo đức, Pháp lý & An toàn AI
- **Data Privacy & PII:** Ẩn danh hóa dữ liệu nhạy cảm trước khi gửi qua API ngoài; tuân thủ NDA doanh nghiệp.
- **Bias & Fairness:** Kiểm tra tập dữ liệu có thiên lệch vùng miền, ngôn ngữ, nhóm khách hàng hoặc điều kiện môi trường không.
- **Hallucination & Guardrails:** Có trích dẫn nguồn kiểm chứng được, từ chối trả lời khi thiếu dữ liệu (`abstention`), và chống Prompt Injection cơ bản.

## 3. Cấu trúc Pitch & Live Demo 5 Phút Ấn tượng
1. **30s:** Nỗi đau thực tế bằng con số cụ thể.
2. **60s:** Kiến trúc giải pháp gọn (1 sơ đồ luồng dữ liệu + điểm khác biệt kỹ thuật).
3. **120s:** **Live Demo** trực tiếp trên ca thực tế (kèm 1 ca khó/edge case có trích dẫn nguồn hoặc guardrail hoạt động).
4. **60s:** Bảng kết quả **Benchmark / Evals trước – sau** + chi phí vận hành ước tính.
5. **30s:** Hạn chế hiện tại & lộ trình mở rộng lên môi trường production doanh nghiệp.
