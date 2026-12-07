# 03. Cấu Trúc Phân Rã Công Việc (WBS) & Từ Điển WBS

## 1. Thông Tin Chung

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA:** Đỗ Oanh Cường

---

## 2. Sơ Đồ Cây WBS (3 Cấp)

Cấu trúc phân rã công việc (Work Breakdown Structure - WBS) được chia thành **3 cấp**:
- **Cấp 1 (Dự án):** `1.0` — Dự án NCKH xây dựng ứng dụng lập kế hoạch học tập cá nhân hóa bằng AI.
- **Cấp 2 (Giai đoạn / Hạng mục):** `1.1` đến `1.6`.
- **Cấp 3 (Gói công việc - Work Packages):** `1.x.y`.

```text
1.0 Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
├── 1.1 Khởi tạo và Quản lý dự án
│   ├── 1.1.1 Lập Project Charter và Tuyên bố phạm vi
│   ├── 1.1.2 Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực
│   └── 1.1.3 Giám sát tiến độ, họp nhóm và quản lý rủi ro
├── 1.2 Khảo sát và Phân tích yêu cầu
│   ├── 1.2.1 Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan nghiên cứu
│   ├── 1.2.2 Phân tích yêu cầu chức năng và phi chức năng
│   └── 1.2.3 Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS)
├── 1.3 Thiết kế hệ thống và Mô hình AI
│   ├── 1.3.1 Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX)
│   ├── 1.3.2 Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ)
│   └── 1.3.3 Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình
├── 1.4 Phát triển ứng dụng và Tích hợp AI
│   ├── 1.4.1 Xây dựng Backend API và quản lý dữ liệu học tập
│   ├── 1.4.2 Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa
│   └── 1.4.3 Xây dựng Frontend Web/App và tích hợp giao diện với API
├── 1.5 Kiểm thử và Đánh giá hệ thống
│   ├── 1.5.1 Lập kế hoạch kiểm thử và xây dựng bộ Test Case
│   ├── 1.5.2 Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI
│   └── 1.5.3 Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi
└── 1.6 Triển khai Demo và Hoàn thiện báo cáo NCKH
    ├── 1.6.1 Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo
    ├── 1.6.2 Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng
    └── 1.6.3 Chuẩn bị slide thuyết trình và nghiệm thu dự án
```

---

## 3. Bảng Từ Điển WBS (WBS Dictionary)

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :--- | :--- | :--- | :--- |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | Xác định mục tiêu SMART, các bên liên quan, phạm vi In-Scope / Out-of-Scope, giả định và ràng buộc của đề tài NCKH. | Tài liệu Project Charter, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` |
| **1.1.2** | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | Phân rã công việc thành WBS 3 cấp, ước lượng thời gian/chi phí, phân bổ nguồn lực và lập ma trận RACI. | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, biểu đồ Gantt và bảng dự toán chi phí |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro | Tổ chức họp định kỳ, theo dõi tiến độ thực tế so với kế hoạch, cập nhật sổ đăng ký rủi ro và xử lý các yêu cầu thay đổi (CR). | Biên bản họp nhóm, báo cáo tiến độ tuần, Sổ đăng ký rủi ro (Risk Register) |
| **1.2.1** | Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan nghiên cứu | Tạo biểu mẫu khảo sát sinh viên về thói quen học tập, khó khăn quản lý thời gian; tìm hiểu các ứng dụng và nghiên cứu AI trong giáo dục tương tự. | Báo cáo kết quả khảo sát sinh viên và tổng quan các nghiên cứu/sản phẩm liên quan |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | Tổng hợp yêu cầu từ khảo sát: quản lý môn học, lịch rảnh, mục tiêu điểm số, gợi ý lịch bằng AI, nhắc nhở, thống kê tiến độ và yêu cầu hiệu năng/bảo mật. | Danh sách yêu cầu hệ thống (Product Backlog / Requirement List) |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | Vẽ sơ đồ Use Case, luồng nghiệp vụ (Activity/Sequence Diagram) và viết đặc tả chi tiết cho từng chức năng. | Tài liệu đặc tả yêu cầu phần mềm (SRS) hoàn chỉnh |
| **1.3.1** | Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX) | Lựa chọn kiến trúc (Frontend – Backend – Database – AI Service), thiết kế wireframe và prototype các màn hình chính (Dashboard, Lịch học, Chat/Gợi ý AI). | Sơ đồ kiến trúc hệ thống, bộ thiết kế UI/UX (Figma/Wireframe) |
| **1.3.2** | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | Thiết kế mô hình ERD, chuẩn hóa bảng dữ liệu (Sinh viên, Môn học, Nhiệm vụ học tập, Kế hoạch AI, Lịch sử hoàn thành) và viết script khởi tạo. | Sơ đồ ERD, tài liệu thiết kế CSDL và script SQL/Schema |
| **1.3.3** | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | Xây dựng cấu trúc dữ liệu đầu vào/đầu ra cho AI, thiết kế prompt engineering hoặc thuật toán xếp lịch dựa trên độ ưu tiên, hạn nộp và thời gian rảnh của sinh viên. | Tài liệu thiết kế luồng xử lý AI và bộ Prompt/Rule chuẩn hóa |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu học tập | Cài đặt server, xác thực người dùng, API CRUD cho môn học, lịch biểu cá nhân, mục tiêu học tập và ghi nhận tiến độ hoàn thành. | Mã nguồn Backend (`src/backend/`), tài liệu API (Swagger/Postman) |
| **1.4.2** | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | Tích hợp API mô hình AI/LLM vào backend, xử lý sinh kế hoạch học tập theo tuần/ngày và tự động tái lập lịch khi sinh viên bỏ lỡ hoặc thay đổi lịch. | Mô-đun AI Service hoạt động ổn định, trả về lịch học định dạng JSON chuẩn |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp giao diện với API | Hiện thực hóa các màn hình giao diện theo thiết kế UI/UX, hiển thị lịch học trực quan (Calendar/Kanban), biểu đồ tiến độ và kết nối đầy đủ Backend/AI API. | Mã nguồn Frontend (`src/frontend/`) tích hợp hoàn chỉnh |
| **1.5.1** | Lập kế hoạch kiểm thử và xây dựng bộ Test Case | Xác định chiến lược kiểm thử (Unit, Integration, UI, AI Output) và viết kịch bản kiểm thử chi tiết cho các chức năng cốt lõi. | Kế hoạch kiểm thử (Test Plan) và bảng Test Case |
| **1.5.2** | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI | Thực thi bộ Test Case, kiểm tra độ chính xác/hợp lý của lịch học do AI sinh ra (không trùng giờ, đúng hạn), ghi nhận bug và xác minh sau khi sửa. | Báo cáo kết quả kiểm thử (Test Report) và danh sách lỗi (Bug Log) |
| **1.5.3** | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi | Mời một nhóm sinh viên dùng thử phiên bản thử nghiệm, thu thập phản hồi về tính hữu ích và trải nghiệm, tinh chỉnh prompt AI và sửa các lỗi tồn đọng. | Báo cáo đánh giá UAT và bản ứng dụng đã khắc phục lỗi |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | Tạo dữ liệu mẫu thực tế (tài khoản sinh viên, danh sách môn học, lịch thi), viết hướng dẫn cài đặt/chạy ứng dụng và kịch bản trình diễn. | Bản Demo hoàn chỉnh kèm `README.md` hướng dẫn chạy và kịch bản Demo |
| **1.6.2** | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng | Tổng hợp toàn bộ quá trình nghiên cứu, phân tích, thiết kế, cài đặt, kết quả thử nghiệm và hướng phát triển thành báo cáo chuẩn định dạng NCKH. | Báo cáo tổng kết đề tài NCKH (`docs/baocao_doan.pdf`) và tài liệu HDSD |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu dự án | Thiết kế slide bảo vệ đề tài NCKH, rà soát toàn bộ sản phẩm bàn giao trên GitHub và thực hiện nghiệm thu nội bộ trước khi báo cáo GVHD. | Slide thuyết trình, biên bản nghiệm thu nội bộ |
