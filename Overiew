# TimeSheetClone — Tổng quan Backend

> **Bắt đầu code:** 22/04/2026 (tuần này) | Hiện tại đang ở **Week 1**
>
> 5 tuần: Week 1 → Week 2 → Week 3 → Week 4 → Week 5 (test)

---

## 1. Giới thiệu

**TimeSheetClone** là một hệ thống quản lý timesheet và nghỉ phép được viết bằng **NestJS** (backend) kết hợp **Angular** (frontend), sử dụng **MySQL** làm database. Hệ thống được thiết kế theo kiến trúc **Module-Entity-Service-Controller** quen thuộc của NestJS, tuân thủ nguyên tắc **Clean Architecture** với separation of concerns rõ ràng.

---

## 2. Kiến trúc project

```
backend/src/
├── main.ts                  # Entry point, bootstrap server port 5000
├── app.module.ts            # Root module, import tất cả module con
├── app.controller.ts        # Root controller (health check)
├── app.service.ts           # Root service
├── entities/                # TypeORM entities (database models)
├── enums/                   # TypeScript enums
├── auth/                    # Authentication module
│   ├── auth.controller.ts  # Login endpoint
│   ├── auth.service.ts      # JWT generation, password verify
│   └── dto/
├── guards/                  # NestJS guards
│   ├── auth.guard.ts        # JWT verification guard
│   └── role.guard.ts        # Role-based access control guard
├── helpers/                 # Helper utilities
├── session/                 # Session management
├── types/                   # TypeScript type definitions
└── user/                    # User module
    ├── user.controller.ts
    ├── user.service.ts
    └── user.module.ts
```

**Công nghệ sử dụng:**

| Layer | Công nghệ |
|-------|-----------|
| Framework | NestJS (Node.js) |
| ORM | TypeORM |
| Database | MySQL |
| Authentication | JWT (jsonwebtoken) |
| Validation | class-validator + ValidationPipe |
| Session | express-session + passport |
| API Port | 5000 |

---

## 3. Các Module chính

Hệ thống được chia thành các module độc lập, mỗi module chịu trách nhiệm cho một domain nghiệp vụ riêng biệt:

| Module | Mô tả |
|--------|--------|
| **Auth** | Xác thực người dùng, đăng nhập, tạo JWT token |
| **User** | Quản lý tài khoản người dùng (CRUD, profile) |
| **Branch** | Quản lý chi nhánh công ty |
| **Position** | Quản lý chức vụ (Developer, PM, Designer...) |
| **Level** | Quản lý cấp bậc kỹ năng (Intern → Senior, 16 cấp) |
| **WorkingTime** | Quản lý ca làm việc, giờ làm việc |
| **Project** | Quản lý dự án (tên, mã, loại, thời gian, trạng thái) |
| **Client** | Quản lý khách hàng |
| **Task** | Quản lý công việc trong dự án |
| **Timesheet** | Ghi log giờ làm việc hàng ngày |
| **AbsenceDay** | Quản lý đơn xin nghỉ phép |
| **DayOff** | Quản lý ngày nghỉ cố định (lễ, tết) |
| **Notification** | Quản lý thông báo, tích hợp Komu |

---

## 4. Các Enums quan trọng

### ROLES — Vai trò người dùng

```
ADMIN  — Quản trị viên: toàn quyền trên hệ thống
MOD    — PM (Project Manager): quản lý dự án, duyệt timesheet
USER   — Nhân viên: ghi log giờ, xin nghỉ phép
```

### ProjectType — Loại dự án

```
0: TM           — Time & Material
1: FixedPrice   — Giá cố định
2: NonBill      — Không tính phí
3: ODC          — Offshore Development Center
4: Product      — Sản phẩm nội bộ
5: Training     — Dự án đào tạo
6: NoSalary     — Tình nguyện / Không lưng
```

### UserType — Loại hợp đồng

```
0: None         — Chưa xác định
1: Internship   — Thực tập sinh
2: Staff        — Nhân viên chính thức
3: Collaborator — Cộng tác viên
```

### LevelEnum — 16 cấp bậc

```
intern_0 → intern_3     (4 cấp thực tập)
freshM → freshP         (3 cấp fresher)
juniorM → juniorP       (3 cấp junior)
middleM → middleP       (3 cấp mid-level)
seniorM → seniorP        (3 cấp senior)
```

### TaskType — Loại công việc

```
0: CommonTask   — Công việc thông thường
1: OtherTask   — Công việc khác
```

---

## 5. Luồng Authentication

Hệ thống sử dụng **JWT** (JSON Web Token) để xác thực:

```
┌─────────────┐     POST /api/TokenAuth/Authenticate      ┌──────────────┐
│   Client    │ ──────────────────────────────────────▶  │ AuthController│
└─────────────┘         { userName/email, password }     └──────┬───────┘
                                                                     │
                                                                     ▼
                                                          ┌───────────────────┐
                                                          │   AuthService     │
                                                          │ 1. Tìm user theo  │
                                                          │    email/username │
                                                          │ 2. bcrypt.compare │
                                                          │    password       │
                                                          │ 3. jwtService.    │
                                                          │    signAsync()    │
                                                          └─────────┬─────────┘
                                                                    │
                                                                    ▼
                                                          ┌───────────────────┐
                                                          │  Trả về JWT:      │
                                                          │  accessToken      │
                                                          │  expireInSeconds  │
                                                          └───────────────────┘
```

**AuthGuard** hoạt động trên mọi protected endpoint:

```
Request → Authorization: Bearer <token>
       → AuthGuard.verify(token)
       → jwtService.verifyAsync()
       → Gắn user vào request.currentUser
       → Cho phép đi tiếp hoặc throw ForbiddenException
```

---

## 6. Phân quyền theo Role

```
┌─────────────────────────────────────────────────────────────┐
│                        ADMIN                                 │
│  • Quản lý toàn bộ: User, Project, Branch, Position...     │
│  • Duyệt/Từ chối Timesheet                                 │
│  • Duyệt/Từ chối Đơn nghỉ phép                             │
│  • Khóa/Mở khóa Timesheet                                   │
│  • Quản lý ngày nghỉ cố định (DayOff)                       │
│  • Quản lý thông báo hệ thống                               │
├─────────────────────────────────────────────────────────────┤
│                        MOD (PM)                              │
│  • Quản lý dự án (tạo, sửa, archive)                       │
│  • Duyệt/Từ chối Timesheet của team                        │
│  • Gán user vào project                                     │
├─────────────────────────────────────────────────────────────┤
│                        USER                                  │
│  • Ghi log giờ làm việc (Timesheet)                         │
│  • Submit timesheet để duyệt                                │
│  • Tạo đơn xin nghỉ phép                                    │
│  • Xem thống kê timesheet của mình                          │
│  • Cập nhật profile cá nhân                                  │
└─────────────────────────────────────────────────────────────┘
```

### Chi tiết RoleGuard

- **RoleGuard** nhận vào một mảng `roles[]` cho phép
- Kiểm tra `request.currentUser.role` có nằm trong danh sách cho phép không
- Trả về `true` (cho phép) hoặc `false` (Forbidden)

---

## 7. Các luồng nghiệp vụ chính

### Luồng Timesheet

```
USER ghi giờ → (draft) → USER submit → (pending) → MOD/ADMIN duyệt → (approved)
                                                            ↓
                                                     (rejected) ← MOD/ADMIN từ chối
```

- User ghi log giờ làm việc cho từng task trong ngày
- Sau khi hoàn thành, submit để chờ duyệt
- PM hoặc Admin duyệt hoặc từ chối kèm lý do
- Timesheet đã khóa (lock) thì không thể chỉnh sửa

### Luồng Nghỉ phép

```
USER tạo đơn → (draft) → USER gửi → (pending) → ADMIN duyệt → (approved)
                                                          ↓
                                                   (rejected) ← ADMIN từ chối
```

- User chọn loại nghỉ phép, ngày bắt đầu/kết thúc
- Hệ thống kiểm tra số ngày nghỉ còn lại (leave balance)
- Admin duyệt hoặc từ chối
- Thông báo được gửi qua Komu webhook khi có cập nhật

### Luồng Dự án

```
ADMIN tạo Project → Gán User/PM vào Project → Tạo Task → User log giờ vào Task
```

- Project có nhiều loại (TM, ODC, Product...)
- User được gán vào project qua relation M2M
- Task thuộc về project, User ghi giờ vào task đó

---

## 8. Entity chính

### User Entity

```typescript
User {
  id, userName, emailAddress, name, surname, phoneNumber, password (@Exclude)
  address, userCode, jobTitle, avatarPath, sex, isStopWork
  basicTranner, status, type (UserType)
  roleNames: ROLES (default: USER)
  permissions

  Relations:
  - salary: OneToOne -> Salary
  - level: OneToOne -> Level
  - workingtime: OneToOne -> Workingtime
  - branch: ManyToOne -> Branch
  - position: ManyToOne -> Position
  - projects: ManyToMany -> Project[]
}
```

### Project Entity

```typescript
Project {
  id, name, code, status, timeStart, timeEnd, note
  typeProject (ProjectType), isAllUserBelongTo

  Relations:
  - client: ManyToOne -> Client
  - tasks: ManyToMany -> Task[]
  - users: ManyToMany -> User[]
  - notification: OneToOne -> Notification
}
```

---

## 9. Database Configuration

- **Type:** MySQL
- **Host/Port/Username/Password/Database:** từ environment variables
- **Entities:** User, Client, Level, Notification, Position, Salary, Task, Workingtime, Branch, Project
- ** synchronize:** `true` (auto-sync schema — chỉ dùng trong development)

---

## 10. 5-Week Backend Plan

| Tuần | Thời gian | Nội dung |
|------|-----------|----------|
| **Week 1** | 22/04 → 28/04 | Cơ sở hạ tầng: Branch, Position, Level, WorkingTime, Auth nâng cao, User CRUD |
| **Week 2** | 29/04 → 02/05 | Quản lý Dự án: Client CRUD, Project CRUD, Task CRUD, GetFilter |
| **Week 3** | 05/05 → 09/05 | Timesheet core: Entity, CRUD, Submit/Approve workflow, Lock/Unlock, Stats |
| **Week 4** | 12/05 → 16/05 | Nghỉ phép: DayOff, AbsenceType, AbsenceDay, Approve/Reject, Notification, Komu integration |
| **Week 5** | 19/05 → 23/05 | Testing: Unit Tests, Integration Tests, Smoke Tests, Swagger, Performance, Security audit |

---

## 11. Mục tiêu sau 5 tuần

- ~35 endpoints RESTful hoạt động đầy đủ
- JWT authentication với refresh token và blacklist
- Role-based access control: Admin / PM / User
- Timesheet workflow: draft → submit → approve/reject → lock
- Absence workflow: draft → submit → approve/reject → leave balance
- Notification + Komu webhook integration
- Full test coverage: Unit + Integration + Smoke tests
- Swagger API documentation
- Performance optimized: index, no N+1 queries
- Security audit: SQL injection, XSS, CORS, rate limiting
