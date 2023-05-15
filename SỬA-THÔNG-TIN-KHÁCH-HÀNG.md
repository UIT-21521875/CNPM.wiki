



|Tên chức năng |Sửa thông tin khách hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lí|
|Mô tả|Use case bắt đầu khi cần sửa thông tin khách hàng|
|Điều kiện|- Thiết bị phải có kết nối Internet <br>- Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả| - Hệ thống thông báo đã sửa thông tin của khách hàng nếu thành công<br>- Hệ thống thông báo lỗi nếu chỉnh sửa thất bại|
|Dòng sự kiện chính|1.Yêu cầu chủ cửa hàng đăng nhập vào hệ thống.<br>2. Yêu cầu chủ cửa hàng chọn xem danh sách nhân viên.<br>3. Yêu cầu chủ cửa hàng chọn nhân viên cần chỉnh sửa.<br>4. Hệ thống hiển thị thông tin chi tiết của nhân viên.<br>5. Yêu cầu chủ cửa hàng nhập thông tin mới của nhân viên và có thể thay đổi chức vụ.<br>6. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu.<br>- Lưu thông tin sản phẩm xuống cơ sở dữ liệu.<br>7. Hệ thống thông báo.|    
|Dòng sự kiện phụ|1. Yêu cầu chủ cửa hàng nhập lại những thông tin chưa hợp lệ nếu trường thông tin mới không thỏa điều kiện nhập liệu.<br>2. Có thể trở về màn hình xem danh sách nhân viên|