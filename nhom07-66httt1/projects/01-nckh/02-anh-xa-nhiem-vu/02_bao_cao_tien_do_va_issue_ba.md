# 02. Báo Cáo Tiến Độ Và Xác Nhận Phân Công Issue BA

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 02 – Ánh xạ nhiệm vụ & Quản lý trên GitHub Projects  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người lập & xác nhận:** Vũ Tuấn Khanh (BA – STT 2, GitHub `tuankhanh594`) · **Ngày lập:** 10/12/2026 · **Cập nhật:** 19/12/2026 (Mục 7)  
> **Tham chiếu:** `01_anh_xa_nhiem_vu_va_github_projects.md` ([GitHub Project #8](https://github.com/users/iam-mia/projects/8)), `03_wbs_phan_ra_cong_viec.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `06_danh_gia_du_lieu_khao_sat.md`.

> **Lưu ý:** Mục 1–6 là số liệu tại mốc **10/12/2026** (đường cơ sở 05 tuần / `150.00h`), giữ lại để truy vết. Từ ngày 16/12/2026 áp dụng **CR-02** (08 tuần / `280.00h`): khi số liệu khác nhau, **lấy theo Mục 7**.

---

## 1. Tổng Quan Tiến Độ Tại Ngày 10/12/2026

Mốc đánh giá nằm trong **Tuần 1** (`2026-12-05` → `2026-12-11`) của đường cơ sở 05 tuần (**CR-01**). Trạng thái lấy theo Project #8 như ghi tại Mục 4 của `01_anh_xa_nhiem_vu_va_github_projects.md`, đối chiếu với lịch sử commit trên nhánh `nhom07-66httt1`.

| Trạng thái | Số Issue | Danh sách | Giờ công `E` | Tỷ lệ theo số Issue | Tỷ lệ theo giờ công |
| :--- | :-: | :--- | :-: | :-: | :-: |
| **Done** | 6 / 22 | `#1`–`#6` | 23.00h | 27.27% | 15.33% |
| **In Progress** | 1 / 22 | `#7` | 6.00h | 4.55% | 4.00% |
| **Todo** | 15 / 22 | `#8`–`#22` | 121.00h | 68.18% | 80.67% |
| **Tổng** | **22** | `#1`–`#22` | **150.00h** | **100%** | **100%** |

**Đánh giá nhanh:**
- Khối lượng kế hoạch của Tuần 1 (`#1`–`#6`, `23.00h`) đã hoàn thành **100%** trước hạn `2026-12-11`.
- Issue `#7` thuộc Milestone Tuần 2 (bắt đầu `2026-12-12`) nhưng đã được triển khai sớm từ Tuần 1, nên tiến độ hiện **nhanh hơn kế hoạch**.
- Chưa có Issue nào trễ hạn. Chưa phát sinh yêu cầu thay đổi phạm vi mới ngoài **CR-01**.

---

## 2. Tiến Độ Task 01 – Phạm Vi Dự Án (6/6 Issues Done)

| Issue | Mã WBS | Đầu ra | Người thực hiện | Commit minh chứng | Estimate | Trạng thái |
| :-: | :-: | :--- | :--- | :--- | :-: | :-: |
| `#1` | `1.1` | `danhsachnhom.md`, nhánh và thư mục nhóm | `iam-mia` | `623a950`, `00c365b` | 3.00h | **Done** |
| `#2` | `1.2` | `01_tong_quan_va_muc_tieu.md` | `tuankhanh594` | `3205bc4`, `efd4b2a` | 4.00h | **Done** |
| `#3` | `1.3` | `02_tuyen_bo_pham_vi.md` | `HuyHoang5906` | `29065fa` | 5.00h | **Done** |
| `#4` | `1.4` | `03_wbs_phan_ra_cong_viec.md` | `XuanMinh833` | `6286548` | 4.00h | **Done** |
| `#5` | `1.5` | `04_raci_va_kiem_soat_pham_vi.md` | `ahnhtu22` | `3151ff5` | 4.00h | **Done** |
| `#6` | `1.6` | `05_kiem_soat_thay_doi_pham_vi.md` | `iam-mia` | `00c365b` | 3.00h | **Done** |
| | | **Tổng Task 01** | **5/5 thành viên có commit** | | **23.00h** | **6/6 Done** |

Kết luận: Task 01 hoàn tất, cả 5 thành viên đều có commit `[task01]` bằng tài khoản cá nhân trên đúng nhánh `nhom07-66httt1`.

---

## 3. Tiến Độ Task 02 Và Task 03 (Issue `#7` – In Progress)

Toàn bộ commit của Task 02 và Task 03 đều gắn `Refs #7` (gói `2.1` – kế hoạch tiến độ, nhân lực và rủi ro), vì đây là Issue bao trùm phần lập kế hoạch.

### 3.1. Task 02 – Ánh xạ nhiệm vụ & GitHub Projects

| Tệp trong `02-anh-xa-nhiem-vu/` | Người thực hiện | Commit | Trạng thái |
| :--- | :--- | :--- | :-: |
| `01_anh_xa_nhiem_vu_va_github_projects.md` | `iam-mia` (PM) | `4044e50` | Đã nộp |
| `02_bao_cao_tien_do_va_issue_ba.md` (tệp này) | `tuankhanh594` (BA) | `45a50a6` | Đã nộp |
| `03_xac_nhan_issue_dev.md` | `HuyHoang5906` (Dev) | `5ca1c47` | Đã nộp |
| `04_xac_nhan_issue_tech_lead.md` | `XuanMinh833` (TL) | `1483107` | Đã nộp |
| `05_xac_nhan_issue_qa.md` | `ahnhtu22` (QA) | `591abec` | Đã nộp |

### 3.2. Task 03 – Ước lượng & Đánh giá nguồn lực

| Tệp trong `03-uoc-luong-nguon-luc/` | Người thực hiện | Commit | Trạng thái |
| :--- | :--- | :--- | :-: |
| `01_co_cau_va_nang_luc_nguon_luc.md` | `iam-mia` (PM) | `a65f410` | Đã nộp |
| `02_bang_uoc_luong_pert_wbs.md` | `ahnhtu22` (QA), `XuanMinh833` (TL) rà soát | `071c557`, `2c65975` | Đã nộp |
| `03_danh_gia_va_can_bang_nguon_luc.md` | `ahnhtu22` (QA), `XuanMinh833` (TL) làm phẳng tải | `071c557`, `2c65975` | Đã nộp |
| `04_checklist_kiem_tra_uoc_luong.md` | `ahnhtu22` (QA), cập nhật bởi `XuanMinh833` (TL), `iam-mia` (PM – C13) | `071c557`, `2c65975`, `4044e50` | Đã nộp |
| `05_du_toan_chi_phi_va_ha_tang.md` | `tuankhanh594` (BA), `HuyHoang5906` (Dev) | `9754a2d`, `105077d`, `6872765` | Đã nộp |
| `06_danh_gia_du_lieu_khao_sat.md` | `tuankhanh594` (BA) | `ab78385` | Đã nộp |

### 3.3. Điều kiện đóng Issue `#7`

Issue `#7` chuyển sang **Done** khi đủ cả 4 điều kiện:
1. Đủ tệp Task 02 (`01`–`05`) và Task 03 (`01`–`06`) như hai bảng trên.
2. `Estimate (h)` và `Assignees` của 22 Issue trên Project #8 khớp Mục 4.3 của `03_danh_gia_va_can_bang_nguon_luc.md`.
3. Kế hoạch tiến độ (Gantt) và Sổ đăng ký rủi ro được đưa vào `docs/02_ke_hoach/` và `docs/03_giam_sat_rui_ro/`. Hai thư mục này hiện mới có `.gitkeep`, đây là phần còn thiếu chính của gói `2.1`.
4. PM xác nhận và commit cuối kèm `Closes #7`.

---

## 4. Xác Nhận Phân Công Issue BA (`tuankhanh594`)

Tôi xác nhận đã tiếp nhận đầy đủ các Issue được phân công cho vai trò **BA** trên **GitHub Project #8**, với tổng giờ công sau cân bằng tải **26.00 giờ** (`63.03%` quỹ khả dụng `41.25` giờ):
- **Đã hoàn thành:** `#2` (`1.2`, `4.00h`).
- **Phụ trách chính, triển khai Tuần 2–5:** `#8`, `#19`, `#20` (`16.00h`).
- **Hỗ trợ:** `#12` (`2.00h`), `#21` (`4.00h`).

### 4.1. Ba Issue BA phụ trách chính

| GitHub Issue | Mã WBS | Milestone | Thời gian (`Start` → `Target`) | Vai trò BA | Giờ BA / Tổng Issue | Phối hợp | Sản phẩm |
| :-: | :-: | :-: | :-: | :--- | :-: | :--- | :-: |
| **`#8`** | `2.2` | Tuần 2 | `2026-12-12` → `2026-12-18` | Phụ trách chính (**A/R**) | **6.00h** / 6.00h | QA soát bảng hỏi, PM duyệt | `SP4, SP5` |
| **`#19`** | `4.4` | Tuần 4 | `2026-12-26` → `2027-01-01` | Phụ trách chính (**A/R**) | **5.00h** / 8.00h | QA (`3.00h`), Dev hỗ trợ môi trường | `SP4` |
| **`#20`** | `5.1` | Tuần 5 | `2027-01-02` → `2027-01-08` | Phụ trách chính (**A/R**) | **5.00h** / 8.00h | QA (`3.00h`) kiểm tra số liệu | `SP4` |

### 4.2. Đầu vào, đầu ra và tiêu chí hoàn thành

| Issue | Đầu vào cần có | Đầu ra bàn giao | Tiêu chí hoàn thành (*Definition of Done*) |
| :-: | :--- | :--- | :--- |
| **`#8`** | `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, ERD/API dự kiến (`#9`) | Đặc tả nghiệp vụ rút gọn cho 05 luồng chính; bộ `>= 5` thuộc tính món đồ; bảng hỏi baseline 12 câu và phiếu đồng ý trên Google Forms | 05 luồng có mô tả, điều kiện vào/ra; form đã chạy thử với 2 người ngoài nhóm; QA và PM duyệt |
| **`#19`** | Prototype qua kiểm thử tích hợp (`#15`), luồng phản hồi (`#16`), log theo Mục 4.4 của `06_danh_gia_du_lieu_khao_sat.md` | Dữ liệu thô ẩn danh: thời gian chọn đồ trước–sau, lượt Thích/Không thích, lịch sử gợi ý | `>= 10` người dùng hoàn thành đủ 3 buổi; `>= 50` lượt đánh giá; dữ liệu xuất CSV, không có thông tin định danh |
| **`#20`** | Dữ liệu từ `#19`, Test Report (`#17`) | Báo cáo thử nghiệm `SP4`: kết quả `MT3`, `MT4`, `MT5`, biểu đồ, phần hạn chế | Có số liệu và công thức cho cả 3 chỉ số; QA đối chiếu số liệu; đưa được vào `baocao_doan.pdf` (`#21`) |

### 4.3. Kiểm tra phân bổ giờ BA theo tuần

| Tuần | Quỹ BA | Issue trong tuần | Giờ BA | Đánh giá |
| :-: | :-: | :--- | :-: | :-: |
| Tuần 1 | 8.25h | `#2` | 4.00h | Trong quỹ |
| Tuần 2 | 8.25h | `#8` (`6.00h`) | 6.00h | Trong quỹ |
| Tuần 3 | 8.25h | `#12` (`2.00h`) | 2.00h | Trong quỹ |
| Tuần 4 | 8.25h | `#19` (`5.00h`), `#21` làm sớm (`1.00h`) | 6.00h | Trong quỹ |
| Tuần 5 | 8.25h | `#20` (`5.00h`), `#21` (`3.00h`) | 8.00h | Cận quỹ (`97%`) |
| **Tổng** | **41.25h** | | **26.00h** | **63.03%** |

Phân bổ trùng với bảng Mục 4.2 của `03_danh_gia_va_can_bang_nguon_luc.md`. Tuần 5 gần chạm quỹ, nên phần xử lý số liệu của `#20` cần bắt đầu ngay khi `#19` có dữ liệu, không chờ hết Tuần 4.

---

## 5. Rủi Ro Tiến Độ Liên Quan Đến Issue BA

| Rủi ro | Issue bị ảnh hưởng | Đề xuất xử lý |
| :--- | :-: | :--- |
| `#19` phụ thuộc `#17` và `#18` cùng nằm trong Tuần 4, Prototype có thể chưa ổn định đúng lúc thực nghiệm | `#19`, `#20` | Pilot 2 người ngay sau `#15`; dùng bản ổn định gần nhất (tag Git) cho thực nghiệm. |
| Tuần 4 trùng nghỉ Tết Dương lịch (`2027-01-01`), khó gom đủ `>= 10` người | `#19` | Tuyển 14 người + 3 dự bị từ Tuần 3; hoàn thành phiên đo trước `2026-12-31`. |
| Bảng hỏi baseline phát muộn làm thiếu số liệu "trước" cho `MT3` | `#8`, `#20` | Chốt form trong Tuần 2, đo baseline trong Tuần 3, trước khi người dùng tiếp xúc hệ thống. |
| Prototype chưa ghi đủ log cho `MT3`–`MT5` | `#19`, `#20` | Chốt danh sách trường log với TL và Dev trước `2026-12-19`. |

Chi tiết rủi ro và phương án dự phòng (DR-01 → DR-08) nằm tại `03-uoc-luong-nguon-luc/06_danh_gia_du_lieu_khao_sat.md`, Mục 5.

---

## 6. Cam Kết Cập Nhật Trên GitHub Projects & Git

1. Khi bắt đầu `#8`, `#19`, `#20`, chuyển thẻ từ **Todo** sang **In Progress** trên Project #8 và ghi `Refs #<Issue>` trong mọi commit liên quan.
2. Chỉ commit trong thư mục `nhom07-66httt1/`, trên nhánh `nhom07-66httt1`, bằng tài khoản `tuankhanh594`; `git pull origin nhom07-66httt1` trước khi làm và `git pull --rebase` nếu push bị từ chối.
3. Không đưa dữ liệu thô có thông tin cá nhân của người dùng thử lên repo; chỉ commit dữ liệu tổng hợp đã ẩn danh.
4. Khi đạt tiêu chí hoàn thành ở Mục 4.2, commit kèm `Closes #<Issue>` và chuyển thẻ sang **Done** sau khi QA hoặc PM kiểm tra chéo.

---

## 7. Cập Nhật Sau CR-02 (Ngày 19/12/2026)

**CR-02** (duyệt ngày 16/12/2026, xem `05_kiem_soat_thay_doi_pham_vi.md`) tăng tổng nỗ lực từ `150.00h` lên `280.00h` và dãn tiến độ từ 05 tuần lên 08 tuần. Số liệu dưới đây lấy từ `02_bang_anh_xa_wbs_issues.md` và `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2).

### 7.1. Phân công BA sau điều chỉnh

| Issue | Mã WBS | Milestone | Thời gian (`Start` → `Target`) | Giờ BA cũ | Giờ BA mới / Tổng Issue | Phối hợp |
| :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `#2` | `1.2` | Tuần 1 | `2026-12-05` → `2026-12-11` | 4.00h | **5.00h** / 5.00h | – |
| `#8` | `2.2` | Tuần 2–3 | `2026-12-12` → `2026-12-25` | 6.00h | **10.00h** / 10.00h | QA soát, PM duyệt |
| `#12` | `3.1` | Tuần 4–5 | `2026-12-26` → `2027-01-08` | 2.00h | **10.00h** / 16.00h | TL (`4.00h`), Dev (`2.00h`) |
| `#19` | `4.4` | Tuần 6–7 | `2027-01-09` → `2027-01-22` | 5.00h | **12.00h** / 16.00h | QA (`4.00h`) |
| `#20` | `5.1` | Tuần 8 | `2027-01-23` → `2027-01-29` | 5.00h | **8.00h** / 12.00h | QA (`4.00h`) |
| `#21` | `5.2` | Tuần 8 | `2027-01-23` → `2027-01-29` | 4.00h | **8.00h** / 22.00h | PM (`14.00h`) |
| | | | **Tổng** | **26.00h** | **53.00h** | **`80.30%`** quỹ `66.00h` |

Thay đổi lớn nhất là `#12`: BA chuyển từ hỗ trợ (`2.00h`) sang thu thập, làm sạch và gán nhãn `>= 50` món đồ (`10.00h`). Ma trận RACI tại `04_raci_va_kiem_soat_pham_vi.md` vẫn ghi BA là **C** ở gói `3.1`, đề nghị QA cập nhật thành **R**.

### 7.2. Giờ BA theo tuần

| | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | Tổng |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Giờ BA** | 5.00 | 5.00 | 5.00 | 6.00 | 6.00 | 8.00 | 8.00 | 10.00 | **53.00h** |
| **Quỹ tuần** | 8.25 | 8.25 | 8.25 | 8.25 | 8.25 | 8.25 | 8.25 | 8.25 | **66.00h** |

Tuần 8 vượt quỹ `1.75h`. Tuần 6–7 chỉ còn trống `0.25h` mỗi tuần, nên BA đề xuất làm sớm `1.75h` của `#21` (dựng khung báo cáo) ở **Tuần 5**. Khi đó Tuần 5 là `7.75h` và Tuần 8 là `8.25h`, đều trong quỹ.

### 7.3. Tình trạng Issue `#8` tại ngày 19/12/2026

| Đầu ra | Tình trạng | Việc còn lại |
| :--- | :--- | :--- |
| Đặc tả nghiệp vụ 05 luồng | Có bản dự thảo `docs/02_ke_hoach/03_dac_ta_yeu_cau_nghiep_vu.md` | Chốt các điểm mở ở Mục 8 của tệp; QA soát, PM duyệt |
| Bộ `>= 5` thuộc tính món đồ | Có (Mục 3 của tệp đặc tả, khớp bảng `clothing_items` của `#9`) | QA soát |
| Bảng hỏi baseline 12 câu | Có nội dung tại `06_danh_gia_du_lieu_khao_sat.md`, Mục 3 | Tạo Google Forms, gắn liên kết |
| Phiếu đồng ý tham gia | Có bản dự thảo tại Phụ lục A của tệp đặc tả | PM duyệt, đưa vào đầu Google Forms |
| Chạy thử form với 2 người ngoài nhóm | **Chưa thực hiện** | Thực hiện trước `2026-12-24` |

Commit của `#9` và `#10` đã được đẩy ngày 16/12/2026, trước khi có đặc tả `#8` dù hai Issue này phụ thuộc `#8`. Vì vậy bản đặc tả được viết khớp với hai thiết kế đó, các điểm chưa khớp được liệt kê riêng để Tech Lead xác nhận.

### 7.4. Cập nhật rủi ro tiến độ

| Rủi ro ở Mục 5 | Cập nhật theo CR-02 |
| :--- | :--- |
| `#19` phụ thuộc `#17`, `#18` | Vẫn còn: cả ba cùng nằm trong Tuần 6–7. Pilot 2 người trong `2027-01-09` → `2027-01-11`. |
| Trùng nghỉ Tết Dương lịch | Không còn ảnh hưởng tới thực nghiệm. Thay bằng rủi ro trùng lịch ôn thi trong Tuần 6–7. |
| Bảng hỏi baseline phát muộn | Chốt form trước `2026-12-25`, đo baseline trong Tuần 4–5. |
| Prototype chưa ghi đủ log | Đang xảy ra với `MT3`: thiết kế `#9` chưa có `opened_at` / `chosen_at`. Cần chốt trước `2026-12-22`. |

Lịch D1–D5 và danh sách DR-01 → DR-08 đã cập nhật tại `06_danh_gia_du_lieu_khao_sat.md` (v1.1).
