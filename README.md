# IN4151 — Nhóm 04

Đề tài: **Đặt online, nhận tại cửa hàng**. Dự án SQL Server và C# .NET trên ba trạm Cao Lãnh (CL), Sa Đéc (SD), Hồng Ngự (HNG). Ba laptop kết nối cùng LAN/Wi-Fi tin cậy.

## Thành viên và công việc

| Người | Vai trò | Trạm / phần chính |
| --- | --- | --- |
| Hiếu (TV1) | Nhóm trưởng | CL, phân mảnh ngang, view toàn tỉnh, ghép báo cáo |
| Chiến (TV2) | Thành viên | SD, ERD, Linked Server, MSDTC, giao tác đặt |
| Tú (TV3) | Thành viên | HNG, phân mảnh dọc, nhân bản, giữ hàng |
| Khải (TV4) | Thành viên | Ứng dụng C#, kiểm thử, sơ đồ nghiệp vụ |

**Tài liệu chuẩn:**

1. [Phân công công việc](01_Phan_cong_cong_viec_Nhom04.docx).
2. [Quy ước và dữ liệu chung](02_Quy_uoc_va_du_lieu_chung_Nhom04.docx) — nguồn chuẩn duy nhất cho tên bảng, cột, nghiệp vụ và công nghệ.
3. [Mẫu báo cáo](03_Mau_bao_cao_Nhom04.docx) — cần bổ sung kết quả, ảnh/log chạy thật trước khi nộp.

## Cách làm việc với Git

- `main` là bản đã rà; không sửa trực tiếp trên `main` khi làm việc theo nhóm.
- Mỗi người tạo nhánh ngắn từ `main`: `hieu/bai1-phan-manh`, `chien/bai1-erd`, `tu/bai1-cap-phat`, `khai/bai1-nghiep-vu` (các bài sau đặt nhánh tương tự).
- Chia file riêng cho từng người, ví dụ `bao-cao/bai1/chien-erd.docx`, `sql/SD/`, `sql/HNG/`, `app/`; **không để nhiều người cùng sửa một file Word**. Hiếu ghép bản nộp sau khi kiểm tra. Gửi file sơ đồ gốc cùng ảnh xuất.
- Quy trình: `git switch -c <ten-nhanh>` → sửa → `git add <file>` → `git commit -m "Bai 1: ..."` → đẩy nhánh → nhờ một bạn khác rà → ghép vào `main`.
- Không commit mật khẩu, file cấu hình có bí mật, backup database hoặc dữ liệu khách thật. Nếu cần mẫu cấu hình, tạo file `.example` không có mật khẩu. Khi hai máy không thấy nhau trên LAN, kiểm mạng/port và MSDTC trước khi khẳng định hoàn thành.

## Mốc chung

- Bài 1: bàn giao nội bộ 20h 22/12/2026; hạn trong đề dự kiến 23h 23/12.
- Bài 2: kiểm tích hợp 27/12; hạn dự kiến 23h 28/12.
- Bài 3: tổng duyệt 30/12; demo dự kiến 31/12.
- Báo cáo cuối: chốt minh chứng 05/01/2027, xuất PDF 06/01; hạn trước 07/01.

Kho GitHub của nhóm: https://github.com/HieuIPO/IN4151-Nhom04 (**Public**, theo lựa chọn của Hiếu). Nhóm có thể chia sẻ link này; trước mỗi lần đẩy lên, rà lại file Word và mã nguồn để không công khai thông tin cá nhân, mật khẩu hoặc dữ liệu thật. Thành viên cần được Hiếu mời làm cộng tác viên để đẩy nhánh.
