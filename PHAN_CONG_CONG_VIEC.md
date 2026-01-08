# 📋 PHÂN CÔNG CÔNG VIỆC - DỰ ÁN DNQDH SHOP

**Thời gian dự án:** 20/11 - 05/01 (47 ngày)  
**Nhóm:** Trần Đại Đức, Trần Duy Ngọc, Nguyễn Đình Hoàng, Dương Quang Đạt, Ngô Thời Quang

---

## 👤 1. TRẦN ĐẠI ĐỨC - Người dùng Backend

**Thời gian:** 20/11 → 29/11 (10 ngày)  
**Vai trò:** Xử lý logic backend cho người dùng

### ✅ Công việc đã hoàn thành:

- [x] Authentication: đăng ký/đăng nhập/đăng xuất/session
- [x] Reset mật khẩu (reset_request.php, reset_password.php)
- [x] Tài khoản người dùng: profile, đổi mật khẩu, avatar upload
- [x] Comments/review (add_review.php)
- [x] Payment: tích hợp gateway (VNPAY)
- [x] Google Maps: chọn địa chỉ trong checkout

### 🔨 Công việc còn lại (Ưu tiên cao):

#### Task 1.1: Tích hợp Email SMTP

- [ ] Cài đặt PHPMailer hoặc thư viện email tương đương
- [ ] Tạo file `includes/mailer.php` với cấu hình SMTP
- [ ] Cập nhật `reset_request.php` sử dụng SMTP thay vì `mail()`
- [ ] Test gửi email reset password
- [ ] Cập nhật `register.php` gửi email xác nhận đăng ký
- **File cần sửa:** `reset_request.php`, `register.php`, tạo `includes/mailer.php`
- **Thời gian ước tính:** 1-2 ngày

#### Task 1.2: Email Notifications cho Orders

- [ ] Tạo hàm `sendOrderConfirmationEmail($order_id)`
- [ ] Gửi email xác nhận đơn hàng khi checkout thành công
- [ ] Gửi email khi đơn hàng thay đổi trạng thái (processing, shipped, delivered)
- [ ] Tạo template email đẹp (HTML)
- **File cần tạo/sửa:** `includes/mailer.php`, `checkout.php`, `admin/orders.php`
- **Thời gian ước tính:** 2 ngày

#### Task 1.3: Hoàn thiện Review/Comment System

- [ ] Kiểm tra và sửa lỗi hiển thị comment trên product_detail.php
- [ ] Thêm tính năng reply comment (nếu chưa có)
- [ ] Thêm tính năng like/dislike review
- [ ] Thêm tính năng report spam review
- **File cần sửa:** `add_review.php`, `product_detail.php`
- **Thời gian ước tính:** 1 ngày

#### Task 1.4: Cải thiện User Profile

- [ ] Thêm tính năng đổi email (với xác nhận email mới)
- [ ] Thêm tính năng xóa tài khoản
- [ ] Thêm lịch sử hoạt động (recent orders, recent reviews)
- **File cần sửa:** `user.php`
- **Thời gian ước tính:** 1 ngày

**Tổng thời gian ước tính:** 5-6 ngày

---

## 👤 2. TRẦN DUY NGỌC - Database & Backend Data

**Thời gian:** 30/11 → 09/12 (10 ngày)  
**Vai trò:** Quản lý database, tối ưu performance, data handling

### ✅ Công việc đã hoàn thành:

- [x] Thiết kế schema DB cơ bản
- [x] Một số index cơ bản
- [x] Transaction trong một số thao tác

### 🔨 Công việc còn lại (Ưu tiên cao):

#### Task 2.1: Tạo Stored Procedures

- [ ] Tạo stored procedure `sp_process_checkout(order_id, customer_id)`
  - Xử lý thanh toán, cập nhật stock, tạo order
- [ ] Tạo stored procedure `sp_update_product_stock(product_id, quantity_change)`
  - Kiểm tra stock trước khi update, lock row
- [ ] Tạo stored procedure `sp_get_monthly_revenue(year)`
  - Tính doanh thu theo tháng (tối ưu query)
- [ ] Tạo stored procedure `sp_get_product_statistics(product_id)`
  - Lấy thống kê sản phẩm (sold, revenue, reviews)
- **File cần tạo:** `database_stored_procedures.sql`
- **Thời gian ước tính:** 2-3 ngày

#### Task 2.2: Database Migration System

- [ ] Tạo bảng `migrations` để tracking migration version
- [ ] Tạo script `migrate.php` để chạy migration
- [ ] Tạo các migration file:
  - `001_create_base_tables.sql`
  - `002_add_indexes.sql`
  - `003_add_audit_log.sql`
  - `004_add_stored_procedures.sql`
- [ ] Tạo rollback script
- **File cần tạo:** `migrate.php`, `database/migrations/`
- **Thời gian ước tính:** 2 ngày

#### Task 2.3: Seed Data cho Development

- [ ] Tạo file `database/seed_data.sql`
- [ ] Seed dữ liệu mẫu:
  - Users (admin, customers)
  - Categories (đầy đủ)
  - Products (10-20 sản phẩm mẫu với đầy đủ thông tin)
  - Suppliers
  - Orders mẫu
- [ ] Tạo script `seed.php` để chạy seed
- **File cần tạo:** `seed.php`, `database/seed_data.sql`
- **Thời gian ước tính:** 1 ngày

#### Task 2.4: Tối ưu Database Performance

- [ ] Review tất cả queries và thêm index missing
  - Index cho `order.datetime`
  - Index cho `product.category_id`
  - Index cho `order_details.status`
  - Composite indexes cho các query phức tạp
- [ ] Analyze slow queries (sử dụng EXPLAIN)
- [ ] Tối ưu JOIN queries
- [ ] Thêm query caching nếu cần
- **File cần sửa:** Tất cả file có query
- **Thời gian ước tính:** 2 ngày

#### Task 2.5: Backup/Restore System

- [ ] Tạo script `backup_database.php`
  - Backup toàn bộ database
  - Backup từng bảng riêng lẻ
  - Nén file backup
- [ ] Tạo script `restore_database.php`
  - Restore từ file backup
  - Kiểm tra version trước khi restore
- [ ] Tạo scheduled backup (cron job hoặc Windows Task Scheduler)
- [ ] Tạo UI backup trong admin panel (optional)
- **File cần tạo:** `scripts/backup_database.php`, `scripts/restore_database.php`
- **Thời gian ước tính:** 2 ngày

#### Task 2.6: Database Documentation

- [ ] Tạo file `database/SCHEMA.md` mô tả cấu trúc database
- [ ] Document tất cả bảng, relationships, indexes
- [ ] Document stored procedures
- [ ] Tạo ER diagram (sử dụng MySQL Workbench hoặc tool khác)
- **File cần tạo:** `database/SCHEMA.md`, `database/ER_DIAGRAM.png`
- **Thời gian ước tính:** 1 ngày

**Tổng thời gian ước tính:** 10-11 ngày

---

## 👤 3. NGUYỄN ĐÌNH HOÀNG - Frontend & UX

**Thời gian:** 10/12 → 18/12 (9 ngày)  
**Vai trò:** Giao diện người dùng, tương tác frontend

### ✅ Công việc đã hoàn thành:

- [x] Product listing/filter/search UX
- [x] Product detail page
- [x] Wishlist UI + AJAX
- [x] Add to cart UI, cart update
- [x] Frontend validation & CSRF token
- [x] Comment UI

### 🔨 Công việc còn lại (Cải thiện UX):

#### Task 3.1: Cải thiện Product Display

- [ ] Thêm animation khi hover product card
- [ ] Thêm lazy loading cho ảnh sản phẩm
- [ ] Cải thiện responsive cho mobile
- [ ] Thêm quick view modal (xem nhanh sản phẩm)
- **File cần sửa:** `index.php`, `product.php`, `product_detail.php`, CSS
- **Thời gian ước tính:** 2 ngày

#### Task 3.2: Cải thiện Cart & Checkout UX

- [ ] Thêm animation khi thêm vào giỏ
- [ ] Cải thiện UI cart page (thêm ảnh preview, tính toán real-time)
- [ ] Cải thiện checkout form (multi-step wizard)
- [ ] Thêm progress indicator trong checkout
- **File cần sửa:** `cart.php`, `checkout.php`, CSS
- **Thời gian ước tính:** 2 ngày

#### Task 3.3: Search & Filter Enhancement

- [ ] Thêm autocomplete cho search box
- [ ] Thêm filter sidebar (price range, category, brand)
- [ ] Thêm sort options (giá, đánh giá, mới nhất)
- [ ] Lưu filter preferences trong session
- **File cần sửa:** `product.php`, `index.php`, JS
- **Thời gian ước tính:** 2 ngày

#### Task 3.4: User Dashboard Improvements

- [ ] Tạo trang dashboard cho user (tổng quan đơn hàng, wishlist)
- [ ] Cải thiện UI user profile page
- [ ] Thêm notifications center (thông báo đơn hàng, khuyến mãi)
- **File cần tạo/sửa:** `user_dashboard.php`, `user.php`, CSS
- **Thời gian ước tính:** 2 ngày

#### Task 3.5: Loading States & Error Handling

- [ ] Thêm loading spinner cho AJAX requests
- [ ] Cải thiện error messages (user-friendly)
- [ ] Thêm success notifications (toast messages)
- [ ] Thêm retry mechanism cho failed requests
- **File cần sửa:** Tất cả file có AJAX, `js/notification.js`
- **Thời gian ước tính:** 1 ngày

**Tổng thời gian ước tính:** 9 ngày

---

## 👤 4. DƯƠNG QUANG ĐẠT - Admin Panel

**Thời gian:** 19/12 → 27/12 (9 ngày)  
**Vai trò:** Quản lý hệ thống admin, quản lý dữ liệu

### ✅ Công việc đã hoàn thành:

- [x] Admin dashboard (thống kê, recent orders, biểu đồ)
- [x] Quản lý sản phẩm (add/edit/delete, images, variants, price)
- [x] Quản lý nhà cung cấp
- [x] Quản lý đơn hàng (xử lý trạng thái)
- [x] Quản lý người dùng
- [x] Đổi giá trong ngày (discounts.php)
- [x] Export Excel sản phẩm

### 🔨 Công việc còn lại (Ưu tiên cao):

#### Task 4.1: Quản lý Nhập/Xuất Kho

- [ ] Tạo trang `admin/inventory.php` quản lý kho
- [ ] Hiển thị tổng quan stock (tồn kho, đã bán, sắp hết)
- [ ] Tạo form nhập kho mới (thêm receipt)
- [ ] Tạo form xuất kho (trừ stock khi đơn hàng được xác nhận)
- [ ] Lịch sử nhập/xuất kho
- [ ] Cảnh báo sản phẩm sắp hết hàng
- **File cần tạo:** `admin/inventory.php`, `admin/receipt_add.php`
- **Thời gian ước tính:** 3 ngày

#### Task 4.2: Audit Log System

- [ ] Tạo bảng `admin_audit_log` với các trường:
  - id, admin_id, action_type, table_name, record_id, old_values, new_values, ip_address, created_at
- [ ] Tạo hàm `logAdminAction()` trong `includes/helpers.php`
- [ ] Tích hợp audit log vào:
  - Thêm/sửa/xóa sản phẩm
  - Thêm/sửa/xóa đơn hàng
  - Thêm/sửa/xóa người dùng
  - Thay đổi giá, khuyến mãi
- [ ] Tạo trang `admin/audit_log.php` xem lịch sử
- **File cần tạo/sửa:** `database_audit_log.sql`, `admin/audit_log.php`, `includes/helpers.php`
- **Thời gian ước tính:** 2-3 ngày

#### Task 4.3: Export/Import Data

- [ ] Thêm export Excel cho đơn hàng
- [ ] Thêm export Excel cho người dùng
- [ ] Thêm import Excel sản phẩm (bulk import)
- [ ] Validation dữ liệu khi import
- **File cần tạo/sửa:** `admin/export_orders.php`, `admin/import_products.php`
- **Thời gian ước tính:** 2 ngày

#### Task 4.4: Reports & Analytics

- [ ] Tạo trang `admin/reports.php` với các báo cáo:
  - Doanh thu theo ngày/tuần/tháng
  - Sản phẩm bán chạy
  - Khách hàng VIP
  - Tỷ lệ hoàn trả
- [ ] Export báo cáo ra PDF/Excel
- [ ] Charts visualization (Chart.js)
- **File cần tạo:** `admin/reports.php`
- **Thời gian ước tính:** 2 ngày

#### Task 4.5: Cải thiện Admin Dashboard

- [ ] Thêm widget: Đơn hàng hôm nay, Doanh thu hôm nay
- [ ] Thêm chart: Doanh thu theo tuần
- [ ] Thêm notifications: Đơn hàng mới, Sản phẩm sắp hết
- [ ] Quick actions: Tạo sản phẩm nhanh, Xử lý đơn hàng
- **File cần sửa:** `admin/index.php`
- **Thời gian ước tính:** 1 ngày

**Tổng thời gian ước tính:** 10 ngày

---

## 👤 5. NGÔ THỜI QUANG - Infrastructure, Security & Integration

**Thời gian:** 28/12 → 05/01 (9 ngày)  
**Vai trò:** Bảo mật, tích hợp, hoàn thiện, deployment

### ✅ Công việc đã hoàn thành:

- [x] Session & security middleware
- [x] CSRF protection & áp dụng cho AJAX
- [x] Validator, error handler & logging
- [x] Upload images (secure)
- [x] Kiểm thử cơ bản

### 🔨 Công việc còn lại (Ưu tiên cao):

#### Task 5.1: Email SMTP Implementation

- [ ] Cài đặt PHPMailer qua Composer
- [ ] Tạo file `includes/mailer.php`:
  - Cấu hình SMTP (Gmail, SendGrid, hoặc SMTP server)
  - Hàm `sendEmail($to, $subject, $body, $isHTML)`
  - Template email system
- [ ] Tích hợp vào reset password
- [ ] Tích hợp vào order confirmations
- [ ] Test gửi email thành công
- **File cần tạo:** `includes/mailer.php`, `composer.json`
- **Thời gian ước tính:** 2 ngày

#### Task 5.2: Security Hardening

- [ ] Review tất cả SQL queries (chống SQL injection)
- [ ] Review file upload security (chống file upload attack)
- [ ] Thêm rate limiting cho login (đã có một phần, cần hoàn thiện)
- [ ] Thêm security headers (CSP, HSTS, X-Frame-Options)
- [ ] Scan và fix XSS vulnerabilities
- [ ] Implement password strength checker
- **File cần sửa:** Tất cả file có input từ user
- **Thời gian ước tính:** 2-3 ngày

#### Task 5.3: Error Handling & Logging System

- [ ] Setup error logging (file log hoặc database)
- [ ] Tạo hệ thống log levels (ERROR, WARNING, INFO, DEBUG)
- [ ] Log tất cả exceptions và errors
- [ ] Tạo trang `admin/logs.php` để xem logs
- [ ] Log rotation (xóa logs cũ)
- **File cần tạo/sửa:** `includes/error_handler.php`, `admin/logs.php`
- **Thời gian ước tính:** 2 ngày

#### Task 5.4: Testing & Quality Assurance

- [ ] Tạo test cases cho các chức năng chính:
  - Authentication (login, register, logout)
  - Checkout flow
  - Admin CRUD operations
  - Payment processing
- [ ] Manual testing checklist
- [ ] Performance testing (load testing)
- [ ] Security testing (OWASP checklist)
- **File cần tạo:** `tests/manual_testing_checklist.md`
- **Thời gian ước tính:** 2 ngày

#### Task 5.5: Documentation & Deployment

- [ ] Tạo `README.md` hướng dẫn cài đặt
- [ ] Tạo `INSTALLATION.md` chi tiết
- [ ] Tạo `DEPLOYMENT.md` hướng dẫn deploy
- [ ] Document API endpoints (nếu có)
- [ ] Tạo `CHANGELOG.md`
- [ ] Setup `.env.example` file
- **File cần tạo:** `README.md`, `INSTALLATION.md`, `DEPLOYMENT.md`, `.env.example`
- **Thời gian ước tính:** 1-2 ngày

#### Task 5.6: Performance Optimization

- [ ] Enable PHP opcache (nếu chưa)
- [ ] Optimize images (compress, WebP format)
- [ ] Minify CSS/JS files
- [ ] Setup caching (if needed)
- [ ] Database query optimization review
- **File cần sửa:** Tất cả
- **Thời gian ước tính:** 1 ngày

#### Task 5.7: Integration & Final Polish

- [ ] Kiểm tra và fix các lỗi còn lại
- [ ] Đảm bảo tất cả features hoạt động đúng
- [ ] Cross-browser testing (Chrome, Firefox, Edge)
- [ ] Mobile responsiveness check
- [ ] Final code review
- **Thời gian ước tính:** 1 ngày

**Tổng thời gian ước tính:** 11-13 ngày

---

## 📊 TỔNG KẾT VÀ TIMELINE

### Timeline tổng thể:

```
20/11 ─────────── 29/11 ─────────── 09/12 ─────────── 18/12 ─────────── 27/12 ─────────── 05/01
  │                  │                  │                  │                  │                  │
  Đức              Ngọc              Hoàng              Đạt              Quang           FINAL
```

### Ưu tiên công việc:

#### 🔴 Phase 1: Critical Features (Tuần 1-2)

1. **Email SMTP** (Đức + Quang)
2. **Audit Log** (Đạt)
3. **Stored Procedures** (Ngọc)

#### 🟡 Phase 2: Core Features (Tuần 3-4)

4. **Inventory Management** (Đạt)
5. **Export/Import** (Đạt)
6. **Migration System** (Ngọc)
7. **Backup/Restore** (Ngọc)

#### 🟢 Phase 3: Enhancements (Tuần 5-6)

8. **UI Improvements** (Hoàng)
9. **Reports & Analytics** (Đạt)
10. **Security Hardening** (Quang)
11. **Documentation** (Quang)

---

## ✅ CHECKLIST HOÀN THÀNH

### Trước khi deploy:

- [ ] Tất cả critical features hoàn thành
- [ ] Security audit pass
- [ ] Performance testing pass
- [ ] Documentation đầy đủ
- [ ] Backup system hoạt động
- [ ] Email notifications hoạt động
- [ ] Audit log tracking tất cả admin actions

### Deliverables:

- [ ] Source code đầy đủ
- [ ] Database schema + migrations
- [ ] Documentation (README, INSTALLATION, DEPLOYMENT)
- [ ] Test cases và test results
- [ ] User manual (nếu cần)
- [ ] Admin manual

---

## 📝 LƯU Ý

1. **Communication**: Cập nhật tiến độ hàng ngày
2. **Code Review**: Mỗi feature cần được review trước khi merge
3. **Testing**: Test kỹ trước khi báo hoàn thành
4. **Documentation**: Viết code comments và document đầy đủ
5. **Backup**: Luôn backup trước khi thay đổi database

---

**Ngày tạo:** 07/01/2026  
**Cập nhật lần cuối:** 07/01/2026
