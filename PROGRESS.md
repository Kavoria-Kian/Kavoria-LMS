# PROGRESS

Đọc file này đầu mỗi phiên. Chỉ làm v1, không thêm tính năng của bản sau.

## Trạng thái

- Đang làm: **Bước 1** (repo, `.gitignore`, README)
- Tiếp theo: Bước 2 (FastAPI và `/health`)

## Các bước v1

**A. Nền tảng**
- [ ] 1. Repo, `.gitignore`, README
- [ ] 2. FastAPI và `/health`
- [ ] 3. PostgreSQL và `.env`
- [ ] 4. SQLAlchemy, Alembic
- [ ] 5. pytest

**B. Học viên**
- [ ] 6. Model, migration
- [ ] 7. API, test
- [ ] 8. React/TypeScript cơ bản
- [ ] 9. Trang học viên

**C. Lớp**
- [ ] 10. Lớp và lịch cố định
- [ ] 11. Ghi danh
- [ ] 12. Trang lớp và chi tiết lớp

**D. Điểm danh**
- [ ] 13. Sinh và dời buổi
- [ ] 14. API điểm danh
- [ ] 15. Trang điểm danh

**E. Học phí**
- [ ] 16. Tạo khoản thu
- [ ] 17. Ghi nhận và hủy thanh toán
- [ ] 18. Trang học phí

**F. Hoàn thiện**
- [ ] 19. Dữ liệu giả, backup thủ công
- [ ] 20. README, ảnh màn hình, `v1.0.0`

## Quyết định đã chốt (2026-12-30)

**Công nghệ:** FastAPI, SQLAlchemy 2, Alembic, pytest, `uv`; PostgreSQL chạy bằng image Docker có sẵn; React, Vite, TypeScript, TanStack Query. Tự viết Dockerfile để đến v3.

**Phạm vi:** v1 có một người quản lý, chạy local, chưa đăng nhập. Không đưa lên internet trước v2.

**Database (8 bảng):** `students`, `classes`, `class_schedules`, `enrollments`, `class_sessions`, `attendances`, `invoices`, `payments`.
- Nghỉ rồi vào lại: tạo enrollment mới. Mỗi học viên có tối đa một enrollment đang mở trong mỗi lớp.
- Buổi học sinh từ lịch cố định theo tháng, giữ ngày gốc để sinh lại không trùng. Đổi lịch không ảnh hưởng buổi đã tạo.
- Buổi đã điểm danh thì không dời hoặc hủy được.
- Điểm danh: có mặt, đi muộn, vắng có phép, vắng không phép.
- Học phí theo tháng, mỗi lớp một mức. Invoice chép mức phí lúc tạo; người quản lý sửa tay khi cần và ghi lý do.
- Được đóng nhiều lần, không vượt số còn thiếu. Nhập nhầm thì đánh dấu `voided_at`, không xóa.
- Trạng thái đóng tiền tính từ tổng payments, không lưu riêng.
- Tiền là số nguyên VND.

**API:** tiền tố `/api/v1`.

**Giao diện:** theo `docs/design/ui-v1.pdf`.

**Git:** repo public `tutoring-lms`, chứa cả backend và frontend. GitHub Flow: Issue, nhánh ngắn, PR, merge, xóa nhánh. Conventional Commits, commit và PR bằng tiếng Anh. Tag `v1.0.0` khi xong v1.

**Dữ liệu:** repo và demo chỉ dùng dữ liệu giả.

## Trình độ và cách học

- Python: vững. FastAPI: khoảng nửa năm. SQL: khoảng 3 tháng. React/TypeScript: mới, cần giải thích kỹ.
- Khoảng 14 giờ mỗi tuần, không có hạn chót.
