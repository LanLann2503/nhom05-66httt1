# 03. Phân Công, Cân Bằng Tải, Mô Phỏng Vòng Đời Issue & Xử Lý Change Request

## Thông Tin Chung

- **Tên đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Kho lưu trữ GitHub:** [`LanLann2503/nhom05-66httt1`](https://github.com/LanLann2503/nhom05-66httt1) (nhánh làm việc: `nhom05-66httt1`)
- **Tài liệu tham chiếu:**
  - [01_ke_hoach_va_cau_hinh_github_projects.md](./01_ke_hoach_va_cau_hinh_github_projects.md)
  - [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)
  - [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) 

---

## (a) Bảng Thống Kê Tải Công Việc Theo Từng Thành Viên

Số liệu dưới đây tổng hợp từ 18 Issues (`#1`–`#18`) trên GitHub Projects sau khi cập nhật `Estimate (h)` theo giá trị kỳ vọng `E` (PERT) và thực hiện cân bằng tải (`Resource Leveling` + `Resource Smoothing`) giữa người giữ vai trò `R` chính và thành viên hỗ trợ (`Assignees`).

| STT | Thành viên | GitHub Username | Vai trò | Số Issue giữ `R` chính | Tổng số Issue tham gia (`Assignees`) | Danh sách Issues (`#id`) | Available Hours *(12 tuần hiệu dụng)* | Tổng `Estimate` được giao *(giờ)* | `Utilization (%)` | Đánh giá mức độ cân bằng tải |
| :-: | :--- | :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | Vũ Hương Lan | `LanLann2503` | `PM` | `0` *(giữ `A` 18/18)* | **9** | `#1, #2, #3, #5, #9, #10, #11, #12, #17` | `90.0` | **`37.99`** | **`42.21%`** | **Cân bằng** — Tham gia điều phối, review & hỗ trợ tài liệu, không bị dồn tải |
| 2 | Phạm Trường An | `Anpham66HTTT1` | `BA` | **5** *(gồm 50% `#18`)* | **10** | `#1, #4, #5, #6, #7, #8, #9, #13, #15, #18` | `90.0` | **`48.16`** | **`53.51%`** | **Cân bằng** — Giãn lịch giai đoạn `M1.2` từ 2 lên 6 tuần, đỉnh tuần giảm từ `231.1%` → `90.0%` |
| 3 | Nguyễn Hữu Quyết | `QuyetNguyenHuu` | `BE/AI` | **5** *(gồm 50% `#16`)* | **6** | `#8, #9, #10, #11, #14, #16` | `108.0` | **`51.66`** | **`47.83%`** | **Cân bằng** — Giảm tải nhờ ghép cặp `PM/FE/QA` ở `M1.3–M1.4`, hết quá tải cục bộ |
| 4 | Cao Thanh Tùng | `tung23062006-debug` | `FE/UI` | **3** *(gồm 50% `#16`)* | **5** | `#7, #10, #12, #14, #16` | `90.0` | **`44.00`** | **`48.89%`** | **Cân bằng** — Hết quá tải ở `M1.3`, giữ đỉnh tuần ở mức an toàn (`80.0%`) |
| 5 | Trịnh Thị Thanh Thư | `TrinhThiThanhThu1508` | `QA` | **3** | **4** | `#11, #13, #14, #15` | `72.0` | **`30.84`** | **`42.83%`** | **Cân bằng** — Kéo dài giai đoạn viết Test Case từ `W08` (`9` tuần), đỉnh tuần `80.6%` |
| 6 | Nguyễn Văn Đa | `vanda66httt1` | `CR` | **4** *(gồm 50% `#18`)* | **7** | `#2, #3, #4, #6, #15, #17, #18` | `72.0` | **`34.99`** | **`48.60%`** | **Cân bằng** — Rải đều `1.1.3` (`16` tuần) & `1.6.2` (`9` tuần), triệt tiêu đỉnh tuần `405.5%` |
| | **TỔNG / ĐÁNH GIÁ CHUNG** | **6 thành viên** | | **18 gói WBS** | **18 Issues** | `#1` – `#18` | **`522.0`** | **`247.64`** | **TB: `47.44%`** | **Đạt chuẩn:** 0 thành viên `> 100%`; chênh lệch Max–Min = **`11.30%`** (`<= 20%`) |

### Nhận xét tổng hợp về mức độ cân bằng tải:
1. **Không còn điểm quá tải (`> 100%`):** Toàn bộ **8 điểm quá tải cục bộ theo tuần/giai đoạn** trước điều chỉnh (cao nhất là `405.50%` ở `CR` tuần đầu và `297.25%` ở `QA` giai đoạn `1.5`) đã được xử lý triệt để, đỉnh tải tuần tối đa sau điều chỉnh chỉ còn **`90.0%`**.
2. **Phân bổ đồng đều giữa 6 thành viên:** Hệ số sử dụng nhân lực (`Utilization %`) toàn dự án nằm trong khoảng **`42.21% – 53.51%`**, độ chênh lệch giữa thành viên cao nhất (`BA: 53.51%`) và thấp nhất (`PM: 42.21%`) là **`11.30%`** (đạt ngưỡng khuyến nghị `<= 20%`), vẫn chừa đủ biên độ an toàn cho **`37.15` giờ** quỹ dự phòng rủi ro (`15%`) và lịch thi học kỳ của sinh viên.

---

## (b) Báo Cáo Kết Quả Mô Phỏng Vòng Đời Tối Thiểu 02 Issue

Nhóm thực hiện mô phỏng và kiểm chứng thực tế vòng đời khép kín (`Backlog` → `Ready` → `In Progress` → `In Review` → `Done`) cho **02 Issue thuộc Milestone `M1.1`** trên GitHub Projects, gắn với các commit SHA thực tế trên nhánh `nhom05-66httt1`:

### 1. Issue `#1` — `[1.1.1] Lập Project Charter và Tuyên bố phạm vi`
- **Link Issue:** [`https://github.com/LanLann2503/nhom05-66httt1/issues/1`](https://github.com/LanLann2503/nhom05-66httt1/issues/1)
- **Milestone:** `M1.1 - Khoi tao va Quan ly du an` | **WBS:** `1.1.1` | **Estimate:** `8.33h`
- **Assignees:** `Anpham66HTTT1` (`R`), `LanLann2503` (`A`)
- **Labels:** `wbs:1.1`, `type:doc`
- **Lịch sử chuyển trạng thái vòng đời:**

| Giai đoạn trạng thái | Thời điểm | Người thực hiện | Hoạt động & Minh chứng trên GitHub / Repo |
| :--- | :---: | :--- | :--- |
| `Backlog` → `Ready` | `2026-12-07` | `LanLann2503` | Khởi tạo Issue `#1`, gán `Milestone M1.1`, `Priority: P0 - Critical`, `Start Date: 2026-12-07`, `Target Date: 2026-12-20`. |
| `Ready` → `In Progress` | `2026-12-07` | `Anpham66HTTT1`, `TrinhThiThanhThu1508` | Soạn thảo `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, cập nhật phân công RACI tại commit [`aa219a9`](https://github.com/LanLann2503/nhom05-66httt1/commit/aa219a90d61da7529101d2b8fd2cd6c471174286) (`aa219a90d61da7529101d2b8fd2cd6c471174286`). |
| `In Progress` → `In Review` | `2026-12-09` | `LanLann2503` | Rà soát ranh giới In-Scope / Out-of-Scope và tinh chỉnh vai trò RACI tại commit [`db440cf`](https://github.com/LanLann2503/nhom05-66httt1/commit/db440cf356e2d5f92f88ac40614467c4bf45697c) (`db440cf356e2d5f92f88ac40614467c4bf45697c`). |
| `In Review` → `Done` | `2026-12-10` | `LanLann2503` | Hoàn tất 3/3 mục trong Checklist DoD, đối chiếu khớp phạm vi trên Project Board và đóng trạng thái hoàn thành. |

### 2. Issue `#2` — `[1.1.2] Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực`
- **Link Issue:** [`https://github.com/LanLann2503/nhom05-66httt1/issues/2`](https://github.com/LanLann2503/nhom05-66httt1/issues/2)
- **Milestone:** `M1.1 - Khoi tao va Quan ly du an` | **WBS:** `1.1.2` | **Estimate:** `10.33h`
- **Assignees:** `vanda66httt1` (`R`), `LanLann2503` (`A`) *(phối hợp cùng `TrinhThiThanhThu1508`, `Anpham66HTTT1`, `QuyetNguyenHuu`, `tung23062006-debug`)*
- **Labels:** `wbs:1.1`, `type:doc`
- **Lịch sử chuyển trạng thái vòng đời:**

| Giai đoạn trạng thái | Thời điểm | Người thực hiện | Hoạt động & Minh chứng trên GitHub / Repo |
| :--- | :---: | :--- | :--- |
| `Backlog` → `Ready` | `2026-12-07` | `LanLann2503` | Khởi tạo Issue `#2`, gắn Checklist DoD (WBS 3 cấp, RACI, PERT, Gantt & dự toán chi phí). |
| `Ready` → `In Progress` | `2026-12-09` – `2026-12-10` | `LanLann2503`, `vanda66httt1`, `TrinhThiThanhThu1508` | Thiết lập báo cáo GitHub Projects tại commit [`cead6c6`](https://github.com/LanLann2503/nhom05-66httt1/commit/cead6c61abb6c29a1a97c41f67b524619deacecb); đánh giá cân bằng tải tại commit [`f71074b`](https://github.com/LanLann2503/nhom05-66httt1/commit/f71074b2fe051dd3262be653ae75f668ae0a4757). |
| `In Progress` → `In Review` | `2026-12-11` | `TrinhThiThanhThu1508`, `LanLann2503` | Hoàn thiện bảng ước lượng PERT 3 điểm (`02_bang_uoc_luong_pert_wbs.md`) tại commit [`7cbcc56`](https://github.com/LanLann2503/nhom05-66httt1/commit/7cbcc5625142cecf80e97d3c934c232771e5960c) (`7cbcc5625142cecf80e97d3c934c232771e5960c`) và đồng bộ số liệu, Checklist 15 tiêu chí tại commit [`0041c4d`](https://github.com/LanLann2503/nhom05-66httt1/commit/0041c4dfcb32e8711610b9f6c3d954505588b967). |
| `In Review` → `Done` | `2026-12-11` | `LanLann2503` | Xác nhận đủ chữ ký commit `[task03]` của 6/6 thành viên và đồng bộ `Estimate (h)` lên Project Board. |

---

## (e) Báo Cáo Xử Lý Tình Huống Change Request `[CR-01]`

Thực hiện theo đúng **Quy trình kiểm soát thay đổi phạm vi (Scope Change Control)** đã ban hành tại [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) (Mục 3) trên kho GitHub `LanLann2503/nhom05-66httt1`.

### 1. Thông tin phiếu yêu cầu thay đổi `[CR-01]`

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã yêu cầu** | `CR-01` |
| **Tên tình huống** | Bổ sung cơ chế **Rule-based Fallback** (thuật toán xếp lịch dự phòng theo luật ưu tiên khi LLM API vượt hạn mức miễn phí hoặc gặp lỗi kết nối) |
| **Issue liên quan trên GitHub** | Issue [`#11`](https://github.com/LanLann2503/nhom05-66httt1/issues/11) (`1.4.2` — Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch cá nhân hóa) & Issue [`#14`](https://github.com/LanLann2503/nhom05-66httt1/issues/14) (`1.5.2` — Kiểm thử chất lượng gợi ý AI) |
| **Label áp dụng** | `scope:change-request`, `wbs:1.4`, `type:ai` |
| **Người đề xuất** | Nguyễn Hữu Quyết (`QuyetNguyenHuu` — `BE/AI`) |
| **Ngày đề xuất** | `2026-12-10` |
| **Người phê duyệt** | Vũ Hương Lan (`LanLann2503` — `PM`) |
| **Trạng thái xử lý** | **Đã phê duyệt (`Approved`)** & tích hợp vào kế hoạch thực thi |

### 2. Diễn biến xử lý theo 6 bước quy trình

1. **Bước 1 — Đề xuất thay đổi:** Khi ước lượng tài nguyên phi nhân sự (`05_du_toan_chi_phi_va_ha_tang.md`), nhóm nhận thấy Gemini API Free Tier có giới hạn số lượt gọi/phút (`RPM`) và có nguy cơ gián đoạn trong buổi UAT/Demo nếu nhiều sinh viên dùng đồng thời. `BE` đề xuất `CR-01` bổ sung lớp **Rule-based Fallback** tự động xếp lịch vào các khung giờ trống theo độ ưu tiên deadline khi API AI không phản hồi.
2. **Bước 2 — Tiếp nhận & Ghi nhận:** `PM` (`LanLann2503`) tiếp nhận yêu cầu, gắn mã `CR-01` và gắn nhãn `scope:change-request` trực tiếp lên Issue [`#11`](https://github.com/LanLann2503/nhom05-66httt1/issues/11) để theo dõi trên Project Board.
3. **Bước 3 — Đánh giá tác động (Impact Analysis):**
   - **Phạm vi & Kỹ thuật:** Không làm thay đổi 5 phân hệ cốt lõi trong Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), chỉ bổ sung lớp xử lý an toàn ngay trong mô-đun `1.4.2` (`#11`).
   - **Tiến độ:** Phát sinh thêm khoảng `3.0 – 4.0` giờ công lập trình logic fallback và `1.5` giờ viết test case kiểm thử luồng fallback tại `#14`. Tổng `Estimate` tăng dự kiến `~4.5` giờ — vẫn nằm gọn trong quỹ dự phòng rủi ro `37.15` giờ (`15%`) và không làm trễ mốc `M1.4` (`2027-03-14`).
   - **Ngân sách:** Giúp nhóm tiết kiệm/tránh phát sinh vượt mức `250.000 VNĐ` chi phí nạp credit API LLM trong giai đoạn UAT.
   - **Rủi ro:** Giảm thiểu rủi ro sập tính năng lõi khi bảo vệ Demo trước hội đồng NCKH.
4. **Bước 4 — Phê duyệt:** Vì đây là thay đổi kỹ thuật giúp giảm rủi ro, không làm thay đổi mục tiêu đề tài hay trễ mốc nghiệm thu, `PM` (`LanLann2503`) phê duyệt chấp thuận sau khi tham vấn `BA` (`Anpham66HTTT1`) và `QA` (`TrinhThiThanhThu1508`).
5. **Bước 5 — Cập nhật tài liệu & GitHub Projects:** Cập nhật Checklist DoD trong Issue [`#11`](https://github.com/LanLann2503/nhom05-66httt1/issues/11) (bổ sung yêu cầu *cơ chế fallback/retry JSON parser*), cập nhật phương án dự phòng API tại `01_co_cau_va_nang_luc_nguon_luc.md`, `03_danh_gia_va_can_bang_nguon_luc.md` và `05_du_toan_chi_phi_va_ha_tang.md`.
6. **Bước 6 — Thực thi & Kiểm tra lại:** `QuyetNguyenHuu` (`BE`) triển khai trong khung thời gian của `#11` (`2027-02-08` → `2027-03-14`) và `TrinhThiThanhThu1508` (`QA`) bổ sung ca kiểm thử ngắt kết nối LLM API trong `#14` để xác minh lịch vẫn sinh hợp lệ `0%` trùng TKB cố định.
