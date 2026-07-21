# Spotify-style User Update Architecture

> Trạng thái: Draft  
> Phạm vi: mô tả mô hình cập nhật User theo luồng Transactional Outbox và Kafka fan-out đã được trao đổi.

## 1. Lưu ý về tên gọi

Trong tài liệu này, **Spotify-style** dùng để chỉ cách tổ chức một hệ thống phân tán có nhiều service cùng cần dữ liệu User. Đây không phải là tuyên bố rằng tài liệu mô tả đầy đủ hoặc chính xác toàn bộ kiến trúc nội bộ hiện tại của Spotify.

Mô hình kỹ thuật được sử dụng là:

- Transactional Outbox.
- Kafka fan-out.
- Local database hoặc local read model tại từng service.
- Eventual consistency giữa các service.

## 2. Bài toán

Khi thông tin User thay đổi, nhiều service khác cũng cần biết thay đổi đó. Ví dụ:

- Playlist Service cần tên hoặc ảnh đại diện của chủ playlist.
- Profile Read Model cần dữ liệu được tối ưu cho việc đọc.
- Các read model khác có thể cần một phần dữ liệu User để phục vụ giao diện hoặc truy vấn riêng.

User Service không nên gọi tuần tự từng service sau mỗi lần cập nhật. Cách này tạo liên kết chặt, làm request phụ thuộc vào tình trạng của nhiều service và khó đảm bảo dữ liệu được chuyển đến đầy đủ khi có lỗi.

## 3. Mô hình tổng quan

```mermaid
flowchart LR
    CLIENT[Client]
    USER_SERVICE[User Service]

    subgraph USER_DB[User Database]
        USERS[(Users)]
        OUTBOX[(Outbox)]
    end

    RELAY[Outbox Relay / CDC]
    KAFKA[Kafka<br/>User Events]

    PLAYLIST[Playlist Service<br/>Local Data]
    PROFILE[Profile Read Model]
    OTHER[Other Read Models]

    CLIENT -->|Update User| USER_SERVICE
    USER_SERVICE -->|One transaction| USERS
    USER_SERVICE -->|One transaction| OUTBOX
    OUTBOX --> RELAY
    RELAY -->|Publish UserUpdated| KAFKA
    KAFKA --> PLAYLIST
    KAFKA --> PROFILE
    KAFKA --> OTHER
```

## 4. Luồng cập nhật

### Bước 1 — Nhận yêu cầu

Client gửi yêu cầu thay đổi User đến User Service, ví dụ đổi `displayName` hoặc `avatarUrl`.

### Bước 2 — Cập nhật User và Outbox

User Service thực hiện hai thao tác trong **cùng một database transaction**:

1. Cập nhật bản ghi trong bảng `users`.
2. Thêm một event vào bảng `outbox`.

```sql
BEGIN;

UPDATE users
SET display_name = 'New name',
    version = version + 1
WHERE id = 'user-123';

INSERT INTO outbox_events (
    event_id,
    aggregate_id,
    aggregate_version,
    event_type,
    payload,
    occurred_at
) VALUES (
    'event-456',
    'user-123',
    12,
    'UserUpdated',
    '{"displayName":"New name"}',
    CURRENT_TIMESTAMP
);

COMMIT;
```

Nếu transaction thất bại, cả thay đổi User và event đều không được lưu. Nếu transaction thành công, event chắc chắn tồn tại trong Outbox để được publish sau đó.

### Bước 3 — Publish event

Outbox Relay hoặc CDC đọc bản ghi mới trong Outbox và publish event `UserUpdated` lên Kafka.

Việc publish diễn ra ngoài request cập nhật User. Vì vậy User Service không phải chờ Playlist Service hoặc các read model xử lý xong mới trả kết quả cho client.

### Bước 4 — Kafka fan-out

Kafka phân phối cùng một event đến các consumer group độc lập:

- Playlist Service Consumer.
- Profile Read Model Consumer.
- Các consumer khác cần dữ liệu User.

Mỗi service xử lý event theo tốc độ riêng. Một service gặp lỗi không chặn các service còn lại.

### Bước 5 — Cập nhật dữ liệu local

Mỗi consumer chỉ lấy các trường cần thiết và cập nhật database hoặc read model thuộc quyền sở hữu của mình.

Playlist Service có thể lưu một bản rút gọn:

```json
{
  "userId": "user-123",
  "displayName": "New name",
  "avatarUrl": "https://...",
  "userVersion": 12
}
```

Dữ liệu này phục vụ việc đọc nhanh trong phạm vi Playlist. User Service vẫn là nguồn dữ liệu gốc của User.

## 5. Cấu trúc event gợi ý

```json
{
  "eventId": "event-456",
  "eventType": "UserUpdated",
  "aggregateId": "user-123",
  "aggregateVersion": 12,
  "schemaVersion": 1,
  "occurredAt": "2026-07-20T10:00:00Z",
  "data": {
    "displayName": "New name",
    "avatarUrl": "https://..."
  }
}
```

Các trường quan trọng:

- `eventId`: nhận diện event và hỗ trợ chống xử lý trùng.
- `aggregateId`: định danh User; cũng có thể dùng làm Kafka message key.
- `aggregateVersion`: giúp consumer phát hiện event cũ hoặc sai thứ tự.
- `schemaVersion`: quản lý thay đổi cấu trúc event.
- `occurredAt`: thời điểm thay đổi được ghi nhận tại nguồn.

## 6. Tính chất của hệ thống

### Không dual-write trực tiếp

User Service không thực hiện hai thao tác độc lập là cập nhật database rồi publish Kafka. Database và Outbox được ghi trong cùng transaction, tránh trường hợp User đã thay đổi nhưng event bị mất.

### Eventual consistency

Ngay sau khi User được cập nhật, Playlist hoặc read model có thể vẫn giữ dữ liệu cũ trong một khoảng thời gian ngắn. Dữ liệu sẽ đồng bộ sau khi consumer xử lý event.

### At-least-once delivery

Một event có thể được giao lại nhiều lần. Consumer cần xử lý idempotent, thường bằng `eventId` hoặc `aggregateVersion`.

### Giữ thứ tự theo User

Kafka message nên dùng `userId` làm key. Các event của cùng một User sẽ vào cùng partition, giúp consumer xử lý theo đúng thứ tự trong partition đó.

### Service tự sở hữu dữ liệu local

Mỗi service tự quyết định dữ liệu User nào cần lưu và cách tối ưu read model. Các service không ghi trực tiếp vào database của nhau.

## 7. Xử lý lỗi cần có

- Outbox Relay retry khi chưa publish được Kafka.
- Consumer retry khi cập nhật local database thất bại.
- Consumer idempotent để chịu được event trùng.
- Theo dõi consumer lag để phát hiện read model đồng bộ chậm.
- Có cơ chế xử lý event lỗi lâu dài, ví dụ retry topic hoặc dead-letter topic.
- Có khả năng replay event hoặc rebuild read model khi cần.

## 8. Tóm tắt

Luồng chính của mô hình:

```text
Update User
    → Commit User + Outbox trong cùng transaction
    → Publish UserUpdated lên Kafka
    → Fan-out đến từng consumer group
    → Mỗi service cập nhật local data / read model
```

Transactional Outbox bảo đảm thay đổi không bị mất event. Kafka giúp phân phối thay đổi đến nhiều service độc lập. Local read model giúp từng service đọc nhanh mà không phải gọi User Service trong mọi request.
