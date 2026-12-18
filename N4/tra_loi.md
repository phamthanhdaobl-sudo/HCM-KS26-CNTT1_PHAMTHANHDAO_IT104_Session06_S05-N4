# S05-N4 – Phông chữ cho hai trang của tiệm may áo dài

- **Họ và tên:** Phạm Thành Đạo
- **Lớp:** HCM-KS26-CNTT1
- **MSSV:** N26DTCN007

## 1. Kiểm tra Network – Font

Cả `index.html` và `dat-lich.html` đều nhúng cùng hai họ phông và cùng các độ đậm. Khi kiểm tra, mở DevTools → Network, bật **Disable cache**, lọc **Font**, tải lại từng trang và ghi lại các tệp thực tế được tải.

| Trang | Số tệp phông thực tế | Tên tệp |
|---|---:|---|
| `index.html` | **Chưa đo trong trình duyệt** | Cần ghi tên các tệp `.woff2` xuất hiện trong Network |
| `dat-lich.html` | **Chưa đo trong trình duyệt** | Cần ghi tên các tệp `.woff2` xuất hiện trong Network |

> Không thể suy ra chính xác số tệp và tên tệp chỉ từ số độ đậm đã nhúng. Google Fonts có thể chia phông thành các tập con ký tự và thay đổi URL/tệp theo thời điểm. Vì vậy, không điền số liệu ước đoán thay cho kết quả Network thực tế.

## 2. Rendered Fonts

| Phần tử | Phông mong đợi / cần ghi nhận |
|---|---|
| `h1` trong `index.html` | Literata |
| `h1` trong `dat-lich.html` | Literata |
| Liên kết “Đặt lịch đo” | Lexend |
| Ô tiêu đề bảng “Kiểu áo” (`th`) | Lexend |
| Nhãn “Họ tên” (`label`) | Lexend |
| Ô nhập “Họ tên” (`input`) | Phông mặc định do trình duyệt áp dụng cho điều khiển biểu mẫu; cần xác nhận trong Rendered Fonts |

**Vì sao ô nhập “Họ tên” khác nhãn?**  
Nhãn `label` là nội dung văn bản thông thường nên kế thừa `font-family` từ `body` (Lexend). Ngược lại, `input` là điều khiển biểu mẫu; trình duyệt có kiểu chữ mặc định riêng và không tự kế thừa phông của `body` trong trường hợp này. Đề không yêu cầu đổi phông cho ô nhập.

## 3. Cấu hình phông đã thực hiện

- `body`: `'Lexend', Arial, sans-serif`; độ đậm mặc định được đặt là `400`.
- `h1`, `h2`, `.site-name`: `'Literata', Georgia, serif`; độ đậm `700`.
- `nav a`, `.price`, `th`, `label`: độ đậm `500`.
- Hai trang đều có hai dòng `preconnect`, sau đó nhúng Lexend 400/500 và Literata 700, trước liên kết tới `css/style.css`.

## 4. Kết quả tự kiểm mã

Chạy `python3 kiem_tra.py` trong thư mục `N4`:

**39/39 mục đạt.**

Việc tự kiểm bằng script chỉ xác nhận cấu trúc và mã nguồn. Cần hoàn tất kiểm tra Network, Rendered Fonts, W3C và giao diện ở 390 px trên trình duyệt thực tế.
