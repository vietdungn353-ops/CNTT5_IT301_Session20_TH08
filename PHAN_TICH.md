# Phân tích và thiết kế: tốc độ bốc dỡ Gemadept

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ cập bến | `str` lựa chọn `"1"` | Từng dòng `<mã tàu> \| <số container> container` | Hàng chờ rỗng: không in dòng tàu nào |
| 2. Thêm tàu | `str` mã tàu, `str` số container | `Đã thêm <mã>` | Sai mã: `Lỗi: Mã tàu phải có dạng GMD và 2 chữ số`; trùng mã: `Lỗi: Mã tàu đã có: <mã>`; sai số cont: `Lỗi: Số container phải là số nguyên từ 1 đến 5000` |
| 3. Chọn giải pháp | `str` `"1"` hoặc `"2"` | `Đang dùng giải pháp <1\|2>` | Sai lựa chọn: `Lỗi: Giải pháp phải là 1 hoặc 2` |
| 4. Tìm tốc độ nhỏ nhất | `str` số giờ cho phép | Từng dòng tàu + số giờ, `Tốc độ nhỏ nhất: <s> container/giờ, tổng <h>/<T> giờ`, `Giải pháp <g>: <k> lần kiểm tra` | Giờ ngoài `1..10000`: `Lỗi: Số giờ phải là số nguyên từ 1 đến 10000`; chưa có tàu: `Lỗi: Chưa có tàu nào`; không kịp: `Lỗi: Không thể xong <n> tàu trong <T> giờ` |
| 5. Đo so sánh hai giải pháp | `sizes=(100, 200, 400)` | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| kiểm tra 1 \| kiểm tra 2` | Hạt giống cố định `20`; không đổi hàng chờ hiện tại |
| 6. Thoát | `str` lựa chọn `"6"` | `Tạm biệt!` | Lựa chọn ngoài `1-6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `ships = make_ships()`, mặc định `solver_id = "2"`, `solver = choose("2")`.
2. Vào vòng lặp `while True`: gọi `show_menu()`, đọc `choice = input(...).strip()`.
3. Nhánh `1`: in danh sách tàu theo thứ tự cập bến.
4. Nhánh `2`: gọi `add_ship(ships, raw_code, raw_count)`, in xác nhận hoặc `Lỗi: <error>`.
5. Nhánh `3`: in menu phụ, gọi `choose(raw_solver)`, cập nhật `solver` và `solver_id` hoặc `Lỗi: <error>`.
6. Nhánh `4`: gọi `check_hours(raw_hours)` và `solver(ships, hours)`, in chi tiết từng tàu, dòng tổng hợp và số lần kiểm tra; bắt `ValueError`.
7. Nhánh `5`: gọi `benchmark()` và in bảng so sánh.
8. Nhánh `6`: in `Tạm biệt!` và `break`.
9. Nhánh khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Hai giải pháp: ý tưởng, tính đơn điệu, mã giả

- **Giải pháp 1 (`min_speed_v1`)**: thử tuần tự `speed = 1, 2, 3, ...` cho đến khi `hours_needed(ships, speed) <= hours`.
- **Giải pháp 2 (`min_speed_v2`)**: tìm kiếm nhị phân trên đoạn `[1, max_count]` để tìm tốc độ nhỏ nhất thỏa mãn `hours_needed(ships, mid) <= hours`.

Bảng `hours_needed` trên dữ liệu mẫu (`[340, 125, 610, 90, 455]`, `len = 5`):

| Tốc độ `s` | Số giờ từng tàu | `hours_needed` | Nhận xét với `T = 20` |
|---|---|---|---|
| 1 | 340, 125, 610, 90, 455 | 1620 | Không kịp |
| 50 | 7, 3, 13, 2, 10 | 35 | Không kịp |
| 90 | 4, 2, 7, 1, 6 | 20 | Kịp (nhỏ nhất) |
| 100 | 4, 2, 7, 1, 5 | 19 | Kịp |
| 610 | 1, 1, 1, 1, 1 | 5 | Kịp (mọi tàu tối đa 1 giờ) |

- **Tính đơn điệu**: khi `s` tăng, `ceil(c / s)` không tăng nên tổng giờ `hours_needed(ships, s)` giảm dần (đơn điệu không tăng).
- **Vì sao đoạn tìm là `[1, max_count]`**: tốc độ tối thiểu phải `>= 1`; nếu vượt `max_count = max(c)`, mọi tàu đều mất đúng `1` giờ nên tăng tốc độ thêm không giảm được tổng giờ.

## 4. Giải pháp 2: bất biến, chạy tay 20 giờ

- **Bất biến của `best`**: tại mọi bước lặp, `best` luôn lưu một tốc độ hợp lệ (`hours_needed(ships, best) <= hours`) nhỏ nhất từng gặp trong các miền đã kiểm tra, và đáp án tối ưu luôn nằm trong `[lo, best]`.
- **Chạy tay với `T = 20`** (`lo = 1, hi = 610, best = 610`):
  1. `mid = 305` -> `hours = 7 <= 20` -> `best = 305, hi = 304`.
  2. `mid = 152` -> `hours = 14 <= 20` -> `best = 152, hi = 151`.
  3. `mid = 76` -> `hours = 24 > 20` -> `lo = 77`.
  4. `mid = 114` -> `hours = 17 <= 20` -> `best = 114, hi = 113`.
  5. `mid = 95` -> `hours = 20 <= 20` -> `best = 95, hi = 94`.
  6. `mid = 85` -> `hours = 21 > 20` -> `lo = 86`.
  7. `mid = 90` -> `hours = 20 <= 20` -> `best = 90, hi = 89`.
  8. `mid = 87` -> `hours = 21 > 20` -> `lo = 88`.
  9. `mid = 88` -> `hours = 21 > 20` -> `lo = 89`.
  10. `mid = 89` -> `hours = 21 > 20` -> `lo = 90 > hi`, dừng -> trả `(90, 10)`.

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ | Chậm, $O(S^* \cdot n)$ | Rất nhanh, $O(n \log M)$ |
| Bộ nhớ | $O(1)$ phụ | $O(1)$ phụ |
| Độ dễ đọc | Rất cao (vòng lặp thẳng) | Cao (mẫu binary search trên đáp án) |
| Dễ bảo trì | Dễ hỏng khi dữ liệu lớn (timeout) | Ổn định, có cận biên rõ ràng |
| Phù hợp bối cảnh | Chỉ hợp khi $S^*$ rất nhỏ | Phù hợp điều độ thực tế & cao điểm |


## 6. Lựa chọn

Chọn **Giải pháp 2 (`min_speed_v2`)** làm mặc định vì giữ nguyên độ chính xác và bộ nhớ $O(1)$ như Giải pháp 1 nhưng giảm số lần kiểm tra từ hàng trăm/nghìn xuống còn khoảng $\lceil \log_2 M \rceil$ (tối đa $\le 13$ lần cho $M \le 5000$), đáp ứng tốt cả hàng chờ 100.000 tàu.
