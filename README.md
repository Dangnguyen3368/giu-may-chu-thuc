# Giữ máy chủ thức

Lịch GitHub Actions gọi các web app của iFix Laptop mỗi 15 phút trong giờ làm việc (6h–21h giờ Việt Nam),
để máy chủ gói miễn phí (Vercel Hobby, Supabase Free) không "ngủ" làm lượt mở đầu bị chậm.

Thêm app khác: bổ sung địa chỉ vào danh sách `url` trong `.github/workflows/giu-may-chu.yml`
(app cần có `/api/health` và `/login`, hoặc sửa lệnh `curl` cho phù hợp).
