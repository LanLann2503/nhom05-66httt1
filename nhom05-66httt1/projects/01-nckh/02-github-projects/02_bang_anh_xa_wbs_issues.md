# 02. Bảng Ma Trận Truy Vết WBS Cấp 3 Sang GitHub Issues (`nhom05-66httt1`)

## 1. Thông Tin Chung Và Phạm Vi Đối Chiếu

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Kho lưu trữ Fork & Tab Issues:** `https://github.com/LanLann2503/nhom05-66httt1/issues`
- **Người phụ trách lập ma trận:** Phạm Trường An (`2451160741` — `Anpham66HTTT1`)
- **Tài liệu đầu vào đối chiếu:**
  - Cây WBS 3 cấp & Từ điển WBS (`../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`)
  - Tuyên bố phạm vi (`../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`)
  - Ma trận RACI (`../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`)
  - Cấu hình GitHub Projects (`./01_ke_hoach_va_cau_hinh_github_projects.md`)
  - Bảng ước lượng PERT & Cân bằng tải (`../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`, `../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`)

---

## 2. Bảng Ma Trận Truy Vết 100% WBS Cấp 3 Sang GitHub Issues

> **Ghi chú đồng bộ:**
> - Toàn bộ **18/18 gói công việc WBS Cấp 3** (`1.1.1` – `1.6.3`) đều được ánh xạ 1-1 sang 18 GitHub Issues (`#1` – `#18`) trên kho `LanLann2503/nhom05-66httt1`.
> - Giá trị `Estimate` hiển thị theo kết quả PERT `E` đã cập nhật đồng bộ với Nhiệm vụ 03 (kèm giá trị ước lượng sơ bộ Task 02 trong ngoặc để thuận tiện truy vết).
> - Cột `Trạng thái` phản ánh trạng thái thực tế của GitHub Issues (`Closed` / `Open`) tại thời điểm rà soát `14/12/2026`.

| Mã WBS | Tên gói công việc | Mã & Link Issue (`#id`) | Milestone | Người thực hiện (`R` - GitHub Username) | Estimate | Start Date | Target Date | Phụ thuộc (`Depends on`) | Trạng thái |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | [#1](https://github.com/LanLann2503/nhom05-66httt1/issues/1) | `M1.1 - Khoi tao va Quan ly du an` | Phạm Trường An (`Anpham66HTTT1`) *(A/hỗ trợ: `LanLann2503`)* | `8.33h` *(sơ bộ: 14h)* | `2026-12-07` | `2026-12-20` | Không *(Khởi đầu dự án)* | `Closed` *(Done)* |
| **1.1.2** | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | [#2](https://github.com/LanLann2503/nhom05-66httt1/issues/2) | `M1.1 - Khoi tao va Quan ly du an` | Nguyễn Văn Đa (`vanda66httt1`) *(A/hỗ trợ: `LanLann2503`)* | `10.33h` *(sơ bộ: 16h)* | `2026-12-07` | `2026-12-20` | `Depends on #1` | `Closed` *(Done)* |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro | [#3](https://github.com/LanLann2503/nhom05-66httt1/issues/3) | `M1.1 - Khoi tao va Quan ly du an` | Nguyễn Văn Đa (`vanda66httt1`), Vũ Hương Lan (`LanLann2503`) | `14.00h` *(sơ bộ: 36h)* | `2026-12-07` | `2027-03-28` | `Depends on #1, #2` | `Open` *(In Progress)* |
| **1.2.1** | Khảo sát nhu cầu lập kế hoạch học tập của sinh viên và tổng quan nghiên cứu | [#4](https://github.com/LanLann2503/nhom05-66httt1/issues/4) | `M1.2 - Khao sat va Phan tich yeu cau` | Phạm Trường An (`Anpham66HTTT1`) *(hỗ trợ: `vanda66httt1`)* | `12.00h` *(sơ bộ: 20h)* | `2026-12-14` | `2026-12-27` | `Depends on #1` | `Open` *(In Progress)* |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | [#5](https://github.com/LanLann2503/nhom05-66httt1/issues/5) | `M1.2 - Khao sat va Phan tich yeu cau` | Phạm Trường An (`Anpham66HTTT1`) *(hỗ trợ: `LanLann2503`)* | `8.33h` *(sơ bộ: 16h)* | `2026-12-28` | `2027-01-10` | `Depends on #4` | `Open` *(Ready / Backlog)* |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | [#6](https://github.com/LanLann2503/nhom05-66httt1/issues/6) | `M1.2 - Khao sat va Phan tich yeu cau` | Phạm Trường An (`Anpham66HTTT1`) *(hỗ trợ: `vanda66httt1`)* | `14.33h` *(sơ bộ: 24h)* | `2027-01-04` | `2027-01-24` | `Depends on #4, #5` | `Open` *(Backlog)* |
| **1.3.1** | Thiết kế kiến trúc tổng thể hệ thống và thiết kế giao diện (UI/UX) | [#7](https://github.com/LanLann2503/nhom05-66httt1/issues/7) | `M1.3 - Thiet ke he thong va Mo hinh AI` | Cao Thanh Tùng (`tung23062006-debug`) *(hỗ trợ: `Anpham66HTTT1`)* | `16.33h` *(sơ bộ: 28h)* | `2027-01-11` | `2027-02-07` | `Depends on #5, #6` | `Open` *(Backlog)* |
| **1.3.2** | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | [#8](https://github.com/LanLann2503/nhom05-66httt1/issues/8) | `M1.3 - Thiet ke he thong va Mo hinh AI` | Nguyễn Hữu Quyết (`QuyetNguyenHuu`) *(hỗ trợ: `Anpham66HTTT1`)* | `10.33h` *(sơ bộ: 20h)* | `2027-01-11` | `2027-01-31` | `Depends on #5, #6` | `Open` *(Backlog)* |
| **1.3.3** | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | [#9](https://github.com/LanLann2503/nhom05-66httt1/issues/9) | `M1.3 - Thiet ke he thong va Mo hinh AI` | Nguyễn Hữu Quyết (`QuyetNguyenHuu`) *(hỗ trợ: `LanLann2503`, `Anpham66HTTT1`)* | `15.00h` *(sơ bộ: 28h)* | `2027-01-18` | `2027-02-07` | `Depends on #6, #8` | `Open` *(Backlog)* |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu học tập | [#10](https://github.com/LanLann2503/nhom05-66httt1/issues/10) | `M1.4 - Phat trien ung dung va Tich hop AI` | Nguyễn Hữu Quyết (`QuyetNguyenHuu`) *(hỗ trợ: `LanLann2503`, `tung23062006-debug`)* | `22.33h` *(sơ bộ: 43h)* | `2027-02-01` | `2027-02-28` | `Depends on #7, #8` | `Open` *(Backlog)* |
| **1.4.2** | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | [#11](https://github.com/LanLann2503/nhom05-66httt1/issues/11) | `M1.4 - Phat trien ung dung va Tich hop AI` | Nguyễn Hữu Quyết (`QuyetNguyenHuu`) *(hỗ trợ: `LanLann2503`, `TrinhThiThanhThu1508`)* | `21.00h` *(sơ bộ: 46h)* | `2027-02-08` | `2027-03-14` | `Depends on #9, #10` | `Open` *(Backlog)* |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp giao diện với API | [#12](https://github.com/LanLann2503/nhom05-66httt1/issues/12) | `M1.4 - Phat trien ung dung va Tich hop AI` | Cao Thanh Tùng (`tung23062006-debug`) *(hỗ trợ: `LanLann2503`)* | `25.00h` *(sơ bộ: 44h)* | `2027-02-08` | `2027-03-14` | `Depends on #7, #10` | `Open` *(Backlog)* |
| **1.5.1** | Lập kế hoạch kiểm thử và xây dựng bộ Test Case | [#13](https://github.com/LanLann2503/nhom05-66httt1/issues/13) | `M1.5 - Kiem thu va Danh gia he thong` | Trịnh Thị Thanh Thư (`TrinhThiThanhThu1508`) *(hỗ trợ: `Anpham66HTTT1`)* | `8.33h` *(sơ bộ: 19h)* | `2027-01-25` | `2027-02-14` | `Depends on #6` | `Open` *(Backlog)* |
| **1.5.2** | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI | [#14](https://github.com/LanLann2503/nhom05-66httt1/issues/14) | `M1.5 - Kiem thu va Danh gia he thong` | Trịnh Thị Thanh Thư (`TrinhThiThanhThu1508`) *(hỗ trợ: `QuyetNguyenHuu`, `tung23062006-debug`)* | `14.67h` *(sơ bộ: 32h)* | `2027-02-22` | `2027-03-14` | `Depends on #10, #11, #12, #13` | `Open` *(Backlog)* |
| **1.5.3** | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi | [#15](https://github.com/LanLann2503/nhom05-66httt1/issues/15) | `M1.5 - Kiem thu va Danh gia he thong` | Trịnh Thị Thanh Thư (`TrinhThiThanhThu1508`) *(hỗ trợ: `Anpham66HTTT1`, `vanda66httt1`)* | `12.67h` *(sơ bộ: 30h)* | `2027-03-15` | `2027-03-28` | `Depends on #11, #12, #14` | `Open` *(Backlog)* |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | [#16](https://github.com/LanLann2503/nhom05-66httt1/issues/16) | `M1.6 - Trien khai Demo va Bao cao NCKH` | Nguyễn Hữu Quyết (`QuyetNguyenHuu`), Cao Thanh Tùng (`tung23062006-debug`) | `10.00h` *(sơ bộ: 20h)* | `2027-03-15` | `2027-03-28` | `Depends on #14, #15` | `Open` *(Backlog)* |
| **1.6.2** | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng | [#17](https://github.com/LanLann2503/nhom05-66httt1/issues/17) | `M1.6 - Trien khai Demo va Bao cao NCKH` | Nguyễn Văn Đa (`vanda66httt1`) *(hỗ trợ: `LanLann2503`)* | `16.33h` *(sơ bộ: 38h)* | `2027-01-25` | `2027-03-28` | `Depends on #6, #15` | `Open` *(Backlog)* |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu dự án | [#18](https://github.com/LanLann2503/nhom05-66httt1/issues/18) | `M1.6 - Trien khai Demo va Bao cao NCKH` | Phạm Trường An (`Anpham66HTTT1`), Nguyễn Văn Đa (`vanda66httt1`) | `8.33h` *(sơ bộ: 18h)* | `2027-03-15` | `2027-03-28` | `Depends on #16, #17` | `Open` *(Backlog)* |

---

## 3. Kiểm Tra Độ Bao Phủ WBS & Ranh Giới Phạm Vi

| Chỉ tiêu kiểm tra | Kết quả thực tế | Đối chiếu xác nhận |
| :--- | :---: | :--- |
| **Độ bao phủ WBS Cấp 2 (Milestones)** | `6 / 6` (`100%`) | Đủ 6 Milestones `M1.1` – `M1.6` trên kho `LanLann2503/nhom05-66httt1` |
| **Độ bao phủ WBS Cấp 3 (Issues)** | `18 / 18` (`100%`) | Ánh xạ 1-1 từ `1.1.1` – `1.6.3` sang `#1` – `#18` |
| **Hạng mục Out-of-Scope lọt vào Issues** | `0` (`Đạt`) | Không tạo Issue cho SIS/LMS trường, mobile native iOS/Android, chấm bài tự động, thanh toán thương mại |
| **Độ bao phủ phân công thành viên** | `6 / 6` (`100%`) | Tất cả 6 tài khoản trong `danhsachnhom.md` đều có Issue được gán |
| **Tổng nỗ lực ước lượng trên bảng** | `247.67h` *(làm tròn từng dòng: `247.64h`; sơ bộ Task 02: `492h`)* | Khớp 100% với bảng PERT `02_bang_uoc_luong_pert_wbs.md` và `01_ke_hoach_va_cau_hinh_github_projects.md` |
