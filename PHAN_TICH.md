
# PHÂN TÍCH BÀI 5: LỖI ĐỐI SOÁT ĐẶT CỌC TRÊN iVIVU

## 1. Phân tích lỗi mã nguồn cũ

### 1.1. Chạy tay với khoản chuyển 700

Dữ liệu:

```python
amounts = [900, 350, 1250, 600, 350, 800]
transfer = 700
```

| Vòng | j | amounts[j] | seen lúc tra | need | Kết quả |
|---|---:|---:|---|---:|---|
| 1 | 0 | 900 | [900] | -200 | Không tìm thấy |
| 2 | 1 | 350 | [900, 350] | 350 | Tìm thấy tại vị trí 1 |

Kết quả sai: `((1, 1), 2)`.

### 1.2. Nguyên nhân lỗi ghép một đơn với chính nó

Dòng gây lỗi:

```python
seen.append(amounts[j])
```

Chương trình thêm khoản tiền hiện tại vào `seen` trước khi tra cứu `need`.

Lỗi trái với thứ tự B4 và B5: Phải tra cứu trước, nếu chưa tìm thấy mới lưu khoản hiện tại.

Sửa bằng cách:

```python
need = transfer - amounts[j]

if need in seen:
    return (seen[need], j), steps

seen[amounts[j]] = j
```

Khoản 1500 và 1600 không lộ lỗi vì tìm được khoản tiền còn thiếu ở các đơn đã xét trước đó:
- 1500 = 900 + 600.
- 1600 = 350 + 1250.

### 1.3. Hiệu năng với 60.000 đơn

Mã cũ dùng list nên `need in seen` phải tìm kiếm tuần tự.

Với trường hợp không có cặp, số phép so sánh tối đa:

```python
60000 * 60001 // 2 = 1_800_030_000
```

Dù chỉ có một vòng `for`, phép tìm kiếm trong list mất O(n) mỗi lần. Tổng độ phức tạp là O(n²).

Sau khi dùng dict, tra cứu trung bình O(1), nên thời gian trung bình giảm xuống O(n).

---

## 2. Lưu số tiền và vị trí

Phải sử dụng:

```python
seen[amounts[j]] = j
```

Trong đó:
- Key: Số tiền đặt cọc.
- Value: Vị trí đơn hàng.

Nếu chỉ lưu số tiền thì không thể xác định vị trí gốc để trả về cho kế toán.

---

## 3. Chạy tay khoản chuyển 700 sau khi sửa

| Bước | j | amounts[j] | need | seen trước khi tra | Quyết định |
|---|---:|---:|---:|---|---|
| 1 | 0 | 900 | -200 | {} | Không tìm thấy, lưu 900:0 |
| 2 | 1 | 350 | 350 | {900: 0} | Không tìm thấy, lưu 350:1 |
| 3 | 2 | 1250 | -550 | {900: 0, 350: 1} | Không tìm thấy, lưu 1250:2 |
| 4 | 3 | 600 | 100 | {900: 0, 350: 1, 1250: 2} | Không tìm thấy, lưu 600:3 |
| 5 | 4 | 350 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | Tìm thấy vị trí 1 |

Hàm dừng tại `j = 4`, trả về:

```python
((1, 4), 5)
```

### Trường hợp trùng số tiền

Tại `j = 4`:

```python
seen[350] = 1
```

Vì vị trí 1 đã được lưu trước đó.

Nếu có ba đơn cùng giá:

```python
find_two_deposits([350, 350, 350], 700)
```

Kết quả:

```python
((0, 1), 2)
```

Hàm tìm thấy hai đơn đầu tiên và dừng tại j = 1.

---

## 4. Độ phức tạp và lựa chọn thuật toán

- Thời gian trung bình: O(n), do duyệt một lần và tra cứu dict trung bình O(1).
- Bộ nhớ phụ: O(n), do dict có thể lưu tối đa n khoản.

Không dùng hai con trỏ vì hai con trỏ yêu cầu danh sách được sắp xếp. Sắp xếp lại sẽ làm thay đổi vị trí gốc của các đơn hàng. Hash Table giữ nguyên thứ tự và vị trí ban đầu.

---

## 5. Năm bộ dữ liệu kiểm thử

### Test 1: Sổ rỗng

```python
find_two_deposits([], 1500)
```

Kết quả mong đợi:

```python
(None, 0)
```

### Test 2: Một đơn

```python
find_two_deposits([900], 1800)
```

Kết quả mong đợi:

```python
(None, 1)
```

### Test 3: Hai đơn cùng số tiền

```python
find_two_deposits([350, 350], 700)
```

Kết quả mong đợi:

```python
((0, 1), 2)
```

### Test 4: Khoản chuyển bằng hai lần một đơn duy nhất

```python
find_two_deposits([900, 1200], 1800)
```

Kết quả mong đợi:

```python
(None, 2)
```

Không được ghép đơn 900 với chính nó.

### Test 5: Không có cặp

```python
find_two_deposits([100, 200, 400], 1000)
```

Kết quả mong đợi:

```python
(None, 3)
```

### Bảng tổng hợp

| Test | Dữ liệu | Transfer | Kết quả mong đợi |
|---|---|---:|---|
| 1 | [] | 1500 | (None, 0) |
| 2 | [900] | 1800 | (None, 1) |
| 3 | [350, 350] | 700 | ((0, 1), 2) |
| 4 | [900, 1200] | 1800 | (None, 2) |
| 5 | [100, 200, 400] | 1000 | (None, 3) |

Kết quả chạy thật sau khi sửa phải trùng với kết quả mong đợi.

---

## 6. Kết luận

Chương trình cũ có hai lỗi:

1. Lưu khoản tiền trước khi tra cứu, dẫn đến ghép một đơn với chính nó.
2. Dùng list để tra cứu, khiến độ phức tạp O(n²).

Sau khi sửa:
- Dùng dict thay cho list.
- Tra cứu trước, ghi sau.
- Lưu số tiền và vị trí đơn hàng.
- Không sắp xếp lại danh sách.
- Không dùng vòng lặp lồng nhau.
- Thời gian trung bình O(n).
- Bộ nhớ phụ O(n).

Thuật toán đáp ứng yêu cầu đối soát và giữ nguyên vị trí các đơn hàng.
