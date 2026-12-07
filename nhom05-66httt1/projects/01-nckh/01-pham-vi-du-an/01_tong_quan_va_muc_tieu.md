# Tổng Quan Và Mục Tiêu Dự Án

## 1. Thông Tin Chung Đề Tài

- **Tên đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Lĩnh vực / Bộ môn:** Hệ thống thông tin
- **Giảng viên hướng dẫn:** ThS. Nguyễn Ngọc Quỳnh Châu
- **Nhóm thực hiện:** Nhóm 05 – Lớp 66HTTT1 (`nhom05-66httt1`)

---

## 2. Tổng Quan Và Đặt Vấn Đề

### 2.1. Bối cảnh thực tế
Trong môi trường đại học, sinh viên phải tự chủ hoàn toàn trong việc sắp xếp thời gian học tập, làm bài tập lớn, ôn thi và tham gia các hoạt động ngoại khóa hoặc làm thêm. Tuy nhiên, phần lớn sinh viên hiện nay gặp phải các vấn đề phổ biến:
- Khó khăn trong việc phân bổ thời gian hợp lý giữa nhiều môn học có khối lượng kiến thức và thời hạn (deadline) chồng chéo.
- Dễ rơi vào tình trạng trì hoãn, học dồn vào cuối kỳ dẫn đến quá tải và kết quả học tập không đạt kỳ vọng.
- Các công cụ phổ biến hiện nay (lịch cá nhân, ứng dụng ghi chú, danh sách việc cần làm) chỉ đóng vai trò lưu trữ thụ động, đòi hỏi người dùng phải tự ước lượng thời lượng và sắp xếp thủ công.

### 2.2. Giải pháp đề xuất
Sự phát triển của Trí tuệ nhân tạo (AI), đặc biệt là các mô hình ngôn ngữ lớn (LLM) và thuật toán tối ưu lịch trình, cho phép xây dựng một hệ thống trợ lý học tập thông minh. Ứng dụng sẽ tiếp nhận thông tin về môn học, mục tiêu cá nhân, quỹ thời gian rảnh và tiến độ thực tế của từng sinh viên để tự động đề xuất kế hoạch học tập cá nhân hóa, đồng thời linh hoạt điều chỉnh khi lịch trình thay đổi.

---

## 3. Mục Tiêu Dự Án

### 3.1. Mục tiêu tổng quát
Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI, giúp sinh viên tối ưu hóa quỹ thời gian tự học, nâng cao tính chủ động, cải thiện hiệu quả học tập và giảm áp lực trong suốt học kỳ.

### 3.2. Mục tiêu cụ thể
1. **Xây dựng hồ sơ học tập cá nhân:** Cho phép sinh viên khai báo thông tin môn học, số tín chỉ, mục tiêu điểm số, thời khóa biểu cố định, lịch thi, thời hạn bài tập và khung giờ học hiệu quả của bản thân.
2. **Tạo lộ trình và lịch học thông minh bằng AI:** Ứng dụng AI để phân tích khối lượng công việc, chia nhỏ nhiệm vụ học tập (task breakdown), đánh giá mức độ ưu tiên và tự động sắp xếp lịch học theo ngày/tuần phù hợp với từng cá nhân.
3. **Thích ứng và tái lập lịch linh hoạt (Adaptive Rescheduling):** Tự động điều chỉnh lại kế hoạch khi sinh viên không hoàn thành đúng tiến độ hoặc có sự kiện đột xuất phát sinh.
4. **Theo dõi tiến độ và hỗ trợ học tập:** Cung cấp bảng điều khiển (dashboard) trực quan thống kê mức độ hoàn thành, nhắc nhở thông minh và tích hợp trợ lý AI gợi ý phương pháp ôn tập theo từng môn học.
5. **Kiểm thử và đánh giá tính khả thi:** Thử nghiệm ứng dụng trên nhóm sinh viên thực tế để đánh giá mức độ hài lòng, tính chính xác của gợi ý AI và hiệu quả hỗ trợ lập kế hoạch.

---

## 4. Phạm Vi Dự Án (Project Scope)

### 4.1. Trong phạm vi (In Scope)
- **Quản lý tài khoản và hồ sơ sinh viên:** Đăng ký, đăng nhập, thiết lập mục tiêu học kỳ và thói quen học tập cá nhân.
- **Quản lý môn học và nhiệm vụ học tập:** Nhập danh sách môn học, lịch học cố định, deadline bài tập/đồ án, lịch kiểm tra/thi.
- **Mô-đun AI lập kế hoạch cá nhân hóa:** Sinh lịch học tự động, chia nhỏ đầu việc, gợi ý khung giờ học và tái lập lịch khi có thay đổi.
- **Theo dõi và thống kê:** Đánh dấu hoàn thành nhiệm vụ, xem tiến độ theo môn học/tuần, nhận thông báo nhắc nhở.
- **Giao diện người dùng:** Thiết kế giao diện trực quan, dễ sử dụng trên nền tảng web (hỗ trợ hiển thị tốt trên máy tính và thiết bị di động).

### 4.2. Ngoài phạm vi (Out of Scope)
- Không tích hợp trực tiếp chức năng đăng ký tín chỉ, nộp học phí hay thay thế hệ thống quản lý đào tạo (LMS/SIS) chính thức của nhà trường.
- Không thực hiện chấm điểm bài thi tự động hoặc thay thế hoàn toàn vai trò hướng dẫn chuyên môn của giảng viên.
- Chưa triển khai thương mại hóa hoặc mở rộng hạ tầng đa trường đại học trong giai đoạn nghiên cứu khoa học hiện tại.

---

## 5. Đối Tượng Hưởng Lợi Và Giá Trị Mang Lại

- **Đối tượng sử dụng chính:** Sinh viên đại học (đặc biệt là sinh viên khối ngành Công nghệ thông tin và Hệ thống thông tin có nhiều đồ án, bài tập thực hành và nhu cầu tự học cao).
- **Giá trị mang lại:**
  - Tiết kiệm thời gian lên kế hoạch và giảm gánh nặng ghi nhớ lịch trình thủ công.
  - Hình thành thói quen học tập khoa học, đều đặn và phù hợp với nhịp sinh học cá nhân.
  - Giảm thiểu rủi ro trễ hạn bài tập hoặc quá tải ôn thi cuối kỳ.

---

## 6. Sản Phẩm Bàn Giao Dự Kiến (Deliverables)

1. **Bộ tài liệu phân tích và quản lý dự án:** Tài liệu xác định phạm vi, mục tiêu, phân rã công việc (WBS), kế hoạch tiến độ và quản lý rủi ro.
2. **Ứng dụng phần mềm hoàn chỉnh (Prototype / MVP):** Hệ thống web hỗ trợ lập kế hoạch học tập cá nhân hóa tích hợp AI.
3. **Báo cáo tổng kết đề tài NCKH:** Tài liệu báo cáo nghiên cứu, kết quả thử nghiệm, đánh giá và hướng phát triển tiếp theo.
