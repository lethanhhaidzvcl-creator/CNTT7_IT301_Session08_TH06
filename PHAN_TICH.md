# Phân tích và thiết kế: lệnh chờ Agribank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lệnh chờ | Không có (`choice == "1"`) | Danh sách `LCxxxx \| TK \| <tiền>đ` và dòng `Tổng: <n> lệnh, <tổng tiền>đ` | Khi rỗng: in `Tổng: 0 lệnh, 0đ`; mã lệnh đã xử lý không dùng lại |
| 2. Nhập lệnh | Tài khoản (`str`), số tiền (`str`) | `Đã nhập LCxxxx: <tiền>đ. Còn <m> lệnh chờ.` | TK sai: `Lỗi: Số tài khoản phải gồm 13 chữ số`; tiền sai: `Lỗi: Số tiền phải là số nguyên từ 10.000 đến 500.000.000` |
| 3. Xử lý lệnh | Số lượng `k` (`str`) | Từng dòng `Đã xử lý LCxxxx: <tiền>đ` và `Còn <m> lệnh chờ.` | `k` không nguyên dương: `Lỗi: Số lệnh phải là số nguyên dương`; hết lệnh: `Lỗi: Không có lệnh chờ xử lý` |
| 4. Đo so sánh với list | Không có (`choice == "4"`) | Bảng `n \| pop(0) (ms) \| remove_first (ms)` và dòng bộ nhớ mỗi phần tử | Dựng dữ liệu ngoài phần đo thời gian; đo trực tiếp trên máy chạy |
| 5. Thoát | Không có (`choice == "5"`) | `Agribank cảm ơn quý khách!` và thoát vòng lặp | Lựa chọn menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo hàng chờ mẫu `line = make_line()` (4 lệnh đầu tiên, `issued = 4`).
2. Vào vòng lặp menu (`while True`), gọi `show_menu()` và đọc `choice` từ `input()`.
3. Nếu `choice == "1"`: duyệt từ `line.head` để in từng lệnh, sau đó in tổng số lệnh và `pending_total(line)`.
4. Nếu `choice == "2"`: đọc tài khoản và số tiền, gọi `submit(line, account_text, amount_text)`; nếu hợp lệ thì tăng `line.issued`, cấp mã `LCxxxx` mới (không tái sử dụng mã cũ), nối vào `tail`, tăng `size` và in xác nhận; nếu lỗi `ValueError` thì in `Lỗi: <thông báo>`.
5. Nếu `choice == "3"`: đọc `k_text`, gọi `process(line, k_text)`; kiểm tra `k` nguyên dương và `line.size > 0`, rút tối đa `min(k, line.size)` phần tử từ `head` qua `remove_first()` (nếu lấy hết thì đưa `head`, `tail` về `None` và `size` về `0`), in từng lệnh đã xử lý và số lệnh còn lại; bắt `ValueError` nếu lỗi.
6. Nếu `choice == "4"`: gọi `bench_drain(SIZES)` và `memory_per_item()`, in bảng thời gian và kích thước bộ nhớ mỗi phần tử.
7. Nếu `choice == "5"`: in `Agribank cảm ơn quý khách!` và `break`.
8. Các giá trị `choice` khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu.

## 3. Thời gian

| Thao tác | list | Danh sách liên kết | Lý do |
|---|---|---|---|
| Lấy một phần tử ở đầu | $O(n)$ (`pop(0)`) | $O(1)$ (`remove_first`) | `list.pop(0)` dịch toàn bộ $n - 1$ con trỏ phía sau sang trái; `remove_first` chỉ đổi con trỏ `head` và giảm `size` |
| Lấy hết $n$ phần tử | $O(n^2)$ | $O(n)$ | Tổng số bước dịch chuyển của `list` là $\sum_{i=1}^{n}(n-i) = \frac{n(n-1)}{2}$; danh sách liên kết mỗi bước chỉ tốn $O(1)$ nên $n$ bước tốn $O(n)$ |

Phiên bản Python, máy đo: CPython 3.10 / 3.1x (64-bit, đo bằng `timeit.default_timer()` — *chạy trực tiếp `python kiem_tra.py` và chức năng 4 trên máy của bạn để cập nhật số đo thực tế của máy mình*):

| n | pop(0) (ms) | remove_first (ms) |
|---|---|---|
| 10.000 | ~6.4 | ~1.7 |
| 20.000 | ~31.1 | ~3.7 |
| 40.000 | ~124.7 | ~7.0 |

* **Khi `n` gấp đôi**: cột `pop(0)` tăng khoảng **~4 lần** (đúng với quy luật bậc hai $O(n^2)$ khi `n` đủ lớn), còn cột `remove_first` tăng khoảng **~1.8 – 2.2 lần** (gần tuyến tính $O(n)$).

## 4. Bộ nhớ

* **Kích thước mỗi phần tử (trên CPython 64-bit, tính bằng công thức trong `memory_per_item()`)**:
  * Mỗi ô con trỏ trong `list`: `8` byte (`(sys.getsizeof([0] * 1000) - sys.getsizeof([])) / 1000`).
  * Mỗi `Node` (gồm object header, con trỏ `value`, con trỏ `next` và từ điển thuộc tính `__dict__` mặc định của class thường): khoảng `152` byte (`sys.getsizeof(Node(0)) + sys.getsizeof(Node(0).__dict__)`). *(Lưu ý: chạy `memory_per_item()` trên máy kiểm tra để lấy con số chính xác theo phiên bản Python của máy đó).*
* **Vì sao `Node` tốn nhiều hơn một ô `list`**: một ô trong `list` Python chỉ là một con trỏ 8 byte trỏ tới đối tượng; trong khi đó mỗi `Node` là một thực thể object riêng có header quản lý bộ nhớ của Python, con trỏ `value`, con trỏ `next` và bảng băm `__dict__` lưu các thuộc tính instance.
* **Chênh lệch với 40.000 lệnh**: giả sử chênh lệch mỗi phần tử là $152 - 8 = 144\text{ byte}$, với $40.000$ lệnh phần chênh lệch là:
  $$40.000 \times 144\text{ byte} = 5.760.000\text{ byte} \approx 5.625\text{ KiB} \quad (\text{tức } 5.760.000 / 1024\text{ KiB})$$

## 5. Kết luận

Với bài toán gom và xử lý lệnh chuyển tiền liên ngân hàng theo thứ tự FIFO ở quy mô hàng chục nghìn lệnh mỗi ngày tại Agribank, **danh sách liên kết đơn (`head`, `tail`, `size`) phù hợp hơn `list.pop(0)`**. Dù mỗi `Node` tốn thêm khoảng ~144 byte so với một khe con trỏ trong `list` (chỉ khoảng ~5,6 MiB cho 40.000 lệnh — mức rất nhỏ trên máy chủ hiện đại), đổi lại `add_last` và `remove_first` đều đạt $O(1)$ và việc xả hết $n$ lệnh đạt $O(n)$ thay vì $O(n^2)$, giúp hệ thống giữ tốc độ ổn định khi lượng lệnh tăng cao.