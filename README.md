# Chia tiền ca Chủ nhật

Ứng dụng chạy hoàn toàn trên trình duyệt (một file `index.html`): nhập ca Chủ nhật, thống kê doanh số và chia tiền từng người vào cuối tháng.

- Dữ liệu được lưu ngay trên thiết bị đang dùng (localStorage của trình duyệt), không gửi đi đâu cả.
- Dữ liệu của nhóm nằm trong trang ở dạng **đã mã hóa bằng mật khẩu** (AES-256 + PBKDF2). Lần đầu mở trên một thiết bị, nhập mật khẩu để nạp dữ liệu vào thiết bị đó. Không có mật khẩu thì chỉ thấy app trống.
- Mỗi thiết bị / trình duyệt lưu dữ liệu riêng, nên nhớ bấm **Sao lưu (Xuất JSON)** định kỳ.
