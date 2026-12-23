# 03. Phân Công Nhiệm Vụ, Cân Bằng Tải Và Báo Cáo Mô Phỏng Vòng Đời Issue

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`)  
> **GitHub Project:** [`[QLDACNTT] nhom07-66httt1 - Nghiên cứu hệ thống gợi ý trang phục cá nhân`](https://github.com/users/iam-mia/projects/8)  
> **Người phụ trách tệp:** Phùng Minh Anh (`iam-mia` – PM) & Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày:** 23/12/2026

---

## (a) Thống Kê Tải Công Việc Và Đánh Giá Cân Bằng Tải Theo Thành Viên (10 Tuần – 338.00h)

Dữ liệu dưới đây được đồng bộ 100% giữa bảng ước lượng PERT (`338.00h` / 22 gói WBS Cấp 3), bảng cân bằng tải Task 03 (`427.50h` Available Hours / 10 tuần) và trường `Assignees` + `Estimate (h)` trên GitHub Project #8:

| STT | Thành viên | Vai trò | Tài khoản GitHub | Số Issue tham gia (`R` / phối hợp) | Quỹ giờ khả dụng (10 tuần) | Tổng Estimate (`E`) | Tỷ lệ sử dụng (`Util %`) | Đánh giá mức độ cân bằng tải & Backup |
| :-: | :--- | :---: | :---: | :---: | :-: | :-: | :-: | :--- |
| 1 | Phùng Minh Anh | PM | `@iam-mia` | **7 Issues** (`#1`, `#6`, `#7`, `#15`, `#18`, `#21`, `#22`) | 90.00h | **65.00h** | **72.22%** | **Tối ưu (*Optimal*)** – Backup cho BA/QA (`K2, K7, K8 >= 3`). |
| 2 | Vũ Tuấn Khanh | BA | `@tuankhanh594` | **6 Issues** (`#2`, `#8`, `#12`, `#19`, `#20`, `#21`) | 82.50h | **61.00h** | **73.94%** | **Tối ưu (*Optimal*)** – Dữ liệu Kaggle, gán nhãn & thực nghiệm Mobile. |
| 3 | Đặng Xuân Minh | Tech Lead | `@XuanMinh833` | **7 Issues** (`#4`, `#9`, `#10`, `#12`, `#13`, `#14`, `#16`) | 90.00h | **76.00h** | **84.44%** | **Tối ưu (*Optimal*)** – Train AI trên Cloud, PostgreSQL & Backup Mobile (`K6=3`). |
| 4 | Vũ Huy Hoàng | Dev | `@HuyHoang5906` | **6 Issues** (`#3`, `#12`, `#13`, `#14`, `#16`, `#18`) | 90.00h | **76.00h** | **84.44%** | **Tối ưu (*Optimal*)** – Mobile App React Native/Expo & Backup FastAPI/AI (`K4=3, K5=4`). |
| 5 | Trần Thị Anh Thư | QA | `@ahnhtu22` | **7 Issues** (`#5`, `#11`, `#15`, `#17`, `#18`, `#19`, `#20`) | 75.00h | **60.00h** | **80.00%** | **Tối ưu (*Optimal*)** – Test đa thiết bị Mobile/API & Backup dữ liệu BA (`K2=3`). |
| | **Tổng toàn nhóm** | **5 TV** | | **22 Issues WBS** | **427.50h** | **338.00h** | **79.06%** | **Đạt cân bằng chuẩn** (Chênh lệch Max–Min `12.22%`). |

---

## (b) Báo Cáo Kết Quả Mô Phỏng Vòng Đời Issue (Tối Thiểu 02 Issue)

Nhóm đã thực hiện đầy đủ **4 bước vòng đời chuẩn** (`Todo` → `In Progress` → `In Review` → `Done`) cho **02 Issue giai đoạn khởi đầu** (`#1` và `#2`) trên nhánh `nhom07-66httt1`:

| Issue | Gói WBS & Assignee (`R`) | Bước 1: Nhận việc (`In Progress`) | Bước 2: Liên kết Commit (`Refs #<id>`) | Bước 3: Kiểm duyệt (`In Review`) | Bước 4: Đóng hoàn tất (`Done`) |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **[#1](https://github.com/iam-mia/project-qldacnttt/issues/1)** | `[WBS-1.1]` Khởi tạo dự án & `danhsachnhom.md` (`@iam-mia`) | Chuyển `Todo` → `In Progress` và bình luận xác nhận bắt đầu (05/12/2026). | Liên kết 03 commits: `a7ca942`, `623a950`, `00c365b` (`nhom07-66httt1/danhsachnhom.md`). | Chuyển `In Review`, đính kèm link tệp & commit; PM (`A`) tick `[x]` đủ 2/2 Acceptance Criteria. | Chuyển `Done` và đóng Issue (`Closed`). |
| **[#2](https://github.com/iam-mia/project-qldacnttt/issues/2)** | `[WBS-1.2]` Nghiên cứu bối cảnh & mục tiêu SMART (`@tuankhanh594`) | Chuyển `Todo` → `In Progress` và bình luận xác nhận thực hiện (05/12/2026). | Liên kết 02 commits: `3205bc4`, `efd4b2a` (`01_tong_quan_va_muc_tieu.md`). | Chuyển `In Review`, đính kèm link commit; PM (`@iam-mia` – `A`) kiểm tra và tick `[x]` 2/2 Acceptance Criteria. | Chuyển `Done` và đóng Issue (`Closed`). |

*(Các Issues `#3`–`#6` của Tuần 1 cũng đã hoàn tất nghiệm thu và đóng ở trạng thái `Done`, nâng tổng số hoàn thành hiện tại lên `6/22` Issues = `28.00h`.)*

---

## (c) Báo Cáo Xử Lý Tình Huống Change Request (`[CR-01]`)

- **Mã & Link Issue:** [`[CR-01] Tích hợp API thời tiết thực tế (OpenWeatherMap) tự động theo GPS thời gian thực`](https://github.com/iam-mia/project-qldacnttt/issues/23) (`#23`)
- **Nhãn gắn kết:** `type:change-request`, `priority:medium`, `out-of-scope`
- **Quyết định phê duyệt (PM `@iam-mia`):** **Từ chối đưa vào giai đoạn hiện tại (`Out-of-Scope / Deferred`)**, đóng Issue với trạng thái `Close as not planned` để bảo toàn Scope Baseline (`CR-03`: 10 tuần / `338.00h`).
