# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số chuyến từng giờ | Không nhập thêm (`choice = "1"`) | `0h: 40 chuyến` ... `23h: 70 chuyến`, cuối cùng `Có 24 giờ` | Không đổi list `trips` (Bẫy 4) |
| 2. Khung giờ đông nhất | `k` (chuỗi -> `int` qua `check_window`, `1 <= k <= n`) | `Đông nhất: <s>h-<e>h, <tổng> chuyến` | `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (Bẫy 3); bằng nhau chọn khung sớm nhất (Bẫy 1) |
| 3. Khung giờ vắng nhất | `k` (chuỗi -> `int` qua `check_window`, `1 <= k <= n`) | `Vắng nhất: <s>h-<e>h, <tổng> chuyến` | `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (Bẫy 3); bằng nhau chọn khung sớm nhất (Bẫy 1) |
| 4. Trung bình trượt | `k` (chuỗi -> `int` qua `check_window`, `1 <= k <= n`) | `Trung bình trượt <k> giờ (<m> khung): <v1> <v2> ...` | `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (Bẫy 3); `k = 1` -> 24 khung, `k = 24` -> 1 khung (Bẫy 2) |
| 5. Thoát | `choice = "5"` | `Tạm biệt!` | Dừng vòng lặp sạch sẽ |
| Menu khác | Chuỗi bất kỳ khác `1..5` | - | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `trips = make_trips()`, `hours = len(trips)`.
2. Vào vòng lặp `while True`:
   - Gọi `show_menu()` và đọc `choice`.
   - Nếu `choice == "1"`: in từng giờ và `Có <hours> giờ`.
   - Nếu `choice == "2" | "3" | "4"`: gọi `check_window(raw, hours)`. Nếu `ValueError`, in `Lỗi: <message>` và quay lại menu. Nếu hợp lệ, gọi hàm nghiệp vụ tương ứng (`busiest`, `quietest`, `moving_average`) và in kết quả.
   - Nếu `choice == "5"`: in `Tạm biệt!` và `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Các bước, lưu đồ của window_sums; chạy tay k = 3

**Các bước `window_sums(trips, k)`:**
- **B1:** Đặt `n = len(trips)`. Nếu `n == 0` hoặc `k <= 0` hoặc `k > n`, trả `[]`.
- **B2:** Tính `current_sum = sum(trips[:k])`, khởi tạo `sums = [current_sum]`.
- **B3:** Lặp `i` từ `k` đến `n - 1`.
- **B4:** Cập nhật `current_sum = current_sum + trips[i] - trips[i - k]`.
- **B5:** Thêm `current_sum` vào `sums`.
- **B6:** Sau vòng lặp, trả `sums`.

**Lưu đồ:**
```text
[Bắt đầu] -> [n == 0 or k <= 0 or k > n?] --Có--> [Trả []]
                     | Không
                     v
        [current_sum = sum(trips[:k])]
                     |
                     v
          [sums = [current_sum]; i = k]
                     |
                     v
              [i < n?] --Không--> [Trả sums]
                     | Có
                     v
     [current_sum += trips[i] - trips[i-k]]
                     |
                     v
         [sums.append(current_sum); i += 1]
                     |
                     +------> quay lại [i < n?]