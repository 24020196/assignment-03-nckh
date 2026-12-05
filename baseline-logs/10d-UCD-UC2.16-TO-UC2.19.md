# Baseline Log 10d — Thiết kế Ca sử dụng theo từng bước tích hợp: UC 2.16 – UC 2.19

> **Phạm vi:** Hiện thực hóa thiết kế theo từng bước tích hợp (*Subsystem Interfaces → Security → Persistence & Transaction → Distribution Web API → Integrated Final Design*) kèm **100% mã PlantUML** (Sequence Diagram + VOPC liền kề) cho 4 ca sử dụng cuối cùng: **UC 2.16 (Đặt lịch hẹn)**, **UC 2.17 (Quản lý đề tài hướng dẫn)**, **UC 2.18 (Quản lý lịch hẹn)** và **UC 2.19 (Quản lý người dùng)**.
> **Quy ước chuẩn:** Theo [10-USE-CASE-DESIGN-TEMPLATE-AND-UNIFICATION.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/31edcb71-38e9-4eef-9b43-305fa4126bce/10-USE-CASE-DESIGN-TEMPLATE-AND-UNIFICATION.md).

---

## 2.16. Đặt lịch hẹn (UC 2.16)

### Bảng 2.16 — Truy vết Phân tích → Thiết kế & Cơ chế áp dụng (UC 2.16)
| Thành phần Phân tích (`04`) | Phần tử Thiết kế (`DE/DM/DA`) | Quyết định / Cơ chế tích hợp |
| :--- | :--- | :--- |
| `AppointmentForm` | `AppointmentBookingForm` (`Presentation`) | Tách riêng màn hình đặt lịch hẹn của Sinh viên (`DE Bảng 3.1`). |
| `AppointmentCoordinator` | `AppointmentCoordinator` + `AppointmentApiController` | Lấy ghi chú lịch rảnh tham khảo của GVHD, kiểm tra đầu vào, tạo `Appointment (PENDING)`. |
| `StudentAccount`, `LecturerAccount`, `Appointment` | `Account`, `Appointment` + `InteractionDB`, `UserDB` | Thay 2 lớp tài khoản con bằng `Account` + hồ sơ mở rộng (`generalScheduleNote`, `R-04`). |
| `Notification` | `INotificationSystem`, `SecurityFilterChain`, `SessionTokenStore` | `@PreAuthorize("hasRole('STUDENT')")`; phát thông báo GVHD qua `INotificationSystem.sendUserNotification` (Outbox) trong cùng `@Transactional`. *(Không gọi `IAuditLogSystem` theo `DE Bảng 3.3`.)* |

### 2.16.1. Bước 1 — Tích hợp phần tử thiết kế & Giao diện hệ thống con (`with Subsystem Interfaces`)

```plantuml
@startuml
title Hình 2.16.1a — Biểu đồ tuần tự UC 2.16 Đặt lịch hẹn (Bước 1: Giao diện hệ thống con)
autonumber
skinparam shadowing false

actor "Student" as S
participant ":AppointmentBookingForm" as Form
participant ":AppointmentCoordinator" as Coord
participant ":Account" as Lec
participant ":Appointment" as Appt
participant ":INotificationSystem" as INotif

S -> Form : viewLecturerSchedule(lecturerId)
activate Form
Form -> Coord : getLecturerScheduleNote(lecturerId)
activate Coord
Coord -> Lec : getGeneralScheduleNote()
activate Lec
Lec --> Coord : scheduleNote
deactivate Lec
Coord --> Form : scheduleNote
deactivate Coord
Form --> S : displayLecturerSchedule()

S -> Form : submitAppointmentRequest(dto)
Form -> Coord : bookAppointment(studentId, dto)
activate Coord
Coord -> Appt : createPendingAppointment(studentId, dto)
activate Appt
Appt --> Coord : appointment
deactivate Appt
Coord -> INotif : sendUserNotification(lecturerAccount, newAppointmentNotif)
activate INotif
INotif --> Coord : outboxSaved
deactivate INotif
Coord --> Form : appointment
deactivate Coord
Form --> S : displayPendingConfirmation()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.16.1b — VOPC UC 2.16 Đặt lịch hẹn (Bước 1: Giao diện hệ thống con)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentBookingForm {
  (from Presentation)
  --
  +viewLecturerSchedule(lecturerId : String) : void
  +submitAppointmentRequest(dto : AppointmentRequestDTO) : void
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +getLecturerScheduleNote(lecturerId : String) : String
  +bookAppointment(studentId : String, dto : AppointmentRequestDTO) : Appointment
}

class Account {
  (from Business Services::Domain::User)
  -accountId : String
  -fullName : String
  --
  +getGeneralScheduleNote() : String
}

class Appointment {
  (from Business Services::Domain::Interaction)
  -appointmentId : String
  -scheduledAt : DateTime
  -format : AppointmentFormatEnum
  -agenda : String
  -status : AppointmentStatusEnum
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

AppointmentBookingForm "1" --> "1" AppointmentCoordinator
AppointmentCoordinator "1" --> "0..*" Account
AppointmentCoordinator "1" --> "0..*" Appointment
AppointmentCoordinator ..> INotificationSystem
@enduml
```

### 2.16.2. Bước 2 — Tích hợp cơ chế Bảo mật (`with Security`)
- `SecurityFilterChain` + `SessionTokenStore.validate`; `@PreAuthorize("hasRole('STUDENT')")` + kiểm tra sinh viên chỉ đặt lịch với GVHD của đề tài mà mình đang tham gia.

```plantuml
@startuml
title Hình 2.16.2a — Biểu đồ tuần tự UC 2.16 Đặt lịch hẹn (Bước 2: Tích hợp Bảo mật)
autonumber
skinparam shadowing false

actor "Student" as S
participant ":AppointmentBookingForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":AppointmentCoordinator" as Coord

S -> Form : submitAppointmentRequest(dto)
activate Form
Form -> SecFilter : processRequest(cookieToken, csrfToken)
activate SecFilter
SecFilter -> TokenStore : validate(opaqueToken)
activate TokenStore
TokenStore --> SecFilter : sessionContext(studentId, STUDENT)
deactivate TokenStore
SecFilter -> Coord : bookAppointment(studentId, dto)
activate Coord
note right of Coord : @PreAuthorize("hasRole('STUDENT')")\nVerify student belongs to supervisor's topic
Coord --> SecFilter : appointment
deactivate Coord
SecFilter --> Form : response
deactivate SecFilter
Form --> S : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.16.2b — VOPC UC 2.16 Đặt lịch hẹn (Bước 2: Tích hợp Bảo mật)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentBookingForm {
  (from Presentation)
  --
  +submitAppointmentRequest(dto : AppointmentRequestDTO) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +bookAppointment(studentId : String, dto : AppointmentRequestDTO) : Appointment
}

AppointmentBookingForm "1" --> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" AppointmentCoordinator
@enduml
```

### 2.16.3. Bước 3 — Tích hợp cơ chế Lưu trữ bền vững & Giao dịch (`with Persistence & Transaction`)
- Đọc thông tin GVHD qua `UserDB.findById(lecturerId)`; trong `@Transactional`, lưu `Appointment (PENDING)` qua `InteractionDB.saveAppointment` và lưu `OutboxEvent` qua `INotificationSystem.sendUserNotification` cùng commit.

```plantuml
@startuml
title Hình 2.16.3a — Biểu đồ tuần tự UC 2.16 Đặt lịch hẹn (Bước 3: Tích hợp Persistence & Transaction)
autonumber
skinparam shadowing false

actor "Student" as S
participant ":AppointmentBookingForm" as Form
participant ":AppointmentCoordinator" as Coord
participant ":UserDB" as UserDB
participant ":InteractionDB" as InterDB
participant ":INotificationSystem" as INotif

S -> Form : submitAppointmentRequest(dto)
activate Form
Form -> Coord : bookAppointment(studentId, dto)
activate Coord
note right of Coord : @Transactional (REQUIRED)
Coord -> UserDB : findById(dto.lecturerId)
activate UserDB
UserDB --> Coord : lecturerAccount
deactivate UserDB
Coord -> InterDB : saveAppointment(pendingAppointment)
activate InterDB
InterDB --> Coord : savedAppointment
deactivate InterDB
Coord -> INotif : sendUserNotification(lecturerAccount, newAppointmentNotif)
activate INotif
INotif --> Coord : outboxSaved
deactivate INotif
Coord --> Form : savedAppointment
deactivate Coord
Form --> S : displayPendingConfirmation()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.16.3b — VOPC UC 2.16 Đặt lịch hẹn (Bước 3: Tích hợp Persistence)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentBookingForm {
  (from Presentation)
  --
  +submitAppointmentRequest(dto : AppointmentRequestDTO) : void
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +bookAppointment(studentId : String, dto : AppointmentRequestDTO) : Appointment
}

class UserDB {
  (from Business Services::Persistence)
  --
  +findById(accountId : String) : Account
}

class InteractionDB {
  (from Business Services::Persistence)
  --
  +saveAppointment(appointment : Appointment) : Appointment
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

AppointmentBookingForm "1" --> "1" AppointmentCoordinator
AppointmentCoordinator "1" --> "1" UserDB
AppointmentCoordinator "1" --> "1" InteractionDB
AppointmentCoordinator ..> INotificationSystem
@enduml
```

### 2.16.4. Bước 4 — Tích hợp cơ chế Phân tán (`with Distribution — Web API & DTO`)
- `AppointmentBookingForm` gửi `GET /api/lecturers/{lecturerId}/schedule-note` và `POST /api/appointments` (JSON `AppointmentRequestDTO`, Cookie + CSRF) tới `AppointmentApiController`.

```plantuml
@startuml
title Hình 2.16.4a — Biểu đồ tuần tự UC 2.16 Đặt lịch hẹn (Bước 4: Tích hợp Phân tán Web API)
autonumber
skinparam shadowing false

actor "Student" as S
participant ":AppointmentBookingForm" as Form
participant ":AppointmentApiController" as Api
participant ":AppointmentCoordinator" as Coord

S -> Form : submitAppointmentRequest(dto)
activate Form
Form -> Api : POST /api/appointments (AppointmentRequestDTO + Cookie + CSRF)
activate Api
Api -> Coord : bookAppointment(studentId, dto)
activate Coord
Coord --> Api : Appointment
deactivate Coord
Api --> Form : HTTP 201 Created (AppointmentDTO)
deactivate Api
Form --> S : displayPendingConfirmation()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.16.4b — VOPC UC 2.16 Đặt lịch hẹn (Bước 4: Tích hợp Phân tán Web API)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentBookingForm {
  (from Presentation)
  --
  +viewLecturerSchedule(lecturerId : String) : void
  +submitAppointmentRequest(dto : AppointmentRequestDTO) : void
}

class AppointmentApiController {
  (from Application::Web API)
  --
  +getLecturerScheduleNote(lecturerId : String) : ResponseEntity<ScheduleNoteDTO>
  +postAppointment(dto : AppointmentRequestDTO) : ResponseEntity<AppointmentDTO>
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +getLecturerScheduleNote(lecturerId : String) : String
  +bookAppointment(studentId : String, dto : AppointmentRequestDTO) : Appointment
}

AppointmentBookingForm "1" ..> "1" AppointmentApiController : HTTPS/JSON (Fetch API)
AppointmentApiController "1" --> "1" AppointmentCoordinator
@enduml
```

### 2.16.5. Bước 5 — Thiết kế cuối cùng tích hợp tất cả (`Final Integrated Design` — UC 2.16)

**Tinh chỉnh mô tả luồng sự kiện mức thiết kế:**
1. Sinh viên xem lịch rảnh tham khảo qua `GET /api/lecturers/{lecturerId}/schedule-note`, sau đó gửi `POST /api/appointments` (JSON gồm ngày, giờ, hình thức, nội dung; Cookie + CSRF) qua `SecurityFilterChain` → `AppointmentApiController` → `AppointmentCoordinator.bookAppointment`.
2. Máy chủ xác thực `@PreAuthorize("hasRole('STUDENT')")`, kiểm tra đầy đủ thông tin & thời điểm hẹn ở tương lai (thiếu thông tin trả `422`), nạp GVHD từ `UserDB`, trong `@Transactional` lưu `Appointment (PENDING)` qua `InteractionDB.saveAppointment` và gọi `INotificationSystem.sendUserNotification` gửi thông báo cho GVHD → trả `HTTP 201 Created (AppointmentDTO)`.

```plantuml
@startuml
title Hình 2.16.5a — Biểu đồ tuần tự Thiết kế cuối cùng UC 2.16: Đặt lịch hẹn (Integrated Final)
autonumber
skinparam shadowing false

actor "Student" as S
participant ":AppointmentBookingForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":AppointmentApiController" as Api
participant ":AppointmentCoordinator" as Coord
participant ":UserDB" as UserDB
participant ":InteractionDB" as InterDB
participant ":INotificationSystem" as INotif

S -> Form : submitAppointmentRequest(dto)
activate Form
Form -> SecFilter : POST /api/appointments (AppointmentRequestDTO + Cookie + CSRF)
activate SecFilter
SecFilter -> TokenStore : validate(opaqueToken)
activate TokenStore
TokenStore --> SecFilter : sessionContext(studentId, STUDENT)
deactivate TokenStore
SecFilter -> Api : postAppointment(dto)
activate Api
Api -> Coord : bookAppointment(studentId, dto)
activate Coord
note right of Coord : @PreAuthorize("hasRole('STUDENT')")\n@Transactional (REQUIRED)
alt [Missing required fields or past timestamp]
  Coord --> Api : throw ValidationException
  Api --> SecFilter : HTTP 422 Unprocessable Entity (ErrorDTO)
else [Valid appointment request]
  Coord -> UserDB : findById(dto.lecturerId)
  activate UserDB
  UserDB --> Coord : lecturerAccount
  deactivate UserDB
  Coord -> InterDB : saveAppointment(pendingAppointment)
  activate InterDB
  InterDB --> Coord : savedAppointment
  deactivate InterDB
  Coord -> INotif : sendUserNotification(lecturerAccount, newAppointmentNotif)
  activate INotif
  INotif --> Coord : outboxSaved
  deactivate INotif
  Coord --> Api : savedAppointment
  deactivate Coord
  Api --> SecFilter : HTTP 201 Created (AppointmentDTO)
  deactivate Api
end
SecFilter --> Form : response
deactivate SecFilter
Form --> S : displayBookingOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.16.5b — VOPC Thiết kế cuối cùng UC 2.16: Đặt lịch hẹn (Integrated Final)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentBookingForm {
  (from Presentation)
  --
  +viewLecturerSchedule(lecturerId : String) : void
  +submitAppointmentRequest(dto : AppointmentRequestDTO) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
}

class AppointmentApiController {
  (from Application::Web API)
  --
  +getLecturerScheduleNote(lecturerId : String) : ResponseEntity<ScheduleNoteDTO>
  +postAppointment(dto : AppointmentRequestDTO) : ResponseEntity<AppointmentDTO>
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +getLecturerScheduleNote(lecturerId : String) : String
  +bookAppointment(studentId : String, dto : AppointmentRequestDTO) : Appointment
}

class UserDB {
  (from Business Services::Persistence)
  --
  +findById(accountId : String) : Account
}

class InteractionDB {
  (from Business Services::Persistence)
  --
  +saveAppointment(appointment : Appointment) : Appointment
}

class Account {
  (from Business Services::Domain::User)
  -accountId : String
  -fullName : String
}

class Appointment {
  (from Business Services::Domain::Interaction)
  -appointmentId : String
  -studentId : String
  -lecturerId : String
  -scheduledAt : DateTime
  -format : AppointmentFormatEnum
  -agenda : String
  -status : AppointmentStatusEnum
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

AppointmentBookingForm "1" ..> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" AppointmentApiController
AppointmentApiController "1" --> "1" AppointmentCoordinator
AppointmentCoordinator "1" --> "1" UserDB
AppointmentCoordinator "1" --> "1" InteractionDB
AppointmentCoordinator ..> INotificationSystem
UserDB "1" --> "0..*" Account
InteractionDB "1" --> "0..*" Appointment
@enduml
```

---

## 2.17. Quản lý đề tài hướng dẫn (UC 2.17)

### Bảng 2.17 — Truy vết Phân tích → Thiết kế & Cơ chế áp dụng (UC 2.17)
| Thành phần Phân tích (`04`) | Phần tử Thiết kế (`DE/DM/DA`) | Quyết định / Cơ chế tích hợp |
| :--- | :--- | :--- |
| `TopicManagementForm` | `TopicSupervisionForm` (`Presentation`) | Tách riêng màn hình cập nhật đề tài đang hướng dẫn (`DE Bảng 3.1`). |
| `TopicCatalogManager` | `TopicCatalogManager` + `TopicCatalogApiController` | Kiểm tra quyền GVHD sở hữu đề tài và khóa trường cốt lõi (`isCoreLocked == true` sau khi Hội đồng đã duyệt). |
| `LecturerAccount`, `ResearchTopic`, `AuditLog` | `ResearchTopic`, `AttachmentMetadata` + `ResearchTopicDB` + `IFileSecurityAndStorageSystem`, `IAuditLogSystem` | Quét tệp tài liệu hướng dẫn đồng bộ ≤ 50 MB (`ClamAV`, `R-03`, fail-closed) và ghi `AuditLog` (`REQUIRED`). |

### 2.17.1. Bước 1 — Tích hợp phần tử thiết kế & Giao diện hệ thống con (`with Subsystem Interfaces`)

```plantuml
@startuml
title Hình 2.17.1a — Biểu đồ tuần tự UC 2.17 Quản lý đề tài hướng dẫn (Bước 1: Giao diện hệ thống con)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":TopicSupervisionForm" as Form
participant ":TopicCatalogManager" as Mgr
participant ":IFileSecurityAndStorageSystem" as IFile
participant ":ResearchTopic" as Topic
participant ":IAuditLogSystem" as IAudit

L -> Form : updateSupervisedTopic(topicId, updateInput, guidanceFile)
activate Form
Form -> Mgr : updateSupervisedTopic(lecturerId, topicId, dto, guidanceFile)
activate Mgr
opt [guidanceFile attached]
  Mgr -> IFile : uploadSecureAttachment(guidanceFile, TOPIC_DOCUMENT)
  activate IFile
  IFile --> Mgr : attachmentMetadata
  deactivate IFile
end
Mgr -> Topic : updateAllowedFields(dto, attachmentMetadata)
activate Topic
Topic --> Mgr : updatedTopic
deactivate Topic
Mgr -> IAudit : recordImmutableLog(updateTopicEvent)
activate IAudit
IAudit --> Mgr : auditLog
deactivate IAudit
Mgr --> Form : updatedTopic
deactivate Mgr
Form --> L : displayUpdateSuccess()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.17.1b — VOPC UC 2.17 Quản lý đề tài hướng dẫn (Bước 1: Giao diện hệ thống con)
skinparam classAttributeIconSize 0
skinparam shadowing false

class TopicSupervisionForm {
  (from Presentation)
  --
  +updateSupervisedTopic(topicId : String, dto : TopicUpdateDTO, guidanceFile : FileData) : void
}

class TopicCatalogManager {
  (from Application::User Activities)
  --
  +getSupervisedTopics(lecturerId : String) : List<ResearchTopic>
  +updateSupervisedTopic(lecturerId : String, topicId : String, dto : TopicUpdateDTO, file : FileData) : ResearchTopic
}

class ResearchTopic {
  (from Business Services::Domain::ResearchTopic)
  -topicId : String
  -supervisorId : String
  -isCoreLocked : boolean
  -guidanceDocFileId : String
}

interface IFileSecurityAndStorageSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +uploadSecureAttachment(file : FileData, type : AttachmentType) : AttachmentMetadata
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

TopicSupervisionForm "1" --> "1" TopicCatalogManager
TopicCatalogManager "1" --> "0..*" ResearchTopic
TopicCatalogManager ..> IFileSecurityAndStorageSystem
TopicCatalogManager ..> IAuditLogSystem
@enduml
```

### 2.17.2. Bước 2 — Tích hợp cơ chế Bảo mật (`with Security`)
- `SecurityFilterChain` + `SessionTokenStore.validate`; `@PreAuthorize("hasRole('LECTURER')")` + kiểm tra sở hữu (`topic.supervisorId == lecturerId`, vi phạm → `403` + Audit `REQUIRES_NEW`); quét tài liệu hướng dẫn đồng bộ qua `IFileSecurityAndStorageSystem` (fail-closed).

```plantuml
@startuml
title Hình 2.17.2a — Biểu đồ tuần tự UC 2.17 Quản lý đề tài hướng dẫn (Bước 2: Tích hợp Bảo mật)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":TopicSupervisionForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":TopicCatalogManager" as Mgr
participant ":IFileSecurityAndStorageSystem" as IFile
participant ":IAuditLogSystem" as IAudit

L -> Form : updateSupervisedTopic(topicId, dto, guidanceFile)
activate Form
Form -> SecFilter : processRequest(cookieToken, csrfToken)
activate SecFilter
SecFilter -> TokenStore : validate(opaqueToken)
activate TokenStore
TokenStore --> SecFilter : sessionContext(lecturerId, LECTURER)
deactivate TokenStore
SecFilter -> Mgr : updateSupervisedTopic(lecturerId, topicId, dto, guidanceFile)
activate Mgr
alt [Not supervisor of topic]
  Mgr -> IAudit : recordImmutableLog(forbiddenTopicEditEvent)
  activate IAudit
  note right of IAudit : REQUIRES_NEW
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr --> SecFilter : error403Forbidden
else [Authorized supervisor]
  opt [guidanceFile attached]
    Mgr -> IFile : uploadSecureAttachment(guidanceFile, TOPIC_DOCUMENT)
    activate IFile
    IFile --> Mgr : attachmentMetadata
    deactivate IFile
  end
  Mgr --> SecFilter : updatedTopic
  deactivate Mgr
end
SecFilter --> Form : response
deactivate SecFilter
Form --> L : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.17.2b — VOPC UC 2.17 Quản lý đề tài hướng dẫn (Bước 2: Tích hợp Bảo mật)
skinparam classAttributeIconSize 0
skinparam shadowing false

class TopicSupervisionForm {
  (from Presentation)
  --
  +updateSupervisedTopic(topicId : String, dto : TopicUpdateDTO, guidanceFile : FileData) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
}

class TopicCatalogManager {
  (from Application::User Activities)
  --
  +updateSupervisedTopic(lecturerId : String, topicId : String, dto : TopicUpdateDTO, file : FileData) : ResearchTopic
}

interface IFileSecurityAndStorageSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +uploadSecureAttachment(file : FileData, type : AttachmentType) : AttachmentMetadata
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

TopicSupervisionForm "1" --> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" TopicCatalogManager
TopicCatalogManager ..> IFileSecurityAndStorageSystem
TopicCatalogManager ..> IAuditLogSystem
@enduml
```

### 2.17.3. Bước 3 — Tích hợp cơ chế Lưu trữ bền vững & Giao dịch (`with Persistence & Transaction`)
- Nạp `ResearchTopic` từ `ResearchTopicDB.findTopicById`, kiểm tra `isCoreLocked`: nếu đã khóa trường cốt lõi mà DTO cố sửa tên/mục tiêu/chỉ tiêu thì từ chối (`422`); nếu hợp lệ thì lưu `ResearchTopicDB.saveTopic` và ghi `IAuditLogSystem` (giá trị cũ/mới) trong cùng `@Transactional`.

```plantuml
@startuml
title Hình 2.17.3a — Biểu đồ tuần tự UC 2.17 Quản lý đề tài hướng dẫn (Bước 3: Tích hợp Persistence & Transaction)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":TopicSupervisionForm" as Form
participant ":TopicCatalogManager" as Mgr
participant ":ResearchTopicDB" as TopicDB
participant ":IAuditLogSystem" as IAudit

L -> Form : updateSupervisedTopic(topicId, dto, guidanceFile)
activate Form
Form -> Mgr : updateSupervisedTopic(lecturerId, topicId, dto, guidanceFile)
activate Mgr
note right of Mgr : @Transactional (REQUIRED)
Mgr -> TopicDB : findTopicById(topicId)
activate TopicDB
TopicDB --> Mgr : topic
deactivate TopicDB
alt [topic.isCoreLocked & dto modifies core fields]
  Mgr --> Form : throw CoreFieldsLockedException
else [Allowed update]
  Mgr -> TopicDB : saveTopic(updatedTopic)
  activate TopicDB
  TopicDB --> Mgr : savedTopic
  deactivate TopicDB
  Mgr -> IAudit : recordImmutableLog(updateTopicEvent)
  activate IAudit
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr --> Form : savedTopic
end
deactivate Mgr
Form --> L : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.17.3b — VOPC UC 2.17 Quản lý đề tài hướng dẫn (Bước 3: Tích hợp Persistence)
skinparam classAttributeIconSize 0
skinparam shadowing false

class TopicSupervisionForm {
  (from Presentation)
  --
  +updateSupervisedTopic(topicId : String, dto : TopicUpdateDTO, guidanceFile : FileData) : void
}

class TopicCatalogManager {
  (from Application::User Activities)
  --
  +updateSupervisedTopic(lecturerId : String, topicId : String, dto : TopicUpdateDTO, file : FileData) : ResearchTopic
}

class ResearchTopicDB {
  (from Business Services::Persistence)
  --
  +findTopicsBySupervisor(lecturerId : String) : List<ResearchTopic>
  +findTopicById(topicId : String) : ResearchTopic
  +saveTopic(topic : ResearchTopic) : ResearchTopic
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

TopicSupervisionForm "1" --> "1" TopicCatalogManager
TopicCatalogManager "1" --> "1" ResearchTopicDB
TopicCatalogManager ..> IAuditLogSystem
@enduml
```

### 2.17.4. Bước 4 — Tích hợp cơ chế Phân tán (`with Distribution — Web API & DTO`)
- `TopicSupervisionForm` gửi `GET /api/topics/supervised` và `PUT /api/topics/{topicId}` (`multipart/form-data` + Cookie + CSRF) tới `TopicCatalogApiController`.

```plantuml
@startuml
title Hình 2.17.4a — Biểu đồ tuần tự UC 2.17 Quản lý đề tài hướng dẫn (Bước 4: Tích hợp Phân tán Web API)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":TopicSupervisionForm" as Form
participant ":TopicCatalogApiController" as Api
participant ":TopicCatalogManager" as Mgr

L -> Form : updateSupervisedTopic(topicId, dto, guidanceFile)
activate Form
Form -> Api : PUT /api/topics/{topicId} (multipart/form-data + Cookie + CSRF)
activate Api
Api -> Mgr : updateSupervisedTopic(lecturerId, topicId, topicUpdateDTO, fileData)
activate Mgr
Mgr --> Api : ResearchTopic
deactivate Mgr
Api --> Form : HTTP 200 OK (TopicDetailDTO)
deactivate Api
Form --> L : displayUpdateSuccess()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.17.4b — VOPC UC 2.17 Quản lý đề tài hướng dẫn (Bước 4: Tích hợp Phân tán Web API)
skinparam classAttributeIconSize 0
skinparam shadowing false

class TopicSupervisionForm {
  (from Presentation)
  --
  +updateSupervisedTopic(topicId : String, dto : Object, guidanceFile : File) : void
}

class TopicCatalogApiController {
  (from Application::Web API)
  --
  +getSupervisedTopics() : ResponseEntity<List<TopicSummaryDTO>>
  +putSupervisedTopic(topicId : String, dto : TopicUpdateDTO, guidanceDoc : MultipartFile) : ResponseEntity<TopicDetailDTO>
}

class TopicCatalogManager {
  (from Application::User Activities)
  --
  +getSupervisedTopics(lecturerId : String) : List<ResearchTopic>
  +updateSupervisedTopic(lecturerId : String, topicId : String, dto : TopicUpdateDTO, file : FileData) : ResearchTopic
}

TopicSupervisionForm "1" ..> "1" TopicCatalogApiController : HTTPS / multipart/form-data
TopicCatalogApiController "1" --> "1" TopicCatalogManager
@enduml
```

### 2.17.5. Bước 5 — Thiết kế cuối cùng tích hợp tất cả (`Final Integrated Design` — UC 2.17)

**Tinh chỉnh mô tả luồng sự kiện mức thiết kế:**
1. GVHD gửi `PUT /api/topics/{topicId}` (`multipart/form-data` + Cookie + CSRF) qua `SecurityFilterChain` → `TopicCatalogApiController` → `TopicCatalogManager.updateSupervisedTopic`.
2. Kiểm tra `@PreAuthorize("hasRole('LECTURER')")`, xác minh `topic.supervisorId == lecturerId` (sai trả `403` + Audit `REQUIRES_NEW`) và kiểm tra quy tắc khóa trường cốt lõi (`isCoreLocked == true` cấm sửa trường cốt lõi, vi phạm trả `422`).
3. Nếu đính kèm tài liệu hướng dẫn, quét đồng bộ qua `IFileSecurityAndStorageSystem.uploadSecureAttachment(fileData, TOPIC_DOCUMENT)` (≤ 50 MB, `ClamAV`, fail-closed).
4. Trong `@Transactional`: lưu `ResearchTopic` qua `ResearchTopicDB.saveTopic` và ghi `IAuditLogSystem.recordImmutableLog` (giá trị cũ/mới) → trả `HTTP 200 OK (TopicDetailDTO)`.

```plantuml
@startuml
title Hình 2.17.5a — Biểu đồ tuần tự Thiết kế cuối cùng UC 2.17: Quản lý đề tài hướng dẫn (Integrated Final)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":TopicSupervisionForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":TopicCatalogApiController" as Api
participant ":TopicCatalogManager" as Mgr
participant ":ResearchTopicDB" as TopicDB
participant ":IFileSecurityAndStorageSystem" as IFile
participant ":IAuditLogSystem" as IAudit

L -> Form : updateSupervisedTopic(topicId, dto, guidanceFile)
activate Form
Form -> SecFilter : PUT /api/topics/{topicId} (multipart/form-data + Cookie + CSRF)
activate SecFilter
SecFilter -> TokenStore : validate(opaqueToken)
activate TokenStore
TokenStore --> SecFilter : sessionContext(lecturerId, LECTURER)
deactivate TokenStore
SecFilter -> Api : putSupervisedTopic(topicId, dto, multipartDoc)
activate Api
Api -> Mgr : updateSupervisedTopic(lecturerId, topicId, dto, fileData)
activate Mgr
Mgr -> TopicDB : findTopicById(topicId)
activate TopicDB
TopicDB --> Mgr : topic
deactivate TopicDB
alt [topic.supervisorId != lecturerId]
  Mgr -> IAudit : recordImmutableLog(forbiddenTopicEditEvent)
  activate IAudit
  note right of IAudit : REQUIRES_NEW
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr --> Api : throw AccessDeniedException
  Api --> SecFilter : HTTP 403 Forbidden
else [topic.isCoreLocked & dto modifies core fields]
  Mgr --> Api : throw CoreFieldsLockedException
  Api --> SecFilter : HTTP 422 Unprocessable Entity (ErrorDTO)
else [Valid update]
  opt [guidanceFile attached]
    Mgr -> IFile : uploadSecureAttachment(fileData, TOPIC_DOCUMENT)
    activate IFile
    note right of IFile : Sync ClamAV scan <= 50MB (fail-closed)
    IFile --> Mgr : attachmentMetadata
    deactivate IFile
  end
  note right of Mgr : @Transactional (REQUIRED)
  Mgr -> TopicDB : saveTopic(updatedTopic)
  activate TopicDB
  TopicDB --> Mgr : savedTopic
  deactivate TopicDB
  Mgr -> IAudit : recordImmutableLog(updateTopicEvent)
  activate IAudit
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr --> Api : savedTopic
  deactivate Mgr
  Api --> SecFilter : HTTP 200 OK (TopicDetailDTO)
  deactivate Api
end
SecFilter --> Form : response
deactivate SecFilter
Form --> L : displayUpdateOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.17.5b — VOPC Thiết kế cuối cùng UC 2.17: Quản lý đề tài hướng dẫn (Integrated Final)
skinparam classAttributeIconSize 0
skinparam shadowing false

class TopicSupervisionForm {
  (from Presentation)
  --
  +updateSupervisedTopic(topicId : String, dto : Object, guidanceFile : File) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
}

class TopicCatalogApiController {
  (from Application::Web API)
  --
  +getSupervisedTopics() : ResponseEntity<List<TopicSummaryDTO>>
  +putSupervisedTopic(topicId : String, dto : TopicUpdateDTO, guidanceDoc : MultipartFile) : ResponseEntity<TopicDetailDTO>
}

class TopicCatalogManager {
  (from Application::User Activities)
  --
  +getSupervisedTopics(lecturerId : String) : List<ResearchTopic>
  +updateSupervisedTopic(lecturerId : String, topicId : String, dto : TopicUpdateDTO, file : FileData) : ResearchTopic
}

class ResearchTopicDB {
  (from Business Services::Persistence)
  --
  +findTopicsBySupervisor(lecturerId : String) : List<ResearchTopic>
  +findTopicById(topicId : String) : ResearchTopic
  +saveTopic(topic : ResearchTopic) : ResearchTopic
}

class ResearchTopic {
  (from Business Services::Domain::ResearchTopic)
  -topicId : String
  -supervisorId : String
  -isCoreLocked : boolean
  -description : String
  -guidanceDocFileId : String
}

interface IFileSecurityAndStorageSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +uploadSecureAttachment(file : FileData, type : AttachmentType) : AttachmentMetadata
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

TopicSupervisionForm "1" ..> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" TopicCatalogApiController
TopicCatalogApiController "1" --> "1" TopicCatalogManager
TopicCatalogManager "1" --> "1" ResearchTopicDB
TopicCatalogManager ..> IFileSecurityAndStorageSystem
TopicCatalogManager ..> IAuditLogSystem
ResearchTopicDB "1" --> "0..*" ResearchTopic
@enduml
```

---

## 2.18. Quản lý lịch hẹn (UC 2.18)

### Bảng 2.18 — Truy vết Phân tích → Thiết kế & Cơ chế áp dụng (UC 2.18)
| Thành phần Phân tích (`04`) | Phần tử Thiết kế (`DE/DM/DA`) | Quyết định / Cơ chế tích hợp |
| :--- | :--- | :--- |
| `AppointmentForm` | `AppointmentManagementForm` (`Presentation`) | Tách riêng màn hình duyệt/hủy lịch hẹn của GVHD (`DE Bảng 3.1`). |
| `AppointmentCoordinator` | `AppointmentCoordinator` + `AppointmentApiController` | Xác nhận (`CONFIRMED`), từ chối (`REJECTED` — bắt buộc lý do) hoặc hủy lịch đã xác nhận (`CANCELLED`). |
| `Appointment`, `Notification` + lập lịch nhắc hẹn | `Appointment` + `InteractionDB` + `IBackgroundJobSchedulerSystem`, `INotificationSystem`, `SecurityFilterChain`, `SessionTokenStore` | Xác nhận gọi `scheduleAppointmentReminder(appointment)` (nhắc trước **30 phút**); hủy lịch đã xác nhận gọi `cancelAppointmentReminder(appointment)`; phát thông báo SV qua `INotificationSystem` trong cùng `@Transactional`. |

### 2.18.1. Bước 1 — Tích hợp phần tử thiết kế & Giao diện hệ thống con (`with Subsystem Interfaces`)

```plantuml
@startuml
title Hình 2.18.1a — Biểu đồ tuần tự UC 2.18 Quản lý lịch hẹn (Bước 1: Giao diện hệ thống con)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":AppointmentManagementForm" as Form
participant ":AppointmentCoordinator" as Coord
participant ":Appointment" as Appt
participant ":IBackgroundJobSchedulerSystem" as ISched
participant ":INotificationSystem" as INotif

alt [Confirm appointment]
  L -> Form : confirmAppointment(appointmentId)
  activate Form
  Form -> Coord : confirmAppointment(lecturerId, appointmentId)
  activate Coord
  Coord -> Appt : markConfirmed()
  activate Appt
  Appt --> Coord : confirmedAppt
  deactivate Appt
  Coord -> ISched : scheduleAppointmentReminder(confirmedAppt)
  activate ISched
  note right of ISched : Reminder 30 minutes before scheduledAt
  ISched --> Coord : reminderScheduled
  deactivate ISched
  Coord -> INotif : sendUserNotification(studentAccount, confirmedApptNotif)
  activate INotif
  INotif --> Coord : outboxSaved
  deactivate INotif
  Coord --> Form : confirmedAppt
  deactivate Coord
else [Reject or Cancel with mandatory reason]
  L -> Form : rejectOrCancelAppointment(appointmentId, reason)
  Form -> Coord : rejectAppointment(lecturerId, appointmentId, reason)
  activate Coord
  Coord -> Appt : markRejectedOrCancelled(reason)
  activate Appt
  Appt --> Coord : updatedAppt
  deactivate Appt
  opt [Was previously CONFIRMED]
    Coord -> ISched : cancelAppointmentReminder(updatedAppt)
    activate ISched
    ISched --> Coord : reminderCancelled
    deactivate ISched
  end
  Coord -> INotif : sendUserNotification(studentAccount, rejectedApptNotif)
  activate INotif
  INotif --> Coord : outboxSaved
  deactivate INotif
  Coord --> Form : updatedAppt
  deactivate Coord
end
Form --> L : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.18.1b — VOPC UC 2.18 Quản lý lịch hẹn (Bước 1: Giao diện hệ thống con)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentManagementForm {
  (from Presentation)
  --
  +confirmAppointment(appointmentId : String) : void
  +rejectAppointment(appointmentId : String, reason : String) : void
  +cancelAppointment(appointmentId : String, reason : String) : void
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +getPendingAppointments(lecturerId : String) : List<Appointment>
  +confirmAppointment(lecturerId : String, appointmentId : String) : Appointment
  +rejectAppointment(lecturerId : String, appointmentId : String, reason : String) : Appointment
  +cancelAppointment(actorId : String, appointmentId : String, reason : String) : Appointment
}

class Appointment {
  (from Business Services::Domain::Interaction)
  -appointmentId : String
  -lecturerId : String
  -studentId : String
  -scheduledAt : DateTime
  -status : AppointmentStatusEnum
  -rejectionReason : String
}

interface IBackgroundJobSchedulerSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +scheduleAppointmentReminder(appointment : Appointment) : void
  +cancelAppointmentReminder(appointment : Appointment) : void
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

AppointmentManagementForm "1" --> "1" AppointmentCoordinator
AppointmentCoordinator "1" --> "0..*" Appointment
AppointmentCoordinator ..> IBackgroundJobSchedulerSystem
AppointmentCoordinator ..> INotificationSystem
@enduml
```

### 2.18.2. Bước 2 — Tích hợp cơ chế Bảo mật (`with Security`)
- `SecurityFilterChain` + `SessionTokenStore.validate`; `@PreAuthorize("hasRole('LECTURER')")` + kiểm tra sở hữu (`appointment.lecturerId == lecturerId`, vi phạm trả `403 Forbidden`).

```plantuml
@startuml
title Hình 2.18.2a — Biểu đồ tuần tự UC 2.18 Quản lý lịch hẹn (Bước 2: Tích hợp Bảo mật)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":AppointmentManagementForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":AppointmentCoordinator" as Coord

L -> Form : confirmAppointment(appointmentId)
activate Form
Form -> SecFilter : processRequest(cookieToken, csrfToken)
activate SecFilter
SecFilter -> TokenStore : validate(opaqueToken)
activate TokenStore
TokenStore --> SecFilter : sessionContext(lecturerId, LECTURER)
deactivate TokenStore
SecFilter -> Coord : confirmAppointment(lecturerId, appointmentId)
activate Coord
note right of Coord : @PreAuthorize("hasRole('LECTURER')")\nObject-level: appointment.lecturerId == lecturerId
Coord --> SecFilter : confirmedAppt
deactivate Coord
SecFilter --> Form : response
deactivate SecFilter
Form --> L : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.18.2b — VOPC UC 2.18 Quản lý lịch hẹn (Bước 2: Tích hợp Bảo mật)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentManagementForm {
  (from Presentation)
  --
  +confirmAppointment(appointmentId : String) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +confirmAppointment(lecturerId : String, appointmentId : String) : Appointment
}

AppointmentManagementForm "1" --> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" AppointmentCoordinator
@enduml
```

### 2.18.3. Bước 3 — Tích hợp cơ chế Lưu trữ bền vững & Giao dịch (`with Persistence & Transaction`)
- Trong `@Transactional`: tải `Appointment` qua `InteractionDB.findAppointmentById`, lưu trạng thái mới qua `InteractionDB.saveAppointment`, đăng ký/hủy `ScheduledJob` nhắc hẹn qua `IBackgroundJobSchedulerSystem` và lưu Outbox qua `INotificationSystem` cùng commit nguyên tử.

```plantuml
@startuml
title Hình 2.18.3a — Biểu đồ tuần tự UC 2.18 Quản lý lịch hẹn (Bước 3: Tích hợp Persistence & Transaction)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":AppointmentManagementForm" as Form
participant ":AppointmentCoordinator" as Coord
participant ":InteractionDB" as InterDB
participant ":IBackgroundJobSchedulerSystem" as ISched
participant ":INotificationSystem" as INotif

L -> Form : confirmAppointment(appointmentId)
activate Form
Form -> Coord : confirmAppointment(lecturerId, appointmentId)
activate Coord
note right of Coord : @Transactional (REQUIRED)
Coord -> InterDB : findAppointmentById(appointmentId)
activate InterDB
InterDB --> Coord : appointment
deactivate InterDB
Coord -> InterDB : saveAppointment(confirmedAppt)
activate InterDB
InterDB --> Coord : savedAppt
deactivate InterDB
Coord -> ISched : scheduleAppointmentReminder(savedAppt)
activate ISched
ISched --> Coord : reminderJobPersisted
deactivate ISched
Coord -> INotif : sendUserNotification(studentAccount, confirmedApptNotif)
activate INotif
INotif --> Coord : outboxSaved
deactivate INotif
Coord --> Form : savedAppt
deactivate Coord
Form --> L : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.18.3b — VOPC UC 2.18 Quản lý lịch hẹn (Bước 3: Tích hợp Persistence)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentManagementForm {
  (from Presentation)
  --
  +confirmAppointment(appointmentId : String) : void
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +confirmAppointment(lecturerId : String, appointmentId : String) : Appointment
}

class InteractionDB {
  (from Business Services::Persistence)
  --
  +findAppointmentById(appointmentId : String) : Appointment
  +findAppointmentsByLecturerAndStatus(lecturerId : String, status : AppointmentStatusEnum) : List<Appointment>
  +saveAppointment(appointment : Appointment) : Appointment
}

interface IBackgroundJobSchedulerSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +scheduleAppointmentReminder(appointment : Appointment) : void
  +cancelAppointmentReminder(appointment : Appointment) : void
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

AppointmentManagementForm "1" --> "1" AppointmentCoordinator
AppointmentCoordinator "1" --> "1" InteractionDB
AppointmentCoordinator ..> IBackgroundJobSchedulerSystem
AppointmentCoordinator ..> INotificationSystem
@enduml
```

### 2.18.4. Bước 4 — Tích hợp cơ chế Phân tán (`with Distribution — Web API & DTO`)
- `AppointmentManagementForm` gọi `GET /api/appointments/pending`, `POST /api/appointments/{id}/confirm`, `POST /api/appointments/{id}/reject` và `POST /api/appointments/{id}/cancel` (Cookie + CSRF) tới `AppointmentApiController`.

```plantuml
@startuml
title Hình 2.18.4a — Biểu đồ tuần tự UC 2.18 Quản lý lịch hẹn (Bước 4: Tích hợp Phân tán Web API)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":AppointmentManagementForm" as Form
participant ":AppointmentApiController" as Api
participant ":AppointmentCoordinator" as Coord

L -> Form : confirmAppointment(appointmentId)
activate Form
Form -> Api : POST /api/appointments/{id}/confirm (Cookie + CSRF)
activate Api
Api -> Coord : confirmAppointment(lecturerId, id)
activate Coord
Coord --> Api : Appointment
deactivate Coord
Api --> Form : HTTP 200 OK (AppointmentDTO)
deactivate Api
Form --> L : refreshAppointmentList()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.18.4b — VOPC UC 2.18 Quản lý lịch hẹn (Bước 4: Tích hợp Phân tán Web API)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentManagementForm {
  (from Presentation)
  --
  +confirmAppointment(appointmentId : String) : void
  +rejectAppointment(appointmentId : String, reason : String) : void
  +cancelAppointment(appointmentId : String, reason : String) : void
}

class AppointmentApiController {
  (from Application::Web API)
  --
  +getPendingAppointments() : ResponseEntity<List<AppointmentDTO>>
  +postConfirm(appointmentId : String) : ResponseEntity<AppointmentDTO>
  +postReject(appointmentId : String, req : RejectReasonDTO) : ResponseEntity<AppointmentDTO>
  +postCancel(appointmentId : String, req : CancelReasonDTO) : ResponseEntity<AppointmentDTO>
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +getPendingAppointments(lecturerId : String) : List<Appointment>
  +confirmAppointment(lecturerId : String, appointmentId : String) : Appointment
  +rejectAppointment(lecturerId : String, appointmentId : String, reason : String) : Appointment
  +cancelAppointment(actorId : String, appointmentId : String, reason : String) : Appointment
}

AppointmentManagementForm "1" ..> "1" AppointmentApiController : HTTPS/JSON (Fetch API)
AppointmentApiController "1" --> "1" AppointmentCoordinator
@enduml
```

### 2.18.5. Bước 5 — Thiết kế cuối cùng tích hợp tất cả (`Final Integrated Design` — UC 2.18)

**Tinh chỉnh mô tả luồng sự kiện mức thiết kế:**
1. GVHD gửi `POST /api/appointments/{id}/confirm` hoặc `/reject` hoặc `/cancel` (Cookie + CSRF) qua `SecurityFilterChain` → `AppointmentApiController` → `AppointmentCoordinator`.
2. Xác thực `@PreAuthorize("hasRole('LECTURER')")` và `appointment.lecturerId == lecturerId` (sai trả `403`).
3. Trong `@Transactional`:
   - **Xác nhận:** cập nhật `CONFIRMED` qua `InteractionDB.saveAppointment`, gọi `IBackgroundJobSchedulerSystem.scheduleAppointmentReminder(savedAppt)` (nhắc trước 30 phút), gửi `INotificationSystem.sendUserNotification` cho SV → `HTTP 200 OK`.
   - **Từ chối / Hủy:** bắt buộc có lý do (trống trả `422`), cập nhật `REJECTED`/`CANCELLED`, nếu trước đó là `CONFIRMED` thì gọi `IBackgroundJobSchedulerSystem.cancelAppointmentReminder(savedAppt)` (tăng `scheduleVersion`/hủy job nhắc), gửi thông báo lý do cho SV → `HTTP 200 OK`.

```plantuml
@startuml
title Hình 2.18.5a — Biểu đồ tuần tự Thiết kế cuối cùng UC 2.18: Quản lý lịch hẹn (Integrated Final)
autonumber
skinparam shadowing false

actor "Lecturer" as L
participant ":AppointmentManagementForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":AppointmentApiController" as Api
participant ":AppointmentCoordinator" as Coord
participant ":InteractionDB" as InterDB
participant ":IBackgroundJobSchedulerSystem" as ISched
participant ":INotificationSystem" as INotif

L -> Form : decideAppointment(appointmentId, action, reason)
activate Form
alt [Confirm]
  Form -> SecFilter : POST /api/appointments/{id}/confirm (Cookie + CSRF)
  activate SecFilter
  SecFilter -> TokenStore : validate(opaqueToken)
  activate TokenStore
  TokenStore --> SecFilter : sessionContext(lecturerId, LECTURER)
  deactivate TokenStore
  SecFilter -> Api : postConfirm(appointmentId)
  activate Api
  Api -> Coord : confirmAppointment(lecturerId, appointmentId)
  activate Coord
  note right of Coord : @PreAuthorize("hasRole('LECTURER')")\n@Transactional (REQUIRED)
  Coord -> InterDB : findAppointmentById(appointmentId)
  activate InterDB
  InterDB --> Coord : appt
  deactivate InterDB
  alt [appt.lecturerId != lecturerId]
    Coord --> Api : throw AccessDeniedException
    Api --> SecFilter : HTTP 403 Forbidden
  else [Authorized & PENDING]
    Coord -> InterDB : saveAppointment(confirmedAppt)
    activate InterDB
    InterDB --> Coord : savedAppt
    deactivate InterDB
    Coord -> ISched : scheduleAppointmentReminder(savedAppt)
    activate ISched
    note right of ISched : Reminder 30m before scheduledAt
    ISched --> Coord : reminderScheduled
    deactivate ISched
    Coord -> INotif : sendUserNotification(studentAccount, confirmedApptNotif)
    activate INotif
    INotif --> Coord : outboxSaved
    deactivate INotif
    Coord --> Api : savedAppt
    deactivate Coord
    Api --> SecFilter : HTTP 200 OK (AppointmentDTO)
    deactivate Api
  end
  SecFilter --> Form : response
  deactivate SecFilter
else [Reject or Cancel with mandatory reason]
  Form -> SecFilter : POST /api/appointments/{id}/reject (RejectReasonDTO + Cookie + CSRF)
  activate SecFilter
  SecFilter -> TokenStore : validate(opaqueToken)
  activate TokenStore
  TokenStore --> SecFilter : sessionContext(lecturerId, LECTURER)
  deactivate TokenStore
  SecFilter -> Api : postReject(appointmentId, req)
  activate Api
  Api -> Coord : rejectAppointment(lecturerId, appointmentId, req.reason)
  activate Coord
  alt [Reason is blank]
    Coord --> Api : throw ValidationException
    Api --> SecFilter : HTTP 422 Unprocessable Entity
  else [Valid reason & authorized]
    Coord -> InterDB : findAppointmentById(appointmentId)
    activate InterDB
    InterDB --> Coord : appt
    deactivate InterDB
    Coord -> InterDB : saveAppointment(rejectedOrCancelledAppt)
    activate InterDB
    InterDB --> Coord : savedAppt
    deactivate InterDB
    opt [appt.status == CONFIRMED]
      Coord -> ISched : cancelAppointmentReminder(savedAppt)
      activate ISched
      ISched --> Coord : reminderCancelled
      deactivate ISched
    end
    Coord -> INotif : sendUserNotification(studentAccount, rejectedApptNotif)
    activate INotif
    INotif --> Coord : outboxSaved
    deactivate INotif
    Coord --> Api : savedAppt
    deactivate Coord
    Api --> SecFilter : HTTP 200 OK (AppointmentDTO)
    deactivate Api
  end
  SecFilter --> Form : response
  deactivate SecFilter
end
Form --> L : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.18.5b — VOPC Thiết kế cuối cùng UC 2.18: Quản lý lịch hẹn (Integrated Final)
skinparam classAttributeIconSize 0
skinparam shadowing false

class AppointmentManagementForm {
  (from Presentation)
  --
  +confirmAppointment(appointmentId : String) : void
  +rejectAppointment(appointmentId : String, reason : String) : void
  +cancelAppointment(appointmentId : String, reason : String) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
}

class AppointmentApiController {
  (from Application::Web API)
  --
  +getPendingAppointments() : ResponseEntity<List<AppointmentDTO>>
  +postConfirm(appointmentId : String) : ResponseEntity<AppointmentDTO>
  +postReject(appointmentId : String, req : RejectReasonDTO) : ResponseEntity<AppointmentDTO>
  +postCancel(appointmentId : String, req : CancelReasonDTO) : ResponseEntity<AppointmentDTO>
}

class AppointmentCoordinator {
  (from Application::Student & Lecturer Activities)
  --
  +getPendingAppointments(lecturerId : String) : List<Appointment>
  +confirmAppointment(lecturerId : String, appointmentId : String) : Appointment
  +rejectAppointment(lecturerId : String, appointmentId : String, reason : String) : Appointment
  +cancelAppointment(actorId : String, appointmentId : String, reason : String) : Appointment
}

class InteractionDB {
  (from Business Services::Persistence)
  --
  +findAppointmentById(appointmentId : String) : Appointment
  +findAppointmentsByLecturerAndStatus(lecturerId : String, status : AppointmentStatusEnum) : List<Appointment>
  +saveAppointment(appointment : Appointment) : Appointment
}

class Appointment {
  (from Business Services::Domain::Interaction)
  -appointmentId : String
  -studentId : String
  -lecturerId : String
  -scheduledAt : DateTime
  -status : AppointmentStatusEnum
  -rejectionReason : String
}

interface IBackgroundJobSchedulerSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +scheduleAppointmentReminder(appointment : Appointment) : void
  +cancelAppointmentReminder(appointment : Appointment) : void
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

AppointmentManagementForm "1" ..> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" AppointmentApiController
AppointmentApiController "1" --> "1" AppointmentCoordinator
AppointmentCoordinator "1" --> "1" InteractionDB
AppointmentCoordinator ..> IBackgroundJobSchedulerSystem
AppointmentCoordinator ..> INotificationSystem
InteractionDB "1" --> "0..*" Appointment
@enduml
```

---

## 2.19. Quản lý người dùng (UC 2.19) — *UC Trọng tâm Thu hồi Phiên tức thời & Đóng SSE (`R-04`, `R-12`, `A3`)*

### Bảng 2.19 — Truy vết Phân tích → Thiết kế & Cơ chế áp dụng (UC 2.19)
| Thành phần Phân tích (`04`) | Phần tử Thiết kế (`DE/DM/DA`) | Quyết định / Cơ chế tích hợp |
| :--- | :--- | :--- |
| `AdminManagementView` | `UserAccountManagementForm` (`Presentation`) | Tách riêng màn hình quản lý tài khoản & phân quyền RBAC (`DE Bảng 3.1`). |
| `AdminAndShiftManager` | `UserAccountManager` + `UserAccountApiController` | Tách từ `AdminAndShiftManager`; bảo toàn dữ liệu lịch sử (không xóa vật lý `Account`). |
| `Account`, `AuditLog`, `Notification` | `Account`, `AccountRole`, `Role` + `UserDB` + `SessionTokenStore`, `INotificationSystem`, `IAuditLogSystem`, `SecurityFilterChain` | Cập nhật `AccountRole` (`UNIQUE(accountId, roleId)`) hoặc khóa/mở khóa tài khoản; **sau khi giao dịch DB commit**, gọi `SessionTokenStore.revokeByAccountId(accountId)` (đồng thời kích hoạt SSE Publisher đóng ngay mọi `SseEmitter` đang mở của tài khoản đó — `R-12`, `A3`). |

### 2.19.1. Bước 1 — Tích hợp phần tử thiết kế & Giao diện hệ thống con (`with Subsystem Interfaces`)

```plantuml
@startuml
title Hình 2.19.1a — Biểu đồ tuần tự UC 2.19 Quản lý người dùng (Bước 1: Giao diện hệ thống con)
autonumber
skinparam shadowing false

actor "Admin" as A
participant ":UserAccountManagementForm" as Form
participant ":UserAccountManager" as Mgr
participant ":Account" as Acc
participant ":IAuditLogSystem" as IAudit
participant ":INotificationSystem" as INotif

alt [Update RBAC roles]
  A -> Form : updateAccountRoles(accountId, roleIds)
  activate Form
  Form -> Mgr : updateRoles(adminId, accountId, roleIds)
  activate Mgr
  Mgr -> Acc : replaceRoles(roleIds)
  activate Acc
  Acc --> Mgr : updatedAccount
  deactivate Acc
  Mgr -> IAudit : recordImmutableLog(roleChangeEvent)
  activate IAudit
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr -> INotif : sendUserNotification(updatedAccount, roleUpdatedNotif)
  activate INotif
  INotif --> Mgr : outboxSaved
  deactivate INotif
  Mgr --> Form : updatedAccount
  deactivate Mgr
else [Lock or Unlock account]
  A -> Form : lockOrUnlockAccount(accountId, lockFlag, reason)
  Form -> Mgr : lockAccount(adminId, accountId, reason)
  activate Mgr
  Mgr -> Acc : changeStatusPreserveHistory(LOCKED, reason)
  activate Acc
  Acc --> Mgr : lockedAccount
  deactivate Acc
  Mgr -> IAudit : recordImmutableLog(accountLockEvent)
  activate IAudit
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr -> INotif : sendUserNotification(lockedAccount, accountStatusNotif)
  activate INotif
  INotif --> Mgr : outboxSaved
  deactivate INotif
  Mgr --> Form : lockedAccount
  deactivate Mgr
end
Form --> A : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.19.1b — VOPC UC 2.19 Quản lý người dùng (Bước 1: Giao diện hệ thống con)
skinparam classAttributeIconSize 0
skinparam shadowing false

class UserAccountManagementForm {
  (from Presentation)
  --
  +updateAccountRoles(accountId : String, roleIds : List<String>) : void
  +lockAccount(accountId : String, reason : String) : void
  +unlockAccount(accountId : String, reason : String) : void
}

class UserAccountManager {
  (from Application::Admin Activities)
  --
  +listAccounts(filter : AccountFilterDTO, page : PageRequest) : Page<AccountSummaryDTO>
  +updateRoles(adminId : String, accountId : String, roleIds : List<String>) : Account
  +lockAccount(adminId : String, accountId : String, reason : String) : Account
  +unlockAccount(adminId : String, accountId : String, reason : String) : Account
}

class Account {
  (from Business Services::Domain::User)
  -accountId : String
  -username : String
  -status : AccountStatusEnum
}

class AccountRole {
  (from Business Services::Domain::User)
  -accountId : String
  -roleId : String
}

class Role {
  (from Business Services::Domain::User)
  -roleId : String
  -roleCode : String
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

UserAccountManagementForm "1" --> "1" UserAccountManager
UserAccountManager "1" --> "0..*" Account
UserAccountManager ..> INotificationSystem
UserAccountManager ..> IAuditLogSystem
Account "1" -- "0..*" AccountRole
Role "1" -- "0..*" AccountRole
@enduml
```

### 2.19.2. Bước 2 — Tích hợp cơ chế Bảo mật (`with Security` — Thu hồi phiên tức thời & Đóng SSE `R-12`, `A3`)
- `SecurityFilterChain` + `SessionTokenStore.validate`; `@PreAuthorize("hasRole('ADMIN')")` (cấm Admin tự khóa chính tài khoản của mình hoặc gỡ vai trò `ADMIN` duy nhất).
- **Trọng tâm `R-12` & `A3`:** Ngay sau khi cập nhật vai trò hoặc khóa tài khoản được commit xuống `UserDB`, `UserAccountManager` gọi `SessionTokenStore.revokeByAccountId(accountId)` để thu hồi toàn bộ phiên đang hoạt động trên bảng phiên MySQL đồng thời kích hoạt SSE Publisher đóng ngay mọi kết nối `SseEmitter` của tài khoản đó (`401` cho mọi yêu cầu tiếp theo).

```plantuml
@startuml
title Hình 2.19.2a — Biểu đồ tuần tự UC 2.19 Quản lý người dùng (Bước 2: Tích hợp Bảo mật & Thu hồi phiên)
autonumber
skinparam shadowing false

actor "Admin" as A
participant ":UserAccountManagementForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":UserAccountManager" as Mgr
participant ":IAuditLogSystem" as IAudit

A -> Form : lockAccount(accountId, reason)
activate Form
Form -> SecFilter : processRequest(cookieToken, csrfToken)
activate SecFilter
SecFilter -> TokenStore : validate(opaqueToken)
activate TokenStore
TokenStore --> SecFilter : sessionContext(adminId, ADMIN)
deactivate TokenStore
SecFilter -> Mgr : lockAccount(adminId, accountId, reason)
activate Mgr
note right of Mgr : @PreAuthorize("hasRole('ADMIN')")\nPrevent self-lockout
Mgr -> IAudit : recordImmutableLog(accountLockEvent)
activate IAudit
IAudit --> Mgr : auditLog
deactivate IAudit
Mgr -> TokenStore : revokeByAccountId(accountId)
activate TokenStore
note right of TokenStore : Invoked AFTER DB commit:\nDeletes MySQL session rows &\nsignals SSE Publisher to close SseEmitters
TokenStore --> Mgr : sessionsRevoked
deactivate TokenStore
Mgr --> SecFilter : lockedAccount
deactivate Mgr
SecFilter --> Form : response
deactivate SecFilter
Form --> A : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.19.2b — VOPC UC 2.19 Quản lý người dùng (Bước 2: Tích hợp Bảo mật)
skinparam classAttributeIconSize 0
skinparam shadowing false

class UserAccountManagementForm {
  (from Presentation)
  --
  +lockAccount(accountId : String, reason : String) : void
  +updateAccountRoles(accountId : String, roleIds : List<String>) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
  +revokeByAccountId(accountId : String) : void
}

class UserAccountManager {
  (from Application::Admin Activities)
  --
  +updateRoles(adminId : String, accountId : String, roleIds : List<String>) : Account
  +lockAccount(adminId : String, accountId : String, reason : String) : Account
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

UserAccountManagementForm "1" --> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" UserAccountManager
UserAccountManager "1" --> "1" SessionTokenStore
UserAccountManager ..> IAuditLogSystem
@enduml
```

### 2.19.3. Bước 3 — Tích hợp cơ chế Lưu trữ bền vững & Giao dịch (`with Persistence & Transaction`)
- Trong `@Transactional`: cập nhật `UserDB.saveAccountAndRoles` (`UNIQUE(accountId, roleId)`) hoặc `UserDB.updateAccountStatus` (bảo toàn toàn bộ dữ liệu lịch sử, không `DELETE`), ghi `IAuditLogSystem` (vai trò/trạng thái cũ & mới) và `INotificationSystem` cùng commit. **Sau khi giao dịch commit (`TransactionSynchronization.afterCommit`)**, gọi `SessionTokenStore.revokeByAccountId(accountId)` để đảm bảo không thu hồi nhầm phiên nếu giao dịch bị rollback.

```plantuml
@startuml
title Hình 2.19.3a — Biểu đồ tuần tự UC 2.19 Quản lý người dùng (Bước 3: Tích hợp Persistence & Transaction)
autonumber
skinparam shadowing false

actor "Admin" as A
participant ":UserAccountManagementForm" as Form
participant ":UserAccountManager" as Mgr
participant ":UserDB" as UserDB
participant ":IAuditLogSystem" as IAudit
participant ":INotificationSystem" as INotif
participant ":SessionTokenStore" as TokenStore

A -> Form : lockAccount(accountId, reason)
activate Form
Form -> Mgr : lockAccount(adminId, accountId, reason)
activate Mgr
note right of Mgr : @Transactional (REQUIRED)
Mgr -> UserDB : findByIdForUpdate(accountId)
activate UserDB
UserDB --> Mgr : lockedAccountRow
deactivate UserDB
Mgr -> UserDB : updateAccountStatus(accountWithLockedStatus)
activate UserDB
UserDB --> Mgr : savedAccount
deactivate UserDB
Mgr -> IAudit : recordImmutableLog(accountLockEvent)
activate IAudit
IAudit --> Mgr : auditLog
deactivate IAudit
Mgr -> INotif : sendUserNotification(savedAccount, accountLockedNotif)
activate INotif
INotif --> Mgr : outboxSaved
deactivate INotif
note right of Mgr : Transaction COMMIT succeeds -> trigger afterCommit hook
Mgr -> TokenStore : revokeByAccountId(accountId)
activate TokenStore
TokenStore --> Mgr : sessionsAndSseClosed
deactivate TokenStore
Mgr --> Form : savedAccount
deactivate Mgr
Form --> A : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.19.3b — VOPC UC 2.19 Quản lý người dùng (Bước 3: Tích hợp Persistence)
skinparam classAttributeIconSize 0
skinparam shadowing false

class UserAccountManagementForm {
  (from Presentation)
  --
  +lockAccount(accountId : String, reason : String) : void
}

class UserAccountManager {
  (from Application::Admin Activities)
  --
  +updateRoles(adminId : String, accountId : String, roleIds : List<String>) : Account
  +lockAccount(adminId : String, accountId : String, reason : String) : Account
}

class UserDB {
  (from Business Services::Persistence)
  --
  +findAccountsByFilter(filter : AccountFilterDTO, page : PageRequest) : Page<Account>
  +findByIdForUpdate(accountId : String) : Account
  +saveAccountAndRoles(account : Account, roles : List<AccountRole>) : Account
  +updateAccountStatus(account : Account) : Account
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +revokeByAccountId(accountId : String) : void
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

UserAccountManagementForm "1" --> "1" UserAccountManager
UserAccountManager "1" --> "1" UserDB
UserAccountManager "1" --> "1" SessionTokenStore
UserAccountManager ..> INotificationSystem
UserAccountManager ..> IAuditLogSystem
@enduml
```

### 2.19.4. Bước 4 — Tích hợp cơ chế Phân tán (`with Distribution — Web API & DTO`)
- `UserAccountManagementForm` (trên `AdminBrowserProcess`) gửi `GET /api/admin/accounts`, `PUT /api/admin/accounts/{id}/roles`, `POST /api/admin/accounts/{id}/lock` và `POST /api/admin/accounts/{id}/unlock` (JSON + Cookie + CSRF) tới `UserAccountApiController`.

```plantuml
@startuml
title Hình 2.19.4a — Biểu đồ tuần tự UC 2.19 Quản lý người dùng (Bước 4: Tích hợp Phân tán Web API)
autonumber
skinparam shadowing false

actor "Admin" as A
participant ":UserAccountManagementForm" as Form
participant ":UserAccountApiController" as Api
participant ":UserAccountManager" as Mgr

A -> Form : lockAccount(accountId, reason)
activate Form
Form -> Api : POST /api/admin/accounts/{id}/lock (LockReasonDTO + Cookie + CSRF)
activate Api
Api -> Mgr : lockAccount(adminId, id, req.reason)
activate Mgr
Mgr --> Api : Account
deactivate Mgr
Api --> Form : HTTP 200 OK (AccountSummaryDTO)
deactivate Api
Form --> A : refreshAccountTable()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.19.4b — VOPC UC 2.19 Quản lý người dùng (Bước 4: Tích hợp Phân tán Web API)
skinparam classAttributeIconSize 0
skinparam shadowing false

class UserAccountManagementForm {
  (from Presentation)
  --
  +updateAccountRoles(accountId : String, roleIds : List<String>) : void
  +lockAccount(accountId : String, reason : String) : void
  +unlockAccount(accountId : String, reason : String) : void
}

class UserAccountApiController {
  (from Application::Web API)
  --
  +getAccounts(filter : AccountFilterDTO, page : PageRequest) : ResponseEntity<Page<AccountSummaryDTO>>
  +putAccountRoles(accountId : String, req : RoleUpdateDTO) : ResponseEntity<AccountSummaryDTO>
  +postLockAccount(accountId : String, req : LockReasonDTO) : ResponseEntity<AccountSummaryDTO>
  +postUnlockAccount(accountId : String, req : LockReasonDTO) : ResponseEntity<AccountSummaryDTO>
}

class UserAccountManager {
  (from Application::Admin Activities)
  --
  +listAccounts(filter : AccountFilterDTO, page : PageRequest) : Page<AccountSummaryDTO>
  +updateRoles(adminId : String, accountId : String, roleIds : List<String>) : Account
  +lockAccount(adminId : String, accountId : String, reason : String) : Account
  +unlockAccount(adminId : String, accountId : String, reason : String) : Account
}

UserAccountManagementForm "1" ..> "1" UserAccountApiController : HTTPS/JSON (Fetch API)
UserAccountApiController "1" --> "1" UserAccountManager
@enduml
```

### 2.19.5. Bước 5 — Thiết kế cuối cùng tích hợp tất cả (`Final Integrated Design` — UC 2.19)

**Tinh chỉnh mô tả luồng sự kiện mức thiết kế:**
1. Quản trị viên gửi `PUT /api/admin/accounts/{id}/roles` hoặc `POST /api/admin/accounts/{id}/lock` (Cookie + CSRF) qua `SecurityFilterChain` → `UserAccountApiController` → `UserAccountManager`.
2. Kiểm tra `@PreAuthorize("hasRole('ADMIN')")`, cấm tự khóa chính mình (trả `422`), yêu cầu lý do bắt buộc khi khóa/mở khóa (trống trả `422`).
3. Trong `@Transactional`: khóa bản ghi `Account` (`UserDB.findByIdForUpdate`), cập nhật vai trò (`UserDB.saveAccountAndRoles` với `UNIQUE(accountId, roleId)`) hoặc trạng thái `LOCKED`/`ACTIVE` (`UserDB.updateAccountStatus`, tuyệt đối bảo toàn dữ liệu lịch sử), ghi `IAuditLogSystem` (giá trị trước/sau) và gửi `INotificationSystem.sendUserNotification` (Outbox) cùng commit.
4. **Sau khi giao dịch commit (`afterCommit`):** gọi `SessionTokenStore.revokeByAccountId(accountId)` xóa toàn bộ phiên của tài khoản trên MySQL và phát tín hiệu để SSE Publisher đóng (`complete`) ngay mọi `SseEmitter` đang mở của tài khoản đó (`HTTP 401` cho mọi yêu cầu tiếp theo) → trả `HTTP 200 OK (AccountSummaryDTO)`.

```plantuml
@startuml
title Hình 2.19.5a — Biểu đồ tuần tự Thiết kế cuối cùng UC 2.19: Quản lý người dùng (Integrated Final)
autonumber
skinparam shadowing false

actor "Admin" as A
participant ":UserAccountManagementForm" as Form
participant ":SecurityFilterChain" as SecFilter
participant ":SessionTokenStore" as TokenStore
participant ":UserAccountApiController" as Api
participant ":UserAccountManager" as Mgr
participant ":UserDB" as UserDB
participant ":IAuditLogSystem" as IAudit
participant ":INotificationSystem" as INotif

alt [Update RBAC roles]
  A -> Form : updateAccountRoles(accountId, roleIds)
  activate Form
  Form -> SecFilter : PUT /api/admin/accounts/{id}/roles (RoleUpdateDTO + Cookie + CSRF)
  activate SecFilter
  SecFilter -> TokenStore : validate(opaqueToken)
  activate TokenStore
  TokenStore --> SecFilter : sessionContext(adminId, ADMIN)
  deactivate TokenStore
  SecFilter -> Api : putAccountRoles(accountId, req)
  activate Api
  Api -> Mgr : updateRoles(adminId, accountId, req.roleIds)
  activate Mgr
  note right of Mgr : @PreAuthorize("hasRole('ADMIN')")\n@Transactional (REQUIRED)
  Mgr -> UserDB : findByIdForUpdate(accountId)
  activate UserDB
  UserDB --> Mgr : account
  deactivate UserDB
  Mgr -> UserDB : saveAccountAndRoles(account, newAccountRoles)
  activate UserDB
  note right of UserDB : UNIQUE(accountId, roleId)
  UserDB --> Mgr : savedAccount
  deactivate UserDB
  Mgr -> IAudit : recordImmutableLog(roleChangeEvent)
  activate IAudit
  IAudit --> Mgr : auditLog
  deactivate IAudit
  Mgr -> INotif : sendUserNotification(savedAccount, roleUpdatedNotif)
  activate INotif
  INotif --> Mgr : outboxSaved
  deactivate INotif
  note right of Mgr : After DB COMMIT -> revoke sessions & close SSE
  Mgr -> TokenStore : revokeByAccountId(accountId)
  activate TokenStore
  TokenStore --> Mgr : sessionsAndSseClosed
  deactivate TokenStore
  Mgr --> Api : savedAccount
  deactivate Mgr
  Api --> SecFilter : HTTP 200 OK (AccountSummaryDTO)
  deactivate Api
  SecFilter --> Form : response
  deactivate SecFilter
else [Lock account]
  A -> Form : lockAccount(accountId, reason)
  Form -> SecFilter : POST /api/admin/accounts/{id}/lock (LockReasonDTO + Cookie + CSRF)
  activate SecFilter
  SecFilter -> TokenStore : validate(opaqueToken)
  activate TokenStore
  TokenStore --> SecFilter : sessionContext(adminId, ADMIN)
  deactivate TokenStore
  SecFilter -> Api : postLockAccount(accountId, req)
  activate Api
  Api -> Mgr : lockAccount(adminId, accountId, req.reason)
  activate Mgr
  alt [Self-lock OR blank reason]
    Mgr --> Api : throw ValidationException
    Api --> SecFilter : HTTP 422 Unprocessable Entity (ErrorDTO)
  else [Valid lock]
    note right of Mgr : @Transactional (REQUIRED)
    Mgr -> UserDB : findByIdForUpdate(accountId)
    activate UserDB
    UserDB --> Mgr : account
    deactivate UserDB
    Mgr -> UserDB : updateAccountStatus(lockedAccount)
    activate UserDB
    note right of UserDB : Preserve all historical research & audit records
    UserDB --> Mgr : savedAccount
    deactivate UserDB
    Mgr -> IAudit : recordImmutableLog(accountLockEvent)
    activate IAudit
    IAudit --> Mgr : auditLog
    deactivate IAudit
    Mgr -> INotif : sendUserNotification(savedAccount, accountLockedNotif)
    activate INotif
    INotif --> Mgr : outboxSaved
    deactivate INotif
    note right of Mgr : After DB COMMIT -> revoke sessions & close SSE
    Mgr -> TokenStore : revokeByAccountId(accountId)
    activate TokenStore
    TokenStore --> Mgr : sessionsAndSseClosed
    deactivate TokenStore
    Mgr --> Api : savedAccount
    deactivate Mgr
    Api --> SecFilter : HTTP 200 OK (AccountSummaryDTO)
    deactivate Api
  end
  SecFilter --> Form : response
  deactivate SecFilter
end
Form --> A : displayOutcome()
deactivate Form
@enduml
```

```plantuml
@startuml
title Hình 2.19.5b — VOPC Thiết kế cuối cùng UC 2.19: Quản lý người dùng (Integrated Final)
skinparam classAttributeIconSize 0
skinparam shadowing false

class UserAccountManagementForm {
  (from Presentation)
  --
  +updateAccountRoles(accountId : String, roleIds : List<String>) : void
  +lockAccount(accountId : String, reason : String) : void
  +unlockAccount(accountId : String, reason : String) : void
}

class SecurityFilterChain {
  (from Middleware::Security Framework)
  --
  +processRequest(request : HttpRequest) : HttpResponse
}

class SessionTokenStore {
  (from Middleware::Security Framework)
  --
  +validate(token : String) : SessionContext
  +revokeByAccountId(accountId : String) : void
}

class UserAccountApiController {
  (from Application::Web API)
  --
  +getAccounts(filter : AccountFilterDTO, page : PageRequest) : ResponseEntity<Page<AccountSummaryDTO>>
  +putAccountRoles(accountId : String, req : RoleUpdateDTO) : ResponseEntity<AccountSummaryDTO>
  +postLockAccount(accountId : String, req : LockReasonDTO) : ResponseEntity<AccountSummaryDTO>
  +postUnlockAccount(accountId : String, req : LockReasonDTO) : ResponseEntity<AccountSummaryDTO>
}

class UserAccountManager {
  (from Application::Admin Activities)
  --
  +listAccounts(filter : AccountFilterDTO, page : PageRequest) : Page<AccountSummaryDTO>
  +updateRoles(adminId : String, accountId : String, roleIds : List<String>) : Account
  +lockAccount(adminId : String, accountId : String, reason : String) : Account
  +unlockAccount(adminId : String, accountId : String, reason : String) : Account
}

class UserDB {
  (from Business Services::Persistence)
  --
  +findAccountsByFilter(filter : AccountFilterDTO, page : PageRequest) : Page<Account>
  +findByIdForUpdate(accountId : String) : Account
  +saveAccountAndRoles(account : Account, roles : List<AccountRole>) : Account
  +updateAccountStatus(account : Account) : Account
}

class Account {
  (from Business Services::Domain::User)
  -accountId : String
  -username : String
  -status : AccountStatusEnum
}

class AccountRole {
  (from Business Services::Domain::User)
  -accountId : String
  -roleId : String
}

class Role {
  (from Business Services::Domain::User)
  -roleId : String
  -roleCode : String
}

interface INotificationSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +sendUserNotification(recipient : Account, notification : Notification) : void
}

interface IAuditLogSystem <<Interface>> {
  (from Business Services::ExternalSystemInterfaces)
  --
  +recordImmutableLog(event : AuditEvent) : AuditLog
}

UserAccountManagementForm "1" ..> "1" SecurityFilterChain
SecurityFilterChain "1" --> "1" SessionTokenStore
SecurityFilterChain "1" --> "1" UserAccountApiController
UserAccountApiController "1" --> "1" UserAccountManager
UserAccountManager "1" --> "1" UserDB
UserAccountManager "1" --> "1" SessionTokenStore
UserAccountManager ..> INotificationSystem
UserAccountManager ..> IAuditLogSystem
UserDB "1" --> "0..*" Account
Account "1" -- "0..*" AccountRole
Role "1" -- "0..*" AccountRole
@enduml
```
