## Đặc tả các tính năng trong quản lý sản phẩm
|Tên chức năng | Xem danh sách sản phẩm         |
|--------------|----------|
|Người dùng| Nhân viên        |
|Mô tả| Use case bắt đầu khi nhân viên tra cứu về sản phẩm.             |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.
|Kết quả| Hệ thống hiển thị danh sách sản phẩm.<br>Hệ thống sẽ thông báo lỗi khi xem thất bại.            |
|Dòng sự kiện chính| 1. Yêu cầu nhân viên đăng nhập vào hệ thống.<br>2. Hệ thống hiển thị danh sách sản phẩm.<br>3. Nhân viên có thể chọn tiêu chuẩn tra cứu (mã sản phẩm, tên sản phẩm, thể loại, mức giá, số lượng khả dụng, trạng thái)<br>4. Kiểm tra các tiêu chuẩn tra cứu:<br>- Nếu tra cứu để trống thì tải lên toàn bộ.<br>- Mã sản phẩm: để trống hoặc tồn tại trong danh sách nhân viên được lưu trong cơ sở dữ liệu.<br>- Tên sản phẩm: để trống hoặc tồn tại trong danh sách thông tin được lưu trong cơ sở dữ liệu.<br>- Thể loại: để trống hoặc tồn tại trong danh sách thông tin được lưu trong cơ sở dữ liệu.<br>- Mức giá: để trống hoặc là một số nguyên dương >= 0 .<br>- Số lượng khả dụng: để trống hoặc tồn tại trong danh sách thông tin được lưu trong cơ sở dữ liệu.<br>- Trạng thái: để trống hoặc tồn tại trong danh sách thông tin được lưu trong cơ sở dữ liệu.<br>5. Xử lý: Hệ thống lấy danh sách sản phẩm từ cơ sở dữ liệu và tiến hành so sánh với các tiêu chuẩn tra cứu.<br>6. Hệ thống hiển thị danh sách kết quả tra cứu.<br>7. Lựa chọn mở rộng:<br>- Chọn một sản phẩm để xem thông tin chi tiết.<br>- Chọn một sản phẩm để chỉnh sửa thông tin       |
|Dòng sự kiện phụ|          |
* Xem danh sách sản phẩm
* Thêm thông tin sản phẩm mới
* Chỉnh sửa thông tin sản phẩm
* Chấm công cho nhân viên
* Cập nhật tình trạng sản phẩm (Busy, Available)
* Tính lương nhân viên theo tháng
* Mã nhân viên
* Mã chức vụ
* Họ Tên
* Số giờ làm trong tháng
* Chế độ thưởng/phạt
* Tiền lương