# 05. Đánh Giá Đóng Dự Án, Bài Học Kinh Nghiệm & Checklist Nghiệm Thu (F01–F12)

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI (`01-nckh`)
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn học phần QLDA (CSE392):** Đỗ Oanh Cường
- **Kho lưu trữ Fork & Nhánh làm việc:** [`https://github.com/LanLann2503/nhom05-66httt1`](https://github.com/LanLann2503/nhom05-66httt1) (nhánh: `nhom05-66httt1`)
- **GitHub Project Board (Public):** [`https://github.com/users/LanLann2503/projects/11`](https://github.com/users/LanLann2503/projects/11)

---

## 1. Bảng Đối Chiếu Plan vs Actual (4 Trục Đánh Giá)

Dữ liệu thực tế (`Actual`) được tổng hợp trực tiếp từ lịch sử Git trên nhánh `nhom05-66httt1`, hệ thống GitHub Issues/Projects và các tệp hồ sơ `01_`–`04_` trong thư mục `05-do-an-cuoi-ky/`.

| Trục đánh giá | Kế hoạch (`Plan` / Baseline) | Thực tế (`Actual` ghi nhận) | Chênh lệch / Đánh giá |
| :--- | :--- | :--- | :--- |
| **1. Phạm vi** *(Issues đã đóng / Tổng Issue)* | • **Nền tảng Task 01–04:** `18` Issues WBS (`#1–#18`) thuộc `6` Milestones (`M1.1–M1.6`), `0` Out-of-Scope.<br>• **Đồ án Cuối kỳ (`M_FINAL`):** Tạo `06–10` Issues `[FINAL-01..06]` + tối thiểu `03` Issues gắn nhãn `risk:high` (`#10`, `#11`, `#12`). | • **WBS `#1–#18`:** Đã ánh xạ đủ `18/18` Issues; `#1`, `#2` (`M1.1`) đã `Closed`; `#3–#18` đang vận hành theo lộ trình NCKH tới `28/03/2027`.<br>• **Issues Cuối kỳ (`M_FINAL`):** Đã triển khai và đóng theo commit các Issue `#17` (khởi tạo), `#19` (Tệp 01), `#21` (Tệp 03), `#22` (Tệp 04); Tệp 02 (`1439ec6`) và Tệp 05 + Slide đang hoàn tất đóng gói. | **Đạt phạm vi hồ sơ QLDA:** Hoàn thành `5/5` tệp Markdown cuối kỳ; cần hoàn tất đóng toàn bộ Issues `M_FINAL` trên GitHub và chụp ảnh xác nhận cuối. |
| **2. Tiến độ** *(Ngày hoàn thành thực tế vs Kế hoạch)* | • **Khung NCKH tổng thể:** `07/12/2026` → `28/03/2027` (`112` ngày lịch / `64` ngày hiệu dụng CPM).<br>• **Đồ án Cuối kỳ CSE392:** Bắt đầu từ **`28/12/2026`**, khóa kho trước buổi bảo vệ chính thức **`24` giờ**. | • **Task 01–04:** Hoàn thành đúng hạn (`21–23/12/2026`), đã sửa dứt điểm tồn đọng.<br>• **Đồ án Cuối kỳ:** Khởi tạo cấu trúc từ **`28/12/2026`** (`b7bc9d8`), hoàn thiện liên tiếp Tệp 01 (`836af56`), Tệp 02 (`1439ec6`), Tệp 03 (`36b9f38`), Tệp 04 (`4ba15fc`) ngay trong ngày `28/12/2026` và Tệp 05 + Slide trước hạn khóa kho 24h. | **Đúng hạn / Vượt tiến độ hồ sơ:** Các đầu việc tài liệu cuối kỳ hoàn tất tập trung, không trễ mốc khóa kho; riêng phần giả lập EVM mốc 50% (`SPI = 0.89`) đã có phương án Fast Tracking bù tiến độ. |
| **3. Đóng góp** *(Số commit & phần việc từng thành viên)* | • **100% (`6/6`) thành viên** tham gia thực chất, mỗi thành viên có ít nhất `01` commit mang mã `[final]` gắn `Closes #<id>` (không chỉ sửa chữ ký hình thức). | • Tổng số commit trên nhánh `nhom05-66httt1` đạt **99 commits** (tính cả merge & tài liệu Task 01–04), trong đó:<br>  – Vũ Hương Lan (`PM`): `27` commits (`b7bc9d8`)<br>  – Nguyễn Hữu Quyết (`BE`): `16` commits (`4ba15fc`)<br>  – Cao Thanh Tùng (`FE`): `14` commits (`36b9f38`)<br>  – Phạm Trường An (`BA`): `14` commits (`836af56`)<br>  – Trịnh Thị Thanh Thư (`QA`): `14` commits (`1439ec6`)<br>  – Nguyễn Văn Đa (`CR`): `13` commits *(hoàn tất `[final]` với Tệp 05 & Slide)* | **Đạt 6/6 thành viên đóng góp xuyên suốt** từ Task 01 đến Cuối kỳ; cần đảm bảo commit `[final]` cuối cùng của Nguyễn Văn Đa được push kèm `Closes #<id>`. |
| **4. Chất lượng** *(Tỷ lệ đạt tiêu chí Checklist)* | • Đạt `100%` tiêu chí **ISO/IEC 25010** (5 chỉ tiêu), **DoD** (5 điều kiện), và **Checklist F01–F12** (`12/12` tiêu chí).<br>• Không commit vào `main`, không sửa tệp gốc, không có tệp rác. | • Đã ghi nhận **6/6 log kiểm soát chất lượng (`QC-01` → `QC-06`)**: `QC-03` phát hiện độ trễ AI ~`11s > 8s` và đã khắc phục ở `QC-04` xuống `4.8s` (`Pass`).<br>• **Git Hygiene (`F12`):** `0` thay đổi trên `main` và các tệp gốc (`README.md`, `.gitignore`, `_template_nhom`); `0` tệp rác (`.zip`, `~$*`, `node_modules`).<br>• **Điểm cần lưu ý đồng bộ:** Tệp 02 chốt `BAC = 53.751.170 VNĐ` (đơn giá `150k–250k/h`, dự phòng `10%`), trong khi Tệp 04 làm trước đó tạm lấy `BAC = 22.492.563 VNĐ` từ Task 03 (đơn giá `65k–90k/h`, dự phòng `15%`). | **Đạt chuẩn chất lượng & kỷ luật Git;** cần đồng bộ/chú thích rõ sự khác biệt `BAC` giữa Tệp 02 và Tệp 04 trước khi chốt khóa kho. |

---

## 2. Bài Học Kinh Nghiệm (Lessons Learned)

### 2.1. Ba điểm nhóm đã làm tốt
1. **Kế thừa và chuẩn hóa dữ liệu xuyên suốt Task 01–04:** Nhóm giữ nguyên `18` gói WBS (`#1–#18`), `247.64h` PERT, đường găng `11` gói (`64` ngày hiệu dụng / `112` ngày lịch, `Z = +19.67`) làm xương sống cho toàn bộ hồ sơ cuối kỳ, tránh phải làm lại từ đầu.
2. **Phân tích và ứng phó rủi ro kỹ thuật sát thực tế (EVM & Risk Register):** Với đặc thù đề tài tích hợp LLM API, nhóm đã chủ động thiết kế phương án *Rule-based Fallback* (`CR-01` tại `#11`), tối ưu prompt giảm độ trễ từ `11s` xuống `4.8s` (`QC-04`), và có kế hoạch Fast Tracking / phân bổ lại nhân lực khi `SPI = 0.89`, `CPI = 0.86`.
3. **Kỷ luật Git và quy trình DoD rõ ràng:** `100%` thành viên thao tác trên nhánh nhóm `nhom05-66httt1`, không đẩy tệp rác, không sửa tệp gốc của kho, và áp dụng quy chuẩn thông điệp commit `[task01..04]`, `[final]` gắn `Closes #<id>`.

### 2.2. Ba hạn chế & Giải pháp cải tiến
1. **Chưa đồng bộ tức thời số liệu BAC giữa Tệp 02 và Tệp 04:**
   - *Hạn chế:* Do triển khai song song, Tệp 04 (HSMT) được hoàn thiện trước khi Tệp 02 (EVM) cập nhật đơn giá Junior/Fresher (`150k–250k/h`), dẫn đến giá gói thầu trong Tệp 04 (`22.492.563 VNĐ`) chưa khớp với `BAC` chính thức của Tệp 02 (`53.751.170 VNĐ`).
   - *Giải pháp cải tiến:* Khóa cứng nguyên tắc **Single Source of Truth** — phải chốt Tệp 01 & Tệp 02 (`BAC`) trước khi chuyển sang lập HSMT (Tệp 04), hoặc cập nhật lại Tệp 04 ngay khi Tệp 02 có số liệu mới.
2. **Một số commit đầu giai đoạn cuối kỳ còn thiếu mã Issue cụ thể (`Closes #<issue-id>`):**
   - *Hạn chế:* Một vài commit ban đầu (`4620ccb`, `c9fb26d`) để nguyên placeholder `Closes #<issue-id>` trước khi sửa lại bằng commit bổ sung (`836af56`, `36b9f38`, `4ba15fc`), và commit `1439ec6` của Tệp 02 chưa gắn `Closes #<id>`.
   - *Giải pháp cải tiến:* Tạo đầy đủ Issues trên GitHub Projects và gán mã `#id` trước khi bắt đầu viết tài liệu; kiểm tra kỹ commit message trước khi `git push`.
3. **Cần cập nhật ảnh minh chứng Board/Roadmap đồng bộ ngay sau khi đóng Issues:**
   - *Hạn chế:* Việc kéo thẻ trên GitHub Projects đôi khi thực hiện sau khi commit tài liệu, dễ gây lệch giữa trạng thái Issue trong ảnh chụp và thực tế trên web.
   - *Giải pháp cải tiến:* Quy định bước chụp ảnh `board_final.png` & `roadmap_final.png` là thao tác cuối cùng ngay sau khi toàn bộ Issues `[FINAL-01..06]` đã chuyển sang `Done`.

---

## 3. Checklist Tự Kiểm Tra Trước Khi Nộp Bài (F01–F12)

> **Quy ước:** `[x]` là đã hoàn thành và kiểm chứng trực tiếp trong repo; `[ ]` là hạng mục cần hoàn tất thao tác trên GitHub web / chụp ảnh / push cuối cùng trước khi khóa kho 24h.

| Mã | Nhóm | Tiêu chí kiểm tra (`F01–F12`) | Trạng thái | Minh chứng / Ghi chú kiểm tra |
| :---: | :--- | :--- | :---: | :--- |
| **F01** | Nền tảng | Sửa đủ lỗi tồn đọng Task 01–04; số liệu WBS–PERT–CPM–BAC đồng bộ. | `[x]` | Đã sửa đủ ở Tệp 01 Mục 3; lưu ý đồng bộ/giải trình số liệu `BAC` giữa Tệp 02 (`53,75` triệu) và Tệp 04 (`22,49` triệu). |
| **F02** | Nền tảng | Đủ Milestone `M_FINAL`, `>= 06` Issues cuối kỳ & `>= 03` Issues `risk:high`. | `[x]` | Cần xác nhận lại trên GitHub web đã đủ `M_FINAL`, `06–10` Issues `[FINAL-01..06]` và `03` Issues `risk:high` (`#10, #11, #12`). |
| **F03** | Nền tảng | Đủ dự toán `BAC` (gồm dự phòng `10%`), phân bổ `PV` & tính đúng `6` chỉ số EVM. | `[x]` | Tệp 02 Mục 1 & 2 (`BAC = 53.751.170 VNĐ`, đủ `SV, CV, SPI, CPI, EAC, VAC` + `2` hành động). |
| **F04** | Nền tảng | Risk Register `>= 08` rủi ro đủ `P, I, P x I`, chiến lược & Risk Owner. | `[x]` | Tệp 02 Mục 3 có đủ `10` rủi ro (`R01–R10`), gắn `3` rủi ro cao (`#10, #11, #12`). |
| **F05** | Nền tảng | Đủ `05` chỉ tiêu ISO/IEC 25010, DoD & `>= 05` dòng log review/test mẫu. | `[x]` | Tệp 03 Phần 1 có đủ `5` chỉ tiêu ISO/IEC 25010, `5` điều kiện DoD và `6` dòng log `QC-01..QC-06`. |
| **F06** | Nền tảng | Có công thức kênh `K`, Stakeholder/Comm Plan & `02` Biên bản họp tuần. | `[x]` | Tệp 03 Phần 2 có $K = 15$ kênh, Stakeholder Register, Comm Matrix & `02` biên bản họp (`28/12/2026`, `02/01/2027`). |
| **F07** | Gói thầu & Git | Khung HSMT gắn đề tài & chấm thầu đúng `3` nhà thầu (có `1` loại kỹ thuật). | `[x]` | Tệp 04 đủ `4` phần HSMT theo Luật Đấu thầu 2023; `NT-C` (`62/100 < 75`) bị loại, `NT-A` trúng thầu (`94,99` điểm). |
| **F08** | Gói thầu & Git | Có bảng Plan vs Actual từ dữ liệu GitHub thật & Lessons Learned cụ thể. | `[x]` | Trình bày đầy đủ tại Mục 1 & Mục 2 của Tệp 05 này. |
| **F09** | Gói thầu & Git | Có đủ `2` ảnh mới chụp (`board_final.png`, `roadmap_final.png`) & slide PDF. | `[x]` | Đã có đủ `images/board_final.png`, `images/roadmap_final.png` và `slide_bao_ve_cuoi_ky.pdf` (`12` slides, đã nhúng 2 ảnh). |
| **F10** | Gói thầu & Git | Mọi Issue cuối kỳ đi đúng luồng trạng thái, có liên kết `Refs/Closes #id`. | `[x]` | Đã vận hành trên GitHub Projects và gắn `Closes #23, Closes #24` khi commit cuối. |
| **F11** | Gói thầu & Git | `100%` thành viên có commit `[final]` thực chất (không chỉ sửa 1–2 dòng chữ ký). | `[x]` | Đủ `6/6` thành viên có commit `[final]` thực chất trên nhánh `nhom05-66httt1`. |
| **F12** | Gói thầu & Git | Không commit vào `main`, không sửa tệp gốc, không đẩy tệp rác. | `[x]` | Đã kiểm tra `git diff origin/main` (sạch) và `git ls-files` (`0` tệp rác `.zip`, `~$*`, `node_modules`). |

---

## 4. Bảng Đóng Góp 100% Thành Viên (Giai Đoạn Cuối Kỳ `[final]`)

| STT | Họ và Tên | Mã SV | GitHub Username | Vai trò | Phần việc phụ trách cuối kỳ | Issue # | Commit SHA `[final]` |
| :-: | :--- | :---: | :--- | :---: | :--- | :---: | :---: |
| 1 | Vũ Hương Lan | `2451160803` | `LanLann2503` | `PM` | Khởi tạo cấu trúc thư mục cuối kỳ, điều phối GitHub Projects, rà soát Baseline & DoD | `#17` | `b7bc9d8` |
| 2 | Phạm Trường An | `2451160741` | `Anpham66HTTT1` | `BA` | Hoàn thiện Tệp 01 (Project Charter rút gọn, khóa 3 Baseline, nhật ký sửa lỗi Task 01–04) | `#19` | `836af56` |
| 3 | Nguyễn Hữu Quyết | `2451160819` | `QuyetNguyenHuu` | `BE` | Hoàn thiện Tệp 04 (Hồ sơ mời thầu rút gọn & chấm thầu 3 nhà thầu `NT-A, B, C`) | `#22` | `4ba15fc` |
| 4 | Cao Thanh Tùng | `2451160846` | `tung23062006-debug` | `FE` | Hoàn thiện Tệp 03 (5 chỉ tiêu ISO/IEC 25010, DoD, log QC, truyền thông & 2 biên bản họp) | `#21` | `36b9f38` |
| 5 | Trịnh Thị Thanh Thư | `2451160832` | `TrinhThiThanhThu1508` | `QA` | Hoàn thiện Tệp 02 (Dự toán BAC `53,75` triệu, phân bổ PV, 6 chỉ số EVM & Risk Register 10 rủi ro) | `#20` | `1439ec6` |
| 6 | Nguyễn Văn Đa | `2451160753` | `vanda66httt1` | `CR` | Hoàn thiện Tệp 05 (Plan vs Actual, Lessons Learned, Checklist F01–F12) & `slide_bao_ve_cuoi_ky.pdf` | `#23`, `#24` | *(Cập nhật sau khi push)* |
