# 04. Checklist Kiểm Tra Lịch Biểu & Nhật Ký Đối Chiếu (Task 04)

## 1. Thông Tin Chung

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Kho Fork (URL):** `https://github.com/LanLann2503/nhom05-66httt1` (nhánh: `nhom05-66httt1`)
- **GitHub Project (Public):** `https://github.com/users/LanLann2503/projects/11`
- **Ngày bắt đầu dự án (Ngày 0):** `2026-12-07`
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-03-28` (`112` ngày lịch — `16` tuần dương lịch, gồm `12` tuần hiệu dụng + `4` tuần thi/nghỉ Tết)
- **Người thực hiện rà soát & lập checklist:** Phạm Trường An (`2451160741` — `Anpham66HTTT1`)
- **Ngày kiểm tra:** `21/12/2026`

---

## 2. Kiểm Tra Cấu Trúc Thư Mục Nộp Bài (Bước 9.1)

| STT | Tệp / Thư mục trong `04-lich-bieu-va-duong-gang/` | Trạng thái hiện tại | Ghi chú |
| :-: | :--- | :---: | :--- |
| 1 | `01_quan_he_phu_thuoc_va_thoi_luong.md` | `[x]` Đã có | Hoàn thành quy đổi Effort → Duration & bảng PDM (`efb1468`) |
| 2 | `02_mang_cong_viec_va_duong_gang_cpm.md` | `[x]` Đã có | Hoàn thành bảng CPM, Mermaid PDM & Z-score (`c7a152a`) |
| 3 | `03_bieu_do_gantt_va_toi_uu_tien_do.md` | `[x]` Đã có | Hoàn thành giả lập trễ 7d, nén tiến độ & Mermaid Gantt (`d76a6ff`) |
| 4 | `04_checklist_kiem_tra_lich_bieu.md` | `[x]` Đã có | Tệp tự kiểm tra 15 tiêu chí `S01–S15` & nhật ký đối chiếu |
| 5 | `images/roadmap_baseline.png` | `[ ]` **Chưa có** | Cần chụp màn hình Roadmap View trên GitHub Projects sau khi gắn nhãn `critical-path` |

---

## 3. Bảng Tự Kiểm Tra 15 Tiêu Chí (`S01 – S15`) (Bước 9.2)

> **Quy ước:** Đánh dấu `[x]` đối với các tiêu chí đã hoàn tất và khớp số liệu thực tế; giữ `[ ]` đối với các hạng mục còn thiếu minh chứng thực tế trên GitHub/repo để nhóm bổ sung trước khi chốt nộp bài.

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :-: | :--- |
| **S01** | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | `[x]` | Đủ `18/18` gói (`1.1.1`–`1.6.3`) tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.3) và `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.1); khớp 100% `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`; không chứa hạng mục Out-of-Scope (`SIS/LMS`, mobile native, chấm bài tự động, thanh toán). |
| **S02** | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian). | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1–1.3) dùng đúng công thức $D_{\text{tuần}} = E / \sum(\text{Giờ khả dụng/tuần})$ với `Focus Factor = 0.75` (từ `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md`) và $D = \lceil D_{\text{tuần}} \times 7 \rceil$. |
| **S03** | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | `[x]` | `01_` (Mục 1.1 & cột `Trùng thi/lễ?` ở Mục 1.3) khai báo rõ Tuần 5–6 (thi học kỳ: `4.50 h/tuần`), Tuần 9–10 (nghỉ Tết: `3.50 h/tuần`), Tuần 15–16 (thi/bảo vệ: `5.00 h/tuần`); `03_` (Mục 3.1–3.2) giãn `64` ngày hiệu dụng thành `112` ngày dương lịch (`2026-12-07` → `2027-03-28`). |
| **S04** | Mọi quan hệ PDM (`FS/SS/FF/SF`, `Lead/Lag`) có giải trình kỹ thuật; là DAG (không vòng lặp, không nút mồ côi). | `[x]` | `01_` (Mục 2.1 & 2.2) khai báo đầy đủ Predecessors, loại quan hệ (`FS`, `SS+2d`, `SS+3d`, `FF`) và cột `Lý do phụ thuộc kỹ thuật` cho `18/18` gói; luồng đi một chiều `1.1 → 1.6`, không vòng lặp, mọi nút trừ `1.1.1` có Predecessor và mọi nút trừ `1.6.3` có Successor. |
| **S05** | Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc. | `[x]` | Đã đối chiếu kiểm tra toàn bộ `18/18` dòng ở `02_` (Mục 2.1): $ES_i = \max(\text{điều kiện Predecessor})$, $EF_i = ES_i + D_i$ chính xác từ `1.1.1` (`ES=0, EF=4`) đến `1.6.3` (`ES=59, EF=64`); $T_{\text{dự án}} = 64$ ngày. |
| **S06** | Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc. | `[x]` | Đã đối chiếu kiểm tra ngược từ $LF_{1.6.3} = 64$ về $LS_{1.1.1} = 0$ tại `02_` (Mục 2.1): $LF_i = \min(\text{điều kiện Successor})$, $LS_i = LF_i - D_i$ đúng 100% trên cả `18/18` gói (kể cả ràng buộc `SS+2d` ở `1.1.2`, `1.3.2`, `1.4.1`, `SS+3d` ở `1.4.1` và `FF` ở `1.1.3`, `1.5.3`). |
| **S07** | Tính đúng Total Float (`TF`) và Free Float (`FF`); thỏa $0 \le FF \le TF$ ở mọi gói. | `[x]` | Mọi dòng trong `02_` (Mục 2.1) đều thỏa `TF = LS - ES = LF - EF >= 0` và $0 \le FF \le TF$. *(Lưu ý kỹ thuật nhỏ: ở gói `1.3.2`, bảng `02_` ghi `FF = 3` tính theo `1.4.1` FS, nếu xét cả ràng buộc `1.3.3` `SS+2d` thì `FF(1.3.2) = min(23 - 2 - 21, 29 - 26) = 0`; vẫn thỏa $0 \le FF \le 3$ và không đổi Đường găng.)* |
| **S08** | Xác định đúng Đường găng ($TF = 0$) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | `[x]` | `02_` (Mục 3.1 & 3.2) xác định đúng `11` gói trên Đường găng `CP1`: `1.1.1 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.4.1 → 1.4.3 → 1.5.2 → 1.5.3 → 1.6.1 → 1.6.3` (`D_CP = 64` ngày, `TF = 0`), tô nổi bật bằng `:::crit` (`#FEF2F2` / `#B91C1C`) trên sơ đồ `flowchart LR`. |
| **S09** | Tính đúng $D_{CP}$, $\sigma_{CP} = \sqrt{\sum \sigma_{D,i}^2}$ trên CP và xác suất $P(X \le T_{\text{mục tiêu}})$ qua Z-score. | `[x]` | `02_` (Mục 4.1 & 4.2) chỉ cộng phương sai của `11` gói thuộc Đường găng: $\sum \sigma_{D,i}^2 = 5.95\text{ ngày}^2$, $\sigma_{CP} = \sqrt{5.95} = 2.44\text{ ngày}$, $Z = (112 - 64) / 2.44 = +19.67$, $P(X \le 112) > 99.99\%$ (`Đạt chuẩn >= 85%`). |
| **S10** | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | `[x]` | `03_` (Mục 3.1 & 3.2) có đủ `18` thanh Gantt (`w111`–`w163`), `Start Date`/`Target Date` khớp `02-github-projects/`, và gắn `:crit` cho đúng `11` gói Đường găng (`TF = 0`). |
| **S11** | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | `[x]` | `03_` (Mục 2.1–2.3) giả lập trễ `7` ngày ở gói găng `1.4.3` ($\sigma_E = 3.00\text{h}$ lớn nhất trên CP), kết hợp **Fast Tracking** (`1.4.3` & `1.5.2`: `-4` ngày) + **Crashing** (`BE` `+4h`, `BA` `+3h`, `PM` `+3h` ở `1.4.3` & `1.6.1`: `-3` ngày), phân tích rủi ro rework, kiểm tra ngược Utilization (`42.83% – 56.84%`, không ai `> 100%`) và xác nhận không phát sinh CP mới vượt `112` ngày. |
| **S12** | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | `[x]` | Toàn bộ `18` gói nằm trong khung `2026-12-07` → `2027-03-28` (`112` ngày), khớp 6 mốc `M1.1` (`2026-12-20`), `M1.2` (`2027-01-24`), `M1.3` (`2027-02-07`), `M1.4` (`2027-03-14`), `M1.5` (`2027-03-28`), `M1.6` (`2027-03-28`) tại `03_` (Mục 3.2). |
| **S13** | 100% Issues trên GitHub Projects khớp `Start/Target Date` với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | `[ ]` | **Chưa hoàn tất phần GitHub UI & ảnh:** `Start/Target Date` của `#1`–`#18` đã khớp Baseline, nhưng kiểm tra thực tế trên `LanLann2503/nhom05-66httt1` chưa có label `critical-path` (`#B60205`) cho `11` Issues đường găng (`#1,#4,#5,#6,#7,#10,#12,#14,#15,#16,#18`) và chưa có tệp `images/roadmap_baseline.png` (2 mục trong `03_` Mục 4.1 vẫn đang `[ ]`). |
| **S14** | 100% thành viên tham gia xây dựng/rà soát lịch biểu của mình và có ít nhất `01` commit mang mã `[task04]`. | `[ ]` | **Đang hoàn thiện (`5/6` thành viên):** Đã có commit `[task04]` từ `LanLann2503` (`005abdc`), `TungCao` (`efb1468`), `QuyetNguyenHuu` (`c7a152a`), `Thanh Thư` (`d76a6ff`), `AnPham` (commit tệp `04_` này); còn **Nguyễn Văn Đa (`vanda66httt1`)** cần bổ sung tối thiểu `01` commit `[task04]` trước khi nộp. |
| **S15** | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, `zip`, `build`). | `[x]` | Kiểm tra `origin/main` chỉ có commit gốc `c295a41`; `git diff origin/main -- README.md .gitignore _template_nhom` không có thay đổi; `git ls-files` không chứa tệp tạm/nén/thư viện rác. |

---

## 4. Nhật Ký Đối Chiếu & Việc Cần Làm Trước Khi Nộp

### 4.1. Kết quả đối chiếu chéo giữa `01_`, `02_`, `03_` và GitHub
1. **Tính nhất quán dữ liệu giữa 3 tệp:**
   - Số lượng gói công việc (`18` gói), `Effort E` (`247.67h`), quỹ giờ khả dụng (`01_` Task 03), `Duration` quy đổi (`01_`), `ES/EF/LS/LF/TF` (`02_`) và ngày `Start/Target Date` trên Mermaid Gantt (`03_`) khớp nhau **100%**.
   - **Lưu ý nhỏ để thống nhất khi bảo vệ vấn đáp:** Trong `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.1), gói `1.3.2` ghi `FF = 3` (tính theo gói nối tiếp `1.4.1` FS). Khi xét đầy đủ cả gói nối tiếp `1.3.3` có quan hệ `SS+2d` ($ES_{1.3.3} = 23$, $ES_{1.3.2} = 21$, $\text{Lag} = 2$), giá trị chặt chẽ là $FF_{1.3.2} = \min(23 - 2 - 21,\; 29 - 26) = 0$. Điều này không ảnh hưởng đến Đường găng hay $D_{CP} = 64$ ngày.
2. **Các hạng mục bắt buộc hoàn tất trước khi chốt Task 04:**
   - **[S13 — GitHub Labels & Ảnh Roadmap]:** Tạo nhãn `critical-path` màu `#B60205` trên kho `LanLann2503/nhom05-66httt1`, gắn cho đủ `11` Issues đường găng (`#1, #4, #5, #6, #7, #10, #12, #14, #15, #16, #18`), chụp màn hình Roadmap View lưu vào `04-lich-bieu-va-duong-gang/images/roadmap_baseline.png`, nhúng hiển thị trong `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 4.1) và tick `[x]` ở `S13`.
   - **[S14 — Commit cá nhân]:** Thành viên **Nguyễn Văn Đa (`vanda66httt1`)** thực hiện tối thiểu `01` commit mang mã `[task04]` (ví dụ cập nhật nhật ký đối chiếu/ảnh Roadmap và cập nhật bảng `4.2` dưới đây) để đạt `6/6` thành viên.

### 4.2. Bảng danh sách commit cá nhân Task 04 (Bước 10.3 — 100% thành viên)

| STT | Họ và tên thành viên | GitHub username | Có `[task04]`? | Thông điệp commit | Commit SHA / Ghi chú |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 1 | Vũ Hương Lan (`PM`) | `LanLann2503` | `[x]` | `docs(nhom05-66httt1): [task04] khoi tao cau truc thu muc lich bieu va duong gang` | `005abdc` |
| 2 | Phạm Trường An (`BA`) | `Anpham66HTTT1` | `[x]` | `docs(nhom05-66httt1): [task04] hoan thien checklist kiem tra lich bieu va doi chieu S01-S15` | *(Commit tạo tệp `04_` này)* |
| 3 | Nguyễn Hữu Quyết (`BE`) | `QuyetNguyenHuu` | `[x]` | `docs(nhom05-66httt1): [task04] hoan thien mang cong viec PDM, duong gang CPM va Z-score` | `c7a152a` |
| 4 | Cao Thanh Tùng (`FE`) | `tung23062006-debug` | `[x]` | `docs(nhom05-66httt1): [task04] hoan thanh quy doi duration va mang phu thuoc PDM` | `efb1468` |
| 5 | Trịnh Thị Thanh Thư (`QA`) | `TrinhThiThanhThu1508` | `[x]` | `docs (nhom05-66httt1): [task04] 03_bieu_do_gantt_va_toi_uu_tien_do.md` | `d76a6ff` |
| 6 | Nguyễn Văn Đa (`CR`) | `vanda66httt1` | `[ ]` | *(Chờ bổ sung commit `[task04]`)* | *Cần bổ sung trước khi nộp* |

---

## 5. Phiếu Tự Đánh Giá Nghiệm Thu Nhanh (Bước 10.4 — Thang 10.0)

| STT | Hạng mục đánh giá nghiệm thu | Điểm tối đa | Nhóm tự chấm | Ghi chú trạng thái |
| :-: | :--- | :-: | :-: | :--- |
| 1 | Quy đổi Effort → Duration đúng công suất sinh viên & Quan hệ PDM hợp lệ (DAG) | `2.0` | `2.0` | Hoàn thành đầy đủ ở `01_` (`S01–S04` đạt) |
| 2 | Tính đúng CPM (`ES, EF, LS, LF, TF, FF`), xác định Đường găng & sơ đồ Mermaid PDM | `3.0` | `3.0` | Hoàn thành đầy đủ ở `02_` (`S05–S08` đạt) |
| 3 | Phân tích PERT–CPM ($\sigma_{CP}$, Z-score) & Giả lập nén tiến độ (Fast Tracking / Crashing) | `2.0` | `2.0` | Hoàn thành đầy đủ ở `02_` & `03_` (`S09, S11` đạt) |
| 4 | Biểu đồ Mermaid Gantt khớp CPM & Đồng bộ GitHub Roadmap + nhãn `critical-path` | `1.5` | `1.0` | Đạt Gantt (`S10, S12`); còn tạo nhãn `critical-path` & ảnh `roadmap_baseline.png` (`S13`) |
| 5 | Checklist `S01–S15` đầy đủ minh chứng & Kỷ luật Git (`[task04]`, 100% thành viên) | `1.5` | `1.0` | Đạt `S15`; còn `1` commit `[task04]` của Nguyễn Văn Đa & cập nhật lại `S13–S14` |
| | **Tổng điểm Bài thực hành 04 (hiện tại)** | **`10.0`** | **`9.0 / 10.0`** | Đạt `10.0 / 10.0` ngay sau khi hoàn tất mục `S13` và `S14` |
