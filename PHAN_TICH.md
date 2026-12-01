# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2| 2|
| 7 | 2| 3|
| 0 | 0 // 3| 0|

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng
- Với mã hiện tại start = page * size , khi page = 1, size = 3 => start = 3
- Đơn mới nhất nằm ở vị trí index = 0
- Công thức: start = (page - 1) * size


## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
- Theo mã hiện tại: start = 0 * 3 = 0 => newest_first[0:0+3] = newest_first[0:3] => Cắt từ phần tử ở vị trí index = 0 đến phần tử có vị trí index = 2 nên trang 0 hiện đơn
- Điều kiện cần kiểm tra là page <= 0, size <= 0    

## 4. Bộ nhớ phụ của orders[::-1]
- Lát cắt `orders[::-1]` tạo thêm 50.000 phần tử với khách có 50.000 đơn
- Bộ nhớ phụ của get_page hiện tại là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3| DH8004|
| 2 | 2| DH8003|
| 3 | 1| DH8001|

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n)| O(n)|
| Sau khi sửa | O(1)| O(1)|
