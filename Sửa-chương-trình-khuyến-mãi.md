|Tên chức năng |Sửa thông tin chương trình khuyến mãi|
|--------------|----------|
|Người dùng|Nhân viên quản lí|
|Mô tả|Use case bắt đầu khi nhân viên quản lí cần sửa thông tin chương trình khuyến mãi|
|Điều kiện|- Thiết bị phải có kết nối Internet <br>- Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả| - Hệ thống thông báo đã sửa thông tin của chương trình khuyến mãi nếu thành công<br>- Hệ thống thông báo lỗi nếu chỉnh sửa thất bại|
|Dòng sự kiện chính|1.Yêu cầu chủ cửa hàng đăng nhập vào hệ thống.<br>2. Yêu cầu chủ cửa hàng chọn xem danh sách chương trình khuyến mãi.<br>3. Yêu cầu chủ cửa hàng chọn chương trình khuyến mãi cần chỉnh sửa.<br>4. Hệ thống hiển thị thông tin chi tiết của chương trình khuyến mãi.<br>5. Yêu cầu chủ cửa hàng nhập thông tin mới của chương trình.<br>6. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu.<br>- Chỉnh sửa thông tin chương trình trong cơ sở dữ liệu theo nhập liệu.<br>7. Hệ thống hiển thị chương trình khuyến mãi vừa chỉnh sửa.|    
|Dòng sự kiện phụ|1. Yêu cầu chủ cửa hàng nhập lại những thông tin chưa hợp lệ nếu trường thông tin mới không thỏa điều kiện nhập liệu.<br>2. Có thể trở về màn hình xem danh sách chương trình khuyến mãi|