# Nova Hotel — Đặc tả nghiệp vụ

> Phạm vi: khách sạn 4 sao, 20 phòng, vận hành thật. Tài liệu này là nguồn sự thật cho Giai đoạn 1 (issue #1).
> Các con số (giờ, %, giá) là **giá trị mặc định cấu hình được** trong phần Cài đặt, không viết cứng trong code.

## 1. Thuật ngữ

| Thuật ngữ | Nghĩa |
| --- | --- |
| Booking (Reservation) | Một yêu cầu lưu trú, có thể gồm nhiều phòng |
| Stay (ReservationRoom) | Một phòng cụ thể trong booking, với khoảng thời gian và kiểu bán |
| Kiểu bán (StayType) | `DAILY` theo ngày · `HOURLY` theo giờ · `OVERNIGHT` qua đêm |
| Folio | Sổ chi tiêu của một stay hoặc của công ty; gồm các dòng phí và thanh toán |
| Ngày kinh doanh (Business date) | Ngày kế toán của khách sạn; chỉ đổi khi chạy Night Audit, không theo đồng hồ |
| Night Audit | Thủ tục chốt ngày kinh doanh |
| OOO | Out of order: phòng khóa bảo trì, không bán |

## 2. Danh mục phòng

20 phòng, tầng 2–6, mỗi tầng 4 phòng (`201`…`604`).

| Loại | Mã | Số phòng | Diện tích | Giường | Tối đa | Phòng (đề xuất) |
| --- | --- | --- | --- | --- | --- | --- |
| Superior | SUP | 8 | 25 m² | 1 Queen / 2 Single | 2 NL | 201–204, 301–304 |
| Deluxe | DLX | 6 | 30 m² | 1 King, view phố | 2 NL + 1 TE | 401–404, 501–502 |
| Executive | EXE | 4 | 38 m² | 1 King, sofa, bồn tắm | 2 NL + 1 TE | 503–504, 601–602 |
| Suite | STE | 2 | 55 m² | 1 King + phòng khách | 3 NL | 603–604 |

Tên loại phòng, tiện nghi lưu song ngữ (vi/en).

## 3. Giá

### 3.1 Bảng giá cơ bản (VND, đã gồm ăn sáng với giá ngày)

| Loại | Ngày | Giờ đầu | Mỗi giờ tiếp | Qua đêm |
| --- | --- | --- | --- | --- |
| SUP | 1.400.000 | 350.000 | 100.000 | 900.000 |
| DLX | 1.800.000 | 450.000 | 120.000 | 1.200.000 |
| EXE | 2.500.000 | 600.000 | 150.000 | 1.600.000 |
| STE | 4.000.000 | — | — | — |

Suite chỉ bán theo ngày.

### 3.2 Điều chỉnh theo ngày (áp cho giá ngày và qua đêm)

| Quy tắc | Mặc định |
| --- | --- |
| Cuối tuần (đêm thứ Sáu, thứ Bảy) | +15% |
| Lễ, Tết (lịch do quản lý khai báo) | +30% (thay thế, không cộng dồn với cuối tuần) |
| Giá theo đối tượng (công ty, đại lý) | Ghi đè giá bảng theo hợp đồng |

Giá theo giờ không áp phụ thu cuối tuần/Lễ ở GĐ1.

### 3.3 Phụ thu

| Phụ thu | Mặc định |
| --- | --- |
| Giường phụ | 400.000 / đêm |
| Người lớn thêm (vượt sức chứa, có giường phụ) | tính bằng giường phụ |
| Trẻ em dưới 6 tuổi ngủ chung | miễn phí |

### 3.4 Thuế và phí

- Giá niêm yết **đã gồm** 5% phí phục vụ và VAT (cấu hình `pricesIncludeTax = true`).
- Phiếu thanh toán tách ngược: `giá trước thuế = tổng / (1 + phí phục vụ) / (1 + VAT)`; thuế suất VAT là cấu hình.
- Tiền lưu bằng **số nguyên VND**. Làm tròn từng dòng đến 1.000 đ (half-up) khi tính phần trăm.

## 4. Quy tắc thời gian

| Quy tắc | Mặc định |
| --- | --- |
| Nhận / trả phòng theo ngày | 14:00 / 12:00 |
| Bán giờ: giờ nhận cho phép | 08:00–20:00 |
| Bán giờ: làm tròn | phần lẻ ≥ 15 phút tính 1 giờ; < 15 phút bỏ qua |
| Bán giờ: ngưỡng chuyển đổi | > 4 giờ, hoặc tiền giờ vượt mức trần (xem 4.1) |
| Qua đêm: giờ nhận cho phép | 21:00–02:00 |
| Qua đêm: trả phòng | trước 12:00 |
| Nhận sớm (theo ngày) | 09:00–14:00: +30% giá ngày · 05:00–09:00: +50% · trước 05:00: +1 đêm |
| Trả muộn (theo ngày) | 12:00–15:00: +30% · 15:00–18:00: +50% · sau 18:00: +1 đêm |
| Miễn phí ân hạn | 60 phút nếu còn phòng sạch, lễ tân quyết; khách VIP 120 phút |
| Bán giờ phải trống | Không có booking đến phòng đó trong 4 giờ tới |

### 4.1 Thuật toán tính tiền theo giờ

```
hours = ceil_with_grace(minutes, graceMinutes=15)   // 1h14' → 1 giờ, 1h15' → 2 giờ; tối thiểu 1 giờ
hourlyAmount = firstHour + (hours - 1) * nextHour
cap = (khoảng ở giao với cửa sổ qua đêm) ? overnightRate : dailyRate
if hours > maxHourly(4) or hourlyAmount > cap:
    charge = cap, chuyển stay sang OVERNIGHT hoặc DAILY tương ứng
else:
    charge = hourlyAmount
```

Ví dụ (SUP):

| Nhận | Trả | Thời lượng | Tính | Kết quả |
| --- | --- | --- | --- | --- |
| 10:00 | 11:10 | 1h10' | 1 giờ | 350.000 |
| 10:00 | 12:20 | 2h20' | 3 giờ: 350 + 2×100 | 550.000 |
| 13:00 | 18:30 | 5h30' | > 4 giờ → giá ngày | 1.400.000 |
| 19:00 | 23:30 | 4h30' | > 4 giờ, giao cửa sổ đêm → qua đêm | 900.000 |
| 22:00 | 10:00 hôm sau | — | qua đêm | 900.000 |

### 4.2 Thuật toán tính tiền theo ngày

```
nights = số đêm giữa ngày nhận và ngày trả (theo ngày kinh doanh)
for each night: rate = override ?? base(roomType) × (1 + adjustment(night))
+ phụ thu nhận sớm / trả muộn theo bảng 4
+ phụ thu giường phụ × số đêm
```

Ví dụ: DLX, nhận thứ Sáu 14:00, trả Chủ nhật 12:00 = 2 đêm cuối tuần → 2 × 1.800.000 × 1,15 = 4.140.000.

Mọi tính toán nằm trong **một** `PricingPolicy` thuần ở tầng domain, có test cho từng dòng ví dụ trên.

## 5. Vòng đời booking

```
TENTATIVE (giữ chỗ) ──xác nhận/cọc──▶ CONFIRMED ──check-in──▶ IN_HOUSE ──check-out──▶ CHECKED_OUT
      │                                  │
      └──hết hạn giữ chỗ / hủy──▶ CANCELLED   └──Night Audit, không đến──▶ NO_SHOW
```

- `TENTATIVE` tự hủy sau thời gian giữ chỗ (mặc định 24 giờ) nếu chưa xác nhận.
- Hủy `CONFIRMED`: áp chính sách hủy (GĐ1: mặc định không phạt, quản lý có thể ghi phí hủy thủ công).
- Walk-in và bán giờ/qua đêm tạo booking đi thẳng vào `IN_HOUSE`.
- Chỉ chuyển trạng thái theo mũi tên; mọi chuyển đổi ghi audit log.

## 6. Trạng thái phòng

Hai trục độc lập:

| Trục | Giá trị |
| --- | --- |
| Chiếm dụng (suy ra từ stay) | `VACANT` trống · `OCCUPIED` có khách |
| Buồng phòng | `CLEAN` sạch · `DIRTY` bẩn · `CLEANING` đang dọn · `INSPECTED` đã kiểm tra |
| Khóa | `OOO` bảo trì (kèm lý do, thời hạn) |

- Check-out → `VACANT + DIRTY` và tạo việc dọn phòng.
- Lễ tân chỉ gán phòng `VACANT` + (`INSPECTED` hoặc `CLEAN`, tùy cấu hình) + không `OOO`.
- Night Audit đánh dấu mọi phòng có khách là `DIRTY` (dọn hằng ngày).

## 7. Quy trình

### 7.1 Đặt phòng
1. Chọn ngày, kiểu bán, số khách → hệ thống liệt kê loại phòng còn trống và giá.
2. Chọn loại/phòng, nhập khách đại diện (tên, điện thoại, quốc tịch).
3. Ghi đặt cọc (nếu có) → `CONFIRMED`; không cọc → `TENTATIVE` hoặc `CONFIRMED` theo quyền.
4. Gửi xác nhận song ngữ (khi có internet; nếu không, in/PDF).

Chống đặt trùng: ràng buộc DB không cho hai stay đang hoạt động của cùng phòng có khoảng thời gian giao nhau.

### 7.2 Check-in
1. Tìm booking (Ctrl+K hoặc danh sách khách đến) hoặc tạo walk-in.
2. Gán phòng hợp lệ (mục 6).
3. Nhập giấy tờ từng khách (CCCD/hộ chiếu, ảnh chụp mã hóa).
4. Thu cọc/bảo lãnh nếu cần → mở folio → `IN_HOUSE`.

### 7.3 Trong thời gian ở
Ghi dịch vụ/minibar vào folio, đổi phòng (giữ folio, ghi lý do), gia hạn (kiểm tra trống, tính lại giá).

### 7.4 Check-out
1. Buồng phòng báo minibar (hoặc lễ tân nhập).
2. Hệ thống tính phụ thu trả muộn/chuyển đổi giờ.
3. Chốt folio, thanh toán (có thể tách người trả), in phiếu theo ngôn ngữ của khách.
4. Số dư folio phải = 0 hoặc chuyển công nợ công ty có quyền → `CHECKED_OUT`, phòng `DIRTY`.

### 7.5 Folio
- Dòng phí: tiền phòng, dịch vụ, phụ thu, giảm giá, điều chỉnh. **Không xóa**; sửa sai bằng dòng điều chỉnh âm có lý do.
- Giảm giá vượt ngưỡng của lễ tân (mặc định 10%) cần quản lý duyệt.
- Thanh toán: tiền mặt, thẻ, chuyển khoản/VietQR, ngoại tệ (quy đổi theo tỷ giá ngày), ghi nợ công ty.

### 7.6 Giao ca thu ngân
`tiền đầu ca + thu tiền mặt − chi tiền mặt = tiền bàn giao`. Chênh lệch phải ghi lý do; ca đóng thì không sửa giao dịch trong ca.

### 7.7 Night Audit (khoảng 00:00–02:00)
1. Kiểm tra: ca thu ngân đã đóng, không còn stay quá giờ chưa xử lý.
2. Ghi tiền phòng đêm nay cho mọi stay `DAILY` đang ở.
3. Booking `CONFIRMED` không đến → `NO_SHOW`.
4. Đặt phòng có khách thành `DIRTY`.
5. Sinh báo cáo cuối ngày (công suất, doanh thu theo nhóm, thanh toán) → khóa ngày, tăng ngày kinh doanh.

Chạy lại được an toàn (idempotent theo ngày kinh doanh).

## 8. Dịch vụ

Danh mục song ngữ, có giá và nhóm: Spa · Đưa đón · Giặt là · Minibar · Nhà hàng/Bar (ăn sáng buffet đã gồm giá ngày). Ghi vào folio phòng hoặc bán lẻ (folio khách ngoài).

## 9. Vai trò và quyền (tóm tắt)

| Vai trò | Quyền chính |
| --- | --- |
| Quản trị | Cấu hình, tài khoản, phân quyền, audit log |
| Quản lý | Mọi nghiệp vụ, duyệt giảm giá, hủy giao dịch, báo cáo |
| Kinh doanh | Giá, hợp đồng công ty/đại lý, đặt phòng |
| Lễ tân | Đặt phòng, check-in/out, đổi phòng, thu tiền, giảm giá ≤ ngưỡng |
| Thu ngân/Kế toán | Folio, thanh toán, giao ca, Night Audit |
| Buồng phòng | Trạng thái dọn phòng, minibar (không xem giá, thanh toán) |
| Kỹ thuật | Khóa/mở OOO, phiếu bảo trì |
| Dịch vụ | Ghi dịch vụ vào folio |

## 10. Dữ liệu cá nhân

Ảnh giấy tờ mã hóa khi lưu; chỉ vai trò có quyền mới xem; mỗi lần xem ghi audit log (Nghị định 13/2023/NĐ-CP).
