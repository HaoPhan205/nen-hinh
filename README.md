# Nén hình

Web app nén ảnh hàng loạt chạy hoàn toàn trong trình duyệt. Ảnh không được tải lên máy chủ nào.

- Chọn hoặc kéo cả thư mục ảnh vào, app quét luôn các thư mục con
- Xuất JPEG, WebP hoặc PNG, chỉnh chất lượng và cạnh dài tối đa
- PNG được giảm số màu khi hạ chất lượng (UPNG.js), mức 100 giữ nguyên chi tiết
- Nhận cả file PDF: mỗi trang thành một ảnh theo DPI chọn (72 đến 300), nén cùng cài đặt (pdf.js)
- Tải từng ảnh hoặc tải tất cả thành ZIP giữ nguyên cấu trúc thư mục, trang PDF nằm trong thư mục mang tên file

## Chạy thử

Đây là một trang tĩnh duy nhất (`index.html`), không cần bước build. Mở trực tiếp bằng trình duyệt hoặc chạy:

```sh
npx serve .
```

## Triển khai

Import repo này vào Vercel với preset **Other**, để trống Build Command và Output Directory.
