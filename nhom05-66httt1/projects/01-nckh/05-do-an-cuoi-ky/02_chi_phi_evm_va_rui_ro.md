# 02. Dự Toán Chi Phí (BAC), Quản Trị Giá Trị Đạt Được (EVM) & Sổ Đăng Ký Rủi Ro

## 1. Dự Toán Chi Phí Chính Thức & Ngân Sách Hoàn Thành (BAC)

### 1.1. Cơ sở đơn giá & quy ước kế thừa từ Task 03
- **Giờ công PERT (`E`) kế thừa:** Giữ nguyên **`247.64` giờ công** đã cân bằng tải cho `18/18` gói WBS Cấp 3 từ [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) và [01_tong_hop_du_an_va_baseline.md](./01_tong_hop_du_an_va_baseline.md).
- **Khung đơn giá Junior/Fresher IT Việt Nam (`150.000 – 250.000 VNĐ/giờ`):**

| Vai trò | Thành viên phụ trách | Tổng giờ `E` (giờ) | Đơn giá Junior/Fresher (VNĐ/giờ) | Thành tiền nhân công (VNĐ) |
| :--- | :--- | :---: | :---: | :---: |
| Quản lý dự án (`PM`) | Vũ Hương Lan | `37.99` | `200.000` | `7.598.000` |
| Phân tích nghiệp vụ (`BA`) | Phạm Trường An | `48.16` | `180.000` | `8.668.800` |
| Backend & AI (`BE`) | Nguyễn Hữu Quyết | `51.66` | `250.000` | `12.915.000` |
| Frontend & UI/UX (`FE`) | Cao Thanh Tùng | `44.00` | `200.000` | `8.800.000` |
| Kiểm thử (`QA/Tester`) | Trịnh Thị Thanh Thư | `30.84` | `160.000` | `4.934.400` |
| Chi phí, Rủi ro & Báo cáo (`CR`) | Nguyễn Văn Đa | `34.99` | `150.000` | `5.248.500` |
| **Tổng chi phí nhân công cơ sở** | **6 thành viên** | **`247.64`** | — | **`48.164.700`** |

- **Chi phí Hạ tầng / Cloud & Vận hành cơ sở (`700.000 VNĐ` — kế thừa Task 03):**
  - Hosting Backend/DB dự phòng (nâng gói khi UAT/Demo ở `1.4.1`): `150.000 VNĐ`
  - LLM API Token dự phòng (`Gemini API` khi vượt hạn mức Free Tier ở `1.4.2`): `250.000 VNĐ`
  - Tên miền `.id.vn` / `.xyz` phục vụ Demo (`1.6.1`): `100.000 VNĐ`
  - In ấn báo cáo NCKH & tài liệu nghiệm thu (`1.6.2`): `200.000 VNĐ`
- **Quỹ dự phòng rủi ro (`Contingency Reserve`):** **`10%`** trên tổng chi phí cơ sở (`48.864.700 VNĐ` × `10%` = **`4.886.470 VNĐ`**).
- **Tổng ngân sách khi hoàn thành (`BAC — Budget at Completion`):** **`53.751.170 VNĐ`**.

### 1.2. Bảng phân bổ Planned Value (PV) theo từng Milestone (`M1.1` – `M1.6`)

| Milestone (WBS Cấp 2) | Thời gian kế hoạch | Các gói WBS Cấp 3 | Tổng giờ `E` | Chi phí nhân công (VNĐ) | Hạ tầng / Cloud (VNĐ) | Chi phí cơ sở (VNĐ) | Dự phòng 10% (VNĐ) | **Planned Value — PV (VNĐ)** | Tỷ trọng BAC |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`M1.1`** Khởi tạo & QLDA | `2026-12-07` → `2026-12-20` *(1.1.3 tới 03-28)* | `1.1.1, 1.1.2, 1.1.3` | `32.66` | `5.745.500` | `0` | `5.745.500` | `574.550` | **`6.320.050`** | `11.76%` |
| **`M1.2`** Khảo sát & Phân tích | `2026-12-14` → `2027-01-24` | `1.2.1, 1.2.2, 1.2.3` | `34.66` | `6.055.400` | `0` | `6.055.400` | `605.540` | **`6.660.940`** | `12.39%` |
| **`M1.3`** Thiết kế & Mô hình AI | `2027-01-11` → `2027-02-07` | `1.3.1, 1.3.2, 1.3.3` | `41.66` | `8.941.900` | `0` | `8.941.900` | `894.190` | **`9.836.090`** | `18.30%` |
| **`M1.4`** Phát triển & Tích hợp AI | `2027-02-01` → `2027-03-14` | `1.4.1, 1.4.2, 1.4.3` | `68.33` | `14.872.500` | `400.000` | `15.272.500` | `1.527.250` | **`16.799.750`** | `31.25%` |
| **`M1.5`** Kiểm thử & UAT | `2027-01-25` → `2027-03-28` | `1.5.1, 1.5.2, 1.5.3` | `35.67` | `6.158.800` | `0` | `6.158.800` | `615.880` | **`6.774.680`** | `12.60%` |
| **`M1.6`** Demo & Báo cáo NCKH | `2027-01-25` → `2027-03-28` | `1.6.1, 1.6.2, 1.6.3` | `34.66` | `6.390.600` | `300.000` | `6.690.600` | `669.060` | **`7.359.660`** | `13.69%` |
| **TỔNG CỘNG (`BAC`)** | **16 tuần (`112` ngày)** | **18 gói WBS** | **`247.64`** | **`48.164.700`** | **`700.000`** | **`48.864.700`** | **`4.886.470`** | **`53.751.170`** | **`100.00%`** |

---

## 2. Bài Toán Quản Trị Giá Trị Đạt Được (EVM) Tại Mốc Giả Lập 50% Thời Gian

### 2.1. Thiết lập kịch bản tại mốc 50% thời gian (`Tuần 8` — `2027-01-31`)
- **Giá trị kế hoạch (`PV`):** Theo lịch biểu gốc, đến hết Tuần 8 (`2027-01-31`, mốc 50% của khung 16 tuần), dự án dự kiến hoàn thành trọn vẹn 3 Milestone đầu tiên (`M1.1`, `M1.2`, `M1.3`):
  $$\text{PV} = 6.320.050 + 6.660.940 + 9.836.090 = \mathbf{22.817.080\text{ VNĐ}}$$
- **Giá trị đạt được thực tế (`EV`):** Trong thực tế triển khai, `M1.1` và `M1.2` đạt `100%` (`12.980.990 VNĐ`), nhưng `M1.3` mới hoàn thành `1.3.2` (ERD) và khoảng `60%` khối lượng của `1.3.1`, `1.3.3` (`7.300.000 VNĐ`) do trùng lịch thi học kỳ Tuần 5–6 và phải chỉnh sửa lại cấu trúc JSON Prompt AI:
  $$\text{EV} = 6.320.050 + 6.660.940 + 7.300.000 = \mathbf{20.280.990\text{ VNĐ}}$$
- **Chi phí thực tế (`AC`):** Để xử lý phát sinh chỉnh sửa SRS/Prompt AI (`1.3.3`) và thử nghiệm sớm API, tổng chi phí thực tế ghi nhận đến hết Tuần 8 là:
  $$\text{AC} = \mathbf{23.500.000\text{ VNĐ}}$$

### 2.2. Tính toán 6 chỉ số EVM và đánh giá hiện trạng

| Chỉ số EVM | Công thức tính | Thay số & Kết quả | Đánh giá trạng thái |
| :--- | :--- | :--- | :--- |
| **1. Sai lệch tiến độ (`SV`)** | $\text{SV} = \text{EV} - \text{PV}$ | $20.280.990 - 22.817.080 = \mathbf{-2.536.090\text{ VNĐ}}$ | **Trễ tiến độ** (`SV < 0`) |
| **2. Sai lệch chi phí (`CV`)** | $\text{CV} = \text{EV} - \text{AC}$ | $20.280.990 - 23.500.000 = \mathbf{-3.219.010\text{ VNĐ}}$ | **Vượt chi phí** (`CV < 0`) |
| **3. Chỉ số hiệu suất tiến độ (`SPI`)** | $\text{SPI} = \dfrac{\text{EV}}{\text{PV}}$ | $\dfrac{20.280.990}{22.817.080} = \mathbf{0.8889} \ (\approx \mathbf{0.89})$ | Đạt `88.89%` tốc độ kế hoạch (`SPI < 1.0`) |
| **4. Chỉ số hiệu suất chi phí (`CPI`)** | $\text{CPI} = \dfrac{\text{EV}}{\text{AC}}$ | $\dfrac{20.280.990}{23.500.000} = \mathbf{0.8630} \ (\approx \mathbf{0.86})$ | Hiệu suất đạt `86.30%` (`CPI < 1.0`) |
| **5. Ước lượng khi hoàn thành (`EAC`)** | $\text{EAC} = \dfrac{\text{BAC}}{\text{CPI}}$ | $\dfrac{53.751.170}{0.8630} = \mathbf{62.282.586\text{ VNĐ}}$ | Dự báo tổng chi phí tăng so với `BAC` ban đầu |
| **6. Sai lệch ngân sách cuối kỳ (`VAC`)** | $\text{VAC} = \text{BAC} - \text{EAC}$ | $53.751.170 - 62.282.586 = \mathbf{-8.531.416\text{ VNĐ}}$ | Nguy cơ thâm hụt **`~8,53 triệu VNĐ`** nếu không can thiệp |

### 2.3. Đề xuất 02 hành động điều chỉnh (Corrective Actions)
1. **Hành động 1 — Kéo lại tiến độ (`SPI = 0.89 → >= 1.0`) bằng Fast Tracking trên Đường găng:**
   - Khóa cứng **API Contract (Swagger) & Mock JSON Schema** ngay đầu Tuần 9 để `QA` (`1.5.2`) và `FE` (`1.4.3`) triển khai song song kiểm thử giao diện/luồng nghiệp vụ thay vì chờ `1.4.2` hoàn tất 100%, giúp bù đắp phần chậm ở cuối `M1.3` và giữ nguyên mốc `M1.4` (`2027-03-14`).
2. **Hành động 2 — Kiểm soát chi phí (`CPI = 0.86 → ~1.0`) bằng tối ưu đơn giá phân công & Free Tier:**
   - Tối ưu chi phí nhân công bằng cách chuyển các tác vụ tạo *seed data*, viết tài liệu API/hướng dẫn sử dụng và test case sang cho các thành viên đang dư tải có đơn giá thấp hơn (`CR` `150k/h`, `QA` `160k/h`) thay vì dồn vào `BE` (`250k/h`).
   - Áp dụng triệt để **Gemini API Free Tier + Rule-based Fallback (`CR-01`)** trong giai đoạn dev/test để không phát sinh thêm chi phí token ngoài dự kiến, từng bước thu hẹp mức thâm hụt `VAC`.

---

## 3. Sổ Đăng Ký Rủi Ro (Risk Register)

### 3.1. Quy ước chấm điểm & phân loại rủi ro
- **Xác suất ($P$)** và **Mức độ tác động ($I$):** Chấm theo thang `1–5` (`1`: Rất thấp, `2`: Thấp, `3`: Trung bình, `4`: Cao, `5`: Rất cao).
- **Điểm rủi ro ($\text{Score} = P \times I$):** `15–25`: **Cao** *(bắt buộc gắn Issue # và nhãn `risk:high`)* | `8–12`: **Trung bình** | `1–6`: **Thấp**.

### 3.2. Bảng Sổ đăng ký rủi ro (10 rủi ro thực tế)

| Mã RR | Mô tả rủi ro thực tế (Nguyên nhân → Hậu quả) | Gói WBS liên quan | $P$ (1–5) | $I$ (1–5) | Điểm ($P \times I$) | Mức độ | Chiến lược ứng phó | Kế hoạch hành động cụ thể | Risk Owner | Issue # gắn kết |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: |
| **`R01`** | **LLM API trả sai định dạng JSON hoặc vượt giới hạn RPM/RPD Free Tier:** Khi nhiều người cùng test sinh lịch/tái lập lịch, Gemini API lỗi rate limit hoặc trả text sai schema → Treo tính năng AI cốt lõi. | `1.3.3`, `1.4.2` | `4` | `5` | **`20`** | **Cao** | **Mitigate** *(Giảm thiểu)* | Chuẩn hóa JSON Schema + retry; cài đặt **Rule-based / Heuristic Fallback (`CR-01`)** tự động xếp lịch không trùng TKB khi API lỗi; dự phòng `250.000 VNĐ` nâng gói. | Nguyễn Hữu Quyết (`BE`) | **`#11`** *(nhãn `risk:high`)* |
| **`R02`** | **Chậm tích hợp Frontend–Backend & lỗi hiển thị lịch trên nhiều màn hình:** Lệch API Contract giữa `1.4.1`/`1.4.2` và `1.4.3`, lỗi render Calendar/Kanban → Trễ Đường găng `1.4.3` (làm trượt mốc `M1.4`). | `1.4.3` | `4` | `4` | **`16`** | **Cao** | **Mitigate** *(Giảm thiểu)* | Khóa sớm Swagger API Contract & Mock JSON từ `W10`; dùng thư viện UI chuẩn; ghép `BE` & `BA` hỗ trợ `FE` ghép API nếu trễ quá `3` ngày. | Cao Thanh Tùng (`FE`) | **`#12`** *(nhãn `risk:high`)* |
| **`R03`** | **Nghẽn cổ chai nhân sự chủ chốt (`SPOF`) ở Backend/AI:** Duy nhất `BE` đạt `3–4/5` ở CSDL, API & LLM; nếu `BE` ốm hoặc bận lịch thi → Đứng toàn bộ tiến độ `1.4.1`, chặn `FE` và `QA`. | `1.3.2`, `1.4.1` | `3` | `5` | **`15`** | **Cao** | **Mitigate** *(Giảm thiểu)* | Thực hiện `Pair Work` và chỉ định **Phạm Trường An (`BA`)** làm `Backup` phần ERD/CSDL, **Cao Thanh Tùng (`FE`)** hỗ trợ API phụ; tài liệu hóa toàn bộ prompt & schema trên GitHub. | Vũ Hương Lan (`PM`) | **`#10`** *(nhãn `risk:high`)* |
| **`R04`** | **Sinh viên bỏ lịch/trùng lịch thi học kỳ & nghỉ Tết Nguyên Đán (`W05–W10`):** Giảm công suất thực tế xuống `3.5–4.5h/tuần` → Dồn việc sang cuối kỳ, quá tải cục bộ. | `1.2.3`, `1.3.1`, `1.4.1` | `4` | `3` | **`12`** | **Trung bình** | **Avoid** *(Né tránh)* | Đã trừ sẵn `4` tuần thi/Tết vào khung `16` tuần dương lịch và chạy *Resource Leveling* cuốn chiếu (`0` thành viên `> 100%`). | Nguyễn Văn Đa (`CR`) | — |
| **`R05`** | **Thiếu hụt khoảng trống kỹ năng `QA` đối với kiểm thử đầu ra AI (`Skill Gap -2`):** `QA` chưa quen đánh giá chất lượng lịch do LLM sinh ra → Bỏ sót bug logic xếp lịch trước UAT. | `1.5.2` | `3` | `4` | **`12`** | **Trung bình** | **Mitigate** *(Giảm thiểu)* | `BE` & `BA` xây dựng sẵn bộ *Checklist tiêu chí chấm đầu ra AI* (`0%` trùng TKB cố định, đúng ưu tiên deadline) và cùng `QA` review test case sớm. | Trịnh Thị Thanh Thư (`QA`) | — |
| **`R06`** | **Phình phạm vi (*Scope Creep*) sang kết nối SIS/LMS trường hoặc làm app Mobile Native:** Yêu cầu phát sinh từ góp ý UAT vượt năng lực 12 tuần → Trễ hạn chót `28/03/2027`. | `1.1.1`, `1.5.3` | `3` | `4` | **`12`** | **Trung bình** | **Avoid** *(Né tránh)* | Khóa chặt ranh giới *Out-of-Scope* trong Tuyên bố phạm vi; mọi đề xuất mới bắt buộc đi qua quy trình phiếu **Change Request (`CR`)** do `PM` phê duyệt. | Phạm Trường An (`BA`) | — |
| **`R07`** | **Dịch vụ Cloud Free Tier (Render/Railway/Supabase) bị ngủ đông (*cold start*) hoặc hết hạn mức giờ chạy khi Demo/UAT:** Phản hồi chậm khi giảng viên/sinh viên nghiệm thu. | `1.4.1`, `1.6.1` | `3` | `3` | **`9`** | **Trung bình** | **Transfer** *(Chuyển giao)* | Sử dụng hạ tầng Cloud ổn định từ *GitHub Student Developer Pack* hoặc chuyển gánh nặng chạy thử sang môi trường **Docker `localhost` dự phòng** kèm seed data sẵn. | Nguyễn Hữu Quyết (`BE`) | — |
| **`R08`** | **Số lượng phản hồi khảo sát (`1.2.1`) hoặc mẫu thử nghiệm UAT (`1.5.3`) không đạt chỉ tiêu tối thiểu:** Sinh viên ít tương tác hoặc trả lời qua loa → Thiếu dữ liệu tin cậy cho báo cáo NCKH. | `1.2.1`, `1.5.3` | `3` | `3` | **`9`** | **Trung bình** | **Mitigate** *(Giảm thiểu)* | Phát hành Google Forms sớm trong phạm vi lớp `66HTTT1` & các lớp liên quan; `PM` & `CR` trực tiếp điều phối nhắc lịch và chuẩn bị sẵn `50` bộ kịch bản giả lập kiểm chứng. | Phạm Trường An (`BA`) | — |
| **`R09`** | **Xung đột Git / mất đồng bộ tài liệu giữa 6 thành viên:** Commit trực tiếp lên `main` hoặc ghi đè file của nhau khi làm song song cuối kỳ. | `1.1.3`, `1.6.2` | `2` | `4` | **`8`** | **Trung bình** | **Avoid** *(Né tránh)* | Khóa nhánh `main`, bắt buộc thao tác `100%` trên nhánh `nhom05-66httt1`, đặt tên file tách bạch và `PM` kiểm duyệt PR trước khi merge. | Vũ Hương Lan (`PM`) | — |
| **`R10`** | **Chi phí in ấn báo cáo NCKH & tên miền phát sinh nhẹ (~`50k–100k` VNĐ):** Giá in màu hoặc gia hạn tên miền Demo thay đổi nhẹ vào cuối kỳ. | `1.6.1`, `1.6.2` | `2` | `2` | **`4`** | **Thấp** | **Accept** *(Chấp nhận)* | Chấp nhận rủi ro nhỏ và sử dụng trực tiếp khoản **Quỹ dự phòng `10%`** (`4.886.470 VNĐ` / `70.000 VNĐ` dự phòng trực tiếp) khi phát sinh. | Nguyễn Văn Đa (`CR`) | — |

> **Xác nhận gắn Issue cho 3 rủi ro mức Cao (`Score >= 15`):**
> - **`R01`** (`Score = 20`) → Gắn GitHub Issue **`#11`** (`1.4.2` — nhãn `risk:high`)
> - **`R02`** (`Score = 16`) → Gắn GitHub Issue **`#12`** (`1.4.3` — nhãn `risk:high`)
> - **`R03`** (`Score = 15`) → Gắn GitHub Issue **`#10`** (`1.4.1` — nhãn `risk:high`)
