# 01. Quy Ước Lịch Làm Việc, Quy Đổi Effort → Duration & Quan Hệ Phụ Thuộc PDM

## Thông Tin Chung

- **Tên nhóm / lớp:** `nhom05-66httt1` (`CSE392-66HTTT1`)
- **Tên đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Kho Fork (URL):** `https://github.com/LanLann2503/nhom05-66httt1`
- **Nhánh làm bài:** `nhom05-66httt1`
- **Ngày bắt đầu dự án (Ngày 0):** `07/12/2026`
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `28/03/2027` (Tổng số ngày lịch: **`112` ngày** — `16` tuần dương lịch, gồm `12` tuần làm việc hiệu dụng + `4` tuần trừ lịch thi học kỳ & nghỉ Tết Nguyên Đán)
- **Tài liệu đầu vào tham chiếu:**
  - Cây WBS 3 cấp (100% In-Scope): `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`
  - GitHub Issues (`#1`–`#18`) & Milestones (`M1.1`–`M1.6`): `02-github-projects/01_ke_hoach_va_cau_hinh_github_projects.md`
  - Quỹ giờ khả dụng & lịch tuần thi: `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md`
  - Bảng ước lượng PERT ($E, \sigma, V_i$): `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`
  - Bảng phân công sau cân bằng tải: `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`

---

## BƯỚC 1 — Thiết Lập Quy Ước Lịch Và Quy Đổi Effort → Duration

### 1.1. Khai báo khung lịch dự án và các tuần thi / tuần bận

- **Quỹ giờ khả dụng/tuần theo thành viên (`Giờ rảnh/tuần × Focus Factor 0.75`):**
  - Vũ Hương Lan (`PM`): `10 × 0.75 = 7.5 h/tuần`
  - Phạm Trường An (`BA`): `10 × 0.75 = 7.5 h/tuần`
  - Nguyễn Hữu Quyết (`BE`): `12 × 0.75 = 9.0 h/tuần`
  - Cao Thanh Tùng (`FE`): `10 × 0.75 = 7.5 h/tuần`
  - Trịnh Thị Thanh Thư (`QA`): `8 × 0.75 = 6.0 h/tuần`
  - Nguyễn Văn Đa (`CR`): `8 × 0.75 = 6.0 h/tuần`

| Giai đoạn / Tuần | Khoảng thời gian (từ ngày – đến ngày) | Trạng thái (Bình thường / Tuần thi / Nghỉ lễ) | Quỹ giờ khả dụng TB/tuần/TV | Ghi chú tác động |
| :--- | :---: | :--- | :---: | :--- |
| Tuần 1 – Tuần 4 | `07/12/2026` – `03/01/2027` | Bình thường | `7.25 h/tuần` | Khởi tạo dự án, khảo sát & phân tích yêu cầu (`1.1`, `1.2`) |
| Tuần 5 – Tuần 6 | `04/01/2027` – `17/01/2027` | Tuần thi giữa kỳ / cuối kỳ | `4.50 h/tuần` | Giảm công suất (~60%), giãn Duration các gói `1.2.3`, `1.3.1`, `1.3.2` |
| Tuần 7 – Tuần 8 | `18/01/2027` – `31/01/2027` | Bình thường | `7.25 h/tuần` | Hoàn thiện thiết kế hệ thống & prompt AI (`1.3.2`, `1.3.3`) |
| Tuần 9 – Tuần 10 | `01/02/2027` – `14/02/2027` | Nghỉ Tết Nguyên Đán | `3.50 h/tuần` | Giảm công suất trong kỳ nghỉ, tập trung gối đầu `1.4.1`, `1.5.1` |
| Tuần 11 – Tuần 14 | `15/02/2027` – `14/03/2027` | Bình thường | `7.25 h/tuần` | Cao điểm phát triển Backend, AI, Frontend & Kiểm thử (`1.4`, `1.5.2`) |
| Tuần 15 – Tuần 16 | `15/03/2027` – `28/03/2027` | Tuần thi / Bảo vệ NCKH | `5.00 h/tuần` | Đóng gói Demo, UAT, hoàn thiện báo cáo & slide bảo vệ (`1.5.3`, `1.6`) |

---

### 1.2. Công thức quy đổi chuẩn

- **Thời lượng theo tuần:** $D_{\text{tuần}} = \dfrac{E_{\text{gói}}}{\sum (\text{Giờ khả dụng/tuần của các TV trực tiếp làm gói})}$ *(tuần lịch)*
- **Thời lượng theo ngày:** $D = \lceil D_{\text{tuần}} \times 7 \rceil$ *(làm tròn lên số nguyên ngày lịch)*
- **Quy ước thống nhất:** Sử dụng đơn vị **NGÀY LỊCH**, mốc khởi đầu tại Ngày 0 (`07/12/2026`). Không lấy Effort $E$ chia cho 8 giờ/ngày như nhân sự toàn thời gian.

---

### 1.3. Phiếu quy đổi Effort → Duration cho 100% gói WBS Cấp 3 (18/18 gói In-Scope)

| Mã WBS | Issue # | Tên gói công việc | Phụ trách (`R` & Hỗ trợ trực tiếp) | Effort $E$ (h) | Quỹ giờ/tuần (h/w) | Trùng thi/lễ? | $D_{\text{tuần}}$ | $D$ (ngày) |
| :---: | :-: | :--- | :--- | :---: | :---: | :---: | :---: | :-: |
| **1.1.1** | `#1` | Lập Project Charter và Tuyên bố phạm vi | Phạm Trường An (`BA`), Vũ Hương Lan (`PM`) | `8.33` | `15.0` | Không | `0.56` | **4** |
| **1.1.2** | `#2` | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | Nguyễn Văn Đa (`CR`), Vũ Hương Lan (`PM`) | `10.33` | `13.5` | Không | `0.77` | **6** |
| **1.1.3** | `#3` | Giám sát tiến độ, họp nhóm và quản lý rủi ro | Nguyễn Văn Đa (`CR`), Vũ Hương Lan (`PM`) | `14.00` | `13.5` | Có (rải kỳ) | `1.04` | **8** |
| **1.2.1** | `#4` | Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan nghiên cứu | Phạm Trường An (`BA`), Trịnh Thị Thanh Thư (`QA`), Nguyễn Văn Đa (`CR`) | `12.00` | `19.5` | Không | `0.62` | **5** |
| **1.2.2** | `#5` | Phân tích yêu cầu chức năng và phi chức năng | Phạm Trường An (`BA`), Vũ Hương Lan (`PM`) | `8.33` | `15.0` | Không | `0.56` | **4** |
| **1.2.3** | `#6` | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | Phạm Trường An (`BA`), Nguyễn Văn Đa (`CR`) | `14.33` | `13.5` | Có (Tuần 5–6) | `1.06` | **8** |
| **1.3.1** | `#7` | Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX) | Cao Thanh Tùng (`FE`), Phạm Trường An (`BA`) | `16.33` | `15.0` | Có (Tuần 6) | `1.09` | **8** |
| **1.3.2** | `#8` | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | Nguyễn Hữu Quyết (`BE`), Phạm Trường An (`BA`) | `10.33` | `16.5` | Có (Tuần 6) | `0.63` | **5** |
| **1.3.3** | `#9` | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | Nguyễn Hữu Quyết (`BE`), Vũ Hương Lan (`PM`), Phạm Trường An (`BA`) | `15.00` | `24.0` | Không | `0.62` | **5** |
| **1.4.1** | `#10` | Xây dựng Backend API và quản lý dữ liệu học tập | Nguyễn Hữu Quyết (`BE`), Vũ Hương Lan (`PM`), Cao Thanh Tùng (`FE`) | `22.33` | `24.0` | Có (Tết) | `0.93` | **7** |
| **1.4.2** | `#11` | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | Nguyễn Hữu Quyết (`BE`), Vũ Hương Lan (`PM`), Trịnh Thị Thanh Thư (`QA`) | `21.00` | `22.5` | Có (Tết) | `0.93` | **7** |
| **1.4.3** | `#12` | Xây dựng Frontend Web/App và tích hợp giao diện với API | Cao Thanh Tùng (`FE`), Vũ Hương Lan (`PM`) | `25.00` | `15.0` | Có (Tết) | `1.67` | **12** |
| **1.5.1** | `#13` | Lập kế hoạch kiểm thử và xây dựng bộ Test Case | Trịnh Thị Thanh Thư (`QA`), Phạm Trường An (`BA`) | `8.33` | `13.5` | Không | `0.62` | **5** |
| **1.5.2** | `#14` | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI | Trịnh Thị Thanh Thư (`QA`), Nguyễn Hữu Quyết (`BE`), Cao Thanh Tùng (`FE`) | `14.67` | `22.5` | Không | `0.65` | **5** |
| **1.5.3** | `#15` | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi | Trịnh Thị Thanh Thư (`QA`), Phạm Trường An (`BA`), Nguyễn Văn Đa (`CR`) | `12.67` | `19.5` | Có (Tuần 15–16) | `0.65` | **5** |
| **1.6.1** | `#16` | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | Nguyễn Hữu Quyết (`BE`), Cao Thanh Tùng (`FE`) | `10.00` | `16.5` | Có (Tuần 15–16) | `0.61` | **5** |
| **1.6.2** | `#17` | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng | Nguyễn Văn Đa (`CR`), Vũ Hương Lan (`PM`) | `16.33` | `13.5` | Có (Tuần 15–16) | `1.21` | **9** |
| **1.6.3** | `#18` | Chuẩn bị slide thuyết trình và nghiệm thu dự án | Phạm Trường An (`BA`), Nguyễn Văn Đa (`CR`) | `8.33` | `13.5` | Có (Tuần 15–16) | `0.62` | **5** |

---

## BƯỚC 2 — Thiết Lập Quan Hệ Phụ Thuộc PDM Và Kiểm Tra DAG

### 2.1. Phiếu lập bảng phụ thuộc kỹ thuật PDM (100% gói WBS Cấp 3)

| Mã WBS | Tên gói công việc | Tiền nhiệm (Predecessors) | Loại (FS/SS/FF/SF) | Lead / Lag | Lý do phụ thuộc kỹ thuật |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | `—` *(Khởi đầu)* | `—` | `0` | Gói mở đầu dự án, xác lập phạm vi và mục tiêu NCKH |
| **1.1.2** | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | `1.1.1` | `FS` | `0` | Phải chốt xong Tuyên bố phạm vi & WBS mới lập được kế hoạch tiến độ, chi phí |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro | `1.1.2` | `SS` | `+2d` | Bắt đầu giám sát ngay sau khi kế hoạch tiến độ được khởi chạy 2 ngày |
| **1.2.1** | Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan NC | `1.1.1` | `FS` | `0` | Có Project Charter mới triển khai form khảo sát đúng phạm vi đề tài |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | `1.2.1` | `FS` | `0` | Tổng hợp dữ liệu khảo sát xong mới phân tích thành Functional/Non-functional Req |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | `1.2.2` | `FS` | `0` | Có danh sách yêu cầu mới đặc tả chi tiết Use Case, Sequence Diagram trong SRS |
| **1.3.1** | Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX) | `1.2.3` | `FS` | `0` | Chốt tài liệu SRS làm đầu vào thiết kế kiến trúc 4 lớp và Wireframe/Figma |
| **1.3.2** | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | `1.2.3` | `FS` | `0` | Chốt SRS mới thiết kế được ERD và chuẩn hóa bảng CSDL |
| **1.3.3** | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | `1.3.2` | `SS` | `+2d` | Khi cấu trúc dữ liệu (ERD) định hình sau 2 ngày, thiết kế song song JSON input/output cho AI |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu học tập | `1.3.1`, `1.3.2` | `FS` | `0` | Cần có kiến trúc hệ thống và schema CSDL hoàn chỉnh mới code RESTful API |
| **1.4.2** | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | `1.3.3`, `1.4.1` | `SS` *(với 1.4.1)* / `FS` *(với 1.3.3)* | `+2d` *(1.4.1)* | Sau khi xong thiết kế prompt (`1.3.3`) và Backend khởi tạo được 2 ngày, tích hợp song song mô-đun AI |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp giao diện với API | `1.3.1`, `1.4.1` | `SS` *(với 1.4.1)* / `FS` *(với 1.3.1)* | `+3d` *(1.4.1)* | Có UI/UX (`1.3.1`) và API lõi chạy được 3 ngày thì FE dựng giao diện & ghép API song song |
| **1.5.1** | Lập kế hoạch kiểm thử và xây dựng bộ Test Case | `1.2.3` | `FS` | `0` | Dựa trên tài liệu SRS để viết Test Plan và bộ Test Case độc lập |
| **1.5.2** | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI | `1.4.2`, `1.4.3`, `1.5.1` | `FS` | `0` | Phải hoàn thành code AI, Frontend và có bộ Test Case mới thực thi kiểm thử tích hợp |
| **1.5.3** | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi | `1.5.2` | `FS` | `0` | Hệ thống qua kiểm thử chức năng & sửa bug nội bộ mới đưa cho sinh viên mẫu UAT |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | `1.5.3` | `FS` | `0` | Hoàn tất UAT và tinh chỉnh cuối cùng mới đóng gói seed data và kịch bản Demo |
| **1.6.2** | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng | `1.1.3`, `1.5.3` | `FF` | `0` | Báo cáo viết cuốn chiếu và hoàn tất cùng thời điểm kết thúc UAT (`1.5.3`) |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu dự án | `1.6.1`, `1.6.2` | `FS` | `0` | Gói kết thúc dự án: tổng hợp kết quả Demo và báo cáo NCKH thành slide bảo vệ |

---

### 2.2. Kiểm tra tính hợp lệ của mạng công việc (DAG)

- [x] **Không tồn tại vòng lặp (Cycle):** Các phụ thuộc đi theo thứ tự từ `1.1` → `1.2` → `1.3` → `1.4` → `1.5` → `1.6`, không có chuỗi khép kín $A \to B \to \dots \to A$.
- [x] **Không tồn tại nút mồ côi:**
  - Mọi gói trừ gói khởi đầu (`1.1.1`) đều có ít nhất 1 Predecessor.
  - Mọi gói trừ gói kết thúc (`1.6.3`) đều có ít nhất 1 Successor (`1.1.3` nối tới `1.6.2`, `1.6.1` và `1.6.2` nối tới `1.6.3`).
- [x] **Giải trình kỹ thuật đầy đủ:** Mọi mối quan hệ `SS`, `FF` và có `Lead/Lag` (`1.1.3`, `1.3.3`, `1.4.2`, `1.4.3`, `1.6.2`) đều đã được giải trình lý do kỹ thuật rõ ràng.
