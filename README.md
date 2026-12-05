# Hệ thống đặt vé xem phim

Dự án hệ thống đặt vé xem phim chạy theo kiến trúc microservices (Java 17, Spring Boot 3, PostgreSQL). Hệ thống được đóng gói bằng Docker, chạy CI trên GitHub Actions, triển khai thực tế lên AWS EC2 qua Nginx (HTTPS) và có kèm cụm giám sát Prometheus/Grafana cùng hệ thống gom log EFK.

## 1. Địa chỉ truy cập (Production)

- **Trang đặt vé & API:** https://cinema-project-quan-devops.duckdns.org
- **Dashboard Grafana:** https://cinema-project-quan-devops.duckdns.org/grafana/
- **Prometheus & Kibana:** Đều khóa ở cổng nội bộ `127.0.0.1` trên EC2 (`:9090` và `:5601`), chỉ truy cập khi mở SSH tunnel từ máy cá nhân.

## 2. Kiến trúc hệ thống

![So-do-kien-truc](docs/kien-truc.png)

Hệ thống gồm 5 service chính nằm trong mạng nội bộ (`cinema-net`), đứng sau Nginx Reverse Proxy:

1. **api-gateway (`:8080`):** Điểm vào duy nhất, làm nhiệm vụ định tuyến, kiểm tra JWT, phân quyền (`ADMIN`/`CUSTOMER`) và gắn `trace.id` cho mỗi request.
2. **cinema-service (`:8081`):** Quản lý phim, phòng chiếu, sơ đồ ghế, giá vé và xử lý giữ/nhả ghế.
3. **customer-service (`:8082`):** Quản lý tài khoản, đăng nhập/cấp token và ví tiền (trừ tiền, hoàn tiền).
4. **order-service (`:8083`):** Điều phối quy trình đặt vé (tạo đơn -> giữ ghế -> trừ ví -> xuất vé). Nếu bước xuất vé bị từ chối thì tự động hoàn tiền và trả ghế.
5. **ticket-service (`:8084`):** Xuất mã vé, lưu thông báo và quản lý khóa xuất vé theo suất chiếu.

Cả 4 service nghiệp vụ dùng chung một container PostgreSQL (`cinema-db`), nhưng mỗi service có một database và một user riêng biệt để không đọc/ghi chéo dữ liệu của nhau.

- **Giám sát:** Prometheus kéo metrics từ `/actuator/prometheus` của 4 service và từ Node Exporter trên máy host, rồi đẩy lên Grafana.
- **Tập trung log:** Các service in log JSON ra `stdout`, Docker daemon trên máy host thu lại qua driver `fluentd` rồi gửi vào `127.0.0.1:24224` -> Elasticsearch -> Kibana.

## 3. Cách dựng hệ thống trên máy cá nhân

**Yêu cầu:** Máy đã cài sẵn Docker và Docker Compose, cổng `8080` đang trống.

Clone code về và chạy một lệnh duy nhất từ thư mục gốc:

```bash
git clone https://github.com/quan41144/Cinema-Project.git
cd Cinema-Project
docker compose -f deploy/docker-compose.yml up -d --build
```

Lệnh này sẽ tự khởi tạo PostgreSQL kèm 4 database (nhờ `deploy/init-db.sql`), build 5 service và nối vào mạng `cinema-net`. Các biến môi trường chạy local đã có sẵn giá trị mặc định trong file compose nên không cần tạo thêm `.env`.

Nạp nhanh dữ liệu:

```bash
docker exec -i cinemabox-db psql -U postgres < deploy/seed-data.sql
```

Kiểm tra các container đã lên đủ chưa:

```bash
docker compose -f deploy/docker-compose.yml ps
curl -s http://localhost:8080/actuator/health
```

Khi tắt máy hoặc muốn dừng hệ thống mà không mất dữ liệu:

```bash
docker compose -f deploy/docker-compose.yml down
```

## 4. Danh sách biến môi trường

Khi chạy trên server Production, các biến dưới đây được khai báo trong tệp `deploy/.env` (không đẩy lên Git):

| Biến môi trường | Ý nghĩa | Mặc định (Local)               | Ghi chú (Production) |
|---|---|--------------------------------|---|
| `GHCR_OWNER` | Tài khoản GitHub chứa Docker image | `quan41144`                    | `quan41144` |
| `IMAGE_TAG` | Tag phiên bản image (7 ký tự đầu commit SHA) | —                              | Lấy theo lần build mới nhất từ CI |
| `DOMAIN_NAME` | Tên miền cấu hình CORS ở Gateway | `localhost`                    | `cinema-project-quan-devops.duckdns.org` |
| `JVM_MEM_OPTS` | Giới hạn RAM cho từng container Java | `-Xms128m -Xmx256m`            | `-Xms128m -Xmx256m` |
| `POSTGRES_USER` | User quản trị PostgreSQL | `postgres`                     | `postgres` |
| `POSTGRES_PASSWORD` | Mật khẩu quản trị PostgreSQL | `******`                       | Tự sinh chuỗi ngẫu nhiên |
| `SHOWTIME_DB_NAME` | Tên DB của `cinema-service` | `cinemabox_showtime_db`        | `cinemabox_showtime_db` |
| `SHOWTIME_DB_USER` | User DB của `cinema-service` | `showtime_user`                | `showtime_user` |
| `SHOWTIME_DB_PASSWORD` | Mật khẩu DB của `cinema-service` | `showtime_pass`                | Khớp với `deploy/init-db.sql` |
| `AUDIENCE_DB_NAME` | Tên DB của `customer-service` | `cinemabox_audience_db`        | `cinemabox_audience_db` |
| `AUDIENCE_DB_USER` | User DB của `customer-service` | `audience_user`                | `audience_user` |
| `AUDIENCE_DB_PASSWORD` | Mật khẩu DB của `customer-service` | `audience_pass`                | Khớp với `deploy/init-db.sql` |
| `BOOKING_DB_NAME` | Tên DB của `order-service` | `cinemabox_booking_db`         | `cinemabox_booking_db` |
| `BOOKING_DB_USER` | User DB của `order-service` | `booking_user`                 | `booking_user` |
| `BOOKING_DB_PASSWORD` | Mật khẩu DB của `order-service` | `booking_pass`                 | Khớp với `deploy/init-db.sql` |
| `TICKET_DB_NAME` | Tên DB của `ticket-service` | `cinemabox_ticket_db`          | `cinemabox_ticket_db` |
| `TICKET_DB_USER` | User DB của `ticket-service` | `ticket_user`                  | `ticket_user` |
| `TICKET_DB_PASSWORD` | Mật khẩu DB của `ticket-service` | `ticket_pass`                  | Khớp với `deploy/init-db.sql` |
| `JWT_SECRET_KEY` | Khóa bí mật ký token JWT (ít nhất 32 bytes) | `cinemabox-dev-secret-key-...` | Chuỗi hex ngẫu nhiên 64 ký tự |
| `JWT_EXPIRED_ACCESS` | Thời gian sống của Access Token (ms) | `86400000` (24h)               | `900000` (15 phút) |
| `JWT_EXPIRED_REFRESH` | Thời gian sống của Refresh Token (ms) | `604800000` (7 ngày)           | `604800000` (7 ngày) |
| `GF_ADMIN_PASSWORD` | Mật khẩu tài khoản `admin` của Grafana | `CinemaBox@2026`               | Đặt mật khẩu riêng trên EC2 |

## 5. Tài liệu đi kèm

- Sơ đồ kiến trúc: [`docs/kien-truc.png`](docs/kien-truc.png)
- Báo cáo điều tra sự cố: [`docs/bao-cao-su-co.md`](docs/bao-cao-su-co.md)
- Ảnh chụp kiểm chứng (Prometheus, Grafana, Kibana): [`docs/anh-chup/`](docs/anh-chup/)