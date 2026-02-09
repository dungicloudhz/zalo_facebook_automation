# Trigger Notification & Messenger
`Lắng nghe tin nhắn Messenger và thông báo Facebook cá nhân`
`Trigger → Notification & Messenger`
# Credentials account
- **Facebook User API Credential**: dùng để đăng nhập tài khoản Facebook
# Trigger On
- **Message**: Tin nhắn đến Messenger cá nhân  
- **Reply**: Tin nhắn trả lời đến Messenger cá nhân  
- **Typing**: Ai đó đang soạn tin  
- **Read Receipt**: Đã đọc tin nhắn  
- **Unsend**: Thu hồi tin nhắn  
- **Reaction**: Thả cảm xúc  
- **Presence**: Thay đổi trạng thái online/offline
# Parameters Message Event
- **Proxy**: proxy đăng nhập nếu cần (nên trùng với proxy đã dùng để lấy cookies).
- **Self Listen**: lắng nghe sự kiện do chính bạn thực hiện.
- **Auto Mark Read**: tự động đánh dấu đã đọc (khuyến nghị tắt khi test).
- **Reconnect Base Delay (s)**: thời gian chờ trước khi thử reconnect.
- **Auto Restart(h)**: tự kết nối lại nếu quá lâu không có event (0 = tắt).
- **Max Relogin Per Hour**: giới hạn số lần relogin để tránh checkpoint.
# Notifications
- **Enable Notifications**: bật lắng nghe thông báo đến tài khoản.
- **Ignore Types**: bỏ qua một số loại thông báo.
- **Interval (m)**: chu kỳ kiểm tra thông báo.
- **Count**: số lượng thông báo tối đa cần lấy.
- **Lookback Minutes**: lấy thông báo xong X phút gần nhất.
- **Filter Tokens (comma separated)**: để trống.
- **Doc ID (Optional)**: để trống.
# Lưu ý
- Chat riêng 1-1 mã hóa đầu cuối nên không hoạt động.
- Hạn chế spam để tránh checkpoint.
- Trigger có 2 output: `messager` và `notification` để tách luồng xử lý.
# Hướng dẫn 
1. Chọn Trigger On và cấu hình tùy chọn cần thiết.
2. Kích hoạt workflow để bắt đầu lắng nghe.
3. Gửi thử tin nhắn/notification để kiểm tra output.