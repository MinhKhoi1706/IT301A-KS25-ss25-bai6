# Phân tích lỗi: công cụ thu nhỏ bộ dữ liệu sai

## 1. Chạy tay mã hiện tại

Đầu vào: `data = [120, 85, 120, 60, 85, 300]` (`range(6)` gồm `k = 0..5`).

| `k` | `data` trước khi bỏ | `smaller` | `fails(smaller)` | `data` sau đó |
|---|---|---|---|---|
| `0` | `[120, 85, 120, 60, 85, 300]` | `[85, 120, 60, 85, 300]` | `True` (trùng `85`) | `[85, 120, 60, 85, 300]` |
| `1` | `[85, 120, 60, 85, 300]` | `[85, 60, 85, 300]` | `True` (trùng `85`) | `[85, 60, 85, 300]` |
| `2` | `[85, 60, 85, 300]` | `[85, 60, 300]` | `False` (không trùng) | `[85, 60, 85, 300]` |
| `3` | `[85, 60, 85, 300]` | `[85, 60, 85]` | `True` (trùng `85`) | `[85, 60, 85]` |
| `4` | `[85, 60, 85]` | `[85, 60, 85]` (`data[:4]+data[5:]`) | `True` | `[85, 60, 85]` |
| `5` | `[85, 60, 85]` | `[85, 60, 85]` (`data[:5]+data[6:]`) | `True` | `[85, 60, 85]` |

Kết quả trả về là `[85, 60, 85]` (vẫn bỏ được `60` nhưng mã đã dừng).

## 2. Phần tử bị bỏ sót

- Sau khi bỏ phần tử ở `k = 0` (`120`), các phần tử phía sau dồn trái 1 ô: `85` từ chỉ số `1` lùi về **chỉ số `0`**.
- Do vòng lặp vẫn tiếp tục tăng `k` lên `1` (`120`), phần tử mới ở **vị trí `0`** (`85`) và sau đó ở `k = 1` phần tử mới ở **vị trí `1`** (`60`) không bao giờ được thử bỏ trong cùng lượt.
- **Trái với bước nào:** Trái với **B2** (*"nếu bản ngắn hơn vẫn làm lộ lỗi thì giữ bản ngắn hơn và **quay lại B1 từ vị trí đầu**"*).

## 3. Vì sao không báo lỗi chỉ số

- Trong Python, phép **cắt lát (slicing)** không bao giờ ném `IndexError` khi chỉ số vượt quá độ dài list.
- Khi `data` chỉ còn 3 phần tử (`[85, 60, 85]`):
  - Với `k = 4`: `data[:4]` là `[85, 60, 85]`, `data[5:]` là `[]` $\rightarrow$ `smaller = [85, 60, 85]`.
  - Với `k = 5`: `data[:5]` là `[85, 60, 85]`, `data[6:]` là `[]` $\rightarrow$ `smaller = [85, 60, 85]`.

## 4. Chạy tay giải thuật đúng

Đầu vào: `[120, 85, 120, 60, 85, 300]`.

| Lượt | Thử `k` | Bỏ phần tử nào | Bộ còn lại |
|---|---|---|---|
| 1 | `k = 0` | Bỏ `120` (vị trí `0`) | `[85, 120, 60, 85, 300]` (quay lại đầu) |
| 2 | `k = 0` (`False`), `k = 1` (`True`) | Bỏ `120` (vị trí `1`) | `[85, 60, 85, 300]` (quay lại đầu) |
| 3 | `k = 0` (`False`), `k = 1` (`True`) | Bỏ `60` (vị trí `1`) | `[85, 85, 300]` (quay lại đầu) |
| 4 | `k = 0` (`False`), `k = 1` (`False`), `k = 2` (`True`) | Bỏ `300` (vị trí `2`) | `[85, 85]` (quay lại đầu) |
| 5 | `k = 0` (`False`), `k = 1` (`False`) | Không bỏ được nữa | **`[85, 85]`** (dừng) |

Cần **`4` lượt quay lại đầu** (tổng `5` lượt).

## 5. Bộ nhỏ nhất nói gì về lỗi của `revenue_fast`

- Bộ nhỏ nhất **`[85, 85]`** chỉ ra ngay nguyên nhân: `revenue_fast` dùng `sum(set(amounts))` nên đã **loại bỏ các hóa đơn trùng giá trị**, làm tổng chỉ còn `85` thay vì `170`.
- **Vì sao ca `[0, 40, 0]` không làm lộ lỗi dù có hai hóa đơn trùng:** Vì giá trị bị trùng là **`0`**. Loại bỏ một số `0` không làm thay đổi tổng (`sum({0, 40}) = 40 == sum([0, 40, 0])`).

## 6. Không sửa list của người gọi

- Nếu `shrink` sửa trực tiếp `data` (ví dụ `data.pop(k)`), list gốc của người gọi sẽ bị mất dữ liệu, khiến không thể in lại bộ gốc trong báo cáo hay dùng lại cho test khác.
- Trong lời giải, phép sao chép **`current = list(data)`** kết hợp tạo bản mới bằng cắt lát **`smaller = current[:k] + current[k + 1:]`** bảo đảm list gốc `data` luôn nguyên vẹn.

## 7. Số lần gọi `fails`

Với list có $n$ phần tử, mỗi lần quay lại đầu list ngắn đi ít nhất `1` phần tử. Trường hợp xấu nhất (mỗi lượt chỉ bỏ được đúng phần tử cuối cùng):
- Lượt bỏ từ $n \rightarrow n - 1$: gọi `n` lần.
- Lượt bỏ từ $n - 1 \rightarrow n - 2$: gọi `n - 1` lần.
- ...
- Lượt cuối cùng không bỏ được: tối đa $n$ lần.

Tổng số lần gọi `fails` tối đa xấp xỉ:
$$n + (n - 1) + \dots + 1 = \frac{n(n + 1)}{2} \approx \mathbf{O(n^2)}$$

## 8. Bộ dữ liệu thử

| Dữ liệu và điều kiện | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bộ đã nhỏ nhất: `[70, 70]`, `fails` | `[70, 70]`, báo `(bỏ 0 phần tử)` | Đạt như mong đợi |
| Bộ không lộ lỗi: `[10, 20, 30]`, `fails` | `"[10, 20, 30]: bộ này không làm lộ lỗi"` | Đạt như mong đợi |
| List rỗng: `[]`, `fails` | `"[]: bộ này không làm lộ lỗi"` | Đạt như mong đợi |
| Tổng từ `10` trở lên: `[9, 1, 1, 9]` | `[1, 9]` | `[1, 9]` |
| Có số `7`: `[1, 7, 2, 7, 3]` | `[7]` | `[7]` |
