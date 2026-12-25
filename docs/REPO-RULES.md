# Repo rules

## Rules

- Logic nghiệp vụ nằm trong `modules/`; `app/` chỉ ghép.
- Mọi thao tác và truy vấn admin phải kiểm quyền ở server; ẩn nút không phải phân quyền.
- Đổi kiến trúc phải thêm ADR trong `docs/decisions/`.
- Chạy `pnpm check` trước khi tổng kết, hoặc nói rõ vì sao không chạy được.

## Special handling

- `.env` chỉ ở máy; `.env.example` chỉ chứa placeholder. Không có tài khoản admin mặc định.
- Nội dung demo phải có nhãn `Dữ liệu demo`, không trình bày như dữ liệu công ty thật.
- Tích hợp ngoài giữ tắt cho tới khi có thông tin xác thực được duyệt.

## Exceptions

N/A: chưa có ngoại lệ.
