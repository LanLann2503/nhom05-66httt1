# 02. Bảng Ước Lượng Nguồn Lực PERT (WBS Cấp 3), Tài Nguyên Phi Nhân Sự & Dự Toán

## 1. Thông Tin Chung

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Tài liệu tham chiếu:**
  - Cây WBS 3 cấp & Từ điển WBS (`01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`)
  - Tuyên bố phạm vi (`01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`) — *Loại trừ 100% hạng mục Out-of-Scope*
  - Ma trận RACI (`01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`)
  - Cơ cấu & Năng lực nguồn lực (`03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md`)

---

## 2. Phương Pháp & Quy Ước Ước Lượng PERT

Mỗi gói công việc ở **WBS Cấp 3** (khớp 1-1 với `#Issue` trên GitHub Projects) được ước lượng theo phương pháp **Bottom-Up + PERT 3 điểm** với đơn vị thống nhất là **giờ công (`person-hours`)**:

- **`O` (Optimistic):** Thời gian hoàn thành trong điều kiện thuận lợi nhất.
- **`M` (Most Likely):** Thời gian hoàn thành khả dĩ nhất trong điều kiện thực tế.
- **`P` (Pessimistic):** Thời gian hoàn thành khi gặp trở ngại/rủi ro kỹ thuật.
- **Ràng buộc hợp lệ:** $O \le M \le P$
- **Công thức tính toán:**
  - Giá trị kỳ vọng: $E = \frac{O + 4M + P}{6}$
  - Độ lệch chuẩn (mức độ bất định): $\sigma = \frac{P - O}{6}$
  - Phương sai từng gói: $V_i = \sigma_i^2 = \left(\frac{P - O}{6}\right)^2$
  - Độ lệch chuẩn tổng toàn dự án: $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$
- **Ngưỡng cảnh báo rủi ro tiến độ:**
  - `Thấp`: $\sigma \le 1.5$ giờ
  - `Trung bình`: $1.5 < \sigma \le 2.2$ giờ
  - `Cao`: $\sigma > 2.2$ giờ *(Cần theo dõi sát, bố trí dự phòng hoặc ghép cặp hỗ trợ)*

---

## 3. Bảng Ước Lượng PERT 3 Điểm Cho 100% WBS Cấp 3

> **Lưu ý:** Cột `Issue #` đã được đối chiếu 1-1 với 18 Issues (`#1`–`#18`) trên kho GitHub `LanLann2503/nhom05-66httt1` và tài liệu `02-github-projects/01_ke_hoach_va_cau_hinh_github_projects.md`.

| Mã WBS | Tên gói công việc | Issue # | Người phụ trách (`R`) | O | M | P | E (giờ) | $\sigma$ | $V_i$ | Cơ sở ước lượng (Basis of Estimates) | Cảnh báo rủi ro |
| :--- | :--- | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- | :---: |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | `#1` | Phạm Trường An (`BA`) | 6 | 8 | 12 | 8.33 | 1.00 | 1.00 | 2 tài liệu đặc tả (~8–10 trang) + 2 buổi họp thống nhất phạm vi với PM & nhóm | Thấp |
| **1.1.2** | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | `#2` | Nguyễn Văn Đa (`CR`) | 8 | 10 | 14 | 10.33 | 1.00 | 1.00 | Phân rã 18 gói WBS, dựng sơ đồ Gantt, lập RACI và bảng dự toán sơ bộ | Thấp |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro *(công việc ẩn)* | `#3` | Nguyễn Văn Đa (`CR`) | 10 | 14 | 18 | 14.00 | 1.33 | 1.78 | Họp định kỳ ~1.5h/tuần × 8 tuần + cập nhật Risk Register và biên bản họp | Thấp |
| **1.2.1** | Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan nghiên cứu *(công việc ẩn dữ liệu)* | `#4` | Phạm Trường An (`BA`) | 8 | 12 | 16 | 12.00 | 1.33 | 1.78 | Thiết kế form khảo sát (15 câu), thu thập, làm sạch & phân tích 50–100 phản hồi + đọc 5 tài liệu liên quan | Thấp |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | `#5` | Phạm Trường An (`BA`) | 6 | 8 | 12 | 8.33 | 1.00 | 1.00 | Tổng hợp từ kết quả khảo sát thành ~15–20 User Stories / Functional & Non-functional Req | Thấp |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | `#6` | Phạm Trường An (`BA`) | 10 | 14 | 20 | 14.33 | 1.67 | 2.78 | Vẽ Use Case, Activity/Sequence Diagram (5–6 luồng chính) + đặc tả chi tiết SRS | Trung bình |
| **1.3.1** | Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX) | `#7` | Cao Thanh Tùng (`FE`) | 12 | 16 | 22 | 16.33 | 1.67 | 2.78 | Sơ đồ kiến trúc 4 lớp + Wireframe/Figma cho 6–8 màn hình chính (Dashboard, Lịch học, Chat AI...) | Trung bình |
| **1.3.2** | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | `#8` | Nguyễn Hữu Quyết (`BE`) | 8 | 10 | 14 | 10.33 | 1.00 | 1.00 | Thiết kế ERD (~6–8 bảng), chuẩn hóa dữ liệu và viết script SQL/Schema khởi tạo | Thấp |
| **1.3.3** | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | `#9` | Nguyễn Hữu Quyết (`BE`) | 10 | 14 | 24 | 15.00 | 2.33 | 5.44 | Thiết kế cấu trúc JSON input/output, bộ Prompt Engineering và luật ràng buộc chống trùng lịch | **Cao** |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu học tập | `#10` | Nguyễn Hữu Quyết (`BE`) | 16 | 22 | 30 | 22.33 | 2.33 | 5.44 | Cài đặt Auth + ~12–15 RESTful API CRUD (môn học, lịch rảnh, mục tiêu, tiến độ) + Swagger | **Cao** |
| **1.4.2** | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa *(tích hợp ẩn)* | `#11` | Nguyễn Hữu Quyết (`BE`) | 14 | 20 | 32 | 21.00 | 3.00 | 9.00 | Tích hợp LLM API, parser JSON, xử lý sinh lịch tuần/ngày, logic tái lập lịch và tích hợp vào Backend DB | **Cao** |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp giao diện với API *(tích hợp ẩn)* | `#12` | Cao Thanh Tùng (`FE`) | 18 | 24 | 36 | 25.00 | 3.00 | 9.00 | Hiện thực 6–8 màn hình, Calendar/Kanban view, biểu đồ tiến độ và tích hợp đồng bộ Backend/AI API | **Cao** |
| **1.5.1** | Lập kế hoạch kiểm thử và xây dựng bộ Test Case *(công việc ẩn QA)* | `#13` | Trịnh Thị Thanh Thư (`QA`) | 6 | 8 | 12 | 8.33 | 1.00 | 1.00 | Test Plan + ~30–40 Test Cases (Unit, API Integration, UI, AI Output validation) | Thấp |
| **1.5.2** | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI *(bug fixing ẩn)* | `#14` | Trịnh Thị Thanh Thư (`QA`) | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | Thực thi 30–40 Test Cases, kiểm tra độ hợp lý của lịch AI sinh ra, ghi Bug Log, phối hợp sửa lỗi & re-test | Trung bình |
| **1.5.3** | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi *(công việc ẩn)* | `#15` | Trịnh Thị Thanh Thư (`QA`) | 8 | 12 | 20 | 12.67 | 2.00 | 4.00 | Mời 10–15 sinh viên dùng thử, tổng hợp phản hồi UAT, phối hợp BE/FE tinh chỉnh prompt & fix bug | Trung bình |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | `#16` | Nguyễn Hữu Quyết (`BE`) & Cao Thanh Tùng (`FE`) | 6 | 10 | 14 | 10.00 | 1.33 | 1.78 | Tạo seed data thực tế, viết `README.md` hướng dẫn chạy và kịch bản Demo 10 phút *(5h BE + 5h FE)* | Thấp |
| **1.6.2** | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng *(công việc ẩn)* | `#17` | Nguyễn Văn Đa (`CR`) | 12 | 16 | 22 | 16.33 | 1.67 | 2.78 | Tổng hợp báo cáo NCKH (~35–45 trang theo chuẩn khoa) và tài liệu hướng dẫn sử dụng | Trung bình |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu dự án *(công việc ẩn)* | `#18` | Phạm Trường An (`BA`) & Nguyễn Văn Đa (`CR`) | 6 | 8 | 12 | 8.33 | 1.00 | 1.00 | Thiết kế 15–20 slide bảo vệ, rà soát hồ sơ GitHub và chạy thử nghiệm thu nội bộ *(4.17h BA + 4.17h CR)* | Thấp |

---

## 4. Tổng Hợp Nỗ Lực Bottom-Up & Quỹ Dự Phòng Rủi Ro

### 4.1. Tổng hợp theo Giai đoạn (WBS Cấp 2)

| Mã WBS Cấp 2 | Tên giai đoạn / Milestone | Số gói Cấp 3 | Tổng E (giờ) | Tỷ trọng (%) |
| :---: | :--- | :-: | :-: | :-: |
| **1.1** | Khởi tạo và Quản lý dự án | 3 | 32.67 | 13.19% |
| **1.2** | Khảo sát và Phân tích yêu cầu | 3 | 34.67 | 14.00% |
| **1.3** | Thiết kế hệ thống và Mô hình AI | 3 | 41.67 | 16.82% |
| **1.4** | Phát triển ứng dụng và Tích hợp AI | 3 | 68.33 | 27.59% |
| **1.5** | Kiểm thử và Đánh giá hệ thống | 3 | 35.67 | 14.40% |
| **1.6** | Triển khai Demo và Hoàn thiện báo cáo NCKH | 3 | 34.67 | 14.00% |
| **—** | **Tổng nỗ lực cơ sở (Baseline Effort)** | **18** | **247.67** *(làm tròn từng dòng: `247.64`)* | **100.00%** |
| **—** | **Quỹ dự phòng rủi ro (Contingency Reserve — 15%)** | — | **37.15** | *Tách dòng riêng* |
| **—** | **TỔNG NỖ LỰC DỰ KIẾN TOÀN DỰ ÁN** | **18** | **284.82** | — |

### 4.2. Tổng hợp khối lượng giờ công (`E`) sơ bộ theo Thành viên
*(Số liệu đầu vào phục vụ đánh giá `Utilization %` và cân bằng tải ở tệp `03_danh_gia_va_can_bang_nguon_luc.md`)*

| Thành viên | Vai trò | Các gói WBS phụ trách chính (`R`) | Tổng giờ `E` được giao (giờ) |
| :--- | :--- | :--- | :-: |
| Vũ Hương Lan | Nhóm trưởng (`PM`) | Chịu trách nhiệm phê duyệt (`A`) toàn bộ 18 gói; sau cân bằng tải đảm nhận `37.99h` điều phối, review & hỗ trợ tại `03_` | **0.00** *(sau cân bằng: `37.99`)* |
| Phạm Trường An | Phân tích nghiệp vụ (`BA`) | `1.1.1`, `1.2.1`, `1.2.2`, `1.2.3`, 50% `1.6.3` | **47.17** |
| Nguyễn Hữu Quyết | Backend & AI (`BE`) | `1.3.2`, `1.3.3`, `1.4.1`, `1.4.2`, 50% `1.6.1` | **73.67** |
| Cao Thanh Tùng | Frontend & UI/UX (`FE`) | `1.3.1`, `1.4.3`, 50% `1.6.1` | **46.33** |
| Trịnh Thị Thanh Thư | Kiểm thử (`QA`) | `1.5.1`, `1.5.2`, `1.5.3` | **35.67** |
| Nguyễn Văn Đa | Chi phí & Rủi ro (`CR`) | `1.1.2`, `1.1.3`, `1.6.2`, 50% `1.6.3` | **44.83** |
| **Tổng cộng** | | **18 gói WBS Cấp 3** | **247.67** |

### 4.3. Thống Kê Độ Bất Định, Khoảng Tin Cậy & Cảnh Báo Gói Sigma Cao

- **Tổng phương sai toàn dự án:** $\sum V_i = 56.56$
- **Độ lệch chuẩn tổng toàn dự án:** $\sigma_{\text{tổng}} = \sqrt{\sum V_i} = \sqrt{56.56} = \mathbf{7.52}$ **giờ**

#### Bảng khoảng tin cậy (Confidence Interval) cho tổng nỗ lực cơ sở ($E_{\text{tổng}} = 247.67$ giờ)

| Mức độ tin cậy | Z-score | Công thức | Khoảng ước lượng (giờ) | Ý nghĩa quản trị |
| :---: | :---: | :--- | :---: | :--- |
| **68.27%** | $\pm 1\sigma_{\text{tổng}}$ | $247.67 \pm 7.52$ | **240.15 – 255.19** | Khoảng dao động kỳ vọng trong điều kiện bình thường |
| **95.45%** | $\pm 2\sigma_{\text{tổng}}$ | $247.67 \pm 15.04$ | **232.63 – 262.71** | Mức an toàn cao; nằm gọn trong quỹ dự phòng 15% (`284.82h`) |
| **99.73%** | $\pm 3\sigma_{\text{tổng}}$ | $247.67 \pm 22.56$ | **225.11 – 270.23** | Ngưỡng cận trên gần như tuyệt đối khi nhiều rủi ro xảy ra đồng thời |

#### Bảng cảnh báo các gói công việc có độ lệch chuẩn cao ($\sigma > 2.2$ giờ)

| Mã WBS | Issue # | Tên gói công việc | $\sigma$ (giờ) | $V_i$ | Nguyên nhân bất định chính | Biện pháp kiểm soát & dự phòng |
| :---: | :-: | :--- | :-: | :-: | :--- | :--- |
| **1.3.3** | `#9` | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | **2.33** | 5.44 | Prompt AI dễ sinh JSON sai định dạng hoặc xếp trùng lịch | Chuẩn hóa JSON Schema, viết bộ rule hậu kiểm (post-validation) |
| **1.4.1** | `#10` | Xây dựng Backend API và quản lý dữ liệu học tập | **2.33** | 5.44 | Số lượng endpoint CRUD nhiều (~12–15 API) và xử lý Auth | Chia nhỏ milestone theo tuần, ưu tiên API lõi trước |
| **1.4.2** | `#11` | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | **3.00** | 9.00 | Phụ thuộc giới hạn RPM/rate-limit của LLM API và logic tái lập lịch | Dùng cơ chế retry/fallback, mock response khi dev để không nghẽn |
| **1.4.3** | `#12` | Xây dựng Frontend Web/App và tích hợp giao diện với API | **3.00** | 9.00 | Giao diện Calendar/Kanban phức tạp và dễ phát sinh lỗi khi ghép API | Chốt contract API sớm với BE, ghép từng màn hình theo tiến độ |

---

## 5. Ước Lượng Tài Nguyên Phi Nhân Sự (RBS Nhóm 2 & 3)

*(Chi tiết cấu hình từng máy và giải pháp tối ưu hạ tầng được đối chiếu đồng bộ với `01_co_cau_va_nang_luc_nguon_luc.md` và `05_du_toan_chi_phi_va_ha_tang.md`)*

| Nhóm RBS | Hạng mục tài nguyên | Thông số / Định lượng dự kiến | Đơn vị đo | Nguồn cung cấp / Phương án |
| :--- | :--- | :--- | :--- | :--- |
| **2. Hạ tầng tính toán & Thiết bị** | Laptop cá nhân thành viên (6 máy) | CPU Core i5/Ryzen 5 trở lên, RAM 8–16 GB | 6 máy | Tự túc (máy cá nhân) |
| **2. Hạ tầng tính toán & Thiết bị** | Máy chủ chạy thử nghiệm Backend & DB | 1 instance Web + 1 Database PostgreSQL/MySQL | 3 tháng | Localhost + Cloud Free Tier (Render / Railway / Supabase) |
| **3. Phần mềm, Công cụ & API** | Công cụ lập trình & Quản lý dự án | VS Code, Git/GitHub, GitHub Projects, Figma, Postman | 6 tài khoản | Miễn phí (Free / GitHub Education) |
| **3. Phần mềm, Công cụ & API** | LLM API sinh lộ trình học tập | Ước lượng ~2.000.000–5.000.000 tokens (phát triển, test & UAT 30–50 sinh viên) | Tokens / Requests | Gemini API Free Tier (dự phòng gói trả phí nếu vượt RPM) |
| **3. Phần mềm, Công cụ & API** | Dữ liệu NCKH | Bộ dữ liệu khảo sát 50–100 sinh viên + 50–100 bộ kịch bản lịch học mẫu | Bộ dữ liệu | Tự thu thập qua Google Forms & tạo dữ liệu giả lập |

---

## 6. Dự Toán Ngân Sách Dự Án (RBS Nhóm 4)

### 6.1. Chi phí trực tiếp (Chi phí thực tế bằng tiền — đồng bộ với `05_du_toan_chi_phi_va_ha_tang.md`)

| STT | Hạng mục chi phí | Định lượng | Đơn giá (VNĐ) | Thành tiền (VNĐ) | Ghi chú |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1 | Hosting Backend / Database (dự phòng nâng gói nếu Free Tier ngủ đông) | 3 tháng | 50.000 | **150.000** | Sử dụng Free Tier (`0 VNĐ`) trong giai đoạn dev; dự phòng nâng gói khi UAT/Demo |
| 2 | LLM API (Gemini API / OpenAI API dự phòng vượt hạn mức Free Tier) | ~2–5 triệu tokens | — | **250.000** | Ưu tiên Gemini Free Tier (`0 VNĐ`), chỉ nạp credit khi vượt giới hạn RPM |
| 3 | Tên miền `.id.vn` / `.xyz` (tùy chọn cho bản demo) | 1 năm | 100.000 | **100.000** | Hoặc dùng miễn phí `.id.vn` cho sinh viên / subdomain Vercel & Render |
| 4 | In ấn tài liệu, báo cáo NCKH, biểu mẫu khảo sát | Trọn gói | — | **200.000** | In bản thảo góp ý & bản nộp hội đồng nghiệm thu |
| **A** | **Tổng chi phí trực tiếp cơ sở** | | | **700.000** | Chia 6 thành viên ≈ `116.667 VNĐ`/người |

### 6.2. Chi phí nhân công quy đổi giả định (Tính trên phân bổ sau cân bằng tải của đủ 6 vai trò tại `03_`)

| Vai trò | Tổng giờ `E` sau cân bằng (giờ) | Đơn giá giả định (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) |
| :--- | :-: | :-: | :-: |
| PM / Điều phối (`PM` — Vũ Hương Lan) | `37.99` | `80.000` | `3.039.200` |
| Phân tích nghiệp vụ (`BA` — Phạm Trường An) | `48.16` | `70.000` | `3.371.200` |
| Lập trình Backend & AI (`BE` — Nguyễn Hữu Quyết) | `51.66` | `90.000` | `4.649.400` |
| Lập trình Frontend & UI/UX (`FE` — Cao Thanh Tùng) | `44.00` | `80.000` | `3.520.000` |
| Kiểm thử chất lượng (`QA` — Trịnh Thị Thanh Thư) | `30.84` | `65.000` | `2.004.600` |
| Chi phí, Rủi ro & Báo cáo (`CR` — Nguyễn Văn Đa) | `34.99` | `65.000` | `2.274.350` |
| **B. Tổng chi phí nhân công quy đổi** | **`247.64`** | | **`18.858.750`** |

### 6.3. Tổng hợp dự toán & Dự phòng ngân sách

| Khoản mục | Chi phí trực tiếp (VNĐ) | Tổng chi phí quy đổi gồm nhân công (VNĐ) |
| :--- | :-: | :-: |
| Chi phí cơ sở (`A` và `A + B`) | `700.000` | `19.558.750` |
| **Khoản dự phòng rủi ro (Contingency Reserve — 15%)** | **`105.000`** | **`2.933.813`** |
| **TỔNG DỰ TOÁN DỰ ÁN** | **`805.000`** | **`22.492.563`** |
   