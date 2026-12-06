# Đề Xuất Dự Án: TinHocPortal - Hệ Thống Hỗ Trợ Giảng Dạy Và Học Tập Môn Tin Học Đại Cương

## 1. Thông tin chung
- **Tên sản phẩm:** TinHocPortal
- **Học phần:** Phát triển ứng dụng Web cơ bản (CS122)
- **Nhóm thực hiện:** Nhóm Chat GPT
  - Tạ Quỳnh Anh (2551260986)
  - Chịu Nguyễn Thị Hằng (2551261021)
  - Phạm Thị Thảo Yến (2551261108)

---

## 2. Bối cảnh & Mục tiêu dự án
### 2.1. Vấn đề thực tiễn
Trong quá trình dạy và học môn Tin học đại cương (Word, Excel, PowerPoint, kiến thức máy tính cơ bản), sinh viên thường gặp khó khăn khi hình dung các thao tác phần mềm chỉ qua giáo trình tĩnh, trong khi giảng viên tốn nhiều thời gian để kiểm tra, hướng dẫn từng bước và chấm bài thực hành thủ công.

### 2.2. Mục tiêu sản phẩm
Xây dựng nguyên mẫu nền tảng Web Frontend **TinHocPortal** giúp:
- **Giảng viên:** Dễ dàng biên soạn bài giảng, thiết lập bài thực hành mô phỏng thao tác phần mềm, tạo đề kiểm tra trắc nghiệm và theo dõi tiến độ học tập của sinh viên.
- **Sinh viên:** Tiếp thu kiến thức trực quan thông qua các bài thực hành mô phỏng thao tác từng bước (step-by-step), làm bài trắc nghiệm và nộp bài tập trực tuyến.

---

## 3. Phân tích nghiệp vụ theo vai trò (4 Roles)

### 3.1. Khách (Guest - Chưa đăng nhập)
- Xem trang chủ giới thiệu tổng quan về hệ thống TinHocPortal.
- Xem danh mục khóa học, đề cương môn Tin học đại cương và các bài học/bài thực hành mẫu công khai.
- Tra cứu thông báo, hướng dẫn sử dụng hệ thống.
- Đăng nhập / Đăng ký tài khoản (phân luồng theo vai trò Sinh viên / Giảng viên).

### 3.2. Sinh viên (Student)
- **Học tập & Thực hành:** Xem bài giảng lý thuyết, tham gia bài thực hành mô phỏng giao diện phần mềm (Word/Excel/PowerPoint) có hướng dẫn từng bước.
- **Kiểm tra & Nộp bài:** Làm bài kiểm tra trắc nghiệm trực tuyến (có chấm điểm tự động) và tải lên/nộp file bài tập thực hành.
- **Theo dõi cá nhân:** Xem điểm số, lịch sử làm bài, tiến độ hoàn thành từng chương và nhận xét từ giảng viên.
- **Hồ sơ:** Quản lý thông tin cá nhân, đổi mật khẩu.

### 3.3. Giảng viên (Lecturer)
- **Quản lý nội dung giảng dạy:** Tạo, chỉnh sửa và đăng tải bài giảng, tài liệu, bài tập thực hành theo từng chủ đề.
- **Tạo bài đánh giá:** Thiết lập bộ câu hỏi trắc nghiệm và cấu hình bài thực hành mô phỏng thao tác.
- **Quản lý lớp học & Chấm điểm:** Xem danh sách sinh viên, theo dõi tiến độ học, chấm điểm bài thực hành nộp lên và gửi phản hồi.

### 3.4. Quản trị viên (Admin)
- **Quản lý người dùng:** Thêm, sửa, khóa/mở khóa tài khoản và phân quyền (Sinh viên, Giảng viên).
- **Quản lý danh mục & Học phần:** Quản lý cấu trúc môn học, các chuyên đề đào tạo và kho tài nguyên mẫu.
- **Thống kê & Hệ thống:** Xem báo cáo tổng quan (số lượng người dùng, bài giảng, lượt làm bài) và cấu hình thông báo chung.

---

## 4. Công nghệ & Kiến trúc dự kiến
- **Giao diện (Frontend):** HTML5 chuẩn ngữ nghĩa (Semantic HTML), CSS3 (Flexbox, Grid, Responsive trên Desktop và Mobile), Design System đồng bộ.
- **Xử lý tương tác & Mô phỏng:** JavaScript (ES6+, DOM Manipulation) để xây dựng luồng mô phỏng thao tác phần mềm và chấm điểm trắc nghiệm.
- **Dữ liệu giả lập (Mock Data):** JSON Server / MockAPI kết hợp `localStorage` để lưu trữ trạng thái đăng nhập, tiến độ học tập và dữ liệu bài tập.
