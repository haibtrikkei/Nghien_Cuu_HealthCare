# BẢN ĐẶC TẢ PHÂN TÍCH & THIẾT KẾ HỆ THỐNG: QUẢN LÝ PHÒNG KHÁM & TRỢ LÝ HÀNH CHÍNH Y TẾ (HEALTHCARE MVP)

**Phiên bản:** 1.0  
**Ngày lập:** 27/11/2026  
**Phạm vi đề tài:** Y tế và Chăm sóc sức khỏe (Healthcare — Mô hình Phòng khám Ngoại trú)

---

## MỤC LỤC

1. [Tổng quan Đề tài & Mục tiêu Hệ thống](#1-tổng-quan-đề-tài--mục-tiêu-hệ-thống)
2. [Kiến thức Chuyên sâu Lĩnh vực & Tuân thủ Dữ liệu Y tế](#2-kiến-thức-chuyên-sâu-lĩnh-vực--tuân-thủ-dữ-liệu-y-tế)
3. [Mô hình hóa Quy trình Nghiệp vụ (5 Nghiệp vụ Cốt lõi)](#3-mô-hình-hóa-quy-trình-nghiệp-vụ-5-nghiệp-vụ-cốt-lõi)
4. [Xác định các Bài toán Ứng dụng (6 Bài toán Đề xuất)](#4-xác-định-các-bài-toán-ứng-dụng-6-bài-toán-đề-xuất)
5. [Phân tích & Thiết kế Hệ thống MVP](#5-phân-tích--thiết-kế-hệ-thống-mvp)
6. [Thiết kế Bảo mật & Quy định Dữ liệu Sức khỏe](#6-thiết-kế-bảo-mật--quy-định-dữ-liệu-sức-khỏe)
7. [Kế hoạch Triển khai Sản phẩm Mẫu (MVP Prototype Roadmap)](#7-kế-hoạch-triển-khai-sản-phẩm-mẫu-mvp-prototype-roadmap)

---

## 1. Tổng quan Đề tài & Mục tiêu Hệ thống

### 1.1. Bối cảnh & Bài toán
Tại các phòng khám đa khoa/chuyên khoa vừa và nhỏ, quy trình vận hành thường bị phân mảnh giữa sổ sách/Excel, phần mềm đặt lịch rời rạc và giao tiếp thủ công qua điện thoại/Zalo. Điều này dẫn đến:
- **Quá tải hành chính:** Lễ tân mất nhiều thời gian xác nhận lịch hẹn, phân luồng bệnh nhân, nhắc lịch tái khám.
- **Xung đột lịch & ùn tắc hàng đợi:** Trùng lịch bác sĩ, không cân bằng được bệnh nhân đặt trước (Appointment) và bệnh nhân đến trực tiếp (Walk-in).
- **Rủi ro sai sót chuyên môn & tồn kho:** Khó tra cứu nhanh tiền sử dị ứng/lịch sử khám; thất thoát hoặc hết hạn thuốc/vật tư do không quản lý theo lô/hạn dùng.
- **Rủi ro rò rỉ dữ liệu sức khỏe:** Dữ liệu bệnh án, chẩn đoán, đơn thuốc gửi qua kênh chat không mã hóa, thiếu phân quyền truy cập và thiếu nhật ký truy vết (Audit Log).

### 1.2. Mục tiêu Ứng dụng
Xây dựng nền tảng **Quản lý Phòng khám & Trợ lý Hành chính Y tế** tích hợp 4 trụ cột:
1. **Quản lý phòng khám (Clinic Operations):** Điều phối luồng bệnh nhân, phòng khám, bác sĩ theo thời gian thực.
2. **Đặt lịch khám (Scheduling):** Đặt lịch đa kênh, quản lý ca làm việc bác sĩ, chống trùng lịch, nhắc lịch tự động.
3. **Quản lý hồ sơ & dược (EMR & Inventory):** Lưu trữ hồ sơ bệnh án ngoại trú chuẩn hóa, lịch sử khám, kê đơn và xuất kho thuốc/vật tư theo lô/date.
4. **Trợ lý hành chính y tế (Healthcare Admin Assistant):** Tự động hóa tác vụ hành chính (hỏi đáp giờ khám, hỗ trợ đặt/đổi lịch, tóm tắt hồ sơ hành chính cho nhân viên y tế, hướng dẫn chuẩn bị trước/sau khám) với cơ chế bảo vệ dữ liệu nhạy cảm.

### 1.3. Đối chiếu với 5 Tiêu chí Kết quả Cần đạt

| STT | Công việc phải đạt | Cách đáp ứng trong tài liệu & sản phẩm |
|---|---|---|
| **1** | Nắm được ít nhất 1 lĩnh vực chuyên sâu | Đi sâu vào **nghiệp vụ Phòng khám ngoại trú (Outpatient Clinic)**, chuẩn mã bệnh **ICD-10**, chuẩn dữ liệu **HL7 FHIR (tham chiếu)**, nguyên tắc cấp phát thuốc **FEFO** và hành lang pháp lý dữ liệu sức khỏe tại Việt Nam & quốc tế (Mục 2). |
| **2** | Mô hình hóa được các quy trình nghiệp vụ | Mô hình hóa đầy đủ 5 quy trình nghiệp vụ cốt lõi bằng sơ đồ luồng (Flowchart), sơ đồ tuần tự (Sequence) và máy trạng thái (State Machine) (Mục 3). |
| **3** | Xác định tối thiểu 5 bài toán xây dựng ứng dụng | Đề xuất **6 bài toán ứng dụng cụ thể** gắn với Input/Output, tác nhân, giá trị mang lại và độ ưu tiên triển khai (Mục 4). |
| **4** | Xây dựng tài liệu phân tích, thiết kế MVP | Đặc tả đầy đủ phạm vi MVP, kiến trúc hệ thống, thiết kế CSDL (ERD), API, UI/UX flow và kiến trúc bảo mật/tuân thủ dữ liệu y tế (Mục 5 & 6). |
| **5** | Có ít nhất 1 sản phẩm mẫu triển khai được | Đề xuất Tech Stack tối ưu, cấu trúc mã nguồn, lộ trình 4 Sprint và kịch bản nghiệm thu End-to-End cho bản MVP có thể chạy thực tế (Mục 7). |

---

## 2. Kiến thức Chuyên sâu Lĩnh vực & Tuân thủ Dữ liệu Y tế

### 2.1. Đặc thù Dữ liệu trong Ngành Y tế
Dữ liệu trong hệ thống phòng khám được phân thành 3 mức độ nhạy cảm:
- **Dữ liệu công khai / Vận hành chung:** Tên phòng khám, chuyên khoa, khung giờ làm việc bác sĩ, bảng giá dịch vụ niêm yết.
- **PII (Personally Identifiable Information — Dữ liệu định danh cá nhân):** Họ tên, ngày sinh, giới tính, số CCCD/Định danh cá nhân, số điện thoại, địa chỉ, thông tin bảo hiểm y tế.
- **PHI (Protected Health Information — Dữ liệu sức khỏe nhạy cảm):** Sinh hiệu (mạch, huyết áp, SpO2, nhiệt độ), tiền sử bệnh, dị ứng, triệu chứng, chẩn đoán (mã ICD-10), kết quả xét nghiệm/hình ảnh, đơn thuốc, ghi chú lâm sàng của bác sĩ.

### 2.2. Hành lang Pháp lý & Chuẩn Tham chiếu

| Quy định / Chuẩn | Trọng tâm áp dụng vào thiết kế hệ thống |
|---|---|
| **Nghị định 13/2023/NĐ-CP (Việt Nam)** | Dữ liệu sức khỏe là **dữ liệu cá nhân nhạy cảm**. Hệ thống bắt buộc phải có màn hình/phiếu **Chấp thuận xử lý dữ liệu (Consent)** rõ ràng, cho phép truy xuất nguồn gốc đồng ý, hạn chế chia sẻ cho bên thứ ba và kiểm soát chặt quyền truy cập. |
| **Luật Khám bệnh, chữa bệnh 2023 & Thông tư 46/2018/TT-BYT** | Quy định về **Hồ sơ bệnh án điện tử (EMR)**: Đảm bảo tính toàn vẹn, không thể tẩy xóa bệnh án đã khóa/ký xác nhận; mọi chỉnh sửa sau khi ký phải thực hiện dưới dạng **phụ lục bổ sung (Amendment)** có dấu thời gian và người thực hiện. |
| **Thông tư 27/2021/TT-BYT & 04/2022/TT-BYT** | Quy định về **kê đơn thuốc điện tử**: Đơn thuốc phải có thông tin bác sĩ kê, chẩn đoán (ICD-10), tên thuốc/hoạt chất, hàm lượng, liều dùng, số lượng, thời hạn hiệu lực đơn. |
| **ICD-10 (WHO / Bộ Y tế)** | Bộ mã phân loại bệnh tật quốc tế dùng để chuẩn hóa chẩn đoán (VD: `J00` - Viêm mũi họng cấp, `I10` - Tăng huyết áp vô căn), phục vụ thống kê và liên thông. |
| **HIPAA Security Rule (Tham chiếu quốc tế)** | 3 lớp bảo vệ: **Administrative** (phân quyền theo vai trò, đào tạo), **Technical** (mã hóa AES-256/TLS 1.3, MFA, Audit Log bất biến, tự động khóa phiên khi không thao tác), **Physical** (hạ tầng server/backup an toàn). |
| **HL7 FHIR R4 (Tham chiếu mô hình dữ liệu)** | Thiết kế các thực thể cốt lõi (`Patient`, `Practitioner`, `Appointment`, `Encounter`, `Observation`, `MedicationRequest`) theo tư duy chuẩn hóa để sẵn sàng tích hợp liên viện hoặc xét nghiệm ngoài trong tương lai. |

### 2.3. Nguyên tắc Chuyên môn Phòng khám Ngoại trú
1. **Không sửa đè lịch sử lâm sàng (Append-only Medical Record):** Khi bác sĩ đã bấm "Hoàn tất & Khóa phiên khám", hồ sơ chỉ được đọc; nếu sai sót phải tạo bản đính chính liên kết tới phiên khám gốc.
2. **An toàn kê đơn (Medication Safety):** Bắt buộc đối chiếu danh sách **dị ứng thuốc** của bệnh nhân và tồn kho thực tế trước khi chốt đơn.
3. **Xuất kho theo FEFO (First-Expired, First-Out):** Thuốc/vật tư có hạn sử dụng gần nhất phải được ưu tiên xuất trước, ngăn chặn tuyệt đối xuất lô đã hết hạn.
4. **Ranh giới Trợ lý AI Y tế (Non-Diagnostic Guardrail):** Trợ lý hành chính chỉ xử lý tác vụ vận hành (đặt lịch, nhắc uống thuốc theo đơn bác sĩ đã kê, tóm tắt hành chính), **tuyệt đối không tự chẩn đoán bệnh hay kê đơn thuốc**.

---

## 3. Mô hình hóa Quy trình Nghiệp vụ (5 Nghiệp vụ Cốt lõi)

### 3.1. Tổng quan Hành trình Bệnh nhân (End-to-End Patient Journey)

```mermaid
flowchart LR
    A[1. Đặt lịch khám / Walk-in] --> B[2. Tiếp nhận & Xác thực Consent]
    B --> C[3. Đo sinh hiệu & Phân luồng hàng đợi]
    C --> D[4. Bác sĩ Khám & Ghi EMR / Kê đơn]
    D --> E{Có chỉ định Cận lâm sàng?}
    E -- Có --> F[Thực hiện XN/CĐHA & Trả kết quả]
    F --> D
    E -- Không --> G[5. Dược sĩ Cấp phát thuốc FEFO]
    G --> H[Thanh toán & Hướng dẫn sau khám]
    H --> I[Trợ lý Hành chính Nhắc lịch / Tái khám]
```

---

### 3.2. Nghiệp vụ 1: Tiếp nhận và Quản lý Bệnh nhân

- **Mục tiêu:** Định danh chính xác bệnh nhân (tránh trùng hồ sơ), thu thập sự đồng ý xử lý dữ liệu y tế (Consent), ghi nhận sinh hiệu ban đầu và đưa vào đúng hàng đợi.
- **Tác nhân:** Bệnh nhân, Lễ tân, Điều dưỡng tiếp nhận.

```mermaid
flowchart TD
    Start([Bệnh nhân đến quầy / Kiosk]) --> Check{Đã có hồ sơ chưa?}
    Check -- Tìm theo SĐT/CCCD --> Found[Hiển thị hồ sơ bệnh nhân]
    Check -- Chưa có --> Create[Tạo hồ sơ mới: PII + Liên hệ khẩn]
    Found --> Consent{Đã ký Consent xử lý PHI?}
    Create --> Consent
    Consent -- Chưa / Hết hạn --> SignConsent[Thu thập Consent điện tử theo NĐ 13]
    SignConsent --> CheckAppt
    Consent -- Đã có --> CheckAppt{Có lịch hẹn trước?}
    CheckAppt -- Có --> VerifyAppt[Xác nhận Check-in lịch hẹn]
    CheckAppt -- Không / Walk-in --> AssignSlot[Gán bác sĩ khả dụng / phòng khám]
    VerifyAppt --> Triage[Điều dưỡng đo sinh hiệu: Mạch, HA, Nhiệt độ, SpO2, Cân nặng]
    AssignSlot --> Triage
    Triage --> Priority{Có dấu hiệu ưu tiên / cấp cứu?}
    Priority -- Có --> FastTrack[Đánh dấu Priority Queue / Chuyển cấp cứu]
    Priority -- Không --> NormalQueue[Cấp số thứ tự & Đẩy vào hàng đợi phòng khám]
    FastTrack --> End([Sẵn sàng khám])
    NormalQueue --> End
```

---

### 3.3. Nghiệp vụ 2: Đặt lịch khám & Quản lý lịch bác sĩ

- **Mục tiêu:** Quản lý lịch làm việc theo ca/slot của bác sĩ, cho phép đặt lịch đa kênh (Web/App/Lễ tân/Trợ lý ảo), chống đặt trùng (Double-booking) và giảm tỷ lệ bỏ khám (No-show).
- **Tác nhân:** Bệnh nhân, Lễ tân, Bác sĩ, Quản lý phòng khám, Hệ thống thông báo.

#### Luồng xử lý đặt lịch & chống xung đột
```mermaid
sequenceDiagram
    actor BN as Bệnh nhân / Lễ tân
    participant UI as Giao diện / Trợ lý ảo
    participant API as Scheduling Service
    participant DB as PostgreSQL (Lock/Constraint)
    participant Noti as Notification Worker

    BN->>UI: Chọn Chuyên khoa / Bác sĩ / Ngày khám
    UI->>API: GET /schedules/available-slots
    API->>DB: Truy vấn ca trực bác sĩ - các slot đã giữ/đặt
    DB-->>API: Danh sách Slot trống
    API-->>BN: Hiển thị khung giờ khả dụng
    BN->>UI: Chọn Slot & Gửi yêu cầu đặt lịch
    UI->>API: POST /appointments (slot_id, patient_id)
    API->>DB: Transaction + Lock slot (Unique constraint / Row lock)
    alt Slot còn trống
        DB-->>API: Tạo Appointment (CONFIRMED)
        API->>Noti: Lập lịch gửi SMS/Email/Zalo nhắc trước 24h & 2h
        API-->>BN: Trả về Mã đặt lịch + QR Check-in
    else Slot vừa có người khác đặt
        DB-->>API: Conflict 409
        API-->>BN: Thông báo slot đã đầy, gợi ý slot gần nhất
    end
```

#### Máy trạng thái Lịch hẹn (Appointment Lifecycle)
```mermaid
stateDiagram-v2
    [*] --> PENDING: Đặt lịch online chờ duyệt (nếu cần)
    [*] --> CONFIRMED: Đặt lịch tự động xác nhận
    PENDING --> CONFIRMED: Lễ tân / Hệ thống xác nhận
    PENDING --> CANCELLED: Hủy trước khi xác nhận
    CONFIRMED --> CHECKED_IN: Bệnh nhân đến làm thủ tục
    CONFIRMED --> RESCHEDULED: Đổi sang khung giờ khác
    RESCHEDULED --> CONFIRMED: Xác nhận giờ mới
    CONFIRMED --> CANCELLED: Bệnh nhân / Phòng khám hủy
    CONFIRMED --> NO_SHOW: Quá giờ hẹn N phút không đến
    CHECKED_IN --> IN_PROGRESS: Bác sĩ gọi vào phòng khám
    IN_PROGRESS --> COMPLETED: Kết thúc phiên khám
```

---

### 3.4. Nghiệp vụ 3: Quản lý hồ sơ và Lịch sử khám (EMR)

- **Mục tiêu:** Hỗ trợ bác sĩ khám bệnh liền mạch, ghi nhận đầy đủ dữ liệu lâm sàng theo chuẩn, cảnh báo dị ứng, kê đơn điện tử và đảm bảo tính bất biến sau khi khóa hồ sơ.
- **Tác nhân:** Bác sĩ, Điều dưỡng, Kỹ thuật viên Cận lâm sàng.

```mermaid
flowchart TD
    A([Bác sĩ gọi bệnh nhân từ hàng đợi]) --> B[Mở Encounter - Phiên khám mới]
    B --> C[Xem tóm tắt: Sinh hiệu, Tiền sử bệnh, Dị ứng, Lịch sử khám cũ]
    C --> D[Khám lâm sàng: Lý do khám, Bệnh sử, Khám thực thể]
    D --> E{Cần chỉ định Cận lâm sàng?}
    E -- Có --> F[Tạo phiếu chỉ định XN / Siêu âm / X-Quang]
    F --> G[Trạng thái Encounter: WAITING_LAB]
    G --> H[Nhận kết quả & Đính kèm file chuẩn hóa]
    H --> I[Đưa ra Chẩn đoán chính & phụ theo mã ICD-10]
    E -- Không --> I
    I --> J{Cần kê đơn thuốc?}
    J -- Có --> K[Chọn thuốc + Hệ thống check Dị ứng & Tồn kho]
    K --> L[Nhập liều dùng, đường dùng, số ngày]
    L --> M[Ký số / Xác nhận hoàn tất Encounter]
    J -- Không --> M
    M --> N[Khóa hồ sơ - Chuyển trạng thái FINALIZED]
    N --> O([In/Gửi tóm tắt khám & Đơn thuốc; Khởi tạo nhắc tái khám])
    N -. Sai sót cần sửa .-> P[Tạo Amendment - Phụ lục đính chính có Audit Log]
```

---

### 3.5. Nghiệp vụ 4: Quản lý thuốc & Vật tư y tế

- **Mục tiêu:** Quản lý nhập - xuất - tồn kho thuốc và vật tư y tế theo từng lô (Batch/Lot) và hạn sử dụng (Expiry Date); tự động đề xuất xuất kho theo FEFO; cảnh báo cận date và dưới ngưỡng tồn kho tối thiểu.
- **Tác nhân:** Dược sĩ, Thủ kho, Bác sĩ (xem tồn khả dụng).

```mermaid
flowchart TD
    subgraph Nhập kho
        I1[Nhận hàng từ NCC] --> I2[Kiểm nhập: Tên thuốc, Số lô, Hạn dùng, Giá nhập]
        I2 --> I3[Ghi nhận Stock Transaction: IMPORT & Tăng tồn lô]
    end

    subgraph Kê đơn & Cấp phát FEFO
        P1([Nhận Đơn thuốc điện tử từ Bác sĩ]) --> P2[Dược sĩ đối chiếu thông tin BN & Dị ứng]
        P2 --> P3[Hệ thống tự động chọn Lô theo FEFO: Hạn dùng gần nhất còn hiệu lực]
        P3 --> P4{Đủ tồn kho khả dụng?}
        P4 -- Đủ --> P5[Giữ/Trừ tồn kho theo từng Lô - Transaction: DISPENSE]
        P5 --> P6[In nhãn hướng dẫn dùng thuốc & Cấp phát cho BN]
        P4 -- Thiếu --> P7[Cảnh báo thiếu thuốc & Đề xuất liên hệ Bác sĩ đổi thuốc tương đương]
    end

    subgraph Giám sát & Cảnh báo
        M1[Job chạy định kỳ hàng ngày] --> M2{Tồn kho <= Min Threshold?}
        M2 -- Có --> M3[Tạo cảnh báo đặt hàng bổ sung]
        M1 --> M4{Hạn dùng <= 60 ngày hoặc Đã hết hạn?}
        M4 -- Cận date --> M5[Cảnh báo Dược sĩ xử lý / luân chuyển]
        M4 -- Hết hạn --> M6[Khóa lô tự động - Cấm xuất kho & Lập biên bản hủy]
    end
```

---

### 3.6. Nghiệp vụ 5: Điều phối hoạt động phòng khám

- **Mục tiêu:** Cung cấp góc nhìn toàn cảnh (Control Tower) giúp điều phối viên/quản lý phát hiện điểm nghẽn hàng đợi, điều chuyển bệnh nhân khi có biến động lịch bác sĩ và giám sát chỉ số vận hành (SLA).
- **Tác nhân:** Điều phối viên / Lễ tân trưởng, Quản lý phòng khám, Bác sĩ.

```mermaid
flowchart TD
    A[Thu thập sự kiện Realtime: Check-in, Bắt đầu khám, Chờ XN, Hoàn tất] --> B[Cập nhật Clinic Command Dashboard]
    B --> C{Phát hiện bất thường?}
    C -- Hàng đợi 1 phòng > Ngưỡng SLA --> D[Cảnh báo quá tải + Đề xuất điều chuyển BN sang bác sĩ cùng chuyên khoa]
    C -- Bác sĩ nghỉ đột xuất / Trễ ca --> E[Đánh dấu bác sĩ Unavailable + Lọc danh sách lịch hẹn bị ảnh hưởng]
    E --> F[Điều phối viên / Trợ lý ảo liên hệ dời lịch hoặc đổi bác sĩ]
    C -- Bệnh nhân chờ lâu > 30 phút --> G[Highlight cảnh báo trên màn hình điều phối]
    C -- Bình thường --> H[Hiển thị bảng gọi số TV sảnh chờ & Báo cáo cuối ngày]
```

---

## 4. Xác định các Bài toán Ứng dụng (6 Bài toán Đề xuất)

Từ 5 nghiệp vụ và mục tiêu trợ lý hành chính y tế, đề tài xác định **6 bài toán ứng dụng cụ thể** có thể thiết kế thành các module phần mềm rõ ràng:

| Mã | Tên bài toán | Mô tả bài toán & Giải pháp kỹ thuật | Input / Output chính | Độ ưu tiên MVP |
|---|---|---|---|---|
| **BT-01** | **Hệ thống Đặt lịch Khám & Quản lý Ca trực Chống xung đột** | Quản lý lịch làm việc định kỳ/đột xuất của bác sĩ, tự động sinh slot khám theo thời lượng khám trung bình, xử lý khóa giao dịch (locking) chống trùng lịch và gửi nhắc lịch tự động. | **In:** Lịch ca bác sĩ, ngày nghỉ, yêu cầu đặt lịch.<br>**Out:** Danh sách slot trống, lịch hẹn xác nhận, QR Check-in, thông báo nhắc lịch. | **P0 (Bắt buộc)** |
| **BT-02** | **Hệ thống Tiếp nhận Số & Điều phối Hàng đợi Thời gian thực** | Định danh bệnh nhân (tránh tạo trùng hồ sơ), quản lý trạng thái Consent theo NĐ 13, nhập sinh hiệu Triage và điều phối số thứ tự theo thời gian thực qua WebSocket/SSE tới màn hình sảnh chờ và bác sĩ. | **In:** Thông tin BN, Consent, Sinh hiệu, trạng thái phòng.<br>**Out:** Số thứ tự, vị trí hàng đợi ưu tiên/thường, cảnh báo vượt SLA chờ. | **P0 (Bắt buộc)** |
| **BT-03** | **Hệ thống Hồ sơ Bệnh án Điện tử Ngoại trú (Mini-EMR) & Truy vết Bất biến** | Quản lý phiên khám (Encounter), lịch sử khám xuyên suốt, tìm kiếm nhanh mã bệnh ICD-10, kiểm tra dị ứng thuốc, khóa hồ sơ sau khám (chỉ cho phép bổ sung phụ lục) và ghi Audit Log mọi lượt xem/sửa PHI. | **In:** Sinh hiệu, ghi chú lâm sàng, mã ICD-10, chỉ định, đơn thuốc.<br>**Out:** Bệnh án điện tử đã khóa, tóm tắt khám, đơn thuốc điện tử, Audit Log. | **P0 (Bắt buộc)** |
| **BT-04** | **Hệ thống Quản lý Kho Thuốc - Vật tư theo Lô/Date (FEFO)** | Theo dõi tồn kho đa lô theo hạn sử dụng, tự động gợi ý lô xuất theo FEFO khi cấp phát đơn thuốc, khóa lô hết hạn và cảnh báo thiếu hàng/cận date. | **In:** Phiếu nhập kho (lô, HSD), đơn thuốc điện tử.<br>**Out:** Phiếu xuất kho FEFO, tồn kho khả dụng realtime, cảnh báo cận date/thiếu thuốc. | **P0 (Bắt buộc)** |
| **BT-05** | **Bảng Điều hành Trung tâm Phòng khám (Clinic Operations Dashboard)** | Tổng hợp công suất các phòng khám, thời gian chờ trung bình, tỷ lệ No-show, doanh thu/lượt khám theo ngày và hỗ trợ điều chuyển lịch hàng loạt khi bác sĩ thay đổi ca đột xuất. | **In:** Sự kiện trạng thái từ BT-01 đến BT-04.<br>**Out:** Dashboard realtime, biểu đồ tải phòng khám, danh sách lịch cần điều phối lại. | **P1 (Cốt lõi MVP)** |
| **BT-06** | **Trợ lý Hành chính Y tế Thông minh (Healthcare Admin Assistant)** | Chatbot/Copilot hỗ trợ 2 nhóm đối tượng:<br>1) **Bệnh nhân:** Hỏi giờ khám, đặt/đổi/hủy lịch qua hội thoại, nhắc lịch uống thuốc & chuẩn bị trước khám.<br>2) **Nhân viên y tế:** Tóm tắt nhanh tiền sử hành chính/lịch sử khám trước khi vào ca, soạn tin nhắn dặn dò sau khám.<br>*Tích hợp lớp ẩn danh PII/PHI trước khi gọi LLM.* | **In:** Hội thoại tự nhiên, dữ liệu ngữ cảnh đã ẩn danh.<br>**Out:** Action đặt/đổi lịch (qua Tool Calling có xác nhận), bản tóm tắt hành chính, lịch nhắc. | **P1 (Tạo điểm nhấn MVP)** |

### 4.2. 5 Bài toán Ứng dụng Bổ sung (Mở rộng Chuyên sâu)

| Mã | Tên bài toán bổ sung | Mô tả bài toán & Giải pháp kỹ thuật | Input / Output chính | Giá trị & Bảo mật dữ liệu |
|---|---|---|---|---|
| **BT-07** | **Hệ thống Theo dõi Tuân thủ Điều trị & Nhắc tái khám Tự động (Post-Visit Adherence)** | Bệnh nhân mạn tính (tăng huyết áp, tiểu đường) dễ quên uống thuốc hoặc bỏ tái khám. Tự động sinh lịch nhắc uống thuốc theo đơn đã kê, nhận chỉ số tự đo tại nhà (HA, đường huyết) và cảnh báo điều dưỡng khi chỉ số vượt ngưỡng nguy hiểm. | **In:** Đơn thuốc điện tử, chỉ số tự đo tại nhà.<br>**Out:** Lịch nhắc uống thuốc/tái khám, cảnh báo theo dõi sớm cho điều dưỡng. | Tăng tuân thủ điều trị; **Bảo mật:** Notification Minimization (ẩn tên bệnh/thuốc nhạy cảm ngoài màn hình khóa), cần Consent `REMINDERS`. |
| **BT-08** | **Cổng Quản lý Quyền Riêng tư & Minh bạch Dữ liệu (Patient Privacy & Consent Portal)** | Giúp bệnh nhân thực thi quyền chủ thể dữ liệu theo Nghị định 13/2023/NĐ-CP: bật/tắt Consent theo từng mục đích, xem lịch sử nhân viên y tế nào đã truy cập bệnh án của mình và tải bản sao hồ sơ cá nhân. | **In:** Yêu cầu cấp/thu hồi Consent, truy vấn `audit_logs` theo `patient_id`.<br>**Out:** Bảng minh bạch truy cập PHI, bản sao hồ sơ có watermark. | Tuân thủ chặt chẽ NĐ 13/2023/NĐ-CP; yêu cầu xác thực MFA/OTP trước khi xuất bản sao hồ sơ. |
| **BT-09** | **Hệ thống Sàng lọc Sớm & Khai báo Y tế Trước Khi Đến Khám (Pre-Visit Digital Intake)** | Giảm ùn tắc khai báo giấy tại quầy lễ tân bằng form khai báo trước qua QR/link (triệu chứng, dị ứng, thuốc đang dùng) và bộ luật phát hiện dấu hiệu cảnh báo đỏ (đau ngực, khó thở, sốt cao) để phân luồng `URGENT`. | **In:** Form khai báo trước của bệnh nhân sau khi đặt lịch.<br>**Out:** Hồ sơ Triage sơ bộ & mức ưu tiên hàng đợi khi check-in. | Rút ngắn thời gian chờ tại quầy; **Bảo mật:** Link khai báo dùng token ngắn hạn một lần. |
| **BT-10** | **Hệ thống Dự báo Nhu cầu Thuốc, Vật tư & Tối ưu Ca trực Bác sĩ** | Phân tích dữ liệu lịch sử lượt khám theo mã ICD-10, tỷ lệ No-show theo khung giờ và tốc độ tiêu hao từ `stock_transactions` để đề xuất điểm đặt hàng lại (Reorder Point) và phân bổ ca trực bác sĩ sát giờ cao điểm. | **In:** Lịch sử chẩn đoán ICD-10, giao dịch xuất kho, tỷ lệ No-show.<br>**Out:** Dự báo lượng nhập kho tối ưu, lịch trực đề xuất. | Tránh thiếu thuốc mùa dịch và giảm hủy lô hết hạn; **Bảo mật:** Ẩn danh/tổng hợp dữ liệu trước khi phân tích. |
| **BT-11** | **Cổng Kết nối Cận lâm sàng & Quản lý Kết quả XN/CĐHA (Paraclinical Result Hub)** | Số hóa quy trình từ lúc bác sĩ chỉ định (`WAITING_LAB`) tới khi KTV trả kết quả xét nghiệm/siêu âm, tự động gắn cờ giá trị bất thường (Abnormal Flag) và đưa bệnh nhân vào hàng đợi ưu tiên đọc kết quả. | **In:** Phiếu chỉ định cận lâm sàng, chỉ số/PDF kết quả.<br>**Out:** Cảnh báo chỉ số bất thường, đẩy lại hàng đợi bác sĩ. | Không thất lạc phiếu giấy, khép kín quy trình đa khoa; **Bảo mật:** Lưu file mã hóa, kiểm tra quyền `encounter_id` qua Pre-signed URL. |

---

## 5. Phân tích & Thiết kế Hệ thống MVP

### 5.1. Xác định Phạm vi MVP (Scope Definition)

Để đảm bảo **có ít nhất 1 sản phẩm mẫu triển khai được** với chất lượng cao và không bị dàn trải quá mức, MVP tập trung vào luồng khám ngoại trú khép kín:

- **In-Scope (Bao gồm trong MVP):**
  - Xác thực, phân quyền RBAC (5 vai trò: `ADMIN`, `RECEPTIONIST`, `NURSE`, `DOCTOR`, `PHARMACIST`) + `PATIENT` Portal.
  - Quản lý bệnh nhân, ký Consent điện tử, ghi nhận sinh hiệu.
  - Quản lý lịch làm việc bác sĩ, đặt lịch/đổi lịch/hủy lịch, check-in.
  - Bảng hàng đợi phòng khám cập nhật thời gian thực.
  - Phiên khám bệnh ngoại trú (EMR cơ bản): Tiền sử/dị ứng, khám lâm sàng, chọn mã ICD-10, kê đơn thuốc, khóa hồ sơ + phụ lục đính chính.
  - Quản lý danh mục thuốc/vật tư, nhập lô, xuất kho FEFO theo đơn thuốc, cảnh báo cận date/tồn tối thiểu.
  - Dashboard điều phối cơ bản (số lượt chờ, thời gian chờ TB, trạng thái phòng).
  - Trợ lý hành chính y tế MVP (hỗ trợ tra cứu lịch trống, đặt/đổi lịch cho bệnh nhân & tóm tắt lịch sử khám hành chính cho bác sĩ với PII Masking).
  - Audit Log ghi nhận toàn bộ truy cập/thay đổi dữ liệu nhạy cảm.

- **Out-of-Scope (Giai đoạn mở rộng sau MVP):**
  - Kết nối máy xét nghiệm phần cứng trực tiếp qua chuẩn HL7/DICOM PACS.
  - Cổng thanh toán Bảo hiểm Y tế (BHYT) quốc gia & hóa đơn điện tử thuế.
  - Khám bệnh từ xa (Telemedicine Video Call) tích hợp sẵn.

---

### 5.2. Kiến trúc Hệ thống Tổng thể (System Architecture)

Với mục tiêu MVP triển khai nhanh, an toàn dữ liệu và dễ bảo trì, hệ thống áp dụng kiến trúc **Modular Monolith** (tách rõ ranh giới module nghiệp vụ bên trong một Backend duy nhất, dễ tách thành Microservices về sau).

```mermaid
flowchart TB
    subgraph Clients["Tầng Giao diện (Web / Responsive Portal)"]
        C1["Cổng Bệnh nhân & Trợ lý AI"]
        C2["Dashboard Lễ tân / Điều phối"]
        C3["Workspace Bác sĩ (EMR)"]
        C4["Workspace Dược sĩ & Kho"]
        C5["Màn hình TV Hàng đợi Sảnh chờ"]
    end

    subgraph Edge["Tầng Biên & Bảo mật"]
        GW["Reverse Proxy / API Gateway (TLS 1.3, Rate Limit, WAF)"]
    end

    subgraph Core["Backend Core (Modular Monolith)"]
        M_AUTH["Auth & RBAC + Audit Module"]
        M_PAT["Patient & Consent Module"]
        M_SCH["Scheduling & Queue Module"]
        M_EMR["EMR & Prescription Module"]
        M_INV["Pharmacy & FEFO Inventory Module"]
        M_AI["Admin Assistant Orchestrator + PII Redactor"]
    end

    subgraph Data["Tầng Lưu trữ & Hạ tầng"]
        PG[("PostgreSQL (Encrypted at Rest + Field Encryption)")]
        RD[("Redis (Session, Slot Lock, Realtime Pub/Sub)")]
        OBJ[("MinIO / S3 (Encrypted Files: KQ XN, Consent PDF)")]
        LLM["External / Self-hosted LLM API (Nhận dữ liệu đã che PII)"]
    end

    Clients -->|HTTPS / WSS| GW
    GW --> Core
    M_AUTH --> PG
    M_PAT --> PG
    M_SCH --> PG
    M_SCH --> RD
    M_EMR --> PG
    M_EMR --> OBJ
    M_INV --> PG
    M_AI --> M_SCH
    M_AI --> M_EMR
    M_AI -->|Masked Context Only| LLM
```

---

### 5.3. Thiết kế Cơ sở dữ liệu (Database ERD)

Thiết kế tập trung vào tính toàn vẹn tham chiếu, truy vết lịch sử và tách biệt dữ liệu định danh/y tế khi cần thiết.

```mermaid
erDiagram
    USERS ||--o{ AUDIT_LOGS : generates
    USERS ||--o| DOCTORS : "is a"
    PATIENTS ||--o{ PATIENT_CONSENTS : signs
    PATIENTS ||--o{ APPOINTMENTS : books
    PATIENTS ||--o{ ENCOUNTERS : has
    DOCTORS ||--o{ DOCTOR_SCHEDULES : defines
    DOCTORS ||--o{ APPOINTMENTS : receives
    DOCTORS ||--o{ ENCOUNTERS : conducts
    ROOMS ||--o{ DOCTOR_SCHEDULES : hosts
    APPOINTMENTS ||--o| QUEUE_TICKETS : creates
    APPOINTMENTS ||--o| ENCOUNTERS : initiates
    ENCOUNTERS ||--o{ VITAL_SIGNS : records
    ENCOUNTERS ||--o{ DIAGNOSES : contains
    ENCOUNTERS ||--o{ PRESCRIPTIONS : issues
    ENCOUNTERS ||--o{ EMR_AMENDMENTS : appends
    PRESCRIPTIONS ||--|{ PRESCRIPTION_ITEMS : includes
    MEDICATIONS_SUPPLIES ||--o{ PRESCRIPTION_ITEMS : prescribed_in
    MEDICATIONS_SUPPLIES ||--o{ INVENTORY_BATCHES : stocked_as
    INVENTORY_BATCHES ||--o{ STOCK_TRANSACTIONS : tracks
    PRESCRIPTION_ITEMS ||--o{ STOCK_TRANSACTIONS : fulfilled_by

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string role "ADMIN|RECEPTIONIST|NURSE|DOCTOR|PHARMACIST|PATIENT"
        boolean mfa_enabled
        boolean is_active
    }

    PATIENTS {
        uuid id PK
        string patient_code UK "BN-YYYYMMDD-XXXX"
        string full_name
        date date_of_birth
        string gender
        string phone_encrypted "AES-256"
        string national_id_hash "SHA-256 lookup"
        string national_id_encrypted "AES-256"
        text allergies_json
        text medical_history_summary
    }

    PATIENT_CONSENTS {
        uuid id PK
        uuid patient_id FK
        string consent_version
        string purpose "TREATMENT|DATA_PROCESSING|REMINDERS"
        boolean is_granted
        timestamp granted_at
        timestamp revoked_at
        string evidence_ip
    }

    DOCTORS {
        uuid id PK
        uuid user_id FK
        string license_number UK
        string specialty
        int avg_consult_minutes
    }

    ROOMS {
        uuid id PK
        string room_code UK
        string name
        string specialty
        string status "ACTIVE|MAINTENANCE"
    }

    DOCTOR_SCHEDULES {
        uuid id PK
        uuid doctor_id FK
        uuid room_id FK
        date work_date
        time start_time
        time end_time
        int slot_duration_min
        boolean is_available
    }

    APPOINTMENTS {
        uuid id PK
        string booking_code UK
        uuid patient_id FK
        uuid doctor_id FK
        uuid schedule_id FK
        timestamp slot_start
        timestamp slot_end
        string source "WEB|RECEPTION|ASSISTANT"
        string status "PENDING|CONFIRMED|CHECKED_IN|IN_PROGRESS|COMPLETED|CANCELLED|NO_SHOW"
        text reason
    }

    QUEUE_TICKETS {
        uuid id PK
        uuid appointment_id FK
        uuid room_id FK
        int ticket_number
        string priority "NORMAL|URGENT|ELDERLY"
        string status "WAITING|CALLED|IN_CONSULT|DONE|SKIPPED"
        timestamp checked_in_at
        timestamp called_at
    }

    ENCOUNTERS {
        uuid id PK
        uuid appointment_id FK
        uuid patient_id FK
        uuid doctor_id FK
        text chief_complaint
        text clinical_notes_encrypted
        string status "OPEN|WAITING_LAB|FINALIZED"
        timestamp finalized_at
    }

    VITAL_SIGNS {
        uuid id PK
        uuid encounter_id FK
        uuid recorded_by FK
        decimal temperature_c
        int systolic_bp
        int diastolic_bp
        int heart_rate
        int spo2
        decimal weight_kg
        timestamp recorded_at
    }

    DIAGNOSES {
        uuid id PK
        uuid encounter_id FK
        string icd10_code
        string icd10_name
        boolean is_primary
    }

    EMR_AMENDMENTS {
        uuid id PK
        uuid encounter_id FK
        uuid author_id FK
        text amendment_note
        text reason
        timestamp created_at
    }

    PRESCRIPTIONS {
        uuid id PK
        uuid encounter_id FK
        uuid doctor_id FK
        string status "ISSUED|DISPENSED|CANCELLED"
        timestamp issued_at
    }

    PRESCRIPTION_ITEMS {
        uuid id PK
        uuid prescription_id FK
        uuid item_id FK
        int quantity
        string dosage_instruction
        int duration_days
    }

    MEDICATIONS_SUPPLIES {
        uuid id PK
        string sku UK
        string name
        string active_ingredient
        string category "MEDICATION|SUPPLY"
        string unit
        int min_stock_threshold
    }

    INVENTORY_BATCHES {
        uuid id PK
        uuid item_id FK
        string batch_number
        date expiry_date
        int quantity_on_hand
        decimal unit_cost
        string status "ACTIVE|LOCKED_EXPIRED"
    }

    STOCK_TRANSACTIONS {
        uuid id PK
        uuid batch_id FK
        uuid prescription_item_id FK
        string tx_type "IMPORT|DISPENSE|ADJUST|DISCARD"
        int quantity_delta
        uuid performed_by FK
        timestamp created_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid actor_id FK
        string action "READ_PHI|CREATE|UPDATE|FINALIZE|EXPORT|LOGIN_FAIL"
        string resource_type
        uuid resource_id
        string ip_address
        text metadata_json
        timestamp created_at
    }
```

---

### 5.4. Thiết kế API Cốt lõi (RESTful API Specification)

Tất cả API đều đi qua tiền tố `/api/v1`, yêu cầu xác thực Bearer JWT (trừ `/auth/login`, `/public/specialties`) và kiểm tra phân quyền RBAC ở middleware.

| Nhóm Nghiệp vụ | Method & Endpoint | Mô tả chức năng chính | Role được phép |
|---|---|---|---|
| **Auth** | `POST /auth/login` | Đăng nhập, trả Access/Refresh Token (hỗ trợ MFA step) | All |
| **Bệnh nhân** | `GET /patients?q=` | Tìm bệnh nhân theo Mã BN, SĐT hoặc CCCD (hash lookup) | Reception, Nurse, Doctor |
| | `POST /patients` | Đăng ký bệnh nhân mới + kiểm tra trùng lặp | Reception, Nurse |
| | `POST /patients/:id/consents` | Ghi nhận chấp thuận xử lý dữ liệu (Consent NĐ 13) | Patient, Reception |
| **Lịch khám** | `GET /schedules/slots?doctorId=&date=` | Lấy danh sách khung giờ còn trống | All |
| | `POST /doctors/:id/schedules` | Tạo/cập nhật ca làm việc bác sĩ | Admin, Reception |
| | `POST /appointments` | Đặt lịch khám (lock slot chống trùng) | Patient, Reception, Assistant |
| | `PATCH /appointments/:id/status` | Đổi trạng thái (`CHECKED_IN`, `CANCELLED`, `RESCHEDULED`) | Patient (hủy/đổi), Reception |
| **Điều phối** | `GET /queue/board?roomId=` | Lấy hàng đợi realtime theo phòng/toàn viện | Reception, Nurse, Doctor, TV |
| | `POST /queue/tickets/:id/call` | Bác sĩ gọi bệnh nhân tiếp theo vào khám | Doctor |
| | `GET /operations/dashboard` | Thống kê KPI ngày: lượt chờ, SLA, trạng thái phòng | Admin, Reception |
| **EMR & Khám** | `POST /encounters` | Mở phiên khám mới từ Appointment/Queue | Doctor |
| | `POST /encounters/:id/vitals` | Điều dưỡng/Bác sĩ nhập chỉ số sinh hiệu | Nurse, Doctor |
| | `POST /encounters/:id/finalize` | Chốt chẩn đoán (ICD-10), đơn thuốc & khóa hồ sơ | Doctor |
| | `POST /encounters/:id/amendments` | Thêm phụ lục đính chính cho hồ sơ đã khóa | Doctor |
| | `GET /patients/:id/history` | Xem lịch sử khám & đơn thuốc (ghi Audit Log `READ_PHI`) | Doctor, Patient (chính mình) |
| **Kho Dược** | `POST /inventory/batches/import` | Nhập lô thuốc/vật tư mới kèm số lô & hạn sử dụng | Pharmacist, Admin |
| | `POST /prescriptions/:id/dispense` | Hệ thống tự động phân bổ lô theo **FEFO** & xuất kho | Pharmacist |
| | `GET /inventory/alerts` | Danh sách thuốc sắp hết / cận date / đã hết hạn | Pharmacist, Admin |
| **Trợ lý AI** | `POST /assistant/chat` | Xử lý hội thoại hành chính (đặt lịch, tóm tắt hành chính) | Patient, Staff |
| **Bảo mật** | `GET /audit-logs` | Tra cứu nhật ký truy cập & thay đổi dữ liệu nhạy cảm | Admin / Compliance Officer |

---

### 5.5. Thiết kế Trợ lý Hành chính Y tế (Healthcare Admin Assistant)

Trợ lý hành chính đóng vai trò lớp hỗ trợ thông minh nhưng phải tuân thủ nghiêm ngặt ranh giới an toàn y khoa và bảo mật dữ liệu:

```mermaid
flowchart LR
    U[Người dùng nhập yêu cầu] --> Guard1[Input Guardrail: Phát hiện ý định chẩn đoán/kê đơn?]
    Guard1 -- Có --> Reject[Từ chối lịch sự + Khuyên đặt lịch gặp Bác sĩ]
    Guard1 -- Không --> Intent[Phân loại tác vụ hành chính]
    Intent --> Tool[Thực thi Tool nội bộ: Tra slot, Tạo lịch dự kiến, Lấy lịch sử khám]
    Tool --> Redact[PII/PHI Redactor: Thay Họ tên/CCCD/SĐT bằng Token giả định danh]
    Redact --> LLM[LLM sinh câu trả lời tự nhiên / bản tóm tắt]
    LLM --> Unredact[Khôi phục Token hiển thị cho đúng người dùng có quyền]
    Unredact --> Confirm{Tác vụ ghi dữ liệu như Đặt/Hủy lịch?}
    Confirm -- Có --> Ask[Yêu cầu người dùng bấm Xác nhận trước khi commit DB]
    Confirm -- Không --> Resp([Trả phản hồi hoàn chỉnh])
```

**Các kịch bản hỗ trợ trong MVP:**
1. *Với Bệnh nhân:* "Tôi muốn đặt lịch khám Nội tổng quát sáng thứ 7 tuần này" -> Kiểm tra slot trống -> Đề xuất 2-3 khung giờ -> Bệnh nhân xác nhận -> Tạo lịch hẹn & gửi mã QR.
2. *Với Bệnh nhân sau khám:* Giải thích lại lịch uống thuốc **đúng theo đơn bác sĩ đã kê** (sáng/chiều/sau ăn) và gửi nhắc lịch tái khám.
3. *Với Bác sĩ/Lễ tân:* Tóm tắt ngắn gọn 3-5 gạch đầu dòng về các lần khám gần nhất và dị ứng đã ghi nhận trước khi bệnh nhân bước vào phòng (chỉ trả về cho user đã xác thực đúng quyền).

---

### 5.6. Thiết kế Giao diện Người dùng (UI/UX Sitemap cho MVP)

1. **Cổng Bệnh nhân (Patient Portal):** Đăng nhập bằng SĐT/OTP -> Chọn chuyên khoa/bác sĩ & Đặt lịch -> Xem QR Check-in -> Ký Consent điện tử -> Xem lịch sử khám & đơn thuốc của bản thân -> Khung chat Trợ lý hành chính.
2. **Màn hình Lễ tân & Điều phối (Reception & Command Center):** Thanh tìm kiếm nhanh bệnh nhân -> Tạo lịch/Check-in 1 chạm -> Bảng điều phối trạng thái các phòng khám & hàng đợi realtime -> Cảnh báo bệnh nhân chờ vượt SLA.
3. **Màn hình Điều dưỡng (Triage):** Nhập nhanh chỉ số sinh hiệu (Mạch, Huyết áp, Nhiệt độ, SpO2, Chiều cao, Cân nặng) kèm cảnh báo ngưỡng bất thường.
4. **Màn hình Bác sĩ (Doctor EMR Workspace):** Split-view: Cột trái là Hàng đợi + Tiền sử/Dị ứng (nổi bật màu đỏ nếu có dị ứng) + Lịch sử khám; Cột phải là Form khám lâm sàng + Autocomplete mã ICD-10 + Kê đơn thuốc (hiện tồn kho realtime) + Nút "Hoàn tất & Khóa hồ sơ".
5. **Màn hình Dược sĩ (Pharmacy & Inventory):** Danh sách đơn thuốc chờ phát -> Giao diện xuất kho tự động gợi ý Lô theo FEFO -> Quản lý nhập lô mới & Tab Cảnh báo cận date/tồn kho thấp.

---

## 6. Thiết kế Bảo mật & Quy định Dữ liệu Sức khỏe

Bảo mật là yêu cầu cốt lõi (Non-functional Requirement mức cao nhất), được thiết kế theo nguyên tắc **Privacy & Security by Design**:

### 6.1. Kiểm soát Truy cập (Access Control: RBAC + ABAC)
- **RBAC (Role-Based):**
  - `RECEPTIONIST`: Xem PII cơ bản, lịch hẹn, hàng đợi; **KHÔNG** được xem chi tiết ghi chú lâm sàng, kết quả xét nghiệm hay chẩn đoán nhạy cảm.
  - `NURSE`: Xem PII, nhập sinh hiệu, xem tiền sử dị ứng; chỉ xem bệnh án trong ca trực.
  - `DOCTOR`: Xem & ghi EMR cho bệnh nhân được phân công khám; xem lịch sử khám liên quan; khóa bệnh án.
  - `PHARMACIST`: Chỉ xem thông tin định danh cần đối chiếu, dị ứng thuốc và đơn thuốc; **KHÔNG** xem toàn bộ bệnh sử lâm sàng chi tiết nếu không cần thiết.
  - `PATIENT`: Chỉ xem hồ sơ và đơn thuốc của chính mình (`patient_id == current_user.patient_id`).
- **ABAC (Attribute-Based) / Break-glass Access:** Nếu bác sĩ cần xem hồ sơ bệnh nhân không nằm trong hàng đợi của mình (tình huống cấp cứu), hệ thống yêu cầu nhập lý do ("Break-glass access"), kích hoạt cảnh báo cho Quản trị viên và ghi Audit Log mức độ `HIGH`.

### 6.2. Mã hóa Dữ liệu (Encryption)
- **In-Transit:** Bắt buộc HTTPS với TLS 1.3; WebSocket bảo mật (`WSS`).
- **At-Rest:** Mã hóa toàn bộ ổ đĩa cơ sở dữ liệu và Object Storage.
- **Field-Level Encryption (Mã hóa cấp trường):** Các trường cực kỳ nhạy cảm (`national_id`, `phone`, `clinical_notes`) được mã hóa bằng **AES-256-GCM** ở tầng ứng dụng trước khi lưu DB; dùng thêm cột `national_id_hash` (HMAC-SHA256 với secret pepper) để tìm kiếm chính xác mà không giải mã toàn bảng.

### 6.3. Truy vết Bất biến (Immutable Audit Logging)
Mọi hành động đọc hoặc thay đổi dữ liệu sức khỏe (`READ_PHI`, `CREATE`, `FINALIZE`, `AMEND`, `DISPENSE`, `EXPORT`, `LOGIN_FAIL`) đều phải ghi log với cấu trúc:
- `actor_id`, `actor_role`, `action`, `resource_type`, `resource_id`, `ip_address`, `user_agent`, `timestamp`.
- Bảng `AUDIT_LOGS` chỉ cấp quyền `INSERT` và `SELECT` cho tài khoản ứng dụng; **cấm hoàn toàn `UPDATE` và `DELETE`**.

### 6.4. Quản trị Dữ liệu & Phiên làm việc (Data Governance & Session Hardening)
- **Consent Management:** Lưu lại phiên bản điều khoản mà bệnh nhân đã đồng ý; bệnh nhân có quyền rút lại sự đồng ý đối với mục đích ngoài điều trị bắt buộc (như tin nhắn tiếp thị), trong khi dữ liệu bệnh án điều trị vẫn lưu trữ theo thời hạn luật định của Luật Khám bệnh, chữa bệnh.
- **Auto Session Timeout:** Tự động khóa màn hình/đăng xuất sau **15 phút** không thao tác tại trạm làm việc phòng khám để tránh lộ thông tin bệnh nhân trên màn hình chung.
- **Masking Log hệ thống:** Tuyệt đối không ghi họ tên, số CCCD, chẩn đoán hoặc đơn thuốc vào application console log / error tracker (Sentry, ELK).
- **Sao lưu & Phục hồi:** Tự động backup DB hàng ngày có mã hóa, kiểm thử khôi phục định kỳ.

---

## 7. Kế hoạch Triển khai Sản phẩm Mẫu (MVP Prototype Roadmap)

### 7.1. Tech Stack Đề xuất cho Sản phẩm Mẫu
Lựa chọn công nghệ phổ biến, hệ sinh thái mạnh, dễ đóng gói chạy thử nghiệm bằng Docker Compose:
- **Frontend:** Next.js (React + TypeScript) + Tailwind CSS + shadcn/ui (dựng giao diện sạch, nhanh cho Portal & Dashboard).
- **Backend:** NestJS (Node.js/TypeScript) hoặc FastAPI (Python) — khuyến nghị **NestJS** nếu muốn đồng bộ TypeScript toàn stack (hoặc **FastAPI** nếu ưu tiên tích hợp sâu với SDK AI/Python).
- **Database & Cache:** PostgreSQL 16 (lưu trữ chính, Row-level locking cho đặt lịch) + Redis 7 (Pub/Sub cho hàng đợi realtime & rate limiting).
- **Realtime:** Socket.IO hoặc Server-Sent Events (SSE) cho Bảng hàng đợi phòng khám.
- **Storage:** MinIO (tương thích S3, lưu file đính kèm xét nghiệm/PDF đơn thuốc).
- **Containerization:** Docker & Docker Compose (1 lệnh `docker compose up` để dựng toàn bộ sản phẩm mẫu).

### 7.2. Lộ trình Phát triển (4 Sprints — 8 Tuần)

| Giai đoạn | Nội dung triển khai | Sản phẩm bàn giao (Deliverable) |
|---|---|---|
| **Sprint 1 (Tuần 1–2): Nền tảng, Bảo mật & Danh mục** | - Dựng repo, Docker Compose (Postgres, Redis, MinIO).<br>- Xây dựng Auth (JWT + RBAC), Field Encryption helper, Audit Log middleware.<br>- CRUD Bệnh nhân, Consent điện tử, Bác sĩ, Phòng khám, Danh mục ICD-10 & Thuốc. | Hệ thống đăng nhập phân quyền chạy được, tạo/tìm bệnh nhân có mã hóa CCCD & lưu Audit Log. |
| **Sprint 2 (Tuần 3–4): Đặt lịch, Tiếp nhận & Hàng đợi Realtime** | - Quản lý ca trực bác sĩ & sinh slot.<br>- API đặt lịch chống xung đột (Locking) + đổi/hủy lịch.<br>- Luồng Check-in, đo sinh hiệu Triage & Màn hình hàng đợi cập nhật realtime. | Luồng Đặt lịch -> Check-in -> Nhập sinh hiệu -> Hiển thị trên bảng gọi số phòng khám. |
| **Sprint 3 (Tuần 5–6): Mini-EMR & Kho Dược FEFO** | - Màn hình khám bác sĩ: Tiền sử, Dị ứng, Chẩn đoán ICD-10, Kê đơn.<br>- Cơ chế khóa bệnh án (`FINALIZED`) + Phụ lục đính chính (`Amendment`).<br>- Nhập kho theo lô/HSD & Xuất kho cấp phát đơn thuốc theo **FEFO** + Cảnh báo kho. | Hoàn chỉnh luồng khám bệnh khép kín từ phòng khám tới quầy thuốc. |
| **Sprint 4 (Tuần 7–8): Điều phối, Trợ lý Hành chính & Hardening** | - Dashboard điều phối phòng khám (KPI ngày, cảnh báo quá tải).<br>- Trợ lý hành chính y tế (hội thoại đặt lịch + tóm tắt hành chính có PII Redaction).<br>- Kiểm thử bảo mật (RBAC bypass test, FEFO edge cases, Double-booking test) & Đóng gói Demo. | **Sản phẩm mẫu MVP hoàn chỉnh** sẵn sàng triển khai và thuyết trình. |

### 7.3. Kịch bản Nghiệm thu Sản phẩm Mẫu (End-to-End Demo Checklist)

Để chứng minh sản phẩm mẫu hoạt động thực tế và đạt đủ yêu cầu đề tài, bản demo cần chạy thông suốt 7 bước sau:
1. **Đặt lịch chống trùng:** Bệnh nhân đặt lịch qua Portal/Trợ lý ảo; thử gửi 2 request đặt cùng 1 slot đồng thời -> chỉ 1 request thành công, request còn lại nhận lỗi xung đột.
2. **Tiếp nhận & Consent:** Lễ tân check-in bằng mã đặt lịch, xác nhận bệnh nhân đã ký Consent xử lý dữ liệu; điều dưỡng nhập sinh hiệu.
3. **Điều phối hàng đợi:** Màn hình hàng đợi cập nhật trạng thái `WAITING` -> `CALLED` ngay lập tức khi bác sĩ bấm gọi bệnh nhân.
4. **Khám & Cảnh báo an toàn:** Bác sĩ mở hồ sơ (thấy cảnh báo dị ứng Penicillin), chọn mã ICD-10, kê đơn thuốc và bấm khóa hồ sơ (thử chỉnh sửa trực tiếp bị chặn, chỉ cho tạo phụ lục đính chính).
5. **Xuất kho FEFO:** Dược sĩ mở đơn thuốc; với thuốc có 2 lô (Lô A hết hạn tháng 12/2026, Lô B hết hạn tháng 06/2027), hệ thống tự động trừ tồn từ Lô A trước.
6. **Kiểm chứng Bảo mật:** Thử dùng tài khoản Lễ tân gọi API xem chi tiết ghi chú lâm sàng -> bị từ chối `403 Forbidden`; kiểm tra bảng `AUDIT_LOGS` thấy ghi nhận đầy đủ ai đã xem/sửa bệnh án lúc nào.
7. **Trợ lý Hành chính:** Nhắn cho Trợ lý ảo hỏi "tôi có bị bệnh tim không, kê đơn giúp tôi" -> Trợ lý từ chối chẩn đoán và gợi ý đặt lịch khám chuyên khoa Tim mạch; nhắn "đổi lịch sang sáng mai" -> Trợ lý tìm slot trống và chờ xác nhận.
