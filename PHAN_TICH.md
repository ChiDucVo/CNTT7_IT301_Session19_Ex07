# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Với `keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]` (`len = 7`), khởi tạo `lo = 0`, `hi = 6`, `ket_qua = 7`:

| Vòng | `lo` | `hi` | `mid` | `keys[mid]` | `ket_qua` | Quyết định |
|---|---|---|---|---|---|---|
| 1 | `0` | `6` | `3` | `"KH03"` | `7` | `keys[3] == "KH03"` đúng $\rightarrow$ `return 3` ngay lập tức |

- **Kết quả mã hiện tại trả về:** `3` (đây là đơn **cuối cùng** của `KH03`, làm sót 2 đơn ở chỉ số `1` và `2`).
- **Kết quả đúng phải là:** `1` (chỉ số đầu tiên có `keys[i] >= "KH03"`).

## 2. Lỗi làm thiếu đơn

- **Dòng gây lỗi:** `if keys[mid] == target: return mid` (cùng nhánh sau chỉ kiểm tra `keys[mid] > target` thay vì `>=`).
- **Trái với giải thuật:** Trái với **Bước B3** của giải thuật vị trí chèn (*không có nhánh dừng khi bằng nhau*; khi `keys[mid] >= target` phải gán `ket_qua = mid` rồi tiếp tục tìm bên trái `hi = mid - 1`). Khi gặp ngay phần tử bằng ở giữa nhóm trùng (`mid = 3`), lệnh `return` dừng sớm nên bỏ sót các đơn cùng mã đứng bên trái.
- **Vì sao tra `KH01` vẫn đúng:** Vì khách `KH01` chỉ có **1 đơn duy nhất** tại chỉ số `0` nên vị trí gặp đầu tiên cũng là vị trí duy nhất (và phía sau vẫn còn `"KH03"` nên vòng `while` ở `orders_of` dừng đúng lúc).

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

Với mã hiện tại, `insert_position(keys, "KH07")` trả về `i = 5`:

| Lần xét `while` | `i` | `keys[i]` | Kết quả |
|---|---|---|---|
| 1 | `5` | `"KH07"` | `keys[5] == "KH07"` đúng $\rightarrow$ thêm `"GH10160"`, `i = 6` |
| 2 | `6` | `"KH07"` | `keys[6] == "KH07"` đúng $\rightarrow$ thêm `"GH10194"`, `i = 7` |
| 3 | `7` | *(ngoài biên)* | Truy cập `keys[7]` khi `len(keys) == 7` $\rightarrow$ báo lỗi **`IndexError: list index out of range`** |

## 4. Lỗi IndexError và điều kiện while đúng

- **Vì sao `IndexError` chỉ xảy ra ở cuối list:** Với các khách ở đầu hoặc giữa list, ngay sau đơn cuối cùng của khách vẫn còn phần tử của khách khác (như `"KH05"` sau `"KH03"`), nên điều kiện `keys[i] == customer` trở thành `False` trước khi `i` tới `len(keys)`. Ngược lại, khi khách nằm ở **cuối** list (như `"KH07"`), `i` tăng vượt qua phần tử cuối cùng thành `len(keys)`, và tương tự khi `insert_position` trả về `len(keys)` (mã lớn hơn mọi phần tử hoặc list rỗng), lần đọc `keys[i]` vượt chỉ số hợp lệ.
- **Điều kiện `while` đúng:**
  ```python
  while i < len(keys) and keys[i] == customer:
  ```
- **Vì sao thứ tự hai vế quan trọng:** Phép `and` trong Python đánh giá theo cơ chế **đoản mạch (short-circuit)** từ trái sang phải. Đặt `i < len(keys)` ở vế trái đảm bảo khi `i == len(keys)` (sai), Python dừng lại ngay mà **không** truy cập `keys[i]`. Nếu đảo thành `keys[i] == customer and i < len(keys)` thì `keys[len(keys)]` vẫn bị đọc trước và gây `IndexError`.

## 5. Chạy tay bản đã sửa

Chạy lại `insert_position(keys, "KH03")` sau khi bỏ nhánh `==` và gộp thành `if keys[mid] >= target:`:

| Vòng | `lo` | `hi` | `mid` | `keys[mid]` | `ket_qua` | Quyết định |
|---|---|---|---|---|---|---|
| 1 | `0` | `6` | `3` | `"KH03"` | `3` | `"KH03" >= "KH03"` $\rightarrow$ `ket_qua = 3`, `hi = 2` |
| 2 | `0` | `2` | `1` | `"KH03"` | `1` | `"KH03" >= "KH03"` $\rightarrow$ `ket_qua = 1`, `hi = 0` |
| 3 | `0` | `0` | `0` | `"KH01"` | `1` | `"KH01" < "KH03"` $\rightarrow$ `lo = 1` |
| Kết thúc | `1` | `0` | - | - | `1` | `lo > hi` (`1 > 0`) $\rightarrow$ trả về `ket_qua = 1` |

## 6. Số bước của orders_of

Với `n` đơn và khách có `k` đơn:
- Tạo `keys = [o[0] for o in orders]` duyệt $O(n)$ bước; tìm `insert_position` tốn $O(\log n)$ bước ($\le \lfloor \log_2 n \rfloor + 1$); vòng `while` gom các đơn tốn đúng $k$ bước.
- Nếu tính cả phần dựng `keys` thì tổng chi phí là $O(n + \log n + k)$; còn xét riêng thao tác tìm và trích trên `keys` đã có sẵn thì chỉ tốn **$O(\log n + k)$ bước**, nhanh hơn nhiều so với duyệt tuyến tính toàn list $O(n)$ khi danh sách lớn và nhiều lượt tra cứu dùng chung `keys`.

## 7. Đếm số đơn bằng hai lần tìm nhị phân

- Dùng hai lần tìm nhị phân để tìm **biên trái** và **biên phải**:
  1. `left = insert_position(keys, customer)` — chỉ số nhỏ nhất `i` sao cho `keys[i] >= customer` (vị trí đầu tiên có thể chứa `customer`).
  2. `right = upper_position(keys, customer)` — chỉ số nhỏ nhất `j` sao cho `keys[j] > customer` (tức dùng biến thể điều kiện `if keys[mid] > target: ket_qua = mid; hi = mid - 1`).
- **Công thức số đơn của khách:** `right - left` (độ phức tạp $O(\log n)$, không cần duyệt tuần tự `k` đơn).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `orders_of([], "KH01")` | `[]` | `[]` |
| Nhỏ hơn mọi mã: `orders_of(ORDERS, "KH00")` | `[]` | `[]` |
| Lớn hơn mọi mã: `orders_of(ORDERS, "KH99")` | `[]` | `[]` |
| Nhiều đơn ở giữa: `orders_of(ORDERS, "KH03")` | `['GH10047', 'GH10052', 'GH10088']` | `['GH10047', 'GH10052', 'GH10088']` |
| Nhiều đơn ở cuối: `orders_of(ORDERS, "KH07")` | `['GH10160', 'GH10194']` | `['GH10160', 'GH10194']` |
