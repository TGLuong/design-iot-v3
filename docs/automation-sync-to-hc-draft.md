# Automation Sync to HC — Draft

> Trạng thái: Draft  
> Phạm vi: mô tả tổng quan cách đồng bộ Automation từ IoT Core xuống HC.

## 1. Bài toán

Khi một Automation được thêm, sửa hoặc xóa trên IoT Core, thay đổi đó cần được đồng bộ xuống HC.

Các loại Automation hiện tại gồm:

- Rule.
- Scene.
- Scheduler.
- Group.

## 2. Mô hình đề xuất

Áp dụng mô hình **Transactional Outbox kết hợp với Kafka**.

Khi có thay đổi Automation, Automation Service sẽ thực hiện trong cùng một transaction:

1. Lưu thay đổi Automation vào database.
2. Ghi một event tương ứng vào Outbox.

Sau đó Outbox Relay đọc event và publish lên Kafka. Gateway Sync Service nhận event từ Kafka và sử dụng một đường kết nối để đẩy dữ liệu xuống HC.

Nếu chưa thể đẩy dữ liệu xuống HC, hệ thống sẽ retry theo số lần được cấu hình. Khi đã vượt quá số lần retry mà vẫn thất bại, dữ liệu chờ đồng bộ sẽ được xóa. Trường hợp HC đang offline, khi online trở lại HC sẽ chủ động fetch dữ liệu Automation mới nhất từ hệ thống.

```mermaid
flowchart LR
    CLIENT[Client]
    AUTO[Automation Service]

    subgraph DB[Automation Database]
        AUTOMATION[(Automation)]
        OUTBOX[(Outbox)]
    end

    RELAY[Outbox Relay]
    KAFKA[Kafka]
    SYNC[Gateway Sync Service]
    RESULT{Kết quả gửi}
    DONE[Hoàn tất]
    DELETE[Xóa khi hết số lần retry]
    HC[HC]

    CLIENT -->|Thêm / Sửa / Xóa| AUTO
    AUTO -->|Cùng một transaction| AUTOMATION
    AUTO -->|Cùng một transaction| OUTBOX
    OUTBOX --> RELAY
    RELAY -->|Publish event| KAFKA
    KAFKA --> SYNC
    SYNC -->|Đường kết nối tới HC| HC
    HC --> RESULT
    RESULT -->|Thành công| DONE
    RESULT -->|Thất bại và còn lượt| SYNC
    RESULT -->|Hết số lần retry| DELETE
    HC -->|Online lại: fetch| AUTO
    AUTO -->|Dữ liệu mới nhất| HC
```

## 3. Luồng xử lý

```text
Thêm / Sửa / Xóa Automation
        ↓
Lưu Automation và Outbox trong cùng transaction
        ↓
Outbox Relay publish event lên Kafka
        ↓
Gateway Sync Service nhận event
        ↓
Đẩy dữ liệu xuống HC qua một đường kết nối
        ↓
Nếu thất bại: retry theo cấu hình
        ↓
Nếu hết số lần retry: xóa dữ liệu chờ đồng bộ
```

Khi HC online trở lại:

```text
HC online
    ↓
HC chủ động fetch
    ↓
Nhận dữ liệu Automation mới nhất
```

Số lần retry và khoảng thời gian giữa các lần retry được lấy từ cấu hình. Chi tiết về đường kết nối và dữ liệu trao đổi với HC sẽ được xác định sau.
