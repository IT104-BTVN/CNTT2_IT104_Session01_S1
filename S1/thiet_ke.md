# Kế hoạch trang (điền trước khi viết mã)

## Dàn ý

- Tiêu đề lớn nhất: Bí kiếp sưu tầm card hay nhất mọi thời đại
  - Mục lớn 1: Những quy tắc cần nắm
    - Mục con: Kinh nghiệm giao dịch lần đầu
  - Mục lớn 2: Các bước check card từ người nhượng
  - Mục lớn 3: Danh sách đen giới bo góc

## Bảng tự kiểm (ít nhất 4 dòng)

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Đọc riêng tiêu đề ra đúng dàn ý đã thiết kế, không nhảy cấp | Thẻ Elements | Khớp: 1 `h1`, 3 `h2`, 1 `h3` |
| Đủ danh sách có thứ tự (>= 3 bước), danh sách không thứ tự (>= 3 mục), nhấn mạnh, link `example.com` mở tab mới và `<hr>` tách ghi chú cuối | check mã nguồn `index.html` | Đạt tất cả thành phần bắt buộc |
| Không dùng CSS, JavaScript, thẻ semantic hay tên người/thương hiệu thật | dò thủ công `index.html` | Không vi phạm phạm vi thẻ; nội dung tự tạo hư cấu |
| Cú pháp HTML chuẩn, lưu bảng mã UTF-8, thụt lề 2 khoảng trắng | W3C Markup Validator | 0 error, 0 warning|
| Hiển thị rõ ràng trên màn hình nhỏ, không bị tràn ngang | DevTools chế độ thiết bị (390 px) | Nội dung dễ đọc, không có thanh cuộn ngang |