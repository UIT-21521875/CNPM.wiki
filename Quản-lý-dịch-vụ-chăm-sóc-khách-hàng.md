|Tên chức năng |Quản lý dịch vụ chăm sóc khách hàng|
|--------------|----------|
|Người dùng|Nhân viên quản lý chăm sóc khách hàng (CSKH)|
|Mô tả|Use case bắt đầu khi nhân viên quản lý CSKH tiếp nhận trường hợp cần chăm sóc|
|Điều kiện|- Thiết bị sử dụng phải có kết nối Internet.<br>- Ứng dụng phải kết nối thành công với cơ sở dữ liệu|
|Kết quả|Hệ thống hiển thị thông tin phiếu tiếp nhận CSKH|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lý CSKH đăng nhập vào hệ thống.<br>2. Yêu cầu nhân viên nhập các thông tin: Mã khách hàng, ngày lập phiếu, nội dung.<br>3. Xử lý: <br>&nbsp;   -Kiểm tra mã khách hàng.<br>&nbsp;   -Tạo phiếu tiếp nhận CSKH<br>&nbsp;   -Hệ thống gửi email thông báo tiếp nhận thành công cho khách hàng<br>&nbsp;   -Lưu phiếu tiếp nhận CSKH vào cơ sở dữ liệu<br>4. Hệ thống hiển thị phiếu CSKH<br>5. Nhân viên CSKH phản hồi<br>6. Thông tin phản hồi được hệ thống gửi qua email của khách hàng|
|Dòng sự kiện phụ|1. Xuất phiếu tiếp nhận CSKH giấy nếu khách hàng yêu cầu.<br>2. Nếu nhân viên CSKH không tiếp nhận yêu cầu CSKH thì xóa thông tin phiếu tiếp nhận CSKH khỏi cơ sở dữ liệu|