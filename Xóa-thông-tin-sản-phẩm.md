## Đặc tả các tính năng trong quản lý sản phẩm
|Tên chức năng | Xóa thông tin sản phẩm         |
|--------------|----------|
|Người dùng| Nhân viên quản lý kho       |
|Mô tả| Use case bắt đầu khi nhân viên cần chỉnh sửa thông tin sản phẩm            |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.       |
|Kết quả| Hệ thống thông báo thành công và hiển thị các thông tin đã qua chỉnh sửa.<br>Hệ thống sẽ thông báo lỗi khi chỉnh sửa thất bại.            |
|Dòng sự kiện chính| 1. Yêu cầu nhân viên quản lý kho đăng nhập vào hệ thống.<br>2. Yêu cầu nhân viên chọn sản phẩm cần xóa.<br>3. Hệ thống hiển thị thông tin chi tiết của sản phẩm<br>4. Nhân viên chọn tính năng xóa sản phẩm<br>5. Xử lý: Hệ thống xóa dữ liệu sản phẩm được chọn khỏi cơ sở dữ liệu.<br><br>6. Hệ thống thông báo.           |
|Dòng sự kiện phụ|         |