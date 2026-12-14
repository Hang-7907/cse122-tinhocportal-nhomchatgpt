# Bảng kiểm kê màn hình hệ thống (Screen List)

> **Dự án:** TinHocPortal – Hệ thống hỗ trợ giảng dạy và học tập môn Tin học đại cương  
> **Học phần:** Phát triển ứng dụng Web cơ bản (CSE122)  
> **Kho mã nguồn:** `cse122-tinhocportal-nhomchatgpt`  
> **Phân công đều 25 màn hình cho 3 thành viên (8 – 9 – 8 màn hình):**  
> - **SV1 – Tạ Quỳnh Anh (8 màn hình):** 3 màn hình Khách + 3 màn hình Sinh viên (học & thực hành) + 2 màn hình Xác thực (`login`, `register`)  
> - **SV2 – Chìu Nguyễn Thị Hằng (9 màn hình):** 2 màn hình Sinh viên (trắc nghiệm, nộp bài) + 3 màn hình Quản trị viên + 4 màn hình Dùng chung (`forgot-password`, `profile`, `settings`, `notifications`)  
> - **SV3 – Phạm Thị Thảo Yến (8 màn hình):** 5 màn hình Giảng viên + 3 màn hình Hệ thống & Công khai (`index`, `403`, `404`)  
> **Nguyên tắc phạm vi:** ĐỘ ĐẦY ĐỦ CỦA NGHIỆP VỤ > SỐ LƯỢNG GIAO DIỆN. Toàn bộ các luồng nghiệp vụ chính phải chạy thông suốt từ đầu đến cuối trên dữ liệu mock API (`db.json` / `LocalStorage`).

---

## 1. Màn hình theo vai trò nghiệp vụ (16 màn hình cốt lõi)

### 1.1. Vai trò Khách (3 màn hình)

| STT | Vai trò | Mục tiêu | Nhiệm vụ | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Khách | Giới thiệu chương trình | Xem tổng quan chương trình Tin học đại cương | Tổng quan khóa | `pages/visitor-course-overview.html` | R (Đang tải, Thành công, Lỗi) | Tạ Quỳnh Anh (SV1) |
| 2 | Khách | Trải nghiệm bài thực hành mẫu | Xem và thử một bài thực hành phần mềm mẫu | Bài thực hành mẫu | `pages/visitor-practice-preview.html` | R (Đang tải, Thành công, Lỗi) | Tạ Quỳnh Anh (SV1) |
| 3 | Khách | Thu thập nhu cầu học liệu | Góp ý chủ đề/phần mềm cần bổ sung vào hệ thống | Góp ý chủ đề | `pages/visitor-topic-feedback.html` | C / R (Đang chờ, Thành công, Lỗi) | Tạ Quỳnh Anh (SV1) |

### 1.2. Vai trò Sinh viên (5 màn hình)

| STT | Vai trò | Mục tiêu | Nhiệm vụ | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 4 | Sinh viên | Theo dõi học tập | Xem tổng quan tiến độ, sơ đồ chương và điểm số | Bảng điều khiển sinh viên | `pages/student-dashboard.html` | R (Đang tải, Rỗng, Thành công) | Tạ Quỳnh Anh (SV1) |
| 5 | Sinh viên | Học lý thuyết | Học bài giảng theo chương, xem hoạt ảnh hướng dẫn menu/phím tắt | Xem bài giảng | `pages/student-lesson-view.html` | R (Đang tải, Rỗng, Thành công, Lỗi) | Tạ Quỳnh Anh (SV1) |
| 6 | Sinh viên | Luyện thao tác phần mềm | Làm bài thực hành mô phỏng thao tác Word/Excel/PowerPoint từng bước | Thực hành phần mềm | `pages/student-practice-do.html` | C / R / U (Đang tải, Thành công, Lỗi) | Tạ Quỳnh Anh (SV1) |
| 7 | Sinh viên | Tự kiểm tra năng lực | Làm bài trắc nghiệm theo chủ đề kèm giải thích đáp án | Trắc nghiệm | `pages/student-quiz.html` | C / R (Đang tải, Hoàn thành, Lỗi) | Chìu Nguyễn Thị Hằng (SV2) |
| 8 | Sinh viên | Nộp bài và xem kết quả | Nộp bài thực hành, theo dõi trạng thái duyệt và xem nhận xét | Kết quả nộp bài | `pages/student-submission-result.html` | R (Đang chờ, Hoàn thành, Bị từ chối, Rỗng) | Chìu Nguyễn Thị Hằng (SV2) |

### 1.3. Vai trò Giảng viên (5 màn hình)

| STT | Vai trò | Mục tiêu | Nhiệm vụ | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 9 | Giảng viên | Quản lý tổng quan lớp học | Xem thống kê lớp, tiến độ chương, bài nộp cần chấm | Bảng điều khiển giảng viên | `pages/teacher-dashboard.html` | R (Đang tải, Rỗng, Thành công) | Phạm Thị Thảo Yến (SV3) |
| 10 | Giảng viên | Quản lý bài thực hành | Thêm, sửa, lưu trữ bài thực hành phần mềm và các bước thao tác | Quản lý thực hành | `pages/teacher-practice-manage.html` | C / R / U / D (Lưu trữ, Thành công, Lỗi) | Phạm Thị Thảo Yến (SV3) |
| 11 | Giảng viên | Soạn bài giảng | Tạo, chỉnh sửa bài giảng lý thuyết và hướng dẫn thao tác | Soạn bài giảng | `pages/teacher-lesson-manage.html` | C / R / U (Đang chờ, Thành công, Lỗi) | Phạm Thị Thảo Yến (SV3) |
| 12 | Giảng viên | Chấm bài nộp | Chấm điểm bài thực hành của sinh viên, gửi nhận xét hoặc từ chối | Chấm bài | `pages/teacher-grading.html` | C / R / U (Đang chờ, Hoàn thành, Bị từ chối) | Phạm Thị Thảo Yến (SV3) |
| 13 | Giảng viên | Đánh giá năng lực lớp | Xem báo cáo phân tích điểm và mức độ hoàn thành theo chủ đề | Phân tích năng lực | `pages/teacher-analysis.html` | R (Đang tải, Rỗng, Thành công) | Phạm Thị Thảo Yến (SV3) |

### 1.4. Vai trò Quản trị viên (3 màn hình)

| STT | Vai trò | Mục tiêu | Nhiệm vụ | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 14 | Quản trị viên | Giám sát toàn hệ thống | Theo dõi tổng quan tài khoản, học liệu, hoạt động toàn cổng | Bảng điều khiển quản trị | `pages/admin-dashboard.html` | R (Đang tải, Thành công, Lỗi) | Chìu Nguyễn Thị Hằng (SV2) |
| 15 | Quản trị viên | Quản lý tài khoản | Thêm, sửa, phân quyền và vô hiệu hóa tài khoản người dùng | Quản lý người dùng | `pages/admin-user-management.html` | C / R / U / D (Vô hiệu hóa, Thành công, Lỗi) | Chìu Nguyễn Thị Hằng (SV2) |
| 16 | Quản trị viên | Cấu hình chương trình | Cấu hình danh mục chương học và danh mục phần mềm (Word/Excel/PPT…) | Cấu hình khóa học | `pages/admin-curriculum-config.html` | C / R / U (Đã hủy, Lưu trữ, Thành công) | Chìu Nguyễn Thị Hằng (SV2) |

---

## 2. Màn hình dùng chung & điều hướng hệ thống (9 màn hình)

| STT | Nhóm | Mục tiêu | Màn hình | Tệp | CRUD / Trạng thái | Người phụ trách |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 17 | Công khai | Cổng vào hệ thống, điều hướng nhanh theo vai trò | Trang chủ | `index.html` | R (Thành công) | Phạm Thị Thảo Yến (SV3) |
| 18 | Xác thực | Đăng nhập hệ thống theo vai trò (Khách/SV/GV/Admin) | Đăng nhập | `pages/login.html` | C / R (Thành công, Lỗi, Vô hiệu hóa) | Tạ Quỳnh Anh (SV1) |
| 19 | Xác thực | Tạo tài khoản sinh viên mới | Đăng ký | `pages/register.html` | C (Thành công, Lỗi) | Tạ Quỳnh Anh (SV1) |
| 20 | Xác thực | Gửi yêu cầu khôi phục mật khẩu | Quên mật khẩu | `pages/forgot-password.html` | C / U (Đang chờ, Thành công, Lỗi) | Chìu Nguyễn Thị Hằng (SV2) |
| 21 | Cá nhân | Xem và cập nhật thông tin cá nhân, đổi mật khẩu | Hồ sơ cá nhân | `pages/profile.html` | R / U (Thành công, Lỗi) | Chìu Nguyễn Thị Hằng (SV2) |
| 22 | Cá nhân | Tùy chỉnh giao diện (Sáng/Tối), thông báo hệ thống | Cài đặt | `pages/settings.html` | R / U (Thành công) | Chìu Nguyễn Thị Hằng (SV2) |
| 23 | Cá nhân | Xem danh sách thông báo bài tập, chấm bài, hệ thống | Thông báo | `pages/notifications.html` | R / U (Rỗng, Thành công) | Chìu Nguyễn Thị Hằng (SV2) |
| 24 | Hệ thống | Thông báo không có quyền truy cập chức năng theo vai trò | Lỗi 403 – Từ chối truy cập | `pages/403.html` | R (Lỗi) | Phạm Thị Thảo Yến (SV3) |
| 25 | Hệ thống | Thông báo đường dẫn không tồn tại | Lỗi 404 – Không tìm thấy trang | `pages/404.html` | R (Lỗi) | Phạm Thị Thảo Yến (SV3) |

---

## 3. Tổng hợp phân công công việc đồng đều (25 màn hình)

| Thành viên | Vai trò chính | Màn hình dùng chung | Tổng số màn hình |
| :--- | :--- | :--- | :---: |
| **Tạ Quỳnh Anh (SV1)** | Khách (3) + Sinh viên: Dashboard, Bài giảng, Thực hành (3) | `login.html`, `register.html` (2) | **8 màn hình** |
| **Chìu Nguyễn Thị Hằng (SV2)** | Sinh viên: Trắc nghiệm, Kết quả nộp bài (2) + Quản trị viên (3) | `forgot-password.html`, `profile.html`, `settings.html`, `notifications.html` (4) | **9 màn hình** |
| **Phạm Thị Thảo Yến (SV3)** | Giảng viên: Dashboard, Quản lý thực hành, Soạn bài giảng, Chấm bài, Phân tích (5) | `index.html`, `403.html`, `404.html` (3) | **8 màn hình** |

---

## 4. Ma trận bao phủ trạng thái giao diện (UI States)

Mỗi màn hình khi triển khai HTML/CSS/JS cần thể hiện rõ các trạng thái tương ứng trong bảng kiểm kê:

| Trạng thái | Ký hiệu | Mô tả hiển thị & hành vi JavaScript |
| :--- | :--- | :--- |
| **Đang tải** | `Loading` | Hiển thị skeleton card hoặc spinner trong lúc lấy dữ liệu từ `db.json` / `LocalStorage`. |
| **Rỗng** | `Empty` | Hiển thị minh họa + thông báo *"Chưa có dữ liệu"* và nút hành động gợi ý (ví dụ: *"Tạo bài mới"*, *"Làm bài ngay"*). |
| **Thành công** | `Success` | Hiển thị thông báo toast/banner xanh và cập nhật danh sách dữ liệu ngay trên giao diện. |
| **Lỗi** | `Error` | Hiển thị cảnh báo đỏ khi nhập sai validation biểu mẫu hoặc lỗi kết nối mock API, kèm nút *"Thử lại"*. |
| **Vô hiệu hóa** | `Disabled` | Khóa tài khoản người dùng (`admin-user-management.html`) hoặc vô hiệu hóa nút bấm khi chưa đủ điều kiện. |
| **Đang chờ** | `Pending` | Bài nộp chờ giảng viên chấm (`student-submission-result.html`) hoặc bài giảng chờ duyệt. |
| **Bị từ chối** | `Rejected` | Bài nộp chưa đạt yêu cầu, kèm lý do nhận xét từ giảng viên và nút cho phép nộp lại. |
| **Hoàn thành** | `Completed` | Đã hoàn tất bài trắc nghiệm (`student-quiz.html`), bài thực hành hoặc đã chấm điểm xong. |
| **Đã hủy / Lưu trữ** | `Archived` | Thay thế xóa cứng dữ liệu nghiệp vụ (chương học, phần mềm, bài thực hành cũ) để bảo toàn lịch sử. |

---

## 5. Điểm nhấn truyền đạt kiến thức trực quan theo màn hình (Mục 11)

| Cách truyền đạt | Màn hình áp dụng | Mô tả triển khai trên giao diện |
| :--- | :--- | :--- |
| **1. Mô phỏng thao tác phần mềm từng bước** | `pages/student-practice-do.html` | Mock-up giao diện Word/Excel/PowerPoint bằng HTML/CSS, tô sáng vùng menu cần bấm theo từng bước, tick hoàn thành và kiểm tra kết quả. |
| **2. Hoạt ảnh hướng dẫn menu & phím tắt** | `pages/student-lesson-view.html` | Hiệu ứng vòng phóng to vùng ribbon/menu trên ảnh giao diện phần mềm kèm badge tổ hợp phím tắt (ví dụ: `Ctrl + B`, `Alt + =`). |
| **3. Trắc nghiệm nhanh kèm giải thích** | `pages/student-quiz.html` | Khi chọn đáp án sai hoặc nộp bài, hiển thị giải thích chi tiết lỗi thường gặp và gợi ý xem lại bài giảng tương ứng. |
| **4. Sơ đồ tư duy chương trình học** | `pages/student-dashboard.html` | Sơ đồ nhánh trực quan 5 mảng kiến thức (Tin văn phòng, Hệ điều hành, Mạng, An toàn thông tin, Tư duy thuật toán) gắn với thanh tiến độ. |

---
