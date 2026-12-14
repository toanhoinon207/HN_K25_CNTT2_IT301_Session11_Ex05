# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng đợi | Không | Hiển thị danh sách yêu cầu theo thứ tự FIFO và số yêu cầu đang chờ | Hàng đợi đang trống |
| 2. Gửi yêu cầu | Số điện thoại (`str`), số tiền (`str`) | Thêm yêu cầu mới vào cuối hàng đợi, cấp mã YC tiếp theo và thông báo đã nhận | Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0; Số tiền phải là số nguyên từ 1.000 đến 50.000.000 |
| 3. Xử lý yêu cầu | Số lượng yêu cầu cần xử lý (`str`) | Lấy tối đa k yêu cầu ở đầu hàng đợi và hiển thị thông tin từng yêu cầu | Số yêu cầu phải là số nguyên dương; Không có yêu cầu đang chờ |
| 4. Đo ba cách cài hàng đợi | Không | Hiển thị thời gian xử lý của list, LinkedQueue, deque và kích thước bộ nhớ | Không có |
| 5. Thoát | Không | Hiển thị thông báo kết thúc chương trình | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 (nếu nhập lựa chọn khác) |

## 2. Luồng chương trình

1. Khởi tạo hàng đợi thanh toán bằng PaymentQueue, sử dụng collections.deque.
2. Tạo sẵn 4 yêu cầu thanh toán mẫu bằng hàm make_queue().
3. Hiển thị menu và nhận lựa chọn của người dùng.
4. Xử lý theo lựa chọn:
    * Lựa chọn 1: Duyệt hàng đợi để hiển thị các yêu cầu đang chờ.
    * Lựa chọn 2: Nhập số điện thoại và số tiền, kiểm tra dữ liệu bằng submit(). Nếu hợp lệ, cấp mã và thêm yêu cầu vào cuối hàng đợi bằng append().
    * Lựa chọn 3: Nhập số lượng cần xử lý, kiểm tra bằng process(). Nếu hợp lệ, lấy yêu cầu ở đầu hàng đợi bằng popleft().
    * Lựa chọn 4: Gọi bench_drain() để so sánh ba cách cài đặt hàng đợi và memory_report() để đo bộ nhớ.
    * Lựa chọn 5: Kết thúc chương trình.
5. Nếu dữ liệu không hợp lệ, hiển thị thông báo lỗi và quay lại menu.
6. Tiếp tục vòng lặp cho đến khi người dùng chọn thoát.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| `list.pop(0)` | O(n) | O(n^2) |
| `LinkedQueue.dequeue()` | O(1) | O(n) |
| `deque.popleft()` | O(1) | O(n) |

Phiên bản Python, máy đo: 3.12.10 - Windows-11-10.0.26300-SP0

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
| 20.000 | 29.008 | 1.478 | 0.296 |
| 40.000 | 91.126 | 2.992 | 0.607 |
| 80.000 | 458.588 | 5.740 | 1.208 |

## 4. Bộ nhớ

| Cấu trúc | Kích thước (byte) |
|---|---|
| list | 640056 |
| deque | 660760 |

## 5. Kết luận

- List dễ sử dụng nhưng không phù hợp khi thường xuyên lấy phần tử ở đầu vì thao tác pop(0) có độ phức tạp O(n).
- LinkedQueue có thao tác thêm và lấy phần tử ở hai đầu với độ phức tạp O(1), nhưng cần tự quản lý các node và con trỏ.
- Deque hỗ trợ trực tiếp append() và popleft(), có hiệu năng tốt cho hàng đợi FIFO và không cần tự quản lý node.