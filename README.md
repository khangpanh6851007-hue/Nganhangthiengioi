# NGÂN HÀNG THIÊN GIỚI

Ứng dụng web giao diện ngân khố thiên giới, viết bằng HTML, CSS và JavaScript thuần. Dự án chạy trực tiếp trên trình duyệt, không cần cài đặt thư viện hoặc máy chủ backend.

## Tính năng

- Giao diện tiếng Việt, phong cách Thiên Đình và tương thích màn hình điện thoại.
- Màn hình đăng nhập mô phỏng và khu vực ngân hàng.
- Hiển thị, lựa chọn và lĩnh xuất 11 loại tài sản:
  1. Vàng
  2. Kim cương
  3. Mã não
  4. San hô
  5. Ngọc trai
  6. Xu vàng
  7. Tiền thiên giới
  8. Ngân phiếu
  9. Linh thạch
  10. Tiên ngọc
  11. Linh lực (giới hạn hiển thị 999.999.999)
- Trung tâm tài sản: nhận tài sản, định giá, kho dự trữ, đóng băng và mở khóa.
- Công cụ lĩnh xuất nâng cao, người thụ hưởng, lệnh hàng loạt và lịch sử giao dịch.
- Tra cứu mã giao dịch, xuất CSV, sao lưu JSON và in biên lai.

## Chạy trên máy

1. Tải hoặc clone repository.
2. Đặt tệp trang chính tại thư mục gốc với tên `index.html`.
3. Mở `index.html` bằng trình duyệt.

Không cần `npm install` hoặc bước build.

## Triển khai GitHub Pages

1. Đưa `index.html`, `README.md` và thư mục `.github/workflows/` lên nhánh `main`.
2. Trong repository, mở **Settings → Pages**.
3. Ở **Build and deployment**, chọn **GitHub Actions** làm nguồn triển khai.
4. Push commit lên `main` hoặc chạy workflow **Deploy to GitHub Pages** trong tab **Actions**.
5. Sau khi workflow hoàn tất, mở URL GitHub Pages hiển thị trong **Settings → Pages**.

Workflow triển khai nằm tại `.github/workflows/deploy.yml`.

## Lưu ý quan trọng

Đây là ứng dụng minh họa phía trình duyệt. Số dư, giao dịch, đăng nhập và OTP trong phiên bản này không phải dịch vụ ngân hàng thật; không có tiền hoặc tài sản thật được chuyển. Dữ liệu lưu ở trình duyệt có thể bị người dùng chỉnh sửa và không được đồng bộ an toàn giữa các thiết bị. Không sử dụng mật khẩu, OTP hoặc thông tin tài chính thật.

GitHub Pages chỉ lưu trữ nội dung tĩnh; không cung cấp backend, cơ sở dữ liệu bảo mật hoặc xác thực người dùng cho ứng dụng này.
