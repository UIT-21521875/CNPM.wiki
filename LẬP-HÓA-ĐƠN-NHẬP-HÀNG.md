|Tên chức năng |Lập hóa đơn nhập hàng |
|--------------|----------|
|Người dùng|Nhân viên quản lý kho|
|Mô tả|Use case bắt đầu khi nhân viên kho nhập sản phẩm mới.|
|Điều kiện|- Thiết bị sử dụng phải có kết nối Internet.<br>- Ứng dụng phải kết nối thành công với cơ sở dữ liệu|
|Kết quả|Hệ thống hiển thị thông tin phiếu nhập hàng.|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lý kho đăng nhập vào hệ thống.<br>2. Yêu cầu nhân viên nhập các thông tin sản phẩm mới.<br>3. Kiểm tra:<br>&nbsp;   - Các thông tin về ngày nhập hàng, nhà cung cấp, nhân viên kho đã hợp lệ chưa.<br>&nbsp;   - Kiểm tra thông tin sản phẩm đã đầy đủ và hợp lệ chưa.<br>&nbsp;   - Kiểm tra Serial các máy có tồn tại trên hệ thống chưa.<br>4. Xử lý:<br>&nbsp;   Tạo phiếu nhập hàng.<br>&nbsp;   - Lưu thông tin phiếu nhập hàng vào cơ sở dữ liệu<br>&nbsp;   - Lưu thông tin các sản phẩm vào cơ sở dữ liệu.<br>5. Hiển thị thông tin phiếu nhập hàng.|
|Dòng sự kiện phụ|1. Luôn thêm thông tin sản phẩm mới mỗi lần lập hóa đơn.<br>2. Nếu Serial sản phẩm nhập đã có trên hệ thống thì báo lỗi.<br>3. Yêu cầu nhân viên nhập lại những thông tin chưa hợp lệ với điều kiện kiểm tra.|