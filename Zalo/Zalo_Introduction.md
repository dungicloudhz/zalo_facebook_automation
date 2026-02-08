# Zalo User
- `Sử dụng phiên login website để đăng nhập và tự động hóa. Nếu đăng nhập lại vào website cookies cũ sẽ hết hạn`.
- `Bộ cung cụ này mô phỏng các chức năng của phiên bản làm web và không thể đăng bài, đăng video.`

**Nhóm Zalo (unofficial) gồm Zalo User, Zalo Trigger và các credential liên quan.**

# Tính năng chính
- Trigger nhận sự kiện đến, bổ sung `filter` đã lọc sự kiện để xử lý nhanh hơn.
- Gửi tin nhắn, phản ứng, gửi link, danh thiếp, bank card
- Upload và gửi file đính kèm (ảnh, video, file)
- Quản lý bạn bè và tài khoản cá nhân
- Quản lý nhóm, thành viên, ghi chú, link nhóm
- Sticker, Pool, Tag, Catalog / Product
# Expression Credential
- Bật `Select a custom credentials ID` để thay thế cho Zalo Credentials truyền thống.
- Truyền `{{ userId }}` để sử dụng.
- Giúp giảm số lượng nút trùng lặp.
# Media Debounce Trigger
- Gồm sự kiện gửi nhiều ảnh thành 1 giúp dễ sử lý cho chatbot
# Credential account
- **Zalo User API Credential**: dùng cho Zalo User và Zalo Trigger.
- **n8n API Credential**: bắt buộc cho đăng nhập QR.
