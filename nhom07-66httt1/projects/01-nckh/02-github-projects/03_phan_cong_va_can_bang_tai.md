# 03. Phân Công Nhiệm Vụ, Cân Bằng Tải Và Báo Cáo Mô Phỏng Vòng Đời Issue

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`)  
> **GitHub Project:** [`[QLDACNTT] nhom07-66httt1 - Nghiên cứu hệ thống gợi ý trang phục cá nhân`](https://github.com/users/iam-mia/projects/8)  
> **Người phụ trách tệp:** Phùng Minh Anh (`iam-mia` – PM) & Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày:** 16/12/2026

---

## (a) Thống Kê Tải Công Việc Và Đánh Giá Cân Bằng Tải Theo Thành Viên (8 Tuần – 280.00h)

Dữ liệu dưới đây được đồng bộ 100% giữa bảng ước lượng PERT (`280.00h` / 22 gói WBS Cấp 3), bảng cân bằng tải Task 03 (`342.00h` Available Hours / 8 tuần) và trường `Assignees` + `Estimate (h)` trên GitHub Project #8:

| STT | Thành viên | Vai trò | Tài khoản GitHub | Số Issue tham gia (`R` / phối hợp) | Quỹ giờ khả dụng (8 tuần) | Tổng Estimate (`E`) | Tỷ lệ sử dụng (`Util %`) | Đánh giá mức độ cân bằng tải |
| :-: | :--- | :---: | :---: | :---: | :-: | :-: | :-: | :--- |
| 1 | Phùng Minh Anh | PM | `@iam-mia` | **7 Issues** (`#1`, `#6`, `#7`, `#15`, `#18`, `#21`, `#22`) | 72.00h | **56.00h** | **77.78%** | **Tối ưu (*Optimal*)** – Điều phối chung, tích hợp, tài liệu & báo cáo. |
| 2 | Vũ Tuấn Khanh | BA | `@tuankhanh594` | **6 Issues** (`#2`, `#8`, `#12`, `#19`, `#20`, `#21`) | 66.00h | **53.00h** | **80.30%** | **Tối ưu (*Optimal*)** – Nghiệp vụ, làm sạch/gán nhãn dữ liệu & thực nghiệm. |
| 3 | Đặng Xuân Minh | Tech Lead | `@XuanMinh833` | **7 Issues** (`#4`, `#9`, `#10`, `#12`, `#13`, `#14`, `#16`) | 72.00h | **61.00h** | **84.72%** | **Tối ưu (*Optimal*)** – Thiết kế ERD/API, Engine gợi ý & hỗ trợ Frontend. |
| 4 | Vũ Huy Hoàng | Dev | `@HuyHoang5906` | **6 Issues** (`#3`, `#12`, `#13`, `#14`, `#16`, `#18`) | 72.00h | **60.00h** | **83.33%** | **Tối ưu (*Optimal*)** – Giảm từ quá tải `152.78%` xuống mức an toàn `83.33%`. |
| 5 | Trần Thị Anh Thư | QA | `@ahnhtu22` | **6 Issues** (`#5`, `#11`, `#15`, `#17`, `#18`, `#19`, `#20`) | 60.00h | **50.00h** | **83.33%** | **Tối ưu (*Optimal*)** – Test Plan, E2E, Test Report & phối hợp thực nghiệm. |
| | **Tổng toàn nhóm** | **5 TV** | | **22 Issues WBS** | **342.00h** | **280.00h** | **81.87%** | **Đạt cân bằng chuẩn** (Chênh lệch Max–Min chỉ `6.94%`). |

> **Kết luận cân bằng tải:** Sau khi áp dụng *Resource Leveling & Smoothing* trên lộ trình 08 tuần, 100% thành viên nằm trong vùng tối ưu (`77.78%–84.72%`), không còn thành viên quá tải (`> 100%`) hay dư tải (`< 60%`).

---

## (b) Báo Cáo Kết Quả Mô Phỏng Vòng Đời Issue (Tối Thiểu 02 Issue)

Nhóm đã thực hiện đầy đủ **4 bước vòng đời chuẩn** (`Todo` → `In Progress` → `In Review` → `Done`) cho **02 Issue giai đoạn khởi đầu** (`#1` và `#2`) trên nhánh `nhom07-66httt1`:

| Issue | Gói WBS & Assignee (`R`) | Bước 1: Nhận việc (`In Progress`) | Bước 2: Liên kết Commit (`Refs #<id>`) | Bước 3: Kiểm duyệt (`In Review`) | Bước 4: Đóng hoàn tất (`Done`) |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **[#1](https://github.com/iam-mia/project-qldacnttt/issues/1)** | `[WBS-1.1]` Khởi tạo dự án & `danhsachnhom.md` (`@iam-mia`) | Chuyển `Todo` → `In Progress` và bình luận xác nhận bắt đầu (05/12/2026). | Liên kết 03 commits: `a7ca942`, `623a950`, `00c365b` (`nhom07-66httt1/danhsachnhom.md`). | Chuyển `In Review`, đính kèm link tệp & commit; PM (`A`) tick `[x]` đủ 2/2 Acceptance Criteria. | Chuyển `Done` và đóng Issue (`Closed`). |
| **[#2](https://github.com/iam-mia/project-qldacnttt/issues/2)** | `[WBS-1.2]` Nghiên cứu bối cảnh & mục tiêu SMART (`@tuankhanh594`) | Chuyển `Todo` → `In Progress` và bình luận xác nhận thực hiện (05/12/2026). | Liên kết 02 commits: `3205bc4`, `efd4b2a` (`01_tong_quan_va_muc_tieu.md`). | Chuyển `In Review`, đính kèm link commit; PM (`@iam-mia` – `A`) kiểm tra và tick `[x]` 2/2 Acceptance Criteria. | Chuyển `Done` và đóng Issue (`Closed`). |

*(Ngoài ra, các Issues `#3`, `#4`, `#5`, `#6` của Tuần 1 cũng đã hoàn tất nghiệm thu và đóng ở trạng thái `Done`, nâng tổng số hoàn thành hiện tại lên `6/22` Issues = `28.00h`.)*

---

## (c) Báo Cáo Xử Lý Tình Huống Change Request (`[CR-01]`)

- **Mã & Link Issue:** [`[CR-01] Tích hợp API thời tiết thực tế (OpenWeatherMap) tự động theo GPS thời gian thực`](https://github.com/iam-mia/project-qldacnttt/issues/23) (`#23`)
- **Nhãn gắn kết:** `type:change-request`, `priority:medium`, `out-of-scope`
- **Tóm tắt 4 bước xử lý theo quy trình kiểm soát phạm vi (`05_kiem_soat_thay_doi_pham_vi.md`):**
  1. **Nguồn phát sinh & Mô tả:** Đề xuất bổ sung tự động định vị GPS trên trình duyệt và gọi API thời tiết thời gian thực (OpenWeatherMap + dự báo 7 ngày) thay cho bộ chọn bối cảnh thời tiết chuẩn hoá.
  2. **Đánh giá tác động:** Phát sinh thêm gói công việc ngoài WBS Baseline (`3.2`, `3.3`), tăng thêm nỗ lực cho Dev và QA, tiềm ẩn nguy cơ làm trễ mốc tích hợp trong khung 08 tuần.
  3. **Phương án đề xuất:** Giữ bộ chọn bối cảnh thời tiết ổn định phục vụ demo/thực nghiệm trong Prototype Web; thiết kế giao diện API mở ở tầng Backend để sẵn sàng tích hợp sau giai đoạn NCKH.
  4. **Quyết định phê duyệt (PM `@iam-mia`):** **Từ chối đưa vào giai đoạn hiện tại (`Out-of-Scope / Deferred`)**, ghi rõ lý do trong bình luận và đóng Issue với trạng thái `Close as not planned` nhằm bảo vệ Scope Baseline, ngăn chặn *Scope Creep*.
