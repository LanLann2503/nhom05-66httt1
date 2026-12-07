# Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

## 1. Thông Tin Chung Dự Án

- **Tên đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Loại hình:** Đề tài Nghiên cứu khoa học sinh viên (`01-nckh`)
- **Bộ môn:** Hệ thống thông tin
- **Giảng viên hướng dẫn:** ThS. Nguyễn Ngọc Quỳnh Châu
- **Nhóm thực hiện:** Nhóm 05 – Lớp 66HTTT1 (`nhom05-66httt1`)

---

## 2. Mô Tả Phạm Vi Sản Phẩm (Product Scope Description)

Ứng dụng được xây dựng nhằm hỗ trợ sinh viên đại học tự động hóa và cá nhân hóa quá trình lập kế hoạch học tập dựa trên trí tuệ nhân tạo (AI). Hệ thống tập trung vào 5 phân hệ chức năng cốt lõi sau:

1. **Phân hệ Quản lý tài khoản & Hồ sơ học tập cá nhân:**
   - Đăng ký, đăng nhập và quản lý thông tin cá nhân của sinh viên.
   - Thiết lập mục tiêu học kỳ (điểm mục tiêu, mức độ ưu tiên môn học) và thói quen học tập (khung giờ tập trung tốt nhất, thời lượng mỗi phiên học, ngày nghỉ).
2. **Phân hệ Quản lý môn học, Lịch học & Nhiệm vụ:**
   - Nhập và quản lý danh sách môn học theo kỳ, số tín chỉ, lịch học cố định trên trường.
   - Ghi nhận các bài tập lớn, đồ án, bài kiểm tra, lịch thi kèm thời hạn (deadline) và mức độ khó/khối lượng ước tính.
3. **Phân hệ AI Lập kế hoạch học tập cá nhân hóa:**
   - Phân tích khối lượng công việc và quỹ thời gian rảnh của sinh viên để tự động sinh lịch tự học theo ngày/tuần.
   - Hỗ trợ chia nhỏ các nhiệm vụ lớn (ví dụ: đồ án, ôn thi cuối kỳ) thành các đầu việc nhỏ có thời lượng cụ thể.
   - Sắp xếp thứ tự ưu tiên dựa trên độ cấp bách của deadline và mục tiêu môn học.
4. **Phân hệ Thích ứng & Tái lập lịch tự động (Adaptive Rescheduling):**
   - Cho phép sinh viên đánh dấu trạng thái hoàn thành, dời lịch hoặc báo bận đột xuất.
   - AI tự động tính toán và phân bổ lại các buổi học bị bỏ lỡ vào các khung giờ trống phù hợp tiếp theo.
5. **Phân hệ Theo dõi tiến độ, Nhắc nhở & Trợ lý học tập AI:**
   - Bảng điều khiển (Dashboard) thống kê tỷ lệ hoàn thành kế hoạch, thời gian đã học theo từng môn.
   - Hệ thống nhắc nhở lịch học và cảnh báo sớm các deadline sắp đến hạn.
   - Trợ lý AI hỗ trợ hỏi – đáp nhanh về phương pháp học, gợi ý cách ôn tập hoặc tóm tắt nội dung cần chuẩn bị cho từng buổi học.

---

## 3. Các Sản Phẩm Bàn Giao Chính (Deliverables)

| STT | Nhóm sản phẩm | Nội dung bàn giao cụ thể |
| :-: | :--- | :--- |
| 1 | **Tài liệu phạm vi & kế hoạch** | Tài liệu tổng quan & mục tiêu, Tuyên bố phạm vi dự án, Cấu trúc phân rã công việc (WBS), Kế hoạch tiến độ và Sổ đăng ký rủi ro. |
| 2 | **Tài liệu phân tích & thiết kế** | Tài liệu đặc tả yêu cầu phần mềm (SRS), thiết kế kiến trúc hệ thống, thiết kế cơ sở dữ liệu và thiết kế giao diện (UI/UX). |
| 3 | **Mã nguồn & Ứng dụng (MVP)** | Mã nguồn Frontend, Backend, cơ sở dữ liệu và mô-đun tích hợp AI hoàn chỉnh chạy được trên môi trường thử nghiệm/web. |
| 4 | **Tài liệu kiểm thử & đánh giá** | Kế hoạch kiểm thử, kịch bản kiểm thử (Test Cases), báo cáo kết quả kiểm thử và kết quả khảo sát trải nghiệm sinh viên thử nghiệm. |
| 5 | **Báo cáo tổng kết NCKH** | Báo cáo toàn văn đề tài nghiên cứu khoa học, slide thuyết trình bảo vệ và hướng dẫn cài đặt, sử dụng ứng dụng. |

---

## 4. Ranh Giới Phạm Vi (Scope Boundaries)

### 4.1. Trong phạm vi (In Scope)
- Xây dựng ứng dụng nền tảng web (tương thích hiển thị trên máy tính và trình duyệt di động).
- Tích hợp mô hình AI (qua API hoặc mô hình phù hợp) để sinh kế hoạch học tập cá nhân hóa và tái lập lịch.
- Quản lý dữ liệu môn học, lịch trình, nhiệm vụ học tập do sinh viên chủ động nhập hoặc import từ mẫu chuẩn.
- Thử nghiệm và thu thập phản hồi từ nhóm sinh viên khảo sát trong phạm vi lớp/khoa.

### 4.2. Ngoài phạm vi (Out of Scope)
- Không kết nối trực tiếp để lấy dữ liệu tự động hoặc ghi dữ liệu ngược lại vào hệ thống đào tạo/tín chỉ chính thức (SIS/LMS) của nhà trường.
- Không phát triển ứng dụng di động native riêng biệt cho cả iOS và Android trong giai đoạn hiện tại.
- Không xây dựng hệ thống chấm bài tự động, quản lý học phí hay mạng xã hội học tập đa trường.
- Không triển khai các tính năng thanh toán thương mại hoặc vận hành ở quy mô hệ thống lớn (enterprise-scale).

---

## 5. Tiêu Chí Nghiệm Thu (Acceptance Criteria)

- **Về chức năng:** 100% các chức năng trong phạm vi hoạt động ổn định, sinh viên có thể tạo hồ sơ, nhập môn học/deadline và nhận được kế hoạch học tập cá nhân hóa từ AI.
- **Về tính thích ứng của AI:** Kế hoạch do AI tạo ra không bị trùng với lịch học cố định của sinh viên, ưu tiên đúng các nhiệm vụ sắp đến hạn và hỗ trợ cập nhật lại khi có thay đổi.
- **Về hiệu năng & giao diện:** Giao diện trực quan, dễ thao tác; thời gian phản hồi tạo lịch của hệ thống ở mức chấp nhận được trong điều kiện mạng ổn định.
- **Về hồ sơ dự án:** Đầy đủ các tài liệu quản lý dự án, báo cáo NCKH và mã nguồn được tổ chức đúng quy chuẩn của nhóm.

---

## 6. Ràng Buộc Dự Án (Constraints)

- **Thời gian:** Hoàn thành toàn bộ phân tích, xây dựng sản phẩm và báo cáo theo đúng tiến độ học kỳ / lịch nghiệm thu đề tài NCKH.
- **Nhân lực:** Đội ngũ gồm 6 thành viên sinh viên lớp `66HTTT1`, vừa thực hiện dự án vừa đảm bảo lịch học các học phần khác.
- **Chi phí & Hạ tầng:** Ngân sách hạn chế (chủ yếu tự túc của nhóm sinh viên), ưu tiên sử dụng công nghệ mã nguồn mở, nền tảng lưu trữ miễn phí/chi phí thấp và giới hạn hạn mức gọi API AI.
- **Bảo mật dữ liệu:** Thông tin tài khoản và dữ liệu học tập cá nhân của sinh viên tham gia thử nghiệm phải được bảo mật, không chia sẻ ra bên ngoài.

---

## 7. Giả Định Dự Án (Assumptions)

- Sinh viên tham gia sử dụng có thiết bị kết nối Internet ổn định và biết sử dụng trình duyệt web cơ bản.
- Dữ liệu đầu vào (thời khóa biểu, lịch thi, deadline) do người dùng cung cấp đầy đủ và chính xác để AI lập lịch hiệu quả.
- Các dịch vụ API AI và nền tảng lưu trữ đám mây được lựa chọn hoạt động ổn định trong suốt quá trình phát triển và thử nghiệm.
- Các thành viên trong nhóm duy trì tiến độ làm việc, phối hợp đúng vai trò đã phân công và nhận được sự góp ý định kỳ từ giảng viên hướng dẫn.
