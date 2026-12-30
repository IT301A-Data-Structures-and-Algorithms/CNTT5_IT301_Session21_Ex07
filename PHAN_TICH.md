# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Bộ 2: `prices = [480]`, `budget = 960`. Chạy tay mã hiện tại:

| i | j chạy trong | j | `prices[i] + prices[j]` | Quyết định |
|---|---|---|---|---|
| 0 | `range(0, 1)` | 0 | 480 + 480 = 960 | bằng `budget`, trả `(0, 0)` |

Hàm trả **`(0, 0)`**, đúng phải là **`None`**: chỉ có một dịch vụ mà bị cộng với chính nó. Dòng sai là:

```python
for j in range(i, len(prices)):        # sai: j bắt đầu từ i nên có j = i
for j in range(i + 1, len(prices)):    # đúng: luôn có i < j
```

Lỗi này cũng làm bộ 3 (`[480, 480]`) trả `(0, 0)` thay vì `(0, 1)`.

**Vì sao bản đối chiếu sai nguy hiểm hơn:** hàm cần kiểm tra sai thì chỉ hỏng một hàm và còn bộ đối chiếu bắt được. Bản đối chiếu là chuẩn để chấm mọi hàm, nên khi nó sai thì:

- Hàm đúng bị báo sai: `find_hash` suýt bị bỏ.
- Hàm sai có thể được báo đúng: một hàm mắc cùng lỗi ghép giá với chính nó được bộ đối chiếu cũ cho **đạt cả 6 bộ**.

## 2. Bộ 5: hai cặp đúng

Bộ 5: `prices = [400, 100, 500, 200]`, `budget = 600`.

| Hàm | Cặp trả về | Tổng | Vì sao gặp cặp này trước |
|---|---|---|---|
| `brute` | `(0, 3)` | 400 + 200 = 600 | duyệt theo `i` tăng dần, `i = 0` có cặp ngay |
| `find_hash` | `(1, 2)` | 100 + 500 = 600 | duyệt theo `j` tăng dần, `j = 2` đã gặp 100 |

**Cả hai đều đúng.** `find_hash` bị báo sai do dòng:

```python
return result == brute(prices, budget)
```

`(1, 2) == (0, 3)` là `False`. Dòng này đòi hàm phải trả đúng cặp mà `brute` gặp đầu tiên, trong khi đặc tả chấp nhận một cặp hợp lệ bất kỳ. Bộ 4 cũng vậy: `brute` trả `(1, 5)` (320 + 410), `find_hash` trả `(2, 3)` (480 + 250).

## 3. Ba điều kiện của một cặp hợp lệ

Ví dụ dùng bộ 5: `[400, 100, 500, 200]`, voucher 600.

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| Hai vị trí nằm trong list: `0 <= i` và `j < len(prices)` | `(1, 4)`: vị trí 4 nằm ngoài list. Với `[300, 300]`, 600 thì `(-1, 1)` cũng bị loại, dù Python vẫn đọc được `prices[-1]` |
| Hai vị trí khác nhau và đúng thứ tự: `i < j` | `(3, 0)`: tổng đúng 600 nhưng ngược thứ tự. Với `[300, 300]`, 600 thì `(0, 0)` ghép một giá với chính nó |
| Tổng đúng bằng voucher: `prices[i] + prices[j] == budget` | `(0, 1)`: 400 + 100 = 500, khác 600 |

Phải kiểm tra vị trí **trước** khi đọc giá. Nhờ `and` dừng ngay khi vế trái sai, `(1, 4)` trả `False` chứ không gây `IndexError`.

## 4. Trường hợp không có cặp

Khi hàm trả `None`, nhìn riêng `None` thì không biết là đúng (không có cặp nào) hay sai (có cặp mà bỏ sót). Chỉ vét cạn mới khẳng định được có cặp hay không, nên `is_valid` vẫn phải gọi `brute`. Nó chỉ dùng `brute` để biết **có hay không**, không so với cặp cụ thể.

Hàm trả `(0, 1)` cho list rỗng bị bắt ở nhánh đầu tiên:

```python
if brute(prices, budget) is None:
    return result is None        # (0, 1) is None -> False, báo sai
```

Chiều ngược lại, có cặp mà hàm trả `None`, bị bắt ở nhánh `if result is None: return False`.

## 5. adjacent_only sau khi sửa

| Bộ | `adjacent_only` trả | Nhận xét |
|---|---|---|
| 4 | `(2, 3)`: 480 + 250 = 730 | có hai cặp đúng, một cặp tình cờ đứng kề nhau |
| 5 | `(1, 2)`: 100 + 500 = 600 | có hai cặp đúng, một cặp tình cờ đứng kề nhau |
| 6 | `None` | cặp đúng duy nhất là `(0, 3)`: 100 + 400 = 500, không kề nhau |

Hàm qua bộ 4 và bộ 5 vì kết quả ở đó thật sự hợp lệ, không phải vì thuật toán đúng.

Nếu bỏ bộ 6, bộ đối chiếu in `adjacent_only: đạt mọi bộ` và một hàm sai được chấp nhận. "Đạt mọi bộ" chỉ có nghĩa là chưa tìm thấy lỗi trên các bộ đã thử, nên bộ dữ liệu phải có trường hợp cặp đúng đứng xa nhau.

## 6. Hai bộ dữ liệu bổ sung

| Bộ | Đáp án đúng | Bắt hàm nào | Hàm sai trả |
|---|---|---|---|
| `([200, 300], 500)` | `(0, 1)` | trả ngược `(j, i)` | `(1, 0)`, vi phạm `i < j` |
| `([250, 100, 400], 500)` | `(1, 2)` | ghép một giá với chính nó | `(0, 0)` vì 250 + 250 = 500, vi phạm `i < j` |

Bộ thứ hai khác bộ 2 ở chỗ **có** một cặp đúng thật, nên nó thử cả nhánh kiểm tra ba điều kiện chứ không chỉ nhánh `None`. Đã chạy thử: `is_valid` sau khi sửa bắt được cả hai hàm sai, còn `find_hash` qua cả hai bộ.

## 7. Chi phí của bộ đối chiếu

| Việc cho mỗi bộ n giá | Chi phí |
|---|---|
| Chạy `func` | T(n): `find_hash` trung bình O(n), `adjacent_only` O(n) |
| `brute` trong `is_valid` | O(n²) xấu nhất, n(n - 1)/2 cặp khi không có đáp án |
| Kiểm tra ba điều kiện | O(1) |

Với m bộ và các hàm trên, `cross_check` tốn **O(m · n²)**.

Chỉ dùng dữ liệu nhỏ vì:

- Vét cạn tăng theo bình phương: n = 6 chỉ có 15 cặp, n = 20.000 có khoảng 200 triệu cặp cho mỗi bộ.
- Bộ nhỏ dễ cộng tay để kiểm tra lại chính `brute`, và dễ tìm nguyên nhân khi có bộ sai.

Bộ đối chiếu dùng để kiểm tra **tính đúng**; tốc độ được đo riêng bằng dữ liệu lớn, không qua `brute`.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | `[]` (đạt mọi bộ) |
| `adjacent_only` | `[6]` |
| Luôn trả `None` | `[3, 4, 5, 6]` |

Hàm luôn trả `None` chỉ đúng ở bộ 1 và bộ 2, là hai bộ không có cặp nào.

Chạy `python doi_chieu_ghep.py` sau khi sửa:

```
find_hash: đạt mọi bộ
adjacent_only: sai ở bộ 6
```

Chạy `pytest -q`: `5 passed` (mã cũ: `4 failed, 1 passed`).
