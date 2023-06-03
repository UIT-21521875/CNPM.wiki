## 1. Lược đồ cơ sở dữ liệu:
![](https://github.com/UIT-21521875/hello/blob/master/Screenshot%202023-05-29%20152645.png)
## 2. Danh sách các bảng và quan hệ:
## 3. Mô tả chi tiết từng bảng:
3.1. Bảng sản phẩm:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                                          | Ý nghĩa/ghi chú          |
| ------ | -------------- | -------- | -------------------------------------------------- | ------------------------ |
| 1      | MASP           | INT      | NOT NULL<br>Khóa chính                            | Mã sản phẩm              |
| 2      | MATL           | INT      | NOT NULL<br>Khóa ngoại của bảng SANPHAM tham chiếu đến khóa chính của bảng THELOAI | Mã thể loại sản phẩm     |
| 3      | TENSP          | VARCHAR  | NOT NULL                                           | Tên sản phẩm             |
| 4      | NHAPH          | VARCHAR  | NOT NULL                                           | Nhà phát hành sản phẩm   |
| 5      | NGPH           | DATE     |                                                    | Ngày phát hành          |
| 6      | NENTANG        | VARCHAR  | NOT NULL                                           | Nền tảng sản phẩm        |
| 7      | GIATHUE        | DECIMAL  | NOT NULL                                           | Giá thuê sản phẩm        |


3.2. Bảng thể loại:

| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc                      | Ý nghĩa/ghi chú           |
| ------ | -------------- | ------- | ------------------------------ | ------------------------- |
| 1      | MATL           | INT     | NOT NULL<br>Khóa chính        | Mã thể loại               |
| 2      | TENTL          | VARCHAR | NOT NULL                       | Tên thể loại              |


3.3. Bảng thông tin:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc    | Ý nghĩa/ghi chú         |
|--------|----------------|---------|--------------|-------------------------|
| 1      | MATT           | INT     | NOT NULL<br>Khóa chính | Mã thông tin cá nhân     |
| 2      | CCCD           | INT     | NOT NULL     | Số CCCD/CMND       |
| 3      | HOTEN          | VARCHAR | NOT NULL     | Họ tên                  |
| 4      | SODT           | VARCHAR | NOT NULL     | Số điện thoại           |
| 5      | NGSINH         | DATE    |              | Ngày sinh               |
| 6      | EMAIL          | VARCHAR | NOT NULL     | Địa chỉ email           |
| 7      | DIACHI         | VARCHAR | NOT NULL     | Địa chỉ                 |


3.4. Bảng khách hàng:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc                                          | Ý nghĩa/ghi chú                          |
| ------ | -------------- | ------- | -------------------------------------------------- | ---------------------------------------- |
| 1      | MAKH           | INT     | NOT NULL<br>Khóa chính                            | Mã khách hàng                            |
| 2      | MATT           | INT     | NOT NULL<br>Khóa ngoại của bảng KHACHHANG tham chiếu đến khóa chính của bảng THONGTIN | Mã thông tin cá nhân của khách hàng       |
| 3      | DIEMTICH       | INT     | NOT NULL<br>DEFAULT 0                              | Điểm tích lũy của khách hàng              |


3.5. Bảng phiếu CSKH:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc                                          | Ý nghĩa/ghi chú                            |
| ------ | -------------- | ------- | -------------------------------------------------- | ------------------------------------------ |
| 1      | MACSKH         | INT     | NOT NULL<br>Khóa chính                            | Mã phiếu chăm sóc khách hàng                |
| 2      | MAKH           | INT     | NOT NULL<br>Khóa ngoại của bảng PHIEUCSKH tham chiếu đến khóa chính của bảng KHACHHANG | Mã khách hàng                             |
| 3      | NGLAP          | DATE    | NOT NULL<br>DEFAULT GETDATE()                      | Ngày lập phiếu chăm sóc khách hàng (mặc định là ngày hiện tại) |
| 4      | NOIDUNG        | VARCHAR | NOT NULL                                           | Nội dung phiếu chăm sóc khách hàng          |


3.6. Bảng nhân viên:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc                                                                                                                                                                                | Ý nghĩa/ghi chú                     |
| ------ | -------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| 1      | MANV           | INT     | NOT NULL<br>Khóa chính                                                                                                                                                        | Mã nhân viên                        |
| 2      | MATT           | INT     | NOT NULL<br>Khóa ngoại của bảng NHANVIEN tham chiếu đến khóa chính của bảng THONGTIN                                                                                                     | Mã thông tin cá nhân của nhân viên  |
| 3      | CHUCVU         | VARCHAR | NOT NULL                                                                                                                                                                                | Vai trò/chức vụ của nhân viên       |
| 4      | TINHTRANG      | INT     | NOT NULL<br>DEFAULT 0<br>1: Đang làm việc<br>0: Chưa làm việc                                                                                                                           | Tình trạng làm việc của nhân viên    |
| 5      | NGBDL          | DATE    | NOT NULL                                                                                                                                                                                | Ngày bắt đầu làm việc               |


3.7. Bảng chương trình ưu đãi:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                            | Ý nghĩa/ghi chú                   |
| ------ | -------------- | -------- | ------------------------------------ | --------------------------------- |
| 1      | MACTUD         | INT      | NOT NULL<br>Khóa chính              | Mã chương trình ưu đãi            |
| 2      | TENCTUD        | VARCHAR  | NOT NULL                             | Tên chương trình ưu đãi           |
| 3      | MOTA           | VARCHAR  | NOT NULL<br>DEFAULT N'Chưa có mô tả' | Mô tả chương trình ưu đãi         |
| 4      | NGBD           | DATE     | NOT NULL                             | Ngày bắt đầu chương trình ưu đãi |
| 5      | NGKT           | DATE     | NOT NULL                             | Ngày kết thúc chương trình ưu đãi |


3.8. Bảng hóa đơn:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc                                          | Ý nghĩa/ghi chú                |
| ------ | -------------- | ------- | -------------------------------------------------- | ------------------------------ |
| 1      | MAHD           | INT     | NOT NULL<br>Khóa chính                            | Mã hóa đơn                     |
| 2      | MANV           | INT     | NOT NULL<br>Khóa ngoại của bảng HOADON tham chiếu đến khóa chính của bảng NHANVIEN | Mã nhân viên                   |
| 3      | MAKH           | INT     | NOT NULL<br>Khóa ngoại của bảng HOADON tham chiếu đến khóa chính của bảng KHACHHANG | Mã khách hàng                  |
| 4      | MACTUD         | INT     | NOT NULL<br>Khóa ngoại của bảng HOADON tham chiếu đến khóa chính của bảng CTUUDAI   | Mã chương trình ưu đãi         |
| 5      | NGLAPHD        | DATE    | NOT NULL                                           | Ngày lập hóa đơn               |
| 6      | NGTRAG         | DATE    | NOT NULL                                           | Ngày trả hàng                  |
| 7      | TONGTIEN       | DECIMAL | NOT NULL<br>DEFAULT 0                              | Tổng tiền của hóa đơn (mặc định 0) |


3.9. Bảng chi tiết hóa đơn:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                                             | Ý nghĩa/ghi chú                   |
| ------ | -------------- | -------- | ----------------------------------------------------- | --------------------------------- |
| 1      | MACTHD         | INT      | NOT NULL<br>Khóa chính                               | Mã chi tiết hóa đơn               |
| 2      | MAHD           | INT      | NOT NULL<br>Khóa ngoại của bảng CHITIETHD tham chiếu đến khóa chính của bảng HOADON | Mã hóa đơn                        |
| 3      | MASP           | INT      | NOT NULL<br>Khóa ngoại của bảng CHITIETHD tham chiếu đến khóa chính của bảng SANPHAM | Mã sản phẩm                       |
| 4      | COUNT          | INT      | NOT NULL<br>DEFAULT 0                                 | Số lượng sản phẩm trong chi tiết  |


3.10. Bảng báo cáo:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                                          | Ý nghĩa/ghi chú                       |
| ------ | -------------- | -------- | -------------------------------------------------- | ------------------------------------- |
| 1      | MABC           | INT      | NOT NULL<br>Khóa chính                            | Mã báo cáo                             |
| 2      | MAHD           | INT      | NOT NULL<br>Khóa ngoại của bảng BAOCAO tham chiếu đến khóa chính của bảng HOADON | Mã hóa đơn                             |
| 3      | THANGBC        | INT      | NOT NULL                                           | Tháng báo cáo                          |
| 4      | NGLAPBC        | DATE     | NOT NULL                                           | Ngày lập báo cáo                       |
| 5      | DOANHTHU       | DECIMAL  | NOT NULL<br>DEFAULT 0                              | Doanh thu của báo cáo (mặc định là 0)  |


3.11. Bảng tình trạng sản phẩm:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc    | Ý nghĩa/ghi chú    |
| ------ | -------------- | ------- | ------------ | ------------------ |
| 1      | MATTSP         | INT     | NOT NULL<br>Khóa chính     | Mã tình trạng sản phẩm |
| 2      | TRANGTHAI      | VARCHAR | NOT NULL     | Trạng thái sản phẩm |


3.12. Bảng kho:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                                          | Ý nghĩa/ghi chú                |
| ------ | -------------- | -------- | -------------------------------------------------- | ------------------------------ |
| 1      | MAKHO          | INT      | NOT NULL<br>Khóa chính                            | Mã thứ tự trong kho hàng                    |
| 2      | MASP           | INT      | NOT NULL<br>Khóa ngoại của bảng KHO tham chiếu đến khóa chính của bảng SANPHAM | Mã sản phẩm                    |
| 3      | MATTSP         | INT      | NOT NULL<br>Khóa ngoại của bảng KHO tham chiếu đến khóa chính của bảng TINHTRANGSP | Mã tình trạng sản phẩm         |
| 4      | SOLUONG        | INT      | NOT NULL                                           | Số lượng sản phẩm trong kho    |


3.13. Bảng nhập kho:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                                          | Ý nghĩa/ghi chú                                     |
| ------ | -------------- | -------- | -------------------------------------------------- | --------------------------------------------------- |
| 1      | MANK           | INT      | NOT NULL<br>Khóa chính                            | Mã nhập kho                                         |
| 2      | MAKHO          | INT      | NOT NULL<br>Khóa ngoại của bảng NHAPKHO tham chiếu đến khóa chính của bảng KHO | Mã thứ tự kho                                              |
| 3      | MANV           | INT      | NOT NULL<br>Khóa ngoại của bảng NHAPKHO tham chiếu đến khóa chính của bảng NHANVIEN | Mã nhân viên                                        |
| 4      | TINHTRANG      | VARCHAR  | NOT NULL<br>DEFAULT N'Đủ hàng'                     | Tình trạng hàng nhập kho (Đủ hàng, Thiếu hàng)      |
| 5      | NGNHAP         | DATE     | NOT NULL                                           | Ngày nhập kho                                      |
| 6      | SOLUONG        | INT      | NOT NULL                                           | Số lượng hàng nhập kho                              |
| 7      | TONGTIEN       | DECIMAL  | NOT NULL                                           | Tổng tiền hàng nhập kho                             |


3.14. Bảng tài khoản:
| Thứ tự | Tên thuộc tính | Kiểu     | Ràng buộc                           | Ý nghĩa/ghi chú                      |
| ------ | -------------- | -------- | ----------------------------------- | ------------------------------------ |
| 1      | USERNAME       | VARCHAR  | NOT NULL<br>Khóa chính                                    | Tên đăng nhập                        |
| 2      | PASSWORD       | VARCHAR  | NOT NULL<br>DEFAULT 0               | Mật khẩu                             |
| 3      | TYPE           | INT      | NOT NULL<br>DEFAULT 0               | Loại tài khoản (1: Chủ cửa hàng, 0: Nhân viên) |


STT | TÊN BẢNG | DIỄN GIẢI
-- | -- | --
1 | [SANPHAM](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng sản phẩm
2 | [THONGTIN](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng thông tin 
3 | [KHACHHANG](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng khách hàng
4 | [THELOAI](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng thể loại
5 | [PHIEUCSKH](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng phiếu CSKH
6 | [NHANVIEN](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng nhân viên
7 | [CTUUDAI](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng chương trình ưu đãi
8 | [HOADON](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng hóa đơn
9 | [CHITIETHD](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng chi tiết hóa đơn
10 | [BAOCAO](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng báo cáo
11 | [TINHTRANGSP](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng tình trạng sản phẩm
12 | [KHO](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng kho
13 | [NHAPKHO](https://github.com/UIT-21521875/CNPM/wiki/User-story) | Bảng nhập kho
14 | [TAIKHOAN](https://github.com/UIT-21521875/CNPM/wiki/User-story)| Bảng tài khoản

















