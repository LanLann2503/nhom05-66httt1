# Tệp 03: Quản Lý Chất Lượng (QA/QC) & Truyền Thông Dự Án

- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp `CSE392-66HTTT1`
- **Đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Cơ sở tham chiếu:** Chương 6 (Quản lý Chất lượng) & Chương 8 (Quản lý Truyền thông & Các bên liên quan) — Đề cương CSE392

---

## Phần 1: Kế hoạch Chất lượng (Chương 6)

### 1.1. 05 Chỉ tiêu chất lượng theo chuẩn ISO/IEC 25010

Các chỉ tiêu chất lượng được định lượng cụ thể cho **Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI**:

| STT | Đặc tính (ISO/IEC 25010) | Chỉ tiêu định lượng (Metric / Target) | Phương pháp đo / Kiểm thử |
| :-: | :--- | :--- | :--- |
| 1 | **Tính chức năng** *(Functional Suitability)* | **100%** các chức năng cốt lõi (Đăng nhập/Đăng ký, Nhập hồ sơ & mục tiêu học tập, Sinh lộ trình học tập cá nhân hóa bằng AI, Nhắc lịch/Theo dõi tiến độ) hoạt động đúng đặc tả; **0** lỗi mức độ nghiêm trọng (Critical/Blocker). | Kiểm thử chức năng (Functional Testing) theo Test Case dựa trên WBS & SRS. |
| 2 | **Hiệu năng** *(Performance Efficiency)* | Thời gian phản hồi API thông thường **$\le 1.5\text{ giây}$**; thời gian AI sinh lộ trình học tập **$\le 8\text{ giây}$**; hệ thống chịu tải tối thiểu **50 người dùng đồng thời** không lỗi 5xx. | Đo thời gian phản hồi qua Postman / Chrome DevTools và kiểm thử tải cơ bản. |
| 3 | **An toàn thông tin** *(Security)* | **100%** mật khẩu người dùng được mã hóa băm (bcrypt/Argon2); xác thực phiên bằng JWT có thời hạn; không lộ API Key AI ở phía Frontend; chống SQL Injection & XSS cơ bản trên mọi form nhập liệu. | Review mã nguồn, kiểm tra Network/Storage trên trình duyệt và test các payload nhập liệu cơ bản. |
| 4 | **Tính sử dụng** *(Usability)* | Sinh viên mới có thể tạo xong lộ trình học tập đầu tiên trong **$\le 3\text{ phút}$** mà không cần hướng dẫn trực tiếp; tỷ lệ người dùng thử nghiệm đánh giá dễ sử dụng đạt **$\ge 85\%$**; giao diện tương thích Desktop & Mobile (Responsive). | Usability Testing với nhóm sinh viên thử nghiệm (3–5 người) & kiểm tra Responsive. |
| 5 | **Khả năng bảo trì** *(Maintainability)* | Mã nguồn tách biệt rõ ràng Frontend / Backend / AI Service; **100%** PR/Commit tuân thủ quy ước đặt tên và có mô tả rõ ràng; tài liệu API (Swagger/Markdown) và hướng dẫn cài đặt đầy đủ, chạy lại được môi trường mới trong **$\le 15\text{ phút}$**. | Code Review chéo giữa các thành viên, kiểm tra cấu trúc thư mục và chạy thử trên máy sạch. |

---

### 1.2. Definition of Done (DoD)

Một GitHub Issue của dự án chỉ được phép chuyển từ cột **In Review** sang **Done** khi thỏa mãn **đầy đủ 05 điều kiện** tối thiểu sau:

1. **Hoàn thành đúng phạm vi:** Toàn bộ các đầu việc (Acceptance Criteria) mô tả trong Issue đã được thực hiện đầy đủ, không bỏ sót yêu cầu.
2. **Chất lượng kỹ thuật & Tài liệu:** Mã nguồn chạy ổn định, không phát sinh lỗi nghiêm trọng; nếu là tài liệu Markdown phải đúng cấu trúc, không lỗi chính tả, số liệu đồng bộ với Baseline (WBS – PERT – CPM – BAC).
3. **Kiểm thử / Review chéo:** Đã được QA/Tester hoặc ít nhất 01 thành viên khác kiểm tra (test chức năng hoặc review tài liệu/PR) và ghi nhận kết quả **Pass**.
4. **Liên kết Git & GitHub Projects:** Commit/Pull Request đã được đẩy lên nhánh nhóm (`nhom05-66httt1`) với thông điệp chuẩn có gắn `Refs #<id>` hoặc `Closes #<id>`.
5. **Cập nhật trạng thái minh bạch:** Issue đã được gán đủ `Assignee`, `Milestone` (`M_FINAL`), `Labels` phù hợp và cập nhật `Start Date` / `Target Date` trên GitHub Projects.

---

### 1.3. Nhật ký kiểm soát chất lượng / Review mẫu

| Mã Log | Ngày thực hiện | Đối tượng kiểm thử / Review | Người thực hiện | Kết quả | Ghi chú / Hành động khắc phục |
| :-: | :-: | :--- | :--- | :---: | :--- |
| **QC-01** | 28/12/2026 | Rà soát lỗi tồn đọng Task 01–04 (WBS, PERT, đường găng CPM) | Trịnh Thị Thanh Thư (QA) & Vũ Hương Lan (PM) | **Pass** | Đã đối chiếu số liệu WBS – PERT – CPM đồng bộ trước khi khóa Baseline cuối kỳ. |
| **QC-02** | 29/12/2026 | Kiểm thử chức năng Đăng ký / Đăng nhập & mã hóa mật khẩu JWT | Trịnh Thị Thanh Thư (QA) | **Pass** | Mật khẩu đã băm bằng bcrypt, token trả về hợp lệ, chặn truy cập trái phép API. |
| **QC-03** | 30/12/2026 | Kiểm thử luồng gọi AI sinh lộ trình học tập cá nhân hóa | Trịnh Thị Thanh Thư (QA) | **Fail** | Lần 1: Phản hồi chậm (~11s > ngưỡng 8s) khi prompt dài. Đã báo Backend Dev (Nguyễn Hữu Quyết) tối ưu prompt & cache. |
| **QC-04** | 31/12/2026 | Kiểm thử lại luồng AI sinh lộ trình sau khi tối ưu | Trịnh Thị Thanh Thư (QA) | **Pass** | Thời gian phản hồi giảm còn ~4.8s ($\le 8\text{s}$), dữ liệu JSON trả về đúng định dạng. |
| **QC-05** | 02/01/2027 | Review giao diện Responsive & luồng tạo kế hoạch trên Mobile (UI/UX) | Phạm Trường An (BA) & Cao Thanh Tùng (FE) | **Pass** | Giao diện hiển thị tốt trên màn hình 375px và 1440px, thời gian thao tác trung bình ~2 phút 15 giây. |
| **QC-06** | 03/01/2027 | Review chéo nội dung Tệp 02 (EVM/Risk) & Tệp 03 (QA/QC & Truyền thông) | Vũ Hương Lan (PM) & Nguyễn Văn Đa | **Pass** | Đủ 6 chỉ số EVM, đủ 5 chỉ tiêu ISO/IEC 25010, DoD và 2 biên bản họp định kỳ. |

---

## Phần 2: Truyền thông & Bên liên quan (Chương 8)

### 2.1. Độ phức tạp kênh giao tiếp

Công thức tính số kênh giao tiếp trong nhóm dự án:

$$K = \frac{n(n - 1)}{2}$$

Trong đó:
- Nhóm `nhom05-66httt1` có **$n = 6$ thành viên** (PM, BA, Backend Dev, Frontend Dev, QA/Tester, Chi phí & Rủi ro).
- Số kênh giao tiếp nội bộ nhóm:
  $$K_{\text{nhóm}} = \frac{6 \times (6 - 1)}{2} = \frac{30}{2} = \mathbf{15\text{ kênh}}$$
- *(Mở rộng)* Nếu tính thêm Giảng viên hướng dẫn (Đỗ Oanh Cường) vào mạng lưới trao đổi chính thức ($n = 7$), tổng số kênh giao tiếp là $\frac{7 \times 6}{2} = 21\text{ kênh}$. Do số kênh lớn (15–21 kênh), nhóm thống nhất dùng **GitHub Issues/Projects** làm kênh lưu vết chính thức để tránh thất lạc thông tin.

---

### 2.2. Sổ đăng ký các bên liên quan (Stakeholder Register)

Phân tích và phân nhóm theo ma trận **Quyền lực (Power) / Mức độ quan tâm (Interest)**:

| STT | Bên liên quan | Vai trò / Đại diện | Power | Interest | Nhóm chiến lược (Ma trận) | Kỳ vọng chính |
| :-: | :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | **Giảng viên hướng dẫn** | Thầy Đỗ Oanh Cường | Cao | Cao | **Manage Closely** *(Quản lý chặt chẽ)* | Hồ sơ đầy đủ 10 chương CSE392, số liệu nhất quán, GitHub minh bạch, đúng hạn. |
| 2 | **Quản lý dự án (PM)** | Vũ Hương Lan | Cao | Cao | **Manage Closely** *(Quản lý chặt chẽ)* | Điều phối tiến độ đúng Baseline, đảm bảo 100% thành viên đóng góp thực chất. |
| 3 | **Đội ngũ phát triển & QA** | Phạm Trường An (BA), Nguyễn Hữu Quyết (BE), Cao Thanh Tùng (FE), Trịnh Thị Thanh Thư (QA), Nguyễn Văn Đa (Chi phí/Rủi ro) | Trung bình | Cao | **Keep Informed** *(Thông báo thường xuyên)* | Phân công rõ ràng trên GitHub Issues, tài liệu đặc tả & DoD minh bạch, hỗ trợ kịp thời khi gặp vướng mắc. |
| 4 | **Người dùng thử nghiệm** | Sinh viên ngành HTTT/CNTT (3–5 bạn) | Thấp | Trung bình / Cao | **Keep Informed** *(Thông báo & lấy phản hồi)* | Ứng dụng dễ dùng, sinh lộ trình học tập sát thực tế, giao diện trực quan. |

---

### 2.3. Ma trận truyền thông (Communication Matrix)

| Nội dung / Tài liệu truyền thông | Người gửi | Người nhận | Kênh truyền thông | Tần suất | Mục tiêu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Báo cáo tiến độ & kiểm tra Checklist F01–F12 | PM (Vũ Hương Lan) | Giảng viên hướng dẫn & Toàn nhóm | GitHub Projects / Lớp học | Hàng tuần / Trước mốc nộp | Cập nhật tình trạng Milestone `M_FINAL` và xử lý vướng mắc. |
| Cập nhật tiến độ công việc, kéo thẻ Kanban | Tất cả thành viên | PM & Toàn nhóm | GitHub Issues / Projects | Hàng ngày (khi có thay đổi) | Đảm bảo trạng thái `Todo → In Progress → In Review → Done` khớp thực tế. |
| Họp định kỳ nhóm (Sprint/Weekly Sync) | PM chủ trì | Toàn bộ 6 thành viên | Họp trực tiếp / Google Meet | 1–2 lần/tuần | Rà soát việc đã làm, tháo gỡ blocker, phân công việc tiếp theo. |
| Báo cáo lỗi (Bug Report) & Kết quả Review | QA/Tester (Trịnh Thị Thanh Thư) | Dev (Quyết, Tùng) & PM | GitHub Issues / Nhóm chat | Ngay khi phát hiện lỗi | Khắc phục kịp thời để đạt DoD trước khi kéo sang Done. |
| Phản hồi trải nghiệm sử dụng (Usability) | Người dùng thử nghiệm | BA (An) & FE (Tùng) | Form khảo sát / Phỏng vấn nhanh | 1 lần (giai đoạn hoàn thiện) | Tinh chỉnh UI/UX và luồng sinh lộ trình AI. |

---

### 2.4. 02 Biên bản họp định kỳ thực tế (từ ngày 28/12/2026)

#### Biên bản họp số 01 — Khởi động Giai đoạn Cuối kỳ & Rà soát Baseline
- **Thời gian:** 20:00 – 21:00, ngày **28/12/2026**
- **Hình thức:** Họp trực tuyến (Google Meet)
- **Thành phần tham dự:** Đủ 6/6 thành viên (Vũ Hương Lan - Chủ trì, Phạm Trường An, Nguyễn Hữu Quyết, Cao Thanh Tùng, Trịnh Thị Thanh Thư - Thư ký, Nguyễn Văn Đa).
- **1. Việc đã làm:**
  - Thống nhất đọc kỹ yêu cầu Đồ án Cuối kỳ CSE392 (bắt đầu từ 28/12/2026).
  - Rà soát lại toàn bộ kết quả Task 01–04 để chuẩn bị sửa các lỗi tồn đọng trước khi khóa Baseline.
- **2. Vướng mắc:**
  - Một số mốc thời gian và số giờ PERT ở Task 03–04 cần đối chiếu lại cho khớp trước khi tính dự toán BAC ở Tệp 02.
  - Cần tạo gấp Milestone `M_FINAL`, các nhãn (`final-project`, `risk:high`, `quality-gate`) và bộ Issues `[FINAL-01..06]` trên GitHub.
- **3. Phân công tiếp theo:**
  - **Vũ Hương Lan (PM):** Tạo Milestone `M_FINAL`, Labels, Issues trên GitHub Projects và hoàn thiện Tệp 01.
  - **Nguyễn Văn Đa:** Tính toán dự toán BAC, phân bổ PV, tính 6 chỉ số EVM và lập Risk Register (Tệp 02).
  - **Trịnh Thị Thanh Thư (QA):** Lập kế hoạch chất lượng ISO/IEC 25010, DoD và khung truyền thông (Tệp 03).
  - **Phạm Trường An (BA), Nguyễn Hữu Quyết (BE), Cao Thanh Tùng (FE):** Phối hợp rà soát lỗi Task 01–04, chuẩn bị nội dung Tệp 04 và hoàn thiện demo.

---

#### Biên bản họp số 02 — Kiểm tra Tiến độ Triển khai, QA/QC & Chuẩn bị Đóng dự án
- **Thời gian:** 20:30 – 21:30, ngày **02/01/2027**
- **Hình thức:** Họp trực tuyến (Google Meet)
- **Thành phần tham dự:** Đủ 6/6 thành viên (Vũ Hương Lan - Chủ trì, Trịnh Thị Thanh Thư - Thư ký, cùng An, Quyết, Tùng, Đa).
- **1. Việc đã làm:**
  - Đã hoàn thành sửa lỗi Task 01–04, tạo đủ Milestone `M_FINAL` và các Issues cuối kỳ (bao gồm 03 Issues gắn nhãn `risk:high`).
  - Đã hoàn thiện dự thảo Tệp 01, Tệp 02 và Tệp 03; QA đã thực hiện kiểm thử các chức năng chính và ghi nhận log QC-01 đến QC-05.
- **2. Vướng mắc:**
  - Cần rà soát lại lần cuối để đảm bảo 100% thành viên đều có commit `[final]` thực chất trên nhánh `nhom05-66httt1` và gắn `Closes #<id>`.
  - Cần chốt số liệu Plan vs Actual (Tệp 05), chụp ảnh `board_final.png`, `roadmap_final.png` và xuất `slide_bao_ve_cuoi_ky.pdf` trước hạn khóa kho 24 giờ.
- **3. Phân công tiếp theo:**
  - **Trịnh Thị Thanh Thư (QA):** Hoàn thiện log review QC-06 và biên bản họp số 02 vào Tệp 03, commit lên nhánh nhóm.
  - **Phạm Trường An (BA):** Hoàn thiện Tệp 04 (HSMT rút gọn & chấm thầu 3 nhà thầu).
  - **Vũ Hương Lan (PM) & Nguyễn Văn Đa:** Tổng hợp Tệp 05 (Plan vs Actual, Checklist F01–F12), kiểm tra toàn bộ Git log.
  - **Cao Thanh Tùng & Nguyễn Hữu Quyết:** Hỗ trợ hoàn thiện slide bảo vệ `slide_bao_ve_cuoi_ky.pdf` và chụp ảnh minh chứng mới nhất trên GitHub Projects .
