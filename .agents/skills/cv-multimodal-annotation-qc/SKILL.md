---
name: cv-multimodal-annotation-qc
description: Lập trình Thị giác máy tính & Đa phương thức (Computer Vision & Multimodal VLM với OpenCV, PyTorch, YOLO, Segmentation, Pose/Face Landmark) kết hợp thiết kế quy trình gán nhãn dữ liệu 2D/3D/LiDAR, kiểm định chất lượng dữ liệu (Gold Set, Batch QC, IoU, Inter-Annotator Agreement) và Human-in-the-Loop (HITL). Kích hoạt khi làm bài lab CV, xử lý ảnh/video, dự án xe tự lái Robotaxi, VinRobotics, VinMotion, hoặc quản lý chất lượng dataset AI.
---

# Computer Vision, Multimodal & Quản trị Chất lượng Dữ liệu (Data QC / HITL)

Phục vụ các bài toán **Thị giác máy tính (CV), VLM Đa phương thức** và toàn bộ kỹ năng cốt lõi của nhánh **L2–L3 / L3–L4** cho hệ sinh thái công nghệ Vingroup (Robotaxi VinFast, VinRobotics, VinMotion, VinSmartFuture — Trang 6–7, 10 Sổ tay 20K).

## 1. Quy trình chuẩn cho Bài toán Computer Vision (PyTorch / OpenCV / YOLO)
- **Kiểm tra dữ liệu trước khi train (Data-Centric AI):**
  - Rà soát ảnh hỏng/mờ, lệch tỷ lệ khung hình, mất cân bằng lớp (class imbalance), hộp giới hạn (`bbox`) tràn ra ngoài kích thước ảnh hoặc rỗng (`width <= 0`, `height <= 0`), và nhầm hệ tọa độ (`xyxy` vs `xywh` normalized, `BGR` của OpenCV vs `RGB` của PyTorch/PIL).
- **Augmentation sát thực tế vận hành:** Chỉ dùng phép biến đổi phản ánh đúng môi trường thật (thay đổi ánh sáng ngày/đêm/mưa sương mù, motion blur nhẹ); cẩn thận khi `HorizontalFlip` với dữ liệu có tính trái/phải (biển báo rẽ, ghế lái/ghế phụ OMS, tư thế tay trái/phải).
- **Đánh giá mô hình CV đúng chỉ số:**
  - Phân loại: `Macro-F1`, `Confusion Matrix` theo từng lớp.
  - Phát hiện vật thể / Phân vùng (2D Box, Polygon, Segmentation): `IoU`, `mAP@50`, `mAP@50-95`, kèm tốc độ suy luận `FPS / ms per frame`.

## 2. Quản trị Chất lượng Dữ liệu Gán nhãn (SOP, Gold Set & Batch QC)
Chất lượng mô hình phụ thuộc trực tiếp vào độ nhất quán của nhãn:
1. **SOP & Edge-Case Guideline:** Định nghĩa rõ ngưỡng che khuất (*occlusion %*), ngưỡng cắt biên (*truncation*), quy tắc gộp hay tách vật thể nhỏ, và nhất quán liên khung hình (*tracking ID / Camera–LiDAR consistency*).
2. **Gold Set (Tập chuẩn vàng):** Duy trì 5–10% dữ liệu đã được chuyên gia kiểm duyệt kỹ làm bài kiểm tra ẩn để đo độ chính xác của người gán nhãn hoặc mô hình auto-label.
3. **Batch QC & Độ đồng thuận (IAA):**
   - Đo độ đồng thuận giữa các annotator/model bằng **`IoU >= ngưỡng chuẩn` (thường 0.7–0.85)** cho bbox/mask và **`Cohen's Kappa`** cho nhãn phân loại.
   - Áp dụng **Human-in-the-Loop (HITL):** Dùng model pre-label trước → tự động lọc các mẫu có confidence thấp hoặc xung đột giữa 2 model đẩy sang hàng đợi cho con người review, giúp tăng tốc gán nhãn 3–5 lần mà vẫn giữ chuẩn Gold Set.
