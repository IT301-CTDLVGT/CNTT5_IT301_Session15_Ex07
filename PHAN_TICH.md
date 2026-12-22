# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay thêm 89

Chạy tay mã hiện tại với `board = [49, 79, 99, 99, 149]` và `price = 89`:

- Trước vòng lặp: `board.append(89)` tạo `board = [49, 79, 99, 99, 149, 89]` (`len(board) = 6`), khởi tạo `j = len(board) - 2 = 4`.

| j | So sánh (`j > 0 and board[j] >= 89`) | Dịch? | board |
|---|---|---|---|
| 4 | `4 > 0` (Đúng) và `board[4] = 149 >= 89` (Đúng) | Có: `board[5] = board[4]` (149), `j` giảm thành `3` | `[49, 79, 99, 99, 149, 149]` |
| 3 | `3 > 0` (Đúng) và `board[3] = 99 >= 89` (Đúng) | Có: `board[4] = board[3]` (99), `j` giảm thành `2` | `[49, 79, 99, 99, 99, 149]` |
| 2 | `2 > 0` (Đúng) và `board[2] = 99 >= 89` (Đúng) | Có: `board[3] = board[2]` (99), `j` giảm thành `1` | `[49, 79, 99, 99, 99, 149]` |
| 1 | `1 > 0` (Đúng) và `board[1] = 79 >= 89` (Sai) | Không (dừng vòng lặp) | `[49, 79, 99, 99, 99, 149]` |

- Sau vòng lặp (dòng 9): đặt giá mới vào ô `j + 1 = 1 + 1 = 2`, tức `board[2] = 89` -> `board = [49, 79, 89, 99, 99, 149]`.
- Giá trị trả về (dòng 10): `return j` trả về **`1`** (sai, lệch trước 1 ô so với vị trí thực tế `2`).

## 2. Thêm 29

Chạy tay mã hiện tại khi thêm `29` vào bảng `[49, 79, 89, 99, 99, 99, 149]` (trạng thái sau khi đã thêm `89` và `99`):

- `board.append(29)` -> `board = [49, 79, 89, 99, 99, 99, 149, 29]`, khởi tạo `j = 6`.
- Các lượt `j = 6` (`149`), `j = 5` (`99`), `j = 4` (`99`), `j = 3` (`99`), `j = 2` (`89`), `j = 1` (`79`) đều thỏa `j > 0` và `board[j] >= 29`, nên lần lượt bị dịch sang phải 1 ô; `j` giảm xuống `0`.
- **Vòng dịch dừng tại `j = 0`**: vì điều kiện ở dòng 6 là `j > 0` (`0 > 0` là **Sai**), vòng `while` kết thúc ngay mà **không kiểm tra và không dịch `board[0] = 49`**.
- **Vì sao 29 không lên được ô 0**: do vòng lặp dừng ở `j = 0`, dòng 9 đặt `board[j + 1] = board[1] = 29`, khiến `49` giữ nguyên ở ô `0` và `29` bị kẹt ở ô `1` (`[49, 29, 79, 89, 99, 99, 99, 149]`). Muốn `29` lên ô `0`, vòng lặp phải xét cả `j = 0` (dùng `j >= 0`) để dịch `49` sang ô `1` và giảm `j` về `-1`, khi đó `j + 1 = 0`.

## 3. Thêm 99 khi đã có hai món 99

Xét bảng `[49, 79, 89, 99, 99, 149]` (đã có hai món `99` cũ ở vị trí `3` và `4`) khi thêm `price = 99`:

- **Vị trí bị đặt trong mã hiện tại**: sau `board.append(99)` (`j = 5`), vòng lặp dịch `149` (`j = 5`), rồi tại `j = 4` (`99 >= 99` Đúng) và `j = 3` (`99 >= 99` Đúng) vẫn tiếp tục dịch cả hai món `99` cũ sang vị trí `5` và `4`, dừng ở `j = 2` (`89 >= 99` Sai). Do đó món `99` mới bị đặt vào ô `j + 1 = 3` (đứng **trước** hai món `99` cũ; ngoài ra hàm còn trả về `j = 2`).
- **Vị trí đúng theo quy tắc của đề**: món mới phải đứng **sau** mọi món cùng giá đã có, nên món `99` mới phải được đặt ở vị trí **`5`** (ngay sau hai món `99` cũ ở ô `3`, `4` và trước `149` ở ô `6`).
- **Dòng gây khác biệt**: **dòng 6** (`while j > 0 and board[j] >= price:`), cụ thể là toán tử `>=` đã dịch luôn các phần tử có giá bằng `price`. Cần sửa thành `>` (`board[j] > price`) để chỉ dịch các món đắt hơn.

## 4. Lỗi vị trí trả về

- **Dòng làm vị trí trả về sai**: **dòng 10** (`return j`). Ở dòng 9, món mới được đặt vào ô `board[j + 1]`, nên chỉ số thực tế của món mới là `j + 1`, không phải `j`. Vì trả về `j`, vị trí trả về luôn nhỏ hơn vị trí thật 1 đơn vị.
- **Vì sao bảng trống trả về `-1`**:
  - Khi `board = []` và thêm `59`:
    - Dòng 4: `board.append(59)` -> `board = [59]`, `len(board) = 1`.
    - Dòng 5: `j = len(board) - 2 = 1 - 2 = -1`.
    - Dòng 6: điều kiện `j > 0` (`-1 > 0`) là Sai -> vòng `while` không chạy.
    - Dòng 9: `board[j + 1] = board[0] = 59`.
    - Dòng 10: `return j` trả về **`-1`** thay vì `j + 1 = 0`.

## 5. Danh sách lỗi và dữ liệu làm lộ

Có tất cả **3 lỗi** (2 lỗi ở dòng 6 và 1 lỗi ở dòng 10):

| Lỗi | Dòng | Dữ liệu làm lộ (nhỏ nhất) |
|---|---|---|
| Điều kiện dừng `j > 0` bỏ qua phần tử đầu `board[0]` (phải là `j >= 0`) | 6 | `board = [49]`, `price = 29` (mã cũ ra `[49, 29]` thay vì `[29, 49]`) |
| So sánh `board[j] >= price` dịch cả phần tử cùng giá (phải là `board[j] > price`) | 6 | `board = [49, 99]`, `price = 99` (đặt ở ô `1` thay vì ô `2`; nếu xét riêng khi đã sửa `j >= 0` thì nhỏ nhất là `board = [99]`, `price = 99`) |
| Trả về `j` thay vì `j + 1` (lệch trước 1 ô) | 10 | `board = []`, `price = 59` (trả về `-1` thay vì `0`) |

## 6. Số phép so sánh khi thêm một món

Sau khi sửa (`while j >= 0 and board[j] > price:`), xét số phép so sánh giá trị `board[j] > price` khi thêm một món vào bảng đang có $n$ món:

- **Ít nhất**:
  - Nếu bảng trống ($n = 0$): **0 phép so sánh** giá trị (vì `j = -1`, điều kiện `j >= 0` sai ngay).
  - Nếu bảng có ít nhất 1 món ($n \ge 1$): **1 phép so sánh**, xảy ra khi món mới đắt hơn hoặc bằng món đắt nhất hiện có (`price >= board[n - 1]`). Ở lượt đầu `j = n - 1`, phép so sánh `board[n - 1] > price` cho kết quả Sai và vòng lặp dừng ngay.
- **Nhiều nhất**: **$n$ phép so sánh**, xảy ra khi món mới rẻ hơn tất cả các món hiện có (`price < board[0]`). Khi đó vòng lặp phải so sánh `price` với toàn bộ $n$ phần tử từ `j = n - 1` lùi về `j = 0`, tất cả đều cho kết quả Đúng, rồi mới dừng khi `j = -1`.

## 7. So với xếp lại cả bảng

Khi bảng đã có $n$ món xếp tăng dần và ta thêm 1 món mới vào cuối (tổng $n + 1$ phần tử):

- **Chèn một lượt (`insert_sorted`)**: chỉ chèn đúng phần tử mới ở chỉ số $n$, tốn từ **$1$ đến $n$ phép so sánh** (trung bình $\approx n/2$). Trường hợp tốt nhất (món mới đắt nhất) chỉ tốn **1 phép so sánh** ($O(1)$).
- **Thêm vào cuối rồi gọi lại Insertion sort cho cả bảng**: vòng ngoài vẫn phải duyệt qua toàn bộ $i = 1, 2, \dots, n$. Với $n - 1$ phần tử đầu ($i = 1 \dots n - 1$) vốn đã đứng đúng chỗ, mỗi lượt vẫn mất thêm **1 phép so sánh** để kiểm tra `board[i - 1] > key`, cộng thêm $1 \dots n$ phép so sánh ở lượt cuối $i = n$. Tổng số phép so sánh là từ **$n$ đến $2n - 1$ phép**.
- **Lợi ích của chèn một lượt**: luôn tiết kiệm được đúng **$n - 1$ phép so sánh thừa** cho mỗi lần thêm món; đặc biệt với trường hợp tốt nhất (thêm món đắt nhất), giảm từ $n$ phép ($O(n)$) xuống chỉ còn 1 phép ($O(1)$).

## 8. Bộ dữ liệu thử

| Trường hợp / Dữ liệu | board và vị trí mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng trống: `board = []`, `price = 59` | `pos = 0`, `board = [59]` | `pos = 0`, `board = [59]` (Đạt) |
| Giá rẻ nhất: `board = [49, 79, 99]`, `price = 29` | `pos = 0`, `board = [29, 49, 79, 99]` | `pos = 0`, `board = [29, 49, 79, 99]` (Đạt) |
| Giá đắt nhất: `board = [49, 79, 99]`, `price = 199` | `pos = 3`, `board = [49, 79, 99, 199]` | `pos = 3`, `board = [49, 79, 99, 199]` (Đạt) |
| Giá trùng: `board = [49, 99, 99, 149]`, `price = 99` | `pos = 3`, `board = [49, 99, 99, 99, 149]` | `pos = 3`, `board = [49, 99, 99, 99, 149]` (Đạt) |
| Giá ở giữa: `board = [49, 79, 99, 99, 149]`, `price = 89` | `pos = 2`, `board = [49, 79, 89, 99, 99, 149]` | `pos = 2`, `board = [49, 79, 89, 99, 99, 149]` (Đạt) |
