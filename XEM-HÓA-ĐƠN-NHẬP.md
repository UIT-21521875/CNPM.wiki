|Tên chức năng |Xem hóa đơn nhập hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lý kho|
|Mô tả|Use case bắt đầu khi nhân viên kho xem danh sách nhập hàng|
|Điều kiện|- Thiết bị sử dụng phải có kết nối Internet.<br>- Ứng dụng phải kết nối thành công với cơ sở dữ liệu|
|Kết quả|Hệ thống hiển thị thông tin các phiếu nhập hàng|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lý kho đăng nhập vào hệ thống.<br>2. Nhân viên nhập các thông tin tra cứu: mã nhập hàng, ngày nhập hàng, nhân viên nhập hàng, v.v <br>3. Kiểm tra:<br>&nbsp;   - Mã nhập hàng đã hợp lệ chưa.<br>&nbsp;   - Nhân viên nhập hàng đó có tồn tại trong hệ thống chưa.<br>4. Xử lý: <br>&nbsp;   - Hệ thống lấy danh sách sản phẩm từ cơ sở dữ liệu và tiến hành so sánh với các tiêu chuẩn tra cứu.<br>5. Hệ thống hiển thị danh sách kết quả tra cứu.<br>6. Lựa chọn mở rộng:<br>&nbsp;   - Chọn một phiếu nhập hàng để xem chi tiết nhập hàng.<br>&nbsp;   - Chọn một nhập hàng để chỉnh sửa thông tin về phiếu nhập hàng|
|Dòng sự kiện phụ|1. Yêu cầu nhân viên nhập lại những thông tin chưa hợp lệ với tiêu chuẩn tra cứu nếu tiêu chuẩn tra cứu chưa hợp lệ.<br>2. Xem chi tiết thông tin sản phẩm: Phiếu nhập hàng > Chi tiết nhập hàng > Chi tiết thông tin sản phẩm.|