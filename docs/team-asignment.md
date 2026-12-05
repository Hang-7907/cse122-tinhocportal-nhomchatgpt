BẢNG PHÂN CÔNG CÔNG VIỆC NHÓM CHATGPT (MỐC 1)

- Thời gian thực hiện: 27/11/2026 – 05/12/2026
- Hạn nộp Mốc 1: 23:59 ngày 06/12/2026
## 1. Quy tắc làm việc chung
* **Quản lý mã nguồn:** Sử dụng nhánh `main` (ổn định), `dev` (tích hợp) và nhánh tính năng `feature/<ten-chuc-nang>` cho từng thành viên.
* **Quy chuẩn Commit:** Tuân thủ Conventional Commits (`feat:`, `fix:`, `style:`, `docs:`).
* **Tiêu chuẩn hoàn thành mỗi màn hình:** Bản mô phỏng Figma -> HTML ngữ nghĩa -> CSS + Responsive -> JS tương tác -> Dữ liệu Mock API -> Đủ trạng thái (Rỗng/Tải/Lỗi/Thành công) -> Video OBS giảng giải.

## 2. Phân công chi tiết theo thành viên

| Thành viên | Vai trò phụ trách | Danh sách màn hình đảm nhận | Trạng thái |
| :--- | :--- | :--- | :--- |
| **SV1:** [Tạ Quỳnh Anh] | Khách & Sinh viên (Học tập) | - Màn hình dùng chung (`index.html`, `login.html`, `register.html`, `forgot-password.html`)<br>- Tổng quan khóa (`visitor-course-overview.html`)<br>- Bài thực hành mẫu (`visitor-practice-preview.html`)<br>- Xem bài giảng (`student-lesson-view.html`)<br>- Thực hành phần mềm (`student-practice-do.html`) | Đang triển khai |
| **SV2:** [Chìu Nguyễn Thị Hằng] | Sinh viên (Đánh giá) & Quản trị viên | - Màn hình dùng chung (`profile.html`, `settings.html`)<br>- Trắc nghiệm (`student-quiz.html`)<br>- Kết quả nộp bài (`student-submission-result.html`)<br>- Quản lý người dùng (`admin-user-management.html`)<br>- Cấu hình khóa học (`admin-curriculum-config.html`) | Đang triển khai |
| **SV3:** [Phạm Thị Thảo Yến] | Giảng viên | - Màn hình dùng chung (`notifications.html`, `403.html`, `404.html`)<br>- Quản lý bài thực hành (`teacher-practice-management.html`)<br>- Soạn bài giảng (`teacher-lesson-management.html`)<br>- Chấm bài (`teacher-grading.html`)<br>- Phân tích năng lực (`teacher-class-analytics.html`) | Đang triển khai |
