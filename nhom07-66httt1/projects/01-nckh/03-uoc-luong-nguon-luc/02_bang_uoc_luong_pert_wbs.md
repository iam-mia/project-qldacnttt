# 02. Bảng Ước Lượng Nguồn Lực PERT Theo WBS Cấp 3 Và Phân Tích Thống Kê Rủi Ro

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực (`CR-03`: 10 tuần / Mobile + Cloud AI/ML + PostgreSQL)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (`ahnhtu22` – QA) & Đặng Xuân Minh (`XuanMinh833` – Tech Lead) · **Ngày cập nhật:** 23/12/2026  
> **Đường cơ sở tham chiếu:** `03_wbs_phan_ra_cong_viec.md` (10 tuần, 22 gói WBS Cấp 3), `02_bang_anh_xa_wbs_issues.md` (`#1`–`#22`), `01_co_cau_va_nang_luc_nguon_luc.md` (Available Hours `427.50h`).

---

## 1. Quy Ước Tính Toán, Cơ Sở Định Mức Và Ngưỡng Cảnh Báo Rủi Ro

- **Phạm vi ước lượng:** 100% các gói công việc **WBS Cấp 3** (`1.1`–`5.3`, tổng cộng **22 gói công việc** khớp 1-1 với 22 GitHub Issues `#1`–`#22`), đã bao gồm đủ 6 nhóm công việc ẩn: họp định kỳ & giải quyết rủi ro (`1.1`, `2.1`, `3.4`, `5.3`); thu thập, làm sạch & gán nhãn dữ liệu (`3.1`, `4.4`); tích hợp các thành phần (`3.4`); kiểm thử, bug fixing & viết lại tài liệu (`2.5`, `4.2`, `4.3`); viết báo cáo NCKH (`5.2`); chuẩn bị slide & kịch bản bảo vệ (`5.2`).
- **Công thức hiệu chỉnh `M` & PERT 3 điểm** *(ràng buộc $0 < O \le M \le P$, phân bố lệch phải)*:
  $$M = (\text{Khối lượng} \times \text{Định mức}) \times K_{\text{kỹ năng}} + \text{Tự học/Tích hợp}$$
  $$E_i = \frac{O_i + 4M_i + P_i}{6} \qquad \sigma_i = \frac{P_i - O_i}{6} \qquad V_i = \sigma_i^2 \qquad \sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{n} V_i}$$
- **Ngưỡng cảnh báo rủi ro:** Thấp ($\sigma_i < 2.00\text{h}$), Trung bình ($2.00 \le \sigma_i < 3.00\text{h}$), **Cao** ($\sigma_i \ge 3.00\text{h}$), **Rất cao** ($\sigma_i \ge 5.00\text{h}$).

---

## 2. Bảng PERT Chi Tiết Cho 100% WBS Cấp 3 (Khớp 1-1 GitHub Issues)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (*Basis of Estimates*) |
| :-: | :-: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1.1` | [#1](https://github.com/iam-mia/project-qldacnttt/issues/1) | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | `iam-mia` | 3.00 | 3.75 | 6.00 | **4.00** | 0.50 | 0.25 | Thấp | Fork repo + cấu trúc 4 thư mục + họp khởi động 1.5h (`K=1.0`). |
| `1.2` | [#2](https://github.com/iam-mia/project-qldacnttt/issues/2) | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | `tuankhanh594` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Thấp | 6 mục tiêu SMART + 5 SP + 6 nhóm Stakeholder (`K=1.0`). |
| `1.3` | [#3](https://github.com/iam-mia/project-qldacnttt/issues/3) | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | `HuyHoang5906` | 4.00 | 5.50 | 10.00 | **6.00** | 1.00 | 1.00 | Thấp | 5 Deliverables + 8 Out-of-Scope + 11 giả định/ràng buộc (`K=1.25`). |
| `1.4` | [#4](https://github.com/iam-mia/project-qldacnttt/issues/4) | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | `XuanMinh833` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Thấp | Cây WBS 3 cấp (5 giai đoạn, 22 gói) + Từ điển WBS 22 dòng. |
| `1.5` | [#5](https://github.com/iam-mia/project-qldacnttt/issues/5) | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | `ahnhtu22` | 3.00 | 3.75 | 6.00 | **4.00** | 0.50 | 0.25 | Thấp | Ma trận RACI 22×5 + cột Backup + tóm tắt kiểm soát phạm vi. |
| `1.6` | [#6](https://github.com/iam-mia/project-qldacnttt/issues/6) | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | `iam-mia` | 3.00 | 3.75 | 6.00 | **4.00** | 0.50 | 0.25 | Thấp | Quy trình CR 5 bước + 3 cấp duyệt + biểu mẫu CR + `CR-01`..`CR-03`. |
| `2.1` | [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) | Lập kế hoạch tiến độ 10 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | `iam-mia` | 6.00 | 9.00 | 18.00 | **10.00** | 2.00 | 4.00 | Trung bình | Gantt 22 gói (10 tuần) + Risk Register (12 rủi ro Cloud/Mobile) + lịch họp tuần. |
| `2.2` | [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | `tuankhanh594` | 7.00 | 10.75 | 22.00 | **12.00** | 2.50 | 6.25 | Trung bình | Đặc tả 5 luồng nghiệp vụ Mobile App (~14 trang SRS) + form khảo sát 12 câu. |
| `2.3` | [#9](https://github.com/iam-mia/project-qldacnttt/issues/9) | Thiết kế kiến trúc hệ thống, lược đồ PostgreSQL 15 (ERD), Cloud Storage & API | `XuanMinh833` | 10.00 | 14.50 | 28.00 | **16.00** | **3.00** | 9.00 | **Cao** | Kiến trúc Mobile–FastAPI–PostgreSQL 15–Supabase Storage + ERD 5 bảng + 12 APIs (`K=1.1`). |
| `2.4` | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | Đặc tả hệ thống Hybrid (Rule-based + mô hình AI/ML phân loại ảnh & ranking) | `XuanMinh833` | 10.00 | 14.50 | 28.00 | **16.00** | **3.00** | 9.00 | **Cao** | Kiến trúc MobileNetV3 + LightGBM + tập Hard Rules thời tiết/dịp + bộ 3 nhóm nhãn. |
| `2.5` | [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | `ahnhtu22` | 7.00 | 10.75 | 22.00 | **12.00** | 2.50 | 6.25 | Trung bình | Test Plan + 35 Test Cases (15 kịch bản Hybrid AI/Rule + 20 luồng Mobile/API). |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | Khởi tạo script PostgreSQL; thu thập, làm sạch và gán nhãn dữ liệu ảnh Kaggle + tủ đồ mẫu | `tuankhanh594` | 14.00 | 21.50 | 44.00 | **24.00** | **5.00** | 25.00 | **Rất cao** | Script PostgreSQL 15 (Supabase) + lọc/chuẩn hoá 3.000–5.000 ảnh Kaggle (MIT/CC0) + gán nhãn `>= 50` món mẫu. |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | Huấn luyện mô hình AI/ML trên Cloud (Colab GPU) & lập trình Backend API (FastAPI) | `XuanMinh833` | 24.00 | 32.00 | 64.00 | **36.00** | **6.67** | 44.44 | **Rất cao** | Train & eval MobileNetV3 + LightGBM trên Colab T4 (14h) + 12 endpoints FastAPI kết nối Supabase PG/Storage (18h). |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | Lập trình Mobile App (React Native / Expo) các luồng lõi & kết nối API | `HuyHoang5906` | 26.00 | 33.50 | 68.00 | **38.00** | **7.00** | 49.00 | **Rất cao** | 6 màn hình React Native/Expo (`5h/màn = 30h`) + upload ảnh trực tiếp lên Storage/API & test Expo Go (8h). |
| `3.4` | [#15](https://github.com/iam-mia/project-qldacnttt/issues/15) | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | `ahnhtu22` | 10.00 | 14.50 | 28.00 | **16.00** | **3.00** | 9.00 | **Cao** | Ghép Mobile–FastAPI–PostgreSQL–AI Inference (7h) + E2E test (5h) + 2 buổi họp giải quyết rủi ro (4h). |
| `4.1` | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc trên Mobile | `HuyHoang5906` | 14.00 | 19.00 | 36.00 | **21.00** | **3.67** | 13.44 | **Cao** | UI/API phản hồi + retrain/cập nhật ranking LightGBM + lịch sử mặc trên PostgreSQL. |
| `4.2` | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | Kiểm thử toàn diện chức năng Mobile/API, hiệu năng (`<= 3s`) & lập Test Report | `ahnhtu22` | 14.00 | 19.50 | 40.00 | **22.00** | **4.33** | 18.78 | **Cao** | Chạy 35+ Test Cases trên Android/iOS Expo Go + đo inference & API `<= 3s` + Test Report. |
| `4.3` | [#18](https://github.com/iam-mia/project-qldacnttt/issues/18) | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | `iam-mia` | 12.00 | 16.50 | 30.00 | **18.00** | **3.00** | 9.00 | **Cao** | Sửa lỗi QA (6h) + kiểm thử hồi quy đa thiết bị (4h) + viết lại README, `.env.example` Supabase/Colab (8h). |
| `4.4` | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | Triển khai thực nghiệm trên `>= 10` người dùng thử Mobile App & thu thập dữ liệu đo lường | `tuankhanh594` | 12.00 | 16.50 | 30.00 | **18.00** | **3.00** | 9.00 | **Cao** | Cài đặt Expo Go/APK cho 10–12 người dùng (`1.2h/người = 13h`) + tổng hợp log PostgreSQL & khảo sát (5h). |
| `5.1` | [#20](https://github.com/iam-mia/project-qldacnttt/issues/20) | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | `tuankhanh594` | 9.00 | 12.75 | 24.00 | **14.00** | 2.50 | 6.25 | Trung bình | Đánh giá độ chính xác mô hình AI + thống kê trước–sau `MT3/MT4/MT5` + biểu đồ (`SP4`). |
| `5.2` | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | `iam-mia` | 16.00 | 21.00 | 38.00 | **23.00** | **3.67** | 13.44 | **Cao** | Báo cáo NCKH 40–45 trang (13h) + 18–20 slide (5h) + kịch bản demo Mobile & tổng duyệt (5h). |
| `5.3` | [#22](https://github.com/iam-mia/project-qldacnttt/issues/22) | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | `iam-mia` | 10.00 | 12.50 | 24.00 | **14.00** | 2.33 | 5.44 | Trung bình | Rà soát 100% checklist Git/GitHub (5h) + kiểm tra chéo hồ sơ & notebook Colab (6h) + PR (3h). |

---

## 3. Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Quỹ Dự Phòng

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` | Tổng `M` | Tổng `P` | Tổng `E` (h) | Tỷ trọng | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :-: | :--- | ---: | ---: | ---: | ---: | ---: | :-: | ---: | ---: | :--- |
| `1.0` | Tuần 1 - Khởi tạo & xác định phạm vi | 6 | 19.00 | 25.75 | 46.00 | **28.00** | 8.28% | 3.75 | **1.94** | Độ bất định thấp. |
| `2.0` | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | 5 | 40.00 | 59.50 | 118.00 | **66.00** | 19.53% | 34.50 | **5.87** | Rủi ro ở thiết kế PostgreSQL/Storage (`2.3`) & Hybrid AI (`2.4`). |
| `3.0` | Tuần 4–6 - Dữ liệu, Huấn luyện Cloud & Mobile lõi | 4 | 74.00 | 101.50 | 204.00 | **114.00** | 33.73% | 127.44 | **11.29** | **Phương sai lớn nhất dự án** do train AI trên Colab & code Mobile App. |
| `4.0` | Tuần 7–8 - Hoàn thiện Mobile, kiểm thử & thực nghiệm | 4 | 52.00 | 71.50 | 136.00 | **79.00** | 23.37% | 50.22 | **7.09** | Rủi ro ở test đa thiết bị Android/iOS & người dùng thử. |
| `5.0` | Tuần 9–10 - Tổng kết & nghiệm thu | 3 | 35.00 | 46.25 | 86.00 | **51.00** | 15.09% | 25.14 | **5.01** | Rủi ro ở tổng hợp báo cáo NCKH & diễn tập demo Mobile. |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **22** | **220.00** | **304.50** | **590.00** | **338.00** | **100%** | **241.06** | **15.53** | $\sigma_{\text{tổng}} = \sqrt{241.06} = 15.53\text{h}$. |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **50.70** | — | — | — | Chọn `15%` ($\approx 3.26\sigma_{\text{tổng}}$) cho dự án Mobile + Cloud AI/ML. |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **22** | — | — | — | **388.70** | — | — | — | Thấp hơn quỹ khả dụng 10 tuần `427.50h` (còn đệm `38.80h`). |

---

## 4. Phân Tích Khoảng Tin Cậy, Đường Găng Và Tỷ Trọng ISBSG

### 4.1. Khoảng tin cậy thống kê toàn dự án ($E_{\text{tổng}} = 338.00\text{h}$, $\sigma_{\text{tổng}} = 15.53\text{h}$)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`427.50h`) | Kết luận khả thi |
| :---: | :--- | :---: | :---: | :--- |
| `68.26%` | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | `[322.47, 353.53]` | Cận trên `353.53h` < `427.50h` (dư `73.97h`) | **Đạt (An toàn cao)** |
| `95.45%` | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | `[306.95, 369.05]` | Cận trên `369.05h` < `427.50h` (dư `58.45h`) | **Đạt (An toàn cao)** |
| `99.73%` | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | `[291.42, 384.58]` | Cận trên `384.58h` < `427.50h` (dư `42.92h`) | **Đạt (Rất khả thi)** |

### 4.2. Đường găng (Critical Path) và chỉ số $Z$-score
- **Đường găng (15 gói):** `#1 → #2 → #3 → #8 → #9 → #12 → #13 → #15 → #16 → #17 → #18 → #19 → #20 → #21 → #22`.
- **Tổng nỗ lực đường găng:** $E_{CP} = 249.00\text{h}$; **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{171.31} = 13.09\text{h}$.
- **Xác suất hoàn thành với dự phòng 15% ($T_{CP} = 249.00 \times 1.15 = 286.35\text{h}$):**
  $$Z = \frac{286.35 - 249.00}{13.09} = \mathbf{2.85} \implies P(X \le 286.35) \approx \mathbf{99.78\%}$$

---

## 5. Danh Sách Gói Rủi Ro Cao ($\sigma \ge 3.00\text{h}$) Và Biện Pháp Giảm Thiểu

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu & Backup |
| :-: | :-: | ---: | ---: | :--- | :--- |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | 42.00 | **7.00** | Lập trình Mobile App React Native/Expo 6 màn hình, xử lý camera/upload ảnh & tương thích Android/iOS. | Tech Lead (`K6=3`) làm **Backup** hỗ trợ `8h` component dùng chung; test sớm trên Expo Go. |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | 40.00 | **6.67** | Train AI trên Colab GPU (có thể ngắt phiên/hết quota) + kết nối FastAPI với PostgreSQL 15 & Storage. | Chạy song song Colab + Kaggle GPU (`30h/tuần`), lưu checkpoint lên Drive; Dev (`K4=3, K5=4`) là **Backup** và làm chung `18h`. |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | 30.00 | **5.00** | Làm sạch và ánh xạ 3 nhóm nhãn cho 3.000–5.000 ảnh Kaggle dễ có ảnh nhiễu/sai lớp. | Dùng script tự động lọc nhãn `styles.csv` (MIT), QA (`K2=3`) làm **Backup** kiểm tra chéo. |
| `4.2` | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | 26.00 | **4.33** | Kiểm thử hiệu năng inference + API `<= 3s` trên nhiều dòng máy Mobile khác nhau. | Dùng model nhẹ `MobileNetV3-Small` (ONNX), PM/BA hỗ trợ test chéo trên thiết bị cá nhân. |
| `4.1`, `5.2` | `#16`, `#21` | 22–24 | **3.67** | Tinh chỉnh ranking cá nhân hoá & khối lượng viết báo cáo NCKH 40–45 trang. | Pair Work TL+Dev ở `4.1`; dựng khung báo cáo sớm từ Tuần 8 (`BA` + `QA` Backup). |
| `2.3`, `2.4`, `3.4`, `4.3`, `4.4` | `#9`, `#10`, `#15`, `#18`, `#19` | 18.00 | **3.00** | Rủi ro thiết kế DB/AI, ghép Mobile–FastAPI–PostgreSQL và lịch người dùng thử. | Họp rủi ro định kỳ ở `3.4`, phân công rõ người **Backup** có Skill `>= 3/5` cho từng gói. |
