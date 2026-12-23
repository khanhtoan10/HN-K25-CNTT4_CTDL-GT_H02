# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Vòng lặp `for` duyệt qua tối đa `n` phần tử của `ds_khach_tiem` trong trường hợp xấu nhất. |
| loc_trung | O(n^2) | Vòng lặp `for` chạy `n` lần, mỗi lần dùng `not in ket_qua` kiểm tra tuyến tính tối đa `n` phần tử. |
| goi_het | O(n^2) | Vòng lặp `while` chạy `n` lần, mỗi lần gọi `ds_cho.pop(0)` tốn O(n) để dời các phần tử còn lại. |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("VXXV")
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Hàm chỉ kiểm tra trường hợp cơ sở `len(ma) == 1`. Với chuỗi đối xứng có độ dài chẵn (hoặc chuỗi rỗng `""`), sau khi cắt hai đầu `ma[1:-1]` sẽ thu được chuỗi rỗng `""` có độ dài 0, không thoả `len(ma) == 1`, nên hàm tiếp tục truy cập `ma[0]` và gây lỗi `IndexError`.
