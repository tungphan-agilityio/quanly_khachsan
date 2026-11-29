# Nova Hotel — Kiến trúc (Clean Architecture)

## 1. Nguyên tắc

- 4 tầng, phụ thuộc chỉ hướng vào trong: `presentation → application → domain`, `infrastructure → application/domain`.
- **Domain** là TypeScript thuần: không import Next.js, React, Prisma, `Date.now()` (thời gian qua port `Clock`).
- **Application** chứa use case; giao tiếp với bên ngoài qua **port** (interface). Use case nhận port qua constructor.
- **Infrastructure** hiện thực port (Prisma, Auth.js, lưu file, email). Prisma model ≠ domain entity; mapper nằm ở đây.
- **Presentation** = route Next.js + Server Action + component. Server Action chỉ: validate (Zod) → kiểm quyền → gọi use case → đổi `Result` lỗi thành thông báo i18n.
- Composition root `src/di` nối port với adapter. Test dùng adapter giả (in-memory).
- CI chặn import sai tầng (dependency-cruiser).

## 2. Cấu trúc thư mục

```
app/[locale]/(auth)/login
app/[locale]/(app)/{dashboard,rooms,reservations,frontdesk,folios,housekeeping,services,night-audit,settings}
src/
  modules/
    <module>/
      domain/          entity, value object, rule, domain error
      application/     use-cases/, ports/, dto/
      infrastructure/  prisma-<x>.repository.ts, mappers
      presentation/    actions.ts (server actions), components/
  shared/
    domain/            Money, DateRange, BusinessDate, Result, DomainError
    application/       ports chung: Clock, UnitOfWork, CurrentUser, AuditLogger
    infrastructure/    prisma client, auth, i18n, logger
    presentation/      ui (shadcn), theme, layout
  di/                  container.ts
messages/{vi,en}.json
prisma/schema.prisma
```

## 3. Module (bounded context)

| Module | Trách nhiệm | Entity / Value object chính |
| --- | --- | --- |
| `identity` | Đăng nhập, vai trò, quyền | User, Role, Permission |
| `property` | Thông tin khách sạn, cấu hình, thuế | Hotel, Setting, TaxConfig, TimeRules |
| `rooms` | Loại phòng, phòng, trạng thái phòng, OOO | RoomType, Room, HousekeepingStatus |
| `pricing` | Bảng giá, lịch Lễ, phụ thu, **PricingPolicy** | RatePlan, RateCalendar, Surcharge, Quote |
| `guests` | Hồ sơ khách, giấy tờ, công ty | Guest, GuestDocument, Company |
| `reservations` | Booking, stay, chống trùng, tape chart | Reservation, Stay (StayType), StayPeriod |
| `frontdesk` | Check-in/out, walk-in, đổi phòng, gia hạn | (điều phối reservations, rooms, billing) |
| `billing` | Folio, dòng phí, thanh toán, giao ca | Folio, FolioLine, Payment, CashierShift, Money |
| `services` | Danh mục dịch vụ, ghi dịch vụ | ServiceItem, ServiceCategory |
| `housekeeping` | Việc dọn phòng, minibar | HousekeepingTask |
| `audit` | Night Audit, ngày kinh doanh, báo cáo ngày | BusinessDay, NightAuditRun |
| `reporting` | Dashboard, báo cáo | (read model) |

Module chỉ gọi module khác qua use case hoặc port công khai của nó, không đọc bảng của module khác.

## 4. Use case Giai đoạn 1

| Module | Use case |
| --- | --- |
| identity | `SignIn`, `ChangePassword`, `CreateUser`, `AssignRole` |
| property | `UpdateSettings`, `UpdateTimeRules` |
| rooms | `CreateRoomType`, `CreateRoom`, `SetHousekeepingStatus`, `PutRoomOutOfOrder`, `ReturnRoomToService`, `GetRoomBoard` |
| pricing | `UpsertBaseRates`, `UpsertHoliday`, `QuoteStay` |
| guests | `CreateGuest`, `UpdateGuest`, `AttachGuestDocument`, `SearchGuests` |
| reservations | `SearchAvailability`, `CreateReservation`, `ConfirmReservation`, `ModifyReservation`, `CancelReservation`, `GetTapeChart` |
| frontdesk | `CheckIn`, `WalkIn`, `MoveRoom`, `ExtendStay`, `CheckOut` |
| billing | `PostCharge`, `PostAdjustment`, `ApplyDiscount`, `TakePayment`, `SplitFolio`, `OpenShift`, `CloseShift` |
| services | `UpsertServiceItem`, `PostServiceToRoom` |
| housekeeping | `ListRoomsToClean`, `StartCleaning`, `FinishCleaning`, `InspectRoom`, `RecordMinibar` |
| audit | `RunNightAudit` |
| reporting | `GetTodayDashboard`, `GetEndOfDayReport` |

## 5. Port chính

| Port | Hiện thực GĐ1 |
| --- | --- |
| `Clock` | `SystemClock` (Asia/Ho_Chi_Minh) · `FixedClock` cho test |
| `UnitOfWork` | Prisma `$transaction` |
| `CurrentUser` / `PermissionChecker` | Auth.js session |
| `AuditLogger` | bảng `AuditLog` |
| `*Repository` (mỗi aggregate) | Prisma |
| `DocumentStorage` | ổ đĩa máy chủ, mã hóa AES-GCM |
| `Notifier` (email xác nhận) | SMTP, bỏ qua khi offline |
| `PdfRenderer` | phiếu thanh toán, xác nhận đặt phòng |

## 6. Ví dụ luồng `CheckIn`

```
Server Action checkInAction(formData)
  → Zod parse → PermissionChecker.require('frontdesk.checkin')
  → CheckIn.execute({ reservationId, roomId, guests, deposit })
       UnitOfWork:
         reservation = ReservationRepository.get(id)
         room        = RoomRepository.get(roomId)
         room.assertAssignable()                 // domain rule mục 6
         reservation.checkIn(roomId, Clock.now()) // domain state machine
         folio = Folio.open(reservation)
         deposit && folio.addPayment(deposit)
         save all; AuditLogger.log(...)
  ← Result<CheckInResult, DomainError>
  → map lỗi → t('errors.roomNotClean') ...
```

## 7. Kiểm thử

| Tầng | Công cụ | Mục tiêu |
| --- | --- | --- |
| domain | Vitest | PricingPolicy (mọi ví dụ trong đặc tả), state machine booking/phòng, Folio |
| application | Vitest + repository in-memory + FixedClock | Mỗi use case: đường chính + lỗi chính |
| infrastructure | Vitest + PostgreSQL thật (Docker) | Repository, ràng buộc chống trùng |
| presentation | Playwright | Đặt phòng → check-in → ghi dịch vụ → check-out → Night Audit |
