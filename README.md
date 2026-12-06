# TinHocPortal - Hệ thống hỗ trợ giảng dạy và học tập môn Tin học đại cương

## 1. Giới thiệu dự án
* **Học phần:** Phát triển ứng dụng Web cơ bản (CSE122)
* **Nhóm thực hiện:** Nhóm Chat GPT
* **Tóm tắt sản phẩm:** TinHocPortal là sản phẩm Web Frontend (nguyên mẫu) hỗ trợ giảng viên dựng bài giảng, bài thực hành phần mềm, đề kiểm tra và hướng dẫn thao tác; đồng thời giúp sinh viên tiếp thu dễ hiểu qua bài thực hành mô phỏng thao tác từng bước, hướng dẫn trực quan, trắc nghiệm và bài tập nộp.
* **Công nghệ sử dụng:** HTML5 ngữ nghĩa, CSS3 (Responsive), JavaScript (DOM), Mock API (JSON Server / MockAPI / LocalStorage).

## 2. Thành viên nhóm
* **SV1:** [Tạ Quỳnh Anh] - [2551260986]
* **SV2:** [Chìu Nguyễn Thị Hằng] - [2551261021]
* **SV3:** [Phạm Thị Thảo Yến] - [2551261108]

## 3. Thành viên & Phân công
* **SV1:** [Tạ Quỳnh Anh] - Phụ trách Khách, Sinh viên (Học tập) & Hệ thống thiết kế/Điều hướng.
* **SV2:** [Chìu Nguyễn Thị Hằng] - Phụ trách Quản trị viên, Sinh viên (Đánh giá) & JavaScript/Dữ liệu/Mock API.
* **SV3:** [Phạm Thị Thảo Yến] - Phụ trách Giảng viên & Responsive/Tích hợp/Đảm bảo chất lượng.

## 4. Cấu trúc kho mã nguồn
Link thiết kế giao diện (Figma / Canva) - Dự án TinHocPortal:
https://www.figma.com/design/pBSXFeZBr1yxlYdpe0ohPm/TinHocPortal---nhomchatgpt?node-id=0-1&t=U6pvUBVGEnnaWnHA-1

Trạng thái quyền truy cập: Công khai (Anyone with the link can view)
Danh sách màn hình thiết kế: Khách (Guest), Sinh viên (Student), Giảng viên (Lecturer), Quản trị viên (Admin).

```text
cse122-tinhocportal-teamXX/
├── README.md
├── index.html
├── db.json                     # Mock API (JSON Server / MockAPI)
├── docs/
│   ├── project-proposal.md
│   ├── screen-list.md
│   ├── team-assignment.md
│   └── ai-usage-report.md
├── design/
│   ├── figma-link.txt          # Link thiết kế Figma/Canva
│   └── mockups/                # Ảnh chụp màn hình wireframe/mockup
├── pages/                      # 24 tệp HTML chức năng theo vai trò
├── assets/
│   ├── images/
│   ├── icons/
│   ├── data/
│   └── software-mockups/       # Tài nguyên giao diện giả lập Word/Excel/PPT
├── css/
│   ├── style.css
│   └── responsive.css
└── js/
    ├── main.js
    ├── api.js
    └── modules/
