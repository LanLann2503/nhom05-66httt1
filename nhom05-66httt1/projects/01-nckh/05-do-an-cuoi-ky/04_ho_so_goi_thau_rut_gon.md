# Tệp 04: Hồ Sơ Gói Thầu CNTT Rút Gọn & Chấm Thầu Mẫu (Ch. 10)

- **Tên dự án / Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI (`01-nckh`)
- **Nhóm thực hiện:** Nhóm 05 – Lớp `66HTTT1` (`nhom05-66httt1`) — Lớp học phần: `CSE392-66HTTT1`
- **Giảng viên hướng dẫn NCKH:** ThS. Nguyễn Ngọc Quỳnh Châu (Bộ môn Hệ thống thông tin)
- **Giảng viên học phần QLDA:** Đỗ Oanh Cường
- **Tài liệu đối chiếu:**
  - WBS 3 cấp & Từ điển WBS (Task 01): [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - Dự toán chi phí & hạ tầng (nguồn **BAC** khi Tệp 02 chưa điền nội dung): [05_du_toan_chi_phi_va_ha_tang.md](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md)
  - Schedule Baseline & đường găng CPM (Task 04): [02_mang_cong_viec_va_duong_gang_cpm.md](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md), [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md)
  - **Lưu ý đồng bộ:** Hiện tại Tệp `02_chi_phi_evm_va_rui_ro.md` và Tệp `03_chat_luong_va_truyen_thong.md` trong thư mục `05-do-an-cuoi-ky/` chưa có nội dung, nên giá gói thầu (**BAC = `22.492.563 VNĐ`**) được lấy trực tiếp từ dự toán Task 03 (`05_du_toan_chi_phi_va_ha_tang.md`), và các chỉ số **SLA** trong mục `1.3` được thiết lập theo chuẩn Web App tích hợp AI để nhóm đồng bộ trực tiếp khi hoàn thiện Tệp 03.

---

## PHẦN 1. CHUYỂN HÓA ĐỀ TÀI THÀNH HỒ SƠ MỜI THẦU (HSMT) RÚT GỌN

### 1.1. Thông tin gói thầu

| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Tên gói thầu** | Tư vấn & phát triển ứng dụng web (MVP) hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên tích hợp AI |
| **Mã gói thầu (mô phỏng)** | `GT-CNTT-2026-05` |
| **Chủ đầu tư / Bên mời thầu** | Nhóm Nghiên cứu Khoa học `nhom05-66httt1` — Bộ môn Hệ thống thông tin |
| **Nguồn vốn (mô phỏng)** | Kinh phí thực hiện đề tài NCKH & dự toán quy đổi thực hành quản lý dự án CNTT |
| **Giá gói thầu (`BAC`)** | **`22.492.563 VNĐ`** *(Bằng chữ: Hai mươi hai triệu bốn trăm chín mươi hai nghìn năm trăm sáu mươi ba đồng)* — đã gồm dự phòng rủi ro `15%`, chi tiết gồm:<br>• Chi phí trực tiếp cơ sở: `700.000 VNĐ` (+ dự phòng `15%`: `105.000 VNĐ` = `805.000 VNĐ`)<br>• Chi phí nhân công quy đổi cơ sở (`247,64` giờ công): `18.858.750 VNĐ` (+ dự phòng `15%`: `2.828.813 VNĐ` = `21.687.563 VNĐ`)<br>• Tổng cơ sở: `19.558.750 VNĐ` + Quỹ dự phòng `15%` (`2.933.813 VNĐ`) = **`22.492.563 VNĐ`** |
| **Thời gian thực hiện gói thầu (khớp Baseline Task 04)** | **`64` ngày làm việc hiệu dụng** theo đường găng CPM (`11` gói găng), tương ứng **`112` ngày dương lịch** (`16` tuần, từ **`07/12/2026`** đến **`28/03/2027`**, đã tính `4` tuần trừ lịch thi học kỳ & nghỉ Tết Nguyên Đán). |
| **Địa điểm triển khai** | Trực tuyến (GitHub, Cloud Hosting Vercel/Render/Supabase) và nghiệm thu tại Trường Đại học Thủy Lợi (TLU) |
| **Hình thức lựa chọn nhà thầu** | **Đấu thầu rộng rãi trong nước qua mạng — 1 giai đoạn, 1 túi hồ sơ** *(theo Điều 21 & Điều 30, Luật Đấu thầu số 22/2023/QH15)* |
| **Phương thức đánh giá HSDT** | **Kết hợp giữa kỹ thuật (30%) và giá (70%)**, ngưỡng đạt kỹ thuật tối thiểu **`≥ 75/100` điểm** |
| **Loại hợp đồng** | **Hợp đồng trọn gói (Lump-sum Contract)** *(theo Điều 64, Luật Đấu thầu số 22/2023/QH15)* |

#### Giải thích lựa chọn theo Luật Đấu thầu số 22/2023/QH15

1. **Hình thức lựa chọn nhà thầu — Đấu thầu rộng rãi trong nước (1 giai đoạn, 1 túi hồ sơ):**
   - *Căn cứ pháp lý:* Điều 21 (Đấu thầu rộng rãi) và Điều 30 (Phương thức một giai đoạn một túi hồ sơ) của Luật Đấu thầu số 22/2023/QH15.
   - *Lưu ý thực tế về hạn mức:* Với giá gói thầu thực tế `22.492.563 VNĐ` (dưới hạn mức chỉ định thầu/chào hàng cạnh tranh theo quy định đối với gói thầu mua sắm thường xuyên/tư vấn quy mô nhỏ), trong thực tế có thể áp dụng **Chỉ định thầu rút gọn** (Điều 23) hoặc **Chào hàng cạnh tranh** (Điều 24). Tuy nhiên, để đảm bảo tính cạnh tranh, minh bạch tối đa và phục vụ đúng mục tiêu **thực hành quy trình đánh giá 3 nhà thầu độc lập** (Ch. 10), gói thầu áp dụng quy trình **Đấu thầu rộng rãi (1 giai đoạn, 1 túi hồ sơ)** — giúp thu hút nhiều đơn vị công nghệ tham gia, so sánh khách quan cả năng lực kỹ thuật lẫn giá dự thầu.
   - *Lý do chọn 1 giai đoạn, 1 túi hồ sơ:* Gói thầu quy mô nhỏ, yêu cầu kỹ thuật rõ ràng qua WBS/SRS, không có tính chất phức tạp cao về công nghệ lõi nên không cần tách 2 túi hồ sơ hay 2 giai đoạn kéo dài thời gian xét thầu.

2. **Loại hợp đồng — Hợp đồng trọn gói (Lump-sum Contract):**
   - *Căn cứ pháp lý:* Khoản 1 Điều 64, Luật Đấu thầu số 22/2023/QH15 (áp dụng cho gói thầu mà phạm vi công việc, yêu cầu kỹ thuật, thời gian thực hiện được xác định rõ khi lập HSMT, ít khả năng phát sinh thay đổi khối lượng).
   - *Lý do lựa chọn:*
     - Đề tài đã có **WBS 3 cấp (18 gói công việc)**, phạm vi *In-Scope / Out-of-Scope* và lịch mốc `M1.1 → M1.6` rõ ràng.
     - Bảo vệ ngân sách trần **`BAC = 22.492.563 VNĐ`**, tránh rủi ro trượt giá/đội chi phí khi gọi LLM API hoặc sửa lỗi trong quá trình phát triển MVP.
     - Phù hợp với mô hình thanh toán **3 đợt theo sản phẩm bàn giao** (không phụ thuộc chấm công theo giờ), khuyến khích nhà thầu tối ưu năng suất và đảm bảo tiến độ đường găng `64` ngày hiệu dụng.

#### Các mốc tiến độ bàn giao (khớp Baseline Task 04)

| Mốc Milestone | Giai đoạn WBS | Ngày đến hạn (Baseline GitHub) | `EF` hiệu dụng (CPM) | Sản phẩm nghiệm thu mốc |
| :---: | :--- | :---: | :---: | :--- |
| **`M1.1`** | `1.1` Khởi tạo & QLDA | `20/12/2026` *(riêng `1.1.3` đến `28/03/2027`)* | Ngày `10` | Project Charter, Scope, Kế hoạch WBS/Gantt/Chi phí |
| **`M1.2`** | `1.2` Khảo sát & Phân tích | `24/01/2027` | Ngày `21` | Báo cáo khảo sát, Backlog & Tài liệu SRS |
| **`M1.3`** | `1.3` Thiết kế hệ thống & AI | `07/02/2027` | Ngày `29` | Kiến trúc tổng thể, Figma UI/UX, ERD/SQL, Prompt AI |
| **`M1.4`** | `1.4` Phát triển & Tích hợp AI | `14/03/2027` | Ngày `44` | Backend API, Mô-đun AI lập/tái lập lịch, Frontend Web |
| **`M1.5`** | `1.5` Kiểm thử & UAT | `28/03/2027` | Ngày `54` | Test Report, Bug Log, Báo cáo UAT & bản sửa lỗi |
| **`M1.6`** | `1.6` Demo & Báo cáo NCKH | `28/03/2027` | Ngày `64` | Bản Demo đóng gói, HDSD, Báo cáo & Slide nghiệm thu |

---

### 1.2. Yêu cầu về năng lực và kinh nghiệm

Nhà thầu phải đáp ứng đầy đủ các tiêu chí năng lực – kinh nghiệm (đánh giá **Đạt / Không đạt** làm điều kiện tiên quyết trước khi chấm kỹ thuật chi tiết):

| Nhóm tiêu chí | Yêu cầu tối thiểu (Đạt) | Hồ sơ chứng minh |
| :--- | :--- | :--- |
| **1. Tư cách hợp lệ** | Có đăng ký hoạt động hợp pháp trong lĩnh vực CNTT/phần mềm; không đang bị cấm tham gia đấu thầu theo Luật Đấu thầu 2023. | Giấy chứng nhận ĐKDN, cam kết tư cách hợp lệ |
| **2. Doanh thu bình quân** | Doanh thu bình quân hàng năm từ hoạt động CNTT/phần mềm trong **03 năm tài chính gần nhất** (hoặc từ khi thành lập nếu `< 3` năm) đạt tối thiểu **`≥ 50.000.000 VNĐ/năm`** *(tương đương `~2,2×` giá gói thầu)*. | Báo cáo tài chính / xác nhận thuế |
| **3. Hợp đồng tương tự** | Có tối thiểu **`02` hợp đồng tương tự** đã hoàn thành và nghiệm thu trong vòng **03 năm gần đây**: xây dựng Web App/hệ thống thông tin quản lý (ưu tiên EdTech hoặc có tích hợp API AI/LLM), giá trị mỗi hợp đồng **`≥ 15.000.000 VNĐ`** *(~`67%` giá gói thầu)*. | Bản sao hợp đồng, biên bản nghiệm thu/thanh lý |
| **4. Nhân sự chủ chốt (`PM`, `Tech Lead`, `QA`)** | Đáp ứng tối thiểu **03 vị trí chủ chốt** dưới đây (không được kiêm nhiệm trùng lặp vai trò `Tech Lead` và `QA`): | Bằng cấp, CV, chứng chỉ & hợp đồng lao động/cam kết huy động |

#### Yêu cầu chi tiết nhân sự chủ chốt

| Vị trí | Số lượng | Trình độ & Kinh nghiệm tối thiểu | Kỹ năng / Chứng chỉ ưu tiên |
| :--- | :---: | :--- | :--- |
| **Project Manager (`PM`)** | 01 | Tốt nghiệp ĐH chuyên ngành HTTT/CNTT trở lên; **≥ 2 năm** kinh nghiệm quản lý dự án phần mềm Web/Agile (tối thiểu 01 dự án quy mô tương đương). | Hiểu biết PMBOK/Scrum, GitHub Projects/Jira; ưu tiên CAPM/PMP/PSM I. |
| **Tech Lead (`Backend / AI`)** | 01 | Tốt nghiệp ĐH CNTT/KHMT trở lên; **≥ 2 năm** phát triển Backend API (Node.js/FastAPI) & CSDL (PostgreSQL/MongoDB); đã triển khai tối thiểu **01 dự án tích hợp LLM API** (Gemini/OpenAI). | Prompt Engineering, JSON structured output, tối ưu độ trễ & xử lý lỗi API. |
| **QA / Tester Lead (`QA`)** | 01 | Tốt nghiệp ĐH/CĐ chuyên ngành CNTT trở lên; **≥ 1,5 năm** kinh nghiệm kiểm thử Web App (Functional, Integration API, UAT). | Postman/Swagger, viết Test Plan/Test Case, đánh giá chất lượng đầu ra AI; ưu tiên ISTQB Foundation. |

---

### 1.3. Yêu cầu kỹ thuật (TOR — Terms of Reference)

#### A. Tóm tắt các phân hệ chức năng & hạng mục bàn giao từ WBS

| Mã WBS | Phân hệ / Hạng mục | Yêu cầu chức năng & đầu ra cốt lõi |
| :---: | :--- | :--- |
| **`1.1`** | Quản trị dự án | Thiết lập kế hoạch chi tiết, báo cáo tiến độ tuần trên GitHub Projects, quản lý rủi ro & yêu cầu thay đổi (CR). |
| **`1.2`** | Khảo sát, Phân tích & SRS | Tổng hợp nhu cầu sinh viên, đặc tả Use Case, luồng nghiệp vụ & tài liệu SRS cho toàn bộ các chức năng cốt lõi. |
| **`1.3`** | Kiến trúc, UI/UX, CSDL & Luồng AI | Thiết kế kiến trúc `Frontend – Backend – DB – AI Service`, Wireframe/Figma UI/UX (responsive desktop/mobile), ERD/SQL, cấu trúc JSON input/output & bộ Prompt/Rule xếp lịch. |
| **`1.4.1`** | **Phân hệ Quản lý tài khoản, Môn học & Nhiệm vụ (Backend API)** | Đăng ký/đăng nhập (xác thực an toàn); CRUD hồ sơ học tập, môn học, số tín chỉ, mục tiêu điểm số, thời khóa biểu cố định, deadline bài tập/đồ án, lịch thi; tài liệu Swagger/Postman. |
| **`1.4.2`** | **Phân hệ AI Lập kế hoạch & Tái lập lịch thích ứng** | Tích hợp LLM API (Gemini/OpenAI) phân tích khối lượng & độ ưu tiên, **chia nhỏ nhiệm vụ (*task breakdown*)**, sinh lịch tự học tuần/ngày theo định dạng JSON chuẩn (không trùng lịch cố định), **tự động tái lập lịch (*Adaptive Rescheduling*)** khi sinh viên bỏ lỡ hoặc có sự kiện đột xuất. |
| **`1.4.3`** | **Phân hệ Giao diện & Bảng điều khiển (Frontend Web)** | Hiện thực giao diện Calendar/Kanban trực quan, Dashboard thống kê tiến độ theo môn/tuần, đánh dấu hoàn thành nhiệm vụ, nhắc nhở thông minh, kết nối đầy đủ Backend/AI API & xử lý trạng thái `loading/retry`. |
| **`1.5`** | Kiểm thử & UAT | Lập Test Plan/Test Case; kiểm thử chức năng, tích hợp API và **chất lượng gợi ý AI** (không trùng giờ, bám sát deadline); tổ chức **UAT trên nhóm sinh viên mẫu** (`30–50` phản hồi) và sửa lỗi. |
| **`1.6`** | Đóng gói Demo, HDSD & Báo cáo | Dữ liệu mẫu (`50–100` bộ kịch bản môn học/deadline), môi trường triển khai Cloud (Vercel/Render/Supabase hoặc tương đương), tài liệu `README.md`, HDSD, Báo cáo & Slide nghiệm thu. |

*(Lưu ý phạm vi loại trừ — Out of Scope: Không tích hợp đăng ký tín chỉ/nộp học phí/thay thế LMS-SIS của nhà trường; không chấm điểm bài thi tự động; chưa thương mại hóa đa trường.)*

#### B. Yêu cầu phi chức năng & Cam kết mức dịch vụ (SLA)

> *Ghi chú: Các chỉ số SLA dưới đây được thiết lập cho môi trường Web App MVP tích hợp LLM API để làm cơ sở đánh giá HSDT và đồng bộ với Tệp 03 (`03_chat_luong_va_truyen_thong.md`).*

| STT | Chỉ số chất lượng / SLA | Ngưỡng cam kết tối thiểu | Phương pháp đo / Nghiệm thu |
| :-: | :--- | :--- | :--- |
| 1 | **Độ sẵn sàng hệ thống (Uptime)** | **`≥ 99,0%`/tháng** (trong giai đoạn UAT, Demo & bảo hành; loại trừ bảo trì báo trước) | Công cụ giám sát uptime (UptimeRobot / log hosting) |
| 2 | **Thời gian phản hồi Backend API (CRUD thông thường)** | **`P95 ≤ 1,5 giây`** với `20` người dùng đồng thời | Kiểm thử hiệu năng bằng Postman/k6 |
| 3 | **Thời gian phản hồi mô-đun AI (sinh / tái lập lịch)** | **`P95 ≤ 8,0 giây`** (có cơ chế `loading`, `timeout 15s` và `retry/fallback`) | Log thời gian gọi LLM API trên tập 50 test case |
| 4 | **Độ chính xác logic lịch học AI** | **`100%` không trùng thời khóa biểu cố định** & **`≥ 95%`** lịch trả về đúng schema JSON hợp lệ trước/sau khi kiểm tra bằng rule-layer | Bộ Test Case kiểm thử AI (`1.5.2`) |
| 5 | **Chất lượng phần mềm trước nghiệm thu (Defect Density)** | **`0` lỗi Critical/Blocker**; **`0` lỗi High** chưa có giải pháp xử lý; tỷ lệ Test Case đạt **`≥ 95%`** | Báo cáo kiểm thử (`1.5.2`) & biên bản UAT (`1.5.3`) |
| 6 | **Mức độ hài lòng người dùng mẫu (UAT)** | Điểm đánh giá hữu ích & dễ dùng trung bình **`≥ 4,0 / 5,0`** (trên `≥ 30` sinh viên dùng thử) | Khảo sát Google Forms ẩn danh (`1.5.3`) |
| 7 | **Bảo mật & Quyền riêng tư dữ liệu** | HTTPS bắt buộc; mật khẩu băm (`bcrypt/Argon2`); **không lưu API key ở Frontend**; dữ liệu khảo sát UAT **ẩn danh hoàn toàn**, không thu thập CCCD/mật khẩu cổng trường | Code review & checklist bảo mật OWASP cơ bản |
| 8 | **SLA xử lý sự cố trong 12 tháng bảo hành** | • **Mức P1 (Sập hệ thống/mất dữ liệu):** phản hồi **`≤ 2 giờ`**, khắc phục **`≤ 8 giờ`**<br>• **Mức P2 (Lỗi chức năng chính/AI lỗi):** phản hồi **`≤ 4 giờ`**, khắc phục **`≤ 24 giờ`**<br>• **Mức P3 (Lỗi giao diện/nhỏ):** phản hồi **`≤ 1 ngày làm việc`**, khắc phục **`≤ 5 ngày làm việc`** | Ticket/Issue log trên GitHub |

---

### 1.4. Hợp đồng, bảo đảm và thang 100 điểm kỹ thuật

#### A. Điều khoản thanh toán, bảo đảm, bảo hành & chế tài phạt

| Điều khoản | Quy định trong HSMT rút gọn | Giá trị minh họa trên `BAC` (`22.492.563 VNĐ`) |
| :--- | :--- | :--- |
| **Thanh toán 3 đợt** | • **Đợt 1 (`30%`):** Sau khi ký hợp đồng và bàn giao, nghiệm thu `M1.1 + M1.2 + M1.3` (SRS, Kiến trúc, UI/UX Figma, ERD/SQL, Thiết kế Prompt AI).<br>• **Đợt 2 (`40%`):** Sau khi bàn giao và nghiệm thu `M1.4` (Backend API, Mô-đun AI, Frontend tích hợp chạy ổn định trên staging).<br>• **Đợt 3 (`30%`):** Sau khi hoàn thành UAT (`M1.5`), đóng gói Demo, HDSD, bàn giao mã nguồn & biên bản nghiệm thu cuối (`M1.6`). | • Đợt 1 (`30%`): `6.747.769 VNĐ`<br>• Đợt 2 (`40%`): `8.997.025 VNĐ`<br>• Đợt 3 (`30%`): `6.747.769 VNĐ`<br>• **Tổng (`100%`):** **`22.492.563 VNĐ`** |
| **Bảo đảm dự thầu** *(khung 1%–3%)* | Chọn **`2%` giá gói thầu** (bằng thư bảo lãnh ngân hàng hoặc đặt cọc chuyển khoản), có hiệu lực `30` ngày kể từ ngày đóng thầu. | **`449.851 VNĐ`** |
| **Bảo đảm thực hiện hợp đồng** *(khung 2%–10%)* | Chọn **`5%` giá trị hợp đồng trúng thầu**, nộp trước khi hợp đồng có hiệu lực; hoàn trả sau khi nhà thầu hoàn tất nghĩa vụ bàn giao và kích hoạt bảo hành. | **`1.124.628 VNĐ`** *(tính trên BAC)* |
| **Thời gian bảo hành** | **`12 tháng`** kể từ ngày ký biên bản nghiệm thu bàn giao cuối cùng (`M1.6`). Phạm vi: sửa lỗi phần mềm phát sinh, cập nhật vá lỗi bảo mật thư viện, hỗ trợ vận hành mô-đun AI khi nhà cung cấp thay đổi phiên bản API theo SLA mục `1.3.B`. | Miễn phí trong thời gian bảo hành |
| **Phạt chậm tiến độ** | Phạt **`0,1%` giá trị phần hợp đồng bị chậm cho mỗi ngày chậm** so với mốc Baseline (nếu không thuộc sự kiện bất khả kháng hoặc do Chủ đầu tư). Tổng mức phạt chậm tiến độ **tối đa không quá `8%` giá trị phần nghĩa vụ bị vi phạm** *(tham chiếu Điều 301 Luật Thương mại 2005)*. Chậm quá **`15` ngày lịch** trên đường găng mà không có kế hoạch khắc phục được duyệt, Chủ đầu tư có quyền đơn phương chấm dứt hợp đồng và tịch thu bảo đảm thực hiện HĐ. | Ví dụ chậm `1` ngày trên toàn HĐ (mức BAC): `22.493 VNĐ/ngày`; trần phạt `8%`: `1.799.405 VNĐ` |

#### B. Thang 100 điểm đánh giá kỹ thuật (Ngưỡng đạt: **`≥ 75/100`**)

| Mã tiêu chí | Nhóm tiêu chí đánh giá kỹ thuật | Điểm tối đa | Điểm sàn yêu cầu | Mô tả thang chấm |
| :---: | :--- | :---: | :---: | :--- |
| **KT1** | **Kiến trúc hệ thống, thiết kế CSDL & UI/UX** | **25** | `≥ 15` | Kiến trúc rõ ràng (FE/BE/DB/AI tách lớp), chuẩn hóa ERD, giao diện responsive Calendar/Kanban trực quan, thân thiện sinh viên. |
| **KT2** | **Giải pháp mô-đun AI lập kế hoạch & *Adaptive Rescheduling*** | **30** | `≥ 18` | Chiến lược Prompt/JSON structured output, rule-layer chống trùng lịch cố định, xử lý *task breakdown*, *Adaptive Rescheduling*, phương án fallback khi LLM lỗi/timeout. |
| **KT3** | **Kế hoạch kiểm thử, UAT & cam kết SLA** | **20** | `≥ 12` | Test Plan bao phủ API & đầu ra AI, kịch bản UAT rõ ràng (`≥ 30` sinh viên), cam kết đầy đủ SLA mục `1.3.B` (uptime, latency, bảo mật, P1/P2/P3). |
| **KT4** | **Năng lực nhân sự chủ chốt (`PM`, `Tech Lead`, `QA`) & quy trình QLDA** | **15** | `≥ 9` | Kinh nghiệm thực chiến phù hợp đề tài, có kinh nghiệm LLM API, quy trình Git/GitHub Projects/review code rõ ràng. |
| **KT5** | **Kế hoạch triển khai, bàn giao, đào tạo & bảo hành 12 tháng** | **10** | — | Tiến độ chi tiết khớp `64` ngày hiệu dụng / `112` ngày lịch, kế hoạch quản lý rủi ro, HDSD & quy trình bảo hành `12` tháng khả thi. |
| | **TỔNG CỘNG** | **100** | **`≥ 75`** | *Nhà thầu có tổng điểm `< 75/100` **hoặc** dưới điểm sàn ở bất kỳ tiêu chí `KT1–KT4` nào sẽ **bị loại ở bước kỹ thuật**.* |

---

## PHẦN 2. THỰC HÀNH CHẤM THẦU 3 NHÀ THẦU (NT-A, NT-B, NT-C)

### 2.1. Công thức và quy trình đánh giá

Áp dụng phương pháp **Kết hợp Kỹ thuật (`30%`) + Giá (`70%`)**, ngưỡng đạt kỹ thuật **`≥ 75/100`**:

1. **Bước 1 — Đánh giá sơ bộ & Năng lực kinh nghiệm:** Cả 3 nhà thầu (`NT-A`, `NT-B`, `NT-C`) đều hợp lệ về tư cách pháp lý, nộp đủ bảo đảm dự thầu (`449.851 VNĐ`) và giá dự thầu đều **không vượt giá gói thầu** (`BAC = 22.492.563 VNĐ`).
2. **Bước 2 — Đánh giá kỹ thuật (thang 100 điểm):** Loại bỏ nhà thầu có $Đ_{\text{KT},i} < 75$ (hoặc vi phạm điểm sàn tiêu chí). **Không đưa giá dự thầu của nhà thầu bị loại vào $G_{\min (\text{đạt KT})}$.**
3. **Bước 3 — Tính điểm giá & điểm tổng hợp** *(chỉ cho các nhà thầu đạt KT)*:

$$Đ_{\text{Giá},i} = \frac{G_{\min (\text{đạt KT})}}{G_i} \times 100$$

$$Đ_{\text{TH},i} = 0.30 \cdot Đ_{\text{KT},i} + 0.70 \cdot Đ_{\text{Giá},i}$$

---

### 2.2. Hồ sơ đề xuất tóm tắt của 3 nhà thầu

| Thông tin | **NT-A** (EdTech Soft Lab) | **NT-B** (VietWeb Studio) | **NT-C** (QuickDev Freelance Group) |
| :--- | :--- | :--- | :--- |
| **Giá dự thầu ($G_i$)** | **`21.200.000 VNĐ`** *(thấp hơn BAC `5,75%`)* | **`20.500.000 VNĐ`** *(thấp hơn BAC `8,86%`)* | **`18.500.000 VNĐ`** *(rẻ nhất — thấp hơn BAC `17,75%`)* |
| **Điểm nổi bật** | Kiến trúc FE/BE/AI tách lớp rõ; có **rule-layer hậu kiểm chống trùng lịch**; **fallback prompt** khi Gemini lỗi; `Tech Lead` từng triển khai 2 dự án LLM API; cam kết đầy đủ SLA & UAT `40` sinh viên. | Đáp ứng đủ các chức năng cốt lõi và có tích hợp AI lập lịch cơ bản; giá tốt nhất trong nhóm đạt kỹ thuật; quy trình kiểm thử & bảo hành ở mức đạt chuẩn tối thiểu. | Giá rất rẻ do cắt giảm kiểm thử chuyên sâu & thiết kế thủ công; **không đề xuất `Adaptive Rescheduling` hoàn chỉnh**; **không có rule-layer hậu kiểm JSON AI**; thiếu cam kết SLA P1/P2; `Tech Lead` chưa có dự án LLM API thực tế. |

---

### 2.3. Bảng chấm điểm kỹ thuật chi tiết (Thang 100 điểm)

| Mã tiêu chí | Tiêu chí (Điểm tối đa / Sàn) | **NT-A** | **NT-B** | **NT-C** | Ghi chú nhận xét chính |
| :---: | :--- | :-: | :-: | :-: | :--- |
| **KT1** | Kiến trúc hệ thống, CSDL & UI/UX (`25` / sàn `15`) | **23** | **19** | **16** | NT-A thiết kế Figma responsive đầy đủ; NT-C sơ sài ở màn hình Calendar/Kanban trên di động. |
| **KT2** | Giải pháp AI lập lịch & *Adaptive Rescheduling* (`30` / sàn `18`) | **28** | **24** | **17** ❌ | **NT-C dưới điểm sàn KT2 (`17 < 18`):** thiếu tái lập lịch thích ứng, không kiểm chứng trùng giờ & không có fallback LLM. |
| **KT3** | Kế hoạch kiểm thử, UAT & cam kết SLA (`20` / sàn `12`) | **18** | **15** | **11** ❌ | **NT-C dưới điểm sàn KT3 (`11 < 12`):** không có bộ test case chất lượng AI & không cam kết rõ thời gian phản hồi P1/P2. |
| **KT4** | Nhân sự chủ chốt (`PM`, `Tech Lead`, `QA`) & QLDA (`15` / sàn `9`) | **13** | **12** | **11** | NT-A có `Tech Lead` kinh nghiệm LLM API vượt trội; cả 3 đều có đủ 3 vai trò. |
| **KT5** | Kế hoạch triển khai, bàn giao & bảo hành `12` tháng (`10`) | **9** | **7** | **7** | NT-A lập lịch khớp chặt đường găng CPM `64` ngày và quy trình bảo hành rõ. |
| | **TỔNG ĐIỂM KỸ THUẬT ($Đ_{\text{KT},i}$)** | **`91 / 100`** | **`77 / 100`** | **`62 / 100`** | — |
| | **Kết luận đánh giá kỹ thuật (≥ 75/100)** | **ĐẠT** | **ĐẠT** | **KHÔNG ĐẠT (LOẠI)** | **NT-C bị loại, không đưa vào $G_{\min}$** |

---

### 2.4. Bảng chấm điểm giá & tổng hợp xếp hạng (30% Kỹ thuật + 70% Giá)

Xác định giá dự thầu thấp nhất trong nhóm **đạt kỹ thuật**:
$$G_{\min (\text{đạt KT})} = \min(G_A,\; G_B) = \min(21.200.000,\; 20.500.000) = \mathbf{20.500.000\text{ VNĐ}}$$
*(Lưu ý: Giá của **NT-C** là `18.500.000 VNĐ` **không được đưa vào** $G_{\min (\text{đạt KT})}$ vì NT-C đã bị loại ở bước đánh giá kỹ thuật.)*

**Phép tính chi tiết:**
- **NT-A:**
  - $Đ_{\text{Giá},A} = \dfrac{20.500.000}{21.200.000} \times 100 = 96,6981 \approx \mathbf{96,70}$
  - $Đ_{\text{TH},A} = 0,30 \times 91 + 0,70 \times 96,70 = 27,30 + 67,69 = \mathbf{94,99}$ *(chính xác chưa làm tròn: `94,9887`)*
- **NT-B:**
  - $Đ_{\text{Giá},B} = \dfrac{20.500.000}{20.500.000} \times 100 = \mathbf{100,00}$
  - $Đ_{\text{TH},B} = 0,30 \times 77 + 0,70 \times 100,00 = 23,10 + 70,00 = \mathbf{93,10}$

| Nhà thầu | Giá dự thầu $G_i$ (VNĐ) | $Đ_{\text{KT},i}$ (`/100`) | Đạt KT? | $Đ_{\text{Giá},i}$ (`/100`) | $0,30 \cdot Đ_{\text{KT},i}$ | $0,70 \cdot Đ_{\text{Giá},i}$ | **Điểm tổng hợp $Đ_{\text{TH},i}$** | **Xếp hạng** |
| :---: | ---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **NT-A** | `21.200.000` | **`91`** | Đạt | `96,70` | `27,30` | `67,69` | **`94,99`** | **Hạng 1 (Trúng thầu)** |
| **NT-B** | `20.500.000` | **`77`** | Đạt | `100,00` | `23,10` | `70,00` | **`93,10`** | **Hạng 2** |
| **NT-C** | `18.500.000` | **`62`** | **Loại** | *Không xét* | *—* | *—* | *Loại ở bước KT* | **Loại** |

---

### 2.5. Kết luận lựa chọn đơn vị trúng thầu & giải thích

1. **Đơn vị đề xuất trúng thầu:** **Nhà thầu `NT-A` (EdTech Soft Lab)**
   - **Giá trúng thầu đề xuất:** **`21.200.000 VNĐ`** *(thấp hơn giá gói thầu `BAC = 22.492.563 VNĐ` là **`1.292.563 VNĐ`**, tiết kiệm **`5,75%`** ngân sách dự toán).*
   - **Điểm tổng hợp cao nhất:** **`94,99 / 100`** (vượt `NT-B` **`1,89` điểm**).
   - **Giá trị bảo đảm thực hiện hợp đồng (`5%` giá trúng thầu):** **`1.060.000 VNĐ`**.
   - **Lộ trình thanh toán 3 đợt thực tế theo hợp đồng trúng thầu:**
     - Đợt 1 (`30%`): `6.360.000 VNĐ`
     - Đợt 2 (`40%`): `8.480.000 VNĐ`
     - Đợt 3 (`30%`): `6.360.000 VNĐ`
     - Phạt chậm tiến độ (`0,1%`/ngày, tối đa `8%`): `21.200 VNĐ/ngày`, tối đa `1.696.000 VNĐ`.

2. **Giải thích lý do lựa chọn (So sánh 3 nhà thầu):**
   - **Vì sao loại `NT-C` dù giá rẻ nhất (`18.500.000 VNĐ`)?** Trong dự án phần mềm tích hợp AI, nếu chọn nhà thầu không đáp ứng kỹ thuật tối thiểu (`62/100 < 75/100`, trượt điểm sàn cả `KT2` và `KT3`) sẽ dẫn đến rủi ro rất lớn về chi phí sửa lỗi (*rework*), lịch học do AI sinh ra bị trùng giờ hoặc sai định dạng JSON, không có cơ chế *Adaptive Rescheduling* và dễ trễ mốc bảo vệ `28/03/2027`.
   - **Vì sao `NT-A` thắng `NT-B` dù đắt hơn `700.000 VNĐ`?**
     - Về chi phí, `NT-A` chỉ cao hơn `NT-B` **`700.000 VNĐ`** (`+3,41%`), do đó `NT-A` chỉ thua `NT-B` **`3,30` điểm giá** (tương ứng `-2,31` điểm quy đổi ở trọng số `70%`).
     - Về kỹ thuật, `NT-A` vượt trội `NT-B` tới **`14` điểm** (`91` so với `77`, tương ứng `+4,20` điểm quy đổi ở trọng số `30%`) nhờ có **rule-layer chống trùng lịch cố định**, cơ chế **fallback khi LLM API quá tải**, thiết kế UI/UX hoàn chỉnh và đội ngũ `Tech Lead` dày dạn kinh nghiệm tích hợp LLM.
     - Kết quả **`+4,20 - 2,31 = +1,89` điểm** chứng minh **NT-A mang lại giá trị tốt nhất trên mỗi đồng chi phí (*Best Value for Money*)**, vẫn nằm an toàn dưới trần `BAC` (`22.492.563 VNĐ`) và đảm bảo cao nhất xác suất hoàn thành đúng tiến độ đường găng `64` ngày hiệu dụng.

---

## 3. Checklist tự kiểm tra Tệp 04

- [x] Đầy đủ **4 phần HSMT rút gọn** (Thông tin gói thầu, Năng lực kinh nghiệm, Yêu cầu kỹ thuật TOR & SLA, Hợp đồng/Bảo đảm/Thang 100 điểm).
- [x] Giá gói thầu khớp đúng **`BAC = 22.492.563 VNĐ`** *(ghi chú rõ nguồn từ `05_du_toan_chi_phi_va_ha_tang.md` do Tệp 02 hiện chưa có nội dung)*.
- [x] Tiến độ khớp **Baseline Task 04** (`64` ngày hiệu dụng CPM / `112` ngày dương lịch, `07/12/2026` → `28/03/2027`, đủ mốc `M1.1–M1.6`).
- [x] Nêu rõ & giải thích **hình thức lựa chọn nhà thầu** và **loại hợp đồng** theo **Luật Đấu thầu 2023**.
- [x] Có đủ **3 đợt thanh toán** (`30%–40%–30%`), **bảo đảm dự thầu** (`2%` trong khung `1–3%`), **bảo đảm thực hiện HĐ** (`5%` trong khung `2–10%`), **bảo hành `12` tháng**, **phạt chậm tiến độ** & **thang `100` điểm kỹ thuật** (ngưỡng đạt `≥ 75/100`).
- [x] Thực hành chấm **3 nhà thầu (`NT-A`, `NT-B`, `NT-C`)** theo công thức **KT `30%` + Giá `70%`**.
- [x] Có **01 nhà thầu giá rẻ bị loại kỹ thuật (`NT-C`, `62/100 < 75`)** và **không đưa vào $G_{\min}$**.
- [x] So sánh rõ **02 nhà thầu đạt KT (`NT-A` vs `NT-B`)**, kết luận **`NT-A` trúng thầu** kèm phân tích thuyết phục. 
