<p align="center"><img src="docs/brand/logo-512-transparent.png" width="96" alt="Nova Hotel"></p>
<h1 align="center">Nova Hotel</h1>
<p align="center"><em>Innovation</em></p>

Ứng dụng web quản lý vận hành khách sạn 4 sao, 20 phòng (PMS). Chạy local-first trên máy chủ tại khách sạn, giao diện song ngữ Việt/Anh, theme sáng/tối.

## Tài liệu

| Tài liệu | Nội dung |
| --- | --- |
| [Đặc tả nghiệp vụ](docs/01-dac-ta-nghiep-vu.md) | Phòng, giá ngày/giờ/qua đêm, quy tắc thời gian, vòng đời booking, trạng thái phòng, quy trình |
| [Kiến trúc](docs/02-kien-truc.md) | Clean Architecture, module, use case, port, kiểm thử |
| [Mô hình dữ liệu](docs/03-du-lieu.md) | Quy ước, nhóm bảng, ràng buộc chống đặt trùng |
| [Schema Prisma](prisma/schema.prisma) | Schema Giai đoạn 1 |
| [Wireframe](docs/wireframes/README.md) | Màn hình chính, sáng/tối, vi/en |

## Công nghệ

Next.js (App Router) + TypeScript · Tailwind + shadcn/ui · next-intl · next-themes · PostgreSQL + Prisma · Docker Compose · Vitest + Playwright.

## Lộ trình

Theo dõi trên GitHub Issues: GĐ1 MVP vận hành (#1), GĐ2 hoàn thiện nghiệp vụ (#2), GĐ3 tài chính và mở rộng (#3), GĐ4 kênh bán (#4).
