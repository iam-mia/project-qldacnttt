# 02. Bảng Ước Lượng Nguồn Lực PERT Theo WBS Cấp 3 Và Dự Toán

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (Thành viên / QA – STT 5) · **Phiên bản:** 1.0 · **Ngày:** 09/12/2026  
> **Đường cơ sở tham chiếu:** `03_wbs_phan_ra_cong_viec.md` (22 gói công việc WBS Cấp 3), `01_co_cau_va_nang_luc_nguon_luc.md` (RBS & Available Hours).

---

## 1. Phương Pháp Và Công Thức Ước Lượng (Bottom-Up + PERT 3 Điểm)

- **Phạm vi ước lượng:** 100% các gói công việc **WBS Cấp 3** (`1.1` – `5.3`, tổng cộng **22 gói công việc**), đã bao gồm đầy đủ 6 nhóm công việc ẩn: họp định kỳ & họp xử lý rủi ro (`1.1`, `2.1`, `3.4`, `4.3`, `5.3`), thu thập/làm sạch/gán nhãn dữ liệu (`3.1`, `4.4`), tích hợp các thành phần (`3.2`, `3.4`), kiểm thử, sửa lỗi & chỉnh sửa tài liệu (`2.5`, `3.4`, `4.2`, `4.3`, `5.3`), viết báo cáo NCKH (`5.1`, `5.2`) và chuẩn bị slide, kịch bản bảo vệ (`5.2`).
- **Đơn vị đo thống nhất:** Giờ công (`person-hours`).
- **Công thức PERT 3 điểm** *(với ràng buộc `O <= M <= P`)*:
  $$E = \frac{O + 4M + P}{6} \qquad \sigma = \frac{P - O}{6}$$
  - `O` (*Optimistic*): Nỗ lực trong điều kiện thuận lợi nhất.
  - `M` (*Most Likely*): Nỗ lực khả dĩ nhất trong điều kiện thực tế.
  - `P` (*Pessimistic*): Nỗ lực khi phát sinh trở ngại kỹ thuật/phối hợp.
  - `E`: Giờ công kỳ vọng; `\sigma`: Độ lệch chuẩn (mức độ bất định; `\sigma >= 1.00` được đánh dấu cảnh báo rủi ro tiến độ).

---

## 2. Bảng Ước Lượng PERT Cho 100% Gói Công Việc WBS Cấp 3

| Mã WBS | Gói công việc (WBS Cấp 3) | Tuần | Phụ trách ban đầu (R) | `O` (giờ) | `M` (giờ) | `P` (giờ) | `E` (giờ) | `\sigma` (giờ) | Cảnh báo rủi ro | Cơ sở ước lượng (*Basis of Estimates*) |
| :-: | :--- | :-: | :---: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| **1.1** | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | 1 | PM | 2 | 3 | 4 | **3.00** | 0.33 | Thấp | Fork repo, tạo nhánh nhóm, cấu trúc 4 thư mục và họp khởi động nhóm (1h). |
| **1.2** | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | 1 | BA | 3 | 4 | 5 | **4.00** | 0.33 | Thấp | Tài liệu `01` dài ~97 dòng: 6 mục tiêu SMART, 5 sản phẩm cốt lõi, 6 nhóm stakeholder. |
| **1.3** | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | 1 | Dev | 4 | 5 | 6 | **5.00** | 0.33 | Thấp | Tài liệu `02` dài ~179 dòng: 5 nhóm Deliverables, 8 mục Out-of-Scope, 6 giả định, 5 ràng buộc. |
| **1.4** | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | 1 | TL | 3 | 4 | 5 | **4.00** | 0.33 | Thấp | Cây WBS 3 cấp (5 giai đoạn, 22 gói Cấp 3) và bảng Từ điển WBS 22 dòng. |
| **1.5** | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | 1 | QA | 3 | 4 | 5 | **4.00** | 0.33 | Thấp | Ma trận RACI 22 gói × 5 thành viên + tóm tắt cơ chế kiểm soát phạm vi 5 bước. |
| **1.6** | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | 1 | PM | 2 | 3 | 4 | **3.00** | 0.33 | Thấp | Quy trình CR 5 bước, ma trận 3 cấp phê duyệt, biểu mẫu CR và ghi nhận `CR-01`. |
| **2.1** | Lập kế hoạch tiến độ 05 tuần (Gantt), nhân lực & Sổ đăng ký rủi ro | 2 | PM | 5 | 6 | 7 | **6.00** | 0.33 | Thấp | Biểu đồ Gantt 22 gói trên Excel/Sheets + Risk Register (>= 8 rủi ro) + họp định kỳ tuần 2 & xử lý rủi ro (1h). |
| **2.2** | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | 2 | BA | 4 | 6 | 8 | **6.00** | 0.67 | Trung bình | Đặc tả 5 luồng nghiệp vụ chính + bộ câu hỏi khảo sát baseline (10–12 câu trên Google Forms). |
| **2.3** | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – SQLite/PostgreSQL) & API | 2 | TL | 4 | 6 | 8 | **6.00** | 0.67 | Trung bình | Sơ đồ kiến trúc 3 lớp, ERD 5 bảng (`Users`, `ClothingItems`, `Outfits`, `WearHistory`, `Feedbacks`) & ~10 API endpoints. |
| **2.4** | Đặc tả bộ luật phối đồ (Rule-based) & cơ chế chấm điểm cá nhân hoá | 2 | TL | 5 | 7 | 9 | **7.00** | 0.67 | Trung bình | Bộ luật cứng (thời tiết, dịp mặc, loại đồ) + luật mềm (màu sắc, sở thích) + công thức scoring chống lặp. |
| **2.5** | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | 2 | QA | 4 | 6 | 8 | **6.00** | 0.67 | Trung bình | Test Plan + >= 15 kịch bản chuẩn cho thuật toán gợi ý + >= 15 test cases luồng web. |
| **3.1** | Khởi tạo script CSDL & bộ dữ liệu tủ đồ mẫu (`>= 50` món đồ, `>= 02` hồ sơ) | 3 | Dev | 6 | 8 | 10 | **8.00** | 0.67 | Trung bình | Script migration SQLite/PostgreSQL + thu thập, làm sạch/chuẩn hoá ảnh & gán nhãn `>= 5` thuộc tính cho `>= 50` món đồ. |
| **3.2** | Lập trình Backend API (Python FastAPI) & tích hợp module gợi ý trang phục | 3 | Dev | 8 | 12 | 16 | **12.00** | **1.33** | **Cao** | ~10 REST endpoints FastAPI + upload ảnh cục bộ + cài đặt Engine gợi ý Rule-based & Scoring. |
| **3.3** | Lập trình Frontend Web responsive (React/Next.js + Tailwind CSS) các luồng lõi | 3 | Dev | 9 | 12 | 15 | **12.00** | **1.00** | **Cao** | 4–5 màn hình chính (Hồ sơ, Tủ đồ CRUD/lọc, Gợi ý theo bối cảnh, Chi tiết bộ phối) responsive PC/mobile. |
| **3.4** | Kiểm thử tích hợp bản lõi Tuần 3 & rà soát tiến độ đường cơ sở | 3 | QA | 4 | 5 | 6 | **5.00** | 0.33 | Thấp | Kiểm thử End-to-End Frontend ↔ FastAPI (3h) + họp rà soát mốc Tuần 3 cùng PM (2h). |
| **4.1** | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | 4 | Dev | 6 | 8 | 10 | **8.00** | 0.67 | Trung bình | Giao diện + API ghi nhận phản hồi, nút "Chọn mặc hôm nay", trang lịch sử mặc & cập nhật trọng số gợi ý. |
| **4.2** | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | 4 | QA | 6 | 8 | 10 | **8.00** | 0.67 | Trung bình | Chạy >= 30 test cases (5 luồng web + 15 kịch bản gợi ý), đo thời gian phản hồi API & tổng hợp Test Report. |
| **4.3** | Khắc phục lỗi (Bug fixing) & hoàn thiện hướng dẫn chạy cục bộ (`README`, `.env.example`) | 4 | Dev | 3 | 5 | 7 | **5.00** | 0.67 | Trung bình | Sửa lỗi phát hiện từ Test Report `4.2` (0 lỗi Blocker/Critical), chỉnh sửa tài liệu kỹ thuật/README + họp định kỳ & xử lý rủi ro Tuần 4. |
| **4.4** | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | 4 | BA | 6 | 8 | 10 | **8.00** | 0.67 | Trung bình | Hướng dẫn >= 10 người dùng thử nghiệm trên prototype, ghi nhận thời gian chọn đồ & phản hồi thực tế. |
| **5.1** | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | 5 | BA | 6 | 8 | 10 | **8.00** | 0.67 | Trung bình | Tổng hợp thống kê trước–sau (`MT3`, `MT4`, `MT5`), vẽ biểu đồ so sánh & viết phần đánh giá hạn chế (`SP4`). |
| **5.2** | Biên soạn báo cáo tổng kết NCKH (`baocao_doan.pdf`) & Slide thuyết trình | 5 | PM | 10 | 12 | 14 | **12.00** | 0.67 | Trung bình | Tổng hợp báo cáo đồ án NCKH (~35–45 trang xuất PDF) + thiết kế bộ Slide (~15–18 slide), kịch bản bảo vệ (demo + Q&A) & diễn tập. |
| **5.3** | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | 5 | PM | 8 | 10 | 12 | **10.00** | 0.67 | Trung bình | Kiểm tra chéo 100% Checklist mục 8 `README.md`, chỉnh sửa hoàn thiện hồ sơ QLDA, họp tổng kết & mở Pull Request nộp bài. |

---

## 3. Tổng Hợp Bottom-Up Theo Giai Đoạn (WBS Cấp 2) Và Quỹ Dự Phòng

| Mã GĐ | Giai đoạn (WBS Cấp 2 / Milestone) | Số gói Cấp 3 | Tổng `O` (giờ) | Tổng `M` (giờ) | Tổng `P` (giờ) | **Tổng `E` (giờ)** | Tỷ trọng (%) |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.0** | Giai đoạn 1 (Tuần 1): Khởi tạo & Xác định phạm vi (Task 01) | 6 | 17 | 23 | 29 | **23.00** | 15.33% |
| **2.0** | Giai đoạn 2 (Tuần 2): Lập kế hoạch & Thiết kế hệ thống | 5 | 22 | 31 | 40 | **31.00** | 20.67% |
| **3.0** | Giai đoạn 3 (Tuần 3): Xây dựng Prototype Web lõi & CSDL mẫu | 4 | 27 | 37 | 47 | **37.00** | 24.67% |
| **4.0** | Giai đoạn 4 (Tuần 4): Hoàn thiện tính năng, Kiểm thử QA & Thực nghiệm | 4 | 21 | 29 | 37 | **29.00** | 19.33% |
| **5.0** | Giai đoạn 5 (Tuần 5): Tổng kết nghiên cứu, Hoàn thiện hồ sơ & Nghiệm thu | 3 | 24 | 30 | 36 | **30.00** | 20.00% |
| | **Tổng nỗ lực cơ sở (Baseline Effort `E`)** | **22** | **111** | **150** | **189** | **150.00** | **100.00%** |
| | **Quỹ dự phòng rủi ro ước lượng (Contingency Reserve – 15%)** | — | — | — | — | **22.50** | — |
| | **Tổng nỗ lực dự kiến (gồm dự phòng 15%)** | **22** | — | — | — | **172.50** | — |

> **Nhận xét rủi ro PERT:** Có 02 gói công việc mang độ bất định cao (`\sigma >= 1.00`) tập trung ở Tuần 3 là **`3.2`** (`\sigma = 1.33` giờ) và **`3.3`** (`\sigma = 1.00` giờ), đều thuộc phạm vi lập trình Prototype Web. Quỹ dự phòng **22.50 giờ** (15%) và tổng quỹ giờ khả dụng toàn nhóm **213.75 giờ** (còn dư 41.25 giờ đệm so với 172.50 giờ) đủ sức hấp thụ rủi ro này nếu phân bổ tải hợp lý.
>
> **Xác nhận rà soát kỹ thuật (Đặng Xuân Minh – Tech Lead):** Đã kiểm tra và thống nhất định mức PERT cho các gói thiết kế & lập trình lõi (`1.4`, `2.3`, `2.4`, `3.1`, `3.2`, `3.3`, `4.1`). Trong đó, rủi ro phát sinh ở `3.2` (`12.00` giờ) và `4.1` (`8.00` giờ) được giảm thiểu bằng việc tách phần Engine gợi ý & script CSDL sang Tech Lead đồng thực hiện và tái sử dụng bộ luật đã chốt ở `2.4`.

---

## 4. Ước Lượng Tài Nguyên Phi Nhân Sự Và Dự Toán Chi Phí

### 4.1. Tài nguyên phi nhân sự (Hạ tầng, Phần mềm, Dữ liệu)

| Nhóm RBS | Hạng mục tài nguyên | Số lượng / Định mức | Phương án sử dụng | Chi phí thực chi |
| :--- | :--- | :--- | :--- | :---: |
| **Hạ tầng (2.0)** | Laptop cá nhân (8–16 GB RAM) | 05 máy | Chạy IDE, localhost Next.js + FastAPI + SQLite | 0 VNĐ |
| **Hạ tầng (2.0)** | Điện thoại cá nhân (Android/iOS) | 05 thiết bị | Kiểm thử giao diện responsive trên trình duyệt di động | 0 VNĐ |
| **Phần mềm (3.0)** | VS Code, Git/GitHub, GitHub Projects, Draw.io, Google Forms | Không giới hạn | Tài khoản giáo dục / miễn phí | 0 VNĐ |
| **Thư viện & API (3.0)** | React/Next.js, Tailwind CSS, Python FastAPI, SQLite 3 / PostgreSQL 15 | Mã nguồn mở | Chạy cục bộ; dữ liệu thời tiết giả lập / OpenWeatherMap Free Tier | 0 VNĐ |
| **Dữ liệu (3.0)** | Bộ dữ liệu tủ đồ mẫu + Dữ liệu khảo sát người dùng | `>= 50` món đồ (`~50–100 MB` ảnh) + `>= 10` mẫu khảo sát | Tự tạo/chụp & ẩn danh theo quy chuẩn bảo mật `02_tuyen_bo_pham_vi.md` | 0 VNĐ |

### 4.2. Dự toán chi phí quy đổi giả định (Thực hành lập dự toán CNTT)

*(Áp dụng đơn giá nhân công giả định mức sinh viên/Junior để thực hành dự toán theo RBS 4.0; **ngân sách tiền mặt thực chi của nhóm vẫn là 0 VNĐ** theo ràng buộc `C4` tại `02_tuyen_bo_pham_vi.md`.)*

| Hạng mục chi phí | Số giờ công (sau cân bằng) | Đơn giá quy đổi (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) | Thực chi tiền mặt |
| :--- | :---: | :---: | :---: | :---: |
| Nhân công PM – Phùng Minh Anh | 28.00 | 80.000 | 2.240.000 | 0 VNĐ |
| Nhân công BA – Vũ Tuấn Khanh | 26.00 | 70.000 | 1.820.000 | 0 VNĐ |
| Nhân công Tech Lead – Đặng Xuân Minh | 31.00 | 90.000 | 2.790.000 | 0 VNĐ |
| Nhân công Dev – Vũ Huy Hoàng | 36.00 | 80.000 | 2.880.000 | 0 VNĐ |
| Nhân công QA – Trần Thị Anh Thư | 29.00 | 70.000 | 2.030.000 | 0 VNĐ |
| Chi phí hạ tầng, phần mềm, API, dữ liệu | — | 0 | 0 | 0 VNĐ |
| **Tổng chi phí cơ sở (Baseline Cost)** | **150.00** | — | **11.760.000** | **0 VNĐ** |
| **Dự phòng rủi ro (Contingency Reserve – 15%)** | **22.50** | — | **1.764.000** | **0 VNĐ** |
| **Tổng dự toán dự án (Total Budget)** | **172.50** | — | **13.524.000** | **0 VNĐ** |
