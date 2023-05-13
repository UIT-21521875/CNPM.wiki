|Tên chức năng | Thêm thông tin nhân viên mới.         |
|--------------|----------|
|Người dùng| Chủ cửa hàng        |
|Mô tả| Use case bắt đầu khi chủ cửa hàng muốn thêm nhân viên mới.             |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.<br>Hệ thống thông báo đã thêm thông tin nhân viên nếu thành công<br>Hệ thống hiển thị thông báo về lỗi gặp phải nếu thêm mới thất bại.        |
|Kết quả| - Hệ thống thông báo đã thêm thông tin khách nếu thành công<br>- Hệ thống hiển thị thông báo về lỗi gặp phải nếu thêm mới thất bại.            |
|Dòng sự kiện chính| 1. Yêu cầu chủ cửa hàng kho đăng nhập vào hệ thống.<br>2. Nhập hàng: Yêu cầu chủ cửa hàng nhập thông tin chi tiết của nhân viên (họ và tên, số điện thoại, email, địa chỉ,..) và phân chức vụ cho nhân viên<br>3. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu<br>- Lưu thông tin nhân viên xuống cơ sở dữ liệu.<br>- Tạo tài khoản mới có quyền ứng với chức vụ của nhân viên<br>4. Hệ thống thông báo.<br>5. Xuất thông tin nhân viên vừa thêm.       |
|Dòng sự kiện phụ| 1. Nếu thông tin nhân viên không hợp lệ thì yêu cầu chủ của hàng nhập lại các thông tin hợp lệ.         |
