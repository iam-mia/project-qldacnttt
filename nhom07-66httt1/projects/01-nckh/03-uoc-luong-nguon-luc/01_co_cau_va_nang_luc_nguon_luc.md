# 01. Cơ Cấu Nguồn Lực (RBS), Ma Trận Kỹ Năng Và Quỹ Giờ Khả Dụng

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Phùng Minh Anh (Nhóm trưởng / PM – STT 1) · **Phiên bản:** 1.0 · **Ngày:** 09/12/2026  
> **Đường cơ sở tham chiếu:** `03_wbs_phan_ra_cong_viec.md` (08 tuần, 22 gói công việc WBS Cấp 3), `02_tuyen_bo_pham_vi.md` (Prototype Web: Next.js + Tailwind CSS, Python FastAPI, SQLite/PostgreSQL 15).

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS – Resource Breakdown Structure)

Toàn bộ nguồn lực phục vụ đề tài NCKH **SmartOutfit** trong khung **08 tuần** được phân rã thành **04 nhóm nguồn lực** theo chuẩn RBS:

```text
0.0 Nguồn lực Dự án SmartOutfit (08 tuần)
├── 1.0 Nhân lực (Human Resources)
│   ├── 1.1 Quản lý dự án (PM) – Phùng Minh Anh
│   ├── 1.2 Phân tích nghiệp vụ & Khảo sát (BA) – Vũ Tuấn Khanh
│   ├── 1.3 Kiến trúc hệ thống & Thuật toán (Tech Lead) – Đặng Xuân Minh
│   ├── 1.4 Phát triển Prototype Web (Dev Frontend/Backend) – Vũ Huy Hoàng
│   └── 1.5 Đảm bảo chất lượng & Kiểm thử (QA) – Trần Thị Anh Thư
├── 2.0 Hạ tầng tính toán & Thiết bị (Hardware / Compute)
│   ├── 2.1 Laptop cá nhân (05 máy phục vụ code, chạy localhost, soạn tài liệu)
│   ├── 2.2 Môi trường chạy thử cục bộ (Localhost Node.js + FastAPI + SQLite)
│   └── 2.3 Điện thoại cá nhân (kiểm thử giao diện Web responsive)
├── 3.0 Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)
│   ├── 3.1 Công cụ phát triển & quản lý (VS Code, Git/GitHub, GitHub Projects, Draw.io)
│   ├── 3.2 Thư viện mã nguồn mở (React/Next.js, Tailwind CSS, Python FastAPI, SQLite)
│   ├── 3.3 API bên ngoài (OpenWeatherMap Free Tier – tuỳ chọn mở rộng / dữ liệu giả lập)
│   └── 3.4 Bộ dữ liệu NCKH (CSDL tủ đồ mẫu >= 50 món đồ + dữ liệu khảo sát >= 10 người dùng)
└── 4.0 Ngân sách & Dự phòng (Budget & Contingency)
    ├── 4.1 Chi phí trực tiếp (0 VNĐ – tận dụng mã nguồn mở & thiết bị sẵn có)
    ├── 4.2 Chi phí nhân công quy đổi giả định (phục vụ thực hành dự toán CNTT)
    └── 4.3 Quỹ dự phòng rủi ro ước lượng (Contingency Reserve: 15% tổng nỗ lực)
```

---

## 2. Quỹ Thời Gian Khả Dụng Thực Tế Của Nhân Lực (Available Hours)

### 2.1. Công thức và giả định tính toán
- **Thời gian thực hiện dự án:** `08 tuần` liên tục (từ Tuần 1 đến Tuần 5).
- **Quỹ giờ rảnh thực tế mỗi tuần:** Đã trừ lịch học chính khoá trên lớp, lịch thi giữa kỳ/cuối kỳ, lịch bài tập các môn khác và lịch sinh hoạt cá nhân.
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng `0.75` (tức 75% thời gian ngồi làm việc thực sự tạo ra đầu ra, 25% còn lại cho chuyển ngữ cảnh, trao đổi vặt và nghỉ ngắn).
- **Công thức:**
  $$\text{Available Hours} = (\text{Số tuần}) \times (\text{Giờ rảnh/tuần}) \times 0.75$$

### 2.2. Bảng quỹ giờ khả dụng từng thành viên (Toàn dự án 8 tuần & theo từng tuần)

| STT | Họ và Tên | Vai trò chính | Giờ rảnh/tuần (đã trừ lịch học, thi) | Tổng giờ thô (8 tuần) | Focus Factor | **Quỹ giờ khả dụng / tuần** | **Tổng Available Hours (8 tuần)** |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: |
| 1 | Phùng Minh Anh | PM | 12.0 giờ | 96.0 giờ | 0.75 | 9.00 giờ | **72.00 giờ** |
| 2 | Vũ Tuấn Khanh | BA | 11.0 giờ | 88.0 giờ | 0.75 | 8.25 giờ | **66.00 giờ** |
| 3 | Đặng Xuân Minh | Tech Lead | 12.0 giờ | 96.0 giờ | 0.75 | 9.00 giờ | **72.00 giờ** |
| 4 | Vũ Huy Hoàng | Dev | 12.0 giờ | 96.0 giờ | 0.75 | 9.00 giờ | **72.00 giờ** |
| 5 | Trần Thị Anh Thư | QA | 10.0 giờ | 80.0 giờ | 0.75 | 7.50 giờ | **60.00 giờ** |
| | **Tổng toàn nhóm** | **5 thành viên** | **57.0 giờ/tuần** | **456.0 giờ** | **0.75** | **42.75 giờ/tuần** | **342.00 giờ** |

---

## 3. Ma Trận Kỹ Năng (Skill Matrix – Thang 1 đến 5)

**Quy ước chấm điểm (1–5):**
- `1`: Mới biết khái niệm, cần hướng dẫn chi tiết.
- `2`: Làm được tác vụ cơ bản khi có mẫu tham khảo.
- `3`: Thành thạo mức trung bình, làm độc lập các tác vụ chuẩn.
- `4`: Khá/giỏi, xử lý tốt vấn đề phát sinh và hỗ trợ được người khác.
- `5`: Rất thành thạo, làm chủ công nghệ/nghiệp vụ.

| Kỹ năng cốt lõi của dự án SmartOutfit | Minh Anh (PM) | Tuấn Khanh (BA) | Xuân Minh (TL) | Huy Hoàng (Dev) | Anh Thư (QA) | Mức yêu cầu tối thiểu |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **K1. Quản lý dự án, WBS, Git/GitHub** | **4** | 3 | 4 | 3 | 3 | 3 |
| **K2. Phân tích nghiệp vụ & Khảo sát người dùng** | 3 | **4** | 3 | 2 | 3 | 3 |
| **K3. Thiết kế kiến trúc, ERD & Đặc tả API** | 2 | 2 | **4** | 3 | 2 | 3 |
| **K4. Thuật toán gợi ý (Rule-based / Scoring Python)** | 2 | 2 | **4** | 3 | 2 | 3 |
| **K5. Lập trình Backend (Python FastAPI + SQLite/Postgres)** | 2 | 1 | **4** | **4** | 2 | 3 |
| **K6. Lập trình Frontend (React / Next.js + Tailwind CSS)** | 2 | 2 | 3 | **4** | 2 | 3 |
| **K7. Kiểm thử phần mềm (Test Plan, Test Cases, QA)** | 3 | 3 | 3 | 3 | **4** | 3 |
| **K8. Viết báo cáo NCKH & Thuyết trình** | **4** | **4** | 3 | 3 | 4 | 3 |

*(Nhận xét sơ bộ: Kỹ năng `K3`, `K4` phụ thuộc cao vào Tech Lead Đặng Xuân Minh; kỹ năng `K6` tập trung chính ở Dev Vũ Huy Hoàng — cần bố trí cơ chế cặp/dự phòng để tránh điểm nghẽn đơn điểm SPOF.)*

### 3.1. Bảng phân tích Skill Gap, giờ đào tạo dự kiến & cặp ghép Pair Work

| Kỹ năng / Gap | Gói WBS liên quan | Thành viên thiếu hụt / SPOF | Giờ đào tạo / Spike dự kiến | Cặp ghép Pair Work & Biện pháp khắc phục |
| :--- | :---: | :--- | :---: | :--- |
| **K3, K4** (ERD, API & Thuật toán gợi ý Python) | `2.3`, `2.4`, `3.2` | Dev đạt `3/5`; 3 thành viên khác `2/5` (SPOF ở Tech Lead `4/5`) | `3.00h` (đã tính trong `2.4` & `3.2`) | Ghép cặp **Tech Lead (`XuanMinh833`) + Dev (`HuyHoang5906`)** ngay từ `3.2` để Dev nắm trọn logic scoring. |
| **K5, K6** (FastAPI + Next.js / Tailwind CSS) | `3.2`, `3.3`, `4.1` | Tech Lead `K6 = 3/5` (SPOF ở Dev `K6 = 4/5`) | `2.00h` (dựng khung component chuẩn) | Ghép cặp **Dev (`HuyHoang5906`) + Tech Lead (`XuanMinh833`)** chia đôi Backend và hỗ trợ Frontend `8h` ở `3.3`. |
| **K2, K7** (Khảo sát, dữ liệu & Kiểm thử QA) | `3.1`, `4.2`, `4.4`, `5.1` | Cần đồng bộ giữa BA (`K7=3`) và QA (`K2=3`) | `1.50h` (hướng dẫn kịch bản đo baseline) | Ghép cặp **BA (`tuankhanh594`) + QA (`ahnhtu22`)** trong thu thập thực nghiệm (`4.4`) và phân tích (`5.1`). |

---

## 4. Thống Kê Hạ Tầng, Công Cụ Và Dữ Liệu Hiện Có

| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn / Ràng buộc |
| :--- | :--- | :--- | :--- |
| **Máy tính / GPU** | 05 Laptop cá nhân (CPU Core i5/Ryzen 5+, RAM 8–16 GB, SSD >= 256 GB, GPU tích hợp/onboard, không yêu cầu GPU/VRAM rời) + 05 điện thoại | Có sẵn 100%, chạy mượt Next.js + FastAPI + SQLite cục bộ | Không có GPU/VRAM rời chuyên dụng → không dùng Deep Learning/CV (thuộc Out-of-Scope). |
| **Cloud / Hosting** | Chạy `localhost` khi demo & thực nghiệm; tùy chọn deploy miễn phí Vercel / Render | Miễn phí (0 VNĐ), đủ phục vụ demo và >= 10 người dùng thử | Render Free Tier tự ngủ đông sau 15 phút không truy cập; Vercel giới hạn 100 GB bandwidth/tháng. |
| **API / Dữ liệu** | Bộ dữ liệu tự tạo `>= 50` món đồ + Thời tiết giả lập chuẩn hoá / OpenWeatherMap Free Tier | Có sẵn / tự biên soạn hợp pháp, không vướng bản quyền | OpenWeatherMap Free Tier giới hạn 60 calls/phút, 1.000.000 calls/tháng. |
| **Phần mềm / Tooling** | VS Code, Git/GitHub, GitHub Projects, Draw.io, Google Forms, Node.js 18+, Python 3.10+ | Miễn phí / Tài khoản giáo dục | Không phát sinh chi phí bản quyền; giới hạn lưu trữ GitHub repo chuẩn. |

