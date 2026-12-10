# CHECKLIST KIỂM TRA ƯỚC LƯỢNG NGUỒN LỰC (SELF-AUDIT)

- **Nhóm thực hiện:** `nhom05-66httt1`
- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Nhiệm vụ:** Nhiệm vụ 03 (Task 03) — Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Người rà soát:** Cao Thanh Tùng (MSV: `2451160846`)
- **Ngày kiểm tra:** 09/12/2026

---

## 1. Bảng Tự Kiểm Tra 15 Tiêu Chí (C01 – C15)

> **Hướng dẫn:** Đánh dấu `[x]` khi đã kiểm tra thực tế và xác nhận đạt; ghi rõ **Minh chứng / Vị trí đối chiếu** (tên tệp, mục/bảng cụ thể).

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [ ] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - **Minh chứng / Vị trí đối chiếu:** Đã ước lượng đủ **18/18 gói WBS Cấp 3** (`1.1.1`–`1.6.3`) trong `02_bang_uoc_luong_pert_wbs.md` (Mục 3 & 4). *(Lưu ý: cần điền bổ sung mã `Issue #` thực tế từ GitHub Projects thay cho `#...`).*
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - **Minh chứng / Vị trí đối chiếu:** Đã đưa vào bảng PERT trong `02_bang_uoc_luong_pert_wbs.md`: `1.1.3` (họp nhóm & rủi ro: `14.00h`), `1.5.3` (UAT & sửa lỗi: `12.67h`), `1.6.2` (viết báo cáo NCKH: `16.33h`), `1.6.3` (slide thuyết trình: `8.33h`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - **Minh chứng / Vị trí đối chiếu:** Đối chiếu `01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` với 18 gói trong `02_bang_uoc_luong_pert_wbs.md` (0 hạng mục vi phạm).
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - **Minh chứng / Vị trí đối chiếu:** 4 nhóm RBS trong `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2) và phần ước lượng phi nhân sự, dự toán trong `02_bang_uoc_luong_pert_wbs.md` (Mục 5 & 6), thống nhất đơn vị `person-hours` và `VNĐ`.

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - **Minh chứng / Vị trí đối chiếu:** 18/18 gói trong `02_bang_uoc_luong_pert_wbs.md` (Mục 3) thỏa mãn $O \le M \le P$, tổng nỗ lực cơ sở `247.67` giờ.
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - **Minh chứng / Vị trí đối chiếu:** Cột `Cảnh báo rủi ro` trong `02_bang_uoc_luong_pert_wbs.md` đã gắn cảnh báo **`Cao`** ($\sigma > 2.2$) cho 4 gói: `1.3.3` ($\sigma=2.33$), `1.4.1` ($\sigma=2.33$), `1.4.2` ($\sigma=3.00$), `1.4.3` ($\sigma=3.00$).
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - **Minh chứng / Vị trí đối chiếu:** Cột `Cơ sở ước lượng (Basis of Estimates)` trong `02_bang_uoc_luong_pert_wbs.md` (Mục 3) giải trình cụ thể số trang, số API, số màn hình, số lượng Test Case.
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - **Minh chứng / Vị trí đối chiếu:** Áp dụng `Focus Factor = 0.75` trong `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.1); tách riêng dòng `Quỹ dự phòng rủi ro (15%)` = `37.15` giờ và `75.000 VNĐ` (chi phí trực tiếp) trong `02_bang_uoc_luong_pert_wbs.md` (Mục 4.1 & 6.3).

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - **Minh chứng / Vị trí đối chiếu:** Bảng quỹ giờ khả dụng của 6 thành viên (tổng `522.0` giờ / 12 tuần) trong `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.2 & 4.3).
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - **Minh chứng / Vị trí đối chiếu:** Bảng so sánh Trước & Sau điều chỉnh trong `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.3): `0` thành viên `> 100%`, triệt tiêu 8 điểm quá tải cục bộ (đỉnh tuần tối đa `90.0%`), chênh lệch Max–Min giảm từ `68.21%` xuống **`11.30%`** (đạt `<= 20%`).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - **Minh chứng / Vị trí đối chiếu:** `Skill Matrix` trong `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3) và phân tích `Skill Gap` (Mục 3.1) + `SPOF` (Mục 3.2) trong `03_danh_gia_va_can_bang_nguon_luc.md` (chỉ rõ SPOF ở *LLM API & Prompt Engineering* và giải pháp *Pair Work*, *Backup*).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - **Minh chứng / Vị trí đối chiếu:** Mục 4 trong `03_danh_gia_va_can_bang_nguon_luc.md`: xác nhận laptop `8–16 GB` RAM đáp ứng tốt, dữ liệu khảo sát/giả lập hợp pháp, ngân sách khả thi kèm phương án *Free Tier* & *Rule-based fallback*.

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - **Minh chứng / Vị trí đối chiếu:** Bảng GitHub Projects (Task 02) đã cập nhật `Estimate = E` và `Start Date` / `Target Date` khớp với `02_bang_uoc_luong_pert_wbs.md` và `03_danh_gia_va_can_bang_nguon_luc.md`.
- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - **Minh chứng / Vị trí đối chiếu:** Lịch sử commit trên nhánh `nhom05-66httt1` đối chiếu với `danhsachnhom.md`.
- [ ] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - **Minh chứng / Vị trí đối chiếu:** Kiểm tra `git status` và lịch sử nhánh `nhom05-66httt1` trước khi push.

---

## 2. Tổng Kết Rà Soát

| Nhóm tiêu chí | Số tiêu chí đạt | Tổng số | Ghi chú |
| :--- | :---: | :---: | :--- |
| Nhóm A — Phạm vi và độ bao phủ | `3 / 4` | 4 | Còn `C01` (chờ điền mã `Issue #` vào file `02`) |
| Nhóm B — Phương pháp và độ tin cậy | `4 / 4` | 4 | Đã kiểm tra đủ trên `01`, `02` |
| Nhóm C — Năng lực và cân bằng tải | `4 / 4` | 4 | Đã kiểm tra đủ `C09–C12` trên `01`, `03` |
| Nhóm D — Đồng bộ GitHub & kỷ luật Git | `0 / 3` | 3 | Kiểm tra trước khi nộp bài |
| **TỔNG CỘNG** | **`11 / 15`** | **15** | |

- **Kết luận:** *(Cập nhật thành "Đạt yêu cầu, sẵn sàng nộp" sau khi 15/15 tiêu chí được kiểm tra và đánh dấu `[x]`)*
