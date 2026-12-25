# Phân tích và thiết kế: danh sách chờ nâng hạng Vietnam Airlines

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách ưu tiên | Không có | In danh sách theo thứ tự ưu tiên bằng `show_rows` | Không sửa danh sách gốc; rỗng thì không in dòng nào |
| 2. Thêm hành khách chờ | `code`, `name`, `tier_text`, `points_text`, `time_text` (`str`) | `Đã thêm <MÃ>` | Theo đúng thứ tự: `Lỗi: Mã hành khách phải có dạng VN và 4 chữ số` → `Lỗi: Hành khách đã trong danh sách chờ: <MÃ>` → `Lỗi: Tên hành khách không được để trống` → `Lỗi: Hạng thẻ phải là một trong: Bạch kim, Vàng, Titan, Bạc, Thường` → `Lỗi: Điểm tích lũy phải là số nguyên từ 0 đến 10000000` → `Lỗi: Giờ check-in phải có dạng HH:MM` |
| 3. Cấp ghế Thương gia | `seats_text: str` | `Được nâng hạng:` + danh sách `k` người + `Còn <n> hành khách chờ` | `Lỗi: Danh sách chờ đang trống`; `Lỗi: Số ghế phải từ 1 đến <n>` |
| 4. Thoát | Không có | `Tạm biệt!` | Thoát vòng lặp menu bình thường |

## 2. Luồng chương trình

1. Khởi tạo `waitlist = make_waitlist()`.
2. Lặp vô hạn:
   - In menu 1–4 (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Bọc xử lý trong `try ... except ValueError`:
     - `1`: gọi `show_rows(priority_list(waitlist))`.
     - `2`: nhập lần lượt 5 trường, gọi `add_passenger`, in `Đã thêm <MÃ>`.
     - `3`: nhập số ghế, gọi `upgrade`, in danh sách được cấp và số hành khách còn lại.
     - `4`: in `Tạm biệt!` và `return`.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.
   - Khi bắt `ValueError`, in `Lỗi: <thông báo>` và quay lại menu.

## 3. Khóa tuple, chạy tay

- **Khóa tuple của `priority_list`**:
  ```python
  key=lambda r: (TIER_RANK[r[2]], -r[3], r[4], r[0])
  ```
- **Cách Python so từng phần**: So lần lượt từ trái sang phải:
  1. `TIER_RANK[r[2]]` (tăng dần: `Bạch kim=0` nhỏ nhất nên đứng trước).
  2. `-r[3]` (đổi dấu điểm nên điểm cao có giá trị âm nhỏ hơn và đứng trước).
  3. `r[4]` (giờ check-in `"HH:MM"` tăng dần: sớm hơn đứng trước).
  4. `r[0]` (mã hành khách tăng dần).
- **Chạy tay trên 7 hành khách mẫu**:

| Mã | Hạng (Rank) | Điểm (`-điểm`) | Giờ | Khóa tuple | Thứ tự kết quả |
|---|---|---:|---|---|---:|
| `VN1003` | Bạch kim (`0`) | `150000` (`-150000`) | `"07:20"` | `(0, -150000, "07:20", "VN1003")` | **1** |
| `VN1007` | Vàng (`1`) | `120000` (`-120000`) | `"07:05"` | `(1, -120000, "07:05", "VN1007")` | **2** |
| `VN1004` | Vàng (`1`) | `88000` (`-88000`) | `"06:30"` | `(1, -88000, "06:30", "VN1004")` | **3** |
| `VN1002` | Vàng (`1`) | `88000` (`-88000`) | `"06:55"` | `(1, -88000, "06:55", "VN1002")` | **4** |
| `VN1005` | Titan (`2`) | `61000` (`-61000`) | `"06:10"` | `(2, -61000, "06:10", "VN1005")` | **5** |
| `VN1001` | Bạc (`3`) | `52000` (`-52000`) | `"06:40"` | `(3, -52000, "06:40", "VN1001")` | **6** |
| `VN1006` | Thường (`4`) | `0` (`0`) | `"06:05"` | `(4, 0, "06:05", "VN1006")` | **7** |

## 4. Hai cách làm sai và kết quả sai

1. **So tên hạng thẻ như chuỗi**: Theo bảng chữ cái tiếng Việt/Unicode: `"Bạc" < "Bạch kim" < "Thường" < "Titan" < "Vàng"`. Kết quả bị đảo ngược: `VN1001 (Bạc)` đứng đầu, `VN1006 (Thường)` đứng trên cả `Titan` và `Vàng`, còn các khách hạng `Vàng` bị đẩy xuống cuối.
2. **Dùng khóa `(hạng, điểm, giờ)` kèm `reverse=True`**: Ngoài việc sai thứ tự chữ cái hạng thẻ, `reverse=True` đảo chiều tất cả tiêu chí, khiến giờ check-in muộn hơn đứng trước giờ sớm hơn (`VN1002` lúc `06:55` bị xếp trước `VN1004` lúc `06:30`).

## 5. Big-O

- `priority_list(waitlist)`: Thời gian $O(n \log n)$ (do `sorted()`), bộ nhớ phụ $O(n)$ cho list kết quả mới.
- `upgrade(waitlist, seats_text)`: Thời gian $O(n \log n)$ (gọi `priority_list` mất $O(n \log n)$, tạo tập mã `selected_codes` mất $O(k)$, lọc giữ thứ tự đăng ký của phần còn lại mất $O(n)$), bộ nhớ phụ $O(n)$.
- **Vì sao tra `TIER_RANK` là $O(1)$**: `TIER_RANK` là `dict` (bảng băm) ánh xạ trực tiếp tên hạng thẻ sang số thứ tự, nên phép tra cứu `TIER_RANK[r[2]]` tính băm và truy cập trực tiếp trong thời gian trung bình $O(1)$.
