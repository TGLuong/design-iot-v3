# IoT Platform v3 — Tổng quan hệ thống

> Trạng thái: Draft

## 1. Tổng quan

IoT Platform v3 hiện được định hướng gồm bốn phần:

- **Core Platform**: quản lý các thành phần IoT dùng chung và là nơi lưu trữ tập trung các cấu hình của hệ thống.
- **Gateway**: đóng vai trò là lớp Edge, giao tiếp với Core và Smart Home để điều khiển thiết bị và thực thi Automation tại chỗ.
- **Infra Platform**: xử lý logging và history cho hệ thống.
- **Application**: các hệ thống sử dụng IoT Platform, ví dụ Smart Home, Smart Building và Smart School.

```mermaid
flowchart LR
    INFRA["Infra Platform<br/>Logging<br/>History"]

    CORE["Core Platform<br/>Application<br/>Gateway<br/>Device<br/>Automation"]

    GATEWAY["Edge Gateway<br/>Device Control<br/>Automation Execution"]

    subgraph APPS[Applications]
        SMARTHOME["Smart Home"]
        SMARTBUILDING["Smart Building"]
        SMARTSCHOOL["Smart School"]
    end

    SMARTHOME <--> GATEWAY
    GATEWAY <--> CORE
    SMARTBUILDING <--> CORE
    SMARTSCHOOL <--> CORE
    CORE --> INFRA
    SMARTHOME --> INFRA
    SMARTBUILDING --> INFRA
    SMARTSCHOOL --> INFRA
```

## 2. Application và quyền sở hữu dữ liệu

`Application` là định danh của một hệ thống sử dụng IoT Platform, ví dụ:

- Smart Home.
- Smart Building.
- Smart School.

Mỗi Application được lưu với các thông tin cơ bản:

```text
Application
├── id
└── key
```

Khi một Application tạo Gateway, Device hoặc Automation, entity đó cần lưu `applicationId` để xác định Application đã tạo ra nó.

```text
Gateway / Device / Automation
├── id
└── applicationId
```

Quy tắc quyền sở hữu:

> Entity được tạo bởi Application nào thì chỉ Application đó có quyền sửa hoặc xóa entity.

Quyền đọc hoặc chia sẻ dữ liệu giữa các Application chưa được xác định trong draft này.

## 3. Core Platform

Core Platform bao gồm:

- Quản lý Application.
- Quản lý Gateway.
- Quản lý Device.
- Quản lý Automation, gồm:
  - Rule.
  - Scene.
  - Scheduler.
  - Group.

### 3.1. Tương tác giữa Core, Gateway và HC

Core là nơi lưu trữ tập trung các cấu hình của hệ thống, bao gồm cấu hình Gateway, Device và Automation. Gateway giao tiếp với cả Core và Smart Home, đồng thời đóng vai trò là lớp Edge để điều khiển thiết bị và thực thi Automation tại chỗ.

Các trách nhiệm chính của Gateway gồm:

- Nhận cấu hình thiết bị và Automation từ Core.
- Điều khiển thiết bị tại Smart Home.
- Thực thi Automation tại Edge.
- Chuyển tiếp thông tin hai chiều giữa Core và Smart Home; ví dụ, khi một thiết bị được thêm tại Smart Home, Gateway gửi thông tin thiết bị lên Core để lưu trữ và quản lý.

## 4. Infra Platform

Infra Platform đứng ngang hàng với Core Platform và bao gồm:

- Logging.
- History.

## 5. Application — Smart Home

Smart Home bao gồm:

- Quản lý tầng và phòng.
- Quản lý thiết bị theo tầng.
- Quản lý Automation theo nhà.
- Quản lý Gateway theo nhà.

> Tài liệu hiện chỉ mô tả tổng quan. Chi tiết trách nhiệm, dữ liệu và cách giao tiếp giữa các hệ thống sẽ được bổ sung sau khi có quyết định thiết kế.
