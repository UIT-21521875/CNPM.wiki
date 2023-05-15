


|Tên chức năng |Thêm chương trình khuyến mãi|
|--------------|----------|
|Người dùng|Nhân viên quản lí|
|Mô tả|Use case bắt đầu khi chủ nhân viên quản lí muốn thêm chương trình khuyến mãi|
|Điều kiện|- Thiết bị phải có kết nối Internet <br>- Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả|- Hệ thống thông báo đã thêm chương trình khuyến mãi nếu thành công<br>- Hệ thống hiển thị thông báo về lỗi gặp phải nếu thêm mới thất bại.|
|Dòng sự kiện chính|1. Yêu cầu nhân viên quản lí đăng nhập vào hệ thống.<br> 2. Nhập liệu: Yêu cầu chủ cửa hàng nhập thông tin chi tiết của chương trình khuyến mãi (Mã, tên, nội dung,...)<br> 3. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện và nhập liệu<br>- Lưu thông tin chương trình khuyến mãi xuống cơ sở dữ liệu.<br> 4. Hệ thống thông báo.<br> 5. Xuất thông tin chương trình khuyến mãi vừa thêm|
|Dòng sự kiện phụ|Nếu thông tin chương trình khuyến mãi không hợp lệ thì yêu cầu chủ của hàng nhập lại các thông tin hợp lệ.|
