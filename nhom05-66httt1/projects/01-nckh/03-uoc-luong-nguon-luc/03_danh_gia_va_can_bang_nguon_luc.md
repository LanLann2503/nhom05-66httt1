# 03. Đánh Giá Nguồn Lực Và Kế Hoạch Cân Bằng Tải

## 1. Thông Tin Chung & Cơ Sở Đối Chiếu

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA:** Đỗ Oanh Cường
- **Người phụ trách tài liệu:** Nguyễn Văn Đa (`2451160753`) — Quản lý Chi phí, Rủi ro & Báo cáo (`CR`)

### 1.1. Tài liệu đầu vào đối chiếu
- Năng lực cung ứng (**Capacity** — `Available Hours`, `Skill Matrix`, hạ tầng hiện có): [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md)
- Nhu cầu nguồn lực (**Demand** — giờ công kỳ vọng `E` từ PERT cho 18 gói WBS Cấp 3): [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md)
- Dự toán chi phí, hạ tầng, công cụ & dữ liệu: [05_du_toan_chi_phi_va_ha_tang.md](./05_du_toan_chi_phi_va_ha_tang.md)
- Phân công RACI & danh sách Issues/lịch trình gốc: [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và [01_ke_hoach_va_cau_hinh_github_projects.md](../02-github-projects/01_ke_hoach_va_cau_hinh_github_projects.md)

### 1.2. Công thức và ngưỡng đánh giá

```text
Available Hours = Số tuần thực hiện × Số giờ rảnh/tuần × Focus_Factor (0.75)
Utilization (%) = (Tổng giờ ước lượng E được giao / Available Hours) × 100%
```

| Ngưỡng `Utilization (%)` | Phân loại trạng thái | Hành động kỹ thuật bắt buộc |
| :---: | :--- | :--- |
| `< 60%` | Dư tải (`Under-utilized`) | Xem xét phân bổ thêm công việc hỗ trợ thành viên đang quá tải. |
| `60% – 85%` | Tối ưu / An toàn (`Optimal`) | Giữ nguyên kế hoạch phân công. |
| `86% – 100%` | Cận biên (`High Risk`) | Theo dõi sát tiến độ; không giao thêm việc phát sinh. |
| `> 100%` | **Quá tải (`Over-allocated`)** | **Bắt buộc điều chỉnh** bằng *Resource Leveling* (giãn lịch) hoặc *Resource Smoothing* / chia sẻ tải RACI. |

---

## 2. Đối Chiếu Demand vs. Capacity (Trước Điều Chỉnh)

### 2.1. Bảng tổng hợp mức độ sử dụng nhân lực toàn dự án (Khung 12 tuần — `01_` & `02_`)

Theo `01_co_cau_va_nang_luc_nguon_luc.md`, tổng quỹ giờ khả dụng của 6 thành viên là **`522.0` giờ** (trong 12 tuần hiệu dụng, `Focus Factor = 0.75`). Theo `02_bang_uoc_luong_pert_wbs.md`, tổng nỗ lực cơ sở (Baseline Effort) của 18 gói WBS là **`247.67` giờ** (chưa tính `37.15` giờ quỹ dự phòng 15% và chưa tách giờ điều phối trực tiếp của `PM`).

| STT | Thành viên | Vai trò | Các gói WBS giữ `R` (`02_`) | Available Hours *(giờ)* | Demand `E` *(giờ)* | `Utilization (%)` | Trạng thái | Nhận xét |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| 1 | Vũ Hương Lan | `PM` | Chịu trách nhiệm `A` toàn bộ 18 gói *(chưa gán giờ `R`)* | `90.0` | `0.00` | **`0.00%`** | Dư tải *(chưa tính giờ PM)* | Thực tế có tham gia điều phối, review PR & hỗ trợ ở nhiều Issues trên GitHub Projects |
| 2 | Phạm Trường An | `BA` | `1.1.1, 1.2.1, 1.2.2, 1.2.3`, 50% `1.6.3` | `90.0` | `47.17` | **`52.41%`** | Dư tải (`< 60%`) | Tổng kỳ vừa sức nhưng dồn rất nặng vào giai đoạn `1.1–1.2` |
| 3 | Nguyễn Hữu Quyết | `BE` | `1.3.2, 1.3.3, 1.4.1, 1.4.2`, 50% `1.6.1` | `108.0` | `73.67` | **`68.21%`** | Tối ưu (`60–85%`) | Cao nhất nhóm; dồn tải lớn ở giai đoạn `1.3–1.4` |
| 4 | Cao Thanh Tùng | `FE` | `1.3.1, 1.4.3`, 50% `1.6.1` | `90.0` | `46.33` | **`51.48%`** | Dư tải (`< 60%`) | Tập trung vào giai đoạn `1.3–1.4` |
| 5 | Trịnh Thị Thanh Thư | `QA` | `1.5.1, 1.5.2, 1.5.3` | `72.0` | `35.67` | **`49.54%`** | Dư tải (`< 60%`) | Toàn bộ tải dồn vào 2 tuần giai đoạn `1.5` |
| 6 | Nguyễn Văn Đa | `CR` | `1.1.2, 1.1.3, 1.6.2`, 50% `1.6.3` | `72.0` | `44.83` | **`62.26%`** | Tối ưu (`60–85%`) | Tập trung vào đầu dự án (`1.1`) và cuối dự án (`1.6`) |
| | **Tổng / Chênh lệch** | | **18 gói WBS** | **`522.0`** | **`247.67`** | **Max–Min: `68.21%`** | **Chưa đạt (`> 20%`)** | Chênh lệch lớn do `PM` chưa có giờ định lượng và tải dồn cục bộ |

> *(Lưu ý làm tròn: Tổng 18 giá trị `E` đã làm tròn 2 chữ số thập phân ở bảng `02_` là `247.64` giờ; giá trị tổng trước làm tròn trong `02_` là `247.67` giờ.)*

### 2.2. Đối chiếu `Utilization (%)` cục bộ theo từng Giai đoạn (`1.1` – `1.6`)

Khi đối chiếu **Demand theo từng giai đoạn** (`02_`) với **Capacity tuyến tính 1–2–2–4–2–1 tuần** (`01_` mục 4.3), xuất hiện **8 điểm quá tải cục bộ (`> 100%`)** nghiêm trọng dù tổng cả dự án ở mức an toàn:

| Giai đoạn (Khung tuần `01_`) | Vũ Hương Lan (`PM`) | Phạm Trường An (`BA`) | Nguyễn Hữu Quyết (`BE`) | Cao Thanh Tùng (`FE`) | Trịnh Thị Thanh Thư (`QA`) | Nguyễn Văn Đa (`CR`) | Kết luận điểm nghẽn |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1** Khởi tạo & QLDA *(1 tuần)* | `0 / 7.5` (`0.00%`) | `8.33 / 7.5` (**`111.07%`**) | `0 / 9.0` (`0.00%`) | `0 / 7.5` (`0.00%`) | `0 / 6.0` (`0.00%`) | `24.33 / 6.0` (**`405.50%`**) | **Quá tải nặng** do gộp `1.1.3` (14h giám sát cả kỳ) vào tuần 1 |
| **1.2** Khảo sát & Phân tích *(2 tuần)* | `0 / 15.0` (`0.00%`) | `34.66 / 15.0` (**`231.07%`**) | `0 / 18.0` (`0.00%`) | `0 / 15.0` (`0.00%`) | `0 / 12.0` (`0.00%`) | `0 / 12.0` (`0.00%`) | **Quá tải nặng** ở `BA` (gánh cả `1.2.1–1.2.3`) |
| **1.3** Thiết kế & Mô hình AI *(2 tuần)* | `0 / 15.0` (`0.00%`) | `0 / 15.0` (`0.00%`) | `25.33 / 18.0` (**`140.72%`**) | `16.33 / 15.0` (**`108.87%`**) | `0 / 12.0` (`0.00%`) | `0 / 12.0` (`0.00%`) | **Quá tải** ở cả `BE` (`1.3.2–1.3.3`) và `FE` (`1.3.1`) |
| **1.4** Phát triển & Tích hợp AI *(4 tuần)* | `0 / 30.0` (`0.00%`) | `0 / 30.0` (`0.00%`) | `43.33 / 36.0` (**`120.36%`**) | `25.00 / 30.0` (`83.33%`) | `0 / 24.0` (`0.00%`) | `0 / 24.0` (`0.00%`) | **Quá tải** ở `BE` (`1.4.1` + `1.4.2` = `43.33h`) |
| **1.5** Kiểm thử & UAT *(2 tuần)* | `0 / 15.0` (`0.00%`) | `0 / 15.0` (`0.00%`) | `0 / 18.0` (`0.00%`) | `0 / 15.0` (`0.00%`) | `35.67 / 12.0` (**`297.25%`**) | `0 / 12.0` (`0.00%`) | **Quá tải nặng** ở `QA` (dồn toàn bộ `1.5.1–1.5.3` vào 2 tuần) |
| **1.6** Demo & Báo cáo NCKH *(1 tuần)* | `0 / 7.5` (`0.00%`) | `4.17 / 7.5` (`55.60%`) | `5.00 / 9.0` (`55.56%`) | `5.00 / 7.5` (`66.67%`) | `0 / 6.0` (`0.00%`) | `20.50 / 6.0` (**`341.67%`**) | **Quá tải nặng** ở `CR` (dồn báo cáo `1.6.2` 16.33h vào 1 tuần cuối) |

---

## 3. Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

### 3.1. Phân tích Skill Gap (Đối chiếu `Skill Matrix` ở `01_` với độ bất định $\sigma$ ở `02_`)

| Mã WBS | Gói công việc có rủi ro kỹ năng | Người phụ trách (`R`) | Kỹ năng cốt lõi (`01_`) | Điểm hiện tại *(1–5)* | Mức yêu cầu *(1–5)* | Độ lệch (`Gap`) | $\sigma$ (`02_`) | Biện pháp khắc phục cụ thể |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **1.3.3** | Thiết kế luồng gợi ý & thuật toán/prompt AI | Nguyễn Hữu Quyết | Tích hợp LLM API & Prompt Engineering | `3` | `4` | **`-1`** | `2.33` *(Cao)* | Dành quỹ giờ nghiên cứu template prompt & JSON Schema trước tuần 7; `PM` & `BA` cùng review logic ràng buộc lịch |
| **1.4.2** | Xây dựng mô-đun AI tạo & tái lập lịch | Nguyễn Hữu Quyết | Tích hợp LLM API & Prompt Engineering | `3` | `4` | **`-1`** | `3.00` *(Cao)* | Tách lớp parser JSON & rule-based fallback; ghép cặp với `QA` (`Thư`) test sớm ngay từ khi có endpoint đầu tiên |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu | Nguyễn Hữu Quyết | Thiết kế CSDL & Backend API | `4` | `4` | `0` | `2.33` *(Cao)* | Đạt chuẩn kỹ năng; rủi ro chủ yếu do khối lượng lớn (`22.33h`) → chia bớt phần viết Swagger/seed data với `FE` & `PM` |
| **1.4.3** | Xây dựng Frontend Web/App & tích hợp API | Cao Thanh Tùng | Phát triển Frontend Web & tích hợp API | `4` | `4` | `0` | `3.00` *(Cao)* | Đạt chuẩn kỹ năng; dùng thư viện UI chuẩn (Tailwind/Calendar component) để giảm độ bất định `P - O = 18h` |
| **1.5.2** | Kiểm thử chức năng, tích hợp API & chất lượng AI | Trịnh Thị Thanh Thư | Lập Test Plan, viết Test Case & UAT *(và hiểu LLM)* | `4` *(QA)* / `1` *(LLM)* | `3–4` | **`-2` *(về AI)*** | `2.00` *(TB)* | Bổ sung tài liệu checklist tiêu chí chấm đầu ra AI (0% trùng TKB cố định, đúng deadline) cùng `BE` & `FE` trước khi chạy test |

### 3.2. Phân tích Điểm nghẽn đơn điểm (Single Point of Failure – SPOF)

| Mã WBS trọng yếu | Nhân sự SPOF | Lý do là SPOF (theo `Skill Matrix` ở `01_`) | Hậu quả nếu nhân sự bận/thi/ốm | Người dự phòng (`Backup`) & Cơ chế giảm thiểu |
| :--- | :--- | :--- | :--- | :--- |
| **1.3.3, 1.4.2** *(Prompt & AI Service)* | Nguyễn Hữu Quyết (`BE`) | Duy nhất đạt mức `3` ở kỹ năng *LLM API & Prompt Engineering*; 5 thành viên còn lại ở mức `1–2` | Đình trệ tính năng lõi AI của đề tài NCKH | **Ghép cặp (`Pair Work`)** với **Phạm Trường An (`BA`)** (ở `1.3.3`) và **Trịnh Thị Thanh Thư (`QA`)** + **Vũ Hương Lan (`PM`)** (ở `1.4.2`); lưu toàn bộ prompt & schema trên repo |
| **1.3.2, 1.4.1** *(CSDL & Backend API)* | Nguyễn Hữu Quyết (`BE`) | Thành viên duy nhất đạt mức `4` ở *Thiết kế CSDL & Backend API* | Chặn toàn bộ tiến độ tích hợp Frontend (`1.4.3`) và Kiểm thử (`1.5.2`) | Chỉ định **Phạm Trường An** (`3/5` về ERD/CSDL) làm `Backup` phần CSDL `1.3.2`, và **Cao Thanh Tùng** hỗ trợ viết/test API phụ ở `1.4.1` |
| **1.3.1, 1.4.3** *(UI/UX & Frontend)* | Cao Thanh Tùng (`FE`) | Duy nhất đạt mức `4` ở *UI/UX* và *Frontend Web* | Chậm giao diện mẫu cho giai đoạn UAT (`1.5.3`) | **Nguyễn Hữu Quyết** (`3/5` Frontend) làm `Backup`; **Phạm Trường An** (`3/5` UI/UX) tham gia wireframe `1.3.1` |
| **1.5.1–1.5.3** *(Kiểm thử & UAT)* | Trịnh Thị Thanh Thư (`QA`) | Phụ trách chính toàn bộ chuỗi kiểm thử giai đoạn `1.5` | Bỏ sót lỗi trước khi đóng gói Demo & bảo vệ NCKH | **Phạm Trường An** (`3/5` Test/UAT) & **Nguyễn Văn Đa** (`3/5` Test/UAT) tham gia chia tải viết test case và điều phối mẫu khảo sát UAT |

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu & Ngân Sách

Đối chiếu đồng bộ từ mục `5` của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md), mục `5–6` của [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) và toàn bộ [05_du_toan_chi_phi_va_ha_tang.md](./05_du_toan_chi_phi_va_ha_tang.md):

1. **Tính khả thi về Hạ tầng & Thiết bị:** **Đạt (Khả thi cao).**
   - Ứng dụng không tự huấn luyện (train/fine-tune) mô hình AI trên máy mà gọi **LLM API trên Cloud** (`Gemini API`), do đó cấu hình laptop hiện có của 6 thành viên (`Core i5/Ryzen 5+`, RAM `8–16 GB`) hoàn toàn đáp ứng việc phát triển Web App, chạy Docker/PostgreSQL cục bộ và kiểm thử.
   - Hạ tầng triển khai thử nghiệm (Vercel + Render/Railway + Supabase/Neon) đều có gói `Free Tier`. Nếu gặp giới hạn `cold start` hoặc hết giờ miễn phí, nhóm dùng phương án dự phòng chạy trực tiếp trên `localhost` (qua Docker/tunnel) hoặc tận dụng tín dụng **GitHub Student Developer Pack**.
2. **Tính khả thi về Dữ liệu NCKH:** **Đạt (Khả thi & hợp pháp).**
   - Dữ liệu khảo sát (`50–100` phiếu qua Google Forms) và dữ liệu đánh giá UAT (`10–50` sinh viên mẫu) được thu thập tự nguyện trong phạm vi lớp/khoa, có ẩn danh trước khi đưa vào báo cáo.
   - Dữ liệu môn học, thời khóa biểu và deadline phục vụ kiểm thử thuật toán là dữ liệu giả lập chuẩn theo chương trình đào tạo `66HTTT1` hoặc do người dùng tự nhập; không truy cập trái phép hệ thống SIS/LMS của trường (đảm bảo đúng ranh giới *Out-of-Scope*).
3. **Tính khả thi về Ngân sách & Chi phí API:** **Đạt (Trong khả năng chi trả sinh viên).**
   - Ước lượng lưu lượng ~`2–5 triệu tokens` trong suốt phát triển và UAT có thể xử lý phần lớn bằng **Gemini API Free Tier** (`0 VNĐ`), kết hợp thuật toán xếp lịch **Rule-based / Heuristic fallback** để hệ thống vẫn lập lịch hợp lệ khi hết quota hoặc mất mạng.
   - **Trạng thái kiểm tra đồng bộ tài liệu (`01_`, `02_`, `05_`):** Đã thống nhất đồng bộ 100% quy mô **6 thành viên / 6 máy**, khung đơn giá nhân công quy đổi (`65.000 – 90.000 VNĐ/giờ` cho cả 6 vai trò gồm `PM`), chi phí trực tiếp cơ sở **`700.000 VNĐ`** (`805.000 VNĐ` sau `15%` dự phòng ≈ `134.167 VNĐ/thành viên`) và tổng dự toán quy đổi **`22.492.563 VNĐ`**.

---

## 5. Kế Hoạch Cân Bằng Tải & Đồng Bộ GitHub Projects

### 5.1. Kỹ thuật cân bằng nguồn lực áp dụng

Để giải quyết triệt để **8 điểm quá tải cục bộ (`108.87% – 405.50%`)** và giảm độ lệch tải toàn dự án từ **`68.21%` xuống `<= 20%`** mà vẫn **giữ nguyên 100% tổng khối lượng `E = 247.67` giờ công** từ `02_`, nhóm áp dụng đồng thời 2 kỹ thuật:

1. **Resource Leveling (Giãn lịch & chạy gối đầu theo trục `16` tuần dương lịch `2026-12-07` → `2027-03-28` khớp `02-github-projects`):**
   - Trong `16` tuần dương lịch (tương ứng `12` tuần làm việc hiệu dụng thực tế sau khi trừ thời gian nghỉ Tết/thi giữa kỳ), không dồn `1.1.3` (`14.00h`) vào tuần đầu và không dồn `1.6.2` (`16.33h`) vào tuần cuối.
   - Chạy gối đầu hợp lý: `1.1.3` rải đều suốt `16` tuần (`W01–W16`), `1.2` giãn thành `6` tuần (`W02–W07`), `1.3` giãn thành `4` tuần (`W06–W09`), `1.4` giãn thành `6` tuần (`W09–W14`), `1.5` bắt đầu viết Test Plan/Test Case sớm từ `W08` (`9` tuần `W08–W16`), và `1.6.2` viết báo cáo cuốn chiếu từ `W08` (`9` tuần `W08–W16`).
2. **Resource Smoothing & Pair Work (Phân bổ giờ hỗ trợ đúng theo `Assignees` trên GitHub Projects):**
   - Kích hoạt giờ thực hiện trực tiếp của **Vũ Hương Lan (`PM`)** ở công tác điều phối, review đặc tả/prompt, viết tài liệu & hỗ trợ đóng gói báo cáo (tổng `37.99h`, giải quyết tình trạng `0%` ở bảng `02_`).
   - Chia sẻ giờ thực hiện giữa người giữ `R` chính và thành viên hỗ trợ (`C` / đồng `Assignee` đã khai báo ở `02-github-projects`), giảm tải trực tiếp cho **Quyết (`BE`)** ở giai đoạn `1.3–1.4`, **An (`BA`)** ở `1.2`, **Thư (`QA`)** ở `1.5` và **Đa (`CR`)** ở `1.1` & `1.6`.

### 5.2. Bảng phân bổ giờ công chi tiết sau cân bằng tải (Tổng `247.64` / `247.67` giờ)

| Mã WBS | Lịch thực hiện sau Leveling | Thời lượng *(tuần)* | Tổng `E` *(giờ)* | Lan (`PM`) | An (`BA`) | Quyết (`BE`) | Tùng (`FE`) | Thư (`QA`) | Đa (`CR`) |
| :---: | :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.1.1** | `2026-12-07` → `2026-12-20` *(W01–W02)* | 2 | `8.33` | `2.33` | `6.00` | — | — | — | — |
| **1.1.2** | `2026-12-07` → `2026-12-20` *(W01–W02)* | 2 | `10.33` | `3.00` | — | — | — | — | `7.33` |
| **1.1.3** | `2026-12-07` → `2027-03-28` *(W01–W16)* | 16 | `14.00` | `8.00` | — | — | — | — | `6.00` |
| **1.2.1** | `2026-12-14` → `2026-12-27` *(W02–W03)* | 2 | `12.00` | — | `7.50` | — | — | `2.50` | `2.00` |
| **1.2.2** | `2026-12-28` → `2027-01-10` *(W04–W05)* | 2 | `8.33` | `2.33` | `6.00` | — | — | — | — |
| **1.2.3** | `2027-01-04` → `2027-01-24` *(W05–W07)* | 3 | `14.33` | — | `10.33` | — | — | — | `4.00` |
| **1.3.1** | `2027-01-11` → `2027-02-07` *(W06–W09)* | 4 | `16.33` | — | `4.33` | — | `12.00` | — | — |
| **1.3.2** | `2027-01-11` → `2027-01-31` *(W06–W08)* | 3 | `10.33` | — | `3.00` | `7.33` | — | — | — |
| **1.3.3** | `2027-01-18` → `2027-02-07` *(W07–W09)* | 3 | `15.00` | `3.00` | `3.00` | `9.00` | — | — | — |
| **1.4.1** | `2027-02-01` → `2027-02-28` *(W09–W12)* | 4 | `22.33` | `4.00` | — | `14.33` | `4.00` | — | — |
| **1.4.2** | `2027-02-08` → `2027-03-14` *(W10–W14)* | 5 | `21.00` | `4.00` | — | `13.00` | — | `4.00` | — |
| **1.4.3** | `2027-02-08` → `2027-03-14` *(W10–W14)* | 5 | `25.00` | `5.00` | — | — | `20.00` | — | — |
| **1.5.1** | `2027-01-25` → `2027-02-14` *(W08–W10)* | 3 | `8.33` | — | `2.33` | — | — | `6.00` | — |
| **1.5.2** | `2027-02-22` → `2027-03-14` *(W12–W14)* | 3 | `14.67` | — | — | `3.00` | `3.00` | `8.67` | — |
| **1.5.3** | `2027-03-15` → `2027-03-28` *(W15–W16)* | 2 | `12.67` | — | `1.50` | — | — | `9.67` | `1.50` |
| **1.6.1** | `2027-03-15` → `2027-03-28` *(W15–W16)* | 2 | `10.00` | — | — | `5.00` | `5.00` | — | — |
| **1.6.2** | `2027-01-25` → `2027-03-28` *(W08–W16)* | 9 | `16.33` | `6.33` | — | — | — | — | `10.00` |
| **1.6.3** | `2027-03-15` → `2027-03-28` *(W15–W16)* | 2 | `8.33` | — | `4.17` | — | — | — | `4.16` |
| **Tổng** | **16 tuần dương lịch (12 tuần hiệu dụng)** | | **`247.64`** | **`37.99`** | **`48.16`** | **`51.66`** | **`44.00`** | **`30.84`** | **`34.99`** |

### 5.3. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên | Vai trò | Available Hours *(12 tuần hiệu dụng)* | Demand Trước → Sau *(giờ)* | `Utilization (%)` **Trước điều chỉnh** | `Utilization (%)` **Sau điều chỉnh** | Đỉnh tải tuần **Trước → Sau** | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Vũ Hương Lan | `PM` | `90.0` | `0.00` → **`37.99`** | `0.00%` | **`42.21%`** | `0.0%` → **`53.4%`** | Cân bằng, không quá tải |
| Phạm Trường An | `BA` | `90.0` | `47.17` → **`48.16`** | `52.41%` | **`53.51%`** | `231.1%` → **`90.0%`** *(W02)* | Hết quá tải cục bộ |
| Nguyễn Hữu Quyết | `BE` | `108.0` | `73.67` → **`51.66`** | `68.21%` | **`47.83%`** | `140.7%` → **`79.8%`** *(W12)* | Hết quá tải ở `1.3–1.4` |
| Cao Thanh Tùng | `FE` | `90.0` | `46.33` → **`44.00`** | `51.48%` | **`48.89%`** | `108.9%` → **`80.0%`** *(W12)* | Hết quá tải ở `1.3` |
| Trịnh Thị Thanh Thư | `QA` | `72.0` | `35.67` → **`30.84`** | `49.54%` | **`42.83%`** | `297.3%` → **`80.6%`** *(W15–W16)* | Hết quá tải ở `1.5` |
| Nguyễn Văn Đa | `CR` | `72.0` | `44.83` → **`34.99`** | `62.26%` | **`48.60%`** | `405.5%` → **`84.0%`** *(W02)* | Hết quá tải ở `1.1` & `1.6` |
| **Chênh lệch Max – Min** | | **`522.0`** | **`247.67` → `247.64`** | **`68.21%`** | **`11.30%`** *(đạt `<= 20%`)* | **Đỉnh tuần tối đa: `90.0%`** | **0 thành viên `> 100%`** |

> **Giải thích tổng mức sử dụng (`42.21% – 53.51%`):** Tỷ lệ sử dụng trung bình toàn dự án là `47.44%` (nếu cộng thêm `37.15` giờ quỹ dự phòng 15% là `284.82 / 522.0 = 54.56%`). Mức này phản ánh quỹ thời gian tổng thể hoàn toàn đủ đệm an toàn cho rủi ro kỹ thuật (`1.3.3, 1.4.1–1.4.3` có $\sigma$ cao) và lịch thi học kỳ; đồng thời toàn bộ **8 điểm quá tải cục bộ theo tuần/giai đoạn** đã được triệt tiêu xuống ngưỡng `<= 90%` ở mọi tuần.

### 5.4. Bảng đồng bộ `Estimate` & `Start/Target Date` lên GitHub Projects (Task 02)

Trong `02-github-projects/01_ke_hoach_va_cau_hinh_github_projects.md`, toàn bộ 18 Issues (`#1`–`#18`) và 6 Milestones (`M1.1`–`M1.6`) đã được khởi tạo trên kho `LanLann2503/nhom05-66httt1` với đầy đủ `Assignees` thực tế (`LanLann2503`, `Anpham66HTTT1`, `QuyetNguyenHuu`, `tung23062006-debug`, `TrinhThiThanhThu1508`, `vanda66httt1`) và cặp `Start Date` – `Target Date` sau cân bằng tải (`2026-12-07` → `2027-03-28`). Dưới đây là bảng đối chiếu giá trị `Estimate (h)` chuẩn PERT (`247.67h`) cần kiểm tra khớp 100% trên giao diện GitHub Project Board (ProjectV2):

| Issue | Mã WBS | Assignees trên GitHub | Estimate sơ bộ (`Task 02`) | **Estimate PERT `E` mới (`Task 03`)** | `Start Date` | `Target Date` | Trạng thái đồng bộ |
| :-: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **#1** | `1.1.1` | `Anpham66HTTT1`, `LanLann2503` | `14` | **`8.33`** | `2026-12-07` | `2026-12-20` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#2** | `1.1.2` | `vanda66httt1`, `LanLann2503` | `16` | **`10.33`** | `2026-12-07` | `2026-12-20` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#3** | `1.1.3` | `LanLann2503`, `vanda66httt1` | `36` | **`14.00`** | `2026-12-07` | `2027-03-28` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#4** | `1.2.1` | `Anpham66HTTT1`, `vanda66httt1` *(hỗ trợ: `TrinhThiThanhThu1508`)* | `20` | **`12.00`** | `2026-12-14` | `2026-12-27` | Đã khớp Issue/Dates; xác nhận `Estimate` trên Board |
| **#5** | `1.2.2` | `Anpham66HTTT1`, `LanLann2503` | `16` | **`8.33`** | `2026-12-28` | `2027-01-10` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#6** | `1.2.3` | `Anpham66HTTT1`, `vanda66httt1` | `24` | **`14.33`** | `2027-01-04` | `2027-01-24` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#7** | `1.3.1` | `tung23062006-debug`, `Anpham66HTTT1` | `28` | **`16.33`** | `2027-01-11` | `2027-02-07` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#8** | `1.3.2` | `QuyetNguyenHuu`, `Anpham66HTTT1` | `20` | **`10.33`** | `2027-01-11` | `2027-01-31` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#9** | `1.3.3` | `QuyetNguyenHuu`, `LanLann2503`, `Anpham66HTTT1` | `28` | **`15.00`** | `2027-01-18` | `2027-02-07` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#10** | `1.4.1` | `QuyetNguyenHuu`, `LanLann2503`, `tung23062006-debug` | `43` | **`22.33`** | `2027-02-01` | `2027-02-28` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#11** | `1.4.2` | `QuyetNguyenHuu`, `LanLann2503`, `TrinhThiThanhThu1508` | `46` | **`21.00`** | `2027-02-08` | `2027-03-14` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#12** | `1.4.3` | `tung23062006-debug`, `LanLann2503` | `44` | **`25.00`** | `2027-02-08` | `2027-03-14` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#13** | `1.5.1` | `TrinhThiThanhThu1508`, `Anpham66HTTT1` | `19` | **`8.33`** | `2027-01-25` | `2027-02-14` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#14** | `1.5.2` | `TrinhThiThanhThu1508`, `QuyetNguyenHuu`, `tung23062006-debug` | `32` | **`14.67`** | `2027-02-22` | `2027-03-14` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#15** | `1.5.3` | `TrinhThiThanhThu1508`, `Anpham66HTTT1`, `vanda66httt1` | `30` | **`12.67`** | `2027-03-15` | `2027-03-28` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#16** | `1.6.1` | `tung23062006-debug`, `QuyetNguyenHuu` | `20` | **`10.00`** | `2027-03-15` | `2027-03-28` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#17** | `1.6.2` | `vanda66httt1`, `LanLann2503` | `38` | **`16.33`** | `2027-01-25` | `2027-03-28` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
| **#18** | `1.6.3` | `vanda66httt1`, `Anpham66HTTT1` | `18` | **`8.33`** | `2027-03-15` | `2027-03-28` | Đã khớp Issue/Assignees/Dates; xác nhận `Estimate` trên Board |
