|Tên chức năng |Xem danh sách hóa đơn bán hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lý bán hàng|
|Mô tả|Use case bắt đầu khi nhân viên quản lý bán hàng xem danh sách hóa đơn bán hàng.|
|Điều kiện|- Thiết bị sử dụng phải có kết nối Internet.<br>- Ứng dụng phải kết nối thành công với cơ sở dữ liệu|
|Kết quả|Hệ thống hiển thị danh sách các hóa đơn|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lý bán hàng đăng nhập vào hệ thống.<br>2. Nhân viên nhập các thông tin tra cứu: mã hóa đơn, mã khách hàng, ngày lập hóa đơn, mã nhân viên lập hóa đơn<br>3. Kiểm tra: <br>&nbsp;   - Mã hóa đơn đã hợp lệ chưa <br>&nbsp;   - Nhân viên lập hóa đơn đó có tồn tại trong hệ thống chưa<br>4. Xử lý: Hệ thống lấy danh sách hóa đơn từ cơ sở dữ liệu và tiến hành so sánh với các tiêu chuẩn tra cứu.<br>5. Hệ thống hiển thị danh sách kết quả tra cứu<br>6. Lựa chọn mở rộng<br>&nbsp;   - Chọn một hóa đơn để xem chi tiết nhập hàng.<br>&nbsp;   - Chọn một hàng để chỉnh sửa thông tin hóa đơn.    |
|Dòng sự kiện phụ|1. Yêu cầu nhân viên nhập lại những thông tin chưa hợp lệ với tiêu chuẩn tra cứu nếu tiêu chuẩn tra cứu chưa hợp lệ.<br>2. Xem chi tiết thông tin sản phẩm: Hóa đơn > Chi tiết hóa đơn > Chi tiết thông tin sản phẩm |
  