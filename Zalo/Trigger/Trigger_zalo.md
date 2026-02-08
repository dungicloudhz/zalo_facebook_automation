# Trigger
`Lắng nghe sự kiện đến trên Zalo cá nhân (multipart users).`

![](../images/trigger.png)

# Credentials account
- **Zalo Credentials hoặc Select a custom credentials ID**: dùng credential hoặc session đã lưu để đăng nhập Zalo

# Trigger On gồm các sự kiện

- **User Messages**: tin nhắn chat riêng.
- **Group Messages**: tin nhắn nhóm chat.
- **Group Event**: một vài sự kiện xảy ra trong nhóm.
- **Friend Event**: sự kiện kết bạn, lời mời.
- **Undo**: ai đó thu hồi tin nhắn.
- **Typing**: ai đó đang soạn tin.
- **Reaction**: ai đó thả cảm xúc.
- **Seen Message**: ai đó đã xem tin nhắn.

# Parameters Message Event
- **Media Debounce**: Gộp nhiều ảnh/video gửi cùng lúc thành 1 sự kiện
    - Khi ai đó gửi 10 ảnh cho bạn 1 lần, thay vì nhận 10 sự kiện nó sẽ gộp thành 1.
    - Bổ sung trường `href_photo`, `href_video` trong `{ content }`
    - Chời tối đa 10s, không thể Execute step (mạn yếu, video nặng sẽ bỏ qua và thành sự kiện lẻ)
- **Use Filtered Output**: Chuẩn hóa kết quả để dễ dùng
    - Thêm trường `{ filter }` đã lọc dữ liệu text, href, href_photo, href_video.
    - `chat.photo`: lọc url, title.
    - `chat.video`: lọc url, title.
    - `chat.recommended`: danh thiếp: phone, qrCodeUrl, uid, thumb.
    - `chat.location`: vị trí: description, latitude, longitude, href
- **Filtering Thread IDs**: Lọc theo thread ID (không thể Execute step)
    - **Allowed Thread IDs**: Chỉ nhận tin nhắn từ các thread ID (phân cách bằng dấu phẩy). Để trống = lắng nghe tất cả.
    - **Blocked Thread IDs**: Bỏ qua tin nhắn tư các thread ID này (phân cách bằng dấu phẩy).
- **Filtering Keyword**: Lọc `message` theo từ khóa (không thể Execute step)
    - **Listen Only Keywords**: Chỉ nhận tin nhắn chứa ít nhật một trong các tư khóa này (phân cách bằng dấu phảy, ít nhất 2 ký tự)
    - **Ignore Keywords**: Bỏ qua tin nhắn chứa bất kỳ từ khóa nào trong danh sách này (phân cách bằng dầu phẩy, ít nhất 2 ký tự)
- **Continue On Login Fail**: không làm dừng workflow nếu có 1 trigger login fail (báo qua telegram)
    - **Telegram Bot Token**: Bot token (để trống nếu credential đã có)
    - **Telegram Chat ID**: ID nhóm chat (để trông nếu credential đã có)
- **Self Listen (bắt buộc)**: Nhận sự kiện do chính bạn thực hiện.
    - **Self Message Only**: chỉ nhận sự kiện User/Group Message (không thể Execute step)
- **Auto Restart (Hours)**: Tự động khởi động lại kết nối sau mỗi x giờ giúp ổn định (0=tắt, không khởi động lại workflow/n8n)

# Hướng dẫn
1. Chọn đúng Trigger On cần lắng nghe.
2. Cấu hình các tuy chọn lọc/điều kiện nếu cần.
3. Test trigger với dữ liệu mẫu để kiểm tra output.
4. Video hướng dẫn đầy đủ: [Youtube](https://www.youtube.com/watch?v=QaZLVxSRlQ0&feature=youtu.be)