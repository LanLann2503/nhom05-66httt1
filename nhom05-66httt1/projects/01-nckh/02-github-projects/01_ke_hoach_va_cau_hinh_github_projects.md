# Báo Cáo Thiết Lập Kế Hoạch Và Cấu Hình GitHub Projects Quản Lý Dự Án NCKH

## 1. Thông Tin Chung Dự Án Và Kho Lưu Trữ

- **Tên đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA:** Đỗ Oanh Cường
- **Kho lưu trữ Fork của nhóm:** `https://github.com/LanLann2503/nhom05-66httt1` (nhánh làm việc: `nhom05-66httt1`)
- **URL tab Issues của kho Fork:** `https://github.com/LanLann2503/nhom05-66httt1/issues`
- **URL GitHub Project (Public):** `https://github.com/users/LanLann2503/projects/11`
- **Tài liệu đầu vào (Task 01):**
  - [01_tong_quan_va_muc_tieu.md](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md)
  - [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [danhsachnhom.md](../../../danhsachnhom.md)

### 1.1. Danh sách thành viên và ánh xạ tài khoản GitHub

| STT | Họ và Tên | Mã SV | Vai trò dự án | Tài khoản / Định danh Git | Phạm vi phụ trách chính trên GitHub Projects |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | Vũ Hương Lan | 2451160803 | Nhóm trưởng (`PM`) | `LanLann2503` | Phê duyệt (`A`) toàn bộ 18 Issues, quản trị Project Board, Milestone & kiểm duyệt PR |
| 2 | Phạm Trường An | 2451160741 | Phân tích nghiệp vụ (`BA`) | `Anpham66HTTT1` | Phụ trách (`R`) gói `1.1.1`, toàn bộ giai đoạn `M1.2` (`1.2.1–1.2.3`) và đồng chủ trì `1.6.3` |
| 3 | Nguyễn Hữu Quyết | 2451160819 | Phát triển Backend & AI (`BE/AI`) | `QuyetNguyenHuu` | Phụ trách (`R`) thiết kế CSDL (`1.3.2`), luồng/prompt AI (`1.3.3`), Backend API (`1.4.1`), mô-đun AI (`1.4.2`) và đồng đóng gói `1.6.1` |
| 4 | Cao Thanh Tùng | 2451160846 | Phát triển Frontend & UI/UX (`FE/UI`) | `tung23062006-debug` | Phụ trách (`R`) kiến trúc & UI/UX (`1.3.1`), Frontend & tích hợp API (`1.4.3`) và đồng đóng gói `1.6.1` |
| 5 | Trịnh Thị Thanh Thư | 2451160832 | Kiểm thử & Đảm bảo chất lượng (`QA`) | `TrinhThiThanhThu1508` | Phụ trách (`R`) toàn bộ giai đoạn `M1.5` (`1.5.1–1.5.3`: Test Plan, Test Case, kiểm thử tích hợp/AI, UAT) |
| 6 | Nguyễn Văn Đa | 2451160753 | Chi phí, Rủi ro & Báo cáo (`CR`) | `vanda66httt1` | Phụ trách (`R`) lập kế hoạch/chi phí/nhân lực (`1.1.2`), giám sát rủi ro (`1.1.3`), báo cáo NCKH (`1.6.2`) và đồng chủ trì slide (`1.6.3`) |

---

## 2. Cấu Trúc Thiết Lập GitHub Projects (ProjectV2)

Để quản lý toàn diện 6 nhánh WBS Cấp 2 và 18 gói công việc WBS Cấp 3 từ hồ sơ phạm vi, nhóm thiết lập **GitHub Project** (ProjectV2) gắn trực tiếp với kho lưu trữ `LanLann2503/nhom05-66httt1`:

### 2.1. Thông tin chung & 4 góc nhìn (Views) trên Project Board

- **Tên Project:** `QLDA-NCKH | AI Study Planner (nhom05-66httt1)`
- **URL GitHub Project (Public):** `https://github.com/users/LanLann2503/projects/11`
- **Mô tả:** Quản lý tiến độ, phân công RACI, ước lượng giờ công và kiểm soát thay đổi phạm vi cho đề tài NCKH *"Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI"*.
- **Cấu trúc 4 Views bắt buộc:**
  1. **View 1 — `Kanban Board` (Layout: Board):** Chia 5 cột theo trường `Status`: `Backlog` → `Ready` → `In Progress` → `In Review` → `Done`. Cho phép kéo-thả thẻ Issue theo trạng thái thực tế hàng tuần.
  2. **View 2 — `WBS Master Table` (Layout: Table):** Hiển thị đầy đủ các cột: `Title`, `WBS Code`, `Milestone`, `Assignees`, `Priority`, `Estimate (h)`, `Start Date`, `Target Date`, `Status`; sắp xếp tăng dần theo `WBS Code` (`1.1.1` → `1.6.3`).
  3. **View 3 — `Project Roadmap` (Layout: Roadmap):** Hiển thị biểu đồ Gantt trực quan theo cặp trường `Start Date` – `Target Date`, nhóm (`Group by`) theo `Milestone` để theo dõi đường găng (Critical Path) và các giai đoạn gối đầu.
  4. **View 4 — `Team Workload` (Layout: Table, Group by `Assignees`):** Bật tính năng `Sum` trên cột `Estimate (h)` để theo dõi tổng khối lượng giờ công giao cho từng thành viên theo từng giai đoạn.

### 2.2. Hệ thống Custom Fields, Built-in Automations và Labels

#### A. Custom Fields cần tạo trên GitHub Projects

| Tên trường | Kiểu dữ liệu | Giá trị / Định dạng | Mục đích quản trị |
| :--- | :--- | :--- | :--- |
| `Status` | Single Select | `Backlog`, `Ready`, `In Progress`, `In Review`, `Done` | Theo dõi vòng đời thực hiện từng gói công việc |
| `WBS Code` | Text | `1.1.1` .. `1.6.3` | Ánh xạ 1-1 với cây WBS Cấp 3 |
| `Priority` | Single Select | `P0 - Critical`, `P1 - High`, `P2 - Medium` | Xác định ưu tiên xử lý trên đường găng |
| `Estimate (h)` | Number | Số giờ công dự kiến | Lưu nỗ lực ước lượng sơ bộ (Task 02) và cập nhật theo `E` PERT (Task 03) |
| `Start Date` | Date | `YYYY-MM-DD` | Ngày bắt đầu thực hiện gói công việc |
| `Target Date` | Date | `YYYY-MM-DD` | Hạn hoàn thành mục tiêu của gói công việc |

#### B. Quy tắc tự động hóa (Built-in Workflows)

- `Item added to project` → Tự động gán `Status = Backlog`.
- `Item closed` / `Pull request merged` (có từ khóa `Closes #XX`) → Tự động chuyển `Status = Done`.
- `Pull request linked` (chờ review) → Tự động chuyển `Status = In Review`.
- `Item reopened` → Tự động chuyển `Status = In Progress`.

#### C. Bộ nhãn chuẩn (Repository Labels)

| Nhóm nhãn | Tên Label | Mã màu gợi ý | Ý nghĩa sử dụng |
| :--- | :--- | :---: | :--- |
| **Theo WBS Cấp 2** | `wbs:1.1`, `wbs:1.2`, `wbs:1.3`, `wbs:1.4`, `wbs:1.5`, `wbs:1.6` | `#1D76DB` | Lọc Issue theo 6 nhánh giai đoạn WBS |
| **Theo loại việc** | `type:doc`, `type:design`, `type:backend`, `type:ai`, `type:frontend`, `type:qa` | `#0E8A16` | Phân loại tài liệu, thiết kế, lập trình, kiểm thử |
| **Kiểm soát rủi ro & CR** | `risk:high`, `scope:change-request` | `#D93F0B` | Đánh dấu gói việc độ bất định cao hoặc có Change Request theo quy trình Task 01 |

### 2.3. Nội dung Issue Template chuẩn (`.github/ISSUE_TEMPLATE/wbs_task_template.md`)

Mọi Issue ánh xạ từ WBS Cấp 3 hoặc Change Request đều khởi tạo theo mẫu chuẩn dưới đây:

```markdown
---
name: "WBS Work Package"
about: "Mẫu chuẩn tạo GitHub Issue ánh xạ từ gói công việc WBS Cấp 3"
title: "[X.Y.Z] <Tên gói công việc>"
labels: ["wbs:X.Y"]
assignees: ""
---

## 1. Thông tin gói công việc
- **Mã WBS:** `X.Y.Z`
- **Milestone:** `MX.Y - <Tên giai đoạn>`
- **Phụ thuộc (Depends on):** `#<id>` (hoặc `Không`)
- **Ước lượng (Estimate):** `<số giờ>h`
- **Thời gian dự kiến:** `YYYY-MM-DD` → `YYYY-MM-DD`

## 2. Phân công trách nhiệm (RACI)
- **Responsible (R - Thực hiện chính):** `@<github-username>`
- **Accountable (A - Phê duyệt):** `@LanLann2503`
- **Consulted (C - Tham vấn):** `@<github-username>`
- **Informed (I - Thông báo):** `@<github-username>`

## 3. Mô tả công việc & Đầu ra dự kiến
- **Mô tả:** <Mô tả ngắn gọn nhiệm vụ cần thực hiện theo Từ điển WBS>
- **Đầu ra (Deliverables):** <Đường dẫn tệp/thư mục hoặc sản phẩm cần bàn giao>

## 4. Tiêu chí hoàn thành (Definition of Done)
- [ ] Hoàn thành đúng nội dung và đầu ra của gói công việc WBS `X.Y.Z`
- [ ] Commit/PR tham chiếu đúng mã Issue (`Refs #<id>` hoặc `Closes #<id>`)
- [ ] Đã được `PM` (`@LanLann2503`) hoặc thành viên liên quan review và xác nhận
```

---

## 3. Danh Mục 6 Milestones (Ánh Xạ 1-1 Với WBS Cấp 2)

Toàn bộ 6 giai đoạn từ `03_wbs_phan_ra_cong_viec.md` được cấu hình thành **6 GitHub Milestones** tương ứng:

| Mã WBS | Tên Milestone trên GitHub | Mô tả mục tiêu & Sản phẩm bàn giao (Deliverables) | Mốc thời gian dự kiến (Due Date) |
| :---: | :--- | :--- | :---: |
| **1.1** | `M1.1 - Khoi tao va Quan ly du an` | Hoàn thiện Project Charter, Scope Statement, WBS 3 cấp, RACI, kế hoạch tiến độ/chi phí và duy trì giám sát rủi ro, họp nhóm xuyên suốt dự án. | `20/12/2026` *(khởi tạo)* / `28/03/2027` *(giám sát)* |
| **1.2** | `M1.2 - Khao sat va Phan tich yeu cau` | Hoàn thành khảo sát nhu cầu sinh viên, tổng quan nghiên cứu liên quan, Product Backlog 5 phân hệ chức năng và tài liệu đặc tả SRS hoàn chỉnh. | `24/01/2027` |
| **1.3** | `M1.3 - Thiet ke he thong va Mo hinh AI` | Chốt kiến trúc tổng thể (FE–BE–DB–AI Service), bộ thiết kế UI/UX (Figma), mô hình ERD/script SQL và bộ Prompt/Rule lập lịch AI cá nhân hóa. | `07/02/2027` |
| **1.4** | `M1.4 - Phat trien ung dung va Tich hop AI` | Hoàn thiện Backend API (`src/backend/`), mô-đun AI sinh lịch & tái lập lịch tự động trả JSON chuẩn và Frontend Web (`src/frontend/`) tích hợp đầy đủ API. | `14/03/2027` |
| **1.5** | `M1.5 - Kiem thu va Danh gia he thong` | Hoàn thành Test Plan, bộ Test Case, báo cáo kiểm thử tích hợp API/chất lượng gợi ý AI, đánh giá thử nghiệm UAT trên nhóm sinh viên mẫu và sửa lỗi. | `28/03/2027` |
| **1.6** | `M1.6 - Trien khai Demo va Bao cao NCKH` | Đóng gói môi trường & dữ liệu mẫu Demo, hoàn tất báo cáo tổng kết đề tài NCKH (`docs/baocao_doan.pdf`), HDSD, slide thuyết trình và nghiệm thu nội bộ. | `28/03/2027` |

---

## 4. Danh Sách 18 GitHub Issues (Ánh Xạ 1-1 Với WBS Cấp 3)

### 4.1. Phạm vi áp dụng (Scope Boundary Check)
- **Bao gồm (`In-Scope`):** Đầy đủ `18/18` gói công việc WBS Cấp 3 (`1.1.1` – `1.6.3`) phục vụ 5 phân hệ chức năng cốt lõi từ `02_tuyen_bo_pham_vi.md`: (1) Tài khoản & Hồ sơ học tập, (2) Môn học, Lịch học & Nhiệm vụ, (3) AI Lập kế hoạch cá nhân hóa, (4) Thích ứng & Tái lập lịch tự động, (5) Theo dõi tiến độ, Nhắc nhở & Trợ lý AI.
- **Loại trừ (`Out-of-Scope`):** Không tạo Issue cho các hạng mục ngoài phạm vi (kết nối trực tiếp hệ thống SIS/LMS của nhà trường, ứng dụng mobile native iOS/Android, chấm bài tự động, thanh toán thương mại).

### 4.2. Bảng tổng hợp 18 Issues trên GitHub Projects

| Issue | WBS | Tiêu đề GitHub Issue | Milestone | Assignees trên GitHub | Labels | Priority | Estimate (`E` PERT - Task 03) | Start Date | Target Date |
| :-: | :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **#1** | `1.1.1` | `[1.1.1] Lập Project Charter và Tuyên bố phạm vi` | `M1.1` | `Anpham66HTTT1`, `LanLann2503` | `wbs:1.1`, `type:doc` | `P0 - Critical` | `8.33` *(sơ bộ: 14)* | `2026-12-07` | `2026-12-20` |
| **#2** | `1.1.2` | `[1.1.2] Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực` | `M1.1` | `vanda66httt1`, `LanLann2503` | `wbs:1.1`, `type:doc` | `P0 - Critical` | `10.33` *(sơ bộ: 16)* | `2026-12-07` | `2026-12-20` |
| **#3** | `1.1.3` | `[1.1.3] Giám sát tiến độ, họp nhóm và quản lý rủi ro` | `M1.1` | `LanLann2503`, `vanda66httt1` | `wbs:1.1`, `type:doc` | `P1 - High` | `14.00` *(sơ bộ: 36)* | `2026-12-07` | `2027-03-28` |
| **#4** | `1.2.1` | `[1.2.1] Khảo sát nhu cầu sinh viên và tổng quan nghiên cứu` | `M1.2` | `Anpham66HTTT1`, `vanda66httt1` | `wbs:1.2`, `type:doc` | `P1 - High` | `12.00` *(sơ bộ: 20)* | `2026-12-14` | `2026-12-27` |
| **#5** | `1.2.2` | `[1.2.2] Phân tích yêu cầu chức năng và phi chức năng` | `M1.2` | `Anpham66HTTT1`, `LanLann2503` | `wbs:1.2`, `type:doc` | `P0 - Critical` | `8.33` *(sơ bộ: 16)* | `2026-12-28` | `2027-01-10` |
| **#6** | `1.2.3` | `[1.2.3] Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS)` | `M1.2` | `Anpham66HTTT1`, `vanda66httt1` | `wbs:1.2`, `type:doc` | `P0 - Critical` | `14.33` *(sơ bộ: 24)* | `2027-01-04` | `2027-01-24` |
| **#7** | `1.3.1` | `[1.3.1] Thiết kế kiến trúc tổng thể hệ thống và giao diện (UI/UX)` | `M1.3` | `tung23062006-debug`, `Anpham66HTTT1` | `wbs:1.3`, `type:design` | `P0 - Critical` | `16.33` *(sơ bộ: 28)* | `2027-01-11` | `2027-02-07` |
| **#8** | `1.3.2` | `[1.3.2] Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch, tiến độ)` | `M1.3` | `QuyetNguyenHuu`, `Anpham66HTTT1` | `wbs:1.3`, `type:design` | `P0 - Critical` | `10.33` *(sơ bộ: 20)* | `2027-01-11` | `2027-01-31` |
| **#9** | `1.3.3` | `[1.3.3] Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa` | `M1.3` | `QuyetNguyenHuu`, `LanLann2503`, `Anpham66HTTT1` | `wbs:1.3`, `type:ai`, `risk:high` | `P0 - Critical` | `15.00` *(sơ bộ: 28)* | `2027-01-18` | `2027-02-07` |
| **#10** | `1.4.1` | `[1.4.1] Xây dựng Backend API và quản lý dữ liệu học tập` | `M1.4` | `QuyetNguyenHuu`, `LanLann2503`, `tung23062006-debug` | `wbs:1.4`, `type:backend`, `risk:high` | `P0 - Critical` | `22.33` *(sơ bộ: 43)* | `2027-02-01` | `2027-02-28` |
| **#11** | `1.4.2` | `[1.4.2] Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch cá nhân hóa` | `M1.4` | `QuyetNguyenHuu`, `LanLann2503`, `TrinhThiThanhThu1508` | `wbs:1.4`, `type:ai`, `risk:high` | `P0 - Critical` | `21.00` *(sơ bộ: 46)* | `2027-02-08` | `2027-03-14` |
| **#12** | `1.4.3` | `[1.4.3] Xây dựng Frontend Web/App và tích hợp giao diện với API` | `M1.4` | `tung23062006-debug`, `LanLann2503` | `wbs:1.4`, `type:frontend`, `risk:high` | `P0 - Critical` | `25.00` *(sơ bộ: 44)* | `2027-02-08` | `2027-03-14` |
| **#13** | `1.5.1` | `[1.5.1] Lập kế hoạch kiểm thử và xây dựng bộ Test Case` | `M1.5` | `TrinhThiThanhThu1508`, `Anpham66HTTT1` | `wbs:1.5`, `type:qa` | `P1 - High` | `8.33` *(sơ bộ: 19)* | `2027-01-25` | `2027-02-14` |
| **#14** | `1.5.2` | `[1.5.2] Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI` | `M1.5` | `TrinhThiThanhThu1508`, `QuyetNguyenHuu`, `tung23062006-debug` | `wbs:1.5`, `type:qa`, `risk:high` | `P0 - Critical` | `14.67` *(sơ bộ: 32)* | `2027-02-22` | `2027-03-14` |
| **#15** | `1.5.3` | `[1.5.3] Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi` | `M1.5` | `TrinhThiThanhThu1508`, `vanda66httt1`, `Anpham66HTTT1` | `wbs:1.5`, `type:qa`, `risk:high` | `P1 - High` | `12.67` *(sơ bộ: 30)* | `2027-03-15` | `2027-03-28` |
| **#16** | `1.6.1` | `[1.6.1] Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo` | `M1.6` | `tung23062006-debug`, `QuyetNguyenHuu` | `wbs:1.6`, `type:backend`, `type:frontend` | `P1 - High` | `10.00` *(sơ bộ: 20)* | `2027-03-15` | `2027-03-28` |
| **#17** | `1.6.2` | `[1.6.2] Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng` | `M1.6` | `vanda66httt1`, `LanLann2503` | `wbs:1.6`, `type:doc` | `P0 - Critical` | `16.33` *(sơ bộ: 38)* | `2027-01-25` | `2027-03-28` |
| **#18** | `1.6.3` | `[1.6.3] Chuẩn bị slide thuyết trình và nghiệm thu dự án` | `M1.6` | `vanda66httt1`, `Anpham66HTTT1` | `wbs:1.6`, `type:doc` | `P2 - Medium` | `8.33` *(sơ bộ: 18)* | `2027-03-15` | `2027-03-28` |

---

## 5. Đặc Tả Chi Tiết Từng Issue (Mẫu Khởi Tạo Trên GitHub)

Mỗi Issue khi tạo trên GitHub cần điền đầy đủ **Mô tả công việc**, **Vai trò RACI** (`04_raci_va_kiem_soat_pham_vi.md`) và **Checklist tiêu chí hoàn thành (Definition of Done)** từ Từ điển WBS:

### Giai đoạn `M1.1` — Khởi tạo và Quản lý dự án
- **Issue `#01` (`1.1.1`) — Lập Project Charter và Tuyên bố phạm vi:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Phạm Trường An | `C`: Quyết, Tùng, Đa | `I`: Thư.
  - *Checklist DoD:* `[x]` Xác định mục tiêu SMART & bối cảnh; `[x]` Chốt 5 phân hệ In-Scope và danh sách Out-of-Scope; `[x]` Hoàn thiện `01_tong_quan_va_muc_tieu.md` và `02_tuyen_bo_pham_vi.md`.
- **Issue `#02` (`1.1.2`) — Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Văn Đa | `C`: An, Quyết, Tùng | `I`: Thư.
  - *Checklist DoD:* `[x]` Hoàn thiện cây WBS 3 cấp & Từ điển WBS (`03_wbs_phan_ra_cong_viec.md`); `[x]` Chốt ma trận RACI & quy trình CR (`04_raci_va_kiem_soat_pham_vi.md`); `[ ]` Hoàn thiện bộ ước lượng PERT, Gantt & dự toán chi phí.
- **Issue `#03` (`1.1.3`) — Giám sát tiến độ, họp nhóm và quản lý rủi ro:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Văn Đa | `C`: Thư | `I`: An, Quyết, Tùng.
  - *Checklist DoD:* `[ ]` Duy trì họp tuần định kỳ và lưu biên bản tại `docs/03_giam_sat_rui_ro/`; `[ ]` Cập nhật Sổ đăng ký rủi ro (Risk Register); `[ ]` Xử lý các phiếu Change Request (`CR-XX`) phát sinh theo quy trình kiểm soát phạm vi.

### Giai đoạn `M1.2` — Khảo sát và Phân tích yêu cầu
- **Issue `#04` (`1.2.1`) — Khảo sát nhu cầu sinh viên và tổng quan nghiên cứu:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Phạm Trường An | `C`: Tùng, Thư | `I`: Quyết, Đa.
  - *Checklist DoD:* `[ ]` Thiết kế bảng hỏi Google Forms; `[ ]` Thu thập và làm sạch tối thiểu 60 phiếu khảo sát sinh viên; `[ ]` Tổng hợp báo cáo kết quả khảo sát và tổng quan các nghiên cứu/ứng dụng AI giáo dục liên quan.
- **Issue `#05` (`1.2.2`) — Phân tích yêu cầu chức năng và phi chức năng:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Phạm Trường An | `C`: Quyết, Tùng, Thư | `I`: Đa.
  - *Checklist DoD:* `[ ]` Chuyển hóa nhu cầu khảo sát thành Product Backlog cho 5 phân hệ (tài khoản/hồ sơ, môn học/deadline, AI lập lịch, tái lập lịch, thống kê/trợ lý AI); `[ ]` Chốt yêu cầu phi chức năng (hiệu năng phản hồi AI, bảo mật tài khoản, responsive).
- **Issue `#06` (`1.2.3`) — Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS):**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Phạm Trường An | `C`: Quyết, Tùng, Thư | `I`: Đa.
  - *Checklist DoD:* `[ ]` Vẽ sơ đồ Use Case tổng quát và phân rã Use Case chi tiết; `[ ]` Vẽ Activity/Sequence Diagram cho luồng sinh lịch & tái lập lịch AI; `[ ]` Hoàn thiện tài liệu SRS.

### Giai đoạn `M1.3` — Thiết kế hệ thống và Mô hình AI
- **Issue `#07` (`1.3.1`) — Thiết kế kiến trúc tổng thể hệ thống và giao diện (UI/UX):**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Cao Thanh Tùng | `C`: An, Quyết | `I`: Thư, Đa.
  - *Checklist DoD:* `[ ]` Chốt sơ đồ kiến trúc Frontend – Backend – Database – AI Service; `[ ]` Hoàn thiện wireframe/prototype Figma các màn hình chính (Dashboard, Lịch học tuần/ngày, Nhiệm vụ, Chat/Gợi ý AI) tương thích desktop & mobile web.
- **Issue `#08` (`1.3.2`) — Thiết kế cơ sở dữ liệu:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Hữu Quyết | `C`: An | `I`: Tùng, Thư, Đa.
  - *Checklist DoD:* `[ ]` Thiết kế sơ đồ ERD chuẩn hóa (`users`, `study_profiles`, `courses`, `fixed_schedules`, `tasks`, `study_plans`, `plan_sessions`, `ai_logs`); `[ ]` Viết script SQL/Schema và dữ liệu khởi tạo tại `src/database/`.
- **Issue `#09` (`1.3.3`) — Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Hữu Quyết | `C`: An, Thư | `I`: Tùng, Đa.
  - *Checklist DoD:* `[ ]` Định nghĩa JSON Schema input/output cho mô hình AI; `[ ]` Thiết kế thuật toán kiểm tra ràng buộc cứng (không trùng TKB cố định, ưu tiên deadline); `[ ]` Chốt bộ System Prompt chuẩn hóa cho sinh lịch mới và tái lập lịch.

### Giai đoạn `M1.4` — Phát triển ứng dụng và Tích hợp AI
- **Issue `#10` (`1.4.1`) — Xây dựng Backend API và quản lý dữ liệu học tập:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Hữu Quyết | `C`: Tùng | `I`: An, Thư, Đa.
  - *Checklist DoD:* `[ ]` Cài đặt server và xác thực người dùng; `[ ]` Hoàn thiện API CRUD môn học, lịch cố định, deadline, tiến độ học tập tại `src/backend/`; `[ ]` Xuất tài liệu API (Swagger/Postman collection).
- **Issue `#11` (`1.4.2`) — Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch cá nhân hóa:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Hữu Quyết | `C`: An, Thư | `I`: Tùng, Đa.
  - *Checklist DoD:* `[ ]` Tích hợp API LLM (Gemini API + cơ chế fallback/retry JSON parser); `[ ]` Hoàn thiện tính năng chia nhỏ nhiệm vụ (task breakdown) và sinh lịch ngày/tuần; `[ ]` Hoàn thiện cơ chế Adaptive Rescheduling khi sinh viên báo bận/trễ phiên học.
- **Issue `#12` (`1.4.3`) — Xây dựng Frontend Web/App và tích hợp giao diện với API:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Cao Thanh Tùng | `C`: Quyết | `I`: An, Thư, Đa.
  - *Checklist DoD:* `[ ]` Hiện thực hóa giao diện theo Figma tại `src/frontend/`; `[ ]` Xây dựng lịch học trực quan (Calendar/Kanban) và biểu đồ thống kê Dashboard; `[ ]` Tích hợp đầy đủ Backend & AI API kèm xử lý loading/error states.

### Giai đoạn `M1.5` — Kiểm thử và Đánh giá hệ thống
- **Issue `#13` (`1.5.1`) — Lập kế hoạch kiểm thử và xây dựng bộ Test Case:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Trịnh Thị Thanh Thư | `C`: An | `I`: Quyết, Tùng, Đa.
  - *Checklist DoD:* `[ ]` Xây dựng Test Plan (Unit, Integration, UI, AI Output); `[ ]` Hoàn thiện bộ Test Case cho toàn bộ 5 phân hệ và các ca biên lịch trùng/đổi lịch đột xuất.
- **Issue `#14` (`1.5.2`) — Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Trịnh Thị Thanh Thư | `C`: Quyết, Tùng | `I`: An, Đa.
  - *Checklist DoD:* `[ ]` Thực thi toàn bộ Test Case trên Postman và giao diện web; `[ ]` Kiểm chứng lịch AI sinh ra đạt `0%` trùng lặp với TKB cố định; `[ ]` Lập Bug Log và xác minh sửa lỗi đạt yêu cầu.
- **Issue `#15` (`1.5.3`) — Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Trịnh Thị Thanh Thư | `C`: An, Quyết, Tùng | `I`: Đa.
  - *Checklist DoD:* `[ ]` Triển khai dùng thử cho nhóm sinh viên mẫu; `[ ]` Thu thập phiếu phản hồi UAT về tính hữu ích, mức độ hài lòng và độ chính xác gợi ý AI; `[ ]` Tinh chỉnh prompt và khắc phục lỗi tồn đọng.

### Giai đoạn `M1.6` — Triển khai Demo và Hoàn thiện báo cáo NCKH
- **Issue `#16` (`1.6.1`) — Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Hữu Quyết & Cao Thanh Tùng | `C`: Thư | `I`: An, Đa.
  - *Checklist DoD:* `[ ]` Tạo dữ liệu mẫu (hồ sơ sinh viên, môn học, deadline, lịch thi); `[ ]` Triển khai bản Demo ổn định và cập nhật hướng dẫn cài đặt/khởi chạy trong `README.md`; `[ ]` Chốt kịch bản trình diễn Demo.
- **Issue `#17` (`1.6.2`) — Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Nguyễn Văn Đa | `C`: An, Quyết, Tùng, Thư.
  - *Checklist DoD:* `[ ]` Tổng hợp đầy đủ quy trình nghiên cứu, phân tích, thiết kế, cài đặt và kết quả đánh giá UAT; `[ ]` Hoàn thiện tài liệu HDSD và xuất báo cáo `docs/baocao_doan.pdf`.
- **Issue `#18` (`1.6.3`) — Chuẩn bị slide thuyết trình và nghiệm thu dự án:**
  - *RACI:* `A`: Vũ Hương Lan | `R`: Phạm Trường An & Nguyễn Văn Đa | `I`: Quyết, Tùng, Thư.
  - *Checklist DoD:* `[ ]` Thiết kế bộ slide bảo vệ đề tài NCKH; `[ ]` Chạy thử thuyết trình + Demo nội bộ; `[ ]` Rà soát toàn bộ deliverables trên nhánh `nhom05-66httt1` và lập biên bản nghiệm thu nội bộ.

---

## 6. Quy Trình Vận Hành Hàng Tuần Và Hướng Dẫn Thao Tác Trên GitHub

### 6.1. Quy tắc vận hành hằng tuần trên Project Board
1. **Cập nhật trạng thái Issue:** Trước buổi họp tuần, mỗi thành viên có vai trò `R` cập nhật `Status` các Issue được giao (`Ready` → `In Progress` → `In Review`).
2. **Liên kết Commit & Pull Request:** Khi commit/push vào nhánh `nhom05-66httt1`, gắn mã Issue tương ứng trong thông điệp commit (ví dụ: `docs(nhom05-66httt1): [task02] thiet lap github projects va 18 issues (Refs #02)`).
3. **Kiểm soát thay đổi phạm vi:** Mọi tính năng phát sinh ngoài danh sách 18 Issues phải đi qua mẫu phiếu `CR-XX` tại `04_raci_va_kiem_soat_pham_vi.md`, gắn nhãn `scope:change-request` và chỉ đưa lên Board sau khi được `PM` (hoặc GVHD với thay đổi lớn) phê duyệt.

### 6.2. Các bước khởi tạo trực tiếp trên giao diện GitHub (`LanLann2503/nhom05-66httt1`)
1. Truy cập `https://github.com/LanLann2503/nhom05-66httt1/labels` → Tạo 14 Labels theo bảng mục `2.2.C`.
2. Truy cập `https://github.com/LanLann2503/nhom05-66httt1/milestones` → Tạo đủ 6 Milestones theo bảng mục `3`.
3. Truy cập `https://github.com/LanLann2503/nhom05-66httt1/issues` → Tạo đủ 18 Issues (`#01`–`#18`), gán `Milestone`, `Assignees`, `Labels` và dán Checklist DoD tương ứng từ mục `5`.
4. Tạo **GitHub Project** (tab **Projects → New project → Board/Table**), liên kết kho `LanLann2503/nhom05-66httt1`, thêm đủ 6 Custom Fields (`2.2.A`), 4 Views (`2.1`) và add đủ 18 Issues vào Board.
5. Sau khi hoàn thành **Nhiệm vụ 03**, kiểm tra lại và đảm bảo các trường `Estimate (h)`, `Start Date`, `Target Date` trên Project Board khớp 100% với bảng kết quả PERT sau cân bằng tải.

---

## 7. Ảnh Chụp Màn Hình Minh Họa (`images/`)

> **Lưu ý:** Lưu đầy đủ 4 ảnh chụp màn hình rõ nét (mỗi ảnh không vượt quá `2 MB`) vào thư mục `images/` ngang cấp với tài liệu này để hiển thị trực tiếp bên dưới.

### 7.1. Giao diện Table View (`WBS Master Table`)
![Table View](images/table_view.png)

### 7.2. Giao diện Board View (`Kanban Board`)
![Board View](images/board_view.png)

### 7.3. Giao diện Roadmap View (`Project Roadmap`)
![Roadmap View](images/roadmap_view.png)

### 7.4. Mẫu Issue đang Review / Đầy đủ thông tin (`Issue Review Sample`)
![Issue Review Sample](images/issue_review_sample.png)

