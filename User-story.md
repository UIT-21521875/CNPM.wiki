# Tính năng đăng nhập
  * Cần phải đăng nhập hệ thống bằng một tài khoản cá nhân 
    * Người dùng phải nhập đúng tên tài khoản và mật khẩu mới đăng nhập thành công
    * Nếu tên tài khoản hoặc mật khẩu không đúng thì đăng nhập thất bại và hiển thị thông báo rằng đăng nhập thất bại
    * Người dùng có thể dùng nút ghi nhớ tài khoản để lưu lại tài khoản đã đăng nhập
    * Có nút đăng nhập để người dùng bấm vào khi đã ghi xong tên và mật khẩu của tài khoản
    * Sau khi đăng nhập thành công, hệ thống sẽ chuyển đến trang chủ của phần mềm quản lý 
# Tính năng quản lý sản phẩm
  * Người dùng có trang để xem danh sách các sản phẩm
    * Người dùng truy cập trang này từ trang chủ quản lý
    * Có thanh tìm kiếm trong trang
      * Tìm kiếm được quy định là theo mã sản phẩm, tên của sản phẩm
      * Kết quả tìm kiếm sẽ hiển thị các kết quả trùng khớp nằm trong mã sản phẩm và tên sản phẩm 
      * Người dùng có thể viết hoa hay viết thường đều có thể tìm kiếm 
    * Có một danh sách hiển thị sản phẩm 
      * Cột mã sản phẩm thể hiện mỗi sản phẩm riêng biệt thì được đánh dấu theo mã sản phẩm để tránh bị trùng giữa các sản phẩm cùng tên
      * Cột tên sản phẩm hiện tên của sản phẩm 
      * Cột thể loại để hiển thị thể loại game của sản phẩm
      * Cột giá thể hiện mức giá niêm yết của sản phẩm
      * Cột trạng thái gồm có hai trạng thái là available và busy để hiển thị sản phẩm đã được cho thuê hay chưa
      * Người dùng có thể lăn chuột lên xuống trong khu vực hiển thị danh sách sản phẩm
      * Lăn chỉ dừng lại khi hết sản phẩm để hiển thị
    * Có các nút để cho người dùng lựa chọn nôi dung của các cột thể loại, mức giá, cũng như tình trạng dể lọc danh sách sản phẩm
      * Các nút đó khi đưa chuột lại gần sẽ hiển thị một danh sách nhỏ các nội dung của các cột để người dùng lựa chọn
      * Người dùng có thể lăn chuột trong danh sách nhỏ đó
      * Sau khi chọn xong nội dung mình cần lọc thì người dùng bấm vào đó để hiện các kết quả đã lọc
    * Có các nút thêm sản phẩm, xem sản phẩm
      * Bấm vào nút thêm sản phẩm sẽ chuyển đến trang có tính năng thêm sản phẩm 
      * Để sử dụng nút xem sản phẩm, trước tiên người dùng cần phải chọn sản phẩm mình muốn xem chi tiết nằm trong danh sách bên dưới sau đó bấm nút xem sản phẩm thì hệ thống sẽ chuyển đến trang hiển thị thông tin chi tiết của sản phẩm đó
  * Người dùng có trang để xem thông tin sản phẩm
    * Trang này được truy cập bằng cách bấm nút xem sản phẩm tại trang xem danh sách sản phẩm
    * Trang này hiển thị các thông tin chi tiết của sản phẩm như tên sản phẩm, thể loại, nhà phát hành, ngày phát hành, nền tảng, giá thuê
    * Mỗi tab đều có nút chỉnh sửa để chuyển đến trang chỉnh sửa các thông tin có trong tab đó
    * Người dùng có thể bấm nút đóng ở trên cùng để thoát khỏi trang xem thông tin sản phẩm
  * Người dùng có trang để thêm thông tin sản phẩm 
    * Trang này được truy cập bằng cách bấm nút thêm sản phẩm tại trang xem danh sách sản phẩm
    * Giống như trang xem thông tin sản phẩm nhưng các thông tin trong đó bị để trống để người dùng điền thông tin vào đó
    * Bắt buộc phải điền những thông tin như tên sản phẩm, thể loại, nền tảng và giá bán
    * Các thông tin còn lại có thể để trống và hệ thống sẽ hiển thị là null
    * Các thông tin cần phải điền đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Nếu không điền các thông tin bắt buộc, hệ thống sẽ hiển thị thông báo rằng cần phải điền các thông tin này
    * Bấm vào nút lưu sau khi đã hoàn thành điền thông tin, hệ thống sẽ tự động thoát khỏi trang thêm thông tin sản phẩm
    * Nếu thêm một sản phẩm đã có trong hệ thống thì hệ thống sẽ hiện thị thông báo rằng sản phẩm đã có và không thể thêm mới
  * Người dùng có trang để chỉnh sửa thông tin sản phẩm
    * Trang này được truy cập bằng cách bấm nút chỉnh sửa tại trang xem thông tin sản phẩm
    * Giống như trang xem thông tin sản phẩm nhưng các thông tin trong đó có thể bấm vào và chỉnh sửa
    * Những thông tin như tên sản phẩm, thể loại, nền tảng và giá bán không được xóa để trống, chỉ có thể sửa nội dung, nếu không sẽ hiển thị thông báo lỗi
    * Các thông tin cần phải sửa đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Bấm vào nút lưu sau khi đã hoàn thành sửa thông tin, hệ thống sẽ tự động thoát khỏi trang sửa thông tin sản phẩm  
# Tính năng quản lý nhân viên
  * Chỉ có chủ cửa hàng mới sử dụng được tính năng này
  * Chủ cửa hàng có trang để xem danh sách nhân viên
    * Chủ cửa hàng truy cập trang từ trang chủ của phần mềm quản lý
    * Có thanh tìm kiếm trong trang
      * Tìm kiếm được quy định là theo mã nhân viên, họ tên nhân viên và số điện thoại
      * Kết quả tìm kiếm sẽ hiển thị các kết quả trùng khớp nằm trong mã nhân viên, họ tên nhân viên và số điện thoại
      * Người dùng có thể viết hoa hay viết thường đều có thể tìm kiếm 
    * Có một danh sách hiển thị nhân viên 
      * Cột mã nhân viên thể hiện mỗi nhân viên được phân biệt theo mã nhân viên 
      * Cột họ và tên hiện họ và tên của nhân viên
      * Cột số điện thoại để hiển thị số điện thoại liên lạc của nhân viên
      * Cột chức thể hiện chức vụ mà nhân viên đang giữ
      * Cột trạng thái gồm có hai trạng thái là đang làm và đã nghỉ việc
      * Người dùng có thể lăn chuột lên xuống trong khu vực hiển thị danh sách nhân viên
      * Lăn chỉ dừng lại khi hết nhân viên để hiển thị
    * Có các nút thêm nhân viên, xem thông tin
      * Bấm vào nút thêm nhân viên sẽ chuyển đến trang có tính năng thêm nhân viên 
      * Để sử dụng nút xem thông tin, trước tiên người dùng cần phải chọn nhân viên mình muốn xem chi tiết nằm trong danh sách bên dưới sau đó bấm nút xem thông tin thì hệ thống sẽ chuyển đến trang hiển thị thông tin chi tiết của nhân viên đó
  * Người dùng có trang để xem thông tin nhân viên
    * Trang này được truy cập bằng cách bấm nút xem nhân viên tại trang xem danh sách nhân viên
    * Trang này thể hiện những thông tin như họ tên nhân viên, căn cước công dân, số điện thoại, email, ngày sinh, địa chỉ, chức vụ, tình trạng, ngày bắt đầu làm
    * Trang có nút chỉnh sửa để chuyển đến trang chỉnh sửa các thông tin đó
    * Người dùng có thể bấm nút đóng ở trên cùng để thoát khỏi trang xem thông tin nhân viên
  * Người dùng có trang để thêm thông tin nhân viên
    * Trang này được truy cập bằng cách bấm nút thêm nhân viên tại trang xem danh sách nhân viên
    * Giống như trang xem thông tin nhân viên nhưng các thông tin trong đó bị để trống để người dùng điền thông tin vào đó
    * Bắt buộc phải điền những hết những thông tin đó
    * Các thông tin cần phải điền đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Nếu không điền các thông tin bắt buộc, hệ thống sẽ hiển thị thông báo rằng cần phải điền các thông tin này
    * Chức vụ và tình trạng nhân viên được thiết kế thành nút khi người dùng trỏ vào sẽ hiển thị danh sách cho người dùng chọn, danh sách này có thể lăn trên dưới
    * Ngày sinh có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành điền thông tin, hệ thống sẽ tự động thoát khỏi trang thêm thông tin nhân viên
  * Người dùng có trang để chỉnh sửa thông tin nhân viên
    * Trang này được truy cập bằng cách bấm nút chỉnh sửa tại trang xem thông tin nhân viên
    * Giống như trang xem thông tin nhân viên nhưng các thông tin trong đó có thể bấm vào và chỉnh sửa
    * Những thông tin như trong đó không được xóa để trống, chỉ có thể sửa nội dung, nếu không sẽ hiển thị thông báo lỗi
    * Các thông tin cần phải sửa đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Chức vụ và tình trạng nhân viên được thiết kế thành nút khi người dùng trỏ vào sẽ hiển thị danh sách cho người dùng chọn, danh sách này có thể lăn trên dưới
    * Ngày sinh có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành sửa thông tin, hệ thống sẽ tự động thoát khỏi trang sửa thông tin nhân viên
# Tính năng quản lý khách hàng
  * Chủ cửa hàng và nhân viên có thể sử dụng được tính năng này
  * Chủ cửa hàng có trang để xem danh sách khách hàng
    * Chủ cửa hàng truy cập trang từ trang chủ của phần mềm quản lý
    * Có thanh tìm kiếm trong trang
      * Tìm kiếm được quy định là theo mã khách hàng, họ tên khách hàng và số điện thoại
      * Kết quả tìm kiếm sẽ hiển thị các kết quả trùng khớp nằm trong mã khách hàng, họ tên khách hàng và số điện thoại
      * Người dùng có thể viết hoa hay viết thường đều có thể tìm kiếm 
    * Có một danh sách hiển thị khách hàng
      * Cột mã khách hàng thể hiện mỗi khách hàng được phân biệt theo mã nhân viên 
      * Cột họ và tên hiện họ và tên của khách hàng
      * Cột số điện thoại để hiển thị số điện thoại liên lạc của khách hàng
      * Cột điểm tích thể hiện số điểm mà khách hàng tích được
      * Người dùng có thể lăn chuột lên xuống trong khu vực hiển thị danh sách khách hàng
      * Lăn chỉ dừng lại khi hết khách hàng để hiển thị
    * Có các nút thêm khách hàng, xem thông tin
      * Bấm vào nút thêm khách hàng sẽ chuyển đến trang có tính năng thêm khách hàng 
      * Để sử dụng nút xem thông tin, trước tiên người dùng cần phải chọn khách hàng mình muốn xem chi tiết nằm trong danh sách bên dưới sau đó bấm nút xem thông tin thì hệ thống sẽ chuyển đến trang hiển thị thông tin chi tiết của khách hàng đó
  * Người dùng có trang để xem thông tin khách hàng
    * Trang này được truy cập bằng cách bấm nút xem khách hàng tại trang xem danh sách khách hàng
    * Trang này thể hiện những thông tin như họ tên khách hàng, căn cước công dân, số điện thoại, email, ngày sinh, địa chỉ
    * Trang có nút chỉnh sửa để chuyển đến trang chỉnh sửa các thông tin đó
    * Người dùng có thể bấm nút đóng ở trên cùng để thoát khỏi trang xem thông tin khách hàng
  * Người dùng có trang để thêm thông tin khách hàng
    * Trang này được truy cập bằng cách bấm nút thêm khách hàng tại trang xem danh sách khách hàng
    * Giống như trang xem thông tin khách hàng nhưng các thông tin trong đó bị để trống để người dùng điền thông tin vào đó
    * Bắt buộc phải điền những hết những thông tin đó
    * Các thông tin cần phải điền đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Nếu không điền các thông tin bắt buộc, hệ thống sẽ hiển thị thông báo rằng cần phải điền các thông tin này
    * Ngày sinh có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành điền thông tin, hệ thống sẽ tự động thoát khỏi trang thêm thông tin khách hàng
  * Người dùng có trang để chỉnh sửa thông tin khách hàng
    * Trang này được truy cập bằng cách bấm nút chỉnh sửa tại trang xem thông tin nhân viên
    * Giống như trang xem thông tin khách hàng nhưng các thông tin trong đó có thể bấm vào và chỉnh sửa
    * Những thông tin như trong đó không được xóa để trống, chỉ có thể sửa nội dung, nếu không sẽ hiển thị thông báo lỗi
    * Các thông tin cần phải sửa đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Ngày sinh có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành sửa thông tin, hệ thống sẽ tự động thoát khỏi trang sửa thông tin khách hàng 
# Tính năng quản lý đơn hàng
  * Chủ cửa hàng và nhân viên có thể sử dụng được tính năng này
  * Chủ cửa hàng có trang để xem danh sách đơn hàng
    * Chủ cửa hàng truy cập trang từ trang chủ của phần mềm quản lý
    * Có thanh tìm kiếm trong trang
      * Tìm kiếm được quy định là theo mã hóa đơn, họ tên khách hàng và ngày lập hóa đơn
      * Kết quả tìm kiếm sẽ hiển thị các kết quả trùng khớp nằm trong mã hóa đơn, họ tên khách hàng và ngày lập hóa đơn
      * Người dùng có thể viết hoa hay viết thường đều có thể tìm kiếm 
    * Có một danh sách hiển thị hóa đơn
      * Cột mã hóa đơn thể hiện mỗi hóa đơn được phân biệt theo mã hóa đơn 
      * Cột họ và tên hiện họ và tên của khách hàng
      * Cột số điện thoại để hiển thị số điện thoại liên lạc của khách hàng
      * Cột ngày lập hóa đơn thể hiện ngày hóa đơn được lập
      * Cột tổng tiền thể hiện số tiền của hóa đơn đó
      * Người dùng có thể lăn chuột lên xuống trong khu vực hiển thị danh sách khách hàng
      * Lăn chỉ dừng lại khi hết khách hàng để hiển thị
    * Có các nút thêm hóa đơn, xem thông tin chi tiết hóa đơn
      * Bấm vào nút thêm hóa đơn sẽ chuyển đến trang có tính năng thêm hóa đơn 
      * Để sử dụng nút xem thông tin, trước tiên người dùng cần phải chọn hóa đơn mình muốn xem chi tiết nằm trong danh sách bên dưới sau đó bấm nút xem thông tin thì hệ thống sẽ chuyển đến trang hiển thị thông tin chi tiết của hóa đơn đó
  * Người dùng có trang để xem thông tin hóa đơn
    * Trang này được truy cập bằng cách bấm nút xem hóa đơn tại trang xem danh sách hóa đơn
    * Trang này thể hiện những thông tin như họ tên, căn cước công dân, số điện thoại, email, địa chỉ của khách hàng, một danh sách sản phẩm muốn thuê trong đó bao gồm mã sản phẩm, tên sản phẩm, số lượng, giá thuê và ngoài ra còn có thông tin về nhân viên lập hóa đơn, ngày lập hóa đơn, ngày trả game tổng tiền
    * Trang có nút in để in hóa đơn đó
    * Trang có nút cập nhật để cập nhật trạng thái của đĩa game khi khách hàng trả game
    * Người dùng có thể bấm nút đóng ở trên cùng để thoát khỏi trang xem thông tin hóa đơn
  * Người dùng có trang để thêm thông tin hóa đơn
    * Trang này được truy cập bằng cách bấm nút thêm hóa đơn tại trang xem danh sách hóa đơn
    * Giống như trang xem thông tin hóa nhưng các thông tin trong đó bị để trống để người dùng điền thông tin vào đó cũng như có các ô nhỏ để tìm sản phẩm với các thông tin như mã sản phẩm và tên sản phâm
    * Có nút thêm để thêm sản phẩm đó vào danh sách các sản phẩm muốn thuê
    * Bắt buộc phải điền những hết những thông tin đó
    * Các thông tin cần phải điền đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Nếu không điền các thông tin bắt buộc, hệ thống sẽ hiển thị thông báo rằng cần phải điền các thông tin này
    * Ngày lập hóa đơn và ngày trả game có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành điền thông tin, hệ thống sẽ tự động thoát khỏi trang thêm hóa đơn
  * Người dùng có trang để chỉnh sửa thông tin hóa đơn
    * Trang này được truy cập bằng cách bấm nút chỉnh sửa tại trang xem thông tin hóa đơn
    * Giống như trang xem thông tin hóa đơn nhưng các thông tin trong đó có thể bấm vào và chỉnh sửa
    * Những thông tin như trong đó không được xóa để trống, chỉ có thể sửa nội dung, nếu không sẽ hiển thị thông báo lỗi
    * Các thông tin cần phải sửa đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Ngày lập hóa đơn và ngày trả có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành sửa thông tin, hệ thống sẽ tự động thoát khỏi trang sửa thông tin khách hàng  
# Tính năng quản lý nhập kho
  * Chủ cửa hàng và nhân viên có thể sử dụng được tính năng này
  * Chủ cửa hàng có trang để xem danh sách đơn nhập hàng
    * Chủ cửa hàng truy cập trang từ trang chủ của phần mềm quản lý
    * Có thanh tìm kiếm trong trang
      * Tìm kiếm được quy định là theo mã  nhập kho, ngày nhập
      * Kết quả tìm kiếm sẽ hiển thị các kết quả trùng khớp nằm trong mã nhập kho, ngày nhập
      * Người dùng có thể viết hoa hay viết thường đều có thể tìm kiếm 
    * Có một danh sách hiển thị hóa đơn nhập hàng
      * Cột mã nhập kho thể hiện mỗi hóa đơn nhập kho được phân biệt theo mã nhập kho
      * Cột họ và tên hiện họ và tên của nhân viên nhập
      * Cột ngày nhập thể hiện ngày nhập hàng
      * Cột tổng tiền thể hiện số tiền của hóa đơn nhập hàng đó
      * Người dùng có thể lăn chuột lên xuống trong khu vực hiển thị danh sách hóa đơn nhâp hàng
      * Lăn chỉ dừng lại khi hết khách hàng để hiển thị
    * Có các nút thêm hóa đơn nhập hàng, xem thông tin hóa đơn nhập hàng
      * Bấm vào nút thêm hóa đơn nhập hàng sẽ chuyển đến trang có tính năng thêm hóa đơn nhập hàng
      * Để sử dụng nút xem thông tin, trước tiên người dùng cần phải chọn hóa đơn mình muốn xem chi tiết nằm trong danh sách bên dưới sau đó bấm nút xem thông tin thì hệ thống sẽ chuyển đến trang hiển thị thông tin chi tiết của hóa đơn đó
  * Người dùng có trang để xem thông tin hóa đơn nhập hàng
    * Trang này được truy cập bằng cách bấm nút xem hóa đơn tại trang xem danh sách hóa đơn nhập hàng
    * Trang này thể hiện những thông tin như họ tên nhân viên nhập, tình trạng hàng hóa, ngày nhập, số lượng, tổng tiền
    * Trang có nút in để in hóa đơn đó
    * Người dùng có thể bấm nút đóng ở trên cùng để thoát khỏi trang xem thông tin hóa đơn
  * Người dùng có trang để thêm thông tin hóa đơn
    * Trang này được truy cập bằng cách bấm nút thêm hóa đơn tại trang xem danh sách hóa đơn
    * Giống như trang xem thông tin hóa nhưng các thông tin trong đó bị để trống để người dùng điền thông tin vào đó
    * Bắt buộc phải điền những hết những thông tin đó
    * Các thông tin cần phải điền đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Nếu không điền các thông tin bắt buộc, hệ thống sẽ hiển thị thông báo rằng cần phải điền các thông tin này
    * Ngày nhâp hàng có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành điền thông tin, hệ thống sẽ tự động thoát khỏi trang thêm hóa đơn
  * Người dùng có trang để chỉnh sửa thông tin hóa đơn
    * Trang này được truy cập bằng cách bấm nút chỉnh sửa tại trang xem thông tin hóa đơn
    * Giống như trang xem thông tin hóa đơn nhưng các thông tin trong đó có thể bấm vào và chỉnh sửa
    * Những thông tin như trong đó không được xóa để trống, chỉ có thể sửa nội dung, nếu không sẽ hiển thị thông báo lỗi
    * Các thông tin cần phải sửa đúng định dạng, nếu không hệ thống sẽ hiển thị thông báo lỗi
    * Ngày nhập hàng có nút hình quyển lịch bên cạnh khi trỏ vào sẽ hiện quyển lịch thu nhỏ cho người dùng dễ chọn và ghi ngày
    * Bấm vào nút lưu sau khi đã hoàn thành sửa thông tin, hệ thống sẽ tự động thoát khỏi trang sửa thông tin khách hàng     
# Kiểm soát quá trình cho thuê:
  * Trạng thái của trò chơi: Hệ thống cần lưu trữ thông tin về trạng thái của trò chơi, bao gồm trò chơi đã được cho thuê hay chưa. Khi một khách hàng muốn thuê trò chơi, hệ thống cần kiểm tra trạng thái của trò chơi để xác định xem trò chơi có sẵn hay không. Khách hàng có thể thuê nhiều trò chơi cùng lúc

  * Thời gian thuê: Hệ thống cần ghi nhận thông tin về thời gian thuê của khách hàng, bao gồm thời gian bắt đầu và thời gian kết thúc thuê. Khi khách hàng trả trò chơi, hệ thống sẽ tính toán thời gian thuê và tính phí theo thời gian này.

  * Thời hạn thuê: Hệ thống cần giám sát thời hạn thuê của khách hàng, bao gồm thời hạn thuê tối đa và thời hạn trả trò chơi. Nếu khách hàng không trả trò chơi trước khi hết thời hạn, hệ thống sẽ tự động tính phí và thông báo cho khách hàng.

  * Thông tin người thuê: Hệ thống cần lưu trữ thông tin về khách hàng, bao gồm tên, địa chỉ, số điện thoại và địa chỉ email. Thông tin này sẽ được sử dụng để liên lạc với khách hàng và giải quyết các vấn đề liên quan đến cho thuê.

  * Chi tiết hóa đơn: Hệ thống cần tạo và lưu trữ chi tiết hóa đơn của khách hàng, bao gồm thông tin về sản phẩm, thời gian thuê, giá thuê và số tiền đã thanh toán. Chi tiết này sẽ giúp cho việc quản lý tài chính và xử lý các vấn đề về thanh toán cho khách hàng.
  * Trả đĩa game trước thời hạn: Nếu người thuê trả đĩa game trước thời hạn thuê, cửa hàng sẽ không trả lại tiền thuê đã thanh toán, chỉ trả lại tiền cọc.
# Hệ thống tích điểm, quy đổi điểm
* Có hệ thống tích điểm ( 1 ngày=1 điểm, có thể cho thuê bằng điểm)
* Hệ thống sẽ tự cộng điểm mỗi khi lập hóa đơn của khách hàng đó
* Với mỗi tài khoản sẽ được lưu số điểm tích được với mỗi ngày thuê tích thêm 1 điểm, đổi 10 điểm lấy thêm 1 ngày thuê. 
# Chương trình ưu đãi
* Thuê càng nhiều giảm càng nhiều
* Giảm theo số ngày thuê
# Báo cáo thu chi lợi nhuận
* Chỉ chủ cửa hàng mới sử dụng được tính năng này
* Chủ cửa hàng có trang để hiển thị báo cáo cho chủ cửa hàng.
* Báo cáo được thống kê theo tháng
* Hệ thống phải hiển thị thông tin về doanh thu trong tháng qua
* Báo cáo bao gồm mã báo cáo, mã hóa đơn, tháng báo cáo, ngày lập báo cáo, doanh thu
# Quy trình thuê đĩa game
* Người thuê cần gửi yêu cầu đăng ký thuê và đặt trước trò chơi muốn thuê. Hệ thống sẽ lưu trữ thông tin này và giữ trò chơi trong vòng 12 giờ.
* Số CMND/CCCD: Người thuê cần cung cấp số CMND/CCCD để tránh trường hợp mất đĩa game. Thông tin này sẽ được sử dụng để đảm bảo trách nhiệm của khách hàng và giúp tránh những vấn đề liên quan đến việc cho thuê.
* Đặt cọc tiền thuê: Người thuê cần đặt cọc tiền thuê theo giá thuê thuê theo ngày. Giá thuê sẽ tùy thuộc vào bộ - tình trạng của trò chơi. Nếu thuê nhiều hơn 3 ngày, hệ thống sẽ áp dụng giá ưu đãi hơn, nếu thuê nhiều hơn 7 ngày, giá thuê ưu đãi hơn nữa và nếu thuê nhiều hơn 30 ngày sẽ áp dụng chương trình khuyến mãi.
* Thời gian thuê: Thời gian thuê tối đa là 60 ngày. Người thuê cần thanh toán trước và có thể thanh toán bằng tiền mặt, ví điện tử hoặc thẻ tín dụng.
* Lưu thông tin khách hàng: Hệ thống cần lưu lại thông tin khách hàng và số tiền đặt cọc để dễ dàng quản lý và xử lý các vấn đề liên quan đến việc cho thuê. Nếu khách hàng thuê càng nhiều, giá thuê càng giảm.
# Các trường hợp khác:
* Nhập hàng mỗi khi có đĩa game mới được phát hành hoặc khi thiếu hàng đối với những game đang hot
* Thống kê số lượng đĩa game
* Trường hợp hết đĩa game để cho thuê thì tra cứu xem có đĩa game nào sẽ được trả trong những ngày gần đây không và hẹn khách quay trở lại sau
* Nhân viên cửa hàng được phân quyền theo chức vụ
* Lương nhân viên được tính theo giờ hoặc full time và theo chức vụ
* Thưởng phạt của nhân viên dựa theo cảm tính của chủ
* Cần Website hiển thị dịch vụ cho thuê videogames (chỉ xem và đặt trước)
* Người thuê có thể truy cập vào website để xem thông tin( tên, giá, danh sách, ..)
* Có thể tới tận nơi để thuê hoặc đặt online và giao hàng tận nơi
* Trường hợp người thuê sử dụng dịch vụ giao hàng tận nơi thì người thuê cần quay video lúc mở hàng để tránh trường hợp hàng bị hư hại và phải chịu đền bù