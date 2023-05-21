![](https://github.com/UIT-21521875/hello/blob/master/M%C3%A0n%20h%C3%ACnh%20ch%E1%BB%89nh%20s%E1%BB%ADa%20th%C3%B4ng%20tin%20nh%C3%A2n%20vi%C3%AAn%20(1).png)


#Mô tả
| Thứ tự | Tên trường | Ý nghĩa |
| --- | --- | --- |
| 1 | Họ và tên | Họ và tên nhân viên. |
| 2 | CMND/CCCD | Số CMND hoặc CCCD. |
| 3 | Số điện thoại | Số điện thoại liên lạc của nhân viên. |
| 4 | E-mail | Email cá nhân của nhân viên. |
| 5 | Ngày vào làm | Ngày nhân viên được nhận vào làm. |
| 6 | Địa chỉ | Địa chỉ hiện trú của nhân viên. |
| 7 | Bộ phận phụ trách | Bộ phận mà nhân viên phụ trách, hoặc là quản lý bán hàng, hoặc là quản lý chăm sóc khách hàng, hoặc là quản lý kho. |
| 8 | Nút "LƯU" | Lưu thông tin nhân viên vào hệ thống. |

#Các biến cố và xử lý trên màn hình

Thứ tự | Tên sự kiện | Xử lý
-------|------------|-----
1 | Sửa nội dung trường "Họ và tên" | Kiểm tra ký tự có phải là chữ cái không, nếu không phải thì hiện thông báo vi phạm và xóa ký tự vừa nhập.
2 | Sửa nội dung trường "Số điện thoại" | Kiểm tra ký tự có phải là chữ số và chuỗi ký tự có độ dài là 10, nếu không phải thì hiện thông báo vi phạm và xóa ký tự vừa nhập.
3 | Sửa nội dung trường "CMND/CCCD" | Kiểm tra ký tự có phải là chữ số và độ dài chuỗi là 9 hoặc 12, nếu không phải thì hiện thông báo vi phạm và xóa ký tự vừa nhập.
4 | Nhấn phím Enter sau khi sửa trường "E-mail" | Kiểm tra chuỗi ký tự chỉ chứa 1 ký tự "@" nằm giữa không, nếu vi phạm thì hiện cảnh báo và xóa chuỗi ký tự vừa nhập.
5 | Chọn ngày tháng trong "Ngày vào làm" | Kiểm tra ngày nhập vào có lớn hơn ngày hiện tại và trừ đi ngày sinh có lớn hơn 18 năm không, nếu vi phạm thì hiện cảnh báo chọn lại.
6 | Nháy chuột vào nút "LƯU" | Kiểm tra tất cả các trường nhập thông tin đã đầy đủ và hợp lệ chưa, nếu đầy đủ thì tiến hành lưu và đóng cửa sổ, nếu chưa thì thông báo nhập lại thông tin được chỉ định.
