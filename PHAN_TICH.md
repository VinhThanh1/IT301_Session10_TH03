# PHÂN TÍCH VÀ THIẾT KẾ: SAPO PRINT TEMPLATE CLI

## 1. Input / Output

| Chức năng         | Input                               | Output khi hợp lệ                                          | Trường hợp lỗi                                                                            |
| ----------------- | ----------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1. Xem các mẫu in | Lựa chọn `1`                        | Hiển thị danh sách mẫu từ `make_templates()`               | Nếu danh sách rỗng thì thông báo chưa có mẫu in                                           |
| 2. Thêm mẫu in    | Chuỗi mẫu in                        | Thêm mẫu vào danh sách và thông báo thành công             | Mẫu rỗng, dài hơn 200 ký tự hoặc sai ngoặc thì từ chối thêm và thông báo lỗi              |
| 3. Kiểm tra mẫu   | Lựa chọn cách kiểm tra và chuỗi mẫu | In `Hợp lệ` nếu mẫu đúng                                   | In `Không hợp lệ` hoặc thông báo chi tiết lỗi tùy cách kiểm tra                           |
| 4. Thoát          | Lựa chọn `4`                        | In `Đã lưu các mẫu in. Tạm biệt!` và kết thúc chương trình | Không có                                                                                  |
| Menu chính        | Số từ 1 đến 4                       | Thực hiện chức năng tương ứng                              | Nhập ký tự hoặc số ngoài phạm vi thì thông báo lựa chọn không hợp lệ và hiển thị lại menu |
| Menu phụ          | Số 1 hoặc 2                         | Kiểm tra đúng/sai hoặc hiển thị chi tiết lỗi               | Nhập lựa chọn khác thì thông báo không hợp lệ và yêu cầu nhập lại                         |

### Các trường hợp kiểm tra dữ liệu

| Dữ liệu đầu vào                     | Kết quả mong đợi                                    |
| ----------------------------------- | --------------------------------------------------- |
| `{ten_khach}`                       | Hợp lệ                                              |
| `[ma_don]`                          | Hợp lệ                                              |
| `(tong_tien)`                       | Hợp lệ                                              |
| `([)]`                              | Không hợp lệ, lỗi tại vị trí 3                      |
| `"{" "}"`                           | Hợp lệ vì ngoặc nằm trong nháy kép                  |
| `"abc`                              | Không hợp lệ, nháy kép chưa đóng tại vị trí 1       |
| `a)(`                               | Không hợp lệ, dấu `)` không có dấu mở tại vị trí 2  |
| `{[(`                               | Không hợp lệ, dấu `(` chưa được đóng tại vị trí 3   |
| `Giảm (10%]`                        | Không hợp lệ, dấu `]` không khớp với `(` ở vị trí 6 |
| Chuỗi rỗng hoặc chỉ có khoảng trắng | Từ chối thêm mẫu                                    |
| Chuỗi dài hơn 200 ký tự             | Từ chối thêm mẫu                                    |

---

## 2. Luồng chương trình

### 2.1. Luồng menu chính

1. Khởi tạo danh sách mẫu in bằng `make_templates()`
2. Hiển thị menu chính gồm 4 chức năng
3. Nhận lựa chọn của người dùng
4. Nếu chọn 1: hiển thị toàn bộ mẫu in hiện có
5. Nếu chọn 2: nhập mẫu mới, làm sạch khoảng trắng hai đầu, kiểm tra độ dài và tính hợp lệ trước khi thêm
6. Nếu chọn 3: hiển thị menu phụ để chọn kiểm tra đúng/sai hoặc kiểm tra chi tiết
7. Nếu chọn 4: hiển thị thông báo thoát và kết thúc chương trình
8. Nếu nhập sai lựa chọn: thông báo lỗi và quay lại menu chính

### 2.2. Luồng kiểm tra mẫu in

1. Nhận chuỗi mẫu in và loại bỏ khoảng trắng ở hai đầu bằng `clean()`
2. Tạo một ngăn xếp `LinkedStack` rỗng
3. Duyệt lần lượt từng ký tự trong chuỗi, vị trí bắt đầu từ 1
4. Nếu gặp dấu nháy kép:
   - Nếu đang ở ngoài chuỗi nháy kép thì bắt đầu ghi nhận vị trí mở nháy
   - Nếu đang ở trong chuỗi nháy kép thì kết thúc vùng bỏ qua
5. Nếu đang ở trong nháy kép thì bỏ qua các ký tự ngoặc
6. Nếu gặp ngoặc mở `(`, `[`, `{` thì đưa ký tự và vị trí vào ngăn xếp
7. Nếu gặp ngoặc đóng `)`, `]`, `}`:
   - Nếu ngăn xếp rỗng thì báo ngoặc đóng không có ngoặc mở
   - Nếu ngoặc đóng không khớp với ngoặc mở trên đỉnh ngăn xếp thì báo lỗi không khớp và vị trí ngoặc mở
   - Nếu khớp thì lấy ngoặc mở ra khỏi ngăn xếp
8. Dừng ngay khi phát hiện lỗi đầu tiên
9. Sau khi duyệt hết chuỗi:
   - Nếu nháy kép chưa đóng thì báo lỗi tại vị trí mở nháy
   - Nếu ngăn xếp còn phần tử thì báo ngoặc mở gần cuối nhất chưa được đóng
   - Nếu không còn lỗi thì trả về `None`, mẫu hợp lệ

---

## 3. Chạy tay thuật toán check_template

Quy ước: Ngăn xếp lưu cặp `(dấu ngoặc mở, vị trí)`. Phần tử bên phải là đỉnh ngăn xếp.

### 3.1. Chạy tay với mẫu `Giảm (10%]`

| Vị trí |    Ký tự     | Thao tác                        | Nội dung ngăn xếp |
| -----: | :----------: | ------------------------------- | ----------------- |
|      1 |      G       | Bỏ qua                          | Rỗng              |
|      2 |      i       | Bỏ qua                          | Rỗng              |
|      3 |      ả       | Bỏ qua                          | Rỗng              |
|      4 |      m       | Bỏ qua                          | Rỗng              |
|      5 | Khoảng trắng | Bỏ qua                          | Rỗng              |
|      6 |      (       | Đưa vào ngăn xếp                | `[(, 6]`          |
|      7 |      1       | Bỏ qua                          | `[(, 6]`          |
|      8 |      0       | Bỏ qua                          | `[(, 6]`          |
|      9 |      %       | Bỏ qua                          | `[(, 6]`          |
|     10 |      ]       | Kiểm tra với ngoặc mở trên đỉnh | `[(, 6]`          |

Tại vị trí 10, dấu `]` cần khớp với dấu `[`, nhưng trên đỉnh ngăn xếp là dấu `(` ở vị trí 6.

Vì vậy thuật toán dừng và trả về:

`Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6`

### 3.2. Chạy tay với mẫu `([)]`

| Vị trí | Ký tự | Thao tác                        | Nội dung ngăn xếp |
| -----: | :---: | ------------------------------- | ----------------- |
|      1 |   (   | Đưa vào ngăn xếp                | `[(, 1]`          |
|      2 |   [   | Đưa vào ngăn xếp                | `[(, 1), ([, 2]`  |
|      3 |   )   | Kiểm tra với ngoặc mở trên đỉnh | `[(, 1), ([, 2]`  |

Tại vị trí 3, dấu `)` cần khớp với dấu `(`, nhưng trên đỉnh ngăn xếp là dấu `[` ở vị trí 2.

Vì vậy thuật toán dừng và trả về:

`Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`

Đây là trường hợp có số lượng ngoặc mở và đóng bằng nhau nhưng thứ tự không đúng.

---

## 4. Vì sao chỉ đếm số lượng ngoặc là không đủ?

Phương pháp chỉ đếm số lượng ngoặc mở và ngoặc đóng không thể xác định chính xác thứ tự lồng nhau của các loại ngoặc.

Ví dụ:

- Mẫu `([])` có số ngoặc mở và đóng bằng nhau, thứ tự đúng nên hợp lệ
- Mẫu `([)]` cũng có số ngoặc mở và đóng bằng nhau, nhưng thứ tự đóng sai nên không hợp lệ

Nếu chỉ đếm số lượng, cả hai mẫu đều có thể được xem là hợp lệ mặc dù `([)]` thực tế sai cấu trúc.

Ngoài ra, phương pháp đếm thông thường không lưu được vị trí của từng ngoặc mở nên khó xác định ngoặc nào gây ra lỗi.

Sử dụng `LinkedStack` giải quyết được vấn đề này vì:

- Ngăn xếp hoạt động theo nguyên tắc LIFO (vào sau, ra trước)
- Ngoặc mở gần nhất phải được đóng trước
- Mỗi ngoặc mở được lưu kèm vị trí xuất hiện
- Khi gặp ngoặc đóng, thuật toán so sánh với ngoặc mở trên đỉnh ngăn xếp
- Có thể phát hiện lỗi sai thứ tự và thông báo chính xác vị trí lỗi đầu tiên

---

## 5. Phân tích độ phức tạp

Gọi `n` là độ dài chuỗi mẫu in.

### 5.1. Độ phức tạp thời gian

| Thao tác                               | Độ phức tạp |
| -------------------------------------- | ----------- |
| Duyệt từng ký tự trong chuỗi           | O(n)        |
| Kiểm tra ký tự có phải ngoặc hay không | O(1)        |
| Đẩy ngoặc vào ngăn xếp                 | O(1)        |
| Lấy ngoặc khỏi ngăn xếp                | O(1)        |
| So sánh hai loại ngoặc                 | O(1)        |
| Kiểm tra toàn bộ mẫu                   | O(n)        |

Mỗi ký tự chỉ được duyệt tối đa một lần. Các thao tác với ngăn xếp đều có độ phức tạp O(1).

Vì vậy, độ phức tạp thời gian của `check_template()` là **O(n)**.

### 5.2. Độ phức tạp bộ nhớ

Trong trường hợp tốt nhất, mẫu không có ngoặc mở nên ngăn xếp không cần lưu phần tử nào.

Trong trường hợp xấu nhất, toàn bộ chuỗi là ngoặc mở, ví dụ:

`((((((((`

Khi đó tất cả ngoặc mở đều được đưa vào ngăn xếp và chưa có ngoặc đóng để lấy chúng ra.

Số phần tử tối đa trong ngăn xếp có thể bằng n.

Vì vậy, độ phức tạp bộ nhớ trong trường hợp xấu nhất là **O(n)**.

---
