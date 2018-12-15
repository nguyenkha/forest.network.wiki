# FAQ

## 1. Light app làm sao có được thông tin tài khoản?

Đọc toàn bộ các giao dịch của tài khoản từ đầu đến mới nhất để có được thông tin mới nhất:

* Số dư: +/- sau mỗi giao dịch chuyển tiền

* Năng lượng: Tính theo công thức đã cho (tham khảo mã nguồn có sẵn), ước tính đến thời điểm hiện tại

* Biến đếm: Lấy từ giao dịch cuối cùng của tài khoản hoặc là số giao dịch do tài khoản thực hiện

* Các giá trị khác (tên, hình ảnh, theo dõi): Giá trị cuối cùng

## 2. Full app làm sao có được thông tin tài khoản?

Đọc qua tất cả các khối và các giao dịch có trong các khối (lưu ý, kiểm tra giao dịch có thành công không). Cập nhật CSL theo nội dung giao dịch.

Ví dụ: Giao dịch thất bại [https://forest.network/transactions/9A2A394D045844DF93116343781862E0837F040AF1A83255F758C275B51E4F54](https://forest.network/transactions/9A2A394D045844DF93116343781862E0837F040AF1A83255F758C275B51E4F54)

Giao dịch thất bại không tăng biến đếm, không trừ năng lượng của tài khoản và không có xuất hiện trong danh sách giao dịch của tài khoản khi dùng `tx_search`.
