# Thông tin tài khoản

Thông tin của tài khoản bắt đầu từ thời điểm khởi tạo đến thời điểm hiện tại được lưu lại thông qua tx search API, ví dụ: [https://komodo.forest.network/tx_search?query="account='GAO4J5RXQHUVVONBDQZSRTBC42E3EIK66WZA5ZSGKMFCS6UNYMZSIDBI'"](https://komodo.forest.network/tx_search?query="account='GAO4J5RXQHUVVONBDQZSRTBC42E3EIK66WZA5ZSGKMFCS6UNYMZSIDBI'").

API dùng `per_page`, `page` và `total_count` để duyệt duyệt toàn bộ giao dịch trên tài khoản, từ đó xác định được trạng thái tài khoản:

- Tạo tài khoản: Số dư bằng 0
- Chuyển khoản: Số dư tăng khi chuyển khoản vào và giảm khi chuyển khoản đi

Các thao tác khác chỉ tốn năng lượng, không sử dụng số dư tài khoản.

Biến đếm (sequence), tăng 1 sau mỗi giao dịch phát sinh từ tài khoản, không thay đổi khi có các giao dịch khác liên đến tài khoản.

Năng lượng (bandwidth) tính bằng công thức, sau mỗi giao dịch phát sinh từ tài khoản: [https://github.com/nguyenkha/forest.network/wiki/Currency-and-Energy](https://github.com/nguyenkha/forest.network/wiki/Currency-and-Energy)