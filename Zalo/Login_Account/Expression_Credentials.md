# Expression Credentials
*Credential của n8n chỉ là cách lưu trữ, không nhất thiết phải sử dụng nó, nút Zalo này sẽ tối ưu cách sử dụng thông tin xác thực.*

*Cho phép expression truyền `{{ userID }}`, {{ phone }} để login Zalo.*

# Khi nào nên dùng
- Quản lý nhiều tài khoản Zalo trong cùng workflow.
- Cần gửi/đọc dữ liệu luân phiên theo danh sách tài khoản.
- Muốn giảm số lượng node trùng lặp chỉ vì khác credential.

# Hướng dẫn
- Đăng nhập Zalo bằng node `Login Account → get QR Code` để tạo Zalo Credentials như bình thường.
- Hãy bật `Telegram Notification` để nhận thông báo lưu trữ.
- Lưu ý nếu: n8n API
    - Hoạt động: có 1 Credentials Zalo được lưu.
    - Lỗi: không lưu Credentials, cần xem log hoặc thông báo telegram báo **Đã lưu Custom Id?** nếu bạn có thì bạn có thể sử dụng theo hướng dẫn bên dưới.

# Ví dụ
1. Bật `Select a custom credential by ID` ở node Zalo User bất kì.
2. Trường `👤 User ID or Phone to login Zalo` sẽ hiển thị, chọn tài khoản có sẵn hoặc nhập expression (khuyên dùng) bằng `userId` hoặc `phone`.
3. Bạn vẫn cần phải chọn `👤 Credential to login Zalo` vì n8n không cho để trống (nếu chưa có thì hãy `Create New` và tạo đại với giá trị ảo).
4. Test thử nhé.

# Thực tế sử dụng:
- Khi nhận sự kiện từ `Trigger` → `Send Message`
- Tại `Send message` bật `Select a custom credential by ID`
- Tại `👤 User ID or Phone to login Zalo` đến `{{ $json._userId }}` `(không để trống Credential..)`
# Lưu ý
- Khi bật `Select a custom credential by ID`, credential mặc định sẽ luôn bỏ qua.
- Expression chỉ hoạt động nếu `userId` hoặc `phone` đã được lưu từ session trước đó
- Vẫn hoạt động ổn định khi bạn login lại trong hầu hết các trường hợp sử dụng Custom Credential.