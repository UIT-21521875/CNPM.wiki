|Tên chức năng |Quy đổi điểm|
|--------------|----------|
|Người dùng|Nhân viên quản lí|
|Mô tả|Use case bắt đầu khi chủ nhân viên quản lý muốn quy đổi điểm|
|Điều kiện|- Thiết bị phải có kết nối Internet <br>- Ứng dụng kết nối thành công với cơ sở dữ liệu|
|Kết quả|- Hệ thống tự động trừ điểm tương ứng, xuất thông tin đổi điểm và thông báo cho nhân viên nếu thành công<br>- Hệ thống hiển thị thông báo về lỗi nếu thất bại.|
|Dòng sự kiện chính|1. Yêu cầu chủ cửa hàng, nhân viên quản lí đăng nhập vào hệ thống.<br> 2. Nhân viên quản lí truy cập danh sách những sản phẩm có thể quy đổi bằng điểm và số điểm cần để quy <br> 3. Đưa ra lựa chọn thuê và nhập liệu các thông tin người thuê (Họ tên, cccd,...) <br>4. Xử lý:<br>- Hệ thống tiến hành kiểm tra các điều kiện nhập liệu và điểm tương ứng <br>- Lấy thông tin tích điểm của khách hàng từ cơ sở dữ liệu.<br> 4. Hệ thống thông báo.<br> 5. Tiến hành trừ điểm tích lũy tương ứng, xuất thông đổi điểm và thông báo cho nhân viên|
|Dòng sự kiện phụ| - Nếu thông tin khách hàng không hợp lệ thì yêu cầu chủ của hàng nhập lại các thông tin hợp lệ.<br>- Thông báo không đủ điểm quy đổi khi điểm tích lũy không tương ứng với điểm quy đổi của sản phẩm|