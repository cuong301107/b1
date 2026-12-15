# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng         | Dữ liệu nhập                  | Kết quả hợp lệ                                                                        | Thông báo trong các bẫy                                                                                                                                                      |
| ----------------- | ----------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------ |
| 1. Xem quầy thuốc | Không cần nhập                | Mỗi thuốc theo dạng `i. Mã                                                            | Tên                                                                                                                                                                          | Số hộp`, rồi `Đang lưu size/capacity ô, đã chép copies lần` | Không có bẫy; ô trống không được xem |
| 2. Nhập thuốc     | Mã, tên, số hộp (string)      | Mã đã có: `Đã cộng thêm <mã>: còn <n> hộp.`; mã mới: `Đã thêm mới <mã>: còn <n> hộp.` | Mã sai: `Lỗi: Mã thuốc phải có dạng LC và 3 chữ số`; số hộp sai: `Lỗi: Số hộp phải là số nguyên dương`; tên mới trống: `Lỗi: Tên thuốc không được để trống`. Quầy giữ nguyên |
| 3. Tra cứu thuốc  | Mã thuốc dạng chuỗi           | `Vị trí i: <tên>, còn <n> hộp (so sánh k mã).`                                        | Không có: `Không có thuốc này (so sánh k mã).`; hoa/thường và khoảng trắng được bỏ qua                                                                                       |
| 4. Bán thuốc      | Mã thuốc và số hộp dạng chuỗi | Trừ số hộp tương ứng, không in thông báo thành công                                   | Mã không có: `Lỗi: Không có thuốc <MÃ>`; số hộp sai: `Lỗi: Số hộp phải là số nguyên dương`; bán quá hàng: `Lỗi: Không đủ hàng: còn <n> hộp`. Quầy giữ nguyên                 |
| 5. Thoát          | click 5                       | Đã đóng quầy. Chúc sức khỏe!                                                          | Lựa chọn ngoài 1-5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`                                                                                                    |

## 2. Luồng chương trình

### 1.

1. Duyệt chỉ số từ `0` đến `size - 1`.
2. Dùng `get(i)` để lấy từng thuốc.
3. In số thứ tự, mã, tên, số hộp.
4. In `size/capacity` và `copies`.

### 2.

1. Đọc mã, tên và số hộp.
2. Bỏ khoảng trắng và đổi mã sang chữ hoa.
3. Kiểm tra mã có đúng dạng `LC` cộng 3 chữ số.
4. Kiểm tra chuỗi số hộp là số nguyên dương.
5. Gọi `find`; nếu tồn tại thì cộng dồn số hộp và bỏ qua tên.
6. Nếu chưa tồn tại, bỏ khoảng trắng tên; nếu tên trống thì báo lỗi.
7. Khi hợp lệ, gọi `append` để thêm thuốc mới vào cuối.

### 3.

1. Đọc mã thuốc.
2. Gọi `find`; hàm này so sánh không phân biệt hoa/thường và đếm `checks`.
3. Nếu tìm thấy, in vị trí 0-based, tên, số hộp và số lần so sánh.
4. Nếu không tìm thấy, in thông báo không có thuốc và số lần so sánh.

### 4.

1. Đọc mã và số hộp.
2. Kiểm tra số hộp là số nguyên dương trước khi thay đổi quầy.
3. Gọi `find`; nếu không có, báo mã không tồn tại.
4. Nếu số bán lớn hơn số hộp hiện có, báo số hộp còn lại.
5. Nếu hợp lệ, trừ số hộp khỏi thuốc.

### menu

1. Tạo quầy mẫu bằng `make_shelf()`.
2. Lặp: in menu, đọc lựa chọn.
3. Với lựa chọn sai hoặc dữ liệu sai, in thông báo và quay lại menu.
4. Chọn `5` thì in lời thoát và kết thúc.

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
| -------- | ---- | -------- | ------ |
| 1        | 1    | 1        | 0      |
| 2        | 2    | 2        | 1      |
| 3        | 3    | 4        | 3      |
| 4        | 4    | 4        | 3      |
| 5        | 5    | 8        | 7      |
| 6        | 6    | 8        | 7      |
| 7        | 7    | 8        | 7      |
| 8        | 8    | 8        | 7      |
| 9        | 9    | 16       | 15     |

Với `n` phần tử, tổng số phần tử đã chép xấp xỉ:

copies = 1 + 2 + 4 + ... + n/2 = n - 1

khi `n` là lũy thừa của 2. Tổng quát, tổng số lần chép thuộc `O(n)`. Khi vùng đầy, phần tử mới được thêm sau khi vùng cũ đã được chép sang vùng mới gấp đôi. Trong `n` lượt thêm, không lần nào thiếu ô chứa; các phần tử ít khi được chép lại vô số lần. Vì tổng chi phí đổi vùng cộng lại tuyến tính, chi phí trung bình của một lần `append` là `O(1)`.

## 4. Tìm theo mã và Big-O

| Thao tác | Trường hợp     | Số lần so sánh / Big-O | Lý do                                               |
| -------- | -------------- | ---------------------- | --------------------------------------------------- |
| `append` | Không đổi vùng | O(1)                   | Gán tại `_data[_size]`                              |
| `append` | Đổi vùng       | O(n)                   | Tạo vùng mới gấp đôi và chép `size` phần tử         |
| `find`   | Mã ở đầu       | 1 lần, O(1)            | Dừng sau khi so sánh phần tử đầu                    |
| `find`   | Mã ở cuối      | `n` lần, O(n)          | Duyệt lần lượt đến phần tử cuối                     |
| `find`   | Mã không có    | `n` lần, O(n)          | Duyệt hết toàn bộ phần tử đang dùng                 |
| `find`   | Tổng quát      | O(n)                   | Trường hợp xấu là không có hoặc ở cuối              |
| `items`  | Mọi trường hợp | O(n)                   | Duyệt đúng `size` phần tử; không lấy ô `None` trống |
