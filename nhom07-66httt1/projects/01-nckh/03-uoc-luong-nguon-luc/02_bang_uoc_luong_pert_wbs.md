# 02. Bảng Ước Lượng Nguồn Lực PERT Theo WBS Cấp 3 Và Phân Tích Thống Kê Rủi Ro

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực (Tái ước lượng `CR-02`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (`ahnhtu22` – QA) & Đặng Xuân Minh (`XuanMinh833` – Tech Lead) · **Ngày cập nhật:** 16/12/2026  
> **Đường cơ sở tham chiếu:** `03_wbs_phan_ra_cong_viec.md` (08 tuần, 22 gói WBS Cấp 3), `02_bang_anh_xa_wbs_issues.md` (`#1`–`#22`), `01_co_cau_va_nang_luc_nguon_luc.md` (Available Hours `342.00h`).

---

## 1. Quy Ước Tính Toán, Cơ Sở Định Mức Và Ngưỡng Cảnh Báo Rủi Ro

- **Phạm vi ước lượng:** 100% các gói công việc **WBS Cấp 3** (`1.1`–`5.3`, tổng cộng **22 gói công việc** khớp 1-1 với 22 GitHub Issues `#1`–`#22`), đã bao gồm đủ 6 nhóm công việc ẩn: họp định kỳ & giải quyết rủi ro (`1.1`, `2.1`, `3.4`, `5.3`); thu thập, làm sạch & gán nhãn dữ liệu (`3.1`, `4.4`); tích hợp các thành phần (`3.4`); kiểm thử, bug fixing & viết lại tài liệu (`2.5`, `4.2`, `4.3`); viết báo cáo NCKH (`5.2`); chuẩn bị slide & kịch bản bảo vệ (`5.2`).
- **Phương pháp xây dựng `M` (Most Likely):** Áp dụng công thức hiệu chỉnh năng lực sinh viên dựa trên **Skill Matrix** (`01_co_cau_va_nang_luc_nguon_luc.md`):
  $$M = (\text{Khối lượng đơn vị} \times \text{Định mức/đơn vị}) \times K_{\text{kỹ năng}} + \text{Giờ tự học/tích hợp}$$
  *(Skill `4/5`: $K = 1.00–1.15$; Skill `3/5`: $K = 1.20–1.50$; Skill `2/5`: $K = 1.60–2.00$.)*
- **Công thức PERT 3 điểm & tổng hợp phương sai** *(ràng buộc $0 < O \le M \le P$, phân bố lệch phải)*:
  $$E_i = \frac{O_i + 4M_i + P_i}{6} \qquad \sigma_i = \frac{P_i - O_i}{6} \qquad V_i = \sigma_i^2 \qquad \sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{n} V_i}$$
- **Ngưỡng cảnh báo rủi ro:**
  - **Thấp:** $\sigma_i < 1.50\text{h}$
  - **Trung bình:** $1.50 \le \sigma_i < 2.50\text{h}$
  - **Cao (Cảnh báo):** $\sigma_i \ge 2.50\text{h}$ (hoặc $P_i - O_i \ge 15.00\text{h}$); riêng $\sigma_i \ge 4.00\text{h}$ là **Rất cao**.

---

## 2. Bảng PERT Chi Tiết Cho 100% WBS Cấp 3 (Khớp 1-1 GitHub Issues)

*(Cột Phụ trách `R` ghi người chịu trách nhiệm chính ban đầu trước cân bằng; bảng phân công sau cân bằng tải 8 tuần xem tại `03_danh_gia_va_can_bang_nguon_luc.md`.)*

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (*Basis of Estimates*) |
| :-: | :-: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1.1` | [#1](https://github.com/iam-mia/project-qldacnttt/issues/1) | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | `iam-mia` | 3.00 | 3.75 | 6.00 | **4.00** | 0.50 | 0.25 | Thấp | Fork repo + cấu trúc 4 thư mục + 1 buổi họp khởi động 1.5h (`K=1.0`, PM Skill 4/5). |
| `1.2` | [#2](https://github.com/iam-mia/project-qldacnttt/issues/2) | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | `tuankhanh594` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Thấp | 6 mục tiêu SMART + 5 SP + 6 nhóm Stakeholder (~3.5h viết + 1h review, `K=1.0`, BA Skill 4/5). |
| `1.3` | [#3](https://github.com/iam-mia/project-qldacnttt/issues/3) | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | `HuyHoang5906` | 4.00 | 5.50 | 10.00 | **6.00** | 1.00 | 1.00 | Thấp | 5 Deliverables + 8 Out-of-Scope + 11 giả định/ràng buộc (`4.4h × K=1.25`, Skill `K1=3/5`); `P` tăng nếu sửa phạm vi. |
| `1.4` | [#4](https://github.com/iam-mia/project-qldacnttt/issues/4) | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | `XuanMinh833` | 3.00 | 4.50 | 9.00 | **5.00** | 1.00 | 1.00 | Thấp | Cây WBS 3 cấp (5 giai đoạn, 22 gói) + Từ điển WBS 22 dòng (`K=1.0`, TL Skill 4/5). |
| `1.5` | [#5](https://github.com/iam-mia/project-qldacnttt/issues/5) | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | `ahnhtu22` | 3.00 | 3.75 | 6.00 | **4.00** | 0.50 | 0.25 | Thấp | Ma trận RACI 22×5 + tóm tắt kiểm soát phạm vi (`3.1h × K=1.2`, QA Skill 3/5). |
| `1.6` | [#6](https://github.com/iam-mia/project-qldacnttt/issues/6) | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | `iam-mia` | 3.00 | 3.75 | 6.00 | **4.00** | 0.50 | 0.25 | Thấp | Quy trình CR 5 bước + 3 cấp duyệt + biểu mẫu CR + `CR-01` (`K=1.0`, PM Skill 4/5). |
| `2.1` | [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) | Lập kế hoạch tiến độ 08 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | `iam-mia` | 5.00 | 7.25 | 14.00 | **8.00** | 1.50 | 2.25 | Trung bình | Gantt 22 gói (3h) + Risk Register 10 rủi ro (2.5h) + lịch họp định kỳ 8 tuần (1.75h, `K=1.0`). |
| `2.2` | [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | `tuankhanh594` | 6.00 | 9.00 | 18.00 | **10.00** | 2.00 | 4.00 | Trung bình | Đặc tả 5 luồng nghiệp vụ (~12 trang SRS = 6h) + thiết kế & test form khảo sát 12 câu (3h, `K=1.0`); `P` tăng nếu đổi luồng. |
| `2.3` | [#9](https://github.com/iam-mia/project-qldacnttt/issues/9) | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – SQLite/PostgreSQL) & API | `XuanMinh833` | 9.00 | 12.75 | 24.00 | **14.00** | **2.50** | 6.25 | **Cao** | Kiến trúc 3 lớp (2.5h) + ERD 5 bảng (3.5h) + đặc tả 10 API JSON (`0.55h/API = 5.5h`) × `K=1.1` (`TL K3=4/5`); `P` tăng `+11h` nếu đổi schema. |
| `2.4` | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | Đặc tả bộ luật phối đồ (Rule-based) & cơ chế chấm điểm cá nhân hoá | `XuanMinh833` | 7.00 | 10.75 | 22.00 | **12.00** | **2.50** | 6.25 | **Cao** | Định nghĩa hard/soft rules (5h) + công thức scoring chống lặp (3h) + chạy tay 15 ví dụ (1.75h) × `K=1.1`; `P` tăng nếu luật xung đột. |
| `2.5` | [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | `ahnhtu22` | 6.00 | 9.00 | 18.00 | **10.00** | 2.00 | 4.00 | Trung bình | Test Plan (2h) + 30 Test Cases (`15` gợi ý + `15` luồng web × `0.2h = 6h`) × `K=1.1` + review 0.2h. |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | Khởi tạo script CSDL; thu thập, làm sạch và gán nhãn dữ liệu tủ đồ mẫu (`>= 50` món đồ, `>= 02` hồ sơ) | `HuyHoang5906` | 10.00 | 14.50 | 28.00 | **16.00** | **3.00** | 9.00 | **Cao** | Script DB + seed (3.5h) + thu thập, cắt/chuẩn hóa ảnh & gán 5 nhãn cho 50+ món (`0.18h/món` theo Spike 10 mẫu = 9h) + rà chéo (2h); `P` tăng `+13.5h` nếu ảnh nhiễu. |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | Lập trình Backend API (Python FastAPI) & tích hợp module gợi ý trang phục | `HuyHoang5906` | 18.00 | 25.50 | 48.00 | **28.00** | **5.00** | 25.00 | **Rất cao** | 10 API endpoints (`1.6h/API` theo Spike = 16h) + Engine gợi ý Python (6h) + Unit test Swagger (3.5h) × `K=1.0`; `P` tăng `+22.5h` nếu lỗi upload/scoring. |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | Lập trình Frontend Web responsive (React/Next.js + Tailwind CSS) các luồng lõi | `HuyHoang5906` | 20.00 | 27.50 | 50.00 | **30.00** | **5.00** | 25.00 | **Rất cao** | 5 màn hình Next.js responsive (`4.2h/màn` = 21h) + form validate & ghép API (6.5h); `P` tăng `+22.5h` nếu lỗi responsive/CORS. |
| `3.4` | [#15](https://github.com/iam-mia/project-qldacnttt/issues/15) | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | `ahnhtu22` | 9.00 | 12.75 | 24.00 | **14.00** | **2.50** | 6.25 | **Cao** | Ghép FE–BE–DB (5h) + E2E test bản lõi (4.75h) + 2 buổi họp định kỳ & xử lý rủi ro (3h); `P` tăng nếu không khớp API contract. |
| `4.1` | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | `HuyHoang5906` | 10.00 | 14.50 | 28.00 | **16.00** | **3.00** | 9.00 | **Cao** | API + UI phản hồi & "Chọn mặc hôm nay" (6h) + trang lịch sử (4h) + tinh chỉnh trọng số chống lặp (4.5h); `P` tăng nếu gợi ý lặp. |
| `4.2` | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | `ahnhtu22` | 12.00 | 16.50 | 30.00 | **18.00** | **3.00** | 9.00 | **Cao** | Chạy 30+ Test Cases (`0.35h/case = 10.5h`) + đo hiệu năng `<= 3s` (2h) + viết Test Report & log bug (4h). |
| `4.3` | [#18](https://github.com/iam-mia/project-qldacnttt/issues/18) | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | `HuyHoang5906` | 9.00 | 12.75 | 24.00 | **14.00** | **2.50** | 6.25 | **Cao** | Sửa lỗi QA (5.75h) + 1 vòng kiểm thử hồi quy (3.5h) + viết lại README, `.env.example` & test máy sạch (3.5h). |
| `4.4` | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | `tuankhanh594` | 10.00 | 14.50 | 28.00 | **16.00** | **3.00** | 9.00 | **Cao** | Tuyển & hướng dẫn 10–12 người dùng (`1.0h/người = 11h`) + tổng hợp log thời gian & làm sạch bảng khảo sát (3.5h). |
| `5.1` | [#20](https://github.com/iam-mia/project-qldacnttt/issues/20) | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | `tuankhanh594` | 8.00 | 11.00 | 20.00 | **12.00** | 2.00 | 4.00 | Trung bình | Xử lý thống kê trước–sau `MT3/MT4/MT5` (5h) + vẽ biểu đồ (3h) + viết báo cáo thử nghiệm `SP4` (3h). |
| `5.2` | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | `iam-mia` | 15.00 | 20.50 | 35.00 | **22.00** | **3.33** | 11.11 | **Cao** | Báo cáo NCKH 40 trang (`0.3h/trang = 12h`) + 18 slide (4.5h) + kịch bản bảo vệ & 2 buổi tổng duyệt (4h). |
| `5.3` | [#22](https://github.com/iam-mia/project-qldacnttt/issues/22) | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | `iam-mia` | 8.00 | 11.00 | 20.00 | **12.00** | 2.00 | 4.00 | Trung bình | Rà soát 100% checklist Git/GitHub (5h) + kiểm tra chéo 5 thư mục hồ sơ (4h) + họp tổng kết & PR (2h). |

---

## 3. Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Quỹ Dự Phòng

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` | Tổng `M` | Tổng `P` | Tổng `E` (h) | Tỷ trọng | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :-: | :--- | ---: | ---: | ---: | ---: | ---: | :-: | ---: | ---: | :--- |
| `1.0` | Tuần 1 - Khởi tạo & xác định phạm vi | 6 | 19.00 | 25.75 | 46.00 | **28.00** | 10.00% | 3.75 | **1.94** | Độ bất định thấp, chủ yếu là tài liệu QLDA. |
| `2.0` | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | 5 | 33.00 | 48.75 | 96.00 | **54.00** | 19.29% | 22.75 | **4.77** | Tập trung rủi ro ở thiết kế ERD/API (`2.3`) và bộ luật (`2.4`). |
| `3.0` | Tuần 4–5 - Prototype Web lõi & CSDL mẫu | 4 | 57.00 | 80.25 | 150.00 | **88.00** | 31.43% | 65.25 | **8.08** | **Phương sai lớn nhất dự án** do lập trình FE/BE và làm sạch dữ liệu. |
| `4.0` | Tuần 6–7 - Hoàn thiện, kiểm thử & thực nghiệm | 4 | 41.00 | 58.25 | 110.00 | **64.00** | 22.86% | 33.25 | **5.77** | Rủi ro ở kiểm thử hồi quy (`4.2`, `4.3`) và lịch người dùng thử (`4.4`). |
| `5.0` | Tuần 8 - Tổng kết & nghiệm thu | 3 | 31.00 | 42.50 | 75.00 | **46.00** | 16.43% | 19.11 | **4.37** | Rủi ro ở hoàn thiện báo cáo NCKH 40 trang & tổng duyệt (`5.2`). |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **22** | **181.00** | **255.50** | **477.00** | **280.00** | **100%** | **144.11** | **12.00** | $\sigma_{\text{tổng}} = \sqrt{144.11} = 12.00\text{h}$. |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **42.00** | — | — | — | Chọn `15%` ($\approx 3.5\sigma_{\text{tổng}}$) phù hợp dự án Web + NCKH có yếu tố mới. |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **22** | — | — | — | **322.00** | — | — | — | Thấp hơn quỹ khả dụng 8 tuần `342.00h` (còn đệm `20.00h`). |

---

## 4. Phân Tích Khoảng Tin Cậy, Đường Găng Và Tỷ Trọng ISBSG

### 4.1. Khoảng tin cậy thống kê toàn dự án ($E_{\text{tổng}} = 280.00\text{h}$, $\sigma_{\text{tổng}} = 12.00\text{h}$)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 342.00h`) | Kết luận khả thi |
| :---: | :--- | :---: | :---: | :--- |
| `68.26%` | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | `[268.00, 292.00]` | Cận trên `292.00h` < `342.00h` (dư `50.00h`) | **Đạt (An toàn cao)** |
| `95.45%` | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | `[256.00, 304.00]` | Cận trên `304.00h` < `342.00h` (dư `38.00h`) | **Đạt (An toàn cao)** |
| `99.73%` | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | `[244.00, 316.00]` | Cận trên `316.00h` < `342.00h` (dư `26.00h`) | **Đạt (Rất khả thi)** |

### 4.2. Đường găng (Critical Path) và chỉ số $Z$-score
- **Đường găng (15 gói):** `#1 (1.1) → #2 (1.2) → #3 (1.3) → #8 (2.2) → #9 (2.3) → #12 (3.1) → #13 (3.2) → #15 (3.4) → #16 (4.1) → #17 (4.2) → #18 (4.3) → #19 (4.4) → #20 (5.1) → #21 (5.2) → #22 (5.3)`.
- **Tổng nỗ lực đường găng:** $E_{CP} = 207.00\text{h}$; **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{105.11} = 10.25\text{h}$.
- **Xác suất hoàn thành đúng hạn khi áp dụng dự phòng 15% ($T_{CP} = 207.00 \times 1.15 = 238.05\text{h}$):**
  $$Z = \frac{238.05 - 207.00}{10.25} = \mathbf{3.03} \implies P(X \le 238.05) \approx \mathbf{99.88\%}$$

### 4.3. Đối chiếu tỷ trọng ISBSG Benchmark
- **Phân tích & Thiết kế (`1.2–1.6`, `2.2–2.4`):** `60.00h / 280.00h = 21.43%` (khung ISBSG: `15%–25%`).
- **Xây dựng & Lập trình (`3.1–3.3`, `4.1`):** `90.00h / 280.00h = 32.14%` (khung ISBSG: `30%–50%`).
- **Kiểm thử, Tích hợp, Bug Fixing & Thực nghiệm (`2.5`, `3.4`, `4.2–4.4`):** `72.00h / 280.00h = 25.71%` (khung ISBSG: `20%–30%`).
- **QLDA, Họp định kỳ, Báo cáo NCKH & Slide (`1.1`, `2.1`, `5.1–5.3`):** `58.00h / 280.00h = 20.71%` (khung ISBSG `10%–15%` + phần nghiên cứu/báo cáo NCKH 40 trang).

---

## 5. Danh Sách Gói Rủi Ro Cao ($\sigma \ge 2.50\text{h}$) Và Biện Pháp Giảm Thiểu

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :-: | :-: | ---: | ---: | :--- | :--- |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | 30.00 | **5.00** | Lập trình ~10 APIs FastAPI + upload ảnh + Engine gợi ý dễ phát sinh lỗi logic/hiệu năng. | Chia đôi tải: Tech Lead code Engine gợi ý (`14h`), Dev code API CRUD (`14h`); chốt hợp đồng API ở `2.3`. |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | 30.00 | **5.00** | 5 màn hình Next.js responsive nhiều trạng thái lọc/upload ảnh dễ mất thời gian chỉnh CSS/state. | Tech Lead hỗ trợ `8h` dựng layout/component dùng chung; tái sử dụng Tailwind components. |
| `5.2` | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | 20.00 | **3.33** | Báo cáo NCKH 40 trang + 18 slide + tổng duyệt bảo vệ dồn vào tuần cuối. | Dựng khung báo cáo từ Tuần 6–7 (`PM` + `BA` phối hợp `14h + 8h`). |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | 18.00 | **3.00** | Thu thập, cắt ảnh và gán 5 nhãn cho `>= 50` món đồ dễ sai lệch thuộc tính. | Phân công BA (`10h`) thu thập/gán nhãn, Tech Lead (`4h`) viết script seed, Dev (`2h`) chuẩn hóa ảnh. |
| `4.1` | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | 18.00 | **3.00** | Tinh chỉnh trọng số cá nhân hóa tránh lặp đồ ảnh hưởng trực tiếp chất lượng gợi ý. | Pair Work Dev (`12h`) + Tech Lead (`4h`), kiểm chứng ngay với bộ 15 test cases ở `2.5`. |
| `4.2` | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | 18.00 | **3.00** | Thực thi >= 30 test cases và đo hiệu năng `<= 3s` có thể phát hiện nhiều lỗi tích hợp. | Chuẩn bị script test tự động từ Tuần 5 để chạy nhanh ở Tuần 6. |
| `4.4` | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | 18.00 | **3.00** | Phụ thuộc lịch rảnh của `>= 10` người dùng thử nghiệm trong Tuần 6–7. | Chốt danh sách người tham gia từ Tuần 3; ghép cặp BA (`12h`) + QA (`4h`). |
| `2.3`, `2.4`, `3.4`, `4.3` | `#9`, `#10`, `#15`, `#18` | 15.00 | **2.50** | Rủi ro thiết kế schema/luật phối đồ, lỗi CORS khi ghép FE–BE và bug hồi quy. | Tổ chức họp rà soát rủi ro định kỳ ở `3.4`, tách rõ môi trường `.env` và kiểm thử hồi quy ở `4.3`. |

---

## 6. Ước Lượng Tài Nguyên Phi Nhân Sự Và Dự Toán Chi Phí (Quy Đổi Giả Định)

*(Ngân sách tiền mặt thực chi của nhóm vẫn là **0 VNĐ** theo ràng buộc `C4`.)*

| Hạng mục chi phí | Số giờ công (sau cân bằng) | Đơn giá quy đổi (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) | Thực chi tiền mặt |
| :--- | :---: | :---: | :---: | :---: |
| Nhân công PM – Phùng Minh Anh | 56.00 | 80.000 | 4.480.000 | 0 VNĐ |
| Nhân công BA – Vũ Tuấn Khanh | 53.00 | 70.000 | 3.710.000 | 0 VNĐ |
| Nhân công Tech Lead – Đặng Xuân Minh | 61.00 | 90.000 | 5.490.000 | 0 VNĐ |
| Nhân công Dev – Vũ Huy Hoàng | 60.00 | 80.000 | 4.800.000 | 0 VNĐ |
| Nhân công QA – Trần Thị Anh Thư | 50.00 | 70.000 | 3.500.000 | 0 VNĐ |
| Chi phí hạ tầng, phần mềm, API, dữ liệu | — | 0 | 0 | 0 VNĐ |
| **Tổng chi phí cơ sở (Baseline Cost)** | **280.00** | — | **21.980.000** | **0 VNĐ** |
| **Dự phòng rủi ro (Contingency Reserve – 15%)** | **42.00** | — | **3.297.000** | **0 VNĐ** |
| **Tổng dự toán dự án (Total Budget)** | **322.00** | — | **25.277.000** | **0 VNĐ** |
