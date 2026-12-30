---
name: rapid-ui-demo-streamlit-gradio
description: Dựng giao diện Web Demo AI chuyên nghiệp, trực quan chuẩn doanh nghiệp trong 30 phút bằng Streamlit, Gradio hoặc FastAPI + HTML/Tailwind gọn nhẹ cho dự án #build. Kích hoạt khi nhóm cần làm giao diện chatbot streaming, hiển thị trích dẫn nguồn RAG, bảng điều khiển chỉ số Benchmark/Latency, hoặc trang demo sản phẩm AI chống sập mạng khi thuyết trình trước giảng viên và doanh nghiệp Vingroup.
---

# Dựng Nhanh Giao diện Demo AI Ấn tượng trong 30 Phút (Zero-Crash Demo UI)

Trong dự án `#build` 6 tuần, giám khảo và doanh nghiệp đánh giá cao sản phẩm **nhìn thấy được, tương tác mượt, minh bạch nguồn dữ liệu và có số liệu đo lường trực tiếp trên màn hình**. Tránh mất nhiều ngày sa lầy vào CSS/React phức tạp khi chưa hoàn thiện lõi AI.

## 1. Bố cục "3 Cột Chuẩn Thuyết Trình Doanh Nghiệp"
Khi dựng giao diện bằng `Streamlit` hoặc `Gradio`, luôn thiết kế sẵn 3 vùng thông tin giúp người chấm hiểu ngay chiều sâu kỹ thuật:
1. **Thanh bên (Sidebar — Cấu hình & Minh bạch hệ thống):**
   - Chọn chế độ/model, thanh trượt `top_k` / `temperature`, nút nạp dữ liệu mẫu **1-Click Sample Query** (giúp giám khảo bấm thử ngay không cần nghĩ câu hỏi!).
2. **Khung chính (Main Panel — Trải nghiệm AI mượt mà):**
   - Luồng trả lời trực tiếp (**Streaming text**), hộp xổ xuống (**Expander: Nguồn trích dẫn & Độ tin cậy / Tool Calls đã gọi**) để chứng minh hệ thống không bịa đặt.
3. **Thanh chỉ số thực thi (Telemetry Strip / Tab Benchmark):**
   - Hiển thị ngay dưới mỗi câu trả lời: `⏱️ Độ trễ: 1.2s | 🔢 Token: 420 | 💰 Chi phí ước tính: ~12đ | ✅ Trạng thái Guardrail: An toàn`, kèm 1 tab nhỏ hiển thị bảng kết quả chấm bộ Golden Test Set.

## 2. Chế độ Bảo hiểm Thuyết trình (`DEMO_FALLBACK_CACHE`)
Luôn tích hợp sẵn cờ `USE_DEMO_CACHE=true/auto` cho 3–5 kịch bản demo đinh:
- Bình thường gọi API thật theo thời gian thực.
- Nếu Wi-Fi hội trường rớt hoặc API bên thứ ba trả lỗi `429 / Timeout` quá 8 giây lúc đang đứng thuyết trình, tự động chuyển mượt sang kết quả thực nghiệm đã ghi nhận sẵn (kèm thông báo nhỏ rõ ràng, trung thực) để buổi báo cáo của nhóm không bao giờ bị đứng hình.
