## 1. Sơ đồ lớp:
![](https://github.com/UIT-21521875/hello/blob/master/CNPM-db.drawio%20(1).png)
## 2. Danh sách các lớp đối tượng và quan hệ:
## 3. Mô tả chi tiết từng lớp đối tượng:
3.1. Lớp nhân viên:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc    | Ý nghĩa/ghi chú               |
|--------|----------------|---------|--------------|-------------------------------|
| 1      | MANV           | INT     | NOT NULL<br>Khóa chính     | Mã nhân viên                  |
| 2      | HOTEN          | VARCHAR | NOT NULL     | Tối đa 30 ký tự               |
| 3      | CHUCVU         | VARCHAR     | NOT NULL     | Vai trò/chức vụ của nhân viên |
| 4      | TINHTRANG      | BOOL     | 0/false: Đã nghỉ việc<BR>1/true: Đang làm việc     | Tình trạng của nhân viên      |
| 5      | NGBDL          | DATE    |              | Ngày bắt đầu làm việc        |
| 6      | MATT           | INT     | NOT NULL<br>Khóa ngoại của bảng NHANVIEN tham chiếu đến khóa chính của bảng THONGTIN     | Thông tin cá nhân của nhân viên |


3.2. Lớp sản phẩm:
| Thứ tự | Tên thuộc tính   | Kiểu    | Ràng buộc    | Ý nghĩa/ghi chú                         |
|--------|-----------------|---------|--------------|-----------------------------------------|
| 1      | MASP            | INT     | NOT NULL<br>Khóa chính     | Mã sản phẩm                             |
| 2      | TINHTRANGSP     | VARCHAR     | NOT NULL     | Tình trạng sản phẩm                     |
| 3      | TINHTRANGTHUE   | VARCHAR     | NOT NULL     | Tình trạng cho thuê của sản phẩm        |
| 4      | SOLUONG         | INT     |              | Số lượng sản phẩm khả dụng                      |
| 5      | MATTCB          | INT     | NOT NULL<br>Khóa ngoại của bảng SANPHAM tham chiếu đến khóa chính của bảng THONGTINCB     | Mã thông tin chi tiết bảo hành sản phẩm |
| 6      | MATTCT          | INT     | NOT NULL<br>Khóa ngoại của bảng SANPHAM tham chiếu đến khóa chính của bảng THONGTINCT     | Mã thông tin chi tiết cho thuê sản phẩm |


3.3. Lớp nhập kho:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc    | Ý nghĩa/ghi chú                      |
|--------|----------------|---------|--------------|--------------------------------------|
| 1      | MANK           | INT     | NOT NULL<br>Khóa chính     | Mã nhập kho                           |
| 2      | MACTNK         | INT     | NOT NULL<br>Khóa ngoại của bảng nhập kho tham chiếu đến khóa chính của bảng CTNHAPKHO     | Mã chi tiết nhập kho |
| 3      | MASP           | INT     | NOT NULL<br>Khóa ngoại của bảng NHAPKHO tham chiếu đến khóa chính của bảng SANPHAM     | Mã sản phẩm             |


3.4. Lớp thông tin:
| Thứ tự | Tên thuộc tính | Kiểu    | Ràng buộc    | Ý nghĩa/ghi chú                |
|--------|----------------|---------|--------------|--------------------------------|
| 1      | MATT           | INT     | NOT NULL<br>Khóa chính     | Mã thông tin cá nhân           |
| 2      | CCCD           | INT | NOT NULL     | Số CCCD/CMND         |
| 3      | SODT           | VARCHAR |              | Số điện thoại                  |
| 4      | NGSINH         | DATE    |              | Ngày sinh                       |
| 5      | EMAIL          | VARCHAR |              | Địa chỉ email                  |
| 6      | DIACHI         | VARCHAR |     NOT NULL         | Địa chỉ                        |





