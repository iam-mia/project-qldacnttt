# 05. Dự Toán Chi Phí, Tài Nguyên Phi Nhân Sự Và Đối Chiếu Thị Trường IT Việt Nam

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Dự toán chi phí & hạ tầng (`CR-03`: 10 tuần / 338.00h)  
> **Người phụ trách tệp:** Vũ Huy Hoàng (`HuyHoang5906` – Dev) & Phùng Minh Anh (`iam-mia` – PM) · **Ngày cập nhật:** 23/12/2026

---

## 1. Ước Lượng Tài Nguyên Phi Nhân Sự Và Phương Án Thay Thế

| Nhóm | Hạng mục | Số lượng | Đơn vị | Chi phí / đơn vị | Tổng VNĐ (Mặc định) | Giới hạn miễn phí & Phương án thay thế (Dự phòng) |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Compute (Cloud)** | **Google Colab Free (T4 GPU)** / **Kaggle GPU** | 25 | giờ | 0 (Free Tier) | **0 VNĐ** | Kaggle giới hạn 30h GPU/tuần; Colab ngắt nếu idle. **Thay thế / Dự phòng:** Chuyển chéo giữa Colab ↔ Kaggle hoặc dự phòng `~250.000 VNĐ` mua Colab Pro 1 tháng nếu thiếu quota. |
| **Database & Storage** | **PostgreSQL 15** (Supabase 500MB) + **Supabase Storage** (1GB) / **Cloudinary** | 2.5 | tháng | 0 (Free Tier) | **0 VNĐ** | Giới hạn 500MB DB & 1GB Storage. **Thay thế:** Nén ảnh trước khi upload (`<= 300 KB/ảnh`) hoặc tách ảnh sang Cloudinary Free (`25 GB`). |
| **Data (Public)** | Kaggle *Fashion Product Images (Small)* (MIT) + *Clothing Dataset (Full)* (CC0) + ảnh tự chụp | 500 | MB | 0 (Open Data) | **0 VNĐ** | Chỉ trích lọc ~`3.000–5.000` ảnh sạch (đủ để Transfer Learning MobileNetV3). |
| **API** | **OpenWeatherMap API (Free Tier)** | 1.000 | call/tháng | 0 (Free Tier) | **0 VNĐ** | Giới hạn 60 calls/phút. **Thay thế:** Bộ chọn/giả lập thời tiết cục bộ tích hợp sẵn trong Backend FastAPI. |
| **Tooling & Hosting** | **React Native (Expo Go)** + FastAPI trên **Render Free Tier** | 2.5 | tháng | 0 (Open-source) | **0 VNĐ** | Render Free ngủ đông sau 15 phút. **Thay thế:** Chạy Backend trên máy nhóm qua `ngrok`/LAN khi bảo vệ hoặc dự phòng `~150.000 VNĐ/tháng` thuê VPS cơ bản. |
| **Tổng thực chi** | **Mặc định Free Tier (Dự phòng nâng cấp tối đa `~400.000 VNĐ` nếu cần)** | — | — | — | **0 VNĐ** | Chi phí thực chi `0 VNĐ` (có phương án dự phòng rõ ràng nếu hết hạn mức). |

---

## 2. Dự Toán Chi Phí Nhân Công Quy Đổi Giả Định (Thực Hành Dự Toán CNTT)

Áp dụng đơn giá lương thuần quy đổi từ mặt bằng thị trường IT Việt Nam (*ITviec / TopDev*: Fresher `45.000–85.000 VNĐ/h`, Junior `80.000–125.000 VNĐ/h`):

| Vai trò & Thành viên | Số giờ công (sau cân bằng) | Cấp bậc quy đổi | Đơn giá quy đổi (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) | Thực chi tiền mặt |
| :--- | :---: | :---: | :---: | :---: | :---: |
| PM – Phùng Minh Anh | 65.00 | Fresher–Junior | 80.000 | 5.200.000 | 0 VNĐ |
| BA – Vũ Tuấn Khanh | 61.00 | Fresher | 70.000 | 4.270.000 | 0 VNĐ |
| Tech Lead – Đặng Xuân Minh | 76.00 | Junior | 90.000 | 6.840.000 | 0 VNĐ |
| Dev – Vũ Huy Hoàng | 76.00 | Fresher–Junior | 80.000 | 6.080.000 | 0 VNĐ |
| QA – Trần Thị Anh Thư | 60.00 | Fresher | 70.000 | 4.200.000 | 0 VNĐ |
| **Tổng chi phí cơ sở (Baseline Cost)** | **338.00** | — | — | **26.590.000** | **0 VNĐ** |
| **Dự phòng rủi ro (Contingency Reserve – 15%)** | **50.70** | — | — | **3.988.500** | **0 VNĐ** |
| **Tổng dự toán dự án (Total Budget)** | **388.70** | — | — | **30.578.500** | **0 VNĐ** |

---

## 3. Đối Soát Với Dữ Liệu Thực Tế Thị Trường IT Việt Nam

- **Quy mô giờ công:** Sau khi mở rộng sang **Mobile App (React Native/Expo) + Huấn luyện AI/ML trên Cloud + PostgreSQL 15**, dự án **SmartOutfit** thuộc **Loại B (Mobile/Web + AI/ML Training)**. Theo chuẩn đối sánh thương mại (*Accelerance / ISBSG*: `600–1.000h`), vùng chấp nhận hợp lý cho Đồ án NCKH sinh viên là **`280–550 giờ`**. Mức **`338.00h` Baseline** (`388.70h` gồm dự phòng 15%) nằm hoàn toàn trong vùng chuẩn thực tế.
- **Đơn giá quy đổi:** Mức `70.000 – 90.000 VNĐ/giờ` nằm trong khung lương thuần Fresher–Junior tại Việt Nam (`22 ngày × 8h = 176h/tháng`).
