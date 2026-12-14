# Phân tích và thiết kế: Sapo Print Template CLI

## 1. Input / Output

| Chức năng | Input | Xử lý | Output / trường hợp lỗi |
|---|---|---|---|
| 1. Xem các mẫu in | Không có | Duyệt danh sách `templates` theo thứ tự đang lưu, đánh số từ 1. | In từng mẫu theo dạng `1. <nội dung>`. |
| 2. Thêm mẫu in | Một chuỗi mẫu do người dùng nhập. | Bỏ khoảng trắng hai đầu bằng `clean`; kiểm tra độ dài từ 1 đến 200; gọi `check_template`; chỉ thêm nếu không có lỗi. | Thành công: `Đã thêm mẫu <số thứ tự>.` Mẫu rỗng hoặc dài hơn 200: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`. Mẫu sai ngoặc/nháy: `Lỗi: <thông báo chi tiết>`. Mẫu không hợp lệ không được thêm vào danh sách. |
| 3. Kiểm tra một mẫu | Chọn cách 1 (chỉ báo đúng/sai) hoặc 2 (chi tiết lỗi), sau đó nhập mẫu. | Kiểm tra lựa chọn menu phụ; làm sạch và kiểm tra độ dài; dùng `is_balanced` hoặc `check_template`. | Cách 1: chỉ in `Hợp lệ` hoặc `Không hợp lệ`. Cách 2: in `Hợp lệ` hoặc thông báo lỗi đầu tiên kèm vị trí. Mẫu rỗng/dài hơn 200: in `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`. Lựa chọn menu phụ sai: `Lựa chọn không hợp lệ.` và quay về menu chính. |
| 4. Thoát | Lựa chọn `4`. | Kết thúc vòng lặp menu. | In `Đã lưu các mẫu in. Tạm biệt!`. |

### Các dạng lỗi của `check_template`

- Gặp dấu đóng `)`, `]`, `}` khi ngăn xếp rỗng: `Vị trí <p>: dấu '<c>' không có dấu mở`.
- Gặp dấu đóng không khớp với ngoặc mở trên đỉnh: `Vị trí <p>: dấu '<c>' không khớp với '<o>' ở vị trí <q>`.
- Đọc hết mẫu mà nháy kép vẫn mở: `Vị trí <q>: dấu nháy kép chưa được đóng`.
- Đọc hết mẫu mà còn ngoặc mở: báo ngoặc trên đỉnh ngăn xếp, tức ngoặc mở gần cuối nhất: `Vị trí <q>: dấu '<o>' chưa được đóng`.

Vị trí được tính từ 1 trên chuỗi sau khi bỏ khoảng trắng ở hai đầu. Trong vùng nằm giữa hai dấu `"`, mọi dấu ngoặc đều được xem là chữ in nguyên văn và bị bỏ qua khi kiểm tra.

## 2. Luồng chương trình

### Luồng kiểm tra `check_template(text)`

1. Bỏ khoảng trắng hai đầu của mẫu; tạo `LinkedStack` rỗng.
2. Đọc lần lượt từng ký tự từ trái sang phải, vị trí bắt đầu từ 1.
3. Nếu gặp `"`, bật hoặc tắt trạng thái đang ở trong nháy kép và ghi nhớ vị trí nháy mở. Không xử lý ký tự đó như ngoặc.
4. Nếu đang ở trong nháy kép, bỏ qua ký tự hiện tại.
5. Nếu gặp ngoặc mở `(`, `[` hoặc `{`, đưa cặp `(loại ngoặc, vị trí)` vào ngăn xếp.
6. Nếu gặp ngoặc đóng:
   - Ngăn xếp rỗng: trả về lỗi không có dấu mở tại vị trí hiện tại.
   - Đỉnh ngăn xếp khác loại ngoặc cần đóng: trả về lỗi không khớp tại vị trí hiện tại, kèm vị trí ngoặc mở ở đỉnh.
   - Cùng loại: lấy ngoặc mở ở đỉnh ra khỏi ngăn xếp.
7. Hết chuỗi: nếu nháy kép còn mở thì báo vị trí nháy mở; nếu không, nếu ngăn xếp còn phần tử thì báo ngoặc ở đỉnh; nếu cả hai đều không còn thì trả về `None`.

### Luồng menu `main()`

1. Tạo danh sách mẫu ban đầu bằng `make_templates()`.
2. In menu chính và nhận lựa chọn.
3. Lựa chọn 1: in lần lượt các mẫu và số thứ tự.
4. Lựa chọn 2: nhận mẫu, gọi `add_template`; in số thứ tự mới nếu thành công, nếu có `ValueError` thì in `Lỗi: ...` và tiếp tục vòng lặp.
5. Lựa chọn 3: in menu phụ. Nếu lựa chọn phụ sai thì báo lỗi và quay lại menu chính. Nếu hợp lệ, nhận mẫu, gọi `clean`, rồi dùng `is_balanced` (chế độ 1) hoặc `check_template` (chế độ 2). Lỗi dữ liệu được báo mà không làm dừng chương trình.
6. Lựa chọn 4: in lời chào tạm biệt và kết thúc vòng lặp. Lựa chọn chính sai: báo lỗi và tiếp tục.

Các hàm nghiệp vụ trong `mau_in.py` không gọi `input()` hoặc `print()`; phần nhập và hiển thị chỉ nằm trong `main.py`.

## 3. Chạy tay `check_template`

Ngăn xếp được ghi theo thứ tự **đáy → đỉnh**. Mỗi phần tử gồm `(ngoặc mở, vị trí)`.

### Mẫu `Giảm (10%]`

| Vị trí | Ký tự | Thao tác | Ngăn xếp sau ký tự | Kết quả |
|---:|:---:|---|---|---|
| 1 | `G` | Ký tự thường, bỏ qua | `[]` | Tiếp tục |
| 2 | `i` | Ký tự thường, bỏ qua | `[]` | Tiếp tục |
| 3 | `ả` | Ký tự thường, bỏ qua | `[]` | Tiếp tục |
| 4 | `m` | Ký tự thường, bỏ qua | `[]` | Tiếp tục |
| 5 | dấu cách | Ký tự thường, bỏ qua | `[]` | Tiếp tục |
| 6 | `(` | Đẩy `('(', 6)` | `[('(', 6)]` | Tiếp tục |
| 7 | `1` | Ký tự thường, bỏ qua | `[('(', 6)]` | Tiếp tục |
| 8 | `0` | Ký tự thường, bỏ qua | `[('(', 6)]` | Tiếp tục |
| 9 | `%` | Ký tự thường, bỏ qua | `[('(', 6)]` | Tiếp tục |
| 10 | `]` | Đỉnh là `(`, không khớp với `]` | `[('(', 6)]` | Dừng và trả `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |

### Mẫu `([)]`

| Vị trí | Ký tự | Thao tác | Ngăn xếp sau ký tự | Kết quả |
|---:|:---:|---|---|---|
| 1 | `(` | Đẩy `('(', 1)` | `[('(', 1)]` | Tiếp tục |
| 2 | `[` | Đẩy `('[', 2)` | `[('(', 1), ('[', 2)]` | Tiếp tục |
| 3 | `)` | Đỉnh là `[`, không khớp với `)` | `[('(', 1), ('[', 2)]` | Dừng và trả `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

Ký tự thứ 4 (`]`) không được xử lý vì chương trình đã gặp lỗi đầu tiên tại vị trí 3 và trả về ngay.

### Một số bẫy cần chú ý

- `"{" "}"` hợp lệ vì hai dấu ngoặc nhọn nằm trong hai vùng nháy kép.
- Nếu nháy kép mở nhưng chưa đóng, vị trí báo lỗi là vị trí dấu nháy mở.
- `a)(` báo lỗi tại vị trí 2 ngay khi gặp `)` lúc ngăn xếp rỗng; không đợi đến cuối chuỗi để báo `(` chưa đóng.
- `{[(` kết thúc với ba ngoặc mở; đỉnh ngăn xếp là `(` ở vị trí 3 nên lỗi được báo tại vị trí 3.
- Mẫu rỗng hoặc dài hơn 200 ký tự bị `clean` từ chối trước khi thêm hoặc kiểm tra qua menu. Bản thân `check_template` chỉ kiểm tra cấu trúc ngoặc/nháy; chuỗi rỗng không có lỗi cấu trúc nên trả `None`.

## 4. Big-O và bộ nhớ

Gọi `n` là số ký tự của mẫu sau khi bỏ khoảng trắng hai đầu.

| Hàm / thao tác | Độ phức tạp thời gian | Giải thích |
|---|---:|---|
| `LinkedStack.push` | `O(1)` | Tạo một nút mới và nối vào `head`. |
| `LinkedStack.pop` | `O(1)` | Lấy nút đầu và cập nhật `head`. |
| `LinkedStack.peek` | `O(1)` | Đọc giá trị tại `head`. |
| `LinkedStack.is_empty` | `O(1)` | Kiểm tra `_size`. |
| `LinkedStack.size` | `O(1)` | Trả về `_size`, không duyệt nút. |
| `check_template` | `O(n)` | Mỗi ký tự được đọc tối đa một lần; thao tác ngăn xếp tại mỗi ký tự đều `O(1)`. |
| `is_balanced` | `O(n)` | Gọi `check_template` một lần. |
| `add_template` | `O(n)` | Làm sạch, kiểm tra mẫu; thao tác thêm cuối danh sách mẫu thông thường là `O(1)` trung bình. |

Bộ nhớ phụ của `check_template` là `O(n)` trong trường hợp xấu nhất. Ngăn xếp lớn nhất khi mẫu chứa nhiều ngoặc mở liên tiếp mà chưa có ngoặc đóng, ví dụ `{[(` hoặc một chuỗi chỉ gồm các ký tự ngoặc mở; khi đó có thể lưu tới `n` phần tử. Các ký tự nằm trong nháy kép không được đưa vào ngăn xếp.

Chỉ đếm số lượng ngoặc mở và đóng không đủ vì không kiểm tra được thứ tự lồng nhau. Ví dụ `([)]` có số lượng ngoặc mở/đóng của từng loại bằng nhau nhưng thứ tự sai: tại vị trí 3, `)` không thể đóng `[` đang nằm trên đỉnh. Ngăn xếp giải quyết việc này bằng nguyên tắc **vào sau, ra trước** (LIFO), buộc mỗi ngoặc đóng phải khớp với ngoặc mở gần nhất chưa được đóng.
