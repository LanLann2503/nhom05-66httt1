# 01. Cơ Cấu Và Năng Lực Nguồn Lực Dự Án (RBS, Skill Matrix, Available Hours & Hạ Tầng)

## 1. Thông Tin Chung Và Tham Chiếu Đầu Vào

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA:** Đỗ Oanh Cường
- **Tài liệu đầu vào tham chiếu:**
  - Hồ sơ Phạm vi, WBS 3 cấp & RACI (`nhom05-66httt1/projects/01-nckh/01-pham-vi-du-an/`)
  - Danh sách thành viên (`nhom05-66httt1/danhsachnhom.md`)

---

## 2. Cấu Trúc Phân Rã Nguồn Lực (RBS — Resource Breakdown Structure)

### 2.1. Phân loại 4 nhóm nguồn lực cốt lõi

| Nhóm nguồn lực (RBS) | Thành phần chi tiết trong dự án | Đơn vị đo |
| :--- | :--- | :--- |
| **1. Nhân lực (Human Resources)** | 6 thành viên lớp `66HTTT1` đảm nhận 6 vai trò: Nhóm trưởng (`PM`), Phân tích nghiệp vụ (`BA`), Phát triển Backend & CSDL (`BE`), Phát triển Frontend & UI/UX (`FE`), Kiểm thử (`QA/Tester`), Chi phí & Rủi ro (`CR`). | Giờ công (`person-hours`) |
| **2. Hạ tầng tính toán & Thiết bị (Hardware / Compute)** | Laptop cá nhân của 6 thành viên dùng lập trình, thiết kế và chạy thử cục bộ; tài nguyên Cloud/Hosting & Database miễn phí cho môi trường demo (Vercel, Render/Railway, Supabase/PostgreSQL Cloud). | GB RAM / Tháng thuê |
| **3. Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)** | IDE (`VS Code` / `Antigravity`), Git & GitHub Projects, Figma/Draw.io, framework Frontend (React/Next.js) & Backend (Node.js/FastAPI), LLM API (Gemini API Free Tier), bộ dữ liệu khảo sát sinh viên và bộ dữ liệu thời khóa biểu/môn học mẫu. | Số tài khoản / Token / Dung lượng (GB) |
| **4. Ngân sách & Dự phòng (Budget & Contingency)** | Chi phí trực tiếp (hạn mức API AI dự phòng, khảo sát/in ấn báo cáo), chi phí nhân công quy đổi giả định theo vai trò (phục vụ thực hành dự toán CNTT) và **Quỹ dự phòng rủi ro (Contingency Reserve: 15%)** tách thành dòng riêng. | VNĐ |

### 2.2. Khung đơn giá quy đổi giả định & danh mục ngân sách (tham chiếu cho tệp `02` và `05`)

| Hạng mục nguồn lực | Đơn vị | Đơn giá tham chiếu (VNĐ) | Ghi chú |
| :--- | :--- | :---: | :--- |
| Nhân công `PM` / `Frontend` (sinh viên NCKH) | Giờ công (`person-hour`) | `80.000` | Đơn giá quy đổi giả định để thực hành dự toán CNTT |
| Nhân công `BA` (sinh viên NCKH) | Giờ công (`person-hour`) | `70.000` | Đơn giá quy đổi giả định để thực hành dự toán CNTT |
| Nhân công `Backend & AI` (sinh viên NCKH) | Giờ công (`person-hour`) | `90.000` | Đơn giá quy đổi giả định để thực hành dự toán CNTT |
| Nhân công `QA/Tester` / `Chi phí & Rủi ro` | Giờ công (`person-hour`) | `65.000` | Đơn giá quy đổi giả định để thực hành dự toán CNTT |
| Cloud Hosting & Database (môi trường Demo) | Gói / Tháng | `0 – 150.000` | Ưu tiên Free Tier (Vercel, Render, Supabase); dự phòng `150.000 VNĐ` nếu cần nâng gói |
| LLM API (Gemini API / OpenAI API) | Gói / Đợt | `0 – 250.000` | Ưu tiên Free Tier; dự phòng `250.000 VNĐ` khi test UAT/vượt rate limit |
| Tên miền `.id.vn` / `.xyz` (tùy chọn Demo) | Năm | `0 – 100.000` | Ưu tiên `.id.vn` miễn phí cho sinh viên hoặc dùng subdomain miễn phí |
| Khảo sát, in ấn báo cáo & slide bảo vệ NCKH | Trọn gói | `200.000` | Chi phí trực tiếp thực tế của nhóm (Tổng trực tiếp cơ sở `700.000 VNĐ`) |
| **Quỹ dự phòng rủi ro (`Contingency Reserve`)** | **Tỷ lệ (%)** | **`15%`** | Áp dụng riêng trên tổng chi phí/nỗ lực dự kiến (`10% – 20%`) |

---

## 3. Ma Trận Kỹ Năng (Skill Matrix)

**Thang đánh giá năng lực (1–5):**
- `1`: Chưa biết / Cần hướng dẫn toàn bộ
- `2`: Biết cơ bản / Cần hỗ trợ khi làm
- `3`: Làm được độc lập các tác vụ chuẩn
- `4`: Thành thạo, xử lý tốt vấn đề phát sinh
- `5`: Rất thành thạo, có thể hướng dẫn/review cho người khác

| STT | Nhóm kỹ năng cốt lõi (theo WBS) | Vũ Hương Lan (PM) | Phạm Trường An (BA) | Nguyễn Hữu Quyết (BE) | Cao Thanh Tùng (FE) | Trịnh Thị Thanh Thư (QA) | Nguyễn Văn Đa (CR) | Điểm cần lưu ý (SPOF / Gap) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | Quản lý dự án, WBS, Git & GitHub Projects | `4` | `3` | `3` | `3` | `3` | `3` | An toàn (6/6 đạt >= 3) |
| 2 | Khảo sát, phân tích nghiệp vụ & viết SRS | `4` | `4` | `2` | `2` | `3` | `3` | An toàn (4/6 đạt >= 3) |
| 3 | Thiết kế UI/UX (Wireframe, Figma) | `2` | `3` | `2` | `4` | `2` | `2` | Tùng chính, An hỗ trợ |
| 4 | Thiết kế CSDL (ERD, SQL) & Backend API | `2` | `3` | `4` | `2` | `2` | `2` | Quyết chính, An hỗ trợ ERD |
| 5 | Tích hợp LLM API & Prompt Engineering | `2` | `2` | `3` | `2` | `1` | `2` | **SPOF & Skill Gap** (chỉ Quyết đạt 3) |
| 6 | Phát triển Frontend Web & tích hợp API | `2` | `2` | `3` | `4` | `2` | `2` | Tùng chính, Quyết hỗ trợ |
| 7 | Lập Test Plan, viết Test Case & UAT | `3` | `3` | `2` | `2` | `4` | `3` | An toàn (4/6 đạt >= 3) |
| 8 | Dự toán chi phí, quản lý rủi ro & viết báo cáo NCKH | `4` | `3` | `2` | `2` | `3` | `4` | An toàn (4/6 đạt >= 3) |

> **Nhận xét sơ bộ cho tệp `03_danh_gia_va_can_bang_nguon_luc.md`:**
> - Kỹ năng **Tích hợp LLM API & Prompt Engineering** đang là **Single Point of Failure (SPOF)** và **Skill Gap** lớn nhất của nhóm (chỉ Nguyễn Hữu Quyết đạt mức `3`, các thành viên khác ở mức `1–2`). Cần ghép cặp (`Pair Work`) cùng Phạm Trường An / Cao Thanh Tùng trong giai đoạn `1.3.3` và `1.4.2`.

---

## 4. Quỹ Giờ Khả Dụng Thực Tế (Available Hours)

### 4.1. Công thức và giả định hiệu suất

- **Công thức tính:**
  ```text
  Available Hours = Số tuần thực hiện × Số giờ rảnh/tuần × Focus Factor
  ```
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng `0.75` (trong khoảng quy chuẩn `0.70 – 0.80`) để tính đến thời gian họp nhóm, chuyển ngữ cảnh và xử lý lỗi phát sinh.
- **Số giờ rảnh/tuần:** Đã trừ lịch học chính khóa trên giảng đường (~15–18 tiết/tuần), lịch ôn thi giữa kỳ/cuối kỳ và lịch bận cá nhân của từng thành viên.

### 4.2. Bảng quỹ giờ khả dụng theo thành viên (Toàn dự án)

- **Tổng thời gian thực hiện dự án:** `12` tuần làm việc hiệu dụng (trải trên khung `16` tuần dương lịch từ `07/12/2026` đến `28/03/2027` theo lịch GitHub Projects sau khi trừ thời gian thi học kỳ và nghỉ Tết Nguyên Đán, chia theo 6 giai đoạn WBS Cấp 2).

| STT | Thành viên | Vai trò | Số tuần | Giờ rảnh/tuần (đã trừ lịch học/thi) | Focus Factor | Available Hours (Tổng dự án) | Ghi chú lịch bận / thi |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Vũ Hương Lan | PM | `12` | `10` | `0.75` | **`90.0`** | Trừ lịch học 5 buổi/tuần và lịch ôn thi giữa/cuối kỳ |
| 2 | Phạm Trường An | BA | `12` | `10` | `0.75` | **`90.0`** | Trừ lịch học chính khóa và lịch bài tập lớn môn khác |
| 3 | Nguyễn Hữu Quyết | Backend Dev | `12` | `12` | `0.75` | **`108.0`** | Rảnh thêm buổi tối & cuối tuần để xử lý Backend/AI |
| 4 | Cao Thanh Tùng | Frontend Dev | `12` | `10` | `0.75` | **`90.0`** | Trừ lịch học chính khóa và lịch thi cuối kỳ |
| 5 | Trịnh Thị Thanh Thư | QA/Tester | `12` | `8` | `0.75` | **`72.0`** | Bận lịch học thêm/môn chuyên ngành, tập trung mạnh ở giai đoạn `1.5` |
| 6 | Nguyễn Văn Đa | Chi phí & Rủi ro | `12` | `8` | `0.75` | **`72.0`** | Trừ lịch học chính khóa, tập trung vào `1.1`, `1.2` và `1.6` |
| | **TỔNG CỘNG** | | | **`58` giờ/tuần** | | **`522.0` giờ** | |

### 4.3. Phân bổ quỹ giờ khả dụng theo từng Giai đoạn / Milestone (`1.1` – `1.6`)

| Thành viên | 1.1 Khởi tạo & QLDA (`1` tuần) | 1.2 Khảo sát & Phân tích (`2` tuần) | 1.3 Thiết kế & Mô hình AI (`2` tuần) | 1.4 Phát triển & Tích hợp AI (`4` tuần) | 1.5 Kiểm thử & UAT (`2` tuần) | 1.6 Demo & Báo cáo NCKH (`1` tuần) | Tổng Available Hours |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Vũ Hương Lan (PM) | `7.5` | `15.0` | `15.0` | `30.0` | `15.0` | `7.5` | **`90.0`** |
| Phạm Trường An (BA) | `7.5` | `15.0` | `15.0` | `30.0` | `15.0` | `7.5` | **`90.0`** |
| Nguyễn Hữu Quyết (BE) | `9.0` | `18.0` | `18.0` | `36.0` | `18.0` | `9.0` | **`108.0`** |
| Cao Thanh Tùng (FE) | `7.5` | `15.0` | `15.0` | `30.0` | `15.0` | `7.5` | **`90.0`** |
| Trịnh Thị Thanh Thư (QA) | `6.0` | `12.0` | `12.0` | `24.0` | `12.0` | `6.0` | **`72.0`** |
| Nguyễn Văn Đa (CR) | `6.0` | `12.0` | `12.0` | `24.0` | `12.0` | `6.0` | **`72.0`** |
| **Tổng theo giai đoạn** | **`43.5`** | **`87.0`** | **`87.0`** | **`174.0`** | **`87.0`** | **`43.5`** | **`522.0`** |

---

## 5. Hiện Trạng Hạ Tầng, Công Cụ & Dữ Liệu Hiện Có

### 5.1. Phần cứng cá nhân của các thành viên

| STT | Thành viên | Thiết bị | CPU | RAM | GPU (nếu có) | Mức đáp ứng |
| :-: | :--- | :--- | :--- | :---: | :--- | :--- |
| 1 | Vũ Hương Lan | Laptop cá nhân | Intel Core i5 (Gen 11+) | `8 GB` | Onboard | Đáp ứng tốt soạn thảo tài liệu, quản lý GitHub |
| 2 | Phạm Trường An | Laptop cá nhân | Intel Core i5 / Ryzen 5 | `16 GB` | Onboard / Rời cơ bản | Đáp ứng tốt phân tích thiết kế, vẽ sơ đồ, chạy web test |
| 3 | Nguyễn Hữu Quyết | Laptop cá nhân | Intel Core i5 / i7 | `16 GB` | Rời cơ bản | Đáp ứng tốt chạy Backend API, PostgreSQL/Docker cục bộ |
| 4 | Cao Thanh Tùng | Laptop cá nhân | Intel Core i5 / Ryzen 5 | `16 GB` | Onboard / Rời cơ bản | Đáp ứng tốt thiết kế Figma và chạy Frontend dev server |
| 5 | Trịnh Thị Thanh Thư | Laptop cá nhân | Intel Core i5 | `8 GB` | Onboard | Đáp ứng tốt viết Test Case, kiểm thử web đa trình duyệt |
| 6 | Nguyễn Văn Đa | Laptop cá nhân | Intel Core i5 | `8 GB` | Onboard | Đáp ứng tốt lập bảng dự toán, quản lý rủi ro & báo cáo |

> **Đánh giá sơ bộ:** Mô-đun AI của ứng dụng gọi mô hình ngôn ngữ lớn (LLM) qua Cloud API nên không yêu cầu máy cá nhân phải có GPU VRAM lớn. Toàn bộ 6 máy đạt chuẩn tối thiểu (`>= 8 GB` RAM) để phục vụ vai trò được giao.

### 5.2. Phần mềm, API, Dữ liệu và Phương án miễn phí dự phòng

| Hạng mục | Công cụ / Nền tảng dự kiến | Chi phí / Gói sử dụng hiện có | Phương án miễn phí / dự phòng nếu vượt hạn mức |
| :--- | :--- | :--- | :--- |
| Quản lý mã nguồn & Tiến độ | Git, GitHub, GitHub Projects | Miễn phí (GitHub Free / Student) | Không phát sinh chi phí |
| Thiết kế UI/UX & Sơ đồ | Figma, Draw.io, Mermaid | Miễn phí (Starter / Education) | Dùng Draw.io / Mermaid mã nguồn mở |
| Môi trường lập trình | VS Code / Antigravity IDE | Miễn phí | Không phát sinh chi phí |
| Cơ sở dữ liệu & Hosting Demo | PostgreSQL (Supabase / Neon), Render / Vercel | Gói miễn phí (`Free Tier`) | Chạy demo cục bộ (`localhost`) qua PostgreSQL/Docker khi hết hạn mức cloud |
| Mô hình AI (LLM API) | Gemini API (`gemini-2.5-flash` / Free Tier) | Miễn phí (theo hạn mức RPM/RPD của Google AI Studio) | Tạo API key dự phòng giữa các thành viên hoặc dùng thuật toán xếp lịch rule-based fallback để đảm bảo không trùng giờ học |
| Dữ liệu thử nghiệm & Khảo sát | Google Forms khảo sát sinh viên `66HTTT1` + bộ dữ liệu môn học/thời khóa biểu mẫu tự tạo | Miễn phí, thu thập hợp pháp trong phạm vi lớp/khoa | Ẩn danh hóa toàn bộ dữ liệu cá nhân sinh viên trước khi đưa vào thử nghiệm |
