# Nhóm 05 - 66HTTT1 (`nhom05-66httt1`)

## 1. Tổng Quan Dự Án
- **Tên đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI (`01-nckh`)
- **Mô tả ngắn gọn:** Ứng dụng web (MVP) tích hợp AI giúp sinh viên quản lý hồ sơ học tập, môn học, lịch học cố định, deadline bài tập/đồ án; tự động lập lịch tự học cá nhân hóa, chia nhỏ nhiệm vụ, tái lập lịch thích ứng (*Adaptive Rescheduling*) và theo dõi tiến độ học tập.
- **GitHub Project Board:** `https://github.com/users/LanLann2503/projects/11`

## 2. Hướng Dẫn Đọc Tài Liệu
- Thông tin thành viên & phân công: [danhsachnhom.md](./danhsachnhom.md)
- Hồ sơ dự án NCKH (`projects/01-nckh/`):
  - Phạm vi dự án, WBS 3 cấp & RACI (Task 01): [01-pham-vi-du-an/](./projects/01-nckh/01-pham-vi-du-an/)
  - Kế hoạch & cấu hình GitHub Projects (Task 02): [02-github-projects/](./projects/01-nckh/02-github-projects/01_ke_hoach_va_cau_hinh_github_projects.md)
  - Ước lượng nguồn lực PERT & cân bằng tải (Task 03): [03-uoc-luong-nguon-luc/](./projects/01-nckh/03-uoc-luong-nguon-luc/)
  - Lịch biểu, mạng PDM, đường găng CPM & Schedule Baseline (Task 04): [04-lich-bieu-va-duong-gang/](./projects/01-nckh/04-lich-bieu-va-duong-gang/)
- Tôn chỉ & phạm vi dự án: `docs/01_project_charter/`
- WBS, tiến độ, chi phí, nhân lực: `docs/02_ke_hoach/`
- Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ: `docs/03_giam_sat_rui_ro/`
- Báo cáo tổng kết đồ án: `docs/baocao_doan.pdf`

## 3. Hướng Dẫn Chạy Demo / Mã Nguồn (Nếu Có)
- `src/backend/`: Mã nguồn backend
- `src/frontend/`: Mã nguồn frontend
- `src/database/`: Script / dữ liệu cơ sở dữ liệu

# SCHEDULE BASELINE - DỰ ÁN NCKH (NHÓM 05 - 66HTTT1)

### 1. Biểu đồ Mermaid Gantt theo bảng CPM (`02_mang_cong_viec_va_duong_gang_cpm.md` — `64` ngày hiệu dụng)

> Khớp **100% ngày bắt đầu (`Ngày 0 = 2026-12-07 + ES`)**, **thời lượng `D`** (`4d–12d`, tổng đường găng `D_CP = 64` ngày hiệu dụng) và **11 gói đường găng (`crit`, `TF = 0`)** từ bảng CPM.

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

### 2. Biểu đồ Mermaid Gantt quy đổi dương lịch (đồng bộ GitHub Roadmap `112` ngày)

> Quy đổi từ biểu đồ CPM khi tính thêm `4` tuần thi học kỳ & nghỉ Tết Nguyên Đán (`2026-12-07` → `2027-03-28`), khớp 100% `Start Date` / `Target Date` trên GitHub Projects Roadmap (`https://github.com/users/LanLann2503/projects/11`).

```mermaid
gantt
    title Schedule Baseline - Du an NCKH (nhom05-66httt1 | GitHub Roadmap 112 ngay)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1.1 - Khoi tao va QLDA
    1.1.1 Lap Project Charter & Scope          :crit, w111, 2026-12-07, 14d
    1.1.2 Lap ke hoach WBS Gantt & Chi phi     :w112, 2026-12-07, 14d
    1.1.3 Giam sat tien do, hop & rui ro       :w113, 2026-12-07, 112d

    section M1.2 - Khao sat va Phan tich
    1.2.1 Khao sat nhu cau & Tong quan         :crit, w121, 2026-12-14, 14d
    1.2.2 Phan tich yeu cau chuc nang/phi CN   :crit, w122, 2026-12-28, 14d
    1.2.3 Xay dung tai lieu dac ta SRS         :crit, w123, 2027-01-04, 21d

    section M1.3 - Thiet ke he thong va AI
    1.3.1 Thiet ke kien truc & UI/UX Figma     :crit, w131, 2027-01-11, 28d
    1.3.2 Thiet ke Co so du lieu (ERD/SQL)     :w132, 2027-01-11, 21d
    1.3.3 Thiet ke luong & Prompt AI           :w133, 2027-01-18, 21d

    section M1.4 - Phat trien va Tich hop AI
    1.4.1 Xay dung Backend API & Quan ly DL    :crit, w141, 2027-02-01, 28d
    1.4.2 Xay dung mo-dun AI lap/tai lap lich  :w142, 2027-02-08, 35d
    1.4.3 Xay dung Frontend & Tich hop API     :crit, w143, 2027-02-08, 35d

    section M1.5 - Kiem thu va UAT
    1.5.1 Lap Test Plan & bo Test Case         :w151, 2027-01-25, 21d
    1.5.2 Kiem thu tich hop API & Chat luong AI :crit, w152, 2027-02-22, 21d
    1.5.3 Danh gia UAT & Sua loi he thong      :crit, w153, 2027-03-15, 14d

    section M1.6 - Demo va Bao cao NCKH
    1.6.1 Dong goi moi truong, Seed & Demo     :crit, w161, 2027-03-15, 14d
    1.6.2 Viet bao cao tong ket NCKH & HDSD    :w162, 2027-01-25, 63d
    1.6.3 Chuan bi Slide & Nghiem thu noi bo   :crit, w163, 2027-03-15, 14d
```
