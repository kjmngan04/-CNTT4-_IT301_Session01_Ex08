# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

với size = 3
| Số đơn | n_orders // size | Số trang đúng |
| ------ | ---------------- | ------------- |
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng

start của trang 1: 3
công thức đúng: start = (page - 1) \* size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

vì page = 0 suy ra start = 0, trang 0 không tồn tại
điều kiện cần kiểm tra trước khi lấy đơn: nếu page <= 0, size <= 0, len(orders) == 0 hoặc vị trí bắt đầu vượt quá phạm vi (start < 0) thì trả về list rỗng []

## 4. Bộ nhớ phụ của orders[::-1]

50.000

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i   | Đơn thêm vào kết quả |
| ---- | --- | -------------------- |
| 1    | 3   | DH8004               |
| 2    | 4   | DH8003               |
| 3    | 1   | DH8002               |

vị trí mới nhất: start = n - 1 - (page - 1) \* size
kết quả trang 2: ['DH8004', 'DH8003', 'DH8002']

## 6. Bảng độ phức tạp

|               | Thời gian | Bộ nhớ phụ |
| ------------- | --------- | ---------- |
| Trước khi sửa | O(n)      | O(n)       |
| Sau khi sửa   | O(size)   | O(size)    |
