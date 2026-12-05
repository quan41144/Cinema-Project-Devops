## 1. Hiện tượng
- Khách hàng (customerId=1) đặt vé ghế (F9) cho suất chiếu (showtimeId=7), orderId=3 với tổng tiền 95.000đ
- API đặt vé thành công với HTTP 200 OK, nhưng trạng đơn hàng chuyển thành **CANCELLED**, với lý do hiển thị: *"Suất chiếu đã khoá trước giờ chiếu"*
- Số dư của khách hàng ban đầu là 120.000đ, sau khi thanh toán thì bị từ 95.000đ, còn lại là 25.000đ.
- Sau đó, tự động hoàn lại đủ 95.000đ và số dư quay trở lại là 120.000đ, ghế (F9) được quay về trạng thái AVAILABLE

## 2. Mã truy vết
- **trace.id:** ef0a87fb63654d2ea825385067730c5e

## 3. Dòng thời gian
Tổng thời gian xử lý xuyên suốt 4 microservice từ lúc khởi tạo đơn đến khi hoàn tất giao dịch bù (Saga rollback) là **`2.713 ms`** (`2,713 giây`):

| Mốc thời gian (Giờ VN +07 / UTC) | Mốc tích luỹ | Khoảng cách bước | Service | Mức log | Sự kiện nghiệp vụ & ngoại lệ |
|---|---:|---:|---|---|---|
| `21:46:16.919` (`14:46:16.919Z`) | `0 ms` | — | `order-service` | `INFO` | `[Order] Tạo đơn orderId=3 thành công, customerId=1, showtimeId=7, seats=[F9]` |
| `21:46:17.766` (`14:46:17.766Z`) | `+847 ms` | `+847 ms` | `cinema-service` | `INFO` | `[Cinema] Giữ 1 ghế [F9] cho orderId=3 suất chiếu 7` |
| `21:46:18.217` (`14:46:18.217Z`) | `+1.298 ms` | `+451 ms` | `order-service` | `INFO` | `[Order] Đã giữ 1 ghế thành công, tổng tiền=95000.00 cho orderId=3` |
| `21:46:18.558` (`14:46:18.558Z`) | `+1.639 ms` | `+341 ms` | `customer-service` | `INFO` | `[Customer] Thanh toán thành công cho customerId=1, orderId=3, amount=95000.00, balanceAfter=25000.00` |
| `21:46:18.726` (`14:46:18.726Z`) | `+1.807 ms` | `+168 ms` | `order-service` | `INFO` | `[Order] Thanh toán thành công cho orderId=3, số dư còn lại=25000.00` |
| `21:46:19.000` (`14:46:19.000Z`) | `+2.081 ms` | `+274 ms` | **`ticket-service`** | **`WARN`** | **`[Ticket] Từ chối xuất vé cho orderId=3, showtimeId=7, customerId=1: Suất chiếu đã khoá trước giờ chiếu`**|
| `21:46:19.151` (`14:46:19.151Z`) | `+2.232 ms` | **`+151 ms`** | **`order-service`** | **`WARN`** | **`[Order] Xuất vé cho orderId=3 bị từ chối, Đang tiền hành hoàn tiền`** — kèm `error.type: feign.FeignException$Conflict` *(Hậu quả kéo theo)* |
| `21:46:19.291` (`14:46:19.291Z`) | `+2.372 ms` | `+140 ms` | `customer-service` | `INFO` | `[Customer] Hoàn tiền thành công customerId=1, orderId=3, amount=95000.00, balanceAfter=120000.00` |
| `21:46:19.362` (`14:46:19.362Z`) | `+2.443 ms` | `+71 ms` | `cinema-service` | `WARN` | `[Cinema] Đã trả 1 ghế về AVAILABLE cho orderId=3` |
| `21:46:19.536` (`14:46:19.536Z`) | `+2.617 ms` | `+174 ms` | `ticket-service` | `INFO` | `[Ticket] Da luu thong bao BOOKING_CANCELLED cho customerId=1, orderId=3` |
| `21:46:19.632` (`14:46:19.632Z`) | `+2.713 ms` | `+96 ms` | `order-service` | `INFO` | `[Order] Đã hủy đơn orderId=3 thành công, reason=Suất chiếu đã khoá trước giờ chiếu` |

## 4. Nguyên nhân gốc
- **Service gây ra:** **`ticket-service`** (không phải `order-service`).
- **Dòng log đầu tiên bất thường:** `21:46:19.000` (`14:46:19.000Z`, mốc `+2.081 ms`), mức `WARN` (không phát sinh ngoại lệ `error.type`):
  > `[Ticket] Từ chối xuất vé cho orderId=3, showtimeId=7, customerId=1: Suất chiếu đã khoá trước giờ chiếu`
- **Lý do:** Trạng thái khoá xuất vé (`locked = true`) đang được bật cho suất chiếu `showtimeId=7` tại `ticket-service`. Khi `order-service` gọi sang ở bước xuất vé, `ticket-service` kiểm tra quy tắc nghiệp vụ thấy suất chiếu đã bị khoá nên chủ động từ chối bằng phản hồi HTTP `409 Conflict`.

## 5. Hậu quả kéo theo
- **Khoảng cách thời gian từ nguyên nhân gốc đến dòng lỗi gây chú ý nhất:** **`151 ms`** (từ `21:46:19.000` tại `ticket-service` đến `21:46:19.151` tại `order-service`).
- **Quan hệ nhân quả & chuỗi giao dịch bù (Saga Rollback):**
    1. Nhận phản hồi `409 Conflict` từ `ticket-service`, OpenFeign client tại `order-service` ném ngoại lệ `feign.FeignException$Conflict` lúc `21:46:19.151` (`+151 ms` sau nguyên nhân gốc) và kích hoạt luồng giao dịch bù.
    2. Sau `+140 ms` (`21:46:19.291`), `order-service` gọi `customer-service` hoàn trả đủ `95.000đ` vào ví của `customerId=1` (`balanceAfter=120000.00`).
    3. Sau `+71 ms` (`21:46:19.362`), `order-service` gọi `cinema-service` giải phóng `1` ghế (`F9`) về trạng thái `AVAILABLE`.
    4. Sau `+174 ms` (`21:46:19.536`), `ticket-service` ghi nhận thông báo `BOOKING_CANCELLED` cho khán giả.
    5. Sau `+96 ms` (`21:46:19.632`), `order-service` cập nhật trạng thái đơn `orderId=3` thành `CANCELLED` và trả kết quả nhất quán về cho người dùng.

## 6. Kết luận
- **Phân loại sự cố:** **Sự cố nghiệp vụ có kiểm soát** (Business Rule Rejection — HTTP `4xx`), **không phải hỏng hóc hạ tầng** hay lỗi hệ thống (`5xx`).
- Toàn bộ hạ tầng mạng nội bộ, cơ sở dữ liệu PostgreSQL, cơ chế truyền `trace.id` xuyên service và luồng giao dịch bù hoàn tiền/trả ghế hoạt động chính xác, bảo toàn toàn vẹn dữ liệu cho hệ thống.