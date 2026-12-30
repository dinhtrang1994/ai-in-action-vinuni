# AI in Action 2027 — VinUni & Vingroup Workspace

> [!IMPORTANT]
> **🔔 Nhắc việc chờ hoàn tất:** Trước khi bước vào bài **RAG / AI Agent & chấm Benchmark Evals**, nhớ mở mục **Plugins** của Antigravity để điền **`Arize API Key` (`ak-...`)** cho plugin **Arize AX** (lấy miễn phí 1 phút tại https://app.arize.com/ → *Settings → API Keys → `+ New API Key`*).

Không gian học tập & thực chiến 12 tuần (Chuẩn năng lực **SFIA L3–L4 hướng L5**):

- **`01_labs/`**: Bài thực hành hàng ngày (14:00 – 18:00, Tuần 1–6). Antigravity tự động chạy **Chế độ Gia sư Socratic** (`ai-lab-socratic-tutor`).
- **`02_build_project/`**: Dự án nhóm 3 người `#build` (chiều, tối & cuối tuần). Antigravity chạy **Chế độ Kỹ sư AI Thực chiến** (`rag-agent-eval-playbook`, `github-team-build-workflow`, `ai-product-prd-ethics`).
- **`03_midterm_notes/`**: Hệ thống hóa công thức, code mẫu & câu hỏi ôn **Thi giữa kỳ Tuần 6**.
- **`04_internship/`**: Ghi chú kỹ thuật cá nhân trong 6 tuần thực chiến doanh nghiệp *(Tuân thủ tuyệt đối NDA — không lưu dữ liệu mật công ty)*.

## Bộ 9 Skills Chuyên sâu Đã Cài Sẵn (`.agents/skills/`)

| STT | Tên Skill | Dùng cho giai đoạn / tác vụ nào? |
| :-: | :--- | :--- |
| 1 | `ai-lab-socratic-tutor` | Gia sư hướng dẫn làm **Lab chiều 14h–18h** (giảng bản chất, gợi ý, review code, không làm hộ trắng trơn). |
| 2 | `vinuni-lms-midterm-exam-prep` | Tóm tắt bài giảng **LMS buổi sáng 9h–13h** thành Cheat-sheet + tạo **đề thi thử Giữa kỳ Tuần 6** có `pytest` chấm điểm. |
| 3 | `rag-agent-eval-playbook` | **Track AI Application & `#build`:** Dựng LLM API, Hybrid RAG, AI Agents & bộ **Benchmark / Evals chuẩn L4**. |
| 4 | `ai-data-pipeline-vectordb-mlops` | **Track AI Infrastructure & Data:** ETL chống Data Leakage, SQL/`pgvector`/Qdrant/Chroma, caching Redis, MLOps FastAPI. |
| 5 | `ai-product-prd-ethics` | **Track AI Business & Product:** Viết 1-Page AI PRD, tính ROI/token cost, Đạo đức AI & kịch bản **Live Demo 5 phút**. |
| 6 | `cv-multimodal-annotation-qc` | **Computer Vision, Multimodal & Robotaxi/Robotics:** OpenCV/PyTorch/YOLO, SOP gán nhãn 2D/3D, Gold Set, Batch QC & HITL. |
| 7 | `llm-finetuning-colab-gpu` | **Chuẩn L4–L5:** Tinh chỉnh LLM (**LoRA / QLoRA**) trên Google Colab / Dev Server GPU, chống tràn VRAM & tự lưu checkpoint. |
| 8 | `github-team-build-workflow` | Làm việc **nhóm 3 người trên GitHub** (chia nhánh, PR, `pytest`) & đóng gói `Dockerfile` / `docker-compose` demo không lỗi. |
| 9 | `remote-dev-server-ssh-tmux` | Vận hành mượt **Laptop Hà Nội ↔ Máy Dev TP.HCM** qua `Tailscale`, `Remote-SSH`, Port Forwarding & giữ code chạy bất tử với `tmux`. |

## Kích hoạt nhanh môi trường Python (trên ổ `D:`, tiết kiệm ổ `C:`)
```powershell
D:\Ai\VIN` UNI\AI_In_Action_2027\.venv\Scripts\Activate.ps1
pytest --version
jupyter lab
```
