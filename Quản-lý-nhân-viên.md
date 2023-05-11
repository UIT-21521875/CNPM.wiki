## Đặc tả các tính năng trong quản lý nhân viên
|Tên chức năng | Xem danh sách nhân viên         |
|--------------|----------|
|Người dùng| Chủ cửa hàng        |
|Mô tả| Use case bắt đầu khi chủ cửa hàng muốn xem danh sách nhân viên.             |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.<br>Hệ thống hiển thị danh sách sản phẩm.         |
|Kết quả| Hệ thống mở màn hình danh sách nhân viên.<br>Hệ thống sẽ thông báo lỗi khi xem thất bại.            |
|Dòng sự kiện chính| 1. Yêu cầu chủ cửa hàng đăng nhập vào hệ thống.<br>2. Hệ thống hiển thị danh sách nhân viên.<br>3. Chủ cửa hàng có thể chọn tiêu chuẩn tra cứu (thông tin nhân viên, vị trí, v.v..)<br>4. Kiểm tra các tiêu chuẩn tra cứu:<br>- Mã nhân viên: để trống hoặc tồn tại trong danh sách nhân viên được lưu trong cơ sở dữ liệu.<br>- Thông tin nhân viên: để trống hoặc tồn tại trong danh sách thông tin được lưu trong cơ sở dữ liệu.<br>- Chức vụ: để trống hoặc tồn tại trong danh sách nhân viên được lưu trong cơ sở dữ liệu.<br>5. Xử lý: Hệ thống lấy danh sách nhân viên từ cơ sở dữ liệu và tiến hành so sánh với các tiêu chuẩn tra cứu.<br>6. Hệ thống hiển thị danh sách kết quả tra cứu.<br>7. Lựa chọn mở rộng:<br>- Chọn một nhân viên để xem thông tin chi tiết.<br>- Chọn một nhân viên để chỉnh sửa thông tin       |
|Dòng sự kiện phụ|          |
* Xem danh sách nhân viên
* Thêm thông tin nhân viên mới
* Chỉnh sửa thông tin nhân viên
* Chấm công cho nhân viên
* Cập nhật tình trạng nhân viên (Vắng, Vắng có phép, Không vắng)
* Tính lương nhân viên theo tháng
* Mã nhân viên
* Mã chức vụ
* Họ Tên
* Số giờ làm trong tháng
* Chế độ thưởng/phạt
* Tiền lương