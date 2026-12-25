# 01. Cơ Cấu Nguồn Lực (RBS), Ma Trận Kỹ Năng Và Quỹ Giờ Khả Dụng

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực (`CR-03`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Phùng Minh Anh (Nhóm trưởng / PM – STT 1) · **Phiên bản:** 3.0 (`CR-03`) · **Ngày:** 23/12/2026  
> **Đường cơ sở tham chiếu:** `03_wbs_phan_ra_cong_viec.md` (10 tuần, 22 gói WBS Cấp 3), `02_tuyen_bo_pham_vi.md` (Mobile App **React Native/Expo**, **Python FastAPI**, **PostgreSQL 15** trên Supabase, **Supabase Storage/Cloudinary**, **Hybrid AI/ML trên Google Colab/Kaggle GPU + Rule-based**).

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS – Resource Breakdown Structure)

Toàn bộ nguồn lực phục vụ đề tài NCKH **SmartOutfit** trong khung **10 tuần** được phân rã thành **04 nhóm nguồn lực** theo chuẩn RBS:

```text
0.0 Nguồn lực Dự án SmartOutfit (10 tuần)
├── 1.0 Nhân lực (Human Resources)
│   ├── 1.1 Quản lý dự án (PM) – Phùng Minh Anh
│   ├── 1.2 Phân tích nghiệp vụ & Dữ liệu (BA) – Vũ Tuấn Khanh
│   ├── 1.3 Kiến trúc, PostgreSQL & Huấn luyện AI/ML (Tech Lead) – Đặng Xuân Minh
│   ├── 1.4 Phát triển Mobile App React Native/Expo & API (Dev) – Vũ Huy Hoàng
│   └── 1.5 Đảm bảo chất lượng & Kiểm thử (QA) – Trần Thị Anh Thư
├── 2.0 Hạ tầng tính toán & Thiết bị (Hardware / Cloud Compute)
│   ├── 2.1 Cloud GPU huấn luyện mô hình (Google Colab T4 GPU / Kaggle 30h GPU/tuần)
│   ├── 2.2 Laptop cá nhân (05 máy phục vụ code Mobile/API, viết báo cáo — KHÔNG train trên máy cá nhân)
│   └── 2.3 Thiết bị di động cá nhân (05 điện thoại Android/iOS chạy thử Expo Go / APK & test thực nghiệm)
├── 3.0 Phần mềm, Lưu trữ, API & Dữ liệu (Software, Storage, APIs & Data)
│   ├── 3.1 Công cụ phát triển & QLDA (VS Code, Git/GitHub Projects, Draw.io, Expo Go)
│   ├── 3.2 Tech Stack & Lưu trữ (React Native/Expo, FastAPI, PostgreSQL 15 Supabase, Supabase Storage/Cloudinary)
│   ├── 3.3 API bên ngoài (OpenWeatherMap Free Tier – kèm bộ giả lập cục bộ)
│   └── 3.4 Bộ dữ liệu NCKH (Kaggle: Fashion Product Images Small [MIT] & Clothing Dataset Full [CC0] + >= 50 món tủ đồ mẫu)
└── 4.0 Ngân sách & Dự phòng (Budget & Contingency)
    ├── 4.1 Chi phí trực tiếp (0 VNĐ mặc định Free Tier; dự phòng ~250k–500k VNĐ nếu nâng cấp Colab Pro/VPS)
    ├── 4.2 Chi phí nhân công quy đổi giả định (phục vụ thực hành dự toán CNTT)
    └── 4.3 Quỹ dự phòng rủi ro ước lượng (Contingency Reserve: 15% tổng nỗ lực)
```

---

## 2. Quỹ Thời Gian Khả Dụng Thực Tế Của Nhân Lực (Available Hours)

### 2.1. Công thức và giả định tính toán
- **Thời gian thực hiện dự án:** `10 tuần` liên tục (từ Tuần 1 đến Tuần 10: `2026-12-05` → `2027-02-12`).
- **Quỹ giờ rảnh thực tế mỗi tuần:** Đã trừ lịch học chính khoá trên lớp, lịch thi và lịch sinh hoạt cá nhân.
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng `0.75`.
- **Công thức:**
  $$\text{Available Hours} = (\text{Số tuần}) \times (\text{Giờ rảnh/tuần}) \times 0.75$$

### 2.2. Bảng quỹ giờ khả dụng từng thành viên (Toàn dự án 10 tuần & theo từng tuần)

| STT | Họ và Tên | Vai trò chính | Giờ rảnh/tuần | Tổng giờ thô (10 tuần) | Focus Factor | **Quỹ giờ khả dụng / tuần** | **Tổng Available Hours (10 tuần)** |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: |
| 1 | Phùng Minh Anh | PM | 12.0 giờ | 120.0 giờ | 0.75 | 9.00 giờ | **90.00 giờ** |
| 2 | Vũ Tuấn Khanh | BA | 11.0 giờ | 110.0 giờ | 0.75 | 8.25 giờ | **82.50 giờ** |
| 3 | Đặng Xuân Minh | Tech Lead | 12.0 giờ | 120.0 giờ | 0.75 | 9.00 giờ | **90.00 giờ** |
| 4 | Vũ Huy Hoàng | Dev | 12.0 giờ | 120.0 giờ | 0.75 | 9.00 giờ | **90.00 giờ** |
| 5 | Trần Thị Anh Thư | QA | 10.0 giờ | 100.0 giờ | 0.75 | 7.50 giờ | **75.00 giờ** |
| | **Tổng toàn nhóm** | **5 thành viên** | **57.0 giờ/tuần** | **570.0 giờ** | **0.75** | **42.75 giờ/tuần** | **427.50 giờ** |

---

## 3. Ma Trận Kỹ Năng (Skill Matrix – Thang 1 đến 5)

**Quy ước chấm điểm (1–5):** `1` (Mới biết), `2` (Cơ bản theo mẫu), `3` (Làm độc lập tác vụ chuẩn), `4` (Khá/giỏi, hỗ trợ được người khác), `5` (Rất thành thạo).

| Kỹ năng cốt lõi của dự án SmartOutfit | Minh Anh (PM) | Tuấn Khanh (BA) | Xuân Minh (TL) | Huy Hoàng (Dev) | Anh Thư (QA) | Mức yêu cầu tối thiểu |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **K1. Quản lý dự án, WBS, Git/GitHub** | **4** | 3 | **4** | 3 | 3 | 3 |
| **K2. Phân tích nghiệp vụ, Khảo sát & Gán nhãn dữ liệu** | 3 | **4** | 3 | 2 | 3 | 3 |
| **K3. Kiến trúc hệ thống, PostgreSQL 15 & Cloud Storage** | 2 | 2 | **4** | 3 | 2 | 3 |
| **K4. Huấn luyện AI/ML trên Cloud (Colab GPU) & Rule-based Hybrid** | 2 | 2 | **4** | 3 | 2 | 3 |
| **K5. Lập trình Backend (Python FastAPI + Tích hợp mô hình)** | 2 | 1 | **4** | **4** | 2 | 3 |
| **K6. Lập trình Mobile App (React Native / Expo)** | 2 | 2 | 3 | **4** | 2 | 3 |
| **K7. Kiểm thử phần mềm (Test Plan, Mobile/API QA)** | 3 | 3 | 3 | 3 | **4** | 3 |
| **K8. Viết báo cáo NCKH & Thuyết trình** | **4** | **4** | 3 | 3 | **4** | 3 |

### 3.1. Bảng phân tích Skill Gap, giờ đào tạo dự kiến & Phân công Backup theo Skill Matrix

*(Nguyên tắc: Mỗi nhiệm vụ ngoài người phụ trách chính `R` đều có người dự phòng `Backup – B` đạt điểm kỹ năng `>= 3/5` ở kỹ năng tương ứng.)*

| Kỹ năng / Gap | Gói WBS liên quan | Thành viên thiếu hụt / SPOF | Giờ đào tạo / Spike dự kiến | Cặp ghép Pair Work & Người Backup (`B`) phù hợp |
| :--- | :---: | :--- | :---: | :--- |
| **K3, K4** (PostgreSQL, Cloud Storage & Train AI/ML Colab) | `2.3`, `2.4`, `3.2` | SPOF ở Tech Lead (`4/5`), Dev đạt `3/5` | `4.00h` (Spike Colab + Supabase) | **Chính (`R`):** Tech Lead (`XuanMinh833`) · **Backup (`B`):** Dev (`HuyHoang5906`, `K3=3, K4=3`). |
| **K5, K6** (FastAPI & Mobile React Native/Expo) | `3.2`, `3.3`, `4.1` | SPOF ở Dev (`K6=4/5`), Tech Lead đạt `3/5` | `4.00h` (Spike Expo Go + API) | **Chính (`R`):** Dev (`HuyHoang5906`) · **Backup (`B`):** Tech Lead (`XuanMinh833`, `K5=4, K6=3`). |
| **K2, K7, K8** (Dữ liệu Kaggle, Kiểm thử Mobile & NCKH) | `3.1`, `4.2`, `4.4`, `5.1`, `5.2` | Đồng bộ giữa BA (`K2=4`) và QA (`K7=4`) | `2.00h` (chuẩn hóa bộ nhãn 3 nhóm) | **Backup cho BA:** QA (`K2=3, K7=4, K8=4`) & PM (`K2=3, K8=4`). **Backup cho QA:** PM (`K7=3`) & BA (`K7=3`). |

---

## 4. Thống Kê Hạ Tầng, Công Cụ, Dữ Liệu & Cấu Hình Thiết Bị Cá Nhân

### 4.1. Bảng cấu hình thiết bị cá nhân của 05 thành viên

> **Hướng dẫn:** Cả 05 thành viên tự điền chính xác cấu hình Laptop và Điện thoại cá nhân vào bảng dưới đây. Sau khi điền đủ, nhóm trưởng/Tech Lead sẽ căn cứ vào RAM/CPU/OS để phân công build Android APK / iOS Expo Go và kiểm thử đa thiết bị cho phù hợp. *(Lưu ý: Huấn luyện AI/ML thực hiện 100% trên Cloud GPU, không chạy trên máy cá nhân.)*

| STT | Thành viên | Vai trò | Laptop (CPU / RAM / GPU / OS) | Thiết bị Mobile (Tên máy / OS / RAM) | Ghi chú phân công theo thiết bị |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | Phùng Minh Anh | PM | Dell XPS 13 9300: Intel Core i5-1035G1 (4C/8T) / 8 GB / Intel UHD Graphics / Windows 10 x64 | iPhone 15 / iOS 27 / 128 GB | Điều phối dự án, viết báo cáo NCKH & kiểm thử chéo Expo Go. |
| 2 | Vũ Tuấn Khanh | BA | Intel Core i7-10750H / 8 GB / NVIDIA GeForce GTX 1650 Max-Q (4 GB VRAM) + Intel UHD Graphics / Windows 11 Home Single Language 64-bit | iPhone 14 Pro Max / iOS 27 / 6 GB | Phục vụ khảo sát, quản lý dữ liệu & test app Expo Go. |
| 3 | Đặng Xuân Minh | TL | Intel Core i3-1005G1 @ 1.20GHz / 4 GB RAM (3.7 GB khả dụng) / Intel UHD Graphics / Windows 10 Home | iPhone 14 Pro Max / iOS 17 / 6 GB RAM | Train AI/ML 100% trên Cloud GPU (Colab/Kaggle); dùng máy cá nhân code API & test Expo Go. |
| 4 | Vũ Huy Hoàng | Dev | GIGABYTE G5 MF5: Intel Core i5-13500H / 16 GB / NVIDIA GeForce RTX 4050 Laptop GPU + Intel Iris Xe Graphics / Windows 11 Home Single Language 26H2 64-bit | iQOO Z9 Turbo (V2352A) / Android / 12 GB RAM vật lý (+12 GB mở rộng) | Phụ trách build React Native/Expo & test trên máy thật. |
| 5 | Trần Thị Anh Thư | QA | Lenovo ThinkBook 16 G9 IRL: Intel Core i5-13420H / 16 GB / Intel UHD Graphics / Windows 11 Home Single Language | iPhone 15 / iOS 27 / 128 GB | Kiểm thử đa màn hình Android/iOS trên Expo Go. |

### 4.2. Bảng hạ tầng, công cụ, lưu trữ và dữ liệu công khai

| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn / Ràng buộc |
| :--- | :--- | :--- | :--- |
| **Cloud GPU (Huấn luyện AI)** | **Google Colab (T4 GPU 16GB VRAM)** / **Kaggle Notebooks (GPU P100/T4)** | Miễn phí (`0 VNĐ`), đủ fine-tune `MobileNetV3` & `LightGBM` | Colab Free ngắt phiên nếu idle/hết quota ngày; Kaggle giới hạn `30 giờ GPU/tuần`. |
| **CSDL & Lưu trữ ảnh** | **PostgreSQL 15** (Supabase Free) + **Supabase Storage / Cloudinary** | Miễn phí: `500 MB` PostgreSQL + `1 GB` Storage (hoặc `25 GB` Cloudinary) | Giới hạn băng thông/dung lượng Free Tier; chỉ lưu `image_url` trong PostgreSQL. |
| **Backend Hosting & Mobile** | FastAPI trên **Render/Railway Free Tier** (hoặc LAN/ngrok) + **React Native (Expo Go)** | Miễn phí (`0 VNĐ`), test trực tiếp trên Android/iOS thật | Render Free ngủ đông sau 15 phút; Expo Go cần mạng ổn định khi tải bundle. |
| **Dữ liệu công khai (NCKH)** | 1. **Fashion Product Images (Small)** (Kaggle – ~44.439 ảnh, **MIT**)<br>2. **Clothing Dataset (Full)** (Kaggle – ~5.000+ ảnh, **CC0**) | Hợp pháp 100%, trích lọc ~`3.000–5.000` ảnh sạch là đủ fine-tune | Cần lọc ảnh lỗi/nhiều vật thể và chuẩn hoá về 3 nhóm nhãn của SmartOutfit. |
| **API Thời tiết** | **OpenWeatherMap API (Free Tier)** | Miễn phí `60 calls/phút`, `1.000.000 calls/tháng` | Nếu mất mạng/hết quota dùng bộ giả lập bối cảnh thời tiết tích hợp sẵn. |
