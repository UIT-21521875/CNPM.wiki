## Đặc tả các tính năng trong quản lý sản phẩm
|Tên chức năng | Thêm thông tin sản phẩm mới         |
|--------------|----------|
|Người dùng| Nhân viên quản lý kho        |
|Mô tả| Use case bắt đầu khi nhân viên kho muốn nhập sản phẩm vào trong kho.             |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.<br>Phải có hóa đơn nhập hàng tương ứng.
|Kết quả| Hệ thống thông báo đã thêm thông tin sản phẩm nếu thành công.<br>Hệ thống sẽ thông báo lỗi khi thêm sản phẩm mới thất bại.            |
|Dòng sự kiện chính| 1. Yêu cầu nhân viên quản lý kho đăng nhập vào hệ thống.<br>2. Nhập thông tin: mã sản phẩm, tên sản phẩm, thể loại, số lượng nhập.<br>3. Xử lý: <br>a. Hệ thống tiến hành kiểm tra các điều kiện và nhập hàng<br>b. Lưu thông tin sản phẩm xuống cơ sở dữ liệu<br>c. Cập nhật số lượng sản phẩm trong kho<br>4. Hệ thống thông báo<br>5. Xuất thông tin các sản phẩm đã nhập       |
|Dòng sự kiện phụ| 1. Nếu nhập bằng Excel thì kiểm tra tính hợp lệ của file, cấu trúc của file<br>2. Nếu trùng mã sản phẩm nhưng khác tên sản phẩm hoặc thể loại thì thông báo lỗi thêm sản phẩm mới thất bại         |
