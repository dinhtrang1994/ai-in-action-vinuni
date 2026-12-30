---
name: discord-zoom-standup-async-sync
description: Tối ưu hóa giao tiếp nhóm #build (3 học viên) và trao đổi với Mentor/TA trên Discord, Zoom và GitHub theo phương thức bất đồng bộ (Async-first), giúp tiết kiệm thời gian họp đêm và giữ yên tĩnh tại nhà. Kích hoạt khi học viên cần viết báo cáo tiến độ nhanh (standup), tóm tắt cuộc họp Zoom thành đầu việc GitHub Issues, hoặc soạn câu hỏi kỹ thuật ngắn gọn gửi Mentor trên Discord để được giải đáp nhanh nhất.
---

# Giao tiếp Nhóm `#build` & Hỏi Mentor Hiệu suất Cao (Discord / Zoom / GitHub)

Vì buổi tối tại nhà cần giữ yên tĩnh cho bé nhỏ ngủ và tiết kiệm thời gian, hãy chuyển 70% trao đổi nhóm sang **bất đồng bộ (Async-first)** rõ ràng, ngắn gọn, còn họp Zoom chỉ chốt quyết định trong 15–20 phút.

## 1. Mẫu Đặt Câu hỏi Kỹ thuật Gửi Mentor / TA Trên Discord (Được trả lời nhanh gấp 3 lần)
Không bao giờ chỉ nhắn *"Thầy/anh ơi code em chạy bị lỗi rồi"*. Soạn tin nhắn gọn đúng 4 dòng:
```markdown
**[Nhóm X - Track ...] Xin hỗ trợ lỗi `<tên lỗi ngắn>` khi làm `<tên bài lab / module>`**
- **Mục tiêu & Môi trường:** Đang chạy `<lệnh gì>` trên `<Python 3.12 / Docker / Colab>`.
- **Lỗi chính xác (3 dòng cuối Traceback):** `<dán lỗi gọn>`
- **Đã tự thử 2 cách:** (1) `<cách 1>` → kết quả; (2) `<cách 2>` → kết quả.
- **Câu hỏi cụ thể:** Hướng đi `<A>` hay `<B>` đúng chuẩn hơn cho trường hợp này ạ?
```

## 2. Mẫu Cập nhật Tiến độ Nhóm 60 Giây Mỗi Tối (Async Standup trên Discord)
- **✅ Đã xong hôm nay (kèm link PR / commit):** ...
- **🎯 Việc sẽ chốt ngày mai (có tiêu chí xong rõ ràng):** ...
- **🚧 Vướng mắc cần bạn cùng nhóm khớp API / dữ liệu:** `@tên_bạn` thống nhất schema JSON ở file `...` trước `...h`.

## 3. Chuyển Biên bản Họp Zoom / Ghi chú Nháp → Action Items trong 2 Phút
Khi học viên dán nội dung chat hoặc bản ghi tóm tắt buổi họp nhóm:
- Trích xuất ngay thành **Bảng Phân công 3 Thành viên** (Ai làm module nào — Input/Output giao tiếp giữa 2 người là gì để code độc lập không chờ nhau — Hạn chót — Định dạng tạo sẵn thành checklist GitHub Issues).
