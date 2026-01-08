# BÁO CÁO CHỨC NĂNG CÒN THIẾU

## 📋 Tổng quan

Dựa trên phân công nhiệm vụ của nhóm, đây là danh sách các chức năng còn thiếu hoặc cần hoàn thiện:

---

## 1. Trần Đại Đức - Người dùng backend ⚠️

### ✅ Đã hoàn thành:
- ✅ Authentication: đăng ký/đăng nhập/đăng xuất/session
- ✅ Reset mật khẩu (reset_request.php, reset_password.php)
- ✅ Tài khoản người dùng: profile, đổi mật khẩu, avatar upload
- ✅ Comments/review (add_review.php)
- ✅ Payment: tích hợp gateway (VNPAY)
- ✅ Google Maps: chọn địa chỉ trong checkout

### ❌ Còn thiếu/Hoàn thiện:
1. **Email notifications thực sự** ⚠️
   - Hiện tại: Chỉ dùng `mail()` placeholder trong reset_password.php
   - Cần: Tích hợp SMTP mailer (PHPMailer/SwiftMailer)
   - Ảnh hưởng: Reset password không gửi email thực sự

---

## 2. Trần Duy Ngọc - Database & Backend ⚠️⚠️

### ✅ Đã hoàn thành:
- ✅ Schema DB (nhiều bảng: product, order, user, category, etc.)
- ✅ Transaction (trong add_to_cart.php, checkout)
- ✅ Index cơ bản

### ❌ Còn thiếu:
1. **Migration/Seed data** ⚠️
   - Cần: Script migration versioned
   - Cần: Seed data cho development/testing

2. **Stored Procedures** ⚠️⚠️
   - Hiện tại: Không có stored procedures
   - Cần: Stored procedures cho các thao tác phức tạp
   - Ví dụ: `sp_process_checkout`, `sp_update_stock`

3. **Backup/Restore** ❌
   - Chưa có: Script backup database tự động
   - Chưa có: Tool restore database

4. **Tối ưu Performance** ⚠️
   - Cần kiểm tra: Query optimization
   - Cần kiểm tra: Index missing
   - Cần: Query caching (nếu cần)

---

## 3. Nguyễn Đình Hoàng - Frontend ✅

### ✅ Đã hoàn thành:
- ✅ Product listing/filter/search
- ✅ Product detail page
- ✅ Wishlist UI + AJAX
- ✅ Add to cart UI, cart update
- ✅ Frontend validation & CSRF token
- ✅ Comment UI (trong product_detail.php)

**Không thiếu gì!**

---

## 4. Dương Quang Đạt - Admin ⚠️

### ✅ Đã hoàn thành:
- ✅ Admin dashboard (thống kê, recent orders, biểu đồ)
- ✅ Quản lý sản phẩm (add/edit/delete, images, variants, price)
- ✅ Quản lý nhà cung cấp
- ✅ Quản lý đơn hàng (xử lý trạng thái)
- ✅ Quản lý người dùng (users.php)
- ✅ Đổi giá trong ngày (discounts.php)

### ❌ Còn thiếu:
1. **Xuất kho (Stock management)** ⚠️
   - Hiện tại: Có bảng receipt_details nhưng chưa có UI quản lý xuất kho
   - Cần: Trang quản lý nhập/xuất kho

2. **Role/Permission admin** ⚠️
   - Hiện tại: Chỉ có `is_admin` (true/false)
   - Đã xóa: Bảng `role` và `user_role`
   - Ghi chú: Đã đơn giản hóa thành chỉ có admin/customer

3. **Audit log cho hành động admin** ❌
   - Chưa có: Bảng `admin_audit_log`
   - Chưa có: Ghi log khi admin thêm/sửa/xóa sản phẩm, đơn hàng, etc.

---

## 5. Ngô Thời Quang - Hạ tầng, bảo mật, API ✅⚠️

### ✅ Đã hoàn thành:
- ✅ Session & security middleware (includes/session.php)
- ✅ CSRF protection & áp dụng cho AJAX endpoints
- ✅ Validator, error handler & logging
- ✅ Upload images (secure)
- ✅ Kiểm thử cơ bản

### ❌ Còn thiếu/Hoàn thiện:
1. **Email SMTP** ❌
   - Chưa có: Cấu hình SMTP thực sự
   - Chưa có: PHPMailer hoặc tương đương
   - Cần: File `includes/mailer.php` hoặc tương đương

2. **Audit log implementation** ❌
   - Chưa có: Hàm `logAdminAction()` để ghi log
   - Chưa có: Bảng database cho audit log
   - Cần: Tích hợp vào các admin actions

3. **Documentation** ⚠️
   - Cần: README.md hướng dẫn cài đặt
   - Cần: API documentation (nếu có API public)
   - Cần: Deployment guide

---

## 📊 Tổng kết mức độ ưu tiên

### 🔴 Ưu tiên cao (Cần làm ngay):
1. **Email SMTP** - Reset password không hoạt động đúng
2. **Audit log** - Yêu cầu bắt buộc cho admin

### 🟡 Ưu tiên trung bình:
3. **Stored Procedures** - Tối ưu database
4. **Backup/Restore** - Bảo vệ dữ liệu
5. **Xuất kho management** - Quản lý inventory

### 🟢 Ưu tiên thấp (Nice to have):
6. **Migration/Seed data** - Phục vụ development
7. **Documentation** - Hỗ trợ triển khai
8. **Query optimization** - Performance tuning

---

## 💡 Đề xuất

### Nên làm ngay:
1. Tích hợp PHPMailer cho email notifications
2. Tạo bảng `admin_audit_log` và hàm ghi log
3. Tích hợp audit log vào các admin actions (CRUD)

### Có thể để sau:
- Stored procedures (có thể code PHP trực tiếp)
- Backup/restore (có thể dùng phpMyAdmin hoặc tool khác)
- Migration script (có thể làm sau)

---

*Tạo ngày: 07/01/2026*

