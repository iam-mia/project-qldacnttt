# 05. Dự Toán Chi Phí, Tài Nguyên Phi Nhân Sự Và Đối Chiếu Thị Trường IT Việt Nam

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Dự toán chi phí & hạ tầng (`CR-02`: 08 tuần / 280.00h)  
> **Người phụ trách tệp:** Vũ Huy Hoàng (`HuyHoang5906` – Dev) & Phùng Minh Anh (`iam-mia` – PM) · **Ngày cập nhật:** 16/12/2026

---

## 1. Ước Lượng Tài Nguyên Phi Nhân Sự Và Phương Án Thay Thế

| Nhóm | Hạng mục | Số lượng | Đơn vị | Chi phí / đơn vị | Tổng VNĐ (Thực chi) | Giới hạn miễn phí & Phương án thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Compute** | 05 Laptop cá nhân (CPU Core i5/Ryzen 5+, RAM 8–16 GB, GPU tích hợp/onboard, không cần VRAM rời) + 05 điện thoại | 5 | bộ | 0 (sẵn có) | **0 VNĐ** | Dùng Rule-based/Scoring nên không cần GPU/VRAM rời hay Colab/VPS trả phí. |
| **Data** | Bộ dữ liệu tủ đồ mẫu (`>= 50` món) + Khảo sát (`>= 10` người) | 100 | MB | 0 (tự tạo) | **0 VNĐ** | Dữ liệu tự chụp & ẩn danh hoàn toàn; dự phòng: mở rộng thêm mẫu từ nguồn CC0 nếu cần. |
| **API** | OpenWeatherMap API (Free Tier) | 1.000 | call/tháng | 0 (Free Tier) | **0 VNĐ** | Giới hạn `60 calls/phút`, `1.000.000 calls/tháng`; không dùng LLM API nên **0 token**; **phương án thay thế:** bộ chọn/giả lập thời tiết cục bộ tích hợp sẵn trong Backend FastAPI. |
| **Tooling** | GitHub, GitHub Projects, Draw.io, VS Code, Next.js/FastAPI/SQLite | 2 | tháng | 0 (Open-source) | **0 VNĐ** | Chạy `localhost` khi demo/UAT; nếu cần public link dùng Vercel/Render Free Tier hoặc `localhost` trực tiếp. |
| **Tổng thực chi** | **Toàn bộ hạ tầng, phần mềm, API, dữ liệu** | — | — | — | **0 VNĐ** | Đạt ràng buộc ngân sách `C4 = 0 VNĐ` tại `02_tuyen_bo_pham_vi.md`. |

---

## 2. Dự Toán Chi Phí Nhân Công Quy Đổi Giả Định (Thực Hành Dự Toán CNTT)

Áp dụng đơn giá lương thuần quy đổi từ mặt bằng thị trường IT Việt Nam (*ITviec / TopDev*: Fresher `45.000–85.000 VNĐ/h`, Junior `80.000–125.000 VNĐ/h`):

| Vai trò & Thành viên | Số giờ công (sau cân bằng) | Cấp bậc quy đổi | Đơn giá quy đổi (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) | Thực chi tiền mặt |
| :--- | :---: | :---: | :---: | :---: | :---: |
| PM – Phùng Minh Anh | 56.00 | Fresher–Junior | 80.000 | 4.480.000 | 0 VNĐ |
| BA – Vũ Tuấn Khanh | 53.00 | Fresher | 70.000 | 3.710.000 | 0 VNĐ |
| Tech Lead – Đặng Xuân Minh | 61.00 | Junior | 90.000 | 5.490.000 | 0 VNĐ |
| Dev – Vũ Huy Hoàng | 60.00 | Fresher–Junior | 80.000 | 4.800.000 | 0 VNĐ |
| QA – Trần Thị Anh Thư | 50.00 | Fresher | 70.000 | 3.500.000 | 0 VNĐ |
| **Tổng chi phí cơ sở (Baseline Cost)** | **280.00** | — | — | **21.980.000** | **0 VNĐ** |
| **Dự phòng rủi ro (Contingency Reserve – 15%)** | **42.00** | — | — | **3.297.000** | **0 VNĐ** |
| **Tổng dự toán dự án (Total Budget)** | **322.00** | — | — | **25.277.000** | **0 VNĐ** |

---

## 3. Đối Soát Với Dữ Liệu Thực Tế Thị Trường IT Việt Nam

- **Quy mô giờ công:** Đề tài **SmartOutfit** thuộc **Loại A (Simple Web CRUD + Rule-based)**. Theo chuẩn đối sánh thương mại tại Việt Nam (*Accelerance / ISBSG*: `300–500h`), vùng chấp nhận hợp lý cho Prototype NCKH sinh viên là **`180–360 giờ`**. Sau khi tái ước lượng (`CR-02`), tổng nỗ lực cơ sở **`280.00h`** (tổng kế hoạch **`322.00h`**) nằm chính giữa vùng chuẩn, khắc phục hoàn toàn tình trạng ước lượng thấp (`150.00h`) trước đó.
- **Đơn giá quy đổi:** Mức `70.000 – 90.000 VNĐ/giờ` nằm trong khung lương thuần Fresher–Junior tại Việt Nam (`22 ngày × 8h = 176h/tháng`). Nếu chuyển sang dự toán thương mại/nhà nước theo Thông tư `04/2020/TT-BTTTT` & Quyết định `671/QĐ-BTTTT`, cần nhân thêm chi phí kiểm thử, chi phí chung (`65%`) và thu nhập chịu thuế tính trước (`6%`).
