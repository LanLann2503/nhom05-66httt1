# Nhóm 05 - 66HTTT1 (`nhom05-66httt1`)

## 1. Tổng Quan Dự Án
- **Tên đề tài:** [Điền tên đề tài]
- **Mô tả ngắn gọn:** [Mô tả mục tiêu và phạm vi chính của dự án]

## 2. Hướng Dẫn Đọc Tài Liệu
- Thông tin thành viên & phân công: [danhsachnhom.md](./danhsachnhom.md)
- Tôn chỉ & phạm vi dự án: `docs/01_project_charter/`
- WBS, tiến độ, chi phí, nhân lực: `docs/02_ke_hoach/`
- Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ: `docs/03_giam_sat_rui_ro/`
- Báo cáo tổng kết đồ án: `docs/baocao_doan.pdf`

## 3. Hướng Dẫn Chạy Demo / Mã Nguồn (Nếu Có)
- `src/backend/`: Mã nguồn backend
- `src/frontend/`: Mã nguồn frontend
- `src/database/`: Script / dữ liệu cơ sở dữ liệu

# SCHEDULE BASELINE - DỰ ÁN NCKH (NHÓM 05 - 66HTTT1)

```mermaid
gantt
    title Schedule Baseline - Du an NCKH (nhom05-66httt1)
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
