# Architecture

## Context

Modular monolith theo năng lực, dùng Next.js App Router, PostgreSQL qua Prisma, đăng nhập bằng Better Auth (Owner/Admin bắt buộc TOTP). Chi tiết: [architecture/README.md](architecture/README.md).

## Modules

| Module | Trách nhiệm | Phụ thuộc |
| --- | --- | --- |
| `app/` | route, trang render phía server, API | `modules/`, `components/` |
| `components/` | UI dùng lại cho shop và admin | |
| `modules/` | catalog, content, orders, quotes, auth, analytics, notifications | `lib/` |
| `lib/` | database, bảo mật, lưu trữ, kiểm tra dữ liệu | |
| `prisma/` | schema, migration, seed Owner | |
| `worker/` | xử lý outbox | |

`modules/` không phụ thuộc `app/` hay `components/`.

## Folder structure

Như bảng trên, thêm `tests/` (unit, integration, e2e dự phòng), `infra/` (Docker), `docs/` (kế hoạch, ADR, runbook, handoff).

## Internal communication

`app/` gọi trực tiếp `modules/`. Việc nền đi qua bảng outbox (`OutboxEvent`) và được `worker/` xử lý.
