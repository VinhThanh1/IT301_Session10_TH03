# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | Không nhập thêm; dùng `templates` (list các chuỗi) | In lần lượt từng mẫu theo số thứ tự, bắt đầu từ 1 | Danh sách rỗng thì không có dòng mẫu để in |
| 2. Thêm mẫu in | Một chuỗi mẫu (`str`) | Làm sạch khoảng trắng hai đầu, kiểm tra hợp lệ, thêm vào cuối danh sách và in `Đã thêm mẫu 4.` (hoặc số thứ tự tương ứng) | Rỗng/chỉ có khoảng trắng hoặc dài hơn 200 ký tự: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`; sai ngoặc/nháy: `Lỗi: <thông báo lỗi tại vị trí>`; không thêm mẫu lỗi |
| 3. Kiểm tra một mẫu – chỉ báo đúng/sai | Chọn cách `1`, sau đó nhập chuỗi mẫu (`str`) | In `Hợp lệ` nếu đúng, ngược lại in `Không hợp lệ` | Không dừng chương trình; mẫu trống vẫn được xem là không hợp lệ theo kiểm tra ngoặc? Hàm kiểm tra cú pháp trả `None` cho chuỗi rỗng, nên in `Hợp lệ` |
| 3. Kiểm tra một mẫu – chi tiết lỗi | Chọn cách `2`, sau đó nhập chuỗi mẫu (`str`) | In `Hợp lệ` nếu không có lỗi | In đúng lỗi đầu tiên: ngoặc đóng không có mở; ngoặc đóng không khớp; nháy kép chưa đóng; hoặc ngoặc mở chưa đóng |
| 4. Thoát | Chọn `4` | In `Đã lưu các mẫu in. Tạm biệt!` và kết thúc vòng lặp | Lựa chọn menu chính khác `1`–`4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`; lựa chọn menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Gọi `make_templates()` để tạo danh sách ba mẫu đang dùng
2. Lặp: in menu chính và đọc lựa chọn
3. Nếu chọn `1`: duyệt danh sách, in số thứ tự và nội dung từng mẫu
4. Nếu chọn `2`: đọc mẫu, gọi `add_template()`; hàm này gọi `clean()` trước, sau đó gọi `check_template()`; chỉ nối mẫu vào danh sách khi hợp lệ
5. Nếu chọn `3`: hiện menu phụ, nhận cách kiểm tra và mẫu cần kiểm tra
   - Cách `1`: gọi `is_balanced()` và in `Hợp lệ` hoặc `Không hợp lệ`
   - Cách `2`: gọi `check_template()` và in thông báo lỗi chi tiết; nếu kết quả là `None` thì in `Hợp lệ`
   - Cách khác: in `Lựa chọn không hợp lệ.` rồi quay về menu chính
6. Nếu chọn `4`: in lời chào tạm biệt và thoát vòng lặp
7. Mọi dữ liệu nhập sai được xử lý bằng thông báo, không làm chương trình dừng bất thường

## 3. Chạy tay check_template

Ngăn xếp được biểu diễn theo thứ tự **đáy → đỉnh**. Mỗi phần tử gồm dấu ngoặc và vị trí mở.

### Mẫu `Giảm (10%]`

| Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|
| `(` (6) | `[(, 6]` | Đẩy ngoặc mở vào ngăn xếp |
| `]` (10) | `[(, 6]` | Sai cặp: `]` cần `[` nhưng đỉnh là `(`; báo `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |

### Mẫu `([)]`

| Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|
| `(` (1) | `[(, 1]` | Đẩy `(` |
| `[` (2) | `[(, 1), ([, 2]` | Đẩy `[` |
| `)` (3) | `[(, 1), ([, 2]` | Sai thứ tự: `)` cần `(` nhưng đỉnh là `[`; báo `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

## 4. Big-O, bộ nhớ

Gọi `n` là số ký tự của mẫu in.

- **Thời gian `check_template`:** `O(n)`, vì duyệt chuỗi đúng một lượt; mỗi ký tự chỉ thực hiện một số thao tác ngăn xếp `O(1)`
- **Thời gian thao tác `LinkedStack`:** `push`, `pop`, `peek`, `is_empty`, `size` đều `O(1)`; không cần duyệt danh sách liên kết
- **Bộ nhớ phụ:** `O(n)` trong trường hợp xấu nhất
- **Ngăn xếp dùng nhiều bộ nhớ nhất** khi mẫu có nhiều ngoặc mở liên tiếp và chưa có ngoặc đóng, ví dụ `{[(`; khi đó mỗi dấu mở được lưu thành một node
- Nếu có `k` dấu ngoặc mở chưa đóng tại một thời điểm thì ngăn xếp chứa `k` node; tối đa `O(n)` node
- Không dùng list Python làm ngăn xếp; mỗi node lưu cặp `(dấu_mở, vị_trí)` để vừa kiểm tra đúng cặp vừa báo được vị trí ngoặc mở
