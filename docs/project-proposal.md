# ĐỀ XUẤT DỰ ÁN: TINHOCPORTAL (BTL-20)

## 1. Bối cảnh và Mục tiêu
Môn **Tin học đại cương** là học phần bắt buộc với quy mô sinh viên rất lớn, bao gồm cả kiến thức lý thuyết (Kiến thức máy tính căn bản, Hệ điều hành, Mạng máy tính) và kỹ năng thực hành (Soạn thảo văn bản Word, Bảng tính Excel, Trình chiếu PowerPoint). 

**TinHocPortal** được xây dựng nhằm giải quyết các bài toán thực tế:
- Tập trung hóa tài liệu bài giảng, slide và video hướng dẫn thực hành theo từng chương.
- Tự động hóa quá trình luyện tập, kiểm tra trắc nghiệm lý thuyết có giới hạn thời gian và chấm điểm tức thì.
- Số hóa quy trình giao bài, nộp tệp thực hành (`.docx`, `.xlsx`, `.pptx`) và chấm điểm, nhận xét trực tuyến của giảng viên.

## 2. Phân tích 4 vai trò người dùng
1. **Khách (Guest):** Người dùng chưa đăng nhập. Có thể xem trang giới thiệu hệ thống, đề cương tổng quan môn Tin học đại cương, xem thử một số tài liệu công khai và thực hiện đăng ký/đăng nhập.
2. **Sinh viên (SV):** Tham gia lớp học phần bằng mã lớp hoặc được giảng viên thêm vào; học bài giảng/video; làm bài thi trắc nghiệm trực tuyến; xem lịch sử điểm và đáp án chi tiết; nộp file bài tập thực hành và xem phản hồi của giảng viên.
3. **Giảng viên (GV):** Tạo và quản lý các lớp học phần phụ trách; đăng tải/cập nhật học liệu; xây dựng ngân hàng câu hỏi trắc nghiệm và tạo đề thi; giao bài tập thực hành, tải bài làm của sinh viên về chấm và nhập điểm.
4. **Quản trị viên (Admin):** Quản lý toàn bộ tài khoản người dùng (Sinh viên, Giảng viên, Admin); phân quyền truy cập; quản lý danh mục năm học, học kỳ, khung chương trình và theo dõi thống kê tổng thể hệ thống.

## 3. Phạm vi chức năng cốt lõi
- **Phân hệ Xác thực & Phân quyền:** Đăng ký, đăng nhập, quên mật khẩu, phân luồng giao diện theo 4 vai trò.
- **Phân hệ Quản lý Học liệu & Lớp học:** Quản lý danh sách lớp, sinh viên trong lớp và tài liệu học tập theo chương.
- **Phân hệ Thi & Luyện tập Trắc nghiệm:** Ngân hàng câu hỏi phân loại theo độ khó/chương, đếm ngược thời gian làm bài, tự động nộp bài khi hết giờ và chấm điểm tự động.
- **Phân hệ Bài tập Thực hành:** Cho phép upload tệp bài làm Office, quản lý hạn nộp (deadline), hỗ trợ giảng viên chấm điểm và gửi nhận xét chi tiết.
- **Phân hệ Thống kê & Báo cáo:** Bảng điều khiển (Dashboard) hiển thị tiến độ học tập của sinh viên và tình hình giảng dạy của giảng viên.
