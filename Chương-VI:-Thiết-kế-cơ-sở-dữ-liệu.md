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







