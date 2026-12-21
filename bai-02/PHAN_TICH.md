# Phân tích và thiết kế: bán hàng Phúc Long

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem thực đơn | Chọn `"1"` (`str`) | In danh sách món trong `menu` theo thứ tự: `<MÃ> \| <Tên món> \| <Giá>đ` (ví dụ `TS01 \| Trà sữa Phúc Long \| 55.000đ`) | Không có bẫy dữ liệu |
| 2. Bán món | `code_text` (mã món, `str`) và `qty_text` (số ly, `str`, chuyển sang `int` trong `[1, 20]`) | Chuẩn hóa mã bằng `.strip().upper()` (Bẫy 1: `" td02 "` -> `"TD02"`), cộng dồn vào `sales[code]` và in `Đã bán <Tên món>. Trong ca: <tổng số ly> ly` | Mã không có trong `menu`: `Lỗi: Không có món <MÃ>`. Số ly là `0`, `21`, âm, thập phân, chữ, rỗng (Bẫy 2): `Lỗi: Số ly phải từ 1 đến 20` và không thay đổi `sales` |
| 3. Thống kê ca | Chọn `"3"` (`str`) | Mỗi món đã bán in một dòng theo thứ tự thực đơn `<Tên món>: <số ly> ly, <tiền>đ`, cuối cùng in `Tổng doanh thu: <tổng>đ` | Ca chưa bán món nào (Bẫy 3): chỉ in `Tổng doanh thu: 0đ` |
| 4. Món bán chạy nhất | Chọn `"4"` (`str`) | In `Bán chạy nhất: <Tên món> (<số ly> ly)` | Ca chưa bán món nào (Bẫy 3): `Lỗi: Ca này chưa bán món nào`. Nhiều món cùng số ly cao nhất (Bẫy 4): liệt kê đủ các tên món theo thứ tự thực đơn, cách nhau bởi dấu phẩy |
| 5. Thoát | Chọn `"5"` (`str`) | In `Đã chốt ca. Tạm biệt!` và dừng chương trình | Không có bẫy dữ liệu |
| Lựa chọn khác | Chuỗi không thuộc `"1"`..`"5"` (`str`) | Không thực hiện thao tác dữ liệu, quay lại menu | In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

Tách phần xử lý dữ liệu vào `ban_hang.py` (không gọi `input()`, `print()`) và phần giao diện menu vào `main.py`:

1. Khởi tạo `menu = make_menu()` và dict rỗng `sales = {}`.
2. Lặp vô hạn cho đến khi người dùng chọn thoát:
   - Gọi `show_menu()` để in menu chính.
   - Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: duyệt `menu.items()` và in từng món với `money(price)`.
   - Nếu `choice == "2"`: đọc `code_text` và `qty_text`, gọi `sell(menu, sales, code_text, qty_text)`.
     - Trong `sell`: chuẩn hóa `code = code_text.strip().upper()`, nếu `code not in menu` thì `raise ValueError(f"Không có món {code}")`; ép `qty = int(qty_text.strip())`, nếu lỗi hoặc `qty < 1` hay `qty > 20` thì `raise ValueError("Số ly phải từ 1 đến 20")`; sau đó cập nhật `sales[code] = sales.get(code, 0) + qty` và trả `(tên món, sales[code])`.
     - Ở `main.py`: nếu thành công in `Đã bán <tên>. Trong ca: <tổng> ly`; nếu bắt được `ValueError` thì in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gọi `shift_report(menu, sales)` (duyệt theo thứ tự `menu`, lấy `sales.get(code, 0)`, tính tiền từng món đã bán và cộng dồn tổng doanh thu, cuối cùng thêm dòng `Tổng doanh thu: <tổng>đ`) rồi in từng dòng trả về.
   - Nếu `choice == "4"`: gọi `best_sellers(menu, sales)`. Nếu `sales` rỗng thì báo `ValueError("Ca này chưa bán món nào")`, ngược lại tìm `max_qty = max(sales.values())` và gom tên mọi món theo thứ tự `menu` có số ly bằng `max_qty`. Ở `main.py` in `Bán chạy nhất: <danh sách tên> (<max_qty> ly)` hoặc in `Lỗi: <thông báo>`.
   - Nếu `choice == "5"`: in `Đã chốt ca. Tạm biệt!` rồi `break`.
   - Các trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Dict sales sau từng lần bán

Khởi đầu ca: `sales = {}`.

| Lần bán | sales sau lần bán |
|---|---|
| Ban đầu (chưa bán) | `{}` |
| Bán `td02`, số ly `3` (hợp lệ -> `TD02`) | `{"TD02": 3}` |
| Bán `XX99`, số ly `1` (lỗi không có món) | `{"TD02": 3}` |
| Bán `CF03`, số ly `25` (lỗi số ly ngoài 1..20) | `{"TD02": 3}` |
| Bán `CF03`, số ly `3` (hợp lệ) | `{"TD02": 3, "CF03": 3}` |
| Bán `TD02`, số ly `1` (hợp lệ, cộng dồn) | `{"TD02": 4, "CF03": 3}` |

(Hai dòng đầu sau khởi tạo tương ứng với màn hình mẫu trong đề, ba dòng tiếp theo là các lượt bán còn lại trong kịch bản kiểm tra của `kiem_tra.py`.)

## 4. So sánh list các lần bán và dict đếm

Gọi `n` là số lần bán trong ca (ví dụ `n = 100.000`) và `m` là số món trong thực đơn (`m = 5`).

- Cách cũ (lưu từng lần bán vào `list`, cuối ca mới đếm lại):
  - Mỗi lần bán: thêm phần tử vào cuối list tốn `O(1)`, nhưng phải giữ toàn bộ `n` bản ghi nên bộ nhớ tốn `O(n)` (và nếu không chuẩn hóa mã thì `td02` với `TD02` bị tách thành 2 món khác nhau).
  - Thống kê cuối ca: nếu dùng vòng lặp lồng nhau trên list để gom và đếm số ly của từng mã món thì mất `O(n^2)` (nếu duyệt `m` món trong thực đơn rồi với mỗi món duyệt hết `n` dòng trong list thì mất `O(m * n)`).
  - Tổng cả ca: `O(n^2)` với vòng lặp lồng nhau trên list (hoặc `O(m * n)` nếu duyệt theo thực đơn); khi `n = 100.000`, `O(n^2)` rất chậm.

- Cách mới (đếm ngay khi bán bằng `dict` `sales`):
  - Mỗi lần bán: chuẩn hóa mã, kiểm tra `code in menu` mất `O(1)` và cập nhật `sales[code] = sales.get(code, 0) + qty` mất `O(1)` trung bình, không duyệt thực đơn hay danh sách bán. Bộ nhớ của `sales` chỉ tối đa `O(m)` (nhiều nhất 5 khóa).
  - Thống kê cuối ca (`shift_report` và `best_sellers`): chỉ duyệt qua `m` món trong `menu` và tra cứu `sales` trong `O(1)`, nên tốn `O(m)`, không phụ thuộc số lần bán `n`.
  - Tổng cả ca: `O(n + m)`, vì `m` nhỏ và cố định nên thực tế là `O(n)`. Với 100.000 lần bán vẫn chạy xong trong chưa tới 2 giây.
