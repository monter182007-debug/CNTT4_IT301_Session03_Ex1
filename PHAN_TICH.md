# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ       | Thông báo trong các bẫy                                                                                           |
| ----------- | ----------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 1           | Không                  | Danh sách đơn và tiền thu hộ | Không                                                                                                                |
| 2           | str,float               | Tạo đơn mới trong mảng        | Mã trống, Mã đã tồn tại, người nhận trống, quận trống, tiền thu hộ không phải số nguyên không âm |
| 3           | str                     | In ra đơn tìm thấy             | Mã tra cứu gõ không chuẩn hoặc không có                                                                       |
| 4           | str                     | In ra số đơn trong quận        | Tên quận ko tồn tại                                                                                               |
| Menu        | int                     | Hiển thị các chức năng        | Nhập số nằm ngoài menu hoặc là chữ ko tồn tại                                                               |

## 2. Luồng chương trình

Thứ 1: Mở menu và nhập lựa chọn

+ Nếu chọn 1: Thì sẽ cho bạn xem danh sách và tổng tiền thu hộ của
+ Nếu chọn 2:
  + Nhập mã đơn , tên khách hàng , địa chỉ, tiền
  + Nếu đúng : Thì sẽ cho phép thêm mới vào mảng đơn hàng
  + Nếu sai: THông báo và yêu cầu người dùng nhập lại
+ Nếu chọn 3:
  + Nhập mã đơn
  + Nếu đúng : Hiển thị đơn hàng theo mã đơn vừa tìm được
  + Nếu sai: Thông báo
+ Nếu chọn 4:
  + Nhập tên quận
  + Nếu đúng : Thì sẽ tính tổng số đơn trong quận đó
  + Nếu sai: Thì Thông báo đến người dùng

## 3. Số lần so sánh của tra cứu

| Trường hợp  | 5 đơn mẫu | n đơn |
| -------------- | ------------ | ------- |
| Mã ở đầu   | GH1001       | 1       |
| Mã ở cuối   | GH1005       | 5       |
| Mã không có | GH9999       | 5       |

## 4. Big-O
