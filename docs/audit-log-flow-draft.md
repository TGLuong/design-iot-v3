# Audit Log Flow — Draft

> Trạng thái: Draft  
> Phạm vi: mô tả tổng quan luồng Logging, Audit và History cho IoT Platform v3.

## 1. Phân loại dữ liệu

| Loại | Mục đích | Ví dụ |
|---|---|---|
| Application Log | Debug và vận hành hệ thống | API timeout, Kafka publish lỗi |
| Audit Log | Truy vết ai đã thực hiện hành động gì | User A xóa Automation B |
| History | Xem quá trình thay đổi nghiệp vụ | Automation chuyển từ disabled sang enabled |

Application Log không được sử dụng để thay thế Audit Log.

## 2. Luồng Audit

Khi một thao tác nghiệp vụ cần audit xảy ra, service thực hiện trong cùng một database transaction:

1. Thay đổi dữ liệu nghiệp vụ.
2. Ghi Audit Event vào Outbox.
3. Commit transaction.

Sau đó Outbox Relay publish event lên Kafka. Audit Service nhận event và lưu vào Audit Storage.

```mermaid
flowchart LR
    CLIENT[Client]
    SERVICE[Core / Satellite Service]

    subgraph DB[Service Database]
        DATA[(Business Data)]
        OUTBOX[(Audit Outbox)]
    end

    RELAY[Outbox Relay]
    KAFKA[Kafka<br/>audit.events]
    AUDIT[Audit Service]
    STORAGE[(Audit Storage)]

    CLIENT --> SERVICE
    SERVICE -->|Cùng transaction| DATA
    SERVICE -->|Cùng transaction| OUTBOX
    OUTBOX --> RELAY
    RELAY --> KAFKA
    KAFKA --> AUDIT
    AUDIT --> STORAGE
```

## 3. Audit Event

Một Audit Event cần thể hiện:

- Ai thực hiện.
- Thực hiện hành động gì.
- Tác động lên tài nguyên nào.
- Xảy ra khi nào.
- Đến từ hệ thống nào.
- Kết quả thành công hay thất bại.
- Dữ liệu đã thay đổi như thế nào.

Ví dụ:

```json
{
  "eventId": "evt-001",
  "eventType": "AutomationUpdated",
  "occurredAt": "2026-07-21T09:30:00Z",
  "actor": {
    "type": "USER",
    "id": "user-123"
  },
  "resource": {
    "type": "AUTOMATION",
    "id": "automation-456"
  },
  "action": "UPDATE",
  "source": "SMART_HOME",
  "requestId": "request-789",
  "correlationId": "correlation-789",
  "changes": {
    "enabled": {
      "before": false,
      "after": true
    }
  }
}
```

Actor có thể là User, System, Service, Automation, Scheduler hoặc Gateway.

## 4. Luồng Application Log

Application Log đi theo luồng riêng và không cần ghi qua Outbox:

```text
Core / Satellite / Infra Services
    → Log Collector
    → Logging Pipeline
    → Log Storage
```

Application Log phục vụ debug và vận hành. Audit Log phục vụ truy vết nghiệp vụ và bảo mật.

## 5. Audit Storage

Trong giai đoạn đầu, hệ thống có thể bắt đầu đơn giản:

```text
Kafka → Audit Service → PostgreSQL
```

Khi dữ liệu tăng, có thể bổ sung Search Index để truy vấn nhanh và Archive Storage để lưu trữ dài hạn.

Audit record được lưu theo hướng append-only. Không lưu password, token, secret hoặc dữ liệu nhạy cảm không cần thiết trong Audit Event.

## 6. Phạm vi Audit của IoT Platform v3

Các thao tác dự kiến cần audit:

- Thêm, sửa hoặc xóa Gateway.
- Thêm, sửa hoặc xóa Device.
- Thêm, sửa, xóa, bật hoặc tắt Automation.
- Gán Gateway hoặc Device vào nhà, tầng hoặc phòng.
- Thay đổi quyền người dùng.
- Đồng bộ cấu hình xuống HC thành công hoặc thất bại.

Nguyên tắc chính:

> Thay đổi nghiệp vụ quan trọng phải ghi Business Data và Audit Outbox trong cùng transaction. Application Log không thay thế cho Audit Event.
