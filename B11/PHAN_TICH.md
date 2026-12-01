# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`: giá nguyên dương (đồng); `percent`: số nguyên | Một số nguyên: giá sau giảm, làm tròn xuống nghìn đồng, tối thiểu 1.000đ | `percent` ngoài khoảng 1..90: `ValueError("Phần trăm giảm phải từ 1 đến 90.")` |
| `apply_discount_in_place(prices, percent)` | `prices`: list giá nguyên; `percent`: số nguyên | `None`; sửa trực tiếp từng phần tử của list | `percent` không hợp lệ: báo cùng `ValueError`, không sửa list |
| `discounted_copy(prices, percent)` | `prices`: list giá nguyên; `percent`: số nguyên | List mới chứa các giá sau giảm; list đầu vào không đổi | `percent` không hợp lệ: báo cùng `ValueError`; list rỗng vẫn phải kiểm tra `percent` |
| `total_after_discount(prices, percent)` | `prices`: list giá nguyên; `percent`: số nguyên | Một số nguyên là tổng giá sau giảm; list rỗng cho tổng `0` | `percent` không hợp lệ: báo cùng `ValueError`, kể cả khi list rỗng |

Giả sử giá đầu vào là số nguyên dương tính bằng đồng. Đề và các kiểm tra quy định rõ việc kiểm tra `percent`; không suy diễn thêm quy tắc cho kiểu giá hoặc giá âm.

## 2. Công thức làm tròn xuống đến nghìn đồng

Với phần trăm hợp lệ, tính giá sau giảm rồi làm tròn xuống đến bội số 1.000 gần nhất, cuối cùng áp dụng mức giá sàn 1.000đ. Có thể làm hoàn toàn bằng số nguyên:

```text
max(1000, (price * (100 - percent) // 100000) * 1000)
```

Phép `//` làm tròn xuống. Mẫu số `100000` gộp phép tính phần trăm (`100`) và đơn vị nghìn đồng (`1000`).

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Ban đầu:

```text
prices ──► list A [259000, 99000, 1490000, 1500]
```

- `discounted_price(259000, 15)` chỉ tính và trả về số `220000`; không tạo hoặc sửa list.
- `discounted_copy(prices, 15)` tạo list mới; list gốc vẫn giữ nguyên:

```text
prices ──► list A [259000, 99000, 1490000, 1500]
             list B [220000, 84000, 1266000, 1000] ◄── kết quả
```

- `total_after_discount(prices, 15)` cộng dồn vào một biến tổng, không tạo list:

```text
prices ──► list A [259000, 99000, 1490000, 1500]  (không đổi)
total = 1571000
```

- `apply_discount_in_place(prices, 15)` thay từng phần tử ngay trong list A, không tạo list mới và trả về `None`:

```text
prices ──► list A [220000, 84000, 1266000, 1000]
```

## 4. Độ phức tạp

Gọi `n = len(prices)`. Bộ nhớ phụ không tính list đầu vào; với `discounted_copy`, list kết quả được tính là bộ nhớ phụ.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | `O(1)` | `O(1)` |
| `apply_discount_in_place` | `O(n)` | `O(1)` |
| `discounted_copy` | `O(n)` | `O(n)` |
| `total_after_discount` | `O(n)` | `O(1)` |

Màn hình “Áp dụng” cần sửa list đang được ứng dụng sử dụng. Nếu chỉ gán `prices = discounted_copy(...)` bên trong hàm, tên cục bộ `prices` trỏ sang list mới còn list mà bên gọi đang giữ không đổi. Sửa từng phần tử tại chỗ vừa giữ nguyên danh tính list (các tham chiếu khác vẫn thấy dữ liệu mới), vừa không cần cấp phát list thứ hai.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

Mỗi hàm nên kiểm tra `percent` đúng một lần trước khi xử lý:

| Hàm | Số lần kiểm tra `percent` |
|---|---:|
| `discounted_price` | 1 lần mỗi lần gọi |
| `apply_discount_in_place` | 1 lần trước vòng lặp |
| `discounted_copy` | 1 lần trước khi tạo kết quả |
| `total_after_discount` | 1 lần trước khi cộng dồn |

Đặc biệt với `apply_discount_in_place`, phải kiểm tra trước vòng lặp. Nếu kiểm tra sau khi đã sửa một số phần tử, lỗi có thể khiến list bị giảm giá dở dang. Kiểm tra đầu tiên bảo đảm `percent` sai thì không phần tử nào bị thay đổi; đồng thời list rỗng vẫn báo lỗi khi `percent` sai. Sau khi xác thực một lần, vòng lặp tính giá cho từng phần tử mà không lặp lại bước kiểm tra.