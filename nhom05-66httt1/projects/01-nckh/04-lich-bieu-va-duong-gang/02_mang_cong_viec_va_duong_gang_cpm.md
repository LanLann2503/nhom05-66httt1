# 02. Mạng Công Việc PDM, Đường Găng (CPM) Và Phân Tích PERT–CPM

## 1. Thông Tin Chung & Cơ Sở Tham Chiếu

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Tài liệu đầu vào đối chiếu:**
  - Bảng quy đổi Duration & Quan hệ phụ thuộc PDM (`01_quan_he_phu_thuoc_va_thoi_luong.md`)
  - Bảng ước lượng PERT 3 điểm (`03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`)
- **Quy ước tính toán:**
  - Đơn vị thời gian: **Ngày lịch**, mốc khởi đầu tại **Ngày 0** (`07/12/2026`).
  - Hạn chót mục tiêu ($T_{\text{mục tiêu}}$): **`112` ngày lịch** (`07/12/2026` – `28/03/2027`, gồm 12 tuần làm việc hiệu dụng + 4 tuần thi/Tết).

---

## 2. Bảng Tính Toán CPM Cho 100% Gói WBS Cấp 3 (Bước 3)

### 2.1. Phiếu tính CPM (Duyệt xuôi, Duyệt ngược, Total Float & Free Float)

| Mã WBS | Tên gói công việc | D (ngày) | Tiền nhiệm (PDM) | ES | EF | LS | LF | TF | FF | Găng (TF=0)? |
| :---: | :--- | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | 4 | — | 0 | 4 | 0 | 4 | 0 | 0 | **Có** |
| **1.1.2** | Lập kế hoạch tiến độ, chi phí và nhân lực | 6 | `1.1.1` (FS) | 4 | 10 | 49 | 55 | 45 | 0 | Không |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro | 8 | `1.1.2` (SS+2d) | 6 | 14 | 51 | 59 | 45 | 40 | Không |
| **1.2.1** | Khảo sát nhu cầu sinh viên và tổng quan NC | 5 | `1.1.1` (FS) | 4 | 9 | 4 | 9 | 0 | 0 | **Có** |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | 4 | `1.2.1` (FS) | 9 | 13 | 9 | 13 | 0 | 0 | **Có** |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu (SRS) | 8 | `1.2.2` (FS) | 13 | 21 | 13 | 21 | 0 | 0 | **Có** |
| **1.3.1** | Thiết kế kiến trúc tổng thể và UI/UX | 8 | `1.2.3` (FS) | 21 | 29 | 21 | 29 | 0 | 0 | **Có** |
| **1.3.2** | Thiết kế cơ sở dữ liệu (ERD, SQL) | 5 | `1.2.3` (FS) | 21 | 26 | 24 | 29 | 3 | 3 | Không |
| **1.3.3** | Thiết kế luồng gợi ý và prompt AI | 5 | `1.3.2` (SS+2d) | 23 | 28 | 32 | 37 | 9 | 3 | Không |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu | 7 | `1.3.1` (FS), `1.3.2` (FS) | 29 | 36 | 29 | 36 | 0 | 0 | **Có** |
| **1.4.2** | Xây dựng mô-đun AI tạo & điều chỉnh lịch | 7 | `1.3.3` (FS), `1.4.1` (SS+2d) | 31 | 38 | 37 | 44 | 6 | 6 | Không |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp API | 12 | `1.3.1` (FS), `1.4.1` (SS+3d) | 32 | 44 | 32 | 44 | 0 | 0 | **Có** |
| **1.5.1** | Lập kế hoạch kiểm thử và bộ Test Case | 5 | `1.2.3` (FS) | 21 | 26 | 39 | 44 | 18 | 18 | Không |
| **1.5.2** | Kiểm thử chức năng, API và chất lượng AI | 5 | `1.4.2` (FS), `1.4.3` (FS), `1.5.1` (FS) | 44 | 49 | 44 | 49 | 0 | 0 | **Có** |
| **1.5.3** | Đánh giá thử nghiệm (UAT) và sửa lỗi | 5 | `1.5.2` (FS) | 49 | 54 | 49 | 54 | 0 | 0 | **Có** |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu & Demo | 5 | `1.5.3` (FS) | 54 | 59 | 54 | 59 | 0 | 0 | **Có** |
| **1.6.2** | Viết báo cáo tổng kết NCKH và HDSD | 9 | `1.1.3` (FF), `1.5.3` (FF) | 45 | 54 | 50 | 59 | 5 | 5 | Không |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu | 5 | `1.6.1` (FS), `1.6.2` (FS) | 59 | 64 | 59 | 64 | 0 | 0 | **Có** |

### 2.2. Kiểm tra tính hợp lệ số học CPM
- `EF_i = ES_i + D_i` và `LS_i = LF_i - D_i` đúng 100% ở tất cả 18 gói.
- `0 <= FF_i <= TF_i` thỏa mãn ở mọi gói (không có gói nào âm hoặc `FF > TF`).
- Tổng thời lượng dự án $T_{\text{dự án}} = \max(\text{EF}_i) = \mathbf{64}$ ngày lịch làm việc hiệu dụng.

---

## 3. Sơ Đồ Mạng PDM (Mermaid) Và Đường Găng (Bước 4)

### 3.1. Sơ đồ mạng PDM (`flowchart LR`)

```mermaid
flowchart LR
    W111["1.1.1 (4d)<br/>ES:0 EF:4 | TF:0"]:::crit --> W112["1.1.2 (6d)<br/>ES:4 EF:10 | TF:45"]
    W112 -->|SS+2d| W113["1.1.3 (8d)<br/>ES:6 EF:14 | TF:45"]
    W113 -->|FF| W162["1.6.2 (9d)<br/>ES:45 EF:54 | TF:5"]

    W111 --> W121["1.2.1 (5d)<br/>ES:4 EF:9 | TF:0"]:::crit
    W121 --> W122["1.2.2 (4d)<br/>ES:9 EF:13 | TF:0"]:::crit
    W122 --> W123["1.2.3 (8d)<br/>ES:13 EF:21 | TF:0"]:::crit

    W123 --> W131["1.3.1 (8d)<br/>ES:21 EF:29 | TF:0"]:::crit
    W123 --> W132["1.3.2 (5d)<br/>ES:21 EF:26 | TF:3"]
    W123 --> W151["1.5.1 (5d)<br/>ES:21 EF:26 | TF:18"]

    W132 -->|SS+2d| W133["1.3.3 (5d)<br/>ES:23 EF:28 | TF:9"]
    W131 --> W141["1.4.1 (7d)<br/>ES:29 EF:36 | TF:0"]:::crit
    W132 --> W141

    W133 --> W142["1.4.2 (7d)<br/>ES:31 EF:38 | TF:6"]
    W141 -->|SS+2d| W142
    W131 --> W143["1.4.3 (12d)<br/>ES:32 EF:44 | TF:0"]:::crit
    W141 -->|SS+3d| W143

    W142 --> W152["1.5.2 (5d)<br/>ES:44 EF:49 | TF:0"]:::crit
    W143 --> W152
    W151 --> W152

    W152 --> W153["1.5.3 (5d)<br/>ES:49 EF:54 | TF:0"]:::crit
    W153 --> W161["1.6.1 (5d)<br/>ES:54 EF:59 | TF:0"]:::crit
    W153 -->|FF| W162

    W161 --> W163["1.6.3 (5d)<br/>ES:59 EF:64 | TF:0"]:::crit
    W162 --> W163

    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

### 3.2. Bảng tổng hợp Đường găng và các nhánh cận găng (Near-Critical)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | TF nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng 1 (CP1)** | `1.1.1 → 1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.4.1 → 1.4.3 → 1.5.2 → 1.5.3 → 1.6.1 → 1.6.3` | **64** | **0** | Không được phép trễ dù 1 ngày |
| **Nhánh cận găng 1** | `1.3.2` (song song `1.3.1`) | 5 | **3** | Dễ biến thành đường găng mới nếu `1.3.2` trễ > 3 ngày |
| **Nhánh cận găng 2** | `1.6.2` (song song `1.6.1`) | 9 | **5** | Cần theo dõi để không trễ mốc `1.6.3` |
| **Nhánh cận găng 3** | `1.4.2` (song song `1.4.3`) | 7 | **6** | Gói có $\sigma_E = 3.00$h, cần theo dõi sát |

---

## 4. Kết Hợp PERT + CPM: Tính Xác Suất Hoàn Thành (Z-Score) (Bước 5)

### 4.1. Phiếu quy đổi độ lệch chuẩn thời lượng (chỉ các gói trên Đường găng)

Công thức: $\sigma_{D,i} = (\sigma_{E,i} / \text{Quỹ giờ khả dụng tuần}) \times 7$.

| Mã WBS (thuộc CP) | E (h) | $\sigma_E$ (h) | Quỹ giờ/tuần (h/w) | $D_i$ (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma_{D,i}^2$ |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.1.1** | 8.33 | 1.00 | 15.0 | 4 | 0.47 | 0.22 |
| **1.2.1** | 12.00 | 1.33 | 19.5 | 5 | 0.48 | 0.23 |
| **1.2.2** | 8.33 | 1.00 | 15.0 | 4 | 0.47 | 0.22 |
| **1.2.3** | 14.33 | 1.67 | 13.5 | 8 | 0.87 | 0.75 |
| **1.3.1** | 16.33 | 1.67 | 15.0 | 8 | 0.78 | 0.61 |
| **1.4.1** | 22.33 | 2.33 | 24.0 | 7 | 0.68 | 0.46 |
| **1.4.3** | 25.00 | 3.00 | 15.0 | 12 | 1.40 | 1.96 |
| **1.5.2** | 14.67 | 2.00 | 22.5 | 5 | 0.62 | 0.39 |
| **1.5.3** | 12.67 | 2.00 | 19.5 | 5 | 0.72 | 0.52 |
| **1.6.1** | 10.00 | 1.33 | 16.5 | 5 | 0.56 | 0.32 |
| **1.6.3** | 8.33 | 1.00 | 13.5 | 5 | 0.52 | 0.27 |
| **Tổng trên CP** | — | — | — | **$D_{CP} = 64$** | — | **$\sum \sigma_{D,i}^2 = 5.95$** |

### 4.2. Phiếu tính Z-score và kết luận khả thi tiến độ

| Thông số thống kê | Biểu thức thay số của nhóm | Kết quả |
| :--- | :--- | :---: |
| Tổng thời lượng Đường găng ($D_{CP}$) | Tổng ngày lịch trên Đường găng (đã trừ trùng lặp `SS+3d`) | **64 ngày** |
| Tổng phương sai trên Đường găng | $\sum \sigma_{D,i}^2 \ (i \in CP)$ | **5.95 ngày²** |
| Độ lệch chuẩn Đường găng ($\sigma_{CP}$) | $\sqrt{5.95}$ | **2.44 ngày** |
| Hạn chót mục tiêu học phần ($T_{\text{mục tiêu}}$) | Số ngày lịch từ `07/12/2026` đến `28/03/2027` | **112 ngày** |
| Chỉ số chuẩn hóa $Z$ | $Z = (112 - 64) / 2.44$ | **+19.67** |
| Xác suất hoàn thành đúng hạn $P(X \le T)$ | Tra bảng phân phối chuẩn chuẩn hóa | **> 99.99%** |
| **Kết luận hành động** | [x] **Đạt chuẩn ($P \ge 85\%$)** &nbsp; [ ] Cần nén tiến độ ở Bước 6 | **Rất an toàn** |
