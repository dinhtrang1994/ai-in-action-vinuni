---
name: llm-finetuning-colab-gpu
description: Huấn luyện và tinh chỉnh mô hình AI/LLM (Fine-tuning với LoRA, QLoRA, PEFT, TRL, HuggingFace Transformers) trên Google Colab, Kaggle hoặc Máy Dev Server GPU từ xa. Kích hoạt khi học viên cần chuẩn bị dataset JSONL Instruction/SFT, fine-tune LLM/Vision model, xử lý lỗi tràn bộ nhớ CUDA Out of Memory (OOM), hoặc thiết lập lưu checkpoint chống mất bài trên Colab/Cloud GPU.
---

# Tinh chỉnh Mô hình (LoRA / QLoRA Fine-tuning) & Tối ưu Cloud GPU

Phục vụ chuẩn năng lực **SFIA L4–L5** (*"fine-tuning LLM cho lĩnh vực cụ thể; xây dựng dataset, benchmark và đánh giá mô hình"* — Trang 4 Sổ tay 20K) trên tài nguyên Cloud / Google Colab hoặc Máy Dev Server ở TP.HCM.

## 1. Khi nào Prompt/RAG, khi nào mới Fine-tune?
- **Ưu tiên Prompt Engineering + Structured Output + RAG trước** khi bài toán cần tri thức cập nhật liên tục và trích dẫn nguồn.
- **Chỉ Fine-tune (LoRA/QLoRA)** khi cần: ép giọng văn/định dạng chuyên ngành cực kỳ nghiêm ngặt, giảm độ dài system prompt để hạ chi phí/độ trễ suy luận, hoặc dùng mô hình nhỏ (1.5B–8B) chạy nội bộ đạt chất lượng tiệm cận mô hình lớn trên tác vụ hẹp.
- **Luôn có Baseline trước khi train:** Chấm điểm mô hình gốc (`Zero-shot / Few-shot`) trên tập Test cố định trước → sau khi LoRA fine-tune phải chứng minh điểm số tăng thực chất trên cùng tập Test đó.

## 2. Chuẩn bị Tập dữ liệu SFT / Instruction (`.jsonl`)
- Mỗi mẫu tuân thủ đúng `chat_template` gốc của dòng mô hình (Qwen, Llama, Gemma...); kiểm tra kỹ token kết thúc câu (`EOS token`) để mô hình không sinh chữ lặp vô tận sau khi train.
- Loại bỏ mẫu trùng lặp (deduplication), mẫu quá dài vượt `max_seq_length`, và kiểm tra chéo đảm bảo **0% câu hỏi tập Test bị lọt vào tập Train**.

## 3. Công thức Chống Tràn VRAM (`CUDA Out of Memory`) & Chống Mất Bài trên Colab
1. **Tiết kiệm VRAM tối đa (chạy vừa GPU 12GB–16GB như T4/RTX 3060/4060):**
   - Nạp 4-bit (`QLoRA` với `nf4` + double quantization), bật `gradient_checkpointing=True`.
   - Giữ `per_device_train_batch_size` nhỏ (`1` hoặc `2`) và bù lại bằng `gradient_accumulation_steps` (`8` hoặc `16`) để vẫn giữ `effective_batch_size = 16`.
   - Dùng `bf16=True` (trên GPU Ampere trở lên như RTX 30xx/40xx/A100/L4) hoặc `fp16=True` (trên Colab T4).
2. **Không bao giờ mất kết quả khi Colab ngắt kết nối:**
   - Mount Google Drive (hoặc đẩy lên HuggingFace Hub *private* repo) và đặt `save_strategy="steps"`, `save_steps=100`, `save_total_limit=2` kèm khả năng `resume_from_checkpoint=True`.
   - Chỉ lưu **trọng số Adapter LoRA** (~20–150 MB) thay vì lưu nguyên mô hình gốc nhiều GB mỗi lần checkpoint.
