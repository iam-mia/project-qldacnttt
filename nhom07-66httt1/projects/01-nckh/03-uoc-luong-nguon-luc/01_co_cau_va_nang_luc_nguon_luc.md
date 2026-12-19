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
├── 2.0 Hạ tầng tính toán, Thiết bị & Lưu trữ (Hardware / Compute & Storage)
│   ├── 2.1 Laptop cá nhân (05 máy phục vụ code, chạy localhost, soạn tài liệu)
│   ├── 2.2 Điện thoại cá nhân (05 thiết bị kiểm thử giao diện Web responsive)
│   ├── 2.3 Cloud thử nghiệm (Colab/Kaggle/VPS: N/A do Rule-based; tùy chọn Vercel/Render Free Tier)
│   └── 2.4 Hệ quản trị CSDL & lưu trữ (SQLite 3 / PostgreSQL 15; thư mục ảnh <= 100 MB; backup Google Drive)
├── 3.0 Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)
│   ├── 3.1 Công cụ phát triển & quản lý (VS Code, Git/GitHub, GitHub Projects, Draw.io)
│   ├── 3.2 Thư viện mã nguồn mở (React/Next.js, Tailwind CSS, Python FastAPI, SQLite)
│   ├── 3.3 API bên ngoài (OpenWeatherMap Free Tier – tuỳ chọn mở rộng / dữ liệu giả lập)
│   └── 3.4 Bộ dữ liệu NCKH (CSDL tủ đồ mẫu >= 50 món đồ + dữ liệu khảo sát >= 10 người dùng)
└── 4.0 Ngân sách & Dự phòng (Budget & Contingency)
    ├── 4.1 Chi phí trực tiếp (0 VNĐ – tận dụng mã nguồn mở & thiết bị sẵn có)
    ├── 4.2 Chi phí nhân công quy đổi giả định (21.980.000 VNĐ – thực hành dự toán CNTT)
    └── 4.3 Quỹ dự phòng rủi ro (Contingency Reserve 15%: 42.00h / 3.297.000 VNĐ quy đổi; thực chi 0 VNĐ)
```

---

## 2. Quỹ Thời Gian Khả Dụng Thực Tế Của Nhân Lực (Available Hours)

### 2.1. Công thức và giả định tính toán
- **Thời gian thực hiện dự án:** `08 tuần` liên tục (từ Tuần 1 đến Tuần 8).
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
- `1`: Chưa biết hoặc cần hướng dẫn nhiều.
- `2`: Hiểu cơ bản, chưa tự làm trọn vẹn.
- `3`: Làm được công việc cơ bản độc lập.
- `4`: Thành thạo, xử lý được vấn đề phức tạp.
- `5`: Chuyên gia, có thể hỗ trợ người khác.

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

*(Phân tích chi tiết theo từng gói WBS, danh sách SPOF, người dự phòng và PERT sau khi cộng giờ học: xem `07_phan_tich_skill_gap_va_spof.md`.)*

| Kỹ năng / Gap | Gói WBS liên quan | Thành viên thiếu hụt / SPOF | Giờ đào tạo / Spike dự kiến | Cặp ghép Pair Work & Biện pháp khắc phục |
| :--- | :---: | :--- | :---: | :--- |
| **K3, K4** (ERD, API & Thuật toán gợi ý Python) | `2.3`, `2.4`, `3.2` | Dev đạt `3/5`; 3 thành viên khác `2/5` (SPOF ở Tech Lead `4/5`) | `3.00h` (đề xuất cộng vào `M`, `P` của `3.2`) | Ghép cặp **Tech Lead (`XuanMinh833`) + Dev (`HuyHoang5906`)** ngay từ `3.2` để Dev nắm trọn logic scoring. |
| **K5, K6** (FastAPI + Next.js / Tailwind CSS) | `3.2`, `3.3`, `4.1` | Tech Lead `K6 = 3/5` (SPOF ở Dev `K6 = 4/5`) | `2.00h` (dựng khung component chuẩn; đề xuất cộng vào `3.3`) | Ghép cặp **Dev (`HuyHoang5906`) + Tech Lead (`XuanMinh833`)** chia đôi Backend và hỗ trợ Frontend `8h` ở `3.3`. |
| **K2, K7** (Khảo sát, dữ liệu & Kiểm thử QA) | `3.1`, `4.2`, `4.4`, `5.1` | Cần đồng bộ giữa BA (`K7=3`) và QA (`K2=3`) | `1.50h` (hướng dẫn kịch bản đo baseline; đề xuất cộng vào `4.4`) | Ghép cặp **BA (`tuankhanh594`) + QA (`ahnhtu22`)** trong thu thập thực nghiệm (`4.4`) và phân tích (`5.1`). |

---

## 4. Thống Kê Hạ Tầng, Công Cụ Và Dữ Liệu Hiện Có

| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn / Hạn mức miễn phí | Phương án thay thế nếu hết quota |
| :--- | :--- | :--- | :--- | :--- |
| **Máy cá nhân (CPU / RAM / GPU)** | 05 Laptop cá nhân (đa số CPU Core i5/Ryzen 5+, RAM 8–16 GB; riêng máy Tech Lead Đặng Xuân Minh: Intel Core i3-1005G1, RAM 4 GB, Intel UHD Graphics onboard ~1 GB VRAM chia sẻ) + 05 điện thoại | Có sẵn 100% | Không có GPU/VRAM rời chuyên dụng → không dùng Deep Learning/CV (Out-of-Scope); máy RAM 4 GB dễ thiếu RAM khi chạy song song IDE + dev server | Dùng máy Dev (hoặc thành viên RAM >= 8 GB) làm máy demo/build chính; mượn máy phòng thực hành khoa; dùng Chrome/Edge DevTools thay điện thoại |
| **Cloud thử nghiệm (Colab/Kaggle/VPS)** | Colab / Kaggle / VPS: **Không sử dụng (`N/A`)** do dùng Rule-based. Deploy demo: `localhost` hoặc Vercel / Render Free Tier | Miễn phí (`0 VNĐ`) | Render Free: tự ngủ đông sau 15 phút không truy cập (`750 giờ/tháng`); Vercel Hobby: `100 GB` bandwidth/tháng | Chuyển sang chạy trực tiếp `localhost` (`:3000` / `:8000`) kết hợp mạng LAN hoặc tunnel tạm khi thực nghiệm/bảo vệ |
| **HQT CSDL & Lưu trữ** | SQLite 3 (file `.db`, tương thích schema PostgreSQL 15), thư mục ảnh nén cục bộ (`FastAPI StaticFiles`), sao lưu Google Drive | Miễn phí, sẵn sàng | File `.db < 5 MB`, thư mục ảnh `~50–100 MB`; Google Drive Free: `15 GB/tài khoản` | Cài PostgreSQL 15 local miễn phí nếu cần kiểm thử nâng cao; nếu Drive đầy chuyển sang Drive thành viên khác hoặc lưu CSV cục bộ |
| **API** | OpenWeatherMap Free Tier; **không sử dụng LLM API** | Miễn phí (`0 VNĐ`) | `60 calls/phút`, `1.000.000 calls/tháng`; LLM: **`0 token`** | Dùng bộ chọn/giả lập thời tiết cục bộ tích hợp sẵn trong Backend FastAPI (hoạt động 100% offline) |
| **Dataset** | Tủ đồ mẫu `>= 50` món đồ + dữ liệu khảo sát `>= 10` người dùng | Tự tạo / thu thập hợp pháp | Dung lượng `~50–100 MB`; giấy phép: tự chụp, phi thương mại, ẩn danh 100% | Mở rộng thêm ảnh mẫu từ nguồn giấy phép mở `CC0` nếu thiếu mẫu |
| **Phần mềm / Tooling** | VS Code, Git/GitHub, GitHub Projects, Draw.io, Google Forms, Node.js `>= 18.x`, Python `>= 3.10`, Next.js / Tailwind CSS / FastAPI | Miễn phí / mã nguồn mở (`MIT/BSD`) | GitHub repo khuyến nghị `< 1 GB`, file `< 100 MB`; Google Forms miễn phí | Cấu hình `.gitignore` loại trừ `node_modules/`, `venv/`, `.env`; dùng Mermaid.js / LibreOffice khi ngoại tuyến |

