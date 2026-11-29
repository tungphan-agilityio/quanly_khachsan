# Wireframe màn hình chính

Wireframe mức trung bình (bố cục, nội dung, luồng), chưa phải thiết kế cuối. Nguồn: [`wireframes.html`](wireframes.html), mở trực tiếp trên trình duyệt với tham số `?screen=board|tape|checkin|folio|hk|dash&lang=vi|en&theme=light|dark`.

| Màn hình | Ảnh |
| --- | --- |
| Sơ đồ phòng (lễ tân, trang chủ) | [sáng · vi](board-vi-light.png) · [tối · en](board-en-dark.png) |
| Lịch phòng (tape chart) | [sáng · vi](tape-vi-light.png) |
| Check-in, bước 2 | [sáng · vi](checkin-vi-light.png) |
| Folio / check-out | [sáng · en](folio-en-light.png) · [tối · vi](folio-vi-dark.png) |
| Buồng phòng (điện thoại) | [sáng · vi](hk-vi-light.png) · [tối · en](hk-en-dark.png) |
| Tổng quan (quản lý) | [tối · vi](dash-vi-dark.png) |

## Quyết định giao diện thể hiện trong wireframe

- Thanh đầu trang: logo Nova Hotel + slogan, tìm nhanh Ctrl+K, chuyển VI/EN, đổi theme, tài khoản.
- Xanh thương hiệu `#0BFF7B` chỉ dùng cho nút chính, mục đang chọn, ngôn ngữ đang chọn; **không** dùng cho trạng thái phòng.
- Màu trạng thái phòng: xanh dương = trống sạch, tím = có khách, cam = chờ dọn, sọc xám = bảo trì; luôn kèm chữ để không phụ thuộc màu.
- Nhãn "Đến hôm nay" / "Đi hôm nay" trên ô phòng; bấm ô phòng mở thao tác nhanh.
- Check-in 3 bước: Phòng → Khách & giấy tờ → Cọc & xác nhận; chỉ hiện phòng sạch, đã kiểm tra.
- Folio chỉ thêm dòng; thanh toán nhiều phương thức; in phiếu theo ngôn ngữ của khách.
- Buồng phòng trên điện thoại: nút lớn ≥ 44 px, mỗi phòng một thẻ.

Số liệu trong ảnh là dữ liệu giả, khớp quy tắc giá trong đặc tả (ví dụ tiền phòng Deluxe đêm thứ Sáu, thứ Bảy = 1.800.000 × 1,15 = 2.070.000).
