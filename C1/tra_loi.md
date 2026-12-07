# Trả lời bài C1: Việc đến hạn hôm nay

## Các dòng sai trong diff và hậu quả

1. **Dòng `+  const today = now.toISOString().slice(0, 10);`**
   Hàm `toISOString()` lấy ngày theo giờ UTC thay vì giờ máy (đáng lẽ phải dùng `todayLocal(now)` có sẵn trong mã nền). Hậu quả là ở múi giờ Việt Nam (UTC+7), trong khoảng 00:00–06:59 sáng (như lúc 06:30 ngày 08/12), ngày UTC vẫn chậm lại là ngày hôm trước (`2026-12-07`) khiến mục này hiện sai việc của hôm qua (hoặc nhảy sang ngày mai ở múi giờ âm vào buổi tối).

2. **Dòng `+  return tasks.filter(t => t.due === today);`**
   Biểu thức lọc thiếu điều kiện kiểm tra việc chưa xong (`!t.done`) theo đúng định nghĩa của bài. Hậu quả là những việc đã hoàn thành nhưng có hạn là hôm nay (như `T5` ngày `2026-12-07`) vẫn bị đưa vào danh sách "Hôm nay cần xong".
