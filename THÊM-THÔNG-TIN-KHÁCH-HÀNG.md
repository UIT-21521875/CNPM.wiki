


|Tên chức năng |Thêm thông tin khách hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lí|
|Mô tả|Use case bắt đầu khi cần thêm thông tin khách hàng|
|Điều kiện|- Thiết bị phải có kết nối Internet <br>- Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả|- Hệ thống thông báo đã thêm thông tin khách nếu thành công<br>- Hệ thống hiển thị thông báo về lỗi gặp phải nếu thêm mới thất bại.|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lí đăng nhập vào hệ thống.<br>2. Truy cập vào quản lý khách hàng và chọn thêm thông tin<br> 3. Nhập liệu: Yêu cầu chủ cửa hàng nhập thông tin chi tiết của khách hàng (họ và tên, số điện thoại, email, địa chỉ,..) <br> 4. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu<br>- Lưu thông tin của khách hàng xuống cơ sở dữ liệu.<br> 5. Hệ thống thông báo.<br> 6. Xuất thông tin khách hàng vừa thêm|
|Dòng sự kiện phụ|Nếu thông tin khách hàng không hợp lệ thì yêu cầu chủ của hàng nhập lại các thông tin hợp lệ.|
