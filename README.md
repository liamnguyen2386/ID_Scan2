# ID Scan (Google Sign-In, không máy chủ)

Triển khai: đẩy toàn bộ thư mục này lên repository PUBLIC trên GitHub, bật GitHub Pages (Settings → Pages → main / root).

## Cấu hình Google Cloud (một lần, do nhà phát hành thực hiện)
1. console.cloud.google.com → tạo dự án mới. Ghi lại Project number (điền vào APP_ID).
2. APIs & Services → Library → bật: Google Sheets API, Google Drive API, Google Picker API.
3. OAuth consent screen: loại External; điền tên ứng dụng, logo, email hỗ trợ, URL chính sách quyền riêng tư (https://<tài khoản>.github.io/<repo>/privacy.html). Scopes: `.../auth/drive.file` và `.../auth/userinfo.email`. Trong lúc thử nghiệm, thêm email thử vào Test users; khi phát hành chuyển sang In production và gửi xác minh thương hiệu.
4. Credentials → Create credentials → OAuth client ID → Web application. Authorized JavaScript origins: https://<tài khoản>.github.io. Dán Client ID vào `config.js`.
5. Credentials → Create credentials → API key; giới hạn theo HTTP referrer (https://<tài khoản>.github.io/*) và chỉ cho Google Picker API. Dán vào `API_KEY`.
6. Thay `DAN_EMAIL_LIEN_HE` trong `privacy.html`.

## Cách dùng
- Quản trị viên: đăng nhập Google → nhập tên công ty → "Tạo Google Sheets". Dùng "Mời người quét" để chia sẻ tệp theo email.
- Người quét: đăng nhập Google → "Chọn tệp được chia sẻ" → chọn tệp "ID Scan – …".
- Sau khi sửa/xóa dòng thủ công trong sheet tháng, quản trị viên bấm "Lập lại chỉ mục".
