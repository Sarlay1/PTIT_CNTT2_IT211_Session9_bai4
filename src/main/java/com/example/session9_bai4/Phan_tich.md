# Phân tích cấu hình Logback đa môi trường

## 1. Môi trường DEV

### Mục đích
- Hỗ trợ lập trình viên debug nhanh.
- Quan sát log trực tiếp trên Console.
- Hiển thị nhiều thông tin chi tiết.

### Đặc điểm
- Log level: DEBUG
- In log ra Console
- Không cần lưu file
- Ưu tiên dễ đọc và dễ debug

---

## 2. Môi trường PROD

### Mục đích
- Theo dõi hệ thống thực tế.
- Lưu lịch sử lỗi để audit/debug production.
- Tránh đầy ổ cứng server.

### Đặc điểm
- Log level: INFO
- Ghi log ra file app.log
- Tự động rotate file khi vượt 10MB
- Giữ log tối đa 30 ngày
- Có nén file log cũ

---

## 3. Vì sao phải tách DEV và PROD ?

### DEV
- Dev cần nhiều log để debug.
- Console tiện quan sát realtime.

### PROD
- Nếu bật DEBUG sẽ sinh cực nhiều log.
- Có thể gây đầy disk và giảm hiệu năng.
- Cần lưu log ổn định và quản lý dung lượng.