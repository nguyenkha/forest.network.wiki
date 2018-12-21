# Yêu cầu chức năng

## Đăng nhập/Đăng xuất

- Người dùng nhập khóa bí mật để đăng nhập, ứng dụng lấy khóa công khai từ khóa bí mật TRONG trình duyệt (không gửi khóa bí mật lên máy chủ)

- Dùng khóa công khai để tải thông tin người dùng (đã có tài khoản chưa, tải các thông tin tên, hình ảnh, số dư, năng lượng...)

- Ghi nhớ đăng nhập: Khóa bí mật có thể được lưu trữ trong local storage hoặc session storage nhưng phải ở dạng mã hóa

- Khi người dùng yêu cầu đăng xuất, xóa tất cả các dữ liệu của người dùng lưu trong trình duyệt

## Thông tin tài khoản

- Thể hiện số dư, năng lượng (ước tính tới hiện tại), biến đếm, tên, hình ảnh đại diện, danh sách theo dõi

- Cập nhật các thông tin tên, hình ảnh đại diện, danh sách theo dõi (nhập khóa công khai/tìm bằng tên)

## Dòng thời gian (News feed)

- Thể hiện các bài viết, bình luận, tương tác (reaction) kèm theo của người dùng và những người được người dùng đưa vào danh sách theo dõi

- Cho phép bình luận và tương tác với các bài viết

## Trang cá nhân

- Tương tự dòng thời gian nhưng chỉ bao gồm bài viết cá nhân

- Thể hiện hình ảnh kèm tên tài khoản (tương tự facebook)

- Đăng nội dung mới

- Cập nhật hình ảnh cá nhân, việc thay đổi kích thước ảnh cho phù hợp có thể thực hiện tại trình duyệt hoặc máy chủ

- Cập nhật danh sách theo dõi

## Giao dịch tài khoản

- Thể hiện danh sách các giao dịch tiền trên tài khoản, không bao gồm các hoạt động khác (tương tự tài khoản ngân hàng)

- Thực hiện giao dịch chuyển khoản đến tài khoản khác (nhập khóa công khai/tìm theo tên)

## Thông báo

- Thể hiện thông báo khi có tương tác mới (trên bài viết cá nhân hoặc những người trong danh sách theo dõi), nhận được tiền... 

  + Trình duyệt (không có máy chủ): Có thể lưu thông tin trong local storage để so sánh khi có thông tin mới. Mẹo: Lưu trữ lại số khối hiện tại đã biết đến

  + Đầy đủ (có máy chủ): Sử dụng websocket kết hợp với trình duyệt

## Yêu cầu chung
- Giao dịch được ký bằng khóa bí mật TRONG trình duyệt, không được gửi khóa bí mật ra khỏi trình duyệt. Giao dịch SAU KHI KÝ có thể gửi thẳng lên nút công cộng hoặc máy chủ (sau đó máy chủ gửi đến nút công cộng hoặc nút riêng).

- Ước tính số lượng năng lượng cần thiết để thực hiện các loại giao dịch, cảnh báo người dùng nếu không đủ năng lượng

- Thông báo lỗi với người dùng khi giao dịch thất bại (thiếu số dư, thiếu năng lượng, sai biến đếm). Trường hợp sai biến đếm thì phải cập nhật lại cho đúng

## Điểm cộng

- Chạy trên host

- Chạy nút riêng

...