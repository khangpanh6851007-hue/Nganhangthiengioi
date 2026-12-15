# Ngân Hàng Thiên Giới

Giao diện web mô phỏng ngân khố, tài sản và giao dịch lĩnh xuất.

## Tính năng

- Giao diện tiếng Việt, phong cách Thiên Giới.
- Mô phỏng lĩnh xuất nhiều loại tài sản.
- Các tài sản thông thường hiển thị vô hạn trong bản mô phỏng.
- Linh lực có số dư giới hạn tối đa `999.999.999`; khi lĩnh xuất, số dư linh lực được trừ tương ứng.
- Hạn mức lĩnh xuất mỗi lần và tổng mỗi ngày có thể cấu hình; giá trị `0` biểu thị không giới hạn.
- Nhật ký giao dịch, biên lai, quản lý tài khoản và cấu hình được lưu cục bộ trên trình duyệt.

## Chạy trên máy

1. Đặt tệp HTML ứng dụng ở thư mục gốc của repository và đặt tên là `index.html`.
2. Mở `index.html` bằng trình duyệt hiện đại.

## Triển khai GitHub Pages

1. Đưa `index.html`, `README.md` và thư mục `.github/workflows/` lên repository.
2. Trong GitHub, mở **Settings → Pages**.
3. Chọn **GitHub Actions** làm nguồn triển khai (nếu GitHub yêu cầu).
4. Push lên nhánh `main` hoặc chạy workflow **Deploy to GitHub Pages** thủ công trong tab **Actions**.
5. Sau khi workflow hoàn tất, mở URL GitHub Pages được hiển thị trong phần triển khai của repository.

## Lưu ý quan trọng

Đây là ứng dụng demo phía trình duyệt. Số dư, lịch sử và các giao dịch chỉ được mô phỏng/lưu trên thiết bị hiện tại; ứng dụng không kết nối ngân hàng và không chuyển tiền thật.

Không sử dụng thông tin đăng nhập hoặc OTP được viết cố định trong mã nguồn cho tài khoản thật. Trước khi công khai repository, hãy thay đổi hoặc loại bỏ thông tin xác thực mẫu và không lưu bí mật trong mã HTML/JavaScript phía trình duyệt.
