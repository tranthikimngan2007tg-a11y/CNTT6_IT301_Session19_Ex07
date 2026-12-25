# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Dữ liệu: `keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]` (chỉ số 0..6), `target = "KH03"`. Khởi tạo: `lo = 0`, `hi = 6`, `ket_qua = 7`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | "KH03" | 7 | `keys[mid] == target` nên `return mid` ngay (dừng, không tìm tiếp bên trái) |

Kết quả hiện tại là **3**, trong khi kết quả đúng phải là **1** (vị trí đầu tiên của nhóm ba phần tử `"KH03"` nằm ở các chỉ số 1, 2, 3).

## 2. Lỗi làm thiếu đơn

- Lỗi nằm ở hai dòng `if keys[mid] == target:` và `return mid` trong `insert_position`. Khi gặp một phần tử bằng `target` (bất kể là phần tử thứ mấy trong nhóm bằng nhau), hàm dừng ngay và trả về `mid`, nên với `"KH03"` nó trả về 3 thay vì chỉ số nhỏ nhất 1.
- Điều này trái với bước **B3** của giải thuật: khi `keys[mid] >= target` phải ghi `ket_qua = mid` rồi tìm tiếp bên trái (`hi = mid - 1`); không có nhánh dừng khi bằng nhau.
- Trong `orders_of`, `i = insert_position(keys, customer)` nhận về 3, nên vòng `while` bắt đầu lấy từ `orders[3][1] = "GH10088"` rồi dừng khi gặp `keys[4] = "KH05"`. Vì vậy khách `KH03` chỉ còn 1 đơn và thiếu hai đơn đầu `"GH10047"` (chỉ số 1), `"GH10052"` (chỉ số 2).
- Khách `KH01` vẫn đúng vì `"KH01"` chỉ xuất hiện một lần ở chỉ số 0. Chạy tay: vòng 1 `mid = 3`, `keys[3] = "KH03" > "KH01"` → `ket_qua = 3`, `hi = 2`; vòng 2 `mid = 1`, `keys[1] = "KH03" > "KH01"` → `ket_qua = 1`, `hi = 0`; vòng 3 `mid = 0`, `keys[0] = "KH01" == target` → `return 0`. Kết quả 0 trùng với vị trí đầu tiên nên lấy đúng đơn duy nhất. Khách `KH04` (không có đơn) cũng tình cờ đúng: tìm ra vị trí chèn 4, `keys[4] = "KH05" != "KH04"` nên trả list rỗng.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

`insert_position(keys, "KH07")` của mã hiện tại: vòng 1 `mid = 3`, `keys[3] = "KH03" < "KH07"` → `lo = 4`; vòng 2 `mid = 5`, `keys[5] = "KH07" == target` → `return 5`. Vậy `i = 5`.

| Vòng while | i | keys[i] | Điều kiện `keys[i] == "KH07"` | Hành động |
|---|---|---|---|---|
| 1 | 5 | "KH07" | Đúng | Thêm `orders[5][1] = "GH10160"`; `i = 6` |
| 2 | 6 | "KH07" | Đúng | Thêm `orders[6][1] = "GH10194"`; `i = 7` |
| 3 | 7 | — | Đọc `keys[7]` khi list chỉ có chỉ số 0..6 → **IndexError: list index out of range** | Chương trình dừng |

Lần đọc gây `IndexError` là `keys[7]` ở điều kiện `while keys[i] == customer:` khi `i = 7 = len(keys)`.

## 4. Lỗi IndexError và điều kiện while đúng

- `insert_position` trả về vị trí chèn, có thể bằng `len(keys)`. Với khách có đơn ở **cuối list**, sau khi lấy hết các đơn của khách, `i` tăng đến `len(keys)`. Vòng lặp vẫn kiểm tra `keys[i]` trước khi xét `i`, nên đọc vượt quá chỉ số cuối list và gây `IndexError`. Với khách có đơn ở giữa list, phần tử kế tiếp sau nhóm đơn là mã của khách khác, vẫn nằm trong list và khác `customer`, nên vòng lặp dừng an toàn. Trường hợp khách không có đơn và lớn hơn mọi mã (ví dụ `"KH99"`) cũng cho `i = len(keys)` nên cũng sẽ gặp lỗi nếu không kiểm tra biên.
- Điều kiện đúng:

```python
while i < len(keys) and keys[i] == customer:
```

- Thứ tự hai vế rất quan trọng vì Python tính `and` từ trái sang phải và **dừng sớm** (short-circuit): khi `i < len(keys)` sai, vế phải `keys[i] == customer` không được thực hiện, nên không đọc `keys[i]` ngoài phạm vi. Nếu viết ngược `while keys[i] == customer and i < len(keys):` thì `keys[i]` được đọc trước, vẫn gây `IndexError` khi `i == len(keys)`.

## 5. Chạy tay bản đã sửa

`insert_position(keys, "KH03")` sau khi sửa (bỏ nhánh dừng khi bằng nhau, luôn tìm tiếp bên trái khi `keys[mid] >= target`):

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | "KH03" | 3 | `keys[mid] >= target` → ghi `ket_qua = 3`, `hi = 2` (tìm tiếp bên trái) |
| 2 | 0 | 2 | 1 | "KH03" | 1 | `keys[mid] >= target` → ghi `ket_qua = 1`, `hi = 0` (tìm tiếp bên trái) |
| 3 | 0 | 0 | 0 | "KH01" | 1 | `keys[mid] < target` → `lo = 1` |

Sau vòng 3: `lo = 1 > hi = 0` nên dừng, trả về `ket_qua = 1`. `orders_of` bắt đầu từ chỉ số 1 và lấy lần lượt các đơn ở chỉ số 1, 2, 3: `['GH10047', 'GH10052', 'GH10088']` — đúng và đủ 3 đơn.

## 6. Số bước của orders_of

Gọi `n = len(orders)` và `k` là số đơn của khách:

- Dựng danh sách `keys = [o[0] for o in orders]`: `n` bước, tốn `O(n)` thời gian và `O(n)` bộ nhớ phụ.
- `insert_position(keys, customer)`: tìm nhị phân, tối đa `O(log n)` vòng (khoảng `ceil(log2(n + 1))` phép so sánh).
- Vòng `while` quét `k` đơn của khách (và một lần kiểm tra dừng): `O(k)` bước, cộng thêm `k` bước ghi kết quả.
- Tổng cộng: `O(n + log n + k) = O(n + k) = O(n)` do bước dựng `keys`; bộ nhớ `O(n + k)`. Nếu `keys` đã có sẵn thì phần tìm và lấy đơn chỉ còn `O(log n + k)`.

So với duyệt tuần tự cả list để lọc `o[0] == customer`: duyệt cả list tốn `O(n)` thời gian, `O(k)` bộ nhớ kết quả (không cần `keys`). Khi khách có ít đơn (`k` nhỏ), phần tìm nhị phân + lấy đơn `O(log n + k)` nhanh hơn duyệt tuần tự `O(n)`; tuy nhiên bản `orders_of` hiện tại vẫn tốn `O(n)` để tách `keys` ở mỗi lần gọi, nên muốn hưởng lợi triệt để cần dựng `keys` một lần ngoài hàm (khi danh sách đơn không đổi).

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Không đi sang phải từng đơn, dùng hai lần tìm nhị phân trên `keys`:

- `left = lower_bound(keys, customer)`: chỉ số nhỏ nhất `i` có `keys[i] >= customer` — chính là `insert_position(keys, customer)`.
- `right = upper_bound(keys, customer)`: chỉ số nhỏ nhất `i` có `keys[i] > customer`.

Công thức: **`so_don = upper_bound(keys, customer) - lower_bound(keys, customer)`**. (Nếu khách không có đơn thì hai vị trí bằng nhau nên hiệu bằng 0.)

Có thể cài `upper_bound` tương tự `insert_position`, chỉ đổi điều kiện so sánh thành `>`:

```python
def upper_bound(keys, target):
    lo = 0
    hi = len(keys) - 1
    ket_qua = len(keys)
    while lo <= hi:
        mid = (lo + hi) // 2
        if keys[mid] > target:
            ket_qua = mid
            hi = mid - 1
        else:
            lo = mid + 1
    return ket_qua
```

Hai lần tìm nhị phân tốn `O(log n)` mỗi lần, tổng `O(log n)` (khi `keys` đã có sẵn).

## 8. Bộ dữ liệu thử

Dùng `ORDERS = [("KH01", "GH10021"), ("KH03", "GH10047"), ("KH03", "GH10052"), ("KH03", "GH10088"), ("KH05", "GH10113"), ("KH07", "GH10160"), ("KH07", "GH10194")]`.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa (chạy thật) |
|---|---|---|
| `orders_of([], "KH01")` — list rỗng | `[]` | `[]` |
| `orders_of(ORDERS, "KH00")` — khách nhỏ hơn mọi mã | `[]` | `[]` |
| `orders_of(ORDERS, "KH99")` — khách lớn hơn mọi mã (vị trí chèn `len(keys)`) | `[]` | `[]` |
| `orders_of(ORDERS, "KH03")` — khách có nhiều đơn ở giữa | `["GH10047", "GH10052", "GH10088"]` | `["GH10047", "GH10052", "GH10088"]` |
| `orders_of(ORDERS, "KH07")` — khách có nhiều đơn ở cuối list | `["GH10160", "GH10194"]` | `["GH10160", "GH10194"]` |

Kết quả kiểm tra mã nguồn:

- `python don_cua_khach.py`: in đúng 4 dòng kết quả yêu cầu (`KH03`, `KH01`, `KH04`, `KH07`), không còn `IndexError`.
- `pytest -q`: **4 passed**.
- Không dùng `bisect`, `.index()` hay `.count()` trong `don_cua_khach.py`; không sửa đoạn chạy thử và file test.
