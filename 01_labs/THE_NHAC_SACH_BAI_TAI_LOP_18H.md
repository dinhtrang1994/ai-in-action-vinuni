# ⚡ Thẻ Nhắc "Sạch Bài Tại Lớp Trước 18:00" — VinUni AI in Action

> **Mục tiêu mỗi chiều:** Hoàn thành & nộp xong Lab lên LMS `aithucchien.vinuni.edu.vn` lúc **17:40**, đóng nắp máy về nhà lúc **18:00** với **0 bài tập nợ**.

---

## ⏱️ Đồng Hồ 4 Chặng Buổi Chiều (13:45 – 18:00)

- **[ ] 13:45 – 14:00:** Tải đề + data vào `01_labs/ngay_XX/` → Chạy **Câu lệnh Mở màn (Số 1)** bên dưới.
- **[ ] 14:00 – 14:20:** Cắt **5–10 dòng data mẫu** chạy thông khung từ đầu đến cuối trong 2 giây *(không chạy full data ngay!)*.
- **[ ] 14:20 – 16:00:** **Ăn chắc 80% điểm toàn bài** (làm bản đơn giản nhất chạy đúng định dạng cho tất cả các câu bắt buộc).
- **[ ] 16:00 – 17:15:** Xử lý câu khó, edge cases (`NaN`, mảng rỗng, tối ưu tốc độ/độ chính xác).
- **[ ] 17:15 – 17:40:** Chạy **Câu lệnh Kiểm định trước khi nộp (Số 3)** → `Restart & Run All` / `pytest` → **Nộp lên LMS lúc 17:40**.
- **[ ] 17:40 – 18:00:** Chạy **Câu lệnh Chốt sổ Ôn thi (Số 4)** + bàn nhanh 10 phút với 2 bạn nhóm `#build` → **18:00 gấp máy về nhà!**

---

## 📋 4 Câu Lệnh Copy-Paste Dùng Hàng Ngày

### 1️⃣ Lúc 13:50 — Mở màn bóc đề & dựng khung tự chấm điểm (60 giây)
```text
Đọc đề bài và dữ liệu trong thư mục `01_labs/ngay_...` giúp mình:
1. Tóm tắt ngắn gọn Input / Output và định dạng chấm điểm chính xác của từng câu trên LMS.
2. Xếp thứ tự: câu nào dễ ăn điểm chắc chắn làm trước (mục tiêu xong Baseline trước 16:00), câu nào có bẫy cần chú ý.
3. Tạo sẵn khung file code (chỉ dựng boilerplate đọc/ghi dữ liệu, chữ ký hàm có type hints, để trống phần thuật toán lõi kèm gợi ý cho mình tự viết) + 1 file `test_lab.py` dùng dữ liệu nhỏ 5 dòng để mình chạy `pytest` kiểm tra tức thì.
```

### 2️⃣ Khi gặp lỗi quá 5 phút — Bắt gốc lỗi nhanh *(Luật 12 Phút: quá 12p giơ tay gọi TA ngay!)*
```text
Mình đang làm câu ... trong file `...` thì gặp lỗi dưới đây. Hãy dùng quy trình `bug-triage-log-rootcause-5min`:
1. Chỉ đích danh dòng gây lỗi gốc và giải thích trong 2 câu vì sao bị lỗi.
2. Đưa cách sửa gọn nhất đúng chuẩn đề bài (không viết lại lan man cả file).

Lỗi:
<dán 5-10 dòng cuối Traceback vào đây>
```

### 3️⃣ Lúc 17:15 — Rà soát chống mất điểm oan trước khi bấm Nộp LMS
```text
Rà soát nhanh bài làm của mình trong `01_labs/ngay_...` so với đề bài trước khi nộp LMS:
1. Tên file, tên hàm, kiểu dữ liệu trả về và định dạng output đã khớp 100% yêu cầu đề chưa?
2. Có dính đường dẫn tuyệt đối trên máy cá nhân, biến toàn cục thừa, hay sót trường hợp biên (NaN, chia cho 0, mảng rỗng) làm fail test ẩn của trường không?
```

### 4️⃣ Lúc 17:45 (Sau khi đã nộp LMS) — Đóng sổ cất vào kho Ôn thi Giữa kỳ Tuần 6
```text
Đúc kết bài lab hôm nay thành 1 file ghi chú ngắn gọn lưu vào `03_midterm_notes/ngay_..._tom_tat.md` gồm:
- 5 kiến thức / công thức cốt lõi nhất của buổi hôm nay.
- Đoạn code mẫu chuẩn 15 dòng dễ ra thi giữa kỳ Tuần 6 nhất.
- 3 bẫy dễ mất điểm mình vừa gặp hôm nay + đặt cho mình 2 câu hỏi nhanh để kiểm tra xem mình đã hiểu thật chưa.
```
