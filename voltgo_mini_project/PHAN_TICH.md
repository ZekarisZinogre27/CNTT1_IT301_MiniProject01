# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT VOLTGO STATION

- Họ tên: Trần Bảo Hưng
- Lớp: CNTT1
- Link repository: https://github.com/ZekarisZinogre27/CNTT1_IT301_MiniProject01
- Máy đo (CPU, hệ điều hành) và phiên bản Python: Intel Core i5-2450M, Windows 11, Python 3.14

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc | Big-O | Lý do chọn | Phương án loại |
|---|---|---|---|---|
| Hàng xe chờ (FR-01, 05) | 2 `LinkedQueue`: ưu tiên (pin < 20%), thường | `enqueue`/`dequeue` O(1); kiểm tra trùng O(n) | FIFO trong từng nhóm; có `head`, `tail` | `list.pop(0)`: O(n). Một hàng sắp theo pin: chèn O(n), xe pin cao có thể không tới lượt. `dict`/`set`: cấm (C-03) |
| Gọi xe luân phiên (FR-06) | 2 hàng trên + biến đếm `_lien_tiep` | `goi_xe` O(1) | Sau 3 xe ưu tiên, nhường 1 xe thường (nếu có) | Ưu tiên tuyệt đối: xe thường bị bỏ quên. Xen kẽ 1–1: xe pin yếu chờ lâu |
| Xe rời hàng (FR-07) | `LinkedQueue.roi_hang` (liên kết đơn), tìm hàng ưu tiên trước | O(n) | Giữ node trước để gỡ O(1); cập nhật `head`/`tail` khi cần | Liên kết đôi: tốn con trỏ cho thao tác hiếm. `list.remove`: O(n), phải dời phần tử |
| Lịch sạc, Hoàn tác/Làm lại (FR-03) | `list` `ds_lich` + 2 `LinkedStack` (`_lich_su`, `_lam_lai`) | `push`/`pop` O(1); huỷ và hoàn tác huỷ O(n) | LIFO; chỉ lưu loại thao tác, biển số, vị trí | Sao chép cả `ds_lich`: tốn O(n) mỗi lần. Hàng đợi: hoàn tác sai thứ tự |
| 5 xe vừa gọi (FR-06) | `deque(maxlen=5)` | `append` O(1) | Tự bỏ xe cũ nhất | `list` + `pop(0)`/`[-5:]`: phải dời hoặc sao chép. `LinkedQueue`: phải tự giới hạn |
| Tính tiền theo bậc (FR-08) | Đệ quy trên `[(kWh, đơn giá), ..., (None, đơn giá)]` | O(b), b = số bậc | Tính bậc đầu, đệ quy phần còn lại; đúng với mọi bảng giá | Vòng lặp, `sum`, `map`, `reduce`: bị cấm. Công thức cứng 3 bậc: sai khi đổi giá |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
|---|---|---|
| LinkedQueue.enqueue | O(1) | Có `tail` nên nối node mới sau `tail`, không duyệt |
| LinkedQueue.dequeue | O(1) | Chỉ dời `head` sang node kế tiếp (và đặt `tail = None` khi lấy node cuối) |
| LinkedQueue.roi_hang | O(n) | Phải duyệt từ `head` tìm node đầu tiên có giá trị; xấu nhất là node cuối hoặc không có |
| LichSac.huy_lich | O(n) | Tìm biển số trong `ds_lich` và dồn các phần tử phía sau |
| LichSac.hoan_tac (thao tác huỷ) | O(n) | Phải chèn lại biển số vào đúng `vi_tri`, dời các phần tử phía sau; riêng `pop` ngăn xếp là O(1) |
| TramSac.xe_den | O(n) | Kiểm tra xe đã có ở hai hàng bằng cách duyệt (`to_list`); phần `enqueue` chỉ O(1) |
| TramSac.goi_xe | O(1) | Chỉ so sánh bộ đếm và gọi một `dequeue`, không duyệt hàng |

## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

| n gấp đôi | list.pop(0) | LinkedQueue | deque |
|---|---|---|---|
| 20.000 → 40.000 | x4,2 | x2,4 | x2,3 |
| 40.000 → 80.000 | x4,0 | x1,9 | x1,9 |

Nhận xét: khi n gấp đôi, thời gian của `list.pop(0)` tăng khoảng 4 lần vì mỗi lần lấy phải dời n − 1 phần tử sang trái, nên lấy hết n phần tử là O(n²). `LinkedQueue.dequeue` và `deque.popleft` chỉ tăng khoảng 2 lần vì mỗi lần lấy là O(1) (chỉ dời `head`), lấy hết n phần tử là O(n). Ở n = 80.000, `LinkedQueue` nhanh hơn `pop(0)` khoảng 66 lần và khoảng cách còn tăng khi n lớn. `deque` nhanh hơn `LinkedQueue` khoảng 4 lần vì được cài bằng C, trong khi `LinkedQueue` là mã Python tự cài. Kết luận: VoltGo nên dùng cấu trúc có lấy đầu O(1) (`LinkedQueue` tự cài vì đề yêu cầu thư viện tự cài, hoặc `deque` trong sản phẩm thật), không dùng `list.pop(0)`.

## 4. Phân tích mã do AI sinh (ai_thong_ke.py)

| Hàm | Đúng/Sai với yêu cầu | Big-O | Giải thích |
|---|---|---|---|
| ai_tong_kwh | Đúng | O(n) | Cộng `kwh` của mọi phiên bằng một vòng duyệt; danh sách rỗng trả 0. Không sửa đầu vào |
| ai_bo_phien_xong | Sai | O(n²) | (1) Vừa duyệt vừa `remove` nên các phần tử dồn lên và vòng lặp nhảy qua phần tử liền sau: `[A xong, B xong, C dang_sac, D xong, E cho]` trả về `B, C, E` (B vẫn là phiên "xong" mà còn sót). (2) Sửa trực tiếp `ds_phien` và trả về chính nó, trái yêu cầu "không làm thay đổi ds_phien". (3) Mỗi `remove` tìm lại từ đầu và dồn phần sau nên O(n) mỗi lần |
| ai_dem_luot | Đúng kết quả, chậm | O(n·k) với k là số biển số khác nhau, xấu nhất O(n²) | Mỗi biển số lại dựng list biển số đã gặp (O(k)) rồi `count` toàn bộ danh sách (O(n)) cho biển số mới. Kết quả đúng thứ tự xuất hiện đầu tiên, danh sách rỗng trả `[]`; không dùng `dict` nên phù hợp C-03, nhưng sẽ chậm khi dữ liệu lớn |
