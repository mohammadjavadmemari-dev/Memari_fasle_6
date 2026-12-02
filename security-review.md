

| نقش     | دسترسی                                      |
|---------|---------------------------------------------|
| Member  | مشاهده اطلاعات عمومی + مدیریت پروفایل شخصی |
| Manager | مدیریت داده‌های بخش خود + گزارش‌های محدود  |
| Admin   | دسترسی کامل به همه بخش‌ها و مدیریت کاربران |

- `POST /users`
- `DELETE /users/{id}`
- `PUT /users/{id}/role`
- `DELETE /tasks/{id}`
- `GET /admin/dashboard`
- `POST /auth/change-password`

راهکار: استفاده از RBAC و بررسی نقش کاربر

راهکار: Rate Limiting + قفل موقت حساب
  
راهکار: حذف فیلدهای حساس از خروجی

راهکار: اعتبارسنجی ورودی + Query Parameterized
  
راهکار: JWT با انقضا + Refresh Token
