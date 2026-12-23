# Bingo Gala · Việt – Nhật

**[Mở bàn quay Bingo](https://thanh-khai.github.io/bingo-gala/)**　·　[Xem mã nguồn](index.html)　·　[Portfolio](https://thanh-khai.github.io/)

Tạo thẻ cho khách và quay số cho MC trên cùng một trang. Giao diện hiển thị tiếng Việt và tiếng Nhật để hai nhóm người dùng có thể cùng theo dõi.

## Tổ chức một ván thử

| Bước | Thao tác | Kết quả |
| --- | --- | --- |
| 01 · Chuẩn bị | Chọn **In thẻ Bingo**, nhập số lượng từ 1 đến 60 rồi chọn **Tạo thẻ mới**. | Có thể xem trước thẻ trước khi in. |
| 02 · Phát thẻ | Chọn **In** và kiểm tra bản xem trước của trình duyệt. | In ra giấy hoặc lưu PDF nếu thiết bị hỗ trợ. |
| 03 · Bắt đầu | Mở **MC quay số** và nhấn **QUAY SỐ**. | Âm thanh báo hiệu khi số được chốt. Người chơi đối chiếu với bảng số. |

> Khi thử trên máy chiếu, hãy kiểm tra âm thanh và độ rõ của bảng số trước khi phát thẻ.

## Vì sao một số chỉ xuất hiện một lần?

Ứng dụng khởi tạo danh sách từ 1 đến 75. Mỗi lượt chọn một vị trí ngẫu nhiên trong danh sách còn lại. Hiệu ứng quay chỉ thay đổi phần hiển thị. Khi số được công bố, ứng dụng xóa phần tử đã chọn bằng `splice` và vô hiệu hóa nút quay khi danh sách rỗng.

## Chạy trên máy

Tải [index.html](index.html) về máy và mở bằng trình duyệt. HTML, CSS và JavaScript nằm trong cùng một tệp. Không cần cài thêm thư viện.
