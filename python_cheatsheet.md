# Python String Methods (`.`) Cheatsheet

Tổng hợp các phương thức xử lý chuỗi (`str`) thường dùng nhất trong Python và các bài tập của khóa **CS50P**.

---

## 1. Chuẩn hóa chữ hoa / chữ thường
Dùng khi cần đồng bộ dữ liệu người dùng nhập vào (`input`) trước khi đem đi so sánh.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.lower()` | Chuyển toàn bộ chuỗi thành chữ thường | `"Hello World".lower()` | `"hello world"` |
| `.upper()` | Chuyển toàn bộ chuỗi thành chữ in hoa | `"python".upper()` | `"PYTHON"` |
| `.title()` | Viết hoa chữ cái đầu của **mỗi từ** | `"phan van duy".title()` | `"Phan Van Duy"` |
| `.capitalize()` | Chỉ viết hoa chữ cái đầu của **cả chuỗi** | `"hELLO world".capitalize()` | `"Hello world"` |

---

## 2. Cắt tỉa và thay thế ký tự
Dùng để làm sạch khoảng trắng thừa hoặc thay đổi nội dung bên trong chuỗi.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.strip()` | Xóa khoảng trắng (hoặc ký tự chỉ định) ở **đầu và cuối** | `"   42   ".strip()` | `"42"` |
| `.lstrip()` | Chỉ xóa khoảng trắng ở **bên trái** (đầu chuỗi) | `"   hi".lstrip()` | `"hi"` |
| `.rstrip()` | Chỉ xóa khoảng trắng ở **bên phải** (cuối chuỗi) | `"hi   ".rstrip()` | `"hi"` |
| `.replace(a, b)` | Thay thế tất cả đoạn `a` thành đoạn `b` | `"a b c".replace(" ", "...")` | `"a...b...c"` |

---

## 3. Kiểm tra nội dung (Trả về `True` / `False`)
Thường dùng trong các câu lệnh rẽ nhánh `if / elif`.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.startswith(s)` | Kiểm tra chuỗi có **bắt đầu** bằng `s` không | `"hello, world".startswith("hello")` | `True` |
| `.endswith(s)` | Kiểm tra chuỗi có **kết thúc** bằng `s` không | `"cat.jpg".endswith(".jpg")` | `True` |
| `.isdigit()` | Kiểm tra chuỗi có phải toàn bộ là chữ số không | `"123".isdigit()` | `True` |
| `.isalpha()` | Kiểm tra chuỗi có phải toàn bộ là chữ cái không | `"abc".isalpha()` | `True` |

---

## 4. Tách và ghép chuỗi (Làm việc với `list`)

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.split(sep)` | Tách chuỗi thành danh sách (`list`) tại vị trí `sep` | `"10:30".split(":")` | `["10", "30"]` |
| `sep.join(list)` | Nối các phần tử trong `list` thành 1 chuỗi bằng `sep` | `"-".join(["2026", "11", "20"])` | `"2026-11-20"` |

---

## 5. Mẹo nối chuỗi phương thức (Method Chaining)
Vì mỗi phương thức trên đều trả về một chuỗi (`str`) mới, bạn có thể gọi nối tiếp nhiều dấu `.` trên cùng một dòng để làm sạch dữ liệu nhanh gọn:

```python
# Xóa dấu cách thừa 2 đầu + chuyển hết về chữ thường
greeting = input("Greeting: ").strip().lower()

# Kiểm tra điều kiện
if greeting.startswith("hello"):
    print("$0")
elif greeting.startswith("h"):
    print("$20")
else:
    print("$100")
```

> **Lưu ý:** Chuỗi (`str`) trong Python là bất biến (*immutable*). Các phương thức như `.lower()` hay `.strip()` **không làm thay đổi biến gốc**, mà tạo ra một chuỗi mới — vì vậy bạn cần gán lại kết quả vào biến (ví dụ: `text = text.strip()`).