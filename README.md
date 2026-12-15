# NGÂN HÀNG THIÊN GIỚI

**Bản website tĩnh – cấu hình GitHub Pages 2026**

Website giao diện tiếng Việt theo chủ đề Thiên Giới, chạy trực tiếp trên trình duyệt.

## Thành phần

- `index.html` – trang chủ website.
- `.github/workflows/deploy.yml` – tự động triển khai lên GitHub Pages khi có thay đổi trên nhánh `main`.
- `README.md` – hướng dẫn cài đặt và triển khai.

> Lưu ý: Đây là website frontend tĩnh. Dữ liệu lưu trên trình duyệt bằng `localStorage`; không phải hệ thống ngân hàng thật, không xử lý tiền hoặc giao dịch tài chính thật.

## Cài đặt lên GitHub

1. Tạo một repository mới trên GitHub.
2. Đưa file website vào thư mục gốc repository và đặt tên chính xác là `index.html`.
   - Nếu đang dùng bản tải xuống có tên `index_vo_thuong_chua_te_1000000.html`, hãy đổi tên thành `index.html`.
3. Đưa `README.md` vào thư mục gốc.
4. Tạo đúng đường dẫn `.github/workflows/deploy.yml` và thêm nội dung workflow đi kèm.
5. Commit và push lên nhánh `main`.

## Bật GitHub Pages

1. Mở repository trên GitHub.
2. Chọn **Settings → Pages**.
3. Trong **Build and deployment → Source**, chọn **GitHub Actions**.
4. Mở tab **Actions** để theo dõi tiến trình triển khai.
5. Khi workflow hoàn tất, địa chỉ website sẽ hiển thị trong phần triển khai GitHub Pages.

## Cập nhật website

Mỗi lần cập nhật `index.html` rồi push lên nhánh `main`, GitHub Actions sẽ tự động triển khai phiên bản mới.

## Sao lưu dữ liệu

Dữ liệu được lưu trong trình duyệt hiện tại. Hãy dùng chức năng xuất dữ liệu của website (nếu có) và lưu bản sao riêng. Xóa dữ liệu trình duyệt hoặc đổi thiết bị có thể khiến dữ liệu local không còn khả dụng.

## Cấu hình triển khai

Workflow sử dụng các GitHub Actions chính thức:
- `actions/checkout@v6`
- `actions/configure-pages@v5`
- `actions/upload-pages-artifact@v4`
- `actions/deploy-pages@v4`

Tham khảo hướng dẫn chính thức: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
