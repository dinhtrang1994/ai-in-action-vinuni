---
name: github-team-build-workflow
description: Quy trình phối hợp nhóm 3 học viên trên GitHub, viết kiểm thử pytest và đóng gói Docker reproducible cho dự án #build (Tuần 1-6) và thực tập doanh nghiệp Vingroup (Tuần 7-12). Kích hoạt khi khởi tạo repo nhóm, chia nhánh Git, tạo Pull Request, giải quyết xung đột code, viết unit test, hoặc đóng gói Dockerfile/docker-compose.
---

# Quy trình Làm việc Nhóm GitHub & Đóng gói Docker (`#build` & Thực chiến)

Phục vụ dự án nhóm 3 học viên (chiều, tối và cuối tuần qua GitHub/Discord) và giai đoạn thực chiến tại doanh nghiệp đối tác.

## 1. Cấu trúc Repo Chuẩn cho Nhóm 3 Người
```text
project-name/
├── src/                  # Mã nguồn chính chia theo module rõ ràng (để 3 người ít đụng file nhau)
├── tests/                # Unit tests & integration tests (pytest)
├── evals/                # Tập test benchmark & script chấm điểm mô hình
├── configs/              # Cấu hình YAML/JSON (model name, chunk_size, top_k...)
├── .env.example          # Mẫu biến môi trường (KHÔNG chứa key thật)
├── pyproject.toml        # Khai báo dependencies chuẩn (uv / pip)
├── Dockerfile            # Đóng gói ứng dụng
├── docker-compose.yml    # Chạy trọn bộ App + DB/VectorDB bằng 1 lệnh
└── README.md             # Kiến trúc, hướng dẫn chạy 3 bước & bảng kết quả Benchmark
```

## 2. Quy ước Git Nhóm Không Xung đột
- Không push thẳng lên `main`. Mỗi tính năng tạo nhánh ngắn: `feat/<ten-thanh-vien>-<tinh-nang>` hoặc `fix/<mo-ta>`.
- Trước khi tạo Pull Request (PR):
  1. Kiểm tra tuyệt đối không lộ `.env`, API key hay file dữ liệu nặng (`git status`, `git diff`).
  2. Chạy `pytest` đảm bảo các hàm cốt lõi không bị gãy.
  3. Viết mô tả PR ngắn gọn: *Làm gì → Cách test → Ảnh chụp / chỉ số Eval thay đổi (nếu có)*.

## 3. Nguyên tắc Demo Không Lỗi (Zero-Crash Demo)
- Luôn có `docker-compose up --build` hoặc script khởi chạy chuẩn cùng file `.env.example` rõ ràng để mentor/giám khảo chạy lại được dễ dàng.
- Có cơ chế fallback/timeout và dữ liệu mẫu cache sẵn phòng trường hợp Wi-Fi hội trường chập chờn hoặc LLM API bên thứ ba bị quá tải (`HTTP 429`) đúng lúc thuyết trình.
