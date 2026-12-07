# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Sau khi thêm 3 điểm dừng bằng `append("Đón khách")`, `append("Bến Thành")`, `append("Sân bay")`, trạng thái mảng động trước khi gọi `route.insert(1, "Chợ Lớn")` là:

- `_size = 3`, `_capacity = 4`
- `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`

Vòng dịch của mã hiện tại: `for j in range(1, 3): self._data[j + 1] = self._data[j]`

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| Trước vòng lặp | *(trạng thái ban đầu)* | `['Đón khách', 'Bến Thành', 'Sân bay', None]` |
| `j = 1` | `_data[2] = _data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]` |
| `j = 2` | `_data[3] = _data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` |
| Sau vòng lặp | `_data[1] = 'Chợ Lớn'`, `_size = 4` | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']` |

**Vòng làm mất "Sân bay":** Vòng **`j = 1`**. Vì vòng dịch đi từ trái sang phải (từ đầu tới cuối), lệnh `_data[2] = _data[1]` đã ghi đè `'Bến Thành'` lên ô `2` trước khi `'Sân bay'` tại ô `2` kịp được dời sang ô `3`. Sang vòng `j = 2`, `_data[2]` lúc này đã là `'Bến Thành'` nên lại tiếp tục chép `'Bến Thành'` sang ô `3`, khiến `'Sân bay'` biến mất và `'Bến Thành'` bị lặp hai lần.

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch đúng chiều phải đi ngược **từ cuối về** (`j` giảm từ `self._size` xuống `index + 1`):

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại lần gọi `route.insert(1, "Chợ Lớn")` với `_size = 3`, `_capacity = 4`, `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`:

| Vòng (j) | Lệnh gán | _data sau vòng | `moves` |
|---|---|---|---|
| Trước vòng lặp | *(trạng thái ban đầu)* | `['Đón khách', 'Bến Thành', 'Sân bay', None]` | 0 |
| `j = 3` | `_data[3] = _data[2]` | `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']` | 1 |
| `j = 2` | `_data[2] = _data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']` | 2 |
| Sau vòng lặp | `_data[1] = 'Chợ Lớn'`, `_size = 4` | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']` | 2 |

- **Số lần dịch:** `2` tham chiếu (đúng bằng $n - i = 3 - 1 = 2$).
- **Kết quả:** `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`, không mất điểm nào.

## 3. Vì sao lần chèn thứ hai báo IndexError

- Trước lần chèn thứ hai (`route.insert(-1, "Quận 3")`), sau khi chèn `"Chợ Lớn"`, trạng thái vùng lưu trữ là **`_size = 4`** và **`_capacity = 4`** (mảng `_data` đã đầy, chỉ có 4 ô với chỉ số hợp lệ từ `0` đến `3`).
- Nguyên nhân gây `IndexError: list assignment index out of range`:
  1. Phương thức `insert` hiện tại **không kiểm tra mảng đầy** (`if self._size == self._capacity: self._resize(2 * self._capacity)`) trước khi dịch và chèn, nên `_data` vẫn chỉ có độ dài `4` (không có ô ở chỉ số `4`).
  2. Ngoài ra, mã hiện tại không chuẩn hóa `index = -1`, nên vòng lặp chạy `for j in range(-1, 4):` (`j = -1, 0, 1, 2, 3`). Đến `j = 3`, lệnh `self._data[j + 1] = self._data[j]` truy cập vào **`self._data[4]`** vượt quá giới hạn danh sách `_data` có 4 phần tử → phát sinh `IndexError`.
  3. Ngay cả khi đã sửa chiều vòng dịch và chuẩn hóa `index = -1` thành `3`, nếu không gọi `_resize(2 * self._capacity)` khi `_size == _capacity`, vòng dịch bắt đầu ở `j = self._size = 4` gán `self._data[4] = self._data[3]` cũng sẽ báo `IndexError`.

## 4. Chỉ số âm

- **Mã hiện tại xử lý `index = -1` thế nào?**
  Mã hiện tại chỉ kẹp cận trên (`if index > self._size: index = self._size`), hoàn toàn **không xử lý trường hợp `index < 0`**. Vì vậy `index` giữ nguyên giá trị `-1`: vòng lặp chạy từ `j = -1` (`_data[0] = _data[-1]` rồi ghi đè dây chuyền lên các ô tiếp theo), và nếu không văng `IndexError` thì câu lệnh cuối `self._data[-1] = value` sẽ ghi đè phần tử cuối cùng trong Python thay vì chèn trước điểm cuối.
- **Theo đặc tả phải thành chỉ số nào?**
  Theo hành vi giống `list.insert`, chỉ số âm tính từ cuối bằng công thức `index += self._size`. Khi lộ trình đang có `4` điểm (`['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`), `index = -1` phải được chuyển thành **`-1 + 4 = 3`** — tức chèn `"Quận 3"` vào vị trí `3` (ngay trước điểm cuối `"Sân bay"`).
- **Trường hợp `index = -99` thì sao?**
  Sau khi cộng `self._size`: `-99 + 4 = -95 < 0` (nhỏ hơn `-len`). Theo đặc tả, mọi chỉ số âm nhỏ hơn `-len` đều được kẹp về **`0`** (chèn vào đầu lộ trình).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có $n = 6$ điểm dừng, số tham chiếu phải dịch khi chèn vào chỉ số $i$ là $n - i = 6 - i$:

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len (= 6) | 0 |

*(Ghi chú: nếu vùng lưu trữ đang đầy trước khi chèn thì cần thêm bước `_resize` sao chép $n = 6$ tham chiếu vào mảng mới, được đếm ở `copies`; số tham chiếu dịch `moves` vẫn là $n - i$.)*

**Độ phức tạp Big-O của `insert`:**
- **Trường hợp xấu nhất:** $O(n)$ — xảy ra khi chèn vào đầu danh sách (`index = 0`, phải dịch toàn bộ $n$ phần tử sang phải) hoặc khi mảng đầy phải `_resize` (sao chép toàn bộ $n$ phần tử sang mảng mới có sức chứa $2 \times \text{capacity}$).
- **Trường hợp tốt nhất:** $O(1)$ — xảy ra khi chèn vào cuối danh sách (`index >= len`) và mảng còn chỗ trống (`_size < _capacity`): vòng dịch chạy 0 lần, không cần `_resize`, chỉ gán trực tiếp vào `_data[_size]` và tăng `_size`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **Lộ trình rỗng:** `r = Route(); r.insert(0, "A")` | `stops() == ['A']`, `len(r) == 1`, `moves == 0` | Đạt: `['A']`, `len = 1`, `moves = 0` |
| **Chèn khi đầy:** `r` có `['A', 'B']` (`_size = 2, _capacity = 2`); `r.insert(0, 'X')`, `r.insert(0, 'Y')` | Tự mở rộng `_capacity` lên `4`, `stops() == ['Y', 'X', 'A', 'B']`, `len(r) == 4`, không lỗi `IndexError` | Đạt: `['Y', 'X', 'A', 'B']`, `len = 4`, `_capacity = 4` |
| **Chỉ số âm:** `r` có `['A', 'B', 'C']`; `r.insert(-1, 'X')`, `r.insert(-99, 'Y')` | Sau `-1`: `['A', 'B', 'X', 'C']`; sau `-99`: `['Y', 'A', 'B', 'X', 'C']` | Đạt: `['A', 'B', 'X', 'C']` rồi `['Y', 'A', 'B', 'X', 'C']` |
| **Chỉ số vượt:** `r` có `['A', 'B', 'C']`; `r.insert(99, 'Z')` (cùng kiểm tra `moves`) | Chèn vào cuối: `['A', 'B', 'C', 'Z']`, `len(r) == 4`, không dịch phần tử nào (`moves == 0`) | Đạt: `['A', 'B', 'C', 'Z']`, `len = 4`, `moves = 0` |
