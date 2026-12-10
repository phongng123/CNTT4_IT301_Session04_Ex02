# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Chọn menu |Lựa chọn (str, "1"–"5") |Chạy chức năng hoặc thoát |Khác 1–5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
|1. Nhập tiền gửi & lãi suất |Tiền gửi (str $\rightarrow$ int, 1.000.000–10.000.000.000), lãi suất (str $\rightarrow$ int bps, 0–20%/năm, tối đa 2 số lẻ) |Đã lưu: gửi <tiền>, lãi <lãi>%/năm |Sai tiền/lãi: Lỗi: <thông báo từ parse_money / parse_rate> |
|2. Số dư sau n tháng |Số tháng (str $\rightarrow$ int, 1–600) |Sau <n> tháng: <số dư> |Chưa nhập mục 1: Chưa nhập tiền gửi và lãi suất (chức năng 1), sai tháng: Lỗi: Số tháng phải là số nguyên từ 1 đến 600 |
|3. Số tháng đạt mục tiêu |Tiền mục tiêu (str $\rightarrow$ int) |Cần <k> tháng để đạt <tiền>. (0 nếu đã đạt) | Chưa nhập mục 1: Chưa nhập tiền gửi và lãi suất (chức năng 1). Lãi tháng = 0: Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu. > 600 tháng: Lỗi: Cần hơn 600 tháng để đạt mục tiêu |
|4. Bảng số dư cuối năm |Số năm (str $\rightarrow$ int, 1–50) |Từng dòng Năm <i>: <số dư> |Chưa nhập mục 1: Chưa nhập tiền gửi và lãi suất (chức năng 1). Sai năm: Lỗi: Số năm phải là số nguyên từ 1 đến 50 |
|5. Thoát |Không có |Cảm ơn quý khách đã sử dụng dịch vụ Techcombank! |Không có |

## 2. Luồng chương trình
- Ban đầu chưa có dữ liệu nên tien_gui = None, lai_bps = None
- Vòng while True in menu và chờ chọn 1–5
- Chọn 5 thì in câu chào rồi thoát vòng lặp
- Chọn 1 thì gọi parse_money và parse_rate, lưu lại nếu đúng, sai thì in Lỗi: ... rồi quay lại menu
- Chọn 2, 3, 4 mà chưa có tien_gui hoặc lai_bps thì báo Chưa nhập tiền gửi và lãi suất (chức năng 1). Có rồi thì nhập tham số, gọi hàm trong tiet_kiem.py, in kết quả; nếu dính ValueError thì in Lỗi: ... và chạy tiếp
## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after |so_thang <= 0 -> trả so_du |Gọi balance_after(so_du_moi, lai_bps, so_thang - 1) |so_thang giảm dần về 0 |
| months_to_reach |so_du >= muc_tieu -> trả thang; thang >= 600 -> báo quá 600 tháng; lai <= 0 -> báo không tăng |Gọi tiếp với so_du + lai và thang + 1 |Lãi bằng 0 dừng ngay; lãi dương thì tiền tăng dần, tháng tăng 1 tới lúc đạt mục tiêu hoặc chạm 600 |
| yearly_table |so_nam <= 0 -> trả |Lấy số dư sau 12 tháng ghép với yearly_table(..., so_nam - 1) |so_nam giảm dần về 0 |

## 4. Độ sâu đệ quy và giới hạn 600 tháng
- months_to_reach gọi tối đa 600 tầng (601 khung gọi tính cả lần đầu)
- Mặc định Python giới hạn độ sâu đệ quy khoảng 1000 tầng, chặn ở 600 tháng giúp tránh tràn ngăn xếp (RecursionError) khi lãi suất thấp hoặc mục tiêu quá cao