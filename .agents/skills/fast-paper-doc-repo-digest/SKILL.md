---
name: fast-paper-doc-repo-digest
description: Đọc hiểu và bóc tách siêu tốc trong 10 phút bất kỳ kho mã nguồn GitHub mới, tài liệu API kỹ thuật dài hoặc bài báo AI tiếng Anh (ArXiv/PDF) để áp dụng ngay vào bài Lab và dự án #build. Kích hoạt khi học viên gửi link/thư mục GitHub repo lạ, paper AI, tài liệu thư viện mới và hỏi cách hiểu nhanh, cách chạy thử, hoặc cách tích hợp vào dự án của nhóm.
---

# Bóc tách Siêu tốc GitHub Repo, Tài liệu Kỹ thuật & Bài báo AI trong 10 Phút

Giúp tiết kiệm hàng giờ đọc lan man khi mentor giao tài liệu tiếng Anh hoặc repo mẫu mới.

## 1. Khi đọc một Kho Mã Nguồn (GitHub Repo) Mới
Không đọc tuần tự từng file từ đầu đến cuối. Quét và tóm tắt theo đúng 4 điểm:
1. **Điểm vào & Luồng chạy chính (`Entry Point → Core → Output`):** Vẽ sơ đồ luồng 5 bước chỉ rõ file nào nhận request/dữ liệu, file nào xử lý thuật toán chính, file nào cấu hình model.
2. **Cách chạy thử tối thiểu (3-Command Quickstart):** Rút gọn các bước cài đặt rườm rà thành đúng 3–4 lệnh (`uv venv` / `uv pip install` / biến `.env` bắt buộc / lệnh chạy test nhỏ nhất).
3. **Module "Gắp sang dùng được ngay":** Chỉ đích danh hàm/class nào viết tốt có thể tái sử dụng cho dự án `#build` của nhóm (kèm lưu ý giấy phép MIT/Apache-2.0).
4. **Rủi ro & Điểm nghẽn:** Thư viện nào đã cũ, phần nào ngốn GPU/RAM hoặc dễ lỗi trên Windows để chạy sang Máy Dev Server.

## 2. Khi đọc một Bài báo Khoa học AI (Paper / ArXiv PDF)
Tóm tắt gói gọn trong 1 trang theo khung **Thực chiến Kỹ sư (không sa đà chứng minh toán dài dòng)**:
- **Bài toán & Điểm nghẽn cũ:** Paper này giải quyết lỗi gì của RAG/Agent/CV truyền thống?
- **Ý tưởng cốt lõi trong 3 gạch đầu dòng:** Cơ chế chính hoạt động thế nào (kèm giải nghĩa trực quan 1–2 công thức quan trọng nhất)?
- **Kết quả thực tế vs. Chi phí đánh đổi:** Tăng bao nhiêu % độ chính xác, nhưng có làm tăng độ trễ (latency) hay chi phí token gấp nhiều lần không?
- **Có nên đưa vào dự án `#build` không?** Đánh giá thẳng: *Đáng áp dụng ngay / Chỉ mượn ý tưởng nhỏ / Quá nặng không hợp MVP 6 tuần*.
