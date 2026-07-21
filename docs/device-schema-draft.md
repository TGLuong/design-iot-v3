# Device Schema — Draft

> Trạng thái: Draft  
> Phạm vi: mô tả schema hiện tại của bảng `devices` trong `iot-core-v3`.

## 1. Schema

```sql
CREATE TABLE devices (
    id              BIGINT PRIMARY KEY,
    hc_id           BIGINT NOT NULL,
    cell_model_id   BIGINT NOT NULL,
    mac             VARCHAR NOT NULL,
    pid             INTEGER NOT NULL,
    protocol        VARCHAR NOT NULL,
    network_state   VARCHAR NOT NULL DEFAULT 'pending',
    cell_idx        INTEGER NOT NULL,
    spec            JSONB NOT NULL,
    profile         JSONB NOT NULL,
    network_data    JSONB NULL,
    config          JSONB NULL,
    scene           JSONB NULL,
    cron            JSONB NULL,
    status          BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_devices_home_controller
        FOREIGN KEY (hc_id)
        REFERENCES home_controllers(id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,

    CONSTRAINT chk_devices_network_state
        CHECK (network_state IN ('pending', 'activated', 'destroying'))
);

CREATE INDEX idx_devices_hc_id ON devices(hc_id);
```

## 2. Mô tả các trường

| Trường | Kiểu dữ liệu | Nullable | Mặc định | Mô tả |
|---|---|---:|---|---|
| `id` | `BIGINT` | Không | — | Định danh của Device. |
| `hc_id` | `BIGINT` | Không | — | Home Controller đang quản lý Device. |
| `cell_model_id` | `BIGINT` | Không | — | Định danh Device Model. |
| `mac` | `VARCHAR` | Không | — | Địa chỉ MAC của Device. |
| `pid` | `INTEGER` | Không | — | Product hoặc protocol identifier của Device. |
| `protocol` | `VARCHAR` | Không | — | Giao thức kết nối của Device, ví dụ BLE. |
| `network_state` | `VARCHAR` | Không | `pending` | Trạng thái Device trong quá trình kết nối hoặc provisioning. |
| `cell_idx` | `INTEGER` | Không | — | Vị trí cell của Device trong Device Model. |
| `spec` | `JSONB` | Không | — | Đặc tả capability của Device, như input, state và output. |
| `profile` | `JSONB` | Không | — | Profile dùng để ánh xạ hoặc giao tiếp với Device. |
| `network_data` | `JSONB` | Có | `NULL` | Dữ liệu liên quan đến kết nối mạng của Device. |
| `config` | `JSONB` | Có | `NULL` | Cấu hình của Device. |
| `scene` | `JSONB` | Có | `NULL` | Dữ liệu Scene gắn với Device. |
| `cron` | `JSONB` | Có | `NULL` | Cấu hình lịch chạy của Device. |
| `status` | `BOOLEAN` | Không | `FALSE` | Trạng thái hoạt động của Device. |
| `created_at` | `TIMESTAMPTZ` | Không | Thời điểm hiện tại | Thời điểm tạo bản ghi. |
| `updated_at` | `TIMESTAMPTZ` | Không | Thời điểm hiện tại | Thời điểm cập nhật bản ghi gần nhất. |

## 3. Ràng buộc

- `id` là khóa chính và không tự tăng.
- `hc_id` tham chiếu đến `home_controllers.id`.
- Khi Home Controller bị xóa, các Device thuộc Home Controller đó cũng bị xóa theo.
- Khi `home_controllers.id` thay đổi, `devices.hc_id` được cập nhật theo.
- `network_state` chỉ nhận một trong ba giá trị:
  - `pending`.
  - `activated`.
  - `destroying`.
- Index `idx_devices_hc_id` hỗ trợ truy vấn Device theo Home Controller.

## 4. Nguồn đối chiếu

Schema được tổng hợp từ các migration hiện tại của repository `iot-core-v3`:

- `m2025_01_01_000001_initial_schema.rs`: tạo bảng `devices`.
- `m2026_04_18_000008_move_status_from_device_ui_to_devices.rs`: thêm cột `status`.
- `m2026_05_14_000034_add_cron_scheduler_for_device.rs`: thêm cột `cron`.
