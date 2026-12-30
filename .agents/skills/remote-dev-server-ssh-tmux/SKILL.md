---
name: remote-dev-server-ssh-tmux
description: Thiết lập, vận hành và gỡ lỗi mô hình làm việc Hybrid giữa Laptop mỏng nhẹ ở Hà Nội và Máy Dev Server mạnh ở TP.HCM (qua Tailscale, OpenSSH, VS Code / Antigravity Remote-SSH, Port Forwarding và tmux). Kích hoạt khi người dùng cần kết nối máy ở nhà, chạy code không bị ngắt khi rớt Wi-Fi, mở JupyterLab/FastAPI/Docker từ máy TP.HCM lên trình duyệt Laptop, hoặc sửa lỗi mất kết nối SSH/Tailscale/treo cổng.
---

# Vận hành Hybrid: Laptop (Hà Nội) ↔ Máy Dev Server (TP.HCM)

Skill này tối ưu hóa mô hình học tập đặc thù: **Laptop tại VinUni (16GB RAM, gọn nhẹ)** đóng vai trò giao diện điều khiển & dự phòng đi thi, còn **Máy Dev Server tại TP.HCM** gánh toàn bộ tác vụ nặng (Docker, Vector DB, PyTorch, RAG/Agent, Local LLM) qua mạng riêng mã hóa **Tailscale**.

## 1. Quy tắc "Không Bao Giờ Chết Giữa Chừng" với `tmux`
Wi-Fi tại giảng đường lớn (C401/E402) hoặc khi gập laptop di chuyển từ VinUni về The Pavilion sẽ làm đứt kết nối SSH. Mọi tác vụ chạy quá 30 giây trên máy TP.HCM (train model, nạp embedding, chạy FastAPI/Jupyter) **phải chạy bên trong `tmux`**:

```bash
# Tạo hoặc vào lại phiên làm việc tên "vinuni" trên máy Dev TP.HCM
tmux new -A -s vinuni

# Tách khỏi phiên (code vẫn chạy ngầm 24/7 dù tắt Laptop): nhấn Ctrl+B rồi nhấn phím D
# Xem danh sách phiên đang chạy:
tmux ls
```

## 2. Mở Web / JupyterLab / FastAPI từ Máy TP.HCM lên Trình duyệt Laptop Hà Nội
Luôn bind dịch vụ vào `127.0.0.1` (hoặc IP Tailscale `100.x.y.z`, **không mở port `0.0.0.0` ra Internet công cộng**) rồi chuyển tiếp cổng qua SSH:

```powershell
# Chạy trên PowerShell của Laptop Hà Nội để nối cổng 8888 (Jupyter) và 8000 (FastAPI) từ máy nhà:
ssh -L 8888:127.0.0.1:8888 -L 8000:127.0.0.1:8000 <user>@<ten-hoac-ip-tailscale-may-nha>
```
Sau đó mở trình duyệt trên Laptop gõ `http://localhost:8888` hoặc `http://localhost:8000/docs` mượt như chạy ngay trên máy!

## 3. Cây Chẩn đoán & Khắc phục Sự cố Từ xa Trong 2 Phút

```text
Không kết nối được SSH vào máy Dev TP.HCM?
├── Bước 1: Kiểm tra biểu tượng Tailscale trên Laptop đã Connected chưa?
│   └── Xem trạng thái máy nhà trong danh sách Tailscale Machines (Online hay Offline?)
├── Bước 2: Nếu máy nhà báo Offline trên Tailscale:
│   ├── Kiểm tra điện/mạng nhà (qua app ổ cắm Wi-Fi thông minh)
│   └── Nếu máy nhà bị treo cứng → dùng app ổ cắm Wi-Fi tắt nguồn 10 giây rồi bật lại (nhờ BIOS AC Power On + Tailscale Unattended Mode, máy sẽ tự lên mạng lại sau ~2 phút)
├── Bước 3: Nếu máy nhà Online nhưng cổng 8000/8888 báo "Address already in use":
│   └── Vào SSH gõ: lsof -i :8000 (Linux) hoặc netstat -ano | findstr :8000 (Windows) để tắt tiến trình cũ bị kẹt
└── Bước 4: Đang ở phòng thi / mất hẳn mạng ra ngoài:
    └── Chuyển ngay sang chạy local bằng môi trường D:\Ai\VIN UNI\AI_In_Action_2027\.venv trên Laptop (đã cài sẵn trọn bộ Python/PyTorch/Sklearn/Jupyter/Pytest)!
```
