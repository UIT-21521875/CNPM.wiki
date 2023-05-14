|Tên chức năng |Xem danh sách hóa đơn bán hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lý bán hàng|
|Mô tả|Use case bắt đầu khi nhân viên quản lý bán hàng bán được sản phẩm.|
|Điều kiện|- Thiết bị sử dụng phải có kết nối Internet.<br>- Ứng dụng phải kết nối thành công với cơ sở dữ liệu|
|Kết quả|Hệ thống hiển thị thông tin các phiếu hóa đơn|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lý bán hàng đăng nhập vào hệ thống.<br>2. Nhân viên nhập các thông tin:<br>&nbsp;   - Mã sản phẩm: đã tồn tại trên hệ thống.<br>&nbsp;   - Mã khách hàng: để trống hoặc đã tồn tại trên hệ thống <br>4. Thanh toán<br>5. Xử lý:<br>&nbsp;   - Tạo phiếu hóa đơn<br>&nbsp;   - Lưu phiếu hóa đơn vào cơ sở dữ liệu.<br>6. Hiển thị thông tin phiếu hóa đơn<br>7. Xuất phiếu hóa đơn về email của khách hàng<br>     |
|Dòng sự kiện phụ|1. Xuất phiếu hóa đơn nếu khách hàng yêu cầu<br>2. Nếu mã sản phẩm không tồn tại thì thông báo.<br>3. Nếu mã khách hàng chưa tồn tại trên hệ thống thì chuyển sang chức năng thêm khách hàng mới và quay lại chức năng lập hóa đơn|