# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay `find_route(routes, "TD-11")` với mã hiện tại

Danh sách:

```python
["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]
```

Độ dài đoạn đang xét được tính bằng `hi - lo + 1`.

| Vòng | `lo` đầu vòng | `hi` đầu vòng | `mid` | `routes[mid]` | Quyết định của code hiện tại | Độ dài đoạn sau vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | `Q1-07` | Nhỏ hơn `TD-11`, gán `lo = mid = 2` | 4 |
| 2 | 2 | 5 | 3 | `Q3-02` | Nhỏ hơn `TD-11`, gán `lo = mid = 3` | 3 |
| 3 | 3 | 5 | 4 | `TD-05` | Nhỏ hơn `TD-11`, gán `lo = mid = 4` | 2 |
| 4 | 4 | 5 | 4 | `TD-05` | Nhỏ hơn `TD-11`, vẫn gán `lo = mid = 4` | 2 |
| 5 | 4 | 5 | 4 | `TD-05` | Quyết định lặp lại, `lo` và `hi` không đổi | 2 |

Từ vòng 4, chương trình lặp mãi ở đoạn `[4, 5]`. `mid` luôn bằng 4, nên phần tử `TD-05` được xét đi xét lại và không bao giờ tiến đến `TD-11`.

## 2. Câu hỏi soát lỗi trả lời "không"

Câu hỏi: **Sau mỗi vòng chưa tìm thấy, đoạn từ `lo` đến `hi` có ngắn đi ít nhất một phần tử không?**

Câu trả lời là **không**, bắt đầu từ vòng 4. Dòng gây lỗi là:

```python
lo = mid
```

Vì `routes[mid]` đã được so sánh và nhỏ hơn mã cần tìm, vị trí `mid` chắc chắn không phải kết quả. Phải loại bỏ cả vị trí đó bằng `lo = mid + 1`. Nếu chỉ gán `lo = mid`, khi đoạn còn hai phần tử thì `mid == lo`, khiến `lo` đứng yên.

## 3. Lỗi thứ hai: chỉ sửa dòng `lo`, rồi tra `AA-00`

Giả sử đã sửa `lo = mid + 1` nhưng vẫn giữ dòng `hi = mid`. Khi tìm `AA-00`, mọi mã trong danh sách đều lớn hơn mã cần tìm:

| Vòng | `lo` đầu vòng | `hi` đầu vòng | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn sau vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | `Q1-07` | Lớn hơn `AA-00`, gán `hi = mid = 2` | 3 |
| 2 | 0 | 2 | 1 | `Q1-01` | Lớn hơn `AA-00`, gán `hi = mid = 1` | 2 |
| 3 | 0 | 1 | 0 | `BT-02` | Lớn hơn `AA-00`, gán `hi = mid = 0` | 1 |
| 4 | 0 | 0 | 0 | `BT-02` | Vẫn gán `hi = mid = 0` | 1 |

Hàm **không dừng**. Dòng lỗi thứ hai là:

```python
hi = mid
```

Khi `routes[mid] > route`, phải loại bỏ cả `mid` và các phần tử phía sau bằng `hi = mid - 1`. Với đoạn chỉ còn một phần tử, `mid == hi`; nếu không trừ 1 thì `hi` không thay đổi.

## 4. Vì sao ba lần tra đầu không bị treo?

- `Q1-07`: nằm ngay tại `mid = 2`, nên hàm trả về ngay ở vòng đầu, chưa chạy nhánh cập nhật biên.
- `BT-02`: sau hai lần đi sang trái, hàm gặp đúng phần tử ở vị trí 0 và trả về. Lỗi `hi = mid` chưa làm vòng lặp lặp vô hạn trong trường hợp này.
- `Q1-01`: sau một lần đi sang trái, hàm gặp đúng phần tử ở vị trí 1 và trả về.

Ba trường hợp trên đều tìm thấy kết quả trước khi lỗi cập nhật biên tạo ra trạng thái lặp. Vì vậy chỉ kiểm thử một mã nằm giữa danh sách là chưa đủ.

## 5. Vì sao sau khi sửa hàm luôn dừng?

Sau khi so sánh, `routes[mid]` đã được xác định không phải mã cần tìm:

- Nếu `routes[mid] < route`, cập nhật `lo = mid + 1`, loại bỏ `mid` và nửa bên trái.
- Nếu `routes[mid] > route`, cập nhật `hi = mid - 1`, loại bỏ `mid` và nửa bên phải.

Trong cả hai trường hợp, ít nhất một phần tử bị loại khỏi đoạn đang xét. Do đó độ dài `hi - lo + 1` giảm ít nhất 1 sau mỗi vòng chưa tìm thấy. Độ dài là số nguyên không âm khi vòng lặp tiếp tục (`lo <= hi`), nên sau hữu hạn vòng nó sẽ bằng 0, tức `lo > hi`; hàm trả về `None`. Nếu tìm thấy mã thì hàm trả về sớm.

## 6. Số vòng nhiều nhất với 500 tuyến

Số vòng nhiều nhất là **9 vòng**. Mỗi vòng tìm kiếm nhị phân loại bỏ xấp xỉ một nửa số phần tử còn lại. Với 500 phần tử, `floor(log2(500)) + 1 = 8 + 1 = 9` vòng trong trường hợp xấu nhất.

## 7. Độ phức tạp

- **Thời gian:** `O(log n)` vì mỗi vòng thu hẹp phạm vi tìm kiếm còn tối đa khoảng một nửa.
- **Bộ nhớ phụ:** `O(1)` vì chỉ dùng các biến `lo`, `hi`, `mid`, không tạo thêm list hay cấu trúc dữ liệu phụ.

## 8. Bộ dữ liệu thử và kết quả chạy thực tế

Các trường hợp dưới đây được chạy bằng hàm đã sửa trong `gom_tuyen.py`.

| Trường hợp | Dữ liệu và mã cần tìm | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|
| List rỗng | `[]`, tìm `Q1-01` | `None` | `None` |
| Một tuyến, mã nhỏ hơn | `["Q1-01"]`, tìm `AA-00` | `None` | `None` |
| Một tuyến, mã lớn hơn | `["Q1-01"]`, tìm `ZZ-99` | `None` | `None` |
| Hai tuyến, tìm từng tuyến | `["Q1-01", "Q1-07"]`, tìm lần lượt `Q1-01`, `Q1-07` | `0`, `1` | `0`, `1` |
| Tuyến đầu | Danh sách 6 tuyến của đề, tìm `BT-02` | `0` | `0` |
| Tuyến cuối | Danh sách 6 tuyến của đề, tìm `TD-11` | `5` | `5` |
| Mã không có | Danh sách 6 tuyến của đề, tìm `Q2-04` | `None` | `None` |
| Nhỏ hơn mọi mã | Danh sách 6 tuyến của đề, tìm `AA-00` | `None` | `None` |

Lệnh kiểm tra:

```bash
python gom_tuyen.py
pytest -q
```

Kết quả chạy:

```text
Tuyến Q1-07 -> 2
Tuyến BT-02 -> 0
Tuyến Q1-01 -> 1
Tuyến TD-11 -> 5
Tuyến Q2-04 -> None
Tuyến AA-00 -> None
....                                                                     [100%]
4 passed in 0.08s
```
