# Hệ thống quản lý bảo trì/bảo hành thiết bị

Bài tập lớn môn **Phát triển phần mềm hướng dịch vụ**

| | |
|---|---|
| Sinh viên | Nguyễn Đại An |
| Mã SV | 10124002 |
| Lớp | 12524W.1 |
| Giảng viên | Nguyễn Hữu Đông |
| Trường | Đại học Công nghệ Kỹ thuật Hưng Yên |

## 1. Giới thiệu

Hệ thống quản lý thiết bị theo số serial, kiểm tra và quản lý bảo hành, tiếp nhận yêu cầu sửa chữa, phân công kỹ thuật viên, lập kế hoạch bảo trì định kỳ, quản lý linh kiện, báo giá và hóa đơn ngoài bảo hành. Hệ thống xây dựng theo kiến trúc hướng dịch vụ: mỗi dịch vụ là một ASP.NET Core Web API riêng, có cơ sở dữ liệu riêng, client chỉ gọi qua API Gateway.

### Tác nhân

- **Quản trị viên:** quản lý tài khoản, vai trò, danh mục.
- **Quản lý:** tiếp nhận và phân công yêu cầu, xem báo cáo.
- **Kỹ thuật viên:** xử lý phiếu sửa chữa, lệnh bảo trì, xuất linh kiện.
- **Khách hàng:** tra cứu bảo hành, gửi yêu cầu sửa chữa, theo dõi trạng thái.

## 2. Kiến trúc

```
Client (Web)
     │
     ▼
API Gateway (:5000)  ── kiểm tra JWT, định tuyến
     │
     ├── Identity.API      (:5001)
     ├── Device.API        (:5002)
     ├── Warranty.API      (:5003)
     ├── Ticket.API        (:5004)
     ├── Maintenance.API   (:5005)
     ├── Inventory.API     (:5006)
     ├── Billing.API       (:5007)
     └── Notification.API  (:5008)
              │
       RabbitMQ (sự kiện: TicketCreated, TicketAssigned,
                 TicketCompleted, WarrantyExpiring, WorkOrderDue)
```

| Dịch vụ | Trách nhiệm | Port |
|---|---|---|
| API Gateway | Cổng vào duy nhất, định tuyến, kiểm tra JWT | 5000 |
| Identity | Đăng ký, đăng nhập, JWT, phân quyền | 5001 |
| Device | Thiết bị theo serial, khách hàng sở hữu | 5002 |
| Warranty | Chính sách, phiếu bảo hành, kiểm tra còn hạn | 5003 |
| Ticket | Yêu cầu sửa chữa, phân công, vòng đời trạng thái | 5004 |
| Maintenance | Kế hoạch bảo trì định kỳ, lệnh bảo trì | 5005 |
| Inventory | Linh kiện, tồn kho, xuất cho phiếu | 5006 |
| Billing | Báo giá, hóa đơn, thanh toán | 5007 |
| Notification | Gửi thông báo theo sự kiện, báo cáo | 5008 |

## 3. Công nghệ

- ASP.NET Core 8 Web API, Entity Framework Core
- SQL Server (mỗi dịch vụ một database)
- Ocelot/YARP cho API Gateway
- JWT Bearer, phân quyền theo vai trò
- RabbitMQ + MassTransit
- Hangfire/BackgroundService cho việc định kỳ
- Swagger/OpenAPI, Postman, xUnit
- Docker Compose

## 4. Cấu trúc thư mục

```
src/
  Gateway/ApiGateway/
  Services/        (8 dịch vụ *.API)
  BuildingBlocks/
    Common/        (response model, xử lý lỗi, phân trang)
    EventBus/      (định nghĩa sự kiện dùng chung)
  Web/             (giao diện tối giản)
tests/             (Ticket.Tests, Warranty.Tests)
docs/
  master-plan/     (file Excel Master Plan)
  diagrams/        (use case, ERD, kiến trúc)
  openapi/
  postman/
docker-compose.yml
```

## 5. Cách chạy

Yêu cầu: .NET 8 SDK, Docker Desktop.

```bash
docker compose up -d
```

- Gateway: http://localhost:5000
- Swagger từng dịch vụ: http://localhost:500x/swagger

_(Sẽ cập nhật khi các dịch vụ được thêm vào docker-compose.)_

## 6. Tài khoản demo

| Vai trò | Tài khoản | Mật khẩu |
|---|---|---|
| Quản trị viên | _cập nhật sau_ | |
| Quản lý | _cập nhật sau_ | |
| Kỹ thuật viên | _cập nhật sau_ | |
| Khách hàng | _cập nhật sau_ | |

## 7. API chính

| Dịch vụ | Endpoint |
|---|---|
| Identity | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh` |
| Device | `GET /api/devices`, `GET /api/devices/serial/{serial}`, `POST /api/devices`, `PUT /api/devices/{id}` |
| Warranty | `GET /api/warranties/check/{serial}`, `POST /api/warranties`, `PUT /api/warranties/{id}/extend` |
| Ticket | `POST /api/tickets`, `PUT /api/tickets/{id}/assign`, `PUT /api/tickets/{id}/status`, `GET /api/tickets/{id}/logs` |
| Maintenance | `POST /api/maintenance-plans`, `GET /api/work-orders?due=`, `PUT /api/work-orders/{id}/complete` |
| Inventory | `GET /api/parts`, `POST /api/parts/{id}/receive`, `POST /api/parts/{id}/issue` |
| Billing | `POST /api/quotes`, `POST /api/invoices`, `POST /api/invoices/{id}/payments` |
| Report | `GET /api/reports/tickets-summary`, `GET /api/reports/technicians`, `GET /api/reports/top-faulty-devices` |

Postman Collection: `docs/postman/` _(cập nhật sau)_

## 8. Tiến độ

Master Plan: [docs/master-plan/MasterPlan_NguyenDaiAn.xlsx](docs/master-plan/MasterPlan_NguyenDaiAn.xlsx)

Kế hoạch gồm 8 sprint, từ 14/12/2026 đến buổi cuối 13/01/2027.
