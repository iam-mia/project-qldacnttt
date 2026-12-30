# 01. Tổng Hợp Dự Án, Project Charter Và Khóa 3 Baseline (Task 01–04)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`) · **Nhiệm vụ:** Đồ án Cuối kỳ (60% điểm học phần)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Phùng Minh Anh (`iam-mia` – PM) · **Ngày lập:** 30/12/2026 · **Issue liên kết:** `Closes #24`  
> **Kho lưu trữ:** `https://github.com/iam-mia/project-qldacnttt` (nhánh `nhom07-66httt1`) · **GitHub Project:** [Project #8](https://github.com/users/iam-mia/projects/8)

---

## 1. Project Charter Rút Gọn (01 Trang)

| Hạng mục | Nội dung chốt |
| :--- | :--- |
| **Tên dự án** | **SmartOutfit** — Hệ thống gợi ý trang phục cá nhân hoá trên Mobile App nhằm tối ưu thời gian lựa chọn trang phục của người dùng |
| **Bài toán thực tiễn** | Người dùng mất nhiều thời gian phối đồ mỗi sáng do không quản lý tập trung tủ đồ cá nhân và thiếu gợi ý phù hợp thời tiết/dịp mặc. SmartOutfit giải quyết bằng cách kết hợp **Hybrid AI/ML (MobileNetV3 + LightGBM trên Cloud)** với **tập Hard Rules thời tiết/dịp**. |
| **3 Mục tiêu SMART** | 1. **Sản phẩm (`MT1`–`MT2`):** Xây dựng hoàn chỉnh **Mobile App React Native/Expo** + Backend **Python FastAPI** + **PostgreSQL 15** (Supabase) + **Supabase Storage/Cloudinary** lưu ảnh, gợi ý trang phục `<= 3 giây/lượt` cho **>= 50 món tủ đồ mẫu**.<br>2. **Chất lượng & Thực nghiệm (`MT3`–`MT4`):** Fine-tune trên `3.000–5.000` ảnh sạch (Kaggle MIT/CC0) và triển khai thử nghiệm trên **>= 10 người dùng thật** để đo lường mức giảm thời gian chọn đồ.<br>3. **Tiến độ & Hồ sơ QLDA (`MT5`):** Hoàn thành **100% 22 gói WBS Cấp 3** trong **10 tuần** (`2026-12-05` → `2027-02-11`, `69 ngày lịch`), duy trì chi phí thực chi mặc định **`0 VNĐ`** (Free Tier) và đủ bộ hồ sơ Task 01–04 + Đồ án Cuối kỳ. |
| **Ràng buộc chính** | - **Thời gian:** 10 tuần (`70 ngày lịch`, hạn chót `2027-02-12`).<br>- **Ngân sách:** Thực chi mặc định `0 VNĐ` (dự phòng nâng cấp Cloud/VPS `400.000 VNĐ`); ngân sách quy đổi `BAC = 70.312.000 VNĐ` (chi tiết ở Tệp `02_`).<br>- **Phần cứng:** Laptop Tech Lead `4 GB RAM` nên huấn luyện AI/ML thực hiện **100% trên Cloud GPU** (Google Colab T4 / Kaggle GPU).<br>- **Ngoài phạm vi (`Out-of-Scope`):** Không làm AR/VR 3D Try-On, không phát hành App Store/Play Store thương mại, không huấn luyện LLM/model lớn từ đầu, không tích hợp TMĐT hay mạng xã hội. |

### 1.1. Danh sách thành viên và vai trò

| STT | Họ và tên | GitHub | Vai trò | Trọng trách chính |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Phùng Minh Anh | `iam-mia` | **PM** | Điều phối dự án, quản trị phạm vi/CR, đồng bộ GitHub Projects, chốt báo cáo & slide bảo vệ |
| 2 | Vũ Tuấn Khanh | `tuankhanh594` | **BA** | Phân tích nghiệp vụ, khảo sát, xử lý dữ liệu Kaggle/nhãn, HSMT rút gọn & chấm thầu |
| 3 | Đặng Xuân Minh | `XuanMinh833` | **Tech Lead** | Kiến trúc hệ thống, PostgreSQL 15, huấn luyện AI/ML Cloud, CPM/PERT, dự toán BAC/EVM & Risk |
| 4 | Vũ Huy Hoàng | `HuyHoang5906` | **Dev** | Mobile App React Native/Expo, tích hợp API, Gantt/tối ưu tiến độ, `Plan vs Actual` & checklist |
| 5 | Trần Thị Anh Thư | `ahnhtu22` | **QA** | Kế hoạch & kịch bản kiểm thử, RACI, ISO/IEC 25010, DoD, truyền thông & rà soát chéo |

---

## 2. Khóa 3 Baseline Kế Thừa Từ Task 01–04

| Đường cơ sở | Tài liệu gốc tham chiếu | Số liệu đã khóa |
| :--- | :--- | :--- |
| **1. Scope Baseline** *(Phạm vi)* | [`02_tuyen_bo_pham_vi.md`](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md), [`03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md) | - **22 gói WBS Cấp 3** (*In-Scope*, `1.1`–`5.3`) khớp 1-1 với Issues `#1`–`#22`.<br>- **8 hạng mục Out-of-Scope** được tách bạch rõ (mô phỏng kiểm soát tại `[CR-01]` — Issue `#23`, đã đóng).<br>- Thay đổi phạm vi/công nghệ chính thức gần nhất: **`CR-03`** (Mobile React Native/Expo + PostgreSQL 15 + Cloud AI/ML). |
| **2. Resource Baseline** *(Nguồn lực)* | [`01_co_cau_va_nang_luc_nguon_luc.md`](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), [`02_bang_uoc_luong_pert_wbs.md`](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), [`03_danh_gia_va_can_bang_nguon_luc.md`](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) | - Tổng nỗ lực PERT: **`E = 338.00 giờ công`** (`σ_tổng = 15.53h`, dự phòng Task 03 `15% = 50.70h`).<br>- Quỹ giờ khả dụng 10 tuần (`Focus Factor = 0.75`): **`427.50h`** (`42.75h/tuần`).<br>- **Utilization sau cân bằng tải:** **`72.22% – 84.44%`** (5/5 TV đạt *Optimal*, chênh lệch Max–Min `12.22%`).<br>- Đã điền đủ **5/5 cấu hình thiết bị cá nhân** (Mục 4.1) & phân công Backup đạt `Skill >= 3/5`. |
| **3. Schedule Baseline** *(Tiến độ)* | [`01_quan_he_phu_thuoc_va_thoi_luong.md`](../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md), [`02_mang_cong_viec_va_duong_gang_cpm.md`](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md), [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) | - Thời gian thực hiện: **`2026-12-05` → `2027-02-11`** (**`D_CP = 69 ngày lịch`**, sớm hơn hạn `2027-02-12` đúng 1 ngày).<br>- **31 quan hệ PDM** (`FS`, `SS`, `FF`, `Lead/Lag`), mạng DAG hợp lệ.<br>- **15 gói Đường găng** (`TF = 0`, gắn nhãn `critical-path` `#B60205` trên GitHub): `1.1 → 1.2 → 1.3 → 2.2 → 2.4 → 3.2 → 3.3 → 3.4 → 4.1 → 4.2 → 4.3 → 4.4 → 5.1 → 5.2 → 5.3`.<br>- **2 gói cận găng:** `2.3` (`TF=1, FF=0`), `3.1` (`TF=1, FF=1`).<br>- **PERT–CPM:** `σ_CP ≈ 5.28 ngày`, **`Z = +0.19`**, **`P(X ≤ 70) = 57.52%`**. |

*(Ghi chú về ngân sách `BAC`: Tệp [`02_chi_phi_evm_va_rui_ro.md`](02_chi_phi_evm_va_rui_ro.md) chuẩn hoá theo khung **Đồ án Cuối kỳ CSE392** với đơn giá Junior/Fresher `150k–250k VNĐ/h` + dự phòng **`10%`** → **`BAC = 70.312.000 VNĐ`**.)*

---

## 3. Nhật Ký Sửa Lỗi Và Đồng Bộ Task 01–04

| Giai đoạn | Nội dung lỗi / thiếu sót được phát hiện & phản biện | Biện pháp khắc phục đã thực hiện | Commit SHA |
| :-: | :--- | :--- | :---: |
| **Task 01** | Bối cảnh & mục tiêu còn theo phạm vi cũ trước `CR-03` (Web prototype 5 tuần) | Đồng bộ `01_tong_quan_va_muc_tieu.md` sang khung 10 tuần, tham chiếu `CR-03` và hướng gợi ý Hybrid AI/ML | `ab3fc14` |
| **Task 02** | Đặc tả nghiệp vụ chưa phản ánh Mobile App React Native/Expo & PostgreSQL 15 | Cập nhật `03_dac_ta_yeu_cau_nghiep_vu.md` sang Mobile App, bổ sung bước AI gợi ý nhãn và điểm mở `O9–O12` | `63ae5a1` |
| **Task 03** | Bổ sung `CR-03`, đánh giá lại Skill Gap/SPOF và thiếu cấu hình thiết bị cá nhân 5/5 TV | Tái tính `338.00h / 10 tuần`, cập nhật phân tích SPOF & ràng buộc laptop TL (`4 GB RAM`), điền đủ **5/5 cấu hình thiết bị** | `6af4140`, `508ce6d`, `d287133`, `e170721`, `e357ef4` |
| **Task 04** | Lịch sơ bộ `66 ngày` chồng chéo nhân lực `3.2`/`3.3`; cần đồng bộ Project #8 & ảnh Roadmap | Điều phối `3.2 → 3.3 = SS+6d` chốt Baseline `69 ngày`, đồng bộ 22 Issues, 5 Milestones, 15 nhãn `critical-path` & ảnh `roadmap_baseline.png` | `40a71b0`, `b112920`, `981fb71`, `6dbbb17`, `79295ed`, `e357ef4` |

---

## 4. Danh Sách Issues Cuối Kỳ (`M_FINAL`) Trên GitHub Project #8

- **Milestone mới:** `M_FINAL - Đồ án Cuối kỳ CSE392` (`#6`, Due Date `2027-02-11`)
- **3 nhãn mới đã tạo:** `final-project` (`#1D76DB`), `risk:high` (`#B60205`), `quality-gate` (`#0E8A16`)

| Issue # | Tiêu đề | Assignee | Start → Target | Nhãn chính |
| :-: | :--- | :---: | :---: | :--- |
| [#24](https://github.com/iam-mia/project-qldacnttt/issues/24) | `[FINAL-01]` Project Charter, khóa 3 Baseline Task 01-04 & nhật ký sửa lỗi | `@iam-mia` | `2026-12-28` → `2027-01-05` | `final-project`, `type:docs` |
| [#25](https://github.com/iam-mia/project-qldacnttt/issues/25) | `[FINAL-02]` Dự toán BAC (dự phòng 10%), phân bổ PV, 6 chỉ số EVM & Risk Register | `@XuanMinh833` | `2026-12-30` → `2027-01-12` | `final-project`, `type:docs` |
| [#26](https://github.com/iam-mia/project-qldacnttt/issues/26) | `[FINAL-03]` Kế hoạch QA/QC (ISO/IEC 25010, DoD), Truyền thông (K=10) & 2 biên bản họp | `@ahnhtu22` | `2027-01-02` → `2027-01-18` | `final-project`, `quality-gate`, `type:test` |
| [#27](https://github.com/iam-mia/project-qldacnttt/issues/27) | `[FINAL-04]` Hồ sơ mời thầu (HSMT) rút gọn & thực hành chấm thầu 3 nhà thầu | `@tuankhanh594` | `2027-01-05` → `2027-01-24` | `final-project`, `type:docs` |
| [#28](https://github.com/iam-mia/project-qldacnttt/issues/28) | `[FINAL-05]` Đánh giá đóng dự án (Plan vs Actual), Lessons Learned & Checklist F01-F12 | `@HuyHoang5906` | `2027-01-20` → `2027-02-04` | `final-project`, `quality-gate`, `type:docs` |
| [#29](https://github.com/iam-mia/project-qldacnttt/issues/29) | `[FINAL-06]` Xuất `slide_bao_ve_cuoi_ky.pdf`, chụp board/roadmap & chốt nộp | `@iam-mia` | `2027-02-01` → `2027-02-11` | `final-project`, `quality-gate`, `type:docs` |
| [#30](https://github.com/iam-mia/project-qldacnttt/issues/30) | `[RISK-01]` Xung đột thư viện Mobile React Native/Expo & lỗi `image_url` (`3.3`) | `@HuyHoang5906` | `2026-12-28` → `2027-01-09` | `risk:high`, `final-project` |
| [#31](https://github.com/iam-mia/project-qldacnttt/issues/31) | `[RISK-02]` Gián đoạn phiên / hết quota Google Colab GPU & laptop TL 4GB RAM (`3.2`) | `@XuanMinh833` | `2026-12-28` → `2027-01-02` | `risk:high`, `final-project` |
| [#32](https://github.com/iam-mia/project-qldacnttt/issues/32) | `[RISK-03]` Trùng lịch thi cuối kỳ (Tuần 4-6) & nghỉ Tết Nguyên Đán (Tuần 9-10) | `@iam-mia` | `2026-12-28` → `2027-02-11` | `risk:high`, `final-project` |
