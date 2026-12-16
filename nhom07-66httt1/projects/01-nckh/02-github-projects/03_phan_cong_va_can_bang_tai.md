# 03. Phân Công Nhiệm Vụ, Cân Bằng Tải Và Báo Cáo Mô Phỏng Vòng Đời Issue

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`)  
> **GitHub Project:** [`[QLDACNTT] nhom07-66httt1 - Nghiên cứu hệ thống gợi ý trang phục cá nhân`](https://github.com/users/iam-mia/projects/8)  
> **Người phụ trách tệp:** Phùng Minh Anh (`iam-mia` – PM) & Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày:** 16/12/2026

---

## (a) Thống Kê Tải Công Việc Và Đánh Giá Cân Bằng Tải Theo Thành Viên

Dữ liệu dưới đây được đồng bộ 100% giữa bảng ước lượng PERT (`150.00h` / 22 gói WBS Cấp 3), bảng cân bằng tải Task 03 và trường `Assignees` + `Estimate (h)` trên GitHub Project #8:

| STT | Thành viên | Vai trò | Tài khoản GitHub | Số Issue tham gia (`R` / phối hợp) | Quỹ giờ khả dụng (5 tuần) | Tổng Estimate (`E`) | Tỷ lệ sử dụng (`Util %`) | Đánh giá mức độ cân bằng tải |
| :-: | :--- | :---: | :---: | :---: | :-: | :-: | :-: | :--- |
| 1 | Phùng Minh Anh | PM | `@iam-mia` | **6 Issues** (`#1`, `#6`, `#7`, `#15`, `#21`, `#22`) | 45.00h | **28.00h** | **62.22%** | **Tối ưu (*Optimal*)** – Giảm từ 34.00h (75.56%) xuống 28.00h, đều các tuần. |
| 2 | Vũ Tuấn Khanh | BA | `@tuankhanh594` | **6 Issues** (`#2`, `#8`, `#12`, `#19`, `#20`, `#21`) | 41.25h | **26.00h** | **63.03%** | **Tối ưu (*Optimal*)** – Hỗ trợ `2.00h` ở Tuần 3 (`#12`) để lấp khoảng trống. |
| 3 | Đặng Xuân Minh | Tech Lead | `@XuanMinh833` | **7 Issues** (`#4`, `#9`, `#10`, `#12`, `#13`, `#16`, `#22`) | 45.00h | **31.00h** | **68.89%** | **Tối ưu (*Optimal*)** – Tăng từ 17.00h (37.78%) lên 31.00h để gánh tải Backend/CSDL cùng Dev. |
| 4 | Vũ Huy Hoàng | Dev | `@HuyHoang5906` | **6 Issues** (`#3`, `#12`, `#13`, `#14`, `#16`, `#18`) | 45.00h | **36.00h** | **80.00%** | **Tối ưu (*Optimal*)** – Giảm từ mức quá tải 50.00h (**111.11%**) xuống còn **80.00%**. |
| 5 | Trần Thị Anh Thư | QA | `@ahnhtu22` | **7 Issues** (`#5`, `#11`, `#15`, `#17`, `#19`, `#20`, `#22`) | 37.50h | **29.00h** | **77.33%** | **Tối ưu (*Optimal*)** – Phối hợp cùng BA trong thực nghiệm & phân tích số liệu (`#19`, `#20`). |
| | **Tổng toàn nhóm** | **5 TV** | | **22 Issues WBS** | **213.75h** | **150.00h** | **70.18%** | **Đạt cân bằng chuẩn** (Chênh lệch Max–Min giảm từ `73.33%` xuống `17.78%`). |

> **Kết luận cân bằng tải:** Sau khi điều chuyển RACI và áp dụng *Resource Smoothing* theo tuần, 100% thành viên nằm trong vùng an toàn (`60%–85%`), không còn thành viên quá tải (`> 100%`) hay dư tải (`< 60%`).

---

## (b) Báo Cáo Kết Quả Mô Phỏng Vòng Đời Issue (Tối Thiểu 02 Issue)

Nhóm đã thực hiện đầy đủ **4 bước vòng đời chuẩn** (`Todo` → `In Progress` → `In Review` → `Done`) cho **02 Issue giai đoạn khởi đầu** (`#1` và `#2`) trên nhánh `nhom07-66httt1`:

| Issue | Gói WBS & Assignee (`R`) | Bước 1: Nhận việc (`In Progress`) | Bước 2: Liên kết Commit (`Refs #<id>`) | Bước 3: Kiểm duyệt (`In Review`) | Bước 4: Đóng hoàn tất (`Done`) |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **[#1](https://github.com/iam-mia/project-qldacnttt/issues/1)** | `[WBS-1.1]` Khởi tạo dự án & `danhsachnhom.md` (`@iam-mia`) | Chuyển `Todo` → `In Progress` và bình luận xác nhận bắt đầu (05/12/2026). | Liên kết 03 commits: `a7ca942`, `623a950`, `00c365b` (`nhom07-66httt1/danhsachnhom.md`). | Chuyển `In Review`, đính kèm link tệp & commit; PM (`A`) tick `[x]` đủ 2/2 Acceptance Criteria. | Chuyển `Done` và đóng Issue (`Closed`). |
| **[#2](https://github.com/iam-mia/project-qldacnttt/issues/2)** | `[WBS-1.2]` Nghiên cứu bối cảnh & mục tiêu SMART (`@tuankhanh594`) | Chuyển `Todo` → `In Progress` và bình luận xác nhận thực hiện (05/12/2026). | Liên kết 02 commits: `3205bc4`, `efd4b2a` (`01_tong_quan_va_muc_tieu.md`). | Chuyển `In Review`, đính kèm link commit; PM (`@iam-mia` – `A`) kiểm tra và tick `[x]` 2/2 Acceptance Criteria. | Chuyển `Done` và đóng Issue (`Closed`). |

*(Ngoài ra, các Issues `#3`, `#4`, `#5`, `#6` của Tuần 1 cũng đã hoàn tất nghiệm thu và đóng ở trạng thái `Done`, nâng tổng số hoàn thành hiện tại lên `6/22` Issues = `23.00h`.)*

---

## (c) Báo Cáo Xử Lý Tình Huống Change Request (`[CR-01]`)

- **Mã & Link Issue:** [`[CR-01] Tích hợp API thời tiết thực tế (OpenWeatherMap) tự động theo GPS thời gian thực`](https://github.com/iam-mia/project-qldacnttt/issues/23) (`#23`)
- **Nhãn gắn kết:** `type:change-request`, `priority:medium`, `out-of-scope`
- **Tóm tắt 4 bước xử lý theo quy trình kiểm soát phạm vi (`05_kiem_soat_thay_doi_pham_vi.md`):**
  1. **Nguồn phát sinh & Mô tả:** Đề xuất bổ sung tự động định vị GPS trên trình duyệt và gọi API thời tiết thời gian thực (OpenWeatherMap + dự báo 7 ngày) thay cho bộ chọn bối cảnh thời tiết chuẩn hoá.
  2. **Đánh giá tác động:** Phát sinh thêm gói công việc ngoài WBS Baseline (`3.2`, `3.3`), tăng `+14.00h` nỗ lực (`+10h` Dev, `+4h` QA), đẩy tải của Dev (`@HuyHoang5906`) từ `80.00%` lên `> 100%` và có nguy cơ trễ mốc Tuần 3–4 trong khung thời gian **05 tuần**.
  3. **Phương án đề xuất:** Giữ bộ chọn bối cảnh thời tiết ổn định phục vụ demo/thực nghiệm trong Prototype Web; thiết kế giao diện API mở ở tầng Backend để sẵn sàng tích hợp sau giai đoạn NCKH.
  4. **Quyết định phê duyệt (PM `@iam-mia`):** **Từ chối đưa vào giai đoạn 05 tuần hiện tại (`Out-of-Scope / Deferred`)**, ghi rõ lý do trong bình luận và đóng Issue với trạng thái `Close as not planned` nhằm bảo vệ Scope Baseline, ngăn chặn *Scope Creep*.

