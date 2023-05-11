## Đặc tả các tính năng trong quản lý giao hàng
|Tên chức năng |Quản lý giao hàng          |
|--------------|----------|
|Người dùng|Nhân viên         |
|Mô tả|Use case bắt đầu khi nhân viên muốn xem quá trình giao hàng của khách hàng.             |
|Điều kiện| Thiết bị sử dụng phải có kết nối Internet.<br>Ứng dụng phải kết nối thành công với cơ sở dữ liệu.<br>Hệ thống hiển thị thông tin giao hàng         |
|Kết quả|Hệ thống mở màn hình thông tin giao hàng.<br>Hệ thống thông báo lỗi khi xem thất bại              |
|Dòng sự kiện chính|1. Nhân viên truy cập vào chức năng "Quản lý giao hàng" trong hệ thống.<br>2. Nhân viên đồng bộ đơn đặt trước tại website cũng như tại cửa hàng.<br>3. Nhân viên xác nhận đơn hàng và tiến hành thu cọc và thanh toán.<br>4. Hệ thống gửi thông tin đặt hàng đến kho để xác nhận và chuẩn bị hàng hóa.<br>5. Kho xác nhận đơn hàng và bắt đầu quá trình giao hàng.<br>6. Nhân viên theo dõi quá trình giao hàng, bao gồm cập nhật trạng thái và thông tin vận chuyển.<br>7. Khi hàng hóa đến, khách hàng xác nhận việc nhận hàng và kiểm tra tính trạng hàng hóa.        |
|Dòng sự kiện phụ|- Nếu có thay đổi trong đơn hàng, nhân viên có thể cập nhật thông tin hoặc hủy đơn hàng trước khi xác nhận.<br>- Nếu có vấn đề trong quá trình giao hàng, nhân viên có thể liên hệ với nhân viên giao hàng để giải quyết.<br>- Nếu hàng hóa bị hư hại trong quá trình vận chuyển, nhân viên có thể yêu cầu khách hàng quay video khi mở hàng để có bằng chứng xác định bên đền bù        |
* Đồng bộ đơn đặt trước sản phẩm từ website
* Tự động tính phí vận chuyển(nếu sử dụng dịch vụ giao hàng tận nơi)
* Không làm xót đơn đặt trước sản phẩm
* Thông báo trạng thái còn/hết
* Tổng hợp số lượng đơn đặt trước cần xử lý
* Quản lý tiếp nhận việc hủy đơn đặt trước
* Xác nhận đơn hàng và theo dõi quá trình giao hàng
* Cập nhật thông tin tình trạng đơn hàng (thời gian dự kiến giao, tình trạng đơn hàng)
* Xử lý đền bù sản phẩm 
