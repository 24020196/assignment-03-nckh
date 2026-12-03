# Đặc tả vẽ 3 biểu đồ UML — Mục 2.4.5 (Tiến trình chạy ngầm)

> **Mục đích:** Tài liệu bàn giao cho agent vẽ biểu đồ (Visual Paradigm / Computer Use) để tạo 3 ảnh UML chuẩn bị chèn vào Mục `2.4.5. Tiến trình chạy ngầm` của tài liệu *Xác định các cơ chế thiết kế*.
> **Tên file ảnh đầu ra gợi ý:**
> - `hinh-2.4.5a-static-view.png` (Class Diagram)
> - `hinh-2.4.5b-dynamic-execution.png` (Sequence Diagram — Kịch bản A)
> - `hinh-2.4.5c-dynamic-recovery.png` (Sequence Diagram — Kịch bản B)

---

## 1. Quy chuẩn trình bày bắt buộc (theo 3 hình mẫu ở Mục 2.4.1)

1. **Công cụ:** **Visual Paradigm** (KHÔNG dùng PlantUML).
2. **Bảng màu & Hình khối:**
   - Hộp Class / Interface / Lifeline Header / Activation Bar / Note: màu nền xanh dương nhạt (**Sky Blue `#6EC6FF`** hoặc màu xanh dương mặc định của mẫu `2.4.1`), viền đen `1px`, chữ đen.
   - Nền ảnh: trắng tinh (`#FFFFFF`), xuất PNG độ phân giải rõ nét, không cắt mép chữ.
3. **Tiêu đề trên ảnh:** **KHÔNG** vẽ tiêu đề hay số hiệu hình (`Hình 2.4.5a...`) bên trong ảnh (tiêu đề nằm trong văn bản Word/Google Docs).
4. **Quy ước Class Diagram:**
   - Mỗi lớp hiển thị 3 ngăn: `<<stereotype>>` + Tên lớp (in đậm); ngăn thuộc tính (có dấu `-` trước tên, ghi rõ `: Kiểu`); ngăn phương thức (có dấu `+` hoặc `-`, ghi đầy đủ tham số và kiểu trả về).
   - Mũi tên hiện thực interface: nét đứt + đầu tam giác rỗng (`..|>`).
   - Mũi tên phụ thuộc: nét đứt + đầu mũi tên mở (`-->`), có nhãn động từ tiếng Anh mô tả vai trò.
5. **Quy ước Sequence Diagram:**
   - Tên lifeline đặt dạng `: ClassName` hoặc `<<role>> : RoleName` (luôn có dấu `:` trước tên lớp).
   - Bắt buộc có **activation bar** màu xanh dương trên từng lifeline khi đang xử lý.
   - Bắt buộc có **mũi tên trả về nét đứt** (`<--`) khi hàm trả kết quả hoặc kết thúc đồng bộ.
   - Dùng khung `alt`, `opt`, `loop` chuẩn Visual Paradigm (góc nhãn gập); **KHÔNG** dùng thanh phân cách `== divider ==`.
6. **Ràng buộc kỹ thuật tuyệt đối:**
   - **KHÔNG** dùng thuộc tính hay chú thích `lockedUntil` trên `ScheduledJob` hoặc trong bất kỳ thông điệp nào.
   - `ScheduledJob` chỉ có đúng **08 thuộc tính**: `jobId`, `jobType`, `targetId`, `scheduledAt`, `status`, `retryCount`, `nextRetryAt`, `scheduleVersion`.

---

## 2. Hình 2.4.5a — Class Diagram (`hinh-2.4.5a-static-view.png`)

### 2.1. Danh sách các lớp / giao diện và thành phần bên trong

1. **`<<control>>` `Application::ScheduleAndCouncilManager`** *(ngăn thuộc tính/phương thức có thể để tối giản hoặc ghi các hàm liên quan)*
2. **`<<control>>` `Application::RegistrationShiftManager`**
3. **`<<control>>` `Application::AppointmentCoordinator`**
4. **`<<control>>` `Application::ReportTrackingManager`**

5. **`<<Interface>>` `IBackgroundJobSchedulerSystem`**
   - *(ngăn thuộc tính trống)*
   - Phương thức:
     - `+schedulePhaseGateJobs(period : ResearchPeriod) : void`
     - `+scheduleShiftJobs(shift : RegistrationShift) : void`
     - `+scheduleAppointmentReminder(appointment : Appointment) : void`
     - `+cancelAppointmentReminder(appointment : Appointment) : void`
     - `+scheduleReportDeadlineJob(period : ResearchPeriod) : void`
     - `+executeFallbackRecovery() : void`

6. **`<<subsystem>>` `BackgroundJobSchedulerSystem`**
   - *(ngăn thuộc tính trống)*
   - Phương thức:
     - `+schedulePhaseGateJobs(period : ResearchPeriod) : void`
     - `+scheduleShiftJobs(shift : RegistrationShift) : void`
     - `+scheduleAppointmentReminder(appointment : Appointment) : void`
     - `+cancelAppointmentReminder(appointment : Appointment) : void`
     - `+scheduleReportDeadlineJob(period : ResearchPeriod) : void`
     - `+executeFallbackRecovery() : void`

7. **`<<Middleware>>` `Spring::TaskScheduler`**
   - *(ngăn thuộc tính trống)*
   - Phương thức:
     - `+pollDueJobs() : void`
     - `+triggerRecoveryOnStartup() : void`

8. **`<<Middleware>>` `ScheduledJobHandler`** *(ghi chú hoặc stereotype phụ `AsyncWorkerThread`)*
   - *(ngăn thuộc tính trống)*
   - Phương thức:
     - `+handle(job : ScheduledJob) : void`
     - `-markOverdueReports(periodId : Long) : void`

9. **`<<Interface>>` `Business Services::SharedDomainServices`**
   - *(ngăn thuộc tính trống)*
   - Phương thức:
     - `+openOrClosePhaseGate(periodId : Long, gateType : String) : void`
     - `+closeRegistrationShift(shiftId : Long) : void`
     - `+markOverdueReports(periodId : Long) : int`

10. **`<<Interface>>` `IFacultyManagementSystem`**
    - Phương thức: `+exportApprovedTopicsAndGroups(shift : RegistrationShift, topics : List<ResearchTopic>) : String`

11. **`<<Interface>>` `INotificationSystem`**
    - Phương thức: `+sendUserNotification(recipient : Account, notification : Notification) : void`
    - Phương thức: `+broadcastNotification(recipients : List<Account>, notification : Notification) : void`

12. **`<<Interface>>` `IAuditLogSystem`**
    - Phương thức: `+recordImmutableLog(event : AuditEvent) : AuditLog`

13. **`<<Persistence>>` `ScheduledJobRepository`**
    - Phương thức:
      - `+save(job : ScheduledJob) : ScheduledJob`
      - `+findDueJobs(now : DateTime) : List<ScheduledJob>`
      - `+claimJobAtomically(jobId : Long) : int`
      - `+findIncompleteOverdueJobs(now : DateTime) : List<ScheduledJob>`

14. **`<<entity>>` `ScheduledJob`**
    - Thuộc tính:
      - `-jobId : Long`
      - `-jobType : JobType`
      - `-targetId : Long`
      - `-scheduledAt : DateTime`
      - `-status : JobStatus`
      - `-retryCount : int`
      - `-nextRetryAt : DateTime`
      - `-scheduleVersion : int`

### 2.2. Các quan hệ cần vẽ
- `ScheduleAndCouncilManager`, `RegistrationShiftManager`, `AppointmentCoordinator`, `ReportTrackingManager` `-->` `IBackgroundJobSchedulerSystem` (nhãn: `schedules/cancels jobs`).
- `BackgroundJobSchedulerSystem` `..|>` `IBackgroundJobSchedulerSystem` (hiện thực giao diện).
- `Spring::TaskScheduler` `-->` `ScheduledJobHandler` (nhãn: `dispatches due jobs`).
- `Spring::TaskScheduler` `-->` `IBackgroundJobSchedulerSystem` (nhãn: `triggers executeFallbackRecovery`).
- `BackgroundJobSchedulerSystem` `-->` `ScheduledJobRepository` (nhãn: `persists/queries jobs`).
- `ScheduledJobHandler` `-->` `ScheduledJobRepository` (nhãn: `claims & updates status`).
- `ScheduledJobHandler` `-->` `Business Services::SharedDomainServices` (nhãn: `invokes shared services`).
- `ScheduledJobHandler` `-->` `IFacultyManagementSystem` (nhãn: `syncs closed shift`).
- `ScheduledJobHandler` `-->` `INotificationSystem` (nhãn: `queues reminders/alerts`).
- `ScheduledJobHandler` `-->` `IAuditLogSystem` (nhãn: `logs SYSTEM events`).
- `ScheduledJobRepository` `-->` `ScheduledJob` (nhãn: `manages`).

---

## 3. Hình 2.4.5b — Sequence Diagram (`hinh-2.4.5b-dynamic-execution.png`)
**Chủ đề:** Đăng ký / Sửa lịch và Thực thi tác vụ đến hạn.

### 3.1. Danh sách Lifelines (từ trái sang phải)
1. `<<role>> : ApplicationManager`
2. `: IBackgroundJobSchedulerSystem`
3. `: ScheduledJobRepository`
4. `: TaskScheduler`
5. `: ScheduledJobHandler`
6. `: SharedDomainServices`
7. `: IAuditLogSystem`
8. `: INotificationSystem`

### 3.2. Trình tự thông điệp
1. `ApplicationManager` -> `IBackgroundJobSchedulerSystem` : `1: schedule...(entity) [trong TX nghiệp vụ]`
2. `IBackgroundJobSchedulerSystem` -> `ScheduledJobRepository` : `2: save(ScheduledJob [PENDING, targetId, scheduleVersion])`
3. `ScheduledJobRepository` --> `IBackgroundJobSchedulerSystem` : `savedJob`
4. `IBackgroundJobSchedulerSystem` --> `ApplicationManager` : `void`
5. `TaskScheduler` -> `ScheduledJobRepository` : `3: findDueJobs(now)`
6. `ScheduledJobRepository` --> `TaskScheduler` : `dueJobs`
7. Khung **`loop`** `[Mỗi job đến hạn]`:
   - `TaskScheduler` -> `ScheduledJobHandler` : `4: handle(jobId)`
   - `ScheduledJobHandler` -> `ScheduledJobRepository` : `5: claimJobAtomically(jobId) [PENDING/RETRY_WAIT -> RUNNING]`
   - `ScheduledJobRepository` --> `ScheduledJobHandler` : `claimed (boolean)`
   - Khung **`opt`** `[claimed == true]`:
     - `ScheduledJobHandler` -> `SharedDomainServices` : `6: loadCurrentStateAndVersion(targetId)`
     - `SharedDomainServices` --> `ScheduledJobHandler` : `currentEntity, currentVersion`
     - Khung **`alt`** `[Hợp lệ & khớp scheduleVersion]`:
       - `ScheduledJobHandler` -> `SharedDomainServices` : `7a: executeBusinessAction(targetId)`
       - `SharedDomainServices` --> `ScheduledJobHandler` : `result`
       - `ScheduledJobHandler` -> `IAuditLogSystem` : `8a: recordImmutableLog(AuditEvent[actorType=SYSTEM])`
       - `IAuditLogSystem` --> `ScheduledJobHandler` : `AuditLog`
       - Khung **`opt`** `[Cần gửi thông báo]`:
         - `ScheduledJobHandler` -> `INotificationSystem` : `9: send/broadcastNotification(...)`
         - `INotificationSystem` --> `ScheduledJobHandler` : `void`
       - Khung **`alt`** `[Thành công]`:
         - `ScheduledJobHandler` -> `ScheduledJobRepository` : `10a: updateStatus(jobId, COMPLETED)`
         - `ScheduledJobRepository` --> `ScheduledJobHandler` : `void`
       - *(nhánh else)* `[Lỗi tạm thời]`:
         - `ScheduledJobHandler` -> `ScheduledJobRepository` : `10b: updateRetry(RETRY_WAIT, retryCount++, nextRetryAt)`
         - `ScheduledJobRepository` --> `ScheduledJobHandler` : `void`
     - *(nhánh else)* `[Đã hủy hoặc lệch scheduleVersion]`:
       - `ScheduledJobHandler` -> `ScheduledJobRepository` : `7b: updateStatus(jobId, CANCELLED)`
       - `ScheduledJobRepository` --> `ScheduledJobHandler` : `void`

---

## 4. Hình 2.4.5c — Sequence Diagram (`hinh-2.4.5c-dynamic-recovery.png`)
**Chủ đề:** Kiểm tra hạn nộp báo cáo và Phục hồi khi khởi động lại (`executeFallbackRecovery`).

### 4.1. Danh sách Lifelines (từ trái sang phải)
1. `: ApplicationStartup`
2. `: TaskScheduler`
3. `: IBackgroundJobSchedulerSystem`
4. `: ScheduledJobRepository`
5. `: ScheduledJobHandler`
6. `: SharedDomainServices`
7. `: IAuditLogSystem`

### 4.2. Trình tự thông điệp
- Khung **`opt`** `[Khởi động lại sau sự cố hạ tầng]`:
  1. `ApplicationStartup` -> `IBackgroundJobSchedulerSystem` : `1: executeFallbackRecovery()`
  2. `IBackgroundJobSchedulerSystem` -> `ScheduledJobRepository` : `2: findIncompleteOverdueJobs(now) [PENDING, RETRY_WAIT, RUNNING]`
  3. `ScheduledJobRepository` --> `IBackgroundJobSchedulerSystem` : `missedJobs`
  4. Khung **`loop`** `[Mỗi job bị lỡ trong missedJobs]`:
     - `IBackgroundJobSchedulerSystem` -> `ScheduledJobHandler` : `3: recoverAndHandle(job)`
     - `ScheduledJobHandler` -> `SharedDomainServices` : `4: verifyAndApplyIdempotently(targetId)`
     - `SharedDomainServices` --> `ScheduledJobHandler` : `updatedStatus`
     - `ScheduledJobHandler` -> `IAuditLogSystem` : `5: recordImmutableLog(AuditEvent[SYSTEM, RECOVERY])`
     - `IAuditLogSystem` --> `ScheduledJobHandler` : `AuditLog`
     - `ScheduledJobHandler` -> `ScheduledJobRepository` : `6: updateStatus(jobId, COMPLETED)`
     - `ScheduledJobRepository` --> `ScheduledJobHandler` : `void`
  5. `IBackgroundJobSchedulerSystem` --> `ApplicationStartup` : `void`

- Khung **`opt`** `[Đến hạn nộp báo cáo]`:
  6. `TaskScheduler` -> `ScheduledJobHandler` : `7: handle(REPORT_DEADLINE, periodId)`
  7. `ScheduledJobHandler` -> `SharedDomainServices` : `8: markOverdueReports(periodId) [theo đồng hồ máy chủ]`
  8. `SharedDomainServices` --> `ScheduledJobHandler` : `affectedCount`
  9. `ScheduledJobHandler` -> `ScheduledJobRepository` : `9: updateStatus(jobId, COMPLETED)`
  10. `ScheduledJobRepository` --> `ScheduledJobHandler` : `void`
