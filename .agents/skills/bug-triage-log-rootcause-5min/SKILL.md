---
name: bug-triage-log-rootcause-5min
description: Khoanh vùng và xử lý triệt để lỗi code Python, PyTorch shape mismatch, lỗi gọi LLM API, Docker build, hoặc xung đột thư viện trong 5 phút theo quy trình Root-Cause Triage để chống sa lầy debug đêm khuya. Kích hoạt khi học viên gặp Traceback dài, code treo không rõ lý do, kết quả mô hình ra NaN/0%, hoặc lỗi chạy được trên máy này nhưng gãy trên máy khác.
---

# Khoanh vùng & Dứt điểm Lỗi Kỹ thuật Trong 5 Phút (Chống Sa Lầy Debug)

Ngăn chặn tình trạng sửa mò thử-sai hàng giờ đồng hồ vào buổi tối bằng quy trình chẩn đoán có hệ thống.

## Quy trình 4 Bước Cô lập Lỗi Tức thì

1. **Đọc Ngược Từ Gốc (`Bottom-Up Traceback`):**
   - Bỏ qua các khung thư viện trung gian dài dòng; xác định chính xác **dòng code cuối cùng thuộc file của dự án** trước khi văng ngoại lệ và kiểu dữ liệu / `shape` thực tế tại dòng đó.
2. **Tạo Kịch bản Tái hiện Tối thiểu 10 Dòng (`10-Line MRE`):**
   - Nếu lỗi nằm trong pipeline lớn (nạp 1.000 file PDF hay train 10 epoch mất 20 phút mới lỗi), tách riêng hàm nghi ngờ ra 1 lệnh test chạy với **1 mẫu dữ liệu giả lập trong < 2 giây** để kiểm chứng giả thuyết tức thì.
3. **Danh mục 6 "Thủ phạm Thầm lặng" Phổ biến Nhất trong AI:**
   - **Tensor / Array:** Lệch chiều broadcasting `(N, 1)` vs `(N,)`, quên `.to(device)`, quên `model.eval()` hoặc chứa giá trị `NaN/Inf` làm loss nổ.
   - **LLM / JSON:** Model bọc thêm ```json ... ``` quanh chuỗi trả về làm `json.loads()` gãy → chuyển sang dùng Structured Output (`Pydantic` schema).
   - **Biến môi trường:** File `.env` chưa được nạp (`load_dotenv()`) hoặc sai thư mục làm việc hiện tại (`cwd`).
   - **Bất đồng bộ (`async/await`):** Gọi hàm `requests` đồng bộ chặn cứng event loop của `FastAPI` → đổi sang `httpx.AsyncClient`.
   - **Đường dẫn Windows vs Linux:** Ghép chuỗi bằng dấu `\` cứng làm code chạy trên Laptop Windows được nhưng đẩy lên Máy Dev Ubuntu/Docker bị lỗi → luôn dùng `pathlib.Path`.
4. **Khóa Lỗi Vĩnh viễn (`Fix + 1 Regression Test`):**
   - Sau khi sửa xong, viết kèm 1 hàm `test_<ten_loi>()` ngắn cho `pytest` để lỗi đó không bao giờ quay lại khi thành viên khác trong nhóm merge code.
