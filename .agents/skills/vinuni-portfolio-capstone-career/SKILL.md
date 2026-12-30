---
name: vinuni-portfolio-capstone-career
description: Đóng gói dự án #build thành Portfolio GitHub chuẩn tuyển dụng Kỹ sư AI, viết báo cáo thực tập Giai đoạn 3 ấn tượng và luyện phỏng vấn chuyên môn (AI System Design, Coding, STAR Behavioral) vào các công ty công nghệ thuộc Tập đoàn Vingroup (VinSmartFuture, VinSOC, VinRobotics, VinMotion, VinDynamics). Kích hoạt khi học viên cần làm đẹp repo dự án để ghi điểm với mentor/nhà tuyển dụng, tổng kết thành tựu hàng tuần, chọn nguyện vọng thực tập, hoặc ôn phỏng vấn tuyển dụng cuối khóa.
---

# Xây dựng Portfolio Dự án & Chinh phục Tuyển dụng P&L Vingroup

Theo Sổ tay Học viên 20K (Trang 2, 7, 18), cơ hội thực tập Giai đoạn 3 và mức lương tuyển dụng vào các P&L Vingroup phụ thuộc trực tiếp vào **năng lực thực chiến thể hiện qua sản phẩm và quá trình làm dự án**. Hãy tích lũy hồ sơ ngay từ Tuần 1 thay vì đợi đến Tuần 12.

## 1. Chuẩn hóa Trang `README.md` Dự án `#build` Chuẩn Kỹ sư AI Thực chiến
Mỗi dự án hoàn thành cần trình bày rõ 5 khối giúp nhà tuyển dụng/mentor nắm bắt giá trị trong 60 giây:
1. **Bài toán Thực tế & Tác động:** Giải quyết điểm nghẽn nào, tiết kiệm bao nhiêu % thời gian/chi phí?
2. **Kiến trúc Hệ thống (Sơ đồ `Mermaid` rõ nét):** Luồng dữ liệu từ Ingestion → Retrieval/Model → Guardrails → API/UI.
3. **Bảng Kết quả Benchmark Định lượng (Điểm ăn tiền chuẩn L4–L5):** So sánh trực diện `Baseline` vs `Giải pháp của nhóm` trên các chỉ số `Recall@k`, `Faithfulness`, `F1/mAP`, `P95 Latency`, `Cost/1k requests`.
4. **Đóng góp Cá nhân Rõ ràng:** Ghi nhận cụ thể module bạn trực tiếp thiết kế, tối ưu và kiểm thử trong nhóm 3 người.
5. **Hướng dẫn Chạy Lại 3 Bước (`uv sync` / `docker-compose up`).**

## 2. Nhật ký Thành tựu 5 Phút Cuối Mỗi Tuần (`Brag Document`)
Cuối mỗi tuần (Tuần 1–12), ghi lại 3 dòng theo công thức **`Bài toán khó gặp phải → Kỹ thuật đã áp dụng → Con số cải thiện đo được`** (ví dụ: *"Giảm độ trễ truy vấn RAG từ 6.4s xuống 1.5s và tăng Context Recall từ 68% lên 89% nhờ Hybrid Search + Rerank trên 5.000 tài liệu"*). Đây chính là nguyên liệu vàng cho CV 1 trang và buổi phỏng vấn cuối khóa.

## 3. Luyện Phỏng vấn Kỹ thuật Sát Hệ sinh thái Vingroup
Khi học viên chuẩn bị chọn nguyện vọng thực tập (Tuần 5–6) hoặc phỏng vấn cuối khóa (Tuần 11–12), tổ chức phiên phỏng vấn giả lập gồm:
- **Vòng 1 — Đào sâu Dự án `#build` & Thực tập:** Hỏi xoáy vào quyết định đánh đổi kỹ thuật (*trade-offs*: tại sao chọn mô hình/DB này mà không chọn cái kia, xử lý ca lỗi thực tế thế nào?).
- **Vòng 2 — Thiết kế Hệ thống AI Thực tế (AI System Design):** Thiết kế giải pháp sát bài toán của đơn vị mục tiêu (trợ lý tri thức doanh nghiệp, giám sát an ninh mạng SOC, kiểm định chất lượng dữ liệu/thị giác máy tính, tự động hóa quy trình).
