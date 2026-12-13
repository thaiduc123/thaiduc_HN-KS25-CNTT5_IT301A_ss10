# PHAN_TICH.md

# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. `matches` của mã hiện tại; viết lại

### Kết quả của mã hiện tại

```python
def matches(open_ch, close_ch):
    return open_ch in "([{" and close_ch in ")]}"
```

Với:

```python
matches("{", "]")
```

kết quả:

```python
True
```

Giải thích:

```python
"{" in "([{"      # True
"]" in ")]}"      # True
```

Hàm hiện tại chỉ kiểm tra:

- Ký tự thứ nhất có phải dấu mở hay không.
- Ký tự thứ hai có phải dấu đóng hay không.

Nó không kiểm tra hai dấu có phải đúng cặp hay không.

Vì vậy:

```python
matches("{", "]")
matches("(", "]")
matches("[", ")")
```

đều trả về `True`, sai với yêu cầu.

### Viết lại đúng

```python
def matches(open_ch, close_ch):
    pairs = {
        "(": ")",
        "[": "]",
        "{": "}"
    }
    return pairs.get(open_ch) == close_ch
```

Khi đó:

```python
matches("(", ")") == True
matches("[", "]") == True
matches("{", "}") == True

matches("{", "]") == False
matches("(", "]") == False
matches("[", ")") == False
```

---

## 2. Chạy tay mẫu thiếu dấu đóng

Mẫu:

```text
Đơn (dự kiến {ngay}
```

Các ký tự thường bị bỏ qua, chỉ xét dấu ngoặc.

| Ký tự | Ngăn xếp sau ký tự |
|---|---|
| ( | ['('] |
| { | ['(', '{'] |
| } | ['('] |

Sau khi đọc hết chuỗi:

```python
stack = ['(']
```

Ngăn xếp vẫn còn một dấu mở chưa được đóng.

Tuy nhiên hàm hiện tại kết thúc bằng:

```python
return True
```

nên kết quả:

```python
True
```

Đây là lỗi **mở thừa (opening bracket không được đóng)**.

Cần sửa:

```python
return len(stack) == 0
```

hoặc:

```python
return not stack
```

Để bảo đảm hết chuỗi thì ngăn xếp phải rỗng.

---

## 3. Chạy tay mẫu đóng thừa; cách sửa

Mẫu:

```text
Hoàn tiền) cho đơn {ma_don}
```

Ngăn xếp ban đầu:

```python
[]
```

Gặp ký tự:

```text
)
```

Chương trình chạy:

```python
top = stack.pop()
```

Trong khi:

```python
stack = []
```

Nên phát sinh lỗi:

```text
IndexError: pop from empty list
```

### Dòng gây lỗi

```python
top = stack.pop()
```

### Nguyên nhân

Gặp dấu đóng nhưng không có dấu mở tương ứng.

Đây là lỗi:

```text
Đóng thừa (extra closing bracket)
```

### Cách sửa

Trước khi pop phải kiểm tra:

```python
if not stack:
    return False
```

Ví dụ:

```python
elif ch in ")]}":
    if not stack:
        return False

    top = stack.pop()

    if not matches(top, ch):
        return False
```

Nhờ vậy hàm trả về:

```python
False
```

thay vì bị crash.

---

## 4. Ba kiểu sai và ba dòng xử lý

| Kiểu sai | Dòng xử lý |
|---|---|
| Lệch cặp | `if not matches(top, ch): return False` |
| Đóng thừa | `if not stack: return False` |
| Mở thừa | `return len(stack) == 0` |

Giải thích:

### Lệch cặp

Ví dụ:

```text
{]
([)]
```

Khi lấy dấu mở gần nhất ra kiểm tra:

```python
if not matches(top, ch):
    return False
```

### Đóng thừa

Ví dụ:

```text
)(
)
abc]
```

Ngăn xếp rỗng nhưng gặp dấu đóng:

```python
if not stack:
    return False
```

### Mở thừa

Ví dụ:

```text
(
{[
Đơn (dự kiến {ngay}
```

Đọc hết chuỗi nhưng stack còn phần tử:

```python
return len(stack) == 0
```

---

## 5. Số lần push, pop; Big-O

Giả sử chuỗi có độ dài:

```text
n ký tự
```

### Push

Mỗi ký tự là dấu mở được đưa vào stack tối đa một lần:

```python
stack.append(ch)
```

Nhiều nhất:

```text
n lần push
```

Ví dụ:

```text
(((((((((
```

### Pop

Mỗi phần tử trong stack được lấy ra tối đa một lần:

```python
stack.pop()
```

Nhiều nhất:

```text
n lần pop
```

### Độ phức tạp thời gian

Mỗi ký tự chỉ được duyệt một lần:

```text
O(n)
```

### Bộ nhớ phụ

Trường hợp xấu nhất:

```text
((((((((((
```

Toàn bộ dấu mở nằm trong stack.

Kích thước stack tối đa:

```text
n
```

Bộ nhớ phụ:

```text
O(n)
```

---

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `""` | Hợp lệ | True |
| `"([)]"` | Sai ngoặc | False |
| `")("` | Sai ngoặc | False |
| `"{[()]}"` | Hợp lệ | True |
| `"((("` | Sai ngoặc | False |

### Giải thích

#### Chuỗi rỗng

```python
""
```

Không có dấu ngoặc nào:

```python
True
```

#### Lệch cặp

```python
"([)]"
```

Thứ tự đóng không đúng:

```python
False
```

#### Đóng thừa

```python
")("
```

Gặp dấu đóng khi stack rỗng:

```python
False
```

#### Lồng sâu ba tầng

```python
"{[()]}"
```

Mọi dấu đều khớp:

```python
True
```

#### Chỉ có dấu mở

```python
"((("
```

Hết chuỗi stack vẫn còn phần tử:

```python
False
```

---

## 7. Phản biện cách chỉ đếm số dấu mở và dấu đóng

Đề xuất:

> Chỉ cần đếm số dấu mở và số dấu đóng. Nếu bằng nhau thì hợp lệ.

Cách này sai.

Ví dụ:

```text
)(
```

Số dấu mở:

```text
1
```

Số dấu đóng:

```text
1
```

Hai số bằng nhau.

Nhưng chuỗi không hợp lệ vì:

- Dấu đóng xuất hiện trước dấu mở.
- Gặp dấu đóng khi stack đang rỗng.

Một ví dụ khác:

```text
([)]
```

Số dấu mở:

```text
2
```

Số dấu đóng:

```text
2
```

Vẫn bằng nhau.

Nhưng thứ tự lồng nhau sai nên kết quả đúng phải là:

```python
False
```

Do đó chỉ đếm số lượng dấu mở và dấu đóng không đủ. Cần dùng ngăn xếp để kiểm tra:

1. Đúng thứ tự.
2. Đúng cặp.
3. Không có đóng thừa.
4. Không có mở thừa.