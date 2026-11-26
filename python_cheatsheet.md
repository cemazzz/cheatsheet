# Python String Methods (`.`) Cheatsheet

Tổng hợp toàn diện các phương thức xử lý chuỗi (`str`) thường dùng nhất trong Python, các bài tập của khóa **CS50P**, và các mẹo thực chiến.

---

## 1. Chuẩn hóa chữ hoa / chữ thường
Dùng khi cần đồng bộ dữ liệu người dùng nhập vào (`input`) trước khi đem đi so sánh hoặc hiển thị.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.lower()` | Chuyển toàn bộ chuỗi thành chữ thường | `"Hello World".lower()` | `"hello world"` |
| `.upper()` | Chuyển toàn bộ chuỗi thành chữ in hoa | `"python".upper()` | `"PYTHON"` |
| `.title()` | Viết hoa chữ cái đầu của **mỗi từ** | `"phan van duy".title()` | `"Phan Van Duy"` |
| `.capitalize()` | Chỉ viết hoa chữ cái đầu của **cả chuỗi** | `"hELLO world".capitalize()` | `"Hello world"` |
| `.swapcase()` | Đảo ngược chữ hoa thành thường và ngược lại | `"PyThOn".swapcase()` | `"pYtHoN"` |
| `.casefold()` | Chuyển chữ thường mạnh hơn `.lower()` (tốt cho đa ngôn ngữ) | `"Straße".casefold()` | `"strasse"` |

---

## 2. Cắt tỉa, xóa và thay thế ký tự
Dùng để làm sạch khoảng trắng thừa, tiền tố/hậu tố hoặc thay đổi nội dung bên trong chuỗi.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.strip(chars)` | Xóa khoảng trắng (hoặc ký tự chỉ định) ở **đầu và cuối** | `"   42   ".strip()` | `"42"` |
| `.lstrip(chars)` | Chỉ xóa khoảng trắng/ký tự ở **bên trái** (đầu chuỗi) | `"$$$100".lstrip("$")` | `"100"` |
| `.rstrip(chars)` | Chỉ xóa khoảng trắng/ký tự ở **bên phải** (cuối chuỗi) | `"hi!!!".rstrip("!")` | `"hi"` |
| `.removeprefix(s)` | Xóa chính xác chuỗi tiền tố `s` ở đầu (Python 3.9+) | `"$50.00".removeprefix("$")` | `"50.00"` |
| `.removesuffix(s)` | Xóa chính xác chuỗi hậu tố `s` ở cuối (Python 3.9+) | `"15%".removesuffix("%")` | `"15"` |
| `.replace(a, b, n)` | Thay thế đoạn `a` thành `b` (tùy chọn `n` lần đầu tiên) | `"a b c".replace(" ", "...")` | `"a...b...c"` |

> **Mẹo CS50P (Bài *Tip Calculator*):** Thay vì dùng `.replace("$", "")`, dùng `.removeprefix("$")` và `.removesuffix("%")` sẽ an toàn hơn vì nó chỉ cắt đúng phần đầu hoặc đuôi.

---

## 3. Tìm kiếm và đếm chuỗi con
Dùng để xác định vị trí hoặc tần suất xuất hiện của một ký tự/từ trong chuỗi.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.find(sub)` | Tìm vị trí (index) đầu tiên của `sub` (trả về `-1` nếu không thấy) | `"banana".find("na")` | `2` |
| `.rfind(sub)` | Tìm vị trí xuất hiện **cuối cùng** của `sub` | `"banana".rfind("na")` | `4` |
| `.index(sub)` | Giống `.find()`, nhưng **báo lỗi `ValueError`** nếu không thấy | `"hello".index("e")` | `1` |
| `.count(sub)` | Đếm số lần xuất hiện không chồng lấn của `sub` | `"banana".count("a")` | `3` |

---

## 4. Kiểm tra nội dung (Trả về `True` / `False`)
Thường dùng để validate dữ liệu đầu vào trong các câu lệnh rẽ nhánh `if / elif` hoặc vòng lặp `while`.

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.startswith(s)` | Kiểm tra chuỗi có **bắt đầu** bằng `s` (hoặc tuple các chuỗi) | `"cat.jpg".startswith(("cat", "dog"))` | `True` |
| `.endswith(s)` | Kiểm tra chuỗi có **kết thúc** bằng `s` (hoặc tuple các chuỗi) | `"cat.jpg".endswith((".jpg", ".png"))` | `True` |
| `.isdigit()` | Kiểm tra toàn bộ là chữ số (`0-9`) | `"123".isdigit()` | `True` |
| `.isnumeric()` | Kiểm tra ký tự số (bao gồm cả số La Mã, phân số Unicode) | `"½".isnumeric()` | `True` |
| `.isalpha()` | Kiểm tra toàn bộ là chữ cái (không có số, dấu cách) | `"abc".isalpha()` | `True` |
| `.isalnum()` | Kiểm tra chỉ gồm chữ cái và số (rất hay dùng trong CS50P) | `"CS50P".isalnum()` | `True` |
| `.isspace()` | Kiểm tra chuỗi chỉ toàn khoảng trắng (` `, `\t`, `\n`) | `"   \n".isspace()` | `True` |
| `.isupper()` | Kiểm tra tất cả chữ cái có đang viết hoa hết không | `"ABC 123".isupper()` | `True` |
| `.islower()` | Kiểm tra tất cả chữ cái có đang viết thường hết không | `"abc 123".islower()` | `True` |
| `.istitle()` | Kiểm tra chuỗi có đang viết hoa chữ cái đầu mỗi từ không | `"Hello World".istitle()` | `True` |

---

## 5. Tách và ghép chuỗi (Làm việc với `list` & `tuple`)

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.split(sep)` | Tách chuỗi thành `list` tại `sep` (mặc định tách theo mọi khoảng trắng) | `"  a   b  c ".split()` | `["a", "b", "c"]` |
| `.rsplit(sep, max)` | Tách chuỗi từ **bên phải** sang với số lần tối đa `max` | `"a/b/c".rsplit("/", 1)` | `["a/b", "c"]` |
| `.splitlines()` | Tách chuỗi nhiều dòng thành `list` theo dấu xuống dòng `\n` | `"Line 1\nLine 2".splitlines()` | `["Line 1", "Line 2"]` |
| `sep.join(iterable)` | Nối các phần tử chuỗi trong `list`/`tuple` bằng `sep` | `"-".join(["2026", "11", "20"])` | `"2026-11-20"` |
| `.partition(sep)` | Chia chuỗi làm 3 phần (`trước`, `sep`, `sau`) tại lần gặp đầu tiên | `"user@gmail.com".partition("@")` | `("user", "@", "gmail.com")` |

---

## 6. Căn lề và định dạng hiển thị
Hữu ích khi in bảng biểu, hóa đơn, hoặc chuẩn hóa mã số (ví dụ mã sinh viên, giờ phút).

| Phương thức | Công dụng | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `.zfill(width)` | Thêm số `0` vào bên trái cho đủ độ dài `width` | `"7".zfill(2)` | `"07"` |
| `.center(width, fill)` | Căn giữa chuỗi trong khung `width`, lấp đầy bằng `fill` | `"HI".center(6, "-")` | `"--HI--"` |
| `.ljust(width, fill)` | Căn lề trái trong khung `width` | `"Item".ljust(8, ".")` | `"Item...."` |
| `.rjust(width, fill)` | Căn lề phải trong khung `width` | `"100".rjust(6, " ")` | `"   100"` |

---

## 7. Các thao tác bổ trợ (Không dùng dấu `.` nhưng đi liền với `str`)
Ngoài các phương thức gắn dấu chấm, Python còn có các toán tử và hàm tích hợp cực mạnh cho chuỗi:

* **Toán tử `in` / `not in`:** Kiểm tra chuỗi con có nằm bên trong chuỗi lớn hay không (nhanh và gọn hơn `.find()`).
  ```python
  if "@" in email and "." in email:
      print("Valid format")
  ```
* **String Slicing (`[start:stop:step]`):** Cắt lát chuỗi theo chỉ mục.
  ```python
  plate = "CS50"
  print(plate[:2])   # "CS" (Lấy 2 ký tự đầu)
  print(plate[2:])   # "50" (Lấy từ ký tự thứ 2 đến hết)
  print(plate[::-1]) # "05SC" (Đảo ngược chuỗi)
  ```
* **Hàm `len(s)`:** Trả về độ dài (số lượng ký tự) của chuỗi.
* **Bảng dịch ký tự `.maketrans()` & `.translate()`:** Thay thế cùng lúc nhiều ký tự khác nhau (ví dụ xóa toàn bộ nguyên âm trong bài *Just setting up my twttr* của CS50P):
  ```python
  table = str.maketrans("", "", "aeiouAEIOU")
  print("Twitter".translate(table))  # "Twttr"
  ```

---

## 8. Ví dụ tổng hợp (Áp dụng thực tế trong CS50P)

### Ví dụ 1: Method Chaining (Nối chuỗi phương thức)
Vì mỗi phương thức đều trả về một chuỗi (`str`) mới, bạn có thể gọi nối tiếp nhiều dấu `.` trên cùng một dòng:
```python
# Bài Home Federal Savings Bank: Xóa dấu cách thừa 2 đầu + chuyển về chữ thường
greeting = input("Greeting: ").strip().lower()

if greeting.startswith("hello"):
    print("$0")
elif greeting.startswith("h"):
    print("$20")
else:
    print("$100")
```

### Ví dụ 2: Kiểm tra biển số xe (*Vanity Plates* - CS50P)
Kết hợp kiểm tra độ dài, slicing và các hàm `.isalpha()`, `.isalnum()`:
```python
def is_valid(s):
    # Độ dài từ 2 đến 6, chỉ gồm chữ và số, 2 ký tự đầu phải là chữ cái
    if 2 <= len(s) <= 6 and s.isalnum() and s[:2].isalpha():
        return True
    return False
```

> **Lưu ý quan trọng:** Chuỗi (`str`) trong Python là kiểu dữ liệu bất biến (*immutable*). Mọi phương thức như `.lower()`, `.strip()` hay `.replace()` **không làm thay đổi biến gốc**, mà luôn tạo ra một bản sao mới — vì vậy bạn bắt buộc phải gán lại kết quả vào biến (ví dụ: `text = text.strip()`).
