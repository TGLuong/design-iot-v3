# IoT Platform v3 — Tổng quan hệ thống

> Trạng thái: Draft

## 1. Tổng quan

IoT Platform v3 hiện được định hướng gồm ba phần:

- **Core Platform**: quản lý các thành phần IoT dùng chung.
- **Infra Platform**: xử lý logging và history cho hệ thống.
- **Hệ thống vệ tinh**: cung cấp nghiệp vụ cụ thể; hệ thống đầu tiên là Smart Home.

```mermaid
flowchart LR
    INFRA["Infra Platform<br/>Logging<br/>History"]

    CORE["Core Platform<br/>Gateway<br/>Device<br/>Automation"]

    SMARTHOME["Smart Home<br/>Tầng / Phòng<br/>Thiết bị theo tầng<br/>Automation theo nhà<br/>Gateway theo nhà"]

    SMARTHOME <--> CORE
    CORE --> INFRA
    SMARTHOME --> INFRA
```

## 2. Core Platform

Core Platform bao gồm:

- Quản lý Gateway.
- Quản lý Device.
- Quản lý Automation, gồm:
  - Rule.
  - Scene.
  - Scheduler.
  - Group.

## 3. Infra Platform

Infra Platform đứng ngang hàng với Core Platform và bao gồm:

- Logging.
- History.

## 4. Hệ thống vệ tinh — Smart Home

Smart Home bao gồm:

- Quản lý tầng và phòng.
- Quản lý thiết bị theo tầng.
- Quản lý Automation theo nhà.
- Quản lý Gateway theo nhà.

> Tài liệu hiện chỉ mô tả tổng quan. Chi tiết trách nhiệm, dữ liệu và cách giao tiếp giữa các hệ thống sẽ được bổ sung sau khi có quyết định thiết kế.
