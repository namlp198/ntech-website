# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích |
| --- | --- | --- |
| Trình duyệt | vào | trang công khai và quản trị |
| PostgreSQL | ra | dữ liệu |
| Email, Zalo, lưu trữ file, thanh toán | chưa bật | chờ thông tin xác thực được duyệt |

## Protocols

HTTP; API xác thực `/api/auth/*` (Better Auth), kiểm tra sống `GET /api/health`.

## Ports and addresses

Phát triển: web `http://localhost:3000`; PostgreSQL Docker mở cổng 5433 (`POSTGRES_PORT`).

## Data formats

Schema tại `prisma/schema.prisma`. Thời gian lưu UTC, hiển thị `Asia/Ho_Chi_Minh`; tiền VND là số nguyên (`BigInt`). Biến môi trường theo `.env.example`.
