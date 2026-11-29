# Nova Hotel — Mô hình dữ liệu

Schema đầy đủ: [`prisma/schema.prisma`](../prisma/schema.prisma) (đã chạy `prisma validate`).

## Quy ước

- Tiền: số nguyên VND. Phần trăm làm tròn từng dòng đến 1.000 đ.
- Thời gian: lưu UTC (`timestamptz`), hiển thị `Asia/Ho_Chi_Minh`. Ngày kế toán dùng cột `businessDate` (kiểu `date`), lấy từ `BusinessDay` đang mở, không lấy từ đồng hồ.
- Song ngữ: dữ liệu danh mục có cặp cột `nameVi` / `nameEn`; dòng folio lưu cả `descriptionVi` / `descriptionEn` tại thời điểm ghi để phiếu in lại không đổi.
- Folio chỉ thêm (append-only): không UPDATE/DELETE `FolioLine`, `Payment`; sửa sai bằng dòng đảo (`reversesId`).
- Cấu hình (`Setting`) lưu JSON có schema Zod: `timeRules`, `tax`, `hotelInfo`, `discountThresholdPct`, `holdHours`.

## Nhóm bảng theo module

| Module | Bảng |
| --- | --- |
| identity | User, Role, Permission, UserRole, RolePermission, AuditLog |
| property | Setting, ExchangeRate |
| rooms | RoomType, Room, OutOfOrder |
| pricing | BaseRate, Holiday, CompanyRate |
| guests | Guest, GuestDocument, Company |
| reservations | Reservation, Stay, StayGuest |
| billing | Folio, FolioLine, Payment, CashierShift |
| services | ServiceItem |
| housekeeping | HousekeepingTask |
| audit | BusinessDay, NightAuditRun |

## Chống đặt trùng phòng (migration SQL bổ sung)

Prisma chưa khai báo được exclusion constraint, nên thêm vào migration đầu tiên:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE "Stay"
  ADD CONSTRAINT stay_no_overlap
  EXCLUDE USING gist (
    "roomId" WITH =,
    tstzrange("startAt", "endAt", '[)') WITH &&
  )
  WHERE ("roomId" IS NOT NULL AND status IN ('RESERVED', 'IN_HOUSE'));
```

Ứng dụng vẫn kiểm tra trước (để báo lỗi thân thiện), DB là chốt chặn cuối khi hai lễ tân thao tác cùng lúc.

## Folio cấm sửa/xóa (migration SQL bổ sung)

```sql
CREATE FUNCTION forbid_mutation() RETURNS trigger AS $$
BEGIN RAISE EXCEPTION 'append-only table'; END; $$ LANGUAGE plpgsql;

CREATE TRIGGER folio_line_append_only BEFORE UPDATE OR DELETE ON "FolioLine"
  FOR EACH ROW EXECUTE FUNCTION forbid_mutation();
CREATE TRIGGER payment_append_only BEFORE UPDATE OR DELETE ON "Payment"
  FOR EACH ROW EXECUTE FUNCTION forbid_mutation();
```

## Dữ liệu mẫu (seed, issue #14)

- 4 loại phòng, 20 phòng theo đặc tả mục 2; bảng giá mục 3.1.
- 8 vai trò và quyền mặc định; mỗi vai trò 1 tài khoản demo.
- Dịch vụ mẫu: spa 60', đưa đón sân bay, giặt là theo kg, minibar (nước, bia, snack), vài món nhà hàng/bar.
- Lịch Lễ năm hiện tại.
