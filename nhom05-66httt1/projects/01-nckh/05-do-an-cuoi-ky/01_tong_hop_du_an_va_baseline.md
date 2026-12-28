# 01. Tổng Hợp Dự Án, Project Charter Rút Gọn & Khóa Baseline (Task 01–04)

## 1. Project Charter Rút Gọn (Executive Summary)

### 1.1. Thông tin định danh dự án
- **Tên đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA (CSE392):** Đỗ Oanh Cường
- **Kho Fork & Nhánh làm việc:** [`https://github.com/LanLann2503/nhom05-66httt1`](https://github.com/LanLann2503/nhom05-66httt1) (nhánh: `nhom05-66httt1`)
- **GitHub Project Board (Public):** [`https://github.com/users/LanLann2503/projects/11`](https://github.com/users/LanLann2503/projects/11)

### 1.2. Bài toán & Giải pháp đề xuất
- **Bài toán thực tế:** Sinh viên đại học phải tự quản lý nhiều môn học với lịch học cố định, đồ án, bài tập lớn và kỳ thi có thời hạn (deadline) chồng chéo. Các công cụ phổ biến hiện nay (lịch cá nhân, ghi chú, to-do list) chỉ lưu trữ thụ động, khiến sinh viên dễ phân bổ thời gian thiếu khoa học, học dồn cuối kỳ hoặc quá tải khi lịch trình phát sinh thay đổi.
- **Giải pháp đề xuất:** Xây dựng ứng dụng web (MVP) tích hợp Trí tuệ nhân tạo (LLM API + thuật toán kiểm tra ràng buộc/fallback) tiếp nhận thông tin môn học, mục tiêu điểm số, quỹ giờ rảnh và deadline để **tự động lập kế hoạch học tập cá nhân hóa**, chia nhỏ đầu việc và **tái lập lịch thích ứng (*Adaptive Rescheduling*)** khi sinh viên bỏ lỡ hoặc có việc đột xuất.

### 1.3. Ba mục tiêu SMART cốt lõi
1. **Mục tiêu 1 (Khảo sát, Phân tích & Thiết kế):** Hoàn thành khảo sát nhu cầu trên `>= 60` sinh viên, chốt bộ tài liệu đặc tả SRS, thiết kế UI/UX (Figma) và cơ sở dữ liệu chuẩn hóa cho 5 phân hệ chức năng cốt lõi trước ngày **`07/02/2027`** (kết thúc Milestone `M1.3`).
2. **Mục tiêu 2 (Xây dựng & Tích hợp MVP Web + AI):** Phát triển hoàn chỉnh Backend API, Frontend Web và mô-đun AI lập lịch/tái lập lịch đạt tỷ lệ **`0%` trùng lặp với thời khóa biểu cố định** (kèm cơ chế *Rule-based Fallback* khi API vượt hạn mức) trước ngày **`14/03/2027`** (kết thúc Milestone `M1.4`).
3. **Mục tiêu 3 (Kiểm thử UAT, Đóng gói & Báo cáo NCKH):** Thực thi kiểm thử chức năng/tích hợp, tổ chức dùng thử UAT với `10–50` sinh viên mẫu đạt mức độ hài lòng tích cực và hoàn thiện báo cáo tổng kết NCKH, slide bảo vệ, bản Demo trước hạn chót **`28/03/2027`** (`M1.5–M1.6`).

### 1.4. Thành viên & Vai trò dự án
| STT | Họ và Tên | Mã SV | GitHub Username | Vai trò | Phạm vi trách nhiệm chính |
| :-: | :--- | :---: | :--- | :---: | :--- |
| 1 | Vũ Hương Lan | `2451160803` | `LanLann2503` | `PM` | Lập kế hoạch tổng thể, quản trị GitHub Projects, kiểm duyệt PR & điều phối nhóm (`A` trên 18/18 gói) |
| 2 | Phạm Trường An | `2451160741` | `Anpham66HTTT1` | `BA` | Khảo sát nhu cầu, phân tích yêu cầu, viết SRS (`1.1.1`, `1.2.1–1.2.3`) & hỗ trợ thiết kế/slide |
| 3 | Nguyễn Hữu Quyết | `2451160819` | `QuyetNguyenHuu` | `Backend Dev` | Thiết kế CSDL (`1.3.2`), luồng/prompt AI (`1.3.3`), Backend API (`1.4.1`), mô-đun AI (`1.4.2`) & đóng gói Demo |
| 4 | Cao Thanh Tùng | `2451160846` | `tung23062006-debug` | `Frontend Dev` | Thiết kế kiến trúc & UI/UX Figma (`1.3.1`), Frontend Web & tích hợp API (`1.4.3`) & đóng gói Demo |
| 5 | Trịnh Thị Thanh Thư | `2451160832` | `TrinhThiThanhThu1508` | `QA/Tester` | Lập Test Plan, bộ Test Case (`1.5.1`), kiểm thử API/AI (`1.5.2`) & điều phối UAT (`1.5.3`) |
| 6 | Nguyễn Văn Đa | `2451160753` | `vanda66httt1` | `CR` | Quản lý tiến độ, chi phí, nhân lực, rủi ro (`1.1.2`, `1.1.3`), tổng hợp báo cáo NCKH (`1.6.2`) & slide (`1.6.3`) |

### 1.5. Các ràng buộc chính của dự án
- **Thời gian:** Khung thực hiện `16` tuần dương lịch từ `07/12/2026` đến `28/03/2027` (`112` ngày lịch, tương ứng `12` tuần làm việc hiệu dụng + `4` tuần trừ lịch thi học kỳ và nghỉ Tết Nguyên Đán).
- **Nhân lực:** `6` thành viên lớp `66HTTT1` làm việc bán thời gian song song với lịch học/thi, áp dụng hệ số hiệu suất `Focus Factor = 0.75` (tổng quỹ giờ khả dụng `522.0` giờ công).
- **Hạ tầng & Ngân sách:** Tự túc kinh phí sinh viên; ưu tiên nền tảng miễn phí (`Free Tier` của Vercel, Render/Railway, Supabase/Neon, Gemini API) và chạy `localhost` dự phòng; không yêu cầu GPU rời dung lượng cao.
- **Phạm vi & Pháp lý:** Chỉ phát triển Web App (MVP) trong phạm vi NCKH; không kết nối hệ thống SIS/LMS chính thức của trường và ẩn danh hoàn toàn dữ liệu khảo sát sinh viên.

---

## 2. Tóm Tắt 3 Baseline Kế Thừa Từ Task 01 – Task 04

### 2.1. Scope Baseline (Đường cơ sở Phạm vi — Task 01 & Task 02)
- **Độ bao phủ WBS:** `1` dự án Cấp 1 (`1.0`), `6` hạng mục/Milestones Cấp 2 (`M1.1`–`M1.6`) và **`18` gói công việc WBS Cấp 3 (`1.1.1`–`1.6.3`)** thuộc **5 phân hệ chức năng cốt lõi** (Tài khoản & Hồ sơ; Môn học, Lịch & Nhiệm vụ; AI Lập kế hoạch; Thích ứng & Tái lập lịch; Theo dõi, Nhắc nhở & Trợ lý AI).
- **Ánh xạ GitHub Projects:** `18 / 18` gói WBS Cấp 3 được chuyển đổi **1-1** thành **`18` GitHub Issues (`#1`–`#18`)** trên kho `LanLann2503/nhom05-66httt1` kèm `Acceptance Criteria` dạng checklist, `Assignees` khớp RACI và `Depends on`. Hiện tại `#1`, `#2` (`M1.1`) đã hoàn thành (`Closed`), `#3`–`#18` đang ở trạng thái `Open`.
- **Hạng mục Out-of-Scope (loại trừ 100%):** Không tích hợp/ghi dữ liệu vào SIS/LMS nhà trường; không phát triển ứng dụng di động native iOS/Android; không chấm bài tự động, mạng xã hội đa trường hay thanh toán thương mại.
- **Kiểm soát thay đổi phạm vi:** Đã thực hiện và phê duyệt phiếu **`CR-01`** (bổ sung *Rule-based Fallback* tại Issue `#11` / `1.4.2` để dự phòng khi LLM API vượt hạn mức, giữ nguyên 5 phân hệ và các mốc Milestone).

### 2.2. Resource Baseline (Đường cơ sở Nguồn lực — Task 03)
- **Quỹ giờ khả dụng (`Capacity`):** Tổng **`522.0` giờ công** cho `6` thành viên trong `12` tuần hiệu dụng (`Focus Factor = 0.75`, đã trừ lịch học chính khóa và lịch thi).
- **Tổng nỗ lực PERT (`Demand`):** Tổng giờ công kỳ vọng cho `18` gói WBS Cấp 3 là **`247.67` giờ công** *(tổng làm tròn từng dòng: `247.64` giờ)*; tách riêng quỹ dự phòng nỗ lực `15%` (`37.15` giờ) → tổng nỗ lực dự kiến **`284.82` giờ**.
- **Cân bằng tải (`Utilization %` sau điều chỉnh):**
  - Trước điều chỉnh: xuất hiện `8` điểm quá tải cục bộ theo tuần/giai đoạn (`108.87% – 405.50%`), độ lệch tải toàn dự án `68.21%` (`PM = 0%`).
  - Sau điều chỉnh (`Resource Leveling` + `Smoothing` theo khung `16` tuần dương lịch): **`0` thành viên `> 100%`**, đỉnh tải tuần tối đa `90.0%`, tỷ lệ sử dụng toàn dự án của 6 thành viên nằm trong khoảng **`42.21% – 53.51%`** (trung bình `47.44%`), chênh lệch Max–Min giảm xuống **`11.30%`** (đạt chuẩn `<= 20%`):
    - Vũ Hương Lan (`PM`): `37.99h / 90.0h = 42.21%`
    - Phạm Trường An (`BA`): `48.16h / 90.0h = 53.51%`
    - Nguyễn Hữu Quyết (`BE`): `51.66h / 108.0h = 47.83%`
    - Cao Thanh Tùng (`FE`): `44.00h / 90.0h = 48.89%`
    - Trịnh Thị Thanh Thư (`QA`): `30.84h / 72.0h = 42.83%`
    - Nguyễn Văn Đa (`CR`): `34.99h / 72.0h = 48.60%`
- **Chuyển tiếp sang Đồ án Cuối kỳ (`Tệp 02`):** Task 03 đã ước lượng chi phí trực tiếp cơ sở `700.000 VNĐ` (`805.000 VNĐ` gồm dự phòng `15%`) và thử nghiệm đơn giá giả định `65k–90k VNĐ/h`. Sang **Tệp `02_chi_phi_evm_va_rui_ro.md`**, toàn bộ `247.64` giờ `E` được kế thừa giữ nguyên để tính **BAC chính thức** theo khung đơn giá Junior/Fresher IT VN (`150k–250k VNĐ/h`) + hạ tầng/Cloud + **dự phòng `10%`**.

### 2.3. Schedule Baseline (Đường cơ sở Lịch biểu — Task 04)
- **Khung thời gian:** Ngày bắt đầu (Ngày 0) **`07/12/2026`** → Hạn chót mục tiêu ($T_{\text{mục tiêu}}$) **`28/03/2027`** (**`112` ngày dương lịch**).
- **Đường găng (`CP1`, `TF = 0`):** Gồm **`11` gói công việc liên tiếp**:
  `1.1.1 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.4.1 → 1.4.3 → 1.5.2 → 1.5.3 → 1.6.1 → 1.6.3`
- **Tổng thời lượng Đường găng hiệu dụng ($D_{CP}$):** **`64` ngày lịch** (quy đổi từ Effort `E` theo quỹ giờ khả dụng thực tế từng thành viên, giãn qua `4` tuần thi/nghỉ Tết thành `112` ngày dương lịch khớp GitHub Projects Roadmap).
- **Phân tích xác suất PERT–CPM:**
  - Tổng phương sai trên Đường găng: $\sum \sigma_{D,i}^2 = \mathbf{5.95\text{ ngày}^2}$ → Độ lệch chuẩn Đường găng $\sigma_{CP} = \sqrt{5.95} = \mathbf{2.44\text{ ngày}}$.
  - Chỉ số chuẩn hóa: $Z = \dfrac{112 - 64}{2.44} = \mathbf{+19.67}$ → Xác suất hoàn thành đúng hạn $P(X \le 112) > \mathbf{99.99\%}$ *(đạt vượt ngưỡng khuyến nghị `>= 85%`)*.
- **Kịch bản nén tiến độ dự phòng:** Khi giả lập trễ `7` ngày ở gói găng có bất định lớn nhất `1.4.3` ($\sigma_E = 3.00\text{h}$), phương án kết hợp **Fast Tracking** (`1.4.3` & `1.5.2`: `-4` ngày) và **Crashing** (`BE` `+4h`, `BA` `+3h`, `PM` `+3h` tại `1.4.3` & `1.6.1`: `-3` ngày) khôi phục $D_{CP} = 64$ ngày, giữ nguyên hạn chót `28/03/2027` với `Utilization` toàn đội `42.83% – 56.84%` (`0` thành viên vượt `100%`).

| Bảng tóm tắt khóa 3 Baseline | Chỉ số chính đã khóa | Tài liệu gốc kế thừa |
| :--- | :--- | :--- |
| **Scope Baseline** | `6` Milestones (`M1.1–M1.6`), `18/18` gói WBS Cấp 3 (`#1–#18`), `0` Out-of-Scope, `CR-01` Approved | `01-pham-vi-du-an/`, `02-github-projects/` |
| **Resource Baseline** | Capacity `522.0h`, PERT `E = 247.67h` (+`15%` = `284.82h`), Utilization `42.21%–53.51%` (Max–Min `11.30%`) | `03-uoc-luong-nguon-luc/` |
| **Schedule Baseline** | `11` gói Đường găng, $D_{CP} = 64$ ngày hiệu dụng / `112` ngày lịch (`2026-12-07` → `2027-03-28`), $\sigma_{CP} = 2.44\text{d}$, $Z = +19.67$ | `04-lich-bieu-va-duong-gang/`, `README.md` |

---

## 3. Nhật Ký Sửa Lỗi & Khắc Phục Tồn Đọng Task 01 – Task 04

Bảng dưới đây ghi nhận toàn bộ các lỗi/tồn đọng đã được rà soát, phản biện trong quá trình thực hiện từ Task 01 đến Task 04 và **Commit SHA thực tế** đã khắc phục trên nhánh `nhom05-66httt1`:

| Giai đoạn | Vấn đề / Lỗi tồn đọng được phát hiện | Biện pháp khắc phục đã thực hiện | Commit SHA khắc phục | Trạng thái |
| :---: | :--- | :--- | :---: | :---: |
| **Task 01** | Tệp `danhsachnhom.md` bị xung đột merge (`<<<<<<< HEAD`) và còn dữ liệu mẫu; bảng ma trận RACI ở `04_raci_va_kiem_soat_pham_vi.md` bị lệch cột phân công `R` giữa các thành viên. | Giải quyết sạch xung đột merge, điền đủ 100% thông tin thật 6 thành viên, chốt lại mục tiêu/phạm vi In-Scope – Out-of-Scope và sắp xếp lại đúng ma trận RACI. | `5e349f6`, `64d883f`, `aa219a9`, `db440cf`, `f076e2f` | **Đã xử lý** |
| **Task 02** | Thiếu tệp ma trận ánh xạ `02_bang_anh_xa_wbs_issues.md`, thiếu URL Project/Issues/Template trong `01_`, và 4 ảnh minh chứng trong `images/` bị đặt sai đuôi `.png.png`. | Bổ sung đầy đủ URL GitHub Project, Issues, Issue Template; lập bảng ánh xạ 100% `18/18` gói WBS sang `#1–#18`; chuẩn hóa `03_phan_cong_va_can_bang_tai.md` (`CR-01`) và đổi tên đúng 4 ảnh trong `images/`. | `a1d3b19`, `195a476`, `1afa273`, `7daa8be` | **Đã xử lý** |
| **Task 03** | Số liệu giữa `01_`, `02_`, `03_`, `05_` chưa khớp đồng bộ về quy mô 6 thành viên, đơn giá nhân công giả định và mã Issue `#1–#18`; thiếu chi tiết thông số Free Tier & cảnh báo rủi ro. | Đồng bộ 100% số liệu `247.67h` PERT, `522.0h` Capacity, `15%` dự phòng, bảng đơn giá quy đổi cho đủ 6 vai trò; bổ sung chi tiết gói Free Tier/dữ liệu trong `05_` và hoàn thiện Checklist `C01–C15`. | `0041c4d`, `b48b686`, `0195e78` | **Đã xử lý** |
| **Task 04** | Chưa có ảnh minh chứng `images/roadmap_baseline.png`, thiếu 01 commit `[task04]` của thành viên `CR` (`S14`), và biểu đồ Mermaid Gantt trong `README.md` chưa thể hiện đủ cả 2 góc nhìn CPM (`64` ngày) & Roadmap (`112` ngày). | Bổ sung `images/roadmap_baseline.png`, hoàn tất commit `[task04]` của thành viên thứ 6 (`vanda66httt1`) đạt `6/6` thành viên, cập nhật `04_checklist_kiem_tra_lich_bieu.md` (`S01–S15`) và đồng bộ `README.md` với 2 biểu đồ Mermaid Gantt khớp 100% CPM & GitHub Roadmap. | `4443ec9`, `103ea2d`, `770f290`, `87b7aaf`, `be1c4ff`, `97498bb` | **Đã xử lý** |

> **Lưu ý kiểm tra đồng bộ GitHub Projects cho Đồ án Cuối kỳ (`M_FINAL`):**
> - **Gói `1.3.2` trong `02_mang_cong_viec_va_duong_gang_cpm.md`:** Bảng ghi `FF = 3` (xét theo `1.4.1` FS); khi tính chặt chẽ theo cả tiền nhiệm song song `1.3.3` (`SS+2d`), `FF(1.3.2) = min(23 - 2 - 21, 29 - 26) = 0` — không làm thay đổi Đường găng hay $D_{CP} = 64$ ngày.
> - **Cài đặt GitHub Projects cần thực hiện ở Giai đoạn 1 Đồ án Cuối kỳ:** Hiện trên kho `LanLann2503/nhom05-66httt1` chưa có Milestone `M_FINAL - Đồ án Cuối kỳ CSE392`, các nhãn `final-project`, `quality-gate`, `critical-path` (`risk:high` đã có nhưng cần đồng bộ màu/gắn cho `>= 3` Issues rủi ro cao) và bộ `06–10` Issues `[FINAL-01..06]`. Nhóm thực hiện bổ sung trực tiếp trên GitHub Projects để vận hành ở Giai đoạn 2 và chụp mới `images/board_final.png`, `images/roadmap_final.png`.
