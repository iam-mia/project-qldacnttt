# 02. Bảng Ước Lượng Nguồn Lực PERT Theo WBS Cấp 3 Và Phân Tích Thống Kê Rủi Ro

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực (Chuẩn hóa PERT)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (`ahnhtu22` – QA) & Đặng Xuân Minh (`XuanMinh833` – Tech Lead) · **Ngày cập nhật:** 16/12/2026  
> **Đường cơ sở tham chiếu:** `03_wbs_phan_ra_cong_viec.md` (22 gói công việc WBS Cấp 3), `02_bang_anh_xa_wbs_issues.md` (`#1`–`#22`), `01_co_cau_va_nang_luc_nguon_luc.md` (Available Hours `213.75h`).

---

## 1. Quy Ước Tính Toán Và Ngưỡng Cảnh Báo Rủi Ro

- **Phạm vi ước lượng:** 100% các gói công việc **WBS Cấp 3** (`1.1`–`5.3`, tổng cộng **22 gói công việc** khớp 1-1 với 22 GitHub Issues `#1`–`#22`), đã bao gồm đủ 6 nhóm công việc ẩn: họp định kỳ & giải quyết rủi ro (`1.1`, `2.1`, `3.4`, `5.3`); thu thập, làm sạch & gán nhãn dữ liệu (`3.1`, `4.4`); tích hợp các thành phần (`3.4`); kiểm thử, bug fixing & viết lại tài liệu (`2.5`, `4.2`, `4.3`); viết báo cáo NCKH (`5.2`); chuẩn bị slide & kịch bản bảo vệ (`5.2`).
- **Đơn vị đo thống nhất:** Giờ công (`person-hours`).
- **Công thức PERT 3 điểm** *(với ràng buộc $0 < O \le M \le P$, phân bố lệch phải phản ánh rủi ro kỹ thuật/dữ liệu thực tế, không đặt đối xứng máy móc)*:
  $$E_i = \frac{O_i + 4M_i + P_i}{6} \qquad \sigma_i = \frac{P_i - O_i}{6} \qquad V_i = \sigma_i^2 = \left(\frac{P_i - O_i}{6}\right)^2$$
- **Tổng hợp Bottom-Up & hợp nhất độ lệch chuẩn:**
  $$E_{\text{tổng}} = \sum_{i=1}^{n} E_i \qquad \sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{n} \sigma_i^2} = \sqrt{\sum_{i=1}^{n} V_i}$$
- **Quy tắc làm tròn & đồng bộ:** Các cột `E`, `sigma`, `V` giữ **2 chữ số thập phân**. Giá trị `E` của từng gói đạt số nguyên khớp 100% với trường `Estimate (h)` trên GitHub Projects #8 và `03_danh_gia_va_can_bang_nguon_luc.md`.
- **Ngưỡng cảnh báo rủi ro:**
  - **Thấp:** $\sigma_i < 1.00$ giờ
  - **Trung bình:** $1.00 \le \sigma_i < 1.50$ giờ
  - **Cao (Cảnh báo):** $\sigma_i \ge 1.50$ giờ (hoặc $P_i - O_i \ge 10.00$ giờ); riêng các gói $\sigma_i \ge 2.00$ giờ là **Rất cao**, cần theo dõi sát hàng tuần.

---

## 2. Bảng PERT Chi Tiết Cho 100% WBS Cấp 3 (Khớp 1-1 GitHub Issues)

*(Lưu ý: cột Phụ trách ghi tài khoản GitHub người chịu trách nhiệm chính `R` trước cân bằng; bảng cân bằng tải chi tiết sau điều chuyển xem tại `03_danh_gia_va_can_bang_nguon_luc.md`.)*

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (*Basis of Estimates*) |
| :-: | :-: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1.1` | [#1](https://github.com/iam-mia/project-qldacnttt/issues/1) | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | `iam-mia` | 2.00 | 3.00 | 4.00 | **3.00** | 0.33 | 0.11 | Thấp | Fork repo, tạo nhánh nhóm, cấu trúc 4 thư mục và 1 buổi họp khởi động (1h). |
| `1.2` | [#2](https://github.com/iam-mia/project-qldacnttt/issues/2) | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | `tuankhanh594` | 3.00 | 3.50 | 7.00 | **4.00** | 0.67 | 0.44 | Thấp | Tài liệu `01` (~97 dòng): 6 mục tiêu SMART, 5 sản phẩm cốt lõi, 6 nhóm stakeholder. |
| `1.3` | [#3](https://github.com/iam-mia/project-qldacnttt/issues/3) | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | `HuyHoang5906` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Trung bình | Tài liệu `02` (~179 dòng): 5 nhóm Deliverables, 8 mục Out-of-Scope, 6 giả định, 5 ràng buộc. |
| `1.4` | [#4](https://github.com/iam-mia/project-qldacnttt/issues/4) | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | `XuanMinh833` | 3.00 | 3.50 | 7.00 | **4.00** | 0.67 | 0.44 | Thấp | Cây WBS 3 cấp (5 giai đoạn, 22 gói Cấp 3) và bảng Từ điển WBS 22 dòng. |
| `1.5` | [#5](https://github.com/iam-mia/project-qldacnttt/issues/5) | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | `ahnhtu22` | 3.00 | 3.50 | 7.00 | **4.00** | 0.67 | 0.44 | Thấp | Ma trận RACI 22 gói × 5 thành viên + tóm tắt cơ chế kiểm soát phạm vi 5 bước. |
| `1.6` | [#6](https://github.com/iam-mia/project-qldacnttt/issues/6) | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | `iam-mia` | 2.00 | 3.00 | 4.00 | **3.00** | 0.33 | 0.11 | Thấp | Quy trình CR 5 bước, ma trận 3 cấp phê duyệt, biểu mẫu CR và ghi nhận `CR-01`. |
| `2.1` | [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) | Lập kế hoạch tiến độ 05 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | `iam-mia` | 4.00 | 5.50 | 10.00 | **6.00** | 1.00 | 1.00 | Trung bình | Biểu đồ Gantt 22 gói + Risk Register (>= 8 rủi ro) + thiết lập lịch họp định kỳ hàng tuần. |
| `2.2` | [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | `tuankhanh594` | 4.00 | 5.50 | 10.00 | **6.00** | 1.00 | 1.00 | Trung bình | Đặc tả 5 luồng nghiệp vụ chính + bộ câu hỏi khảo sát baseline (12 câu Google Forms). |
| `2.3` | [#9](https://github.com/iam-mia/project-qldacnttt/issues/9) | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – SQLite/PostgreSQL) & API | `XuanMinh833` | 4.00 | 5.50 | 10.00 | **6.00** | 1.00 | 1.00 | Trung bình | Sơ đồ kiến trúc 3 lớp, ERD 5 bảng (`Users`, `ClothingItems`, `Outfits`, `WearHistory`, `Feedbacks`) & 10 nhóm API (13 thao tác GET/POST/PUT/DELETE). |
| `2.4` | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | Đặc tả bộ luật phối đồ (Rule-based) & cơ chế chấm điểm cá nhân hoá | `XuanMinh833` | 4.00 | 6.00 | 14.00 | **7.00** | **1.67** | 2.78 | **Cao** | 4 luật cứng (`HR-01`–`HR-04`) + 5 thành phần điểm (gồm điểm phạt chống lặp đồ) + 6 dịp mặc + 15 kịch bản tham chiếu. |
| `2.5` | [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | `ahnhtu22` | 4.00 | 5.50 | 10.00 | **6.00** | 1.00 | 1.00 | Trung bình | Test Plan + >= 15 kịch bản chuẩn thuật toán gợi ý + >= 15 test cases cho 5 luồng web. |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | Khởi tạo script CSDL; thu thập, làm sạch và gán nhãn dữ liệu tủ đồ mẫu (`>= 50` món đồ, `>= 02` hồ sơ) | `HuyHoang5906` | 5.00 | 7.00 | 15.00 | **8.00** | **1.67** | 2.78 | **Cao** | Script migration SQLite/PostgreSQL + thu thập, làm sạch ảnh & gán nhãn >= 5 thuộc tính cho >= 50 món đồ. |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | Lập trình Backend API (Python FastAPI) & tích hợp module gợi ý trang phục | `HuyHoang5906` | 8.00 | 10.50 | 22.00 | **12.00** | **2.33** | 5.44 | **Rất cao** | 13 thao tác API FastAPI + upload ảnh cục bộ + cài đặt Engine gợi ý (4 luật cứng, 5 thành phần điểm). |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | Lập trình Frontend Web responsive (React/Next.js + Tailwind CSS) các luồng lõi | `HuyHoang5906` | 8.00 | 11.00 | 20.00 | **12.00** | **2.00** | 4.00 | **Rất cao** | 4–5 màn hình chính (Hồ sơ, Tủ đồ CRUD/lọc, Gợi ý theo bối cảnh, Chi tiết bộ phối) responsive PC/mobile. |
| `3.4` | [#15](https://github.com/iam-mia/project-qldacnttt/issues/15) | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | `ahnhtu22` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Trung bình | Tích hợp Frontend ↔ FastAPI ↔ CSDL (2h) + kiểm thử E2E (2h) + họp định kỳ giải quyết rủi ro Tuần 3 (1h). |
| `4.1` | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | `HuyHoang5906` | 5.00 | 7.00 | 15.00 | **8.00** | **1.67** | 2.78 | **Cao** | 3 tính năng (Thích/Không thích, "Chọn mặc hôm nay", trang lịch sử mặc) trên 3 thao tác API và 2 bảng CSDL (`Feedbacks`, `WearHistory`) + cập nhật trọng số gợi ý. |
| `4.2` | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | `ahnhtu22` | 5.00 | 7.50 | 13.00 | **8.00** | 1.33 | 1.78 | Trung bình | Chạy >= 30 test cases (5 luồng web + 15 kịch bản gợi ý), đo phản hồi API <= 3s & lập Test Report. |
| `4.3` | [#18](https://github.com/iam-mia/project-qldacnttt/issues/18) | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | `HuyHoang5906` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Trung bình | Sửa lỗi từ 1 Test Report `4.2` (0 Blocker/Critical) + 1 vòng kiểm thử hồi quy >= 30 test cases + viết lại 2 tệp (`README`, `.env.example`). |
| `4.4` | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | `tuankhanh594` | 5.00 | 7.00 | 15.00 | **8.00** | **1.67** | 2.78 | **Cao** | Tuyển 14 người để có >= 10 người dùng hợp lệ, >= 3 lượt chọn đồ/người; ghi nhận thời gian chọn đồ & phản hồi thực tế. |
| `5.1` | [#20](https://github.com/iam-mia/project-qldacnttt/issues/20) | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | `tuankhanh594` | 5.00 | 7.50 | 13.00 | **8.00** | 1.33 | 1.78 | Trung bình | Thống kê 3 chỉ số (`MT3`, `MT4`, `MT5`) trên >= 10 người và >= 50 lượt đánh giá, vẽ biểu đồ so sánh & viết phần hạn chế (`SP4`). |
| `5.2` | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | `iam-mia` | 9.00 | 11.00 | 19.00 | **12.00** | **1.67** | 2.78 | **Cao** | Viết báo cáo NCKH (~35–45 trang PDF) + thiết kế bộ Slide (~15–18 slide) + kịch bản bảo vệ & diễn tập. |
| `5.3` | [#22](https://github.com/iam-mia/project-qldacnttt/issues/22) | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | `iam-mia` | 7.00 | 9.50 | 15.00 | **10.00** | 1.33 | 1.78 | Trung bình | Kiểm tra 7 mục Checklist `README.md`, đối chiếu 22 Issues với hồ sơ QLDA, 1 buổi họp tổng kết & mở 1 Pull Request nộp bài. |

---

## 3. Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Quỹ Dự Phòng

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` | Tổng `M` | Tổng `P` | Tổng `E` (h) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :-: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.0` | Tuần 1 - Khởi tạo & xác định phạm vi | 6 | 16.00 | 21.00 | 38.00 | **23.00** | 2.56 | **1.60** | Độ bất định thấp, chủ yếu là tài liệu QLDA chuẩn hoá. |
| `2.0` | Tuần 2 - Lập kế hoạch & thiết kế hệ thống | 5 | 20.00 | 28.00 | 54.00 | **31.00** | 6.78 | **2.60** | Rủi ro tập trung ở gói `2.4` (đặc tả bộ luật phối đồ). |
| `3.0` | Tuần 3 - Prototype Web lõi & CSDL mẫu | 4 | 24.00 | 33.00 | 66.00 | **37.00** | 13.22 | **3.64** | **Phương sai lớn nhất dự án** do lập trình Backend/Frontend & dữ liệu mẫu. |
| `4.0` | Tuần 4 - Hoàn thiện, kiểm thử & thực nghiệm | 4 | 18.00 | 26.00 | 52.00 | **29.00** | 8.33 | **2.89** | Rủi ro ở tinh chỉnh cá nhân hoá (`4.1`) và mời đủ 10 người dùng thử (`4.4`). |
| `5.0` | Tuần 5 - Tổng kết & nghiệm thu | 3 | 21.00 | 28.00 | 47.00 | **30.00** | 6.33 | **2.52** | Rủi ro ở tổng hợp báo cáo dài & diễn tập bảo vệ (`5.2`). |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **22** | **99.00** | **136.00** | **257.00** | **150.00** | **37.22** | **6.10** | $\sigma_{\text{tổng}} = \sqrt{37.22} = 6.10\text{h}$ (không cộng tuyến tính $\sigma_i$). |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **22.50** | — | — | Chọn `15%` ($\approx 3.69\sigma_{\text{tổng}}$) vì dự án có phát triển Prototype Web mới trong thời gian ngắn 5 tuần. |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **22** | — | — | — | **172.50** | — | — | Thấp hơn quỹ khả dụng `213.75h` (còn đệm `41.25h` an toàn). |

---

## 4. Phân Tích Khoảng Tin Cậy Và Xác Suất Hoàn Thành (Phần Nâng Cao)

### 4.1. Khoảng tin cậy thống kê toàn dự án ($E_{\text{tổng}} = 150.00\text{h}$, $\sigma_{\text{tổng}} = 6.10\text{h}$)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 213.75h`) | Kết luận khả thi |
| :---: | :--- | :---: | :---: | :--- |
| `68.26%` | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | `[143.90, 156.10]` | Cận trên `156.10h` < `213.75h` (dư `57.65h`) | **Đạt (An toàn cao)** |
| `95.45%` | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | `[137.80, 162.20]` | Cận trên `162.20h` < `213.75h` (dư `51.55h`) | **Đạt (An toàn cao)** |
| `99.73%` | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | `[131.70, 168.30]` | Cận trên `168.30h` < `213.75h` (dư `45.45h`) | **Đạt (Rất khả thi)** |

### 4.2. Phân tích Đường găng (Critical Path) và chỉ số $Z$-score
- **Chuỗi phụ thuộc dài nhất (Đường găng – 16 gói):** `#1 (1.1) → #2 (1.2) → #3 (1.3) → #8 (2.2) → #9 (2.3) → #12 (3.1) → #13 (3.2) → #14 (3.3) → #15 (3.4) → #16 (4.1) → #17 (4.2) → #18 (4.3) → #19 (4.4) → #20 (5.1) → #21 (5.2) → #22 (5.3)`.
- **Tổng thời lượng kỳ vọng đường găng:** $E_{CP} = 120.00\text{ giờ}$.
- **Tổng phương sai đường găng:** $\sum_{i \in CP} V_i = 31.44 \implies \sigma_{CP} = \sqrt{31.44} = 5.61\text{ giờ}$.
- **Xác suất hoàn thành với quỹ dự phòng 15% ($T_{CP} = E_{CP} \times 1.15 = 138.00\text{ giờ}$):**
  $$Z = \frac{138.00 - 120.00}{5.61} = \mathbf{3.21} \implies P(X \le 138.00) \approx \mathbf{99.93\%}$$
- **Kết luận:** Với kỷ luật cân bằng tải giữa Tech Lead và Dev cùng quỹ dự phòng `15%`, xác suất hoàn thành đường găng trong mức `138.00` giờ công đạt trên **99%**. Kết quả này tính theo giờ công và giả định các gói độc lập; rủi ro về lịch (lịch thi, nghỉ Tết Dương lịch) được theo dõi riêng ở Phần 5 và `06_danh_gia_du_lieu_khao_sat.md` (Mục 5).

---

## 5. Danh Sách Gói Rủi Ro Cao ($\sigma \ge 1.50\text{h}$) Và Biện Pháp Giảm Thiểu

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :-: | :-: | ---: | ---: | :--- | :--- |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | 14.00 | **2.33** | Tích hợp Engine gợi ý Rule-based + upload ảnh + xử lý ngoại lệ API FastAPI có thể phát sinh lỗi logic. | Chia đôi tải: Tech Lead code Engine gợi ý, Dev code API CRUD; hoàn thiện đặc tả API ở `2.3` trước khi code. |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | 12.00 | **2.00** | Giao diện Next.js + Tailwind CSS nhiều trạng thái lọc tủ đồ và responsive mobile dễ mất thời gian chỉnh CSS/state. | Dựng khung Next.js sớm ở cuối Tuần 2; dùng component thư viện chuẩn; chỉ định Tech Lead làm Backup. |
| `2.4` | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | 10.00 | **1.67** | Cân chỉnh trọng số *hard/soft rules* sao cho bộ phối hợp lý và không trùng lặp món. | Review chéo bộ luật với BA và QA ngay trong Tuần 2 bằng 15 kịch bản mẫu. |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | 10.00 | **1.67** | Thu thập, cắt/chuẩn hoá ảnh và gán nhãn `>= 50` món đồ thủ công dễ mất thời gian và sai lệch thuộc tính. | Chia nhỏ cho 3 thành viên (TL viết script seed, Dev chuẩn hoá ảnh, BA nhập thuộc tính). |
| `4.1` | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | 10.00 | **1.67** | Luồng phản hồi Thích/Không thích tác động trực tiếp đến điểm ưu tiên và lịch sử mặc. | Pair Work giữa Dev và Tech Lead trong 2h đầu để thống nhất công thức cập nhật trọng số. |
| `4.4` | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | 10.00 | **1.67** | Phụ thuộc lịch rảnh của `>= 10` người dùng thử nghiệm thực tế trong Tuần 4. | Lập danh sách người dùng thử ngay từ Tuần 2; ghép cặp BA + QA cùng thu thập và nhắc lịch. |
| `5.2` | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | 10.00 | **1.67** | Khối lượng tổng hợp báo cáo NCKH (35–45 trang), slide và kịch bản bảo vệ lớn vào tuần cuối. | Dựng khung báo cáo & slide sớm từ Tuần 4 (`PM +6h`, `BA +1h`) để làm phẳng tải Tuần 5. |

---

## 6. Ước Lượng Tài Nguyên Phi Nhân Sự Và Dự Toán Chi Phí

### 6.1. Tài nguyên phi nhân sự (Hạ tầng, Phần mềm, Dữ liệu)

| Nhóm RBS | Hạng mục tài nguyên | Số lượng / Định mức | Phương án sử dụng | Chi phí thực chi |
| :--- | :--- | :--- | :--- | :---: |
| **Hạ tầng (2.0)** | Laptop cá nhân (8–16 GB RAM) | 05 máy | Chạy IDE, localhost Next.js + FastAPI + SQLite | 0 VNĐ |
| **Hạ tầng (2.0)** | Điện thoại cá nhân (Android/iOS) | 05 thiết bị | Kiểm thử giao diện responsive trên trình duyệt di động | 0 VNĐ |
| **Phần mềm (3.0)** | VS Code, Git/GitHub, GitHub Projects, Draw.io, Google Forms | Không giới hạn | Tài khoản giáo dục / miễn phí | 0 VNĐ |
| **Thư viện & API (3.0)** | React/Next.js, Tailwind CSS, Python FastAPI, SQLite 3 / PostgreSQL 15 | Mã nguồn mở | Chạy cục bộ; dữ liệu thời tiết giả lập / OpenWeatherMap Free Tier | 0 VNĐ |
| **Dữ liệu (3.0)** | Bộ dữ liệu tủ đồ mẫu + Dữ liệu khảo sát người dùng | `>= 50` món đồ + `>= 10` mẫu khảo sát | Tự tạo/chụp & ẩn danh theo quy chuẩn bảo mật `02_tuyen_bo_pham_vi.md` | 0 VNĐ |

### 6.2. Dự toán chi phí quy đổi giả định (Thực hành lập dự toán CNTT)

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
