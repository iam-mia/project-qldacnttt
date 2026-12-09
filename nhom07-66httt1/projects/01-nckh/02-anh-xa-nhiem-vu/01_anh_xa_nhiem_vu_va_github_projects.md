# 01. Ánh Xạ Nhiệm Vụ (WBS – GitHub Issues – Commits) Và Quản Lý Tiến Độ Trên GitHub Projects

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 02 – Ánh xạ nhiệm vụ & Quản lý trên GitHub Projects  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người lập:** Phùng Minh Anh (Nhóm trưởng / PM – `iam-mia`) · **Ngày:** 09/12/2026  
> **GitHub Project:** [SmartOutfit - Nhóm 07 (66HTTT1)](https://github.com/users/iam-mia/projects/8) · **Kho lưu trữ:** `https://github.com/iam-mia/project-qldacnttt` (nhánh `nhom07-66httt1`)

---

## 1. Phân Tích Và Liệt Kê Các Đầu Việc Trong Phạm Vi Dự Án

Căn cứ hồ sơ Phạm vi dự án tại `01-pham-vi-du-an/` (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) và đường cơ sở **05 tuần** (**CR-01**), toàn bộ phạm vi công việc (*In-Scope*) được phân rã thành **05 giai đoạn (Milestones)** và **22 đầu việc cụ thể (WBS Cấp 3)**, ánh xạ 1-1 sang **22 GitHub Issues (`#1`–`#22`)**:

| Milestone (Tuần) | Mã WBS | GitHub Issue | Tên đầu việc / Nhiệm vụ cụ thể | Sản phẩm | Estimate PERT (`E`) | Start Date | Target Date |
| :-: | :-: | :-: | :--- | :-: | :-: | :-: | :-: |
| **Tuần 1** | `1.1` | `#1` | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | `SP5` | 3.00h | 2026-12-05 | 2026-12-11 |
| **Tuần 1** | `1.2` | `#2` | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | `SP5` | 4.00h | 2026-12-05 | 2026-12-11 |
| **Tuần 1** | `1.3` | `#3` | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | `SP5` | 5.00h | 2026-12-05 | 2026-12-11 |
| **Tuần 1** | `1.4` | `#4` | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | `SP5` | 4.00h | 2026-12-05 | 2026-12-11 |
| **Tuần 1** | `1.5` | `#5` | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | `SP5` | 4.00h | 2026-12-05 | 2026-12-11 |
| **Tuần 1** | `1.6` | `#6` | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | `SP5` | 3.00h | 2026-12-05 | 2026-12-11 |
| **Tuần 2** | `2.1` | `#7` | Lập kế hoạch tiến độ 05 tuần (Gantt), nhân lực & Sổ đăng ký rủi ro | `SP5` | 6.00h | 2026-12-12 | 2026-12-18 |
| **Tuần 2** | `2.2` | `#8` | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | `SP4, SP5` | 6.00h | 2026-12-12 | 2026-12-18 |
| **Tuần 2** | `2.3` | `#9` | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – SQLite/PostgreSQL) & API | `SP3` | 6.00h | 2026-12-12 | 2026-12-18 |
| **Tuần 2** | `2.4` | `#10` | Đặc tả bộ luật phối đồ (Rule-based) & cơ chế chấm điểm cá nhân hoá | `SP2` | 7.00h | 2026-12-12 | 2026-12-18 |
| **Tuần 2** | `2.5` | `#11` | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | `SP4` | 6.00h | 2026-12-12 | 2026-12-18 |
| **Tuần 3** | `3.1` | `#12` | Khởi tạo script CSDL & bộ dữ liệu tủ đồ mẫu (`>= 50` món, `>= 02` hồ sơ) | `SP3` | 8.00h | 2026-12-19 | 2026-12-25 |
| **Tuần 3** | `3.2` | `#13` | Lập trình Backend API (Python FastAPI) & tích hợp module gợi ý trang phục | `SP1, SP2` | 12.00h | 2026-12-19 | 2026-12-25 |
| **Tuần 3** | `3.3` | `#14` | Lập trình Frontend Web responsive (React/Next.js + Tailwind CSS) các luồng lõi | `SP1` | 12.00h | 2026-12-19 | 2026-12-25 |
| **Tuần 3** | `3.4` | `#15` | Kiểm thử tích hợp bản lõi Tuần 3 & rà soát tiến độ đường cơ sở | `SP1, SP5` | 5.00h | 2026-12-19 | 2026-12-25 |
| **Tuần 4** | `4.1` | `#16` | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | `SP1, SP2` | 8.00h | 2026-12-26 | 2027-01-01 |
| **Tuần 4** | `4.2` | `#17` | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | `SP1, SP4` | 8.00h | 2026-12-26 | 2027-01-01 |
| **Tuần 4** | `4.3` | `#18` | Khắc phục lỗi (Bug fixing) & hoàn thiện hướng dẫn chạy cục bộ (`README`, `.env.example`) | `SP1` | 5.00h | 2026-12-26 | 2027-01-01 |
| **Tuần 4** | `4.4` | `#19` | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | `SP4` | 8.00h | 2026-12-26 | 2027-01-01 |
| **Tuần 5** | `5.1` | `#20` | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | `SP4` | 8.00h | 2027-01-02 | 2027-01-08 |
| **Tuần 5** | `5.2` | `#21` | Biên soạn báo cáo tổng kết NCKH (`baocao_doan.pdf`) & Slide thuyết trình | `SP5` | 12.00h | 2027-01-02 | 2027-01-08 |
| **Tuần 5** | `5.3` | `#22` | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | `SP5` | 10.00h | 2027-01-02 | 2027-01-08 |
| | | | **Tổng cộng 22 Issues (Baseline Effort `E`)** | **SP1–SP5** | **150.00h** | | |

---

## 2. Thiết Lập GitHub Project Và Cấu Trúc Bảng (Boards / Columns)

Nhóm đã khởi tạo GitHub Project công khai tại: **https://github.com/users/iam-mia/projects/8** (*SmartOutfit - Nhóm 07 (66HTTT1)*) và liên kết trực tiếp với kho `iam-mia/project-qldacnttt`.

### 2.1. Cấu trúc cột trạng thái trên Board (Kanban Columns)
| Cột (Column / Status) | Ý nghĩa quản lý | Quy tắc chuyển trạng thái |
| :--- | :--- | :--- |
| **Todo** | Đầu việc đã phân rã, gán `Milestone` và `Estimate (h)`, chờ triển khai theo lịch tuần. | Mặc định khi tạo Issue hoặc trước khi bắt đầu tuần thực hiện. |
| **In Progress** | Đầu việc đang được thành viên thực hiện và phát sinh commit trên nhánh `nhom07-66httt1`. | Chuyển sang *In Progress* khi thành viên bắt đầu tạo tệp/code và commit gắn `Refs #<Issue>`. |
| **Done** | Đầu việc đã hoàn tất đầu ra, kiểm tra chéo đạt yêu cầu và được đóng Issue (`closed`). | Chuyển sang *Done* sau khi push commit cuối cùng kèm `Closes #<Issue>` hoặc xác nhận nghiệm thu từ PM/QA. |

### 2.2. Các trường dữ liệu (Fields) và Milestones đã cấu hình
- **5 Milestones (trùng khớp WBS Cấp 2):**
  1. `Tuần 1 - Khởi tạo & xác định phạm vi` (`#1`–`#6`)
  2. `Tuần 2 - Lập kế hoạch & thiết kế hệ thống` (`#7`–`#11`)
  3. `Tuần 3 - Prototype Web lõi & CSDL mẫu` (`#12`–`#15`)
  4. `Tuần 4 - Hoàn thiện, kiểm thử & thực nghiệm` (`#16`–`#19`)
  5. `Tuần 5 - Tổng kết & nghiệm thu` (`#20`–`#22`)
- **Các trường quản lý trên GitHub Project:** `Title`, `Assignees`, `Status` (`Todo` / `In Progress` / `Done`), `Milestone`, `Estimate (h)` (Number), `Start Date` (Date), `Target Date` (Date).

---

## 3. Phân Công Nhiệm Vụ Thành Viên & Gắn Kết Với Git Commits

### 3.1. Bảng phân công theo thành viên (Đã đồng bộ cân bằng tải Task 03)

| STT | Thành viên | Vai trò | Tài khoản GitHub | Issues phụ trách chính & phối hợp | Tổng giờ sau cân bằng (`E`) |
| :-: | :--- | :---: | :---: | :--- | :---: |
| 1 | Phùng Minh Anh | PM | `iam-mia` | `#1`, `#6`, `#7`, `#21`, `#22` (và đồng thực hiện `#15`) | **28.00h** (`62.22%`) |
| 2 | Vũ Tuấn Khanh | BA | `tuankhanh594` | `#2`, `#8`, `#19`, `#20` (và hỗ trợ `#12`, `#21`) | **26.00h** (`63.03%`) |
| 3 | Đặng Xuân Minh | Tech Lead | `XuanMinh833` | `#4`, `#9`, `#10` (và đồng thực hiện `#12`, `#13`, `#16`, `#22`) | **31.00h** (`68.89%`) |
| 4 | Vũ Huy Hoàng | Dev | `HuyHoang5906` | `#3`, `#12`, `#13`, `#14`, `#16`, `#18` | **36.00h** (`80.00%`) |
| 5 | Trần Thị Anh Thư | QA | `ahnhtu22` | `#5`, `#11`, `#15`, `#17` (và đồng thực hiện `#19`, `#20`, `#22`) | **29.00h** (`77.33%`) |

### 3.2. Ánh xạ Nhiệm vụ (`#Issue`) với Git Commits thực tế trên nhánh `nhom07-66httt1`

> **Quy ước gắn Commit với Issue:** Khi thực hiện bất kỳ đầu việc nào, thành viên ghi rõ mã tham chiếu `Refs #<Issue>` (đang làm) hoặc `Closes #<Issue>` (hoàn thành) trong thông điệp commit để GitHub tự động liên kết lịch sử commit vào từng Issue.

| Issue | Mã WBS | Người thực hiện | Commit thực tế đã ghi nhận trên `nhom07-66httt1` | Trạng thái trên Project #8 |
| :-: | :-: | :--- | :--- | :---: |
| `#1` | `1.1` | `iam-mia` | `a7ca942`, `623a950`, `00c365b` (`danhsachnhom.md` & cấu trúc thư mục) | **Done** (`Closed`) |
| `#2` | `1.2` | `tuankhanh594` | `3205bc4`, `efd4b2a` (`01_tong_quan_va_muc_tieu.md`) | **Done** (`Closed`) |
| `#3` | `1.3` | `HuyHoang5906` | `29065fa` (`02_tuyen_bo_pham_vi.md`) | **Done** (`Closed`) |
| `#4` | `1.4` | `XuanMinh833` | `6286548` (`03_wbs_phan_ra_cong_viec.md`) | **Done** (`Closed`) |
| `#5` | `1.5` | `ahnhtu22` | `3151ff5` (`04_raci_va_kiem_soat_pham_vi.md`) | **Done** (`Closed`) |
| `#6` | `1.6` | `iam-mia` | `00c365b` (`05_kiem_soat_thay_doi_pham_vi.md`) | **Done** (`Closed`) |
| `#7` | `2.1` | `iam-mia`, `ahnhtu22`, `XuanMinh833` | `a65f410`, `071c557`, `2c65975` (`[task03]` ước lượng & cân bằng tải nguồn lực) + commit `[task02]` ánh xạ nhiệm vụ (`Refs #7`) | **In Progress** |
| `#8`–`#22` | `2.2`–`5.3` | Theo bảng mục 3.1 | Chờ triển khai theo lộ trình Tuần 2–5 (mỗi commit gắn `Refs #<Issue>` / `Closes #<Issue>`) | **Todo** |

---

## 4. Báo Cáo Kết Quả Thực Hiện Và Trạng Thái Tiến Độ

1. **Tổng hợp tiến độ trên GitHub Projects (`https://github.com/users/iam-mia/projects/8`):**
   - **Done:** **06 / 22 Issues** (`#1`–`#6`, tổng `23.00h` = `15.33%` khối lượng dự án) — hoàn tất 100% Task 01, các Issues `#1`–`#6` đã được đóng và gắn bình luận tham chiếu mã commit tương ứng.
   - **In Progress:** **01 / 22 Issues** (`#7` – `6.00h`) — đang triển khai phần lập kế hoạch nguồn lực (Task 03) và ánh xạ GitHub Projects (Task 02).
   - **Todo:** **15 / 22 Issues** (`#8`–`#22`, tổng `121.00h`) — đã đầy đủ `Assignees`, `Milestone`, `Estimate (h)`, `Start Date`, `Target Date`.
2. **Đánh giá mức độ đồng bộ giữa Task 01 – Task 02 – Task 03:**
   - 22 gói công việc WBS Cấp 3 (`03_wbs_phan_ra_cong_viec.md`) khớp 1-1 với 22 Issues (`#1`–`#22`) và 22 dòng PERT (`02_bang_uoc_luong_pert_wbs.md`).
   - Toàn bộ giá trị `Estimate (h)` trên Project #8 và `Assignees` trên Issues đã được cập nhật khớp hoàn toàn với bảng cân bằng tải sau điều chỉnh (`150.00h`) tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.3).

