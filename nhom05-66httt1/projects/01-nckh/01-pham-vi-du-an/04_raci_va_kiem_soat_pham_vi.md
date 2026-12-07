# 04. Ma Trận Trách Nhiệm (RACI) & Quy Trình Kiểm Soát Phạm Vi

## 1. Thông Tin Chung

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom05-66httt1` — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA:** Đỗ Oanh Cường

---

## 2. Ma Trận Phân Công Trách Nhiệm (RACI)

### 2.1. Quy ước vai trò RACI và danh sách thành viên

- **R (Responsible):** Người trực tiếp thực hiện công việc.
- **A (Accountable):** Người chịu trách nhiệm cuối cùng và phê duyệt kết quả công việc (mỗi gói công việc chỉ có **01** người giữ vai trò `A`).
- **C (Consulted):** Người được tham vấn ý kiến chuyên môn, góp ý trước khi hoàn thiện.
- **I (Informed):** Người được thông báo về tiến độ và kết quả hoàn thành.

**Danh sách thành viên ánh xạ từ `danhsachnhom.md`:**
1. **Vũ Hương Lan** — Nhóm trưởng (`PM`)
2. **Phạm Trường An** — Phân tích nghiệp vụ (`BA`)
3. **Nguyễn Văn Đa** — Phát triển Backend & CSDL (`BE`)
4. **Nguyễn Hữu Quyết** — Phát triển Frontend & UI/UX (`FE`)
5. **Trịnh Thị Thanh Thư** — Kiểm thử & Đảm bảo chất lượng (`QA`)
6. **Cao Thanh Tùng** — Quản lý Chi phí, Rủi ro & Báo cáo (`CR`)

### 2.2. Bảng ma trận RACI ánh xạ theo gói công việc WBS

| Mã WBS | Tên gói công việc | Vũ Hương Lan (PM) | Phạm Trường An (BA) | Nguyễn Văn Đa (BE) | Nguyễn Hữu Quyết (FE) | Trịnh Thị Thanh Thư (QA) | Cao Thanh Tùng (CR) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Lập Project Charter và Tuyên bố phạm vi | **A** | **R** | C | C | I | C |
| **1.1.2** | Lập kế hoạch tiến độ (WBS, Gantt), chi phí và nhân lực | **A** | C | C | C | I | **R** |
| **1.1.3** | Giám sát tiến độ, họp nhóm và quản lý rủi ro | **A** | I | I | I | C | **R** |
| **1.2.1** | Khảo sát nhu cầu học tập của sinh viên và tổng quan nghiên cứu | **A** | **R** | I | C | C | I |
| **1.2.2** | Phân tích yêu cầu chức năng và phi chức năng | **A** | **R** | C | C | C | I |
| **1.2.3** | Xây dựng tài liệu đặc tả yêu cầu phần mềm (SRS) | **A** | **R** | C | C | C | I |
| **1.3.1** | Thiết kế kiến trúc tổng thể hệ thống và giao diện (UI/UX) | **A** | C | C | **R** | I | I |
| **1.3.2** | Thiết kế cơ sở dữ liệu (người dùng, môn học, lịch học, tiến độ) | **A** | C | **R** | I | I | I |
| **1.3.3** | Thiết kế luồng gợi ý và thuật toán/prompt AI cá nhân hóa lộ trình | **A** | C | **R** | I | C | I |
| **1.4.1** | Xây dựng Backend API và quản lý dữ liệu học tập | **A** | I | **R** | C | I | I |
| **1.4.2** | Xây dựng mô-đun AI tạo và điều chỉnh kế hoạch học tập cá nhân hóa | **A** | C | **R** | I | C | I |
| **1.4.3** | Xây dựng Frontend Web/App và tích hợp giao diện với API | **A** | I | C | **R** | I | I |
| **1.5.1** | Lập kế hoạch kiểm thử và xây dựng bộ Test Case | **A** | C | I | I | **R** | I |
| **1.5.2** | Kiểm thử chức năng, tích hợp API và chất lượng gợi ý AI | **A** | I | C | C | **R** | I |
| **1.5.3** | Đánh giá thử nghiệm với nhóm sinh viên mẫu (UAT) và sửa lỗi | **A** | C | C | C | **R** | I |
| **1.6.1** | Đóng gói môi trường, dữ liệu mẫu và chuẩn bị kịch bản Demo | **A** | I | **R** | **R** | C | I |
| **1.6.2** | Viết báo cáo tổng kết đề tài NCKH và hướng dẫn sử dụng | **A** | C | C | C | C | **R** |
| **1.6.3** | Chuẩn bị slide thuyết trình và nghiệm thu dự án | **A** | **R** | I | I | I | **R** |

---

## 3. Quy Trình Kiểm Soát Thay Đổi Phạm Vi (Scope Change Control)

Mọi bổ sung, cắt giảm hoặc điều chỉnh tính năng so với *Tuyên bố phạm vi (02_tuyen_bo_pham_vi.md)* và *WBS (03_wbs_phan_ra_cong_viec.md)* đều phải đi qua quy trình kiểm soát thay đổi (Change Request - CR) để tránh trượt phạm vi (Scope Creep) và đảm bảo tiến độ đồ án NCKH.

### 3.1. Sơ đồ quy trình xử lý Yêu cầu thay đổi (Change Request)

```mermaid
flowchart LR
    A[1. Đề xuất thay đổi - CR] --> B[2. Tiếp nhận & Ghi nhận]
    B --> C[3. Đánh giá tác động]
    C --> D{4. Phê duyệt?}
    D -->|Từ chối / Hoãn| E[Lưu hồ sơ & Thông báo]
    D -->|Chấp thuận| F[5. Cập nhật Scope, WBS, RACI]
    F --> G[6. Thực thi & Kiểm tra lại]
```

### 3.2. Các bước thực hiện chi tiết

1. **Bước 1 — Đề xuất thay đổi (Submit Change Request):**
   - Bất kỳ thành viên nào trong nhóm (hoặc theo góp ý từ GVHD) khi nhận thấy cần thêm/bớt/sửa tính năng hoặc thay đổi phạm vi nghiên cứu đều phải lập phiếu **Change Request (CR)** nêu rõ: nội dung thay đổi, lý do cần thiết và mức độ ưu tiên.
2. **Bước 2 — Tiếp nhận & Ghi nhận:**
   - Nhóm trưởng (`PM`) tiếp nhận yêu cầu, gắn mã theo dõi (`CR-01`, `CR-02`, ...) và đưa vào danh sách chờ đánh giá trong buổi họp nhóm gần nhất (hoặc trao đổi trực tuyến nếu khẩn cấp).
3. **Bước 3 — Đánh giá tác động (Impact Analysis):**
   - Nhóm trưởng phối hợp cùng `BA`, `BE/FE`, `QA` và `Chi phí & Rủi ro` đánh giá tác động trên 4 khía cạnh:
     - **Phạm vi & Kỹ thuật:** Ảnh hưởng đến mô hình AI, cơ sở dữ liệu hay giao diện hiện tại không?
     - **Tiến độ:** Làm tăng hoặc giảm bao nhiêu ngày công, có ảnh hưởng đường găng (Critical Path) không?
     - **Nguồn lực & Chi phí:** Nhân lực hiện tại có đáp ứng được không, có phát sinh chi phí API AI hay không?
     - **Rủi ro:** Có làm tăng nguy cơ trễ hạn nộp bài/nghiệm thu NCKH không?
4. **Bước 4 — Phê duyệt thay đổi (Approval):**
   - **Thay đổi nhỏ** (không ảnh hưởng mốc thời gian chính và không đổi mục tiêu cốt lõi, ví dụ: chỉnh giao diện hiển thị lịch, tinh chỉnh prompt AI): Nhóm trưởng (`PM`) quyết định sau khi tham vấn thành viên liên quan.
   - **Thay đổi lớn** (thêm/bớt mô-đun chức năng chính, thay đổi kiến trúc hoặc lùi mốc bàn giao): Cả nhóm biểu quyết đồng thuận và xin ý kiến phê duyệt của **GVHD (ThS. Nguyễn Ngọc Quỳnh Châu)** trước khi áp dụng.
5. **Bước 5 — Cập nhật tài liệu nền tảng:**
   - Nếu CR được phê duyệt, `BA` và `PM` cập nhật lại `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` và biểu đồ tiến độ Gantt; đồng thời thông báo tới toàn bộ thành viên.
6. **Bước 6 — Thực thi và Kiểm soát:**
   - Thành viên phụ trách (`R`) triển khai thay đổi theo WBS mới; `QA` kiểm thử lại để đảm bảo không phát sinh lỗi hồi quy (Regression Bug).

### 3.3. Mẫu Phiếu Yêu Cầu Thay Đổi Phạm Vi (Change Request Form)

| Trường thông tin | Nội dung |
| :--- | :--- |
| **Mã yêu cầu (CR ID)** | `CR-XX` |
| **Người đề xuất** | Họ tên — Vai trò |
| **Ngày đề xuất** | `DD/MM/YYYY` |
| **Hạng mục WBS liên quan** | Ví dụ: `1.4.2 Xây dựng mô-đun AI...` |
| **Mô tả thay đổi** | Nêu rõ nội dung trước và sau khi thay đổi |
| **Lý do đề xuất** | Nêu rõ nguyên nhân (góp ý GVHD, kết quả UAT, giới hạn kỹ thuật...) |
| **Đánh giá tác động** | Phạm vi / Tiến độ / Chi phí / Rủi ro |
| **Quyết định phê duyệt** | `[ ] Chấp thuận` / `[ ] Từ chối` / `[ ] Hoãn sang giai đoạn sau` |
| **Người phê duyệt & Ngày duyệt** | Nhóm trưởng (`PM`) / GVHD — `DD/MM/YYYY` |
