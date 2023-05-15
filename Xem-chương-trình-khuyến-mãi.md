|Tên chức năng |Xem danh sách chương trình khuyến mãi|
|--------------|----------|
|Người dùng|Nhân viên quản lí|
|Mô tả|Use case bắt đầu khi nhân viên muốn xem quá trình giao hàng của khách hàng|
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.<br>Hệ thống hiển thị thông tin giao hàng         |
|Kết quả|Hệ thống hiển thị màn hình thông tin các chương trình khuyến mãi.<br>Hệ thống thông báo lỗi khi xem thất bại              |
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lí đăng nhập vào hệ thống.<br>2. Nhân viên lựa chọn hiển thị các chương trình khuyến mãi.<br>3. Nhân viên chọn tra cứu chương trình khuyến mãi(Tên hoặc mã chương trình khuyến mãi)<br>4. Xử lí:<br>- Hệ thống kiểm tra các tiêu chuẩn, điều kiện nhập  :<br>- Lấy thông tin khuyến mãi từ cơ sở dữ liệu <br>5.Hệ thống hiển thị chương trình khuyến mãi      |
|Dòng sự kiện phụ|1. Nếu danh sách khuyến mãi không có dữ liệu (không có chương trình khuyến mãi), hệ thống hiển thị thông báo.<br>2. Có thể trả về màn hình thông tin các chương trình khuyến mãi |