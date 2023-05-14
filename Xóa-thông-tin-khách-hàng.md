

|Tên chức năng |Xóa khách hàng|
|--------------|----------|
|Người dùng|Chủ của hàng, nhân viên quản lí|
|Mô tả| Use case bắt đầu khi cần xóa thông tin khách hàng             |
|Điều kiện|- Thiết bị phải có kết nối Internet <br> - Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả|- Hệ thống hiển thị thông báo đã xóa nếu thành công<br> - Hệ thống thông báo lỗi nếu xóa thất bại|
|Dòng sự kiện chính|1. Yêu cầu chủ, quản lí cửa hàng đăng nhập vào hệ thống<br>- Nhập thông tin: Yêu cầu chủ của hàng nhập thông tin của khách hàng (họ tên, số điện thoại, email, địa chỉ,...)<br>- Xử lý:<br> &nbsp;     +Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu<br>  &nbsp;     +Tiến hành xóa toàn bộ thông tin<br>2. Hệ thống thông báo|
|Dòng sự kiện phụ|Có thể trở về màn hình xem danh sách nhân viên|
      