# 03. Biểu Đồ Gantt, Tối Ưu Tiến Độ Và Schedule Baseline

## 1. Thông Tin Chung & Tham Chiếu Đầu Vào

- **Tên đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Ngày bắt đầu dự án (Ngày 0):** `2026-12-07`
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-03-28` *(Tổng khung thời gian dương lịch: **`112` ngày** / `16` tuần dương lịch, gồm `12` tuần làm việc hiệu dụng + `4` tuần trừ lịch thi học kỳ & nghỉ Tết Nguyên Đán)*
- **GitHub Project (Public):** `https://github.com/users/LanLann2503/projects/11`
- **Tài liệu đầu vào tham chiếu:**
  - Quy đổi Duration & Quan hệ PDM: [01_quan_he_phu_thuoc_va_thoi_luong.md](./01_quan_he_phu_thuoc_va_thoi_luong.md)
  - Mạng công việc CPM & Phân tích PERT–CPM: [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md)
  - Kế hoạch & cấu hình GitHub Projects (`18` Issues, `6` Milestones): [01_ke_hoach_va_cau_hinh_github_projects.md](../02-github-projects/01_ke_hoach_va_cau_hinh_github_projects.md)
  - Bảng ước lượng PERT 3 điểm (`E`, $\sigma$): [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)
  - Đánh giá năng lực (`Capacity`) & cân bằng tải (`Utilization %`): [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)

---

## 2. Bước 6 — Giả Lập Trễ 7 Ngày Và Nén Tiến Độ (Schedule Compression)

### 2.1. Kịch bản giả lập bắt buộc

Theo kết quả CPM ở [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md), Đường găng (`CP1`, `TF = 0`) gồm **`11` gói**: `1.1.1 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.4.1 → 1.4.3 → 1.5.2 → 1.5.3 → 1.6.1 → 1.6.3` với tổng thời lượng hiệu dụng $D_{CP} = \mathbf{64\text{ ngày}}$ và $\sigma_{CP} = \mathbf{2.44\text{ ngày}}$ ($\sum \sigma_{D,i}^2 = 5.95\text{ ngày}^2$).

Gói kỹ thuật nằm trên Đường găng có độ lệch chuẩn lớn nhất là **`1.4.3` (`#12`)** với $\sigma_E = 3.00\text{ giờ}$ ($\sigma_D = 1.40\text{ ngày}$, `O = 18h`, `M = 24h`, `P = 36h`).

| Thông tin kịch bản giả lập | Nội dung chi tiết của nhóm |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày (Mã WBS & Tên)** | **`1.4.3` (`#12`) — Xây dựng Frontend Web/App và tích hợp giao diện với API** |
| **Nguyên nhân trễ giả định (gắn với rủi ro thực tế đề tài)** | 1. Lệch cấu trúc JSON response giữa Backend/AI (`1.4.1`, `1.4.2`) và Frontend (`1.4.3`) khi hiển thị lịch học tuần/ngày và biểu đồ tiến độ.<br>2. Lỗi tương tác kéo-thả lịch (Calendar/Kanban view) và xử lý trạng thái chờ (`loading/retry`) khi gọi LLM API mất thời gian lâu, khiến `1.4.3` kéo dài thêm `7` ngày. |
| **Tác động nếu không xử lý ($D_{CP\text{ mới}}$ và $P(X \le T)$ mới)** | - Tổng thời lượng Đường găng hiệu dụng $D_{CP}$ tăng từ **`64` ngày** lên **`71` ngày**.<br>- Chỉ số chuẩn hóa trên toàn khung `112` ngày dương lịch giảm từ $Z = +19.67$ xuống:<br>$$Z_{\text{mới}} = \frac{112 - 71}{2.44} = +16.80 \quad (P(X \le T) > 99.99\%)$$<br>- **Tuy nhiên**, trên lịch thực tế GitHub Projects, việc trễ `7` ngày làm `1.4.3` vượt mốc Milestone `M1.4` (`2027-03-14` → `2027-03-21`), kéo lùi toàn bộ chuỗi găng phía sau (`1.5.2 → 1.5.3 → 1.6.1 → 1.6.3`) mất quỹ đệm tuần thi/bảo vệ và có nguy cơ trễ hạn `2027-03-28`. Vì vậy nhóm thực hiện nén tiến độ để giữ nguyên mốc `M1.4` và `M1.5/M1.6`. |

---

### 2.2. Thiết kế và so sánh phương án nén tiến độ (Fast Tracking vs. Crashing)

| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (Rework / CP mới) | Chọn? |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking** *(Song song hóa)* | `1.4.3` (`#12`), `1.5.2` (`#14`), `1.5.3` (`#15`) | Chốt sớm **API Contract (Swagger) & Mock JSON** từ `1.4.1` để `QA` (`Trịnh Thị Thanh Thư`) bắt đầu kiểm thử UI & các luồng đã xong của `1.4.3` song song ngay từ giữa `W12` (không chờ xong 100% Frontend mới chạy `1.5.2`); đồng thời chuẩn bị sẵn form & nhóm sinh viên mẫu UAT (`1.5.3`) chạy gối đầu ngay cuối `W14`. | **`4` ngày** | Không tăng giờ công trực tiếp (`0 VNĐ`); `Utilization` các thành viên giữ nguyên (`42.21% – 53.51%`). | Trung bình — có thể phải re-test một số màn hình nếu UI/API thay đổi nhẹ ở bản cuối. | ☐ |
| **Crashing** *(Thêm nguồn lực)* | `1.4.3` (`#12`), `1.6.1` (`#16`) | Điều chuyển thành viên đang dư tải (`Utilization < 60%` từ Task 03) hỗ trợ trực tiếp gói găng:<br>• Huy động **Nguyễn Hữu Quyết (`BE`, `47.83%`, kỹ năng FE `3/5`)** và **Phạm Trường An (`BA`, `53.51%`, kỹ năng UI/UX `3/5`)** hỗ trợ `Cao Thanh Tùng` ghép API & hoàn thiện component phụ ở `1.4.3` (`+4.00h` Quyết, `+3.00h` An).<br>• Huy động **Vũ Hương Lan (`PM`, `42.21%`)** hỗ trợ đóng gói kịch bản Demo & tài liệu `1.6.1` (`+3.00h`). | **`3` ngày** | `BE`: `47.83% → 51.54%`; `BA`: `53.51% → 56.84%`; `PM`: `42.21% → 45.54%` *(đều `< 60%`, đỉnh tuần `<= 95%`)*. Chi phí quy đổi tăng `+810.000 VNĐ` (lấy từ Quỹ dự phòng `2.933.813 VNĐ`); chi phí trực tiếp `0 VNĐ`. | Thấp–Trung bình — phát sinh thêm công tác review PR khi nhiều người cùng commit vào `src/frontend/`. | ☐ |
| **Kết hợp (Fast Tracking + Crashing)** | `1.4.3` (`#12`), `1.5.2` (`#14`), `1.6.1` (`#16`) | Chạy song song kiểm thử UI/API (`1.5.2`) ngay giữa `1.4.3` (`-4 ngày`) **kết hợp** bổ sung `BE` & `BA` hỗ trợ ghép API/UI ở `1.4.3` và `PM` hỗ trợ đóng gói Demo `1.6.1` (`-3 ngày`). | **`7` ngày** | Cân bằng tải tối ưu (`42.83% – 56.84%`), **0 thành viên vượt 100%**; bù đắp trọn vẹn `7` ngày trễ để đưa $D_{CP}$ về lại **`64` ngày** hiệu dụng, giữ đúng mốc `M1.4` (`2027-03-14`) và `2027-03-28`. | Kiểm soát tốt bằng cách khóa API Contract trước `W11` và bắt buộc `PM` review PR hàng tuần. | ☒ |

---

### 2.3. Kiểm tra ràng buộc sau nén tiến độ

- [x] **Tác động đúng Đường găng:** Toàn bộ hành động nén (`Fast Tracking` + `Crashing`) đều tác động trực tiếp vào các gói trên Đường găng `CP1` (`TF = 0`: `1.4.3`, `1.5.2`, `1.6.1`), không nén các gói có dự trữ (`TF > 0`) như `1.3.3` (`TF = 9`), `1.4.2` (`TF = 6`) hay `1.5.1` (`TF = 18`).
- [x] **Kiểm tra ngược Capacity / Utilization (Task 03):** Sau khi bổ sung `+4.00h` cho `BE`, `+3.00h` cho `BA` và `+3.00h` cho `PM`, tỷ lệ sử dụng toàn dự án của cả `6` thành viên dao động từ **`42.83%` đến `56.84%`** (đỉnh tuần tối đa `<= 95%`), **không có thành viên nào vượt ngưỡng `100%`**.
- [x] **Kiểm tra lại Đường găng mới (CPM Re-check):** Sau khi rút `7` ngày để khôi phục $D_{CP} = 64$ ngày hiệu dụng (giữ nguyên mốc `M1.4` `2027-03-14` và kết thúc `2027-03-28`), các nhánh cận găng (`1.3.2` với `TF = 3`, `1.6.2` với `TF = 5`, `1.4.2` với `TF = 6`) vẫn hoàn thành đúng hạn, **không phát sinh Đường găng mới vượt hạn chót `112` ngày**.

---

## 3. Bước 7 — Biểu Đồ Gantt (Mermaid) Và Schedule Baseline

### 3.1. Biểu đồ Mermaid Gantt khớp 100% `ES` và Thời lượng `D` từ bảng CPM (`02_`)

> **Quy ước đối chiếu 100% bảng CPM (`02_mang_cong_viec_va_duong_gang_cpm.md`):**
> - Mốc khởi đầu **Ngày 0 = `2026-12-07`**, ngày bắt đầu từng gói = `2026-12-07 + ES`, thời lượng thanh Gantt = đúng giá trị `D` (ngày hiệu dụng) trong bảng CPM (tổng Đường găng `D_CP = 64 ngày`, `0`–`64`).
> - Các gói có từ khóa `:crit` là toàn bộ **11 gói trên Đường găng (`TF = 0`)**: `1.1.1, 1.2.1, 1.2.2, 1.2.3, 1.3.1, 1.4.1, 1.4.3, 1.5.2, 1.5.3, 1.6.1, 1.6.3`.

```mermaid
gantt
    title Schedule Baseline theo CPM (Ngay 0 = 2026-12-07 | D_CP = 64 ngay hieu dung)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1.1 - Khoi tao va QLDA
    1.1.1 Lap Project Charter & Scope (ES0, 4d)       :crit, c111, 2026-12-07, 4d
    1.1.2 Lap ke hoach WBS Gantt & Chi phi (ES4, 6d)  :c112, 2026-12-11, 6d
    1.1.3 Giam sat tien do, hop & rui ro (ES6, 8d)    :c113, 2026-12-13, 8d

    section M1.2 - Khao sat va Phan tich
    1.2.1 Khao sat nhu cau & Tong quan (ES4, 5d)      :crit, c121, 2026-12-11, 5d
    1.2.2 Phan tich yeu cau chuc nang (ES9, 4d)       :crit, c122, 2026-12-16, 4d
    1.2.3 Xay dung tai lieu SRS (ES13, 8d)            :crit, c123, 2026-12-20, 8d

    section M1.3 - Thiet ke he thong va AI
    1.3.1 Thiet ke kien truc & UI/UX (ES21, 8d)       :crit, c131, 2026-12-28, 8d
    1.3.2 Thiet ke CSDL ERD/SQL (ES21, 5d)            :c132, 2026-12-28, 5d
    1.3.3 Thiet ke luong & Prompt AI (ES23, 5d)       :c133, 2026-12-30, 5d

    section M1.4 - Phat trien va Tich hop AI
    1.4.1 Xay dung Backend API & DL (ES29, 7d)        :crit, c141, 2027-01-05, 7d
    1.4.2 Xay dung mo-dun AI lap lich (ES31, 7d)      :c142, 2027-01-07, 7d
    1.4.3 Xay dung Frontend & Tich hop (ES32, 12d)    :crit, c143, 2027-01-08, 12d

    section M1.5 - Kiem thu va UAT
    1.5.1 Lap Test Plan & Test Case (ES21, 5d)        :c151, 2026-12-28, 5d
    1.5.2 Kiem thu API & Chat luong AI (ES44, 5d)     :crit, c152, 2027-01-20, 5d
    1.5.3 Danh gia UAT & Sua loi (ES49, 5d)           :crit, c153, 2027-01-25, 5d

    section M1.6 - Demo va Bao cao NCKH
    1.6.1 Dong goi moi truong & Demo (ES54, 5d)       :crit, c161, 2027-01-30, 5d
    1.6.2 Viet bao cao NCKH & HDSD (ES45, 9d)         :c162, 2027-01-21, 9d
    1.6.3 Chuan bi Slide & Nghiem thu (ES59, 5d)      :crit, c163, 2027-02-04, 5d
```

### 3.2. Biểu đồ Mermaid Gantt quy đổi theo lịch dương lịch thực tế (đồng bộ GitHub Roadmap `112` ngày)

> **Quy ước:** Các gói có nhãn `:crit` khớp 100% với **11 gói thuộc Đường găng (`CP1`, `TF = 0`)** trong [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md): `1.1.1, 1.2.1, 1.2.2, 1.2.3, 1.3.1, 1.4.1, 1.4.3, 1.5.2, 1.5.3, 1.6.1, 1.6.3`. Khung ngày dương lịch (`Start Date` → `Target Date`) đã tính cả thời gian giãn lịch cho `4` tuần thi/nghỉ Tết để khớp 100% với **GitHub Projects Roadmap**.

```mermaid
gantt
    title Schedule Baseline - Du an NCKH (nhom05-66httt1)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1.1 - Khoi tao va QLDA
    1.1.1 Lap Project Charter & Scope        :crit, w111, 2026-12-07, 14d
    1.1.2 Lap ke hoach WBS Gantt & Chi phi   :w112, 2026-12-07, 14d
    1.1.3 Giam sat tien do, hop & rui ro     :w113, 2026-12-07, 112d

    section M1.2 - Khao sat va Phan tich
    1.2.1 Khao sat nhu cau & Tong quan       :crit, w121, 2026-12-14, 14d
    1.2.2 Phan tich yeu cau chuc nang/phi CN :crit, w122, 2026-12-28, 14d
    1.2.3 Xay dung tai lieu dac ta SRS       :crit, w123, 2027-01-04, 21d

    section M1.3 - Thiet ke he thong va AI
    1.3.1 Thiet ke kien truc & UI/UX Figma   :crit, w131, 2027-01-11, 28d
    1.3.2 Thiet ke Co so du lieu (ERD/SQL)   :w132, 2027-01-11, 21d
    1.3.3 Thiet ke luong & Prompt AI         :w133, 2027-01-18, 21d

    section M1.4 - Phat trien va Tich hop AI
    1.4.1 Xay dung Backend API & Quan ly DL  :crit, w141, 2027-02-01, 28d
    1.4.2 Xay dung mo-dun AI lap/tai lap lich:w142, 2027-02-08, 35d
    1.4.3 Xay dung Frontend & Tich hop API   :crit, w143, 2027-02-08, 35d

    section M1.5 - Kiem thu va UAT
    1.5.1 Lap Test Plan & bo Test Case       :w151, 2027-01-25, 21d
    1.5.2 Kiem thu tich hop API & Chat luong AI :crit, w152, 2027-02-22, 21d
    1.5.3 Danh gia UAT & Sua loi he thong    :crit, w153, 2027-03-15, 14d

    section M1.6 - Demo va Bao cao NCKH
    1.6.1 Dong goi moi truong, Seed & Demo   :crit, w161, 2027-03-15, 14d
    1.6.2 Viet bao cao tong ket NCKH & HDSD  :w162, 2027-01-25, 63d
    1.6.3 Chuan bi Slide & Nghiem thu noi bo :crit, w163, 2027-03-15, 14d
```

---

### 3.3. Bảng Schedule Baseline chốt cuối cùng (100% WBS Cấp 3)

> **Ghi chú:** Cột `ES / EF` và `D hiệu dụng` khớp 100% bảng CPM (`02_`, tổng trên Đường găng = `64` ngày). Cột `Start Date` – `Target Date` là khung ngày dương lịch đồng bộ trên GitHub Projects (đã giãn qua `4` tuần thi/Tết, tổng `112` ngày).

| Mã WBS | Issue # | Milestone | Phụ trách (`R`) | `ES → EF` (CPM) | `D` hiệu dụng (`01_`/`02_`) | Start Date (GitHub) | Target Date (GitHub) | Khung lịch GitHub | Đường găng (`TF=0`)? |
| :---: | :-: | :---: | :--- | :---: | :-: | :---: | :---: | :-: | :---: |
| **1.1.1** | `#1` | `M1.1` | Phạm Trường An (`BA`) | `0 → 4` | `4` ngày | `2026-12-07` | `2026-12-20` | `14` ngày | **Có** |
| **1.1.2** | `#2` | `M1.1` | Nguyễn Văn Đa (`CR`) | `4 → 10` | `6` ngày | `2026-12-07` | `2026-12-20` | `14` ngày | Không |
| **1.1.3** | `#3` | `M1.1` | Vũ Hương Lan (`PM`) & Nguyễn Văn Đa (`CR`) | `6 → 14` | `8` ngày | `2026-12-07` | `2027-03-28` | `112` ngày | Không |
| **1.2.1** | `#4` | `M1.2` | Phạm Trường An (`BA`) | `4 → 9` | `5` ngày | `2026-12-14` | `2026-12-27` | `14` ngày | **Có** |
| **1.2.2** | `#5` | `M1.2` | Phạm Trường An (`BA`) | `9 → 13` | `4` ngày | `2026-12-28` | `2027-01-10` | `14` ngày | **Có** |
| **1.2.3** | `#6` | `M1.2` | Phạm Trường An (`BA`) | `13 → 21` | `8` ngày | `2027-01-04` | `2027-01-24` | `21` ngày | **Có** |
| **1.3.1** | `#7` | `M1.3` | Cao Thanh Tùng (`FE`) | `21 → 29` | `8` ngày | `2027-01-11` | `2027-02-07` | `28` ngày | **Có** |
| **1.3.2** | `#8` | `M1.3` | Nguyễn Hữu Quyết (`BE`) | `21 → 26` | `5` ngày | `2027-01-11` | `2027-01-31` | `21` ngày | Không |
| **1.3.3** | `#9` | `M1.3` | Nguyễn Hữu Quyết (`BE`) | `23 → 28` | `5` ngày | `2027-01-18` | `2027-02-07` | `21` ngày | Không |
| **1.4.1** | `#10` | `M1.4` | Nguyễn Hữu Quyết (`BE`) | `29 → 36` | `7` ngày | `2027-02-01` | `2027-02-28` | `28` ngày | **Có** |
| **1.4.2** | `#11` | `M1.4` | Nguyễn Hữu Quyết (`BE`) | `31 → 38` | `7` ngày | `2027-02-08` | `2027-03-14` | `35` ngày | Không |
| **1.4.3** | `#12` | `M1.4` | Cao Thanh Tùng (`FE`) | `32 → 44` | `12` ngày | `2027-02-08` | `2027-03-14` | `35` ngày | **Có** |
| **1.5.1** | `#13` | `M1.5` | Trịnh Thị Thanh Thư (`QA`) | `21 → 26` | `5` ngày | `2027-01-25` | `2027-02-14` | `21` ngày | Không |
| **1.5.2** | `#14` | `M1.5` | Trịnh Thị Thanh Thư (`QA`) | `44 → 49` | `5` ngày | `2027-02-22` | `2027-03-14` | `21` ngày | **Có** |
| **1.5.3** | `#15` | `M1.5` | Trịnh Thị Thanh Thư (`QA`) | `49 → 54` | `5` ngày | `2027-03-15` | `2027-03-28` | `14` ngày | **Có** |
| **1.6.1** | `#16` | `M1.6` | Nguyễn Hữu Quyết (`BE`) & Cao Thanh Tùng (`FE`) | `54 → 59` | `5` ngày | `2027-03-15` | `2027-03-28` | `14` ngày | **Có** |
| **1.6.2** | `#17` | `M1.6` | Nguyễn Văn Đa (`CR`) | `45 → 54` | `9` ngày | `2027-01-25` | `2027-03-28` | `63` ngày | Không |
| **1.6.3** | `#18` | `M1.6` | Phạm Trường An (`BA`) & Nguyễn Văn Đa (`CR`) | `59 → 64` | `5` ngày | `2027-03-15` | `2027-03-28` | `14` ngày | **Có** |

> **Tổng hợp các mốc Milestone (Due Date trên GitHub Projects):**
> - `M1.1`: `2026-12-20` *(hoàn tất khởi tạo; `1.1.3` giám sát xuyên suốt đến `2027-03-28`)*
> - `M1.2`: `2027-01-24`
> - `M1.3`: `2027-02-07`
> - `M1.4`: `2027-03-14`
> - `M1.5`: `2027-03-28`
> - `M1.6`: `2027-03-28`

---

## 4. Bước 8 — Đồng Bộ GitHub Projects Roadmap & Ảnh Minh Chứng

### 4.1. Checklist đồng bộ trên GitHub Projects

- [x] `Start Date` và `Target Date` của `18/18` Issues (`#1`–`#18`) khớp 100% với Bảng Schedule Baseline ở mục `3.3`.
- [x] `Due Date` của `6/6` Milestones (`M1.1`–`M1.6`) khớp với ngày kết thúc (`EF`) của gói cuối cùng thuộc từng Milestone.
- [x] Tạo nhãn (Label) `critical-path` với mã màu đỏ `#B60205` và gắn cho đủ **11 Issues thuộc Đường găng** (`#1, #4, #5, #6, #7, #10, #12, #14, #15, #16, #18`).
- [x] Chụp phần hiển thị chế độ **Roadmap View** trên GitHub Projects (`https://github.com/users/LanLann2503/projects/11`), lưu vào `images/roadmap_baseline.png`. Ảnh minh họa 16 dòng đầu; ngày của `18/18` Issues và 11 nhãn đã được đối chiếu riêng.

```markdown
![Schedule Baseline trên GitHub Projects Roadmap](./images/roadmap_baseline.png)
```

![Phần hiển thị Roadmap View trên GitHub Projects](./images/roadmap_baseline.png)

### 4.2. Nhật ký đối chiếu cập nhật các GitHub Issues trên Đường găng

| Issue # | Mã WBS | Start Date | Target Date | Gắn `critical-path`? | Link Issue / Ghi chú đối chiếu |
| :-: | :---: | :---: | :---: | :---: | :--- |
| `#1` | `1.1.1` | `2026-12-07` | `2026-12-20` | ☑ Có ☐ Không | [Issue #1](https://github.com/LanLann2503/nhom05-66httt1/issues/1) — Gói mở đầu đường găng |
| `#4` | `1.2.1` | `2026-12-14` | `2026-12-27` | ☑ Có ☐ Không | [Issue #4](https://github.com/LanLann2503/nhom05-66httt1/issues/4) — Khảo sát & tổng quan |
| `#5` | `1.2.2` | `2026-12-28` | `2027-01-10` | ☑ Có ☐ Không | [Issue #5](https://github.com/LanLann2503/nhom05-66httt1/issues/5) — Phân tích yêu cầu |
| `#6` | `1.2.3` | `2027-01-04` | `2027-01-24` | ☑ Có ☐ Không | [Issue #6](https://github.com/LanLann2503/nhom05-66httt1/issues/6) — Chốt SRS |
| `#7` | `1.3.1` | `2027-01-11` | `2027-02-07` | ☑ Có ☐ Không | [Issue #7](https://github.com/LanLann2503/nhom05-66httt1/issues/7) — Kiến trúc & UI/UX Figma |
| `#10` | `1.4.1` | `2027-02-01` | `2027-02-28` | ☑ Có ☐ Không | [Issue #10](https://github.com/LanLann2503/nhom05-66httt1/issues/10) — Backend API cốt lõi |
| `#12` | `1.4.3` | `2027-02-08` | `2027-03-14` | ☑ Có ☐ Không | [Issue #12](https://github.com/LanLann2503/nhom05-66httt1/issues/12) — Frontend & tích hợp API (gói giả lập trễ 7d & nén) |
| `#14` | `1.5.2` | `2027-02-22` | `2027-03-14` | ☑ Có ☐ Không | [Issue #14](https://github.com/LanLann2503/nhom05-66httt1/issues/14) — Kiểm thử tích hợp API & AI |
| `#15` | `1.5.3` | `2027-03-15` | `2027-03-28` | ☑ Có ☐ Không | [Issue #15](https://github.com/LanLann2503/nhom05-66httt1/issues/15) — UAT & sửa lỗi hệ thống |
| `#16` | `1.6.1` | `2027-03-15` | `2027-03-28` | ☑ Có ☐ Không | [Issue #16](https://github.com/LanLann2503/nhom05-66httt1/issues/16) — Đóng gói môi trường & Demo |
| `#18` | `1.6.3` | `2027-03-15` | `2027-03-28` | ☑ Có ☐ Không | [Issue #18](https://github.com/LanLann2503/nhom05-66httt1/issues/18) — Chuẩn bị Slide & nghiệm thu |
