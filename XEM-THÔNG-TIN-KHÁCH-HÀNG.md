|Tên chức năng |Xem thông tin khách hàng|
|--------------|----------|
|Người dùng|Chủ của hàng, nhân viên quản lí|
|Mô tả|Use case bắt đầu khi chủ cửa hàng, nhân viên quản lý muốn xem thông tin khách hàng              |
|Điều kiện|- Thiết bị phải có kết nối Internet <br>- Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả|- Hệ thống hiển thị thông tin khách hàng nếu thành công<br>- Hệ thống hiển thị thông báo về lỗi nếu thất bại.|
|Dòng sự kiện chính|1. Yêu cầu chủ cửa hàng, nhân viên quản lí đăng nhập vào hệ thống.<br>2. Chọn xem thông tin trong phần quản lí khách hàng <br>3. Nhập thông tin: Yêu cầu chủ cửa hàng nhập thông tin của khách hàng (họ và tên, căn cước công dân,...) <br> 4. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu<br>- Lấy thông tin khách hàng từ cơ sở dữ liệu.<br> 5. Hệ thống thông báo.<br> 6. Xuất thông tin khách hàng |
|Dòng sự kiện phụ|Nếu thông tin khách hàng không hợp lệ thì yêu cầu chủ của hàng nhập lại các thông tin hợp lệ.|
