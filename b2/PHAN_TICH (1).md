# PHÂN TÍCH LỖI: HÀNG YÊU CẦU HỖ TRỢ DÙNG DEQUE

## 1. Chạy tay kịch bản (mã hiện tại)

### Trạng thái ban đầu

```python
waiting = deque()
```

| Thao tác | waiting (trái → phải) | Trả về |
|-----------|----------------------|---------|
| add("YC01") | [YC01] | |
| add("YC02") | [YC01, YC02] | |
| add("YC03") | [YC01, YC02, YC03] | |
| add_urgent("GAP1") | [YC01, YC02, YC03, GAP1] | |
| serve() | [YC01, YC02, YC03] | GAP1 |
| serve() | [YC01, YC02] | YC03 |
| serve() | [YC01] | YC02 |
| add("YC04") | [YC01, YC04] | |
| serve() | [YC01] | YC04 |
| serve() | [] | YC01 |
| serve() | ERROR | IndexError |

### ADT đang hoạt động

Mã hiện tại sử dụng:

```python
append()
pop()
```

nên phần tử vào sau được lấy ra trước.

Đây là **Stack (ngăn xếp, LIFO - Last In First Out)** chứ không phải Queue (hàng đợi, FIFO).

---

## 2. Vì sao GAP1 vẫn ra đầu tiên

Hàm hiện tại:

```python
def add_urgent(self, code):
    self.waiting.append(code)
```

không thật sự đưa yêu cầu gấp lên đầu hàng.

Sau các thao tác:

```python
YC01
YC02
YC03
GAP1
```

ta có:

```python
[YC01, YC02, YC03, GAP1]
```

Do `serve()` dùng:

```python
self.waiting.pop()
```

nên phần tử cuối cùng được lấy ra trước.

Vì GAP1 được thêm sau cùng nên tình cờ được phục vụ trước.

Ví dụ thêm một yêu cầu thường sau GAP1:

```python
add("YC01")
add("YC02")
add("YC03")
add_urgent("GAP1")
add("YC04")
```

Khi đó:

```python
[YC01, YC02, YC03, GAP1, YC04]
```

Các lượt phục vụ sẽ là:

```python
YC04
GAP1
YC03
YC02
YC01
```

Như vậy GAP1 không còn được phục vụ đầu tiên nữa.

---

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

### Mã đúng

```python
def add_urgent(self, code):
    self.waiting.appendleft(code)

def serve(self):
    if not self.waiting:
        return None

    code = self.waiting.popleft()
    self.recent.appendleft(code)
    return code
```

### Trường hợp hai yêu cầu gấp

```python
add("YC01")
add("YC02")

add_urgent("G1")
add_urgent("G2")
```

Hàng đợi:

```python
[G2, G1, YC01, YC02]
```

Thứ tự phục vụ:

```python
G2
G1
YC01
YC02
```

### Có đúng đặc tả không?

Có.

Mỗi yêu cầu gấp mới được đưa lên đầu hàng nên sẽ được phục vụ trước các yêu cầu còn lại.

---

## 4. Hàng rỗng

Mã cũ:

```python
code = self.waiting.pop()
```

hoặc:

```python
code = self.waiting.popleft()
```

sẽ gây lỗi:

```text
IndexError: pop from an empty deque
```

khi hàng đợi rỗng.

Cần sửa:

```python
if not self.waiting:
    return None
```

Theo đặc tả:

> Hàng rỗng: serve() trả None.

### Có nên ghi None vào recent không?

Không.

`recent` chỉ lưu các mã yêu cầu đã được phục vụ thành công.

Nếu ghi `None` vào:

```python
['YC04', None, 'YC03']
```

thì danh sách gần nhất không còn phản ánh đúng các yêu cầu thực tế.

---

## 5. recent với maxlen

Khai báo:

```python
self.recent = deque(maxlen=3)
```

Cập nhật:

```python
self.recent.appendleft(code)
```

Ví dụ phục vụ:

```python
YC01
YC02
YC03
```

Ta có:

```python
['YC03', 'YC02', 'YC01']
```

Phục vụ tiếp:

```python
YC04
```

Khi đó:

```python
['YC04', 'YC03', 'YC02']
```

Mã **YC01** tự động bị loại bỏ.

### Mã nào bị bỏ?

Khi đầy và dùng `appendleft`, phần tử ở bên phải (cũ nhất) bị loại bỏ.

### Nếu đổi sang append

```python
self.recent.append(code)
```

thì `recent` sẽ là:

```python
['YC01', 'YC02', 'YC03']
```

sau đó:

```python
['YC02', 'YC03', 'YC04']
```

Phần tử mới nhất nằm ở cuối.

Khi đó:

```python
def recent_list(self):
    return list(reversed(self.recent))
```

để vẫn trả về:

```python
['YC04', 'YC03', 'YC02']
```

(mới nhất trước).

---

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `serve()` | `None` | Đúng |
| `add_urgent("G1"), serve(), serve()` | `G1, None` | Đúng |
| Phục vụ `YC01 -> YC05`, xem recent | `['YC05','YC04','YC03']` | Đúng |
| `add(YC01), add(YC02), serve(), add_urgent(G1), serve(), serve()` | `YC01, G1, YC02` | Đúng |

### Test 1: Hàng rỗng

```python
desk = SupportDesk()
print(desk.serve())
```

Kết quả mong đợi:

```python
None
```

---

### Test 2: Chỉ có yêu cầu gấp

```python
desk.add_urgent("G1")

print(desk.serve())
print(desk.serve())
```

Kết quả mong đợi:

```python
G1
None
```

---

### Test 3: Phục vụ 5 lượt rồi xem gần nhất

```python
for code in ["YC01","YC02","YC03","YC04","YC05"]:
    desk.add(code)

for _ in range(5):
    desk.serve()

print(desk.recent_list())
```

Kết quả mong đợi:

```python
['YC05', 'YC04', 'YC03']
```

---

### Test 4: Xen kẽ thêm và phục vụ

```python
desk.add("YC01")
desk.add("YC02")

print(desk.serve())

desk.add_urgent("G1")

print(desk.serve())
print(desk.serve())
```

Kết quả mong đợi:

```python
YC01
G1
YC02
```

---

## 7. Độ phức tạp Big-O

Sau khi sửa:

| Thao tác | Lệnh | Big-O |
|-----------|------|--------|
| Thêm yêu cầu thường | `append()` | O(1) |
| Thêm yêu cầu gấp | `appendleft()` | O(1) |
| Phục vụ yêu cầu | `popleft()` | O(1) |
| Ghi lịch sử gần nhất | `appendleft()` | O(1) |

Tất cả các thao tác trên hai đầu của `deque` đều có độ phức tạp thời gian **O(1)**.