# Baseline Log 10 — Bản mẫu Tài liệu Thiết kế Ca sử dụng (Use-Case Design) & Hợp nhất Mô hình (Assignment 3)

> **Tài liệu đích:** `Thiết kế ca sử dụng` (Google Drive ID: `17ODy79qojWRnjP3bBUn1PxpvN8N0qIOhVNzEf0ZT_UU`, Nhóm 1 — ĐH Công nghệ, ĐHQGHN).
> **Nguồn tham chiếu chuẩn hóa (Single Source of Truth):**
> - **Kiến trúc đã chốt (4 tài liệu):** `DE` (`1gTrlX5qwtwRwCuwO_-DIl1jZknVmGQRhS5RjtAfS0rY`), `DM` (`1hWg4J012aq8aCc3NKENZb7O4Q5AWBzVF42zXj39NmwA`), `RT` (`1MCKFv0ur1OWIR7jy3gxs6TvHePnm9KyaylW68ByurA4`), `DA` (`1V9oz11RwuvxnnV54ekmqMjCASp2gsVEojOI0ghx1cwI`).
> - **Phân tích 19 Ca sử dụng:** `Phân tích ca sử dụng` (`1xmKi8Gwgpxb8NV5C4qhTUlr2jfWiH8mWhwCx4U8mVWo`) & `baseline-logs/04-USE-CASE-ANALYSIS-19-REALIZATIONS.md`.
> - **Bài giảng & Mẫu chuẩn RUP/UET:** `slide_11_UCDesign.pdf` (Lecture 11: Use-Case Design), `Eg_11_UCDesignSolutionRpt.pdf` (IBM Rational Payroll Solution), `11. Use Case Design.docx` (mẫu Nhóm 5), nhận xét giảng viên (`rut_kinh_nghiem.md`), và ghi chú trực tiếp trên Google Doc đích (`"chú ý bỏ các stereotype"`).
> **Cấu trúc bộ Baseline Log Thiết kế Ca sử dụng (19/19 UC + 100% PlantUML plaintext):**
> - **File này (`10-USE-CASE-DESIGN-TEMPLATE-AND-UNIFICATION.md`):** Khung bản mẫu tài liệu, Quy ước UML/PlantUML, Ma trận ánh xạ 19 UC, **Mục 3 (Hợp nhất Lớp, Hệ thống con & Phụ thuộc Gói)** + PlantUML Biểu đồ lớp hợp nhất & Phụ thuộc gói + Checkpoints.
> - **`10a-UCD-UC2.1-TO-UC2.5.md`:** Thiết kế từng bước + thiết kế cuối (PlantUML Sequence & VOPC) cho **UC 2.1 – UC 2.5**.
> - **`10b-UCD-UC2.6-TO-UC2.10.md`:** Thiết kế từng bước + thiết kế cuối (PlantUML Sequence & VOPC) cho **UC 2.6 – UC 2.10**.
> - **`10c-UCD-UC2.11-TO-UC2.15.md`:** Thiết kế từng bước + thiết kế cuối (PlantUML Sequence & VOPC) cho **UC 2.11 – UC 2.15**.
> - **`10d-UCD-UC2.16-TO-UC2.19.md`:** Thiết kế từng bước + thiết kế cuối (PlantUML Sequence & VOPC) cho **UC 2.16 – UC 2.19**.

---

## 1. Khung Bản mẫu Tài liệu `Thiết kế ca sử dụng` (Cấu trúc chuẩn chép vào Google Docs)

Cấu trúc tài liệu kế thừa nguyên trang bìa, Lịch sử sửa đổi và Mục 1 đã khởi tạo trong `Thiết kế ca sử dụng` (`v1.0`), đồng thời hoàn thiện Mục 2, Mục 3 và Phụ lục theo đúng trình tự **5 bước Use-Case Design (Lecture 11, Slide 5)** và nhận xét giảng viên:

```text
Trang bìa & Mục lục & Lịch sử sửa đổi
1. Giới thiệu
   1.1. Mục đích
   1.2. Đối tượng dự kiến và đề xuất cách đọc
   1.3. Phạm vi dự án (19 ca sử dụng trọng tâm; làm rõ 9 UC còn lại ở pha mở rộng)
   1.4. Tài liệu tham khảo
   1.5. Phương pháp và quy ước thiết kế ca sử dụng (5 bước tích hợp & quy chuẩn UML)
2. Thiết kế hiện thực hóa 19 ca sử dụng theo từng bước tích hợp
   2.1. Đăng nhập
        2.1.1. Tích hợp phần tử thiết kế và giao diện hệ thống con
        2.1.2. Tích hợp cơ chế Bảo mật (Security)
        2.1.3. Tích hợp cơ chế Lưu trữ bền vững (Persistence)
        2.1.4. Tích hợp cơ chế Phân tán (Distribution — Web API & DTO)
        2.1.5. Thiết kế cuối cùng tích hợp tất cả (Luồng sự kiện thiết kế + Sequence + VOPC)
   2.2. Tra cứu đề tài (các bước áp dụng -> Tích hợp tất cả)
   ...
   2.19. Quản lý người dùng (các bước áp dụng -> Tích hợp tất cả)
3. Hợp nhất lớp, hệ thống con và phụ thuộc gói (Unify Classes and Subsystems)
   3.1. Bảng hợp nhất các phần tử thiết kế, thuộc tính và phương thức sau 19 ca sử dụng
   3.2. Biểu đồ lớp thiết kế hợp nhất từ 19 VOPC (Consolidated Design Class Diagram)
   3.3. Biểu đồ phụ thuộc gói sau Thiết kế ca sử dụng & đối chiếu kiến trúc
   3.4. Danh mục kiểm chuẩn Use-Case Design (Checkpoints theo Slide 38–39 & 44)
Phụ lục: Danh mục hình ảnh & bảng biểu
```

> **Lưu ý trình bày (từ `rut_kinh_nghiem.md`):**
> - Dùng cụm **"Thiết kế hành vi / hiện thực hóa ca sử dụng"** thay vì "Thiết kế biểu đồ tuần tự".
> - Tiêu đề **Bảng** đặt **phía trên** bảng; tiêu đề **Hình** đặt **phía dưới** hình; mọi hình/bảng đều đánh số và được trích dẫn diễn giải trong văn bản.
> - **Biểu đồ VOPC đặt ngay sau Biểu đồ tuần tự** trong từng bước của từng ca sử dụng.
> - Thống nhất ngôn ngữ: lời diễn giải bằng tiếng Việt chuẩn mực; tên lớp, giao diện, thuộc tính, phương thức (`camelCase`) và thông điệp trên sơ đồ dùng tiếng Anh nhất quán với `DE`/`DM`/`RT`/`DA`, tránh trộn lẫn Việt–Anh trong cùng một tên hàm.

---

## 2. Quy ước Mô hình hóa UML & PlantUML Bắt buộc (Tránh 100% lỗi thường gặp)

| # | Quy tắc bắt buộc | Cơ sở tham chiếu | Cách áp dụng trong toàn bộ bộ PlantUML `10a`–`10d` |
| :-: | :--- | :--- | :--- |
| **Q1** | **Bỏ toàn bộ stereotype phân tích** (`<<boundary>>`, `<<control>>`, `<<entity>>`) | Comment Google Doc `"chú ý bỏ các stereotype"` + `rut_kinh_nghiem.md` | Trên cả Sequence Diagram và VOPC, lớp thiết kế chỉ ghi tên lớp (kèm `(from Package)` trên VOPC). **Chỉ giữ `<<Interface>>`** cho 6 giao diện hệ thống con (`I*System`). |
| **Q2** | **Đối tượng trên Sequence Diagram phải có dấu hai chấm `:` trước tên lớp** | `rut_kinh_nghiem.md` + `Eg_11` | Khai báo `participant ":SignInForm" as Form`, `participant ":AuthenticationManager" as Mgr`, `participant ":UserDB" as UserDB`, `participant ":IAuditLogSystem" as IAudit`... (trừ `actor`). |
| **Q3** | **Subsystem chỉ biểu diễn bằng Interface; KHÔNG vẽ mũi tên đi ra từ Interface** | Lecture 11 Slide 11, 27, 44 + `rut_kinh_nghiem.md` | Chỉ dùng `:IUniversityDBSystem`, `:IFacultyManagementSystem`, `:INotificationSystem`, `:IFileSecurityAndStorageSystem`, `:IBackgroundJobSchedulerSystem`, `:IAuditLogSystem`. **Tuyệt đối không** đưa lớp cài đặt `*System` vào Sequence của Use-Case Design và **không** vẽ lời gọi đi ra từ `:I*System` (xử lý bên trong thuộc *Subsystem Design*). |
| **Q4** | **KHÔNG đưa lớp `Database` / `MySQL` trực tiếp vào Use-Case Design** | `rut_kinh_nghiem.md` + `Eg_11` (`PayrollDBManager`) | Mọi truy xuất dữ liệu đi qua 6 lớp Persistence đã định nghĩa: `UserDB`, `ResearchTopicDB`, `EvaluationDB`, `InteractionDB`, `AdminDB`, `AttachmentDB`. |
| **Q5** | **Tên phương thức dùng chuẩn `camelCase` thiết kế, bỏ `// responsibility()`** | `rut_kinh_nghiem.md` + Lecture 11 | Bỏ hoàn toàn tiền tố phân tích `// ...()`. Mọi operation bắt đầu bằng chữ cái thường (ví dụ: `login(username, password)`, `approveRegistration(registrationId)`), kèm kiểu tham số và kiểu trả về trên VOPC. |
| **Q6** | **Phân tán theo Web API (`DA`), KHÔNG dùng `java.rmi` / `UnicastRemoteObject`** | `DA` Mục 2.2 (`P0069`) | Trình duyệt HTML5/CSS3/JS (`*Form`) gửi `Fetch API` HTTPS/JSON (hoặc `multipart/form-data`) kèm cookie `HttpOnly` + CSRF token tới `*ApiController` (`Application::Web API`) ánh xạ DTO biên → gọi `*Manager` nội bộ trong cùng JVM. |
| **Q7** | **Nhất quán tuyệt đối Sequence ↔ VOPC, không có đối tượng riêng rẽ** | `rut_kinh_nghiem.md` + Lecture 11 Slide 39 | Mọi lớp xuất hiện trong Sequence đều có mặt trên VOPC tương ứng kèm quan hệ (`-->`, `..>`, aggregation/composition), bội số (`1`, `0..1`, `0..*`), vai trò và đúng tập operation đã được gọi. |
| **Q8** | **Tuân thủ 100% các quyết định kiến trúc `R-01`–`R-13`, `A1`–`A4`, `B2`–`B4`** | `DE`, `DM`, `RT`, `DA` (bản đã chốt) | Đăng nhập dùng `UserDB` + `AuthenticationProvider (BCrypt)` (`R-01`), khóa 30p/5 lần/5p (`R-02`), `ClamAV` đồng bộ cho 4 Manager kể cả `GradeAppealManager` (`R-03`), RBAC `Account–AccountRole–Role` (`R-04`), Audit `REQUIRED`/`REQUIRES_NEW` (`R-05`), khóa `Account(SV) → ResearchTopic` + `refresh` + `StudentPeriodMembership` (`R-07`, `B2`), `lockEvaluationRound` + `@Version` + `finalDefenseScore` (`R-08`), tải tệp có nhánh `403/404` (`B4`), `SessionTokenStore` lưu bảng phiên MySQL + đóng SSE khi thu hồi (`A1–A3`). |

---

## 3. Ma trận Ánh xạ & Lộ trình Tích hợp cho 19 Ca sử dụng Tiêu biểu

Bảng dưới đây là bản đồ tổng thể kết nối **19 Ca sử dụng Phân tích (`UC 2.1`–`UC 2.19`)** với các phần tử thiết kế, các bước tích hợp và vị trí file log PlantUML chi tiết:

| UC | Tên Ca sử dụng | Tác nhân chính | Boundary (Presentation) | Web API (`Application::Web API`) | Control (`Application`) | Persistence (`*DB`) | Subsystem Interfaces (`I*System`) | Cơ chế tích hợp nổi bật | File Log |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **2.1** | Đăng nhập | Mọi người dùng | `SignInForm` | `AuthApiController` | `AuthenticationManager` | `UserDB` | `IAuditLogSystem` | `AuthenticationProvider (BCrypt)`, `SessionTokenStore` (MySQL, 30p sliding, cookie `HttpOnly`), khóa 5 lần/5p → 30p, `REQUIRES_NEW`, lỗi chung `401` (`R-01`, `R-02`, `A1–A3`) | `10a` |
| **2.2** | Tra cứu đề tài | Mọi người dùng | `TopicSearchForm` | `TopicCatalogApiController` | `TopicCatalogManager` | `ResearchTopicDB`, `UserDB` | `IFileSecurityAndStorageSystem` | Phân trang tra cứu chỉ đọc; xem chi tiết + tải tài liệu qua `retrieveAttachment` kèm nhánh từ chối `403/404` (`B4`) | `10a` |
| **2.3** | Quản lý hồ sơ cá nhân | Sinh viên | `StudentProfileForm` | `StudentProfileApiController` | `StudentProfileManager` | `UserDB` | `IUniversityDBSystem`, `IFileSecurityAndStorageSystem`, `IAuditLogSystem` | Đồng bộ học vụ chỉ đọc từ `IUniversityDBSystem`, lưu `StudentProfile` trong local TX sau khi nhận phản hồi (`B4`), quét CV ≤ 5 MB đồng bộ (`R-03`) | `10a` |
| **2.4** | Đăng ký đề tài | Sinh viên | `TopicRegistrationForm` | `TopicRegistrationApiController` | `TopicRegistrationManager` | `ResearchTopicDB`, `UserDB` | `INotificationSystem`, `IAuditLogSystem` | Kiểm tra ca mở + chỉ tiêu + hồ sơ + idempotency key + chống đăng ký trùng; tạo đơn `PENDING` + Outbox trong `@Transactional` | `10a` |
| **2.5** | Nộp báo cáo | Sinh viên | `ReportSubmissionForm` | `ProgressReportApiController` | `ReportTrackingManager` | `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `INotificationSystem`, `IAuditLogSystem` | Quét tệp ≤ 50 MB đồng bộ (`ClamAV`), đối chiếu hạn theo đồng hồ máy chủ gắn nhãn `ON_TIME`/`LATE`, lưu `ProgressReport` + Outbox + Audit | `10a` |
| **2.6** | Khiếu nại điểm | Sinh viên | `GradeAppealSubmissionForm` | `GradeAppealApiController` | `GradeAppealManager` | `EvaluationDB`, `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `INotificationSystem`, `IAuditLogSystem` | Kiểm tra cửa sổ 07 ngày làm việc từ `resultPublishDate`, **bổ sung quét tệp minh chứng (`R-03`)**, chuyển `ResearchTopic → UNDER_APPEAL`, Audit (`R-05`) | `10b` |
| **2.7** | Đề xuất đề tài nghiên cứu | Giảng viên | `TopicProposalForm` | `TopicCatalogApiController` | `TopicCatalogManager` | `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `INotificationSystem`, `IAuditLogSystem` | Kiểm tra đợt mở, ràng buộc chỉ tiêu `1–5 SV`, quét tệp đề cương (nếu đính kèm), lưu `PENDING_APPROVAL`, thông báo Hội đồng + Audit (`R-05`) | `10b` |
| **2.8** | Phê duyệt sinh viên | Giảng viên | `ApplicantApprovalForm` | `TopicRegistrationApiController` | `TopicRegistrationManager` | `ResearchTopicDB`, `UserDB` | `INotificationSystem`, `IAuditLogSystem` | **Khóa bi quan thứ tự cố định `Account(SV) → ResearchTopic` (`SELECT ... FOR UPDATE`) + `refresh` (`B2`)**, `StudentPeriodMembership` `UNIQUE(studentId, periodId)` (`R-07`), tự hủy đơn chờ khác & đóng `FULL_QUOTA`, Audit (`R-05`) | `10b` |
| **2.9** | Theo dõi báo cáo | Giảng viên | `ReportTrackingForm` | `ProgressReportApiController` | `ReportTrackingManager` | `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `INotificationSystem`, `IAuditLogSystem` | Kiểm tra quyền GVHD sở hữu đề tài, tải báo cáo qua `retrieveAttachment` (`403/404` `B4`), ghi điểm quá trình + nhận xét hoặc gửi nhắc hạn + Audit | `10b` |
| **2.10** | Phê duyệt đề tài | Hội đồng khoa | `TopicApprovalForm` | `EvaluationApiController` | `CouncilEvaluationManager` | `ResearchTopicDB` | `INotificationSystem`, `IAuditLogSystem` | Phê duyệt chuyển `APPROVED` + khóa trường cốt lõi (`isCoreLocked = true`) hoặc từ chối bắt buộc lý do; Audit + thông báo GVHD trong cùng `@Transactional` | `10b` |
| **2.11** | Đánh giá đề tài | Hội đồng khoa | `DefenseEvaluationForm` | `EvaluationApiController` | `CouncilEvaluationManager` | `EvaluationDB`, `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `INotificationSystem`, `IAuditLogSystem` | Xem báo cáo cuối qua `retrieveAttachment`, **khóa lượt chấm `lockEvaluationRound(topicId)` + `@Version` + `UNIQUE(round, topicId, evaluatorId)`**, đạt 100% TV HĐ tính `finalDefenseScore` & chuyển `EVALUATED`, ẩn điểm trước `resultPublishDate` (`R-08`) | `10c` |
| **2.12** | Phúc khảo | Hội đồng khoa | `AppealResolutionForm` | `GradeAppealApiController` | `GradeAppealManager` | `EvaluationDB`, `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `INotificationSystem`, `IAuditLogSystem` | Xem minh chứng qua `retrieveAttachment`, khóa bản ghi `GradeAppeal`, **tạo `EvaluationRecord` mới bảo toàn lịch sử điểm cũ**, cập nhật `finalDefenseScore` & trạng thái `RESOLVED`, Audit + thông báo SV | `10c` |
| **2.13** | Lên lịch trình các đợt NCKH | Trưởng khoa | `PeriodScheduleForm` | `ScheduleAndCouncilApiController` | `ScheduleAndCouncilManager` | `ResearchTopicDB` | `IBackgroundJobSchedulerSystem`, `INotificationSystem`, `IAuditLogSystem` | Kiểm tra mốc thời gian tuần tự, công bố `ResearchPeriod`, gọi `schedulePhaseGateJobs` & `scheduleReportDeadlineJob`, phát thông báo toàn Khoa + Audit (`R-05`) | `10c` |
| **2.14** | Phân công hội đồng | Trưởng khoa | `CouncilAssignmentForm` | `ScheduleAndCouncilApiController` | `ScheduleAndCouncilManager` | `EvaluationDB`, `ResearchTopicDB`, `UserDB` | `INotificationSystem`, `IAuditLogSystem` | Hỗ trợ cả phân công nghiệm thu (`ResearchTopic`) & phúc khảo (`GradeAppeal`), kiểm tra chống xung đột lợi ích (GVHD ≠ TV HĐ; HĐ phúc khảo ≠ HĐ sơ khảo), Audit (`R-05`) | `10c` |
| **2.15** | Quản lý ca đăng ký | Quản trị viên | `RegistrationShiftManagementForm` | `AdminShiftApiController` | `RegistrationShiftManager` | `ResearchTopicDB` | `IBackgroundJobSchedulerSystem`, `IFacultyManagementSystem`, `INotificationSystem`, `IAuditLogSystem` | Tạo/hủy ca gọi `scheduleShiftJobs(shift)` (tăng `scheduleVersion`); đóng ca chốt danh sách + gọi `exportApprovedTopicsAndGroups` trong cùng TX đóng ca; hỗ trợ `retrySync(taskId)` (`R-12`) | `10c` |
| **2.16** | Đặt lịch hẹn | Sinh viên | `AppointmentBookingForm` | `AppointmentApiController` | `AppointmentCoordinator` | `InteractionDB`, `UserDB` | `INotificationSystem` | Đọc lịch rảnh tham khảo của GVHD, kiểm tra nhóm đang tham gia đề tài hợp lệ, tạo `Appointment (PENDING)` + thông báo GVHD qua `INotificationSystem` | `10d` |
| **2.17** | Quản lý đề tài hướng dẫn | Giảng viên | `TopicSupervisionForm` | `TopicCatalogApiController` | `TopicCatalogManager` | `ResearchTopicDB` | `IFileSecurityAndStorageSystem`, `IAuditLogSystem` | Kiểm tra quyền GVHD + `isCoreLocked` (chặn sửa trường cốt lõi sau khi duyệt), quét tệp tài liệu hướng dẫn (`ClamAV`), lưu cập nhật + Audit | `10d` |
| **2.18** | Quản lý lịch hẹn | Giảng viên | `AppointmentManagementForm` | `AppointmentApiController` | `AppointmentCoordinator` | `InteractionDB` | `IBackgroundJobSchedulerSystem`, `INotificationSystem` | Xác nhận `CONFIRMED` → gọi `scheduleAppointmentReminder(appointment)` (nhắc trước 30p); hủy/từ chối bắt buộc lý do → gọi `cancelAppointmentReminder` (nếu đã xác nhận trước đó) + thông báo SV | `10d` |
| **2.19** | Quản lý người dùng | Quản trị viên | `UserAccountManagementForm` | `UserAccountApiController` | `UserAccountManager` | `UserDB` | `INotificationSystem`, `IAuditLogSystem` | Sửa vai trò RBAC (`AccountRole` `UNIQUE(accountId, roleId)`) hoặc khóa/mở khóa tài khoản (bảo toàn lịch sử); **sau commit gọi `SessionTokenStore.revokeByAccountId(accountId)` + đóng SSE tức thời** (`R-04`, `R-12`, `A3`) | `10d` |

> **Lưu ý về thứ tự từng bước tích hợp trong `10a`–`10d`:**
> - **Bước 1 (`with Subsystem Interfaces`)** thay thế Analysis Classes bằng Design Classes + `I*System` interfaces.
> - **Bước 2 (`with Security`)** tích hợp `SecurityFilterChain` + `SessionTokenStore` + `@PreAuthorize`/Object-level Auth + `IFileSecurityAndStorageSystem` (khi có tệp) + `IAuditLogSystem [REQUIRES_NEW]` (khi từ chối). *(Với UC chỉ có luồng tra cứu công khai như `2.2`, ghi rõ nhánh tìm kiếm không yêu cầu đăng nhập còn nhánh tải tài liệu kiểm tra phiên/quyền qua `IFileSecurityAndStorageSystem`.)*
> - **Bước 3 (`with Persistence & Transaction`)** tích hợp các lớp `*DB`, `@Transactional`, khóa bi quan/lạc quan/`UNIQUE`/idempotency.
> - **Bước 4 (`with Distribution — Web API & DTO`)** tích hợp `Fetch API` HTTPS/JSON/multipart → `*ApiController` (`Application::Web API`) + DTO biên + CSRF/Cookie `HttpOnly`.
> - **Bước 5 (`Final Integrated Design`)** hợp nhất toàn bộ các bước trên vào **Mô tả luồng sự kiện thiết kế**, **Biểu đồ tuần tự thiết kế cuối cùng** và **Biểu đồ VOPC thiết kế cuối cùng**.

---

## 4. Mục 3 của Tài liệu Thiết kế Ca sử dụng — Hợp nhất Lớp, Hệ thống con & Phụ thuộc Gói (Unify Classes and Subsystems)

### 4.1. Bảng hợp nhất Phương thức Thiết kế sau 19 Ca sử dụng (Unification Summary)

#### Bảng 3.1 — Hợp nhất 11 Lớp Điều khiển (`Application`) và 11 Web API Controllers (`Application::Web API`)

| Gói sở hữu (`Application`) | Web API Controller (`Application::Web API`) | Lớp Điều khiển (`Manager / Coordinator`) | Tập phương thức thiết kế hợp nhất (`camelCase`) |
| :--- | :--- | :--- | :--- |
| `User Activities` | `AuthApiController` | `AuthenticationManager` | `+login(username : String, password : String, ipAddress : String) : AuthResultDTO`<br>`+logout(token : String) : void`<br>`-checkTemporaryLock(username : String, ipAddress : String) : boolean`<br>`-validateAccessEligibility(account : Account) : boolean` |
| `User Activities` | `TopicCatalogApiController` | `TopicCatalogManager` | `+searchTopics(criteria : TopicSearchCriteriaDTO, page : PageRequest) : Page<TopicSummaryDTO>`<br>`+getTopicDetail(topicId : String) : TopicDetailDTO`<br>`+downloadTopicAttachment(topicId : String, fileId : String) : FileData`<br>`+proposeTopic(lecturerId : String, dto : TopicProposalDTO, file : FileData) : ResearchTopic`<br>`+getSupervisedTopics(lecturerId : String) : List<ResearchTopic>`<br>`+updateSupervisedTopic(lecturerId : String, topicId : String, dto : TopicUpdateDTO, file : FileData) : ResearchTopic` |
| `Student Activities` | `StudentProfileApiController` | `StudentProfileManager` | `+getOwnProfile(studentAccountId : String) : StudentProfileDTO`<br>`+syncAcademicInfo(studentAccountId : String) : StudentProfile`<br>`+updateStudentProfile(studentAccountId : String, dto : StudentProfileUpdateDTO, cvFile : FileData) : StudentProfile` |
| `Student & Lecturer Activities` | `TopicRegistrationApiController` | `TopicRegistrationManager` | `+getOpenTopicsInShift(shiftId : String) : List<ResearchTopic>`<br>`+checkEligibility(studentId : String, shiftId : String, topicId : String) : EligibilityResultDTO`<br>`+submitRegistration(studentId : String, topicId : String, idempotencyKey : String) : TopicRegistration`<br>`+getPendingRegistrationsByLecturer(lecturerId : String) : List<TopicRegistration>`<br>`+approveStudentRegistration(lecturerId : String, registrationId : String) : TopicRegistration`<br>`+rejectStudentRegistration(lecturerId : String, registrationId : String, reason : String) : TopicRegistration` |
| `Student & Lecturer Activities` | `ProgressReportApiController` | `ReportTrackingManager` | `+getSubmissionContext(studentId : String, topicId : String) : ReportContextDTO`<br>`+submitProgressReport(studentId : String, topicId : String, dto : ReportSubmitDTO, file : FileData) : ProgressReport`<br>`+getReportsBySupervisor(lecturerId : String, topicId : String) : List<ProgressReport>`<br>`+downloadReportFile(actorId : String, reportId : String, fileId : String) : FileData`<br>`+evaluateProgressReport(lecturerId : String, reportId : String, score : float, comment : String) : ProgressReport`<br>`+sendOverdueReminder(lecturerId : String, topicId : String) : void` |
| `Student & Lecturer Activities` | `AppointmentApiController` | `AppointmentCoordinator` | `+getLecturerScheduleNote(lecturerId : String) : String`<br>`+bookAppointment(studentId : String, dto : AppointmentRequestDTO) : Appointment`<br>`+getPendingAppointments(lecturerId : String) : List<Appointment>`<br>`+confirmAppointment(lecturerId : String, appointmentId : String) : Appointment`<br>`+rejectAppointment(lecturerId : String, appointmentId : String, reason : String) : Appointment`<br>`+cancelAppointment(actorId : String, appointmentId : String, reason : String) : Appointment` |
| `Council Activities` | `EvaluationApiController` | `CouncilEvaluationManager` | `+getPendingApprovalTopics() : List<ResearchTopic>`<br>`+approveTopic(councilMemberId : String, topicId : String) : ResearchTopic`<br>`+rejectTopic(councilMemberId : String, topicId : String, reason : String) : ResearchTopic`<br>`+getAssignedDefenseTopics(councilMemberId : String) : List<CouncilAssignment>`<br>`+downloadDefenseReport(councilMemberId : String, topicId : String, fileId : String) : FileData`<br>`+submitDefenseEvaluation(councilMemberId : String, topicId : String, dto : EvaluationInputDTO) : EvaluationRecord` |
| `Council Activities` | `GradeAppealApiController` | `GradeAppealManager` | `+getAppealEligibility(studentId : String, topicId : String) : AppealWindowDTO`<br>`+submitGradeAppeal(studentId : String, topicId : String, dto : AppealSubmitDTO, evidenceFile : FileData) : GradeAppeal`<br>`+getAssignedAppeals(councilMemberId : String) : List<GradeAppeal>`<br>`+downloadAppealEvidence(councilMemberId : String, appealId : String, fileId : String) : FileData`<br>`+resolveGradeAppeal(councilMemberId : String, appealId : String, dto : AppealResolutionDTO) : GradeAppeal` |
| `Dean Activities` | `ScheduleAndCouncilApiController` | `ScheduleAndCouncilManager` | `+publishResearchPeriod(deanId : String, dto : PeriodScheduleDTO) : ResearchPeriod`<br>`+getUnassignedTargetsAndMembers(assignmentType : CouncilTypeEnum) : CouncilCandidatesDTO`<br>`+assignCouncil(deanId : String, dto : CouncilAssignmentDTO) : List<CouncilAssignment>` |
| `Admin Activities` | `UserAccountApiController` | `UserAccountManager` | `+listAccounts(filter : AccountFilterDTO, page : PageRequest) : Page<AccountSummaryDTO>`<br>`+updateRoles(adminId : String, accountId : String, roleIds : List<String>) : Account`<br>`+lockAccount(adminId : String, accountId : String, reason : String) : Account`<br>`+unlockAccount(adminId : String, accountId : String, reason : String) : Account` |
| `Admin Activities` | `AdminShiftApiController` | `RegistrationShiftManager` | `+getPublishedPeriodsWithoutShift() : List<ResearchPeriod>`<br>`+createRegistrationShift(adminId : String, dto : ShiftCreateDTO) : RegistrationShift`<br>`+cancelRegistrationShift(adminId : String, shiftId : String, reason : String) : RegistrationShift`<br>`+closeShiftAndExportToFaculty(adminId : String, shiftId : String) : String`<br>`+retryFacultySync(adminId : String, taskId : String) : void` |

#### Bảng 3.2 — Hợp nhất 6 Lớp Persistence (`Business Services::Persistence`)

| Lớp Persistence | Thực thể quản lý (`Domain`) | Tập phương thức thiết kế hợp nhất (`camelCase`) |
| :--- | :--- | :--- |
| `UserDB` | `Account`, `Role`, `AccountRole`, `StudentProfile` | `+findByUsername(username : String) : Account`, `+findById(accountId : String) : Account`, `+findByIdForUpdate(accountId : String) : Account`, `+saveLoginAttemptState(account : Account) : void`, `+findStudentProfileByAccountId(accountId : String) : StudentProfile`, `+updateReadOnlyAcademicFields(profile : StudentProfile) : StudentProfile`, `+saveStudentProfile(profile : StudentProfile) : StudentProfile`, `+findAccountsByFilter(filter : AccountFilterDTO, page : PageRequest) : Page<Account>`, `+findAvailableCouncilMembers() : List<Account>`, `+saveAccountAndRoles(account : Account, roles : List<AccountRole>) : Account`, `+updateAccountStatus(account : Account) : Account` |
| `ResearchTopicDB` | `ResearchPeriod`, `RegistrationShift`, `ResearchTopic`, `TopicRegistration`, `ProgressReport`, `StudentPeriodMembership` | `+searchTopics(criteria : TopicSearchCriteriaDTO, page : PageRequest) : Page<ResearchTopic>`, `+findTopicById(topicId : String) : ResearchTopic`, `+findTopicsBySupervisor(lecturerId : String) : List<ResearchTopic>`, `+findTopicsByStatus(status : TopicStatusEnum) : List<ResearchTopic>`, `+saveTopic(topic : ResearchTopic) : ResearchTopic`, `+findActivePeriod() : ResearchPeriod`, `+findPeriodById(periodId : String) : ResearchPeriod`, `+findPublishedPeriodsWithoutShift() : List<ResearchPeriod>`, `+savePeriod(period : ResearchPeriod) : ResearchPeriod`, `+findShiftById(shiftId : String) : RegistrationShift`, `+findOpenTopicsInShift(shiftId : String) : List<ResearchTopic>`, `+saveShift(shift : RegistrationShift) : RegistrationShift`, `+findRegistrationById(registrationId : String) : TopicRegistration`, `+findRegistrationByIdempotencyKey(key : String) : TopicRegistration`, `+findPendingRegistrationsByLecturer(lecturerId : String) : List<TopicRegistration>`, `+existsMembership(studentId : String, periodId : String) : boolean`, `+lockStudentAndTopic(studentId : String, topicId : String) : ResearchTopic`, `+saveRegistration(reg : TopicRegistration) : TopicRegistration`, `+saveMembership(m : StudentPeriodMembership) : StudentPeriodMembership`, `+cancelOtherPendingRegistrations(studentId : String, periodId : String, excludeRegId : String) : int`, `+rejectRemainingPendingForTopic(topicId : String, reason : String) : List<TopicRegistration>`, `+saveProgressReport(report : ProgressReport) : ProgressReport`, `+findReportsByTopic(topicId : String) : List<ProgressReport>`, `+findReportById(reportId : String) : ProgressReport` |
| `EvaluationDB` | `CouncilAssignment`, `EvaluationRecord`, `GradeAppeal` | `+findAssignmentsByMember(memberId : String) : List<CouncilAssignment>`, `+findAssignmentsByTopicAndRound(topicId : String, round : EvaluationRoundEnum) : List<CouncilAssignment>`, `+saveAssignments(assignments : List<CouncilAssignment>) : List<CouncilAssignment>`, `+lockEvaluationRound(topicId : String) : EvaluationRoundState`, `+saveScoreWithVersionCheck(record : EvaluationRecord) : EvaluationRecord`, `+findScoresByTopicAndRound(topicId : String, round : EvaluationRoundEnum) : List<EvaluationRecord>`, `+findAppealById(appealId : String) : GradeAppeal`, `+findAppealByIdForUpdate(appealId : String) : GradeAppeal`, `+findPendingAppealsByCouncilMember(memberId : String) : List<GradeAppeal>`, `+saveGradeAppeal(appeal : GradeAppeal) : GradeAppeal` |
| `InteractionDB` | `Appointment`, `Notification`, `NotificationRecipient` | `+saveAppointment(appointment : Appointment) : Appointment`, `+findAppointmentById(appointmentId : String) : Appointment`, `+findAppointmentsByLecturerAndStatus(lecturerId : String, status : AppointmentStatusEnum) : List<Appointment>` *(các thao tác `Notification`/`NotificationRecipient` do `NotificationSystem` gọi bên trong Subsystem Design)* |
| `AdminDB` | `SystemErrorReport`, `AuditLog`, `SystemConfig` | `+getConfigValue(key : String) : String` *(các thao tác `insertAuditLog`/`findAuditLogs` do `AuditLogSystem` gọi bên trong Subsystem Design)* |
| `AttachmentDB` | `AttachmentMetadata` | *(đóng gói trong `FileSecurityAndStorageSystem`: `saveMetadata`, `findById`, `markUnavailable`)* |

---

### 4.2. Biểu đồ Lớp Thiết kế Hợp nhất từ 19 VOPC (Consolidated Design Class Diagram — PlantUML)

> **Lưu ý:** Đáp ứng trực tiếp yêu cầu *"Cần có biểu đồ lớp hợp nhất từ các VOPC"* trong `rut_kinh_nghiem.md` và Bước 5 (*Unify classes and subsystems*) trong Lecture 11 Slide 36–37. Không dùng stereotype phân tích `<<boundary>>`, `<<control>>`, `<<entity>>`; chỉ giữ `<<Interface>>` cho 6 giao diện hệ thống con.

```plantuml
@startuml
title Hình 3.1 — Biểu đồ Lớp Thiết kế Hợp nhất (Consolidated Design Class Diagram từ 19 VOPC)
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam linetype ortho
hide empty members

package "Presentation" {
  class SignInForm
  class TopicSearchForm
  class StudentProfileForm
  class TopicRegistrationForm
  class ReportSubmissionForm
  class ReportTrackingForm
  class TopicProposalForm
  class ApplicantApprovalForm
  class TopicSupervisionForm
  class TopicApprovalForm
  class DefenseEvaluationForm
  class GradeAppealSubmissionForm
  class AppealResolutionForm
  class PeriodScheduleForm
  class CouncilAssignmentForm
  class RegistrationShiftManagementForm
  class AppointmentBookingForm
  class AppointmentManagementForm
  class UserAccountManagementForm
}

package "Application::Web API" {
  class AuthApiController
  class TopicCatalogApiController
  class StudentProfileApiController
  class TopicRegistrationApiController
  class ProgressReportApiController
  class EvaluationApiController
  class GradeAppealApiController
  class ScheduleAndCouncilApiController
  class AdminShiftApiController
  class AppointmentApiController
  class UserAccountApiController
}

package "Application" {
  class AuthenticationManager
  class TopicCatalogManager
  class StudentProfileManager
  class TopicRegistrationManager
  class ReportTrackingManager
  class AppointmentCoordinator
  class CouncilEvaluationManager
  class GradeAppealManager
  class ScheduleAndCouncilManager
  class UserAccountManager
  class RegistrationShiftManager
}

package "Business Services::ExternalSystemInterfaces" {
  interface IUniversityDBSystem <<Interface>> {
    +syncStudentAcademicInfo(studentCode : String) : StudentProfile
  }
  interface IFacultyManagementSystem <<Interface>> {
    +exportApprovedTopicsAndGroups(shift : RegistrationShift, topics : List<ResearchTopic>) : String
    +retrySync(taskId : String) : void
  }
  interface INotificationSystem <<Interface>> {
    +sendUserNotification(recipient : Account, notification : Notification) : void
    +broadcastNotification(recipients : List<Account>, notification : Notification) : void
    +revokeNotification(notification : Notification) : boolean
    +markAsRead(recipient : Account, notification : Notification) : void
  }
  interface IFileSecurityAndStorageSystem <<Interface>> {
    +uploadSecureAttachment(file : FileData, type : AttachmentType) : AttachmentMetadata
    +retrieveAttachment(fileId : String) : FileData
  }
  interface IBackgroundJobSchedulerSystem <<Interface>> {
    +schedulePhaseGateJobs(period : ResearchPeriod) : void
    +scheduleShiftJobs(shift : RegistrationShift) : void
    +scheduleAppointmentReminder(appointment : Appointment) : void
    +cancelAppointmentReminder(appointment : Appointment) : void
    +scheduleReportDeadlineJob(period : ResearchPeriod) : void
    +executeFallbackRecovery() : void
  }
  interface IAuditLogSystem <<Interface>> {
    +recordImmutableLog(event : AuditEvent) : AuditLog
    +retrieveAuditLogs(filter : AuditLogFilter) : List<AuditLog>
  }
}

package "Business Services::Persistence" {
  class UserDB
  class ResearchTopicDB
  class EvaluationDB
  class InteractionDB
  class AdminDB
}

package "Business Services::Domain" {
  class Account
  class Role
  class AccountRole
  class StudentProfile
  class ResearchPeriod
  class RegistrationShift
  class ResearchTopic
  class TopicRegistration
  class ProgressReport
  class StudentPeriodMembership
  class CouncilAssignment
  class EvaluationRecord
  class GradeAppeal
  class Appointment
  class Notification
  class AttachmentMetadata
}

package "Middleware::Security Framework" {
  class SecurityFilterChain
  class AuthenticationProvider
  class SessionTokenStore
}

' Presentation -> Web API (HTTPS/JSON)
SignInForm ..> AuthApiController : HTTPS/JSON
TopicSearchForm ..> TopicCatalogApiController
TopicProposalForm ..> TopicCatalogApiController
TopicSupervisionForm ..> TopicCatalogApiController
StudentProfileForm ..> StudentProfileApiController
TopicRegistrationForm ..> TopicRegistrationApiController
ApplicantApprovalForm ..> TopicRegistrationApiController
ReportSubmissionForm ..> ProgressReportApiController
ReportTrackingForm ..> ProgressReportApiController
TopicApprovalForm ..> EvaluationApiController
DefenseEvaluationForm ..> EvaluationApiController
GradeAppealSubmissionForm ..> GradeAppealApiController
AppealResolutionForm ..> GradeAppealApiController
PeriodScheduleForm ..> ScheduleAndCouncilApiController
CouncilAssignmentForm ..> ScheduleAndCouncilApiController
RegistrationShiftManagementForm ..> AdminShiftApiController
AppointmentBookingForm ..> AppointmentApiController
AppointmentManagementForm ..> AppointmentApiController
UserAccountManagementForm ..> UserAccountApiController

' Web API -> Managers & Security
AuthApiController --> AuthenticationManager
TopicCatalogApiController --> TopicCatalogManager
StudentProfileApiController --> StudentProfileManager
TopicRegistrationApiController --> TopicRegistrationManager
ProgressReportApiController --> ReportTrackingManager
EvaluationApiController --> CouncilEvaluationManager
GradeAppealApiController --> GradeAppealManager
ScheduleAndCouncilApiController --> ScheduleAndCouncilManager
AdminShiftApiController --> RegistrationShiftManager
AppointmentApiController --> AppointmentCoordinator
UserAccountApiController --> UserAccountManager
SecurityFilterChain --> SessionTokenStore

' Managers -> Security / Persistence
AuthenticationManager --> AuthenticationProvider
AuthenticationManager --> SessionTokenStore
AuthenticationManager --> UserDB
UserAccountManager --> SessionTokenStore
UserAccountManager --> UserDB
StudentProfileManager --> UserDB
TopicCatalogManager --> ResearchTopicDB
TopicCatalogManager --> UserDB
TopicRegistrationManager --> ResearchTopicDB
TopicRegistrationManager --> UserDB
ReportTrackingManager --> ResearchTopicDB
CouncilEvaluationManager --> EvaluationDB
CouncilEvaluationManager --> ResearchTopicDB
GradeAppealManager --> EvaluationDB
GradeAppealManager --> ResearchTopicDB
ScheduleAndCouncilManager --> ResearchTopicDB
ScheduleAndCouncilManager --> EvaluationDB
ScheduleAndCouncilManager --> UserDB
RegistrationShiftManager --> ResearchTopicDB
AppointmentCoordinator --> InteractionDB
AppointmentCoordinator --> UserDB

' Managers -> Subsystem Interfaces (DE Bảng 3.3)
AuthenticationManager ..> IAuditLogSystem
TopicCatalogManager ..> IFileSecurityAndStorageSystem
TopicCatalogManager ..> INotificationSystem
TopicCatalogManager ..> IAuditLogSystem
StudentProfileManager ..> IUniversityDBSystem
StudentProfileManager ..> IFileSecurityAndStorageSystem
StudentProfileManager ..> IAuditLogSystem
TopicRegistrationManager ..> INotificationSystem
TopicRegistrationManager ..> IAuditLogSystem
ReportTrackingManager ..> IFileSecurityAndStorageSystem
ReportTrackingManager ..> INotificationSystem
ReportTrackingManager ..> IAuditLogSystem
AppointmentCoordinator ..> INotificationSystem
AppointmentCoordinator ..> IBackgroundJobSchedulerSystem
CouncilEvaluationManager ..> IFileSecurityAndStorageSystem
CouncilEvaluationManager ..> INotificationSystem
CouncilEvaluationManager ..> IAuditLogSystem
GradeAppealManager ..> IFileSecurityAndStorageSystem
GradeAppealManager ..> INotificationSystem
GradeAppealManager ..> IAuditLogSystem
ScheduleAndCouncilManager ..> IBackgroundJobSchedulerSystem
ScheduleAndCouncilManager ..> INotificationSystem
ScheduleAndCouncilManager ..> IAuditLogSystem
UserAccountManager ..> INotificationSystem
UserAccountManager ..> IAuditLogSystem
RegistrationShiftManager ..> IFacultyManagementSystem
RegistrationShiftManager ..> IBackgroundJobSchedulerSystem
RegistrationShiftManager ..> INotificationSystem
RegistrationShiftManager ..> IAuditLogSystem

' Core Domain Associations
Account "1" -- "0..*" AccountRole
Role "1" -- "0..*" AccountRole
Account "1" -- "0..1" StudentProfile
ResearchPeriod "1" -- "0..*" RegistrationShift
ResearchPeriod "1" -- "0..*" ResearchTopic
ResearchTopic "1" -- "0..*" TopicRegistration
ResearchTopic "1" -- "0..*" ProgressReport
ResearchTopic "1" -- "0..*" StudentPeriodMembership
ResearchTopic "1" -- "0..*" CouncilAssignment
ResearchTopic "1" -- "0..*" EvaluationRecord
ResearchTopic "1" -- "0..*" GradeAppeal
Account "1" -- "0..*" Appointment
@enduml
```

> **Phát hiện nhỏ khi hợp nhất (Unification Finding — cập nhật đồng bộ với `DE Bảng 3.3`):**
> Trong `UC 2.11` (Đánh giá đề tài), khi Thành viên Hội đồng tải báo cáo tổng kết và sản phẩm cuối kỳ để chấm nghiệm thu (`B4`), `CouncilEvaluationManager` cần gọi `IFileSecurityAndStorageSystem.retrieveAttachment(fileId)`. Quan hệ sử dụng này nằm trong cùng hướng phụ thuộc `Council Activities → ExternalSystemInterfaces` đã có sẵn (không phát sinh phụ thuộc gói mới) và được ghi chú bổ sung tại bước hợp nhất để đồng bộ cho *Subsystem Design* & *Class Design*.

---

### 4.3. Biểu đồ Phụ thuộc Gói sau Thiết kế Ca sử dụng (Updated Package Dependencies — PlantUML)

```plantuml
@startuml
title Hình 3.2 — Biểu đồ Phụ thuộc Gói sau Thiết kế Ca sử dụng (Unify Packages & Subsystems)
skinparam shadowing false
skinparam linetype ortho

package "Presentation (Client Side)" {
  package "Presentation" as P_UI
}

package "Application (Server Side)" {
  package "Web API" as P_API
  package "User Activities" as P_User
  package "Student Activities" as P_Student
  package "Student & Lecturer Activities" as P_StuLec
  package "Council Activities" as P_Council
  package "Dean Activities" as P_Dean
  package "Admin Activities" as P_Admin
}

package "Business Services (Server Side)" {
  package "Domain" as P_Domain
  package "Persistence" as P_Persist
  package "ExternalSystemInterfaces" as P_ExtIf
  package "6 Subsystems\n(UniversityDB, FacultyManagement,\nNotification, FileSecurityAndStorage,\nBackgroundJobScheduler, AuditLog)" as P_Sub
}

package "Middleware (Server Side)" {
  package "Web Transport & JSON" as M_Web
  package "Security Framework" as M_Sec
  package "ORM & RDBMS Driver" as M_Orm
  package "HTTP & Mail Client" as M_Http
  package "Scheduler & Async Execution Engine" as M_Async
  package "File Storage & Malware Scanner Engine" as M_File
}

P_UI ..> P_API : HTTPS / JSON / Multipart / SSE
P_API ..> P_User
P_API ..> P_Student
P_API ..> P_StuLec
P_API ..> P_Council
P_API ..> P_Dean
P_API ..> P_Admin
P_API ..> M_Web
P_API ..> M_Sec

P_User ..> P_Domain
P_User ..> P_Persist
P_User ..> P_ExtIf
P_User ..> M_Sec
P_User ..> M_Orm

P_Student ..> P_Domain
P_Student ..> P_Persist
P_Student ..> P_ExtIf
P_Student ..> M_Sec
P_Student ..> M_Orm

P_StuLec ..> P_Domain
P_StuLec ..> P_Persist
P_StuLec ..> P_ExtIf
P_StuLec ..> M_Sec
P_StuLec ..> M_Orm

P_Council ..> P_Domain
P_Council ..> P_Persist
P_Council ..> P_ExtIf
P_Council ..> M_Sec
P_Council ..> M_Orm

P_Dean ..> P_Domain
P_Dean ..> P_Persist
P_Dean ..> P_ExtIf
P_Dean ..> M_Sec
P_Dean ..> M_Orm

P_Admin ..> P_Domain
P_Admin ..> P_Persist
P_Admin ..> P_ExtIf
P_Admin ..> M_Sec
P_Admin ..> M_Orm

P_Persist ..> P_Domain
P_Persist ..> M_Orm
P_ExtIf ..> P_Domain
P_Sub ..|> P_ExtIf
P_Sub ..> P_Domain
P_Sub ..> P_Persist
P_Sub ..> M_Web
P_Sub ..> M_Sec
P_Sub ..> M_Http
P_Sub ..> M_Async
P_Sub ..> M_File
@enduml
```

---

### 4.4. Bảng Kiểm chuẩn Use-Case Design (Checkpoints theo Slide 38–39 & 44)

| # | Tiêu chí kiểm chuẩn (Lecture 11 Slide 38–39 & 44) | Trạng thái | Kiểm chứng trên 19 UC (`10a`–`10d`) |
| :-: | :--- | :---: | :--- |
| 1 | Tất cả luồng chính và luồng thay thế/ngoại lệ cốt lõi của 19 UC đã được xử lý? | **Đạt** | 19/19 UC có đủ `alt`/`opt` xử lý lỗi xác thực (`401`), vượt quyền (`403`), không tìm thấy/chưa sạch (`404`), khóa chỉ tiêu, quá hạn, lỗi API ngoài và rollback. |
| 2 | Toàn bộ hành vi đã được phân bổ đúng cho các phần tử thiết kế? | **Đạt** | Form chỉ xử lý UI/Fetch; `*ApiController` chỉ ánh xạ DTO; `*Manager` điều phối nghiệp vụ & `@Transactional`; `*DB` xử lý Persistence & khóa; `I*System` đóng gói dịch vụ dùng chung. |
| 3 | Có bất kỳ thông điệp nào đi ra từ Interface không? | **0 vi phạm** | Mọi tương tác đến `I*System` dừng tại giao diện (chỉ có mũi tên gọi vào và mũi tên trả về); hành vi bên trong được chuyển sang *Subsystem Design*. |
| 4 | Có sự nhầm lẫn giữa lớp phân tích và lớp thiết kế không? | **0 vi phạm** | Đã loại bỏ 100% stereotype phân tích (`<<boundary>>`, `<<control>>`, `<<entity>>`), loại bỏ cú pháp `// responsibility()`, và loại bỏ 5 lớp tài khoản con chồng lấp thay bằng `Account–AccountRole–Role`. |
| 5 | Phụ thuộc giữa các gói/hệ thống con có khớp quan hệ giữa các lớp và giữ đúng kiến trúc phân tầng không? | **Đạt** | 100% một chiều từ trên xuống; không có phụ thuộc ngược từ `Business Services` hay `Middleware` lên `Application`; `Application` không phụ thuộc trực tiếp vào 6 implementation `*System`. |
| 6 | Có biểu đồ VOPC ngay sau từng Sequence Diagram và Biểu đồ lớp hợp nhất không? | **Đạt** | Mọi bước thiết kế đều có cặp Sequence → VOPC liền kề; Mục 3.2 cung cấp Biểu đồ lớp hợp nhất từ 19 VOPC. |
