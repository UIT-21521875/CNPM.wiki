|Tên chức năng |Chỉnh sửa thông tin hóa đơn nhập hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lý kho |
|Mô tả|Use case bắt đầu khi nhân viên cần chỉnh sửa thông tin hóa đơn nhập hàng|
|Điều kiện|- Thiết bị sử dụng phải có kết nối Internet.<br>- Ứng dụng phải kết nối thành công với cơ sở dữ liệu.|
|Kết quả|- Hệ thống thông báo chỉnh sửa thành công và hiển thị các thông tin khi đã chỉnh sửa nếu thành công<br>- Hệ thống hiển thị thông báo về lỗi gặp phải nếu chỉnh sửa thất bại|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lý kho đăng nhập vào hệ thống.<br>2. Yêu cầu nhân viên chọn phiếu hóa đơn cần chỉnh sửa<br>3. Hệ thống hiển thị thông tin chi tiết của sản phẩm<br> 4. Nhân viên được phép chỉnh sửa các thông tin:<br>&nbsp;   - Các sản phẩm có trong đơn nhập hàng.<br>&nbsp;   - Ngày nhập hàng.<br>&nbsp;   - Nhập vào cửa hàng<br>5. Xử lý: <br>&nbsp;   - Hệ thống tiến hành kiểm tra các điều kiện và nhập hàng.<br>&nbsp;   - Lưu thông tin phiếu hóa đơn nhập hàng đã chỉnh sửa xuống cơ sở dữ liệu.<br>6. Hệ thống thông báo.|
|Dòng sự kiện phụ|Yêu cầu nhân viên nhập lại những thông tin chưa hợp lệ nếu trường thông tin mới không thỏa điều kiện nhập liệu|