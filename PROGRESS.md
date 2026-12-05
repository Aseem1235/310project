# Progress

- [x] Project structure, environment audit, configuration, schema, and seed data
- [x] Java HttpServer user-service source with MySQL/BCrypt dependencies
- [x] Flask user, book, and order services with explicit SQLite fallback
- [x] MongoDB adapter for catalog, inventory reservation, and reviews
- [x] MySQL adapter for order persistence, payment updates, history, and analytics
- [x] Authentication, role checks, search, checkout, inventory, bills, payments, reviews, analytics
- [x] Separate PySide6 customer and manager applications using background HTTP workers
- [x] Customer registration/cart/history and manager inventory add/edit workflows wired to REST APIs
- [x] PowerShell startup, API reference, report, demo script
- [x] Automated service tests: 3/3 passing, including registration, duplicate rejection, ownership, inventory, reviews, and authorization
- [x] Portable JDK 17/Maven installation and Java compilation
- [x] Real Java user-service login/session/logout validation against local MySQL
- [x] MongoDB-backed catalog/search/manager CRUD/review storage validation against portable MongoDB
- [x] Full production smoke test: Java/MySQL auth, MongoDB catalog, MySQL orders, billing, payment, authorization, logout
