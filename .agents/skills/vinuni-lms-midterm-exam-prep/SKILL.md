---
name: vinuni-lms-midterm-exam-prep
description: Trợ lý tổng hợp bài giảng hàng ngày từ LMS VinUni (aithucchien.vinuni.edu.vn), tạo tờ tóm tắt công thức 1 trang (Cheat-sheet), ra đề thi thử Giữa kỳ Tuần 6 sát thực tế (Trắc nghiệm + Live Coding có pytest chấm tự động + Tự luận thiết kế hệ thống AI) và theo dõi lỗ hổng kiến thức. Kích hoạt khi học viên muốn tóm tắt bài học sáng 9h-13h, ôn thi giữa kỳ tuần 6, luyện code bấm giờ, hoặc kiểm tra kiến thức cuối tuần.
---

# Ôn tập Hệ thống LMS & Chinh phục Kỳ thi Giữa kỳ Tuần 6 (VinUni)

Theo Sổ tay Học viên 20K (Trang 9, 12, 14), **Điểm bài thực hành Labs hàng ngày (Tuần 1–6)** và **Điểm thi giữa kỳ (ở Tuần thứ 6)** là các cột điểm bắt buộc quyết định điều kiện công nhận hoàn thành chương trình, duy trì trợ cấp 8 triệu/tháng và phân bổ vào các doanh nghiệp tốt ở Giai đoạn 3.

## 1. Quy trình "Chốt Bài Trong 15 Phút" Sau Giờ Học (9:00 – 13:00)
Khi học viên gửi slide, PDF, hoặc ghi chú buổi học từ LMS `aithucchien.vinuni.edu.vn`:
1. Trích xuất thành **1 file Markdown gọn trong `03_midterm_notes/weekX_<chu_de>.md`** gồm đúng 4 mục:
   - **Bản chất cốt lõi (3–5 ý ngắn):** Tại sao kỹ thuật này ra đời, giải quyết điểm yếu nào của phương pháp cũ?
   - **Công thức & Độ phức tạp cần nhớ:** Trình bày rõ ký hiệu, chiều ma trận/tensor (`shape`), hàm mất mát và metric đánh giá.
   - **Mẫu Code chuẩn 15 dòng (Idiomatic Snippet):** Đoạn code cốt lõi dễ ra thi nhất.
   - **5 Bẫy hay sai (Common Pitfalls):** Những lỗi dễ mất điểm trắc nghiệm hoặc làm code fail test case ẩn.

## 2. Tạo Đề Thi Thử Giữa Kỳ Tuần 6 (Mock Exam có chấm `pytest`)
Khi học viên yêu cầu luyện đề giữa kỳ (theo tuần hoặc tổng hợp Tuần 1–6), thiết kế bài thi bấm giờ gồm 3 phần cân đối:
1. **Phần 1 — Trắc nghiệm Tư duy & Toán/ML/LLM (10–15 câu):** Tập trung vào đọc hiểu code, tính nhanh kích thước tensor/tham số, chọn metric/loss đúng cho dữ liệu lệch, phát hiện lỗi kiến trúc RAG/ML.
2. **Phần 2 — Live Coding Thực chiến (2–3 bài):**
   - Tạo file khung `03_midterm_notes/mock_exam/solution_template.py` (chỉ có tên hàm, docstring, type hints) kèm file `test_mock_exam.py` (gồm test cơ bản + edge cases: mảng rỗng, `NaN`, chia cho 0, kích thước batch = 1) để học viên tự code và chạy `pytest` chấm điểm thật như phòng thi!
3. **Phần 3 — Tình huống Thiết kế & Đạo đức AI (2 câu ngắn, 100–150 từ/câu):** Thiết kế giải pháp AI cho một bài toán thực tế kèm phương án đánh giá và kiểm soát rủi ro.

> **Nguyên tắc sư phạm:** Khi mới phát đề thi thử, **chưa hiển thị đáp án ngay** để học viên tự làm thật; chỉ chấm điểm, giải thích chi tiết từng câu và ghi nhận các phần còn yếu sau khi học viên nộp bài (hoặc khi học viên yêu cầu xem lời giải).
