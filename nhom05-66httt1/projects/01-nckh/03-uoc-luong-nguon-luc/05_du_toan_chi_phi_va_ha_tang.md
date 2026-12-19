# Dự Toán Chi Phí, Hạ Tầng, Công Cụ Và Dữ Liệu Dự Án NCKH

- **Đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** Nhóm 05 – Lớp 66HTTT1 (`nhom05-66httt1`)
- **Phạm vi tài liệu:** Ước lượng và đánh giá tính khả thi của các nhóm nguồn lực phi nhân sự (Hạ tầng tính toán, Phần mềm/Công cụ/APIs, Dữ liệu) và Dự toán ngân sách + Quỹ dự phòng rủi ro (RBS Nhóm 2, 3, 4).

---

## 1. Ước Lượng Hạ Tầng Tính Toán & Thiết bị (RBS Nhóm 2)

Do ứng dụng được xây dựng dưới dạng **Web App (MVP)** tích hợp mô hình ngôn ngữ lớn thông qua **LLM API** (không tự huấn luyện LLM từ đầu), nhu cầu phần cứng tập trung vào máy tính phát triển của thành viên và hạ tầng triển khai (hosting + database) nhẹ, chi phí thấp.

| STT | Thành phần hạ tầng | Thông số / Cấu hình dự kiến | Mục đích sử dụng | Đơn vị đo | Khối lượng | Chi phí dự kiến |
| :-: | :--- | :--- | :--- | :---: | :---: | ---: |
| 1 | **Máy tính cá nhân (6 thành viên)** | CPU Core i5/Ryzen 5+, RAM 8–16 GB, SSD 256 GB+, GPU tích hợp *(không yêu cầu GPU rời/VRAM cao do gọi LLM qua API)* | Lập trình Frontend/Backend, chạy local server, kiểm thử, soạn báo cáo | Máy | 6 máy | 0 VNĐ *(tài sản sẵn có)* |
| 2 | **Frontend Hosting (Vercel / Netlify)** | Gói Hobby/Free *(giới hạn: 100 GB bandwidth/tháng, 100 lần deploy/ngày, HTTPS tự động)* | Triển khai giao diện web ứng dụng | Tháng | 3 tháng | 0 VNĐ |
| 3 | **Backend & AI Service Hosting (Render / Railway)** | 512 MB – 1 GB RAM, 0.5–1 vCPU *(giới hạn Free Tier: 750 giờ/tháng, ngủ đông sau 15 phút không có request)* | Chạy API server, xử lý logic lập lịch & gọi LLM API | Tháng | 3 tháng | 0 – 150.000 VNĐ |
| 4 | **Database Hosting (Supabase / MongoDB Atlas / Neon)** | PostgreSQL/NoSQL Free Tier *(giới hạn: 500 MB storage, 2 GB bandwidth/tháng, tối đa 2 project active)* | Lưu trữ hồ sơ sinh viên, môn học, lịch học, tiến độ | Tháng | 3 tháng | 0 VNĐ |

---

## 2. Ước Lượng Phần Mềm, Công Cụ, APIs & Dữ Liệu (RBS Nhóm 3)

### 2.1. Phần mềm & Công cụ phát triển
| STT | Công cụ / Phần mềm | Loại giấy phép | Mục đích sử dụng | Số lượng | Chi phí |
| :-: | :--- | :--- | :--- | :---: | ---: |
| 1 | VS Code / Cursor / GitHub Copilot (Student) | Miễn phí / GitHub Education | Soạn thảo mã nguồn, debug | 6 tài khoản | 0 VNĐ |
| 2 | Git & GitHub / GitHub Projects | Miễn phí | Quản lý mã nguồn, phân công Issues & tiến độ | 6 tài khoản | 0 VNĐ |
| 3 | Figma (Free / Education) | Miễn phí | Thiết kế UI/UX, wireframe giao diện web | 6 tài khoản | 0 VNĐ |
| 4 | Postman / Swagger | Miễn phí | Kiểm thử API Backend & luồng gọi LLM | 6 tài khoản | 0 VNĐ |
| 5 | Thư viện mã nguồn mở (React/Next.js, FastAPI/Express, TailwindCSS...) | MIT / Apache 2.0 | Xây dựng giao diện và backend hệ thống | Trọn bộ | 0 VNĐ |

### 2.2. APIs bên thứ ba & Dữ liệu NCKH
| STT | Thành phần | Quy mô / Định mức ước lượng | Nguồn cung cấp | Chi phí dự kiến |
| :-: | :--- | :--- | :--- | ---: |
| 1 | **LLM API (Gemini API / OpenAI API)** | ~2.000.000 – 5.000.000 tokens; **hạn mức Free Tier (Gemini):** tối đa 15 RPM (request/phút), 1.000.000 TPM (token/phút), 1.500 RPD/ngày | Google AI Studio (Free tier) hoặc OpenAI API trả phí theo token | 0 – 250.000 VNĐ |
| 2 | **Bộ dữ liệu kịch bản học tập mẫu (Synthetic + Khảo sát)** | 50–100 bộ dữ liệu môn học, thời khóa biểu, deadline mẫu; **dung lượng ước tính:** `< 10 MB` (JSON/CSV) | Tự tổng hợp từ chương trình đào tạo 66HTTT1 & khảo sát sinh viên (**giấy phép:** sử dụng nội bộ NCKH, có sự đồng ý của người tham gia) | 0 VNĐ |
| 3 | **Dữ liệu đánh giá thực nghiệm (User Testing)** | 30–50 phiếu khảo sát mức độ hài lòng & độ chính xác lịch học; **dung lượng ước tính:** `< 20 MB` | Thu thập qua Google Forms (**giấy phép & pháp lý:** ẩn danh hoàn toàn, không thu thập dữ liệu nhạy cảm) | 0 VNĐ |

---

## 3. Dự Toán Ngân Sách & Quỹ Dự Phòng (RBS Nhóm 4)

### 3.1. Chi phí trực tiếp (Tiền mặt sinh viên chi trả)
| Hạng mục | Diễn giải | Thành tiền (VNĐ) |
| :--- | :--- | ---: |
| Hosting Backend / Database (dự phòng nâng gói nếu Free Tier ngủ đông) | 3 tháng × ~50.000 VNĐ (nếu cần) | 150.000 |
| LLM API (Gemini / OpenAI dự phòng vượt hạn mức miễn phí) | Nạp credit thử nghiệm prompt & user testing | 250.000 |
| Tên miền `.id.vn` / `.xyz` (tùy chọn cho bản demo) | Đăng ký 1 năm (hoặc dùng miễn phí `.id.vn` cho sinh viên) | 100.000 |
| In ấn tài liệu, báo cáo NCKH, biểu mẫu khảo sát | In bản thảo góp ý & bản nộp hội đồng | 200.000 |
| **Tổng chi phí trực tiếp (Base Cost)** | | **700.000 VNĐ** |

### 3.2. Chi phí nhân công quy đổi giả định (Thực hành lập dự toán CNTT — đồng bộ với `02_` và `03_`)
> *Lưu ý: Đây là chi phí quy đổi giả định theo mức lương thực tập sinh/junior để thực hành lập dự toán dự án CNTT, không phải chi phí tiền mặt thực chi.*

| Vai trò | Giờ công `E` sau cân bằng (`03_`) | Đơn giá giả định (VNĐ/giờ) | Thành tiền cơ sở (VNĐ) | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| Project Manager (`PM` — Vũ Hương Lan) | `37.99` | `80.000` | `3.039.200` | Điều phối tiến độ, review, kiểm soát phạm vi & hỗ trợ tài liệu |
| Phân tích nghiệp vụ (`BA` — Phạm Trường An) | `48.16` | `70.000` | `3.371.200` | Khảo sát, phân tích yêu cầu, viết SRS & hỗ trợ thiết kế |
| Lập trình Backend & AI (`BE/AI` — Nguyễn Hữu Quyết) | `51.66` | `90.000` | `4.649.400` | Thiết kế CSDL, Backend API, prompt & mô-đun AI lập lịch |
| Lập trình Frontend & UI/UX (`FE` — Cao Thanh Tùng) | `44.00` | `80.000` | `3.520.000` | Thiết kế UI/UX Figma, giao diện web responsive & tích hợp API |
| Kiểm thử chất lượng (`QA` — Trịnh Thị Thanh Thư) | `30.84` | `65.000` | `2.004.600` | Test Plan, Test Case, kiểm thử API/AI & điều phối UAT |
| Chi phí, Rủi ro & Báo cáo (`CR` — Nguyễn Văn Đa) | `34.99` | `65.000` | `2.274.350` | Dự toán chi phí, Risk Register & tổng hợp báo cáo NCKH |
| **Tổng chi phí nhân công quy đổi cơ sở** | **`247.64`** | — | **`18.858.750`** | Cộng dự phòng `15%` (`2.828.813 VNĐ`) = **`21.687.563 VNĐ`** |

### 3.3. Khoản dự phòng rủi ro (Contingency Reserve: 15%) và Tổng dự toán
- **Tỷ lệ áp dụng:** **15%** tách riêng trên cả chi phí trực tiếp và nhân công quy đổi (nằm trong khung chuẩn `10%–20%`).
- **Chi phí trực tiếp:** `700.000 VNĐ` cơ sở + `105.000 VNĐ` dự phòng (`15%`) = **`805.000 VNĐ`** (~`134.167 VNĐ`/thành viên cho **6 thành viên**).
- **Tổng dự toán toàn dự án (Trực tiếp + Nhân công quy đổi + Dự phòng 15%):** `19.558.750 VNĐ` cơ sở + `2.933.813 VNĐ` dự phòng = **`22.492.563 VNĐ`**.

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu & Ngân Sách

1. **Tính khả thi về Hạ tầng & Phần cứng:**
   - **Đánh giá:** **Khả thi cao.** Hệ thống không tự huấn luyện mô hình Deep Learning nặng mà gọi LLM qua API, nên máy tính cá nhân hiện có của 6 thành viên (RAM 8–16 GB) hoàn toàn đáp ứng tốt việc lập trình và chạy thử nghiệm.
   - **Phương án dự phòng miễn phí:** Nếu gói miễn phí của Render/Railway bị giới hạn giờ chạy hoặc ngủ đông (cold start), nhóm chuyển sang dùng **GitHub Student Developer Pack** (tín dụng Azure/DigitalOcean miễn phí) hoặc chạy demo trực tiếp trên môi trường local kết hợp tunnel (ngrok/Cloudflare Tunnel).

2. **Tính khả thi về Dữ liệu & Pháp lý:**
   - **Đánh giá:** **Khả thi.** Dữ liệu đầu vào là thời khóa biểu, môn học và deadline do sinh viên tự nguyện cung cấp khi tham gia thử nghiệm (không thu thập dữ liệu nhạy cảm như CCCD, mật khẩu cổng đào tạo trường).
   - **Phương án đảm bảo:** Dữ liệu khảo sát qua Google Forms được ẩn danh trước khi đưa vào báo cáo NCKH.

3. **Tính khả thi về Ngân sách & Chi phí API:**
   - **Đánh giá:** **Khả thi với mức chi trả sinh viên** (~`134.167 VNĐ`/người cho toàn bộ dự án khi chia 6 thành viên).
   - **Phương án tối ưu chi phí (0 VNĐ cho LLM):** Ưu tiên sử dụng **Google Gemini API (Free Tier)** trong suốt giai đoạn phát triển và kiểm thử nội bộ; chỉ dùng khoản ngân sách dự phòng cho OpenAI/Gemini trả phí nếu lưu lượng thử nghiệm thực tế vượt quá giới hạn request/phút (RPM) của gói miễn phí.
