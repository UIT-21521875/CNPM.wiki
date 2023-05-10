|Tên chức năng | Xem thông tin khách hàng |
|--------------|----------|
|Người dùng| Chủ của hàng, nvql |
|Mô tả|              |
|Điều kiện|Thiết bị phải có kết nối Internet|
           |Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả|Hệ thống thông báo đã thêm thông tin của khách hàng nếu thành công|
         |Hệ thống thông báo lỗi nếu thêm mới thất bại     |
|Dòng sự kiện chính|1. Yêu cầu chủ/nvql cửa hàng đăng nhập vào hệ thống|
                    |2. Nhập thong tin: Yêu cầu chủ của hàng nhập thông tin chi tiết của| 
                     |khách hàng (họ tên, số điện thoại, email, địa chỉ,...) |
                   | 3. Xử lý: |
                       |*Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu|
                       |*Lưu thông tin của khách hàng xuống cơ sở dữ liệu |
                    |4. Hệ thống thông báo|
                   | 5. Xuất thông tin khách hàng vừa thêm      |
|Dòng sự kiện phụ| Nếu thông tin khách hàng không hợp lệ thì yêu cầu chủ, nvql cửa |
|hàng nhập lại các thông tin hợp lệ          |