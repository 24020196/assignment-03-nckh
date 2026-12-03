# Đề xuất hoàn thiện Mục 2.4.5 — Tiến trình chạy ngầm

> **Tài liệu đích:** [Tài liệu về xác định các cơ chế thiết kế.docx](https://docs.google.com/document/d/15CTSiBSQESE2EzSJXzP8DPNi4uDaKQdd/edit)  
> **Cơ sở kiểm chứng:**
> - `Tài liệu về xác định các phần tử thiết kế.docx` (Mục 2.5, Mục 3)
> - `Tài liệu mô tả kiến trúc thực thi.docx` (Mục 2.13, Mục 2.15, Mục 3.2)
> - `Tài liệu mô tả kiến trúc phân tán.docx` (Mục 2.2)
> - `Một số rút kinh nghiệm khóa trước_.docx`
> - 3 hình có comment `"mẫu"` tại Mục `2.4.1` (`rId11`, `rId12`, `rId13`)

---

## 1. Nhận xét chi tiết hình hiện có (`rId24`) so với 3 hình `"mẫu"` (`rId11`, `rId12`, `rId13`)

1. **Sai lệch công cụ và phong cách trình bày:**
   - 3 hình mẫu ở Mục `2.4.1` (`rId11`, `rId12`, `rId13`) được vẽ bằng **Visual Paradigm**, dùng hộp màu xanh dương nhạt, viền đen, chữ đen, thanh kích hoạt (`activation bar`) màu xanh dương trên từng lifeline và mũi tên trả về đứt nét.
   - Hình `rId24` hiện tại của Mục `2.4.5` được vẽ bằng **PlantUML** (nền hộp xám tím `#E2E2F0`, thanh ngăn cách `== Luồng 1/2/3 ==`), thiếu toàn bộ `activation bar` và thiếu mũi tên trả về đứt nét.
2. **Thiếu biểu đồ Khung nhìn tĩnh (Static View):**
   - Mục `2.4.1` có đủ cả Class Diagram (`rId11`) lẫn các Sequence Diagram (`rId12`, `rId13`).
   - Mục `2.4.5` hiện mới có 1 Sequence Diagram (`rId24`), **thiếu hoàn toàn Hình 2.4.5a (Class Diagram)** mô tả `IBackgroundJobSchedulerSystem`, `BackgroundJobSchedulerSystem`, `ScheduledJob`, `Spring TaskScheduler`, `ScheduledJobHandler` và các lớp liên quan.
3. **Lỗi kỹ thuật & ký pháp UML trên hình `rId24`:**
   - Bước `3` và bước `8` trên `rId24` có ghi `đặt lockedUntil` và `RUNNING hết lockedUntil` — thuộc tính `lockedUntil` **không tồn tại** trong `ScheduledJob` của `Tài liệu về xác định các phần tử thiết kế.docx` (chỉ có 8 thuộc tính chuẩn).
   - Lifeline `: IAuditLogSystem / INotificationSystem` bị gộp hai giao diện vào một đối tượng; nên tách thành `: IAuditLogSystem` và `: INotificationSystem` (hoặc ghi rõ vai trò từng giao diện).
   - Việc dồn cả 3 luồng vào một Sequence Diagram khiến sơ đồ dài và dùng `== divider ==` không đúng chuẩn Visual Paradigm của mẫu `rId12`, `rId13`. Nên tách thành **Hình 2.4.5b** (Đăng ký/Sửa lịch & Thực thi tác vụ đến hạn) và **Hình 2.4.5c** (Kiểm tra hạn báo cáo & Phục hồi khi khởi động lại).

---

## 2. Nội dung văn bản & bảng chuẩn hóa cho Mục 2.4.5 (Sẵn sàng cập nhật lên Google Docs)

### 2.4.5. Tiến trình chạy ngầm

**Cơ chế phân tích:** Tiến trình chạy ngầm.

**Cơ chế thiết kế:** Scheduled Jobs, Persistent Task Execution và Recovery Mechanism.

**Cơ chế cài đặt:** `BackgroundJobSchedulerSystem`, `ScheduledJob`, Spring `TaskScheduler`, `@Scheduled`, `AsyncWorkerThread` (`ScheduledJobHandler`) và MySQL InnoDB.

#### Khung nhìn tĩnh (Static View: Background Processing)

*(Chèn Hình 2.4.5a — Class Diagram)*

Như thể hiện ở **Hình 2.4.5a**, hệ thống con `BackgroundJobSchedulerSystem` hiện thực giao diện `IBackgroundJobSchedulerSystem` nhằm đóng gói toàn bộ nghiệp vụ lập lịch và thực thi các tiến trình chạy ngầm. Mọi lịch trình được lưu trữ bền vững dưới dạng thực thể `ScheduledJob` tại tầng `Persistence` (MySQL InnoDB) với đúng 08 thuộc tính: `jobId`, `jobType`, `targetId`, `scheduledAt`, `status`, `retryCount`, `nextRetryAt` và `scheduleVersion`.

Các lớp điều khiển ở tầng `Application` (`ScheduleAndCouncilManager`, `RegistrationShiftManager`, `AppointmentCoordinator`, `ReportTrackingManager`) chỉ giao tiếp với hệ thống con thông qua giao diện `IBackgroundJobSchedulerSystem`. Khi tác vụ đến hạn, `Spring TaskScheduler` (chạy trên `TaskSchedulerThread`) kích hoạt `AsyncWorkerThread` (`ScheduledJobHandler`). Worker chỉ gọi các dịch vụ nghiệp vụ dùng chung thuộc tầng `Business Services` để truy vấn lại dữ liệu hiện hành và xử lý, tuyệt đối không gọi ngược lên các lớp Manager thuộc tầng `Application`. Tùy loại tác vụ, hệ thống con sử dụng `Persistence`, `IFacultyManagementSystem`, `INotificationSystem` và `IAuditLogSystem`.

**Bảng 2.4.5: Các operation công khai của giao diện `IBackgroundJobSchedulerSystem`**

| Operation công khai | Trách nhiệm |
| --- | --- |
| `schedulePhaseGateJobs(period : ResearchPeriod) : void` | Lưu lịch tự động mở/đóng cổng nghiệp vụ (Đề xuất, Đăng ký, Nộp báo cáo, Phúc khảo) theo `periodId` trong vòng ≤ 01 phút khi chạm mốc thời gian. |
| `scheduleShiftJobs(shift : RegistrationShift) : void` | Lưu lịch tự động mở/đóng ca đăng ký theo `shiftId`; khi ca kết thúc, kích hoạt dịch vụ kết xuất và đồng bộ dữ liệu đã chốt sang Hệ thống Quản lý Khoa qua `IFacultyManagementSystem`. |
| `scheduleAppointmentReminder(appointment : Appointment) : void` | Lưu lịch phát thông báo nhắc lịch hẹn trước 30 phút cho Sinh viên và Giảng viên hướng dẫn theo `appointmentId` của cuộc hẹn đã xác nhận. |
| `cancelAppointmentReminder(appointment : Appointment) : void` | Hủy hoặc vô hiệu hóa lịch nhắc cũ bằng cách chuyển trạng thái hủy hoặc tăng `scheduleVersion` khi cuộc hẹn bị hủy, từ chối hoặc đổi giờ. |
| `scheduleReportDeadlineJob(period : ResearchPeriod) : void` | Đăng ký tác vụ bền vững kiểm tra quá hạn nộp báo cáo theo `periodId`; khi đến hạn, worker nội bộ `markOverdueReports(periodId)` truy vấn lại dữ liệu hiện hành từ CSDL. |
| `executeFallbackRecovery() : void` | Quét các bản ghi `ScheduledJob` quá hạn chưa hoàn tất khi hệ thống khởi động lại sau sự cố hạ tầng để xử lý bù 100% mốc đóng/mở cổng, cập nhật quá hạn và thông báo bị lỡ. |

#### Khung nhìn động (Dynamic View: Scheduled Job Execution & Recovery)

*(Chèn Hình 2.4.5b — Sequence Diagram: Đăng ký/Sửa lịch và Thực thi tác vụ đến hạn)*

**Kịch bản A — Đăng ký/Sửa lịch và Thực thi tác vụ đến hạn (Hình 2.4.5b):**
1. **Đăng ký hoặc cập nhật lịch:** Khi lớp điều khiển ở tầng `Application` gọi operation tương ứng của `IBackgroundJobSchedulerSystem`, hệ thống con chỉ lưu mã định danh đối tượng (`targetId`), `jobType`, `scheduledAt`, trạng thái `PENDING` và `scheduleVersion` vào bảng `ScheduledJob` trong cùng giao dịch nghiệp vụ (hoặc tăng `scheduleVersion` / cập nhật `CANCELLED` khi sửa, hủy lịch).
2. **Nhận việc nguyên tử khi đến hạn:** `TaskSchedulerThread` (`Spring TaskScheduler`) kiểm tra định kỳ các `ScheduledJob` đến hạn và điều phối `AsyncWorkerThread` (`ScheduledJobHandler`). Worker thực hiện nhận việc nguyên tử ở tầng CSDL bằng câu lệnh cập nhật có điều kiện (`UPDATE ScheduledJob SET status = 'RUNNING' WHERE jobId = ? AND status IN ('PENDING', 'RETRY_WAIT')` hoặc khóa hàng `SELECT ... FOR UPDATE SKIP LOCKED` trên MySQL InnoDB) nhằm bảo đảm không có hai worker xử lý trùng một tác vụ.
3. **Kiểm tra phiên bản & thực thi nghiệp vụ:** Worker đối chiếu `scheduleVersion` và truy vấn lại dữ liệu hiện hành từ `Business Services` trước khi xử lý; nếu lịch đã bị hủy hoặc lệch `scheduleVersion`, tác vụ được chuyển sang `CANCELLED` và bỏ qua. Nếu hợp lệ, các thay đổi nghiệp vụ, bản ghi `IAuditLogSystem` (`actorType = SYSTEM`) và `OutboxEvent` (qua `INotificationSystem`) được commit nhất quán; sau đó cập nhật `ScheduledJob` thành `COMPLETED`. Trường hợp lỗi tạm thời (như mất kết nối dịch vụ ngoài), hệ thống cập nhật trạng thái `RETRY_WAIT`, tăng `retryCount` và tính `nextRetryAt`.

*(Chèn Hình 2.4.5c — Sequence Diagram: Kiểm tra hạn báo cáo và Phục hồi khi khởi động lại)*

**Kịch bản B — Kiểm tra hạn nộp báo cáo và Phục hồi sau sự cố (Hình 2.4.5c):**
- **Xử lý hạn nộp báo cáo:** Khi tác vụ `scheduleReportDeadlineJob` đến hạn, `ScheduledJobHandler` gọi `markOverdueReports(periodId)` để đọc lại trạng thái nộp hiện tại từ CSDL và chuyển các nhóm chưa nộp sang trạng thái quá hạn. Riêng trạng thái `"Nộp trễ hạn"` được hệ thống xác định trực tiếp theo đồng hồ máy chủ ngay tại thời điểm tiếp nhận bài nộp, không phụ thuộc vào thời điểm scheduler kích hoạt.
- **Phục hồi khi khởi động lại:** Ngay khi `ApplicationServerProcess` khởi động lại sau sự cố hạ tầng, `executeFallbackRecovery()` được kích hoạt để quét toàn bộ các bản ghi `ScheduledJob` có `scheduledAt <= now` nhưng chưa hoàn tất (bao gồm `PENDING`, `RETRY_WAIT` và các tác vụ `RUNNING` bị gián đoạn giữa chừng khi tiến trình dừng đột ngột). Worker thực hiện chạy bù tuần tự, kiểm tra lại trạng thái nghiệp vụ hiện hành để bảo đảm 100% các mốc đóng/mở cổng, cập nhật quá hạn và thông báo bị lỡ được xử lý đầy đủ mà không làm sai lệch dữ liệu. Mục tiêu đóng/mở cổng trong vòng 01 phút và cơ chế chạy bù cần được kiểm chứng bằng kịch bản kiểm thử tích hợp.

---

## 3. Đặc tả chi tiết để vẽ lại 3 biểu đồ trên Visual Paradigm (dành cho Agent Computer Use)

> **Quy chuẩn chung bắt buộc (theo 3 hình mẫu `rId11`, `rId12`, `rId13`):**
> - **Màu sắc:** Hộp màu xanh dương nhạt (`#6EC6FF` / Sky Blue), viền đen `1px`, chữ đen.
> - **Không đặt tiêu đề trên đầu ảnh** (tiêu đề và số hiệu hình nằm trong văn bản Google Docs).
> - **Font chữ:** Arial / Sans-serif rõ nét, không chèn ký hiệu `== divider ==` kiểu PlantUML.

### 3.1. Đặc tả Hình 2.4.5a — Class Diagram (`Static View: Background Processing`)

Vẽ theo bố cục phân tầng từ trên xuống giống mẫu `rId11`:

1. **Tầng `Application` (hàng trên):**
   - `<<control>>` `Application::ScheduleAndCouncilManager`
   - `<<control>>` `Application::RegistrationShiftManager`
   - `<<control>>` `Application::AppointmentCoordinator`
   - `<<control>>` `Application::ReportTrackingManager`
   *(Cả 4 lớp có mũi tên phụ thuộc đứt nét `-->` tới `IBackgroundJobSchedulerSystem` với nhãn `schedules/cancels jobs`)*.

2. **Giao diện hệ thống con & Cài đặt (giữa):**
   - `<<Interface>>` `IBackgroundJobSchedulerSystem`
     - `+schedulePhaseGateJobs(period : ResearchPeriod) : void`
     - `+scheduleShiftJobs(shift : RegistrationShift) : void`
     - `+scheduleAppointmentReminder(appointment : Appointment) : void`
     - `+cancelAppointmentReminder(appointment : Appointment) : void`
     - `+scheduleReportDeadlineJob(period : ResearchPeriod) : void`
     - `+executeFallbackRecovery() : void`
   - `<<subsystem>>` `BackgroundJobSchedulerSystem` — mũi tên hiện thực (`..|>`) tới `IBackgroundJobSchedulerSystem`.
     - `+schedulePhaseGateJobs(period : ResearchPeriod) : void`
     - `+scheduleShiftJobs(shift : RegistrationShift) : void`
     - `+scheduleAppointmentReminder(appointment : Appointment) : void`
     - `+cancelAppointmentReminder(appointment : Appointment) : void`
     - `+scheduleReportDeadlineJob(period : ResearchPeriod) : void`
     - `+executeFallbackRecovery() : void`

3. **Thành phần lập lịch & Worker (`<<Middleware>>`):**
   - `<<Middleware>>` `Spring::TaskScheduler`
     - `+pollDueJobs() : void`
     - `+triggerRecoveryOnStartup() : void`
     *(Mũi tên `-->` tới `ScheduledJobHandler` nhãn `dispatches due jobs`, và `-->` tới `IBackgroundJobSchedulerSystem` nhãn `calls executeFallbackRecovery`)*.
   - `<<Middleware>>` `ScheduledJobHandler` *(chú thích `AsyncWorkerThread`)*
     - `+handle(job : ScheduledJob) : void`
     - `-markOverdueReports(periodId : Long) : void`
     *(Mũi tên `-->` tới `Business Services` nhãn `invokes shared services`; tới `INotificationSystem` nhãn `queues notifications`; tới `IAuditLogSystem` nhãn `logs system events`; tới `IFacultyManagementSystem` nhãn `triggers faculty sync`)*.

4. **Các dịch vụ & giao diện liên kết (hai bên):**
   - `<<Interface>>` `Business Services::SharedDomainServices` (đại diện dịch vụ nghiệp vụ dùng chung, không phụ thuộc ngược `Application`).
   - `<<Interface>>` `INotificationSystem`
   - `<<Interface>>` `IAuditLogSystem` (`+recordImmutableLog(event : AuditEvent) : AuditLog`)
   - `<<Interface>>` `IFacultyManagementSystem` (`+exportApprovedTopicsAndGroups(...) : String`)

5. **Tầng `Persistence` & `<<entity>>` (hàng dưới):**
   - `<<Persistence>>` `ScheduledJobRepository` *(hoặc `DBManager`)*
     - `+save(job : ScheduledJob) : ScheduledJob`
     - `+findDueJobs(now : DateTime) : List<ScheduledJob>`
     - `+claimJobAtomically(jobId : Long) : int`
     - `+findIncompleteOverdueJobs(now : DateTime) : List<ScheduledJob>`
     *(Mũi tên `-->` từ `BackgroundJobSchedulerSystem` và `ScheduledJobHandler` tới `ScheduledJobRepository`)*.
   - `<<entity>>` `ScheduledJob` *(mũi tên `-->` từ `ScheduledJobRepository`)*
     - `-jobId : Long`
     - `-jobType : JobType`
     - `-targetId : Long`
     - `-scheduledAt : DateTime`
     - `-status : JobStatus`
     - `-retryCount : int`
     - `-nextRetryAt : DateTime`
     - `-scheduleVersion : int`

---

### 3.2. Đặc tả Hình 2.4.5b — Sequence Diagram (`Đăng ký/Sửa lịch & Thực thi tác vụ đến hạn`)

Vẽ theo chuẩn Visual Paradigm mẫu `rId12`, `rId13` (có `:` trước tên lớp, có activation bar xanh dương, có return arrow đứt nét):

- **Lifelines (từ trái sang phải):**
  1. `<<role>> : ApplicationManager` *(đại diện `ScheduleAndCouncilManager` / `RegistrationShiftManager` / `AppointmentCoordinator`)*
  2. `: IBackgroundJobSchedulerSystem`
  3. `: ScheduledJobRepository`
  4. `: TaskScheduler` *(Spring `TaskScheduler`)*
  5. `: ScheduledJobHandler` *(AsyncWorkerThread)*
  6. `: SharedDomainServices` *(Business Services)*
  7. `: IAuditLogSystem`
  8. `: INotificationSystem`

- **Trình tự thông điệp:**
  1. `ApplicationManager -> IBackgroundJobSchedulerSystem`: `1: schedule...(entity) [trong TX nghiệp vụ]`
  2. `IBackgroundJobSchedulerSystem -> ScheduledJobRepository`: `2: save(ScheduledJob [PENDING, targetId, scheduleVersion])`
  3. `ScheduledJobRepository --> IBackgroundJobSchedulerSystem`: `savedJob`
  4. `IBackgroundJobSchedulerSystem --> ApplicationManager`: `void`
  5. `TaskScheduler -> ScheduledJobRepository`: `3: findDueJobs(now)`
  6. `ScheduledJobRepository --> TaskScheduler`: `dueJobs`
  7. `loop [Mỗi job đến hạn]`
     - `TaskScheduler -> ScheduledJobHandler`: `4: handle(jobId)`
     - `ScheduledJobHandler -> ScheduledJobRepository`: `5: claimJobAtomically(jobId) [PENDING/RETRY_WAIT -> RUNNING]`
     - `ScheduledJobRepository --> ScheduledJobHandler`: `claimed (boolean)`
     - `opt [claimed == true]`
       - `ScheduledJobHandler -> SharedDomainServices`: `6: loadCurrentStateAndVersion(targetId)`
       - `SharedDomainServices --> ScheduledJobHandler`: `currentEntity, currentVersion`
       - `alt [Hợp lệ & khớp scheduleVersion]`
         - `ScheduledJobHandler -> SharedDomainServices`: `7a: executeBusinessAction(targetId)`
         - `SharedDomainServices --> ScheduledJobHandler`: `result`
         - `ScheduledJobHandler -> IAuditLogSystem`: `8a: recordImmutableLog(AuditEvent[SYSTEM])`
         - `IAuditLogSystem --> ScheduledJobHandler`: `AuditLog`
         - `opt [Cần thông báo / đồng bộ]`
           - `ScheduledJobHandler -> INotificationSystem`: `9: send/broadcastNotification(...)`
           - `INotificationSystem --> ScheduledJobHandler`: `void`
         - `alt [Thành công]`
           - `ScheduledJobHandler -> ScheduledJobRepository`: `10a: updateStatus(jobId, COMPLETED)`
           - `ScheduledJobRepository --> ScheduledJobHandler`: `void`
         - `[Lỗi tạm thời]`
           - `ScheduledJobHandler -> ScheduledJobRepository`: `10b: updateRetry(RETRY_WAIT, retryCount++, nextRetryAt)`
           - `ScheduledJobRepository --> ScheduledJobHandler`: `void`
       - `[Đã hủy hoặc lệch scheduleVersion]`
         - `ScheduledJobHandler -> ScheduledJobRepository`: `7b: updateStatus(jobId, CANCELLED)`
         - `ScheduledJobRepository --> ScheduledJobHandler`: `void`

---

### 3.3. Đặc tả Hình 2.4.5c — Sequence Diagram (`Kiểm tra hạn báo cáo & Phục hồi khi khởi động lại`)

- **Lifelines (từ trái sang phải):**
  1. `: ApplicationStartup` *(hoặc `: TaskScheduler`)*
  2. `: IBackgroundJobSchedulerSystem`
  3. `: ScheduledJobRepository`
  4. `: ScheduledJobHandler`
  5. `: SharedDomainServices`
  6. `: IAuditLogSystem`

- **Trình tự thông điệp:**
  - **Khối 1 — `opt [Khởi động lại sau sự cố hạ tầng]`:**
    1. `ApplicationStartup -> IBackgroundJobSchedulerSystem`: `1: executeFallbackRecovery()`
    2. `IBackgroundJobSchedulerSystem -> ScheduledJobRepository`: `2: findIncompleteOverdueJobs(now) [PENDING, RETRY_WAIT, RUNNING]`
    3. `ScheduledJobRepository --> IBackgroundJobSchedulerSystem`: `missedJobs`
    4. `loop [Mỗi job bị lỡ trong missedJobs]`
       - `IBackgroundJobSchedulerSystem -> ScheduledJobHandler`: `3: recoverAndHandle(job)`
       - `ScheduledJobHandler -> SharedDomainServices`: `4: verifyAndApplyIdempotently(targetId)`
       - `SharedDomainServices --> ScheduledJobHandler`: `updatedStatus`
       - `ScheduledJobHandler -> IAuditLogSystem`: `5: recordImmutableLog(AuditEvent[SYSTEM, RECOVERY])`
       - `IAuditLogSystem --> ScheduledJobHandler`: `AuditLog`
       - `ScheduledJobHandler -> ScheduledJobRepository`: `6: updateStatus(jobId, COMPLETED)`
       - `ScheduledJobRepository --> ScheduledJobHandler`: `void`
    5. `IBackgroundJobSchedulerSystem --> ApplicationStartup`: `void`
  - **Khối 2 — `opt [Đến hạn nộp báo cáo]`:**
    6. `TaskScheduler -> ScheduledJobHandler`: `7: handle(REPORT_DEADLINE, periodId)`
    7. `ScheduledJobHandler -> SharedDomainServices`: `8: markOverdueReports(periodId) [theo đồng hồ máy chủ]`
    8. `SharedDomainServices --> ScheduledJobHandler`: `affectedCount`
    9. `ScheduledJobHandler -> ScheduledJobRepository`: `9: updateStatus(jobId, COMPLETED)`
    10. `ScheduledJobRepository --> ScheduledJobHandler`: `void`
