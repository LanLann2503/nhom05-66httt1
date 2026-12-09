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
- **Ngưỡng cảnh báo rủi ro tiến độ:**
  - `Thấp`: $\sigma \le 1.5$ giờ
  - `Trung bình`: $1.5 < \sigma \le 2.2$ giờ
  - `Cao`: $\sigma > 2.2$ giờ *(Cần theo dõi sát, bố trí dự phòng hoặc ghép cặp hỗ trợ)*

---

## 3. Bảng Ước Lượng PERT 3 Điểm Cho 100% WBS Cấp 3

> **Lưu ý:** Cột `Issue #` cần đối chiếu và điền đúng mã Issue từ GitHub Projects (Task 02) của nhóm trước khi nghiệm thu. Các giá trị `O, M, P` dưới đây là bộ số liệu khung chuẩn theo phạm vi đề tài, nhóm có thể tinh chỉnh lại nếu cần trước khi đưa vào cân bằng tải ở tệp `03`.

| Mã WBS | Tên gói công việc | Issue # | Người phụ trách (`R`) | O | M | P | E (giờ) | $\sigma$ | Cơ sở ước lượng (Basis of Estimates) | Cảnh báo rủi ro |
| :--- | :--- | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :---: |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | `#...` | Phạm Trường An (`BA`) | 6 | 8 | 12 | 8.33 | 1.00 | 2 tài liệu đặc tả (~8–10 trang) + 2 buổi họp thống nhất phạm vi với PM & nhóm | Thấp |
| **1.1.2** | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | `#...` | Nguyễn Văn Đa (`CR`) | 8 | 10 | 14 | 10.33 | 1.00 | Phân rã 18 gói WBS, dựng sơ đồ Gantt, lập RACI và bảng dự toán sơ bộ | Thấp |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro *(công việc ẩn)* | `#...` | Nguyễn Văn Đa (`CR`) | 10 | 14 | 18 | 14.00 | 1.33 | Họp định kỳ ~1.5h/tuần × 8 tuần + cập nhật Risk Register và biên bản họp | Thấp |
| **1.2.1** | Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan nghiên cứu | `#...` | Phạm Trường An (`BA`) | 8 | 12 | 16 | 12.00 | 1.33 | Thiết kế form khảo sát (15 câu), thu thập & phân tích 50–100 phản hồi + đọc 5 tài liệu liên quan | Thấp |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | `#...` | Phạm Trường An (`BA`) | 6 | 8 | 12 | 8.33 | 1.00 | Tổng hợp từ kết quả khảo sát thành ~15–20 User Stories / Functional & Non-functional Req | Thấp |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | `#...` | Phạm Trường An (`BA`) | 10 | 14 | 20 | 14.33 | 1.67 | Vẽ Use Case, Activity/Sequence Diagram (5–6 luồng chính) + đặc tả chi tiết SRS | Trung bình |
| **1.3.1** | Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX) | `#...` | Cao Thanh Tùng (`FE`) | 12 | 16 | 22 | 16.33 | 1.67 | Sơ đồ kiến trúc 4 lớp + Wireframe/Figma cho 6–8 màn hình chính (Dashboard, Lịch học, Chat AI...) | Trung bình |
| **1.3.2** | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | `#...` | Nguyễn Hữu Quyết (`BE`) | 8 | 10 | 14 | 10.33 | 1.00 | Thiết kế ERD (~6–8 bảng), chuẩn hóa dữ liệu và viết script SQL/Schema khởi tạo | Thấp |
| **1.3.3** | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | `#...` | Nguyễn Hữu Quyết (`BE`) | 10 | 14 | 24 | 15.00 | 2.33 | Thiết kế cấu trúc JSON input/output, bộ Prompt Engineering và luật ràng buộc chống trùng lịch | **Cao** |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu học tập | `#...` | Nguyễn Hữu Quyết (`BE`) | 16 | 22 | 30 | 22.33 | 2.33 | Cài đặt Auth + ~12–15 RESTful API CRUD (môn học, lịch rảnh, mục tiêu, tiến độ) + Swagger | **Cao** |
| **1.4.2** | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | `#...` | Nguyễn Hữu Quyết (`BE`) | 14 | 20 | 32 | 21.00 | 3.00 | Tích hợp LLM API, parser JSON, xử lý sinh lịch tuần/ngày và logic tái lập lịch khi bỏ lỡ | **Cao** |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp giao diện với API | `#...` | Cao Thanh Tùng (`FE`) | 18 | 24 | 36 | 25.00 | 3.00 | Hiện thực 6–8 màn hình, Calendar/Kanban view, biểu đồ tiến độ và kết nối đầy đủ Backend/AI API | **Cao** |
| **1.5.1** | Lập kế hoạch kiểm thử và xây dựng bộ Test Case | `#...` | Trịnh Thị Thanh Thư (`QA`) | 6 | 8 | 12 | 8.33 | 1.00 | Test Plan + ~30–40 Test Cases (Unit, API Integration, UI, AI Output validation) | Thấp |
| **1.5.2** | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI | `#...` | Trịnh Thị Thanh Thư (`QA`) | 10 | 14 | 22 | 14.67 | 2.00 | Thực thi 30–40 Test Cases, kiểm tra độ hợp lý của lịch AI sinh ra, ghi Bug Log & re-test | Trung bình |
| **1.5.3** | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi *(công việc ẩn)* | `#...` | Trịnh Thị Thanh Thư (`QA`) | 8 | 12 | 20 | 12.67 | 2.00 | Mời 10–15 sinh viên dùng thử, tổng hợp phản hồi UAT, phối hợp BE/FE tinh chỉnh prompt & fix bug | Trung bình |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | `#...` | Nguyễn Hữu Quyết (`BE`) & Cao Thanh Tùng (`FE`) | 6 | 10 | 14 | 10.00 | 1.33 | Tạo seed data thực tế, viết `README.md` hướng dẫn chạy và kịch bản Demo 10 phút *(5h BE + 5h FE)* | Thấp |
| **1.6.2** | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng *(công việc ẩn)* | `#...` | Nguyễn Văn Đa (`CR`) | 12 | 16 | 22 | 16.33 | 1.67 | Tổng hợp báo cáo NCKH (~35–45 trang theo chuẩn khoa) và tài liệu hướng dẫn sử dụng | Trung bình |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu dự án *(công việc ẩn)* | `#...` | Phạm Trường An (`BA`) & Nguyễn Văn Đa (`CR`) | 6 | 8 | 12 | 8.33 | 1.00 | Thiết kế 15–20 slide bảo vệ, rà soát hồ sơ GitHub và chạy thử nghiệm thu nội bộ *(4.17h BA + 4.17h CR)* | Thấp |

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
| **—** | **Tổng nỗ lực cơ sở (Baseline Effort)** | **18** | **247.67** | **100.00%** |
| **—** | **Quỹ dự phòng rủi ro (Contingency Reserve — 15%)** | — | **37.15** | *Tách dòng riêng* |
| **—** | **TỔNG NỖ LỰC DỰ KIẾN TOÀN DỰ ÁN** | **18** | **284.82** | — |

### 4.2. Tổng hợp khối lượng giờ công (`E`) sơ bộ theo Thành viên
*(Số liệu đầu vào phục vụ đánh giá `Utilization %` và cân bằng tải ở tệp `03_danh_gia_va_can_bang_nguon_luc.md`)*

| Thành viên | Vai trò | Các gói WBS phụ trách chính (`R`) | Tổng giờ `E` được giao (giờ) |
| :--- | :--- | :--- | :-: |
| Vũ Hương Lan | Nhóm trưởng (`PM`) | Chịu trách nhiệm phê duyệt (`A`) toàn bộ 18 gói, điều phối chung | *(Cập nhật từ công tác PM/hỗ trợ)* |
| Phạm Trường An | Phân tích nghiệp vụ (`BA`) | `1.1.1`, `1.2.1`, `1.2.2`, `1.2.3`, 50% `1.6.3` | **47.17** |
| Nguyễn Hữu Quyết | Backend & AI (`BE`) | `1.3.2`, `1.3.3`, `1.4.1`, `1.4.2`, 50% `1.6.1` | **73.67** |
| Cao Thanh Tùng | Frontend & UI/UX (`FE`) | `1.3.1`, `1.4.3`, 50% `1.6.1` | **46.33** |
| Trịnh Thị Thanh Thư | Kiểm thử (`QA`) | `1.5.1`, `1.5.2`, `1.5.3` | **35.67** |
| Nguyễn Văn Đa | Chi phí & Rủi ro (`CR`) | `1.1.2`, `1.1.3`, `1.6.2`, 50% `1.6.3` | **44.83** |
| **Tổng cộng** | | **18 gói WBS Cấp 3** | **247.67** |

---

## 5. Ước Lượng Tài Nguyên Phi Nhân Sự (RBS Nhóm 2 & 3)

*(Chi tiết cấu hình từng máy và giải pháp tối ưu hạ tầng được đối chiếu đồng bộ với `01_co_cau_va_nang_luc_nguon_luc.md` và `05_du_toan_chi_phi_va_ha_tang.md`)*

| Nhóm RBS | Hạng mục tài nguyên | Thông số / Định lượng dự kiến | Đơn vị đo | Nguồn cung cấp / Phương án |
| :--- | :--- | :--- | :--- | :--- |
| **2. Hạ tầng tính toán & Thiết bị** | Laptop cá nhân thành viên (6 máy) | CPU Core i5/Ryzen 5 trở lên, RAM 8–16 GB | 6 máy | Tự túc (máy cá nhân) |
| **2. Hạ tầng tính toán & Thiết bị** | Máy chủ chạy thử nghiệm Backend & DB | 1 instance Web + 1 Database PostgreSQL/MySQL | 2 tháng | Localhost + Cloud Free Tier (Render / Railway / Supabase) |
| **3. Phần mềm, Công cụ & API** | Công cụ lập trình & Quản lý dự án | VS Code, Git/GitHub, GitHub Projects, Figma, Postman | 6 tài khoản | Miễn phí (Free / GitHub Education) |
| **3. Phần mềm, Công cụ & API** | LLM API sinh lộ trình học tập | Ước lượng ~1.500–2.000 lượt gọi test + UAT (~2–3 triệu tokens) | Tokens / Requests | Gemini API Free Tier (hoặc OpenAI API mức thử nghiệm) |
| **3. Phần mềm, Công cụ & API** | Dữ liệu NCKH | Bộ dữ liệu khảo sát 50–100 sinh viên + 10 bộ lịch học mẫu | Bộ dữ liệu | Tự thu thập qua Google Forms & tạo dữ liệu giả lập |

---

## 6. Dự Toán Ngân Sách Dự Án (RBS Nhóm 4)

### 6.1. Chi phí trực tiếp (Chi phí thực tế bằng tiền)

| STT | Hạng mục chi phí | Định lượng | Đơn giá (VNĐ) | Thành tiền (VNĐ) | Ghi chú |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1 | Hosting Backend & Database thử nghiệm (2 tháng) | 2 tháng | 0 | **0** | Sử dụng gói Free Tier (Render/Supabase) |
| 2 | LLM API (Gemini API / OpenAI API) | ~3 triệu tokens | 0 – 150.000 | **150.000** | Dự phòng nạp credit test nếu vượt hạn mức Free Tier |
| 3 | In ấn báo cáo NCKH, tài liệu nghiệm thu | 2 bộ | 100.000 | **200.000** | In nộp hội đồng / GVHD |
| 4 | Chi phí khảo sát & hỗ trợ UAT sinh viên mẫu | 1 đợt | 150.000 | **150.000** | Nước uống / quà nhỏ khuyến khích khảo sát |
| **A** | **Tổng chi phí trực tiếp cơ sở** | | | **500.000** | |

### 6.2. Chi phí nhân công quy đổi giả định (Thực hành lập dự toán CNTT)

| Vai trò | Tổng giờ `E` (giờ) | Đơn giá giả định (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) |
| :--- | :-: | :-: | :-: |
| PM / Điều phối (`PM`) | *(Tính từ bảng 03 sau cân bằng)* | 80.000 | — |
| Phân tích nghiệp vụ (`BA`) | 47.17 | 70.000 | 3.301.900 |
| Lập trình Backend & AI (`BE`) | 73.67 | 90.000 | 6.630.300 |
| Lập trình Frontend & UI/UX (`FE`) | 46.33 | 80.000 | 3.706.400 |
| Kiểm thử chất lượng (`QA`) | 35.67 | 65.000 | 2.318.550 |
| Chi phí, Rủi ro & Báo cáo (`CR`) | 44.83 | 65.000 | 2.913.950 |
| **B. Tổng chi phí nhân công quy đổi** | **247.67** | | **18.871.100** |

### 6.3. Tổng hợp dự toán & Dự phòng ngân sách

| Khoản mục | Chi phí trực tiếp (VNĐ) | Tổng chi phí quy đổi gồm nhân công (VNĐ) |
| :--- | :-: | :-: |
| Chi phí cơ sở (`A` và `A + B`) | 500.000 | 19.371.100 |
| **Khoản dự phòng rủi ro (Contingency Reserve — 15%)** | **75.000** | **2.905.665** |
| **TỔNG DỰ TOÁN DỰ ÁN** | **575.000** | **22.276.765** |
