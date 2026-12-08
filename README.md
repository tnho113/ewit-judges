# judges.mlwit.edu.vn

Trang nhúng web app **Phiếu chấm thi** (Apps Script) dưới tên miền E-WIT.

- Giám khảo mở `https://judges.mlwit.edu.vn/?khoa=MÃ_KHÓA&k=MÃ_LINK` → trang này nhúng `EXEC?khoa=…&k=…`.
- **Không** đặt tham số tên `c` hoặc `sid` khi gọi web app: Google giữ riêng hai tên này, dùng sẽ báo "không thể mở tệp".
- `EXEC` = link /exec của **web app trung tâm** (gắn vào file "EWIT – Danh bạ kỳ thi"); mọi khóa dùng chung.
- Thêm khóa mới **không cần sửa repo**: người vận hành chạy menu "Đăng ký khóa" trong file chấm thi.
- Đổi web app / chuyển tài khoản: chỉ sửa biến `EXEC` trong `index.html`.
- `CNAME` giữ tên miền cho GitHub Pages.
- Trang không chứa dữ liệu, không lưu gì; mọi điểm vẫn ghi vào Google Sheets qua Apps Script.
