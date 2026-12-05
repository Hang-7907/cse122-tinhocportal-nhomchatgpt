# Báo cáo khai báo sử dụng công cụ AI hỗ trợ (AI Usage Disclosure)

## 1. Danh sách công cụ AI đã sử dụng
* **Công cụ:** Gemini / ChatGPT (dùng để tham khảo cấu trúc tài liệu, gợi ý dữ liệu mẫu và giải thích kỹ thuật).
* **Cam kết:** Nhóm sử dụng AI như công cụ hỗ trợ học tập, đã trực tiếp kiểm chứng, chỉnh sửa mã nguồn và đảm bảo hiểu rõ toàn bộ logic nghiệp vụ để có thể giải thích và làm lại trực tiếp.

## 2. Chi tiết quá trình sử dụng & Kiểm chứng

| Hạng mục áp dụng | Prompt chính đã dùng | Phần AI hỗ trợ sinh ra | Phần nhóm tự chỉnh sửa & Kiểm chứng |
| :--- | :--- | :--- | :--- |
| **1. Khởi tạo bộ khung tài liệu (`docs/`)** | Trích xuất đặc tả đề tài TinHocPortal thành các bảng kiểm kê màn hình và phân công nhóm 3 sinh viên. | Tạo khung bảng Markdown cho `screen-list.md`, `project-proposal.md`, `team-assignment.md`. | Đối chiếu lại từng tên file `.html`, mã CRUD, chia lại trách nhiệm chéo cho khớp năng lực 3 thành viên. |
| **2. Dữ liệu giả lập (`db.json`)** | Tạo dữ liệu mẫu JSON cho các thực thể môn Tin học đại cương (Word, Excel, PowerPoint). | Sinh cấu trúc JSON cho `users`, `chapters`, `lessons`, `practices`, `quizzes`. | Kiểm tra lại định dạng trường `id`, `createdAt`, `updatedAt`, chỉnh sửa nội dung câu hỏi/bước thao tác sát với giáo trình thực tế. |
| **3. Mô phỏng giao diện phần mềm** | Hướng dẫn cách dựng mock-up thanh Ribbon Word/Excel bằng HTML/CSS và bắt sự kiện click bằng JS. | Gợi ý cấu trúc thẻ HTML và hàm kiểm tra bước thao tác trong JavaScript. | Tự viết lại CSS theo Design System của nhóm, bổ sung đủ 4 trạng thái (Tải, Rỗng, Thành công, Lỗi) và test trên trình duyệt. |

## 3. Phân định tính năng Mock vs Thật (Frontend)
* **Tính năng chạy thật trên Frontend (HTML/CSS/JS):** Điều hướng đa trang, lọc/tìm kiếm bài học, tương tác click mô phỏng thao tác phần mềm từng bước, làm bài trắc nghiệm chấm điểm tự động và giải thích đáp án, kiểm tra hợp lệ biểu mẫu (Form Validation), lưu trữ tạm qua `LocalStorage` / `JSON Server`.
* **Tính năng mô phỏng (Mock):** Xác thực đăng nhập phân quyền (giả lập qua tài khoản mẫu trong `db.json`), gửi thông báo hệ thống, các tính năng gợi ý AI (nếu có) sử dụng dữ liệu phản hồi định sẵn theo quy tắc.
