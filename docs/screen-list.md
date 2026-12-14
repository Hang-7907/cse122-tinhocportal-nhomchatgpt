# Bảng kiểm kê màn hình hệ thống (Screen List)

## 1. Màn hình theo vai trò nghiệp vụ (11 màn hình)

| STT | Vai trò | Mục tiêu | Nhiệm vụ | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Khách | Giới thiệu chương trình | Xem tổng quan chương trình Tin học đại cương | Tổng quan khóa | `pages/visitor-course-overview.html` | R | Tạ Quỳnh Anh |
| 2 | Khách | Trải nghiệm bài thực hành mẫu | Xem một bài thực hành phần mềm mẫu | Bài thực hành mẫu | `pages/visitor-practice-preview.html` | R | Tạ Quỳnh Anh |
| 3 | Sinh viên | Học lý thuyết | Học bài giảng theo chương | Xem bài giảng | `pages/student-lesson-view.html` | R (Đang tải / Rỗng) | Tạ Quỳnh Anh |
| 4 | Sinh viên | Luyện thao tác phần mềm | Làm bài thực hành theo từng bước | Thực hành phần mềm | `pages/student-practice-do.html` | C/R/U (Thành công / Lỗi) | Tạ Quỳnh Anh |
| 5 | Sinh viên | Tự kiểm tra năng lực | Làm trắc nghiệm theo chủ đề | Trắc nghiệm | `pages/student-quiz.html` | C/R (Hoàn thành) | Chìu Nguyễn Thị Hằng |
| 6 | Sinh viên | Nộp bài và xem kết quả | Nộp bài thực hành, xem nhận xét | Kết quả nộp bài | `pages/student-submission-result.html` | R (Đang chờ / Bị từ chối) | Chìu Nguyễn Thị Hằng |
| 7 | Giảng viên | Quản lý bài thực hành | Thêm/sửa bài thực hành phần mềm | Quản lý bài thực hành | `pages/teacher-practice-management.html` | C/R/U/D (Lưu trữ) | Phạm Thị Thảo Yến |
| 8 | Giảng viên | Soạn bài giảng | Tạo bài giảng hướng dẫn thao tác | Soạn bài giảng | `pages/teacher-lesson-management.html` | C/R/U (Đang chờ) | Phạm Thị Thảo Yến |
| 9 | Giảng viên | Chấm bài nộp | Chấm bài thực hành, phản hồi | Chấm bài | `pages/teacher-grading.html` | C/R/U (Bị từ chối) | Phạm Thị Thảo Yến |
| 10 | Giảng viên | Đánh giá lớp | Xem báo cáo năng lực lớp | Phân tích năng lực | `pages/teacher-class-analytics.html` | R | Phạm Thị Thảo Yến |
| 11 | Quản trị viên | Quản lý tài khoản | Thêm/cấm/sửa tài khoản, phân quyền | Quản lý người dùng | `pages/admin-user-management.html` | C/R/U/D (Vô hiệu hóa) | Chìu Nguyễn Thị Hằng |
| 12 | Quản trị viên | Cấu hình chương trình | Cấu hình chương trình, danh mục phần mềm | Cấu hình khóa học | `pages/admin-curriculum-config.html` | C/R/U (Đã hủy / Lưu trữ) | Chìu Nguyễn Thị Hằng |

## 2. Màn hình dùng chung (9 màn hình)

| STT | Màn hình | Tệp | Mô tả chức năng | Người phụ trách |
| :--- | :--- | :--- | :--- | :--- |
| 13 | Trang chủ | `index.html` | Landing page giới thiệu TinHocPortal |Tạ Quỳnh Anh  |
| 14 | Đăng nhập | `pages/login.html` | Đăng nhập phân luồng theo 4 vai trò | Tạ Quỳnh Anh |
| 15 | Đăng ký | `pages/register.html` | Tạo tài khoản sinh viên mới | Tạ Quỳnh Anh |
| 16 | Quên mật khẩu | `pages/forgot-password.html` | Khôi phục mật khẩu qua email | Chìu Nguyễn Thị Hằng |
| 17 | Hồ sơ cá nhân | `pages/profile.html` | Xem và cập nhật thông tin cá nhân | Chìu Nguyễn Thị Hằng |
| 18 | Cài đặt | `pages/settings.html` | Cài đặt tài khoản và giao diện | Chìu Nguyễn Thị Hằng |
| 19 | Thông báo | `pages/notifications.html` | Xem thông báo bài tập, chấm điểm | Phạm Thị Thảo Yến |
| 20 | Lỗi phân quyền | `pages/403.html` | Thông báo không có quyền truy cập | Phạm Thị Thảo Yến |
| 21 | Không tìm thấy trang | `pages/404.html` | Thông báo đường dẫn không tồn tại | Phạm Thị Thảo Yến |
