## Đặc tả các tính năng trong quản lý sản phẩm
|Tên chức năng | Chỉnh sửa thông tin sản phẩm         |
|--------------|----------|
|Người dùng| Nhân viên quản lý kho       |
|Mô tả| Use case bắt đầu khi nhân viên cần chỉnh sửa thông tin sản phẩm            |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.       |
|Kết quả| Hệ thống thông báo thành công và hiển thị các thông tin đã qua chỉnh sửa.<br>Hệ thống sẽ thông báo lỗi khi chỉnh sửa thất bại.            |
|Dòng sự kiện chính| 1. Yêu cầu nhân viên quản lý kho đăng nhập vào hệ thống.<br>2. Yêu cầu nhân viên chọn sản phẩm cần chỉnh sửa.<br>3. Hệ thống hiển thị thông tin chi tiết của sản phẩm<br>4. Yêu cầu nhân viên nhập thông tin mới của sản phẩm<br>5. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập hàng.<br>- Lưu thông tin sản phẩm xuống cơ sở dữ liệu.<br>6. Hệ thống thông báo.           |
|Dòng sự kiện phụ| 1. Yêu cầu nhân viên nhập lại những thông tin chưa hợp lệ, nếu trường thông tin mới không thỏa điều kiện nhập liệu<br>2. Có thể trở về màn hình xem danh sách sản phẩm.         |