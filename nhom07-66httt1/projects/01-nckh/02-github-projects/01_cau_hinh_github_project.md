# 01. Cấu Hình GitHub Project, Nhãn Phân Loại Và Biểu Mẫu Issue

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Phùng Minh Anh (`iam-mia` – PM) · **Ngày cập nhật:** 16/12/2026

---

## 1. Thông Tin Hạ Tầng GitHub & Quyền Truy Cập

| Hạng mục | Thông tin cấu hình | Trạng thái |
| :--- | :--- | :---: |
| **Kho lưu trữ Fork (Origin)** | `https://github.com/iam-mia/project-qldacnttt` (nhánh `nhom07-66httt1`) | Hoạt động |
| **Tab Issues của kho Fork** | `https://github.com/iam-mia/project-qldacnttt/issues` | Đã bật (`Issues: Enabled`) |
| **GitHub Project (Public)** | `[QLDACNTT] nhom07-66httt1 - Nghiên cứu hệ thống gợi ý trang phục cá nhân` | **Public** |
| **URL GitHub Project** | `https://github.com/users/iam-mia/projects/8` | Đã liên kết kho Fork |
| **Quyền thành viên (Write)** | `iam-mia` (Admin), `tuankhanh594`, `XuanMinh833`, `HuyHoang5906`, `ahnhtu22` | 5/5 thành viên có quyền `Write` |

---

## 2. Danh Sách Milestones (Ánh Xạ WBS Cấp 2)

| STT | Tên Milestone | Giai đoạn tương ứng | Hạn hoàn thành (Due Date) | Các Issue thuộc Milestone |
| :-: | :--- | :--- | :-: | :-: |
| 1 | `Tuần 1 - Khởi tạo & xác định phạm vi` | `1.0` – Khởi tạo & Xác định phạm vi | `2026-12-11` | `#1` – `#6` |
| 2 | `Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống` | `2.0` – Lập kế hoạch & Thiết kế | `2026-12-25` | `#7` – `#11` |
| 3 | `Tuần 4–6 - Dữ liệu, Huấn luyện Cloud & Mobile lõi` | `3.0` – Dữ liệu, AI/ML & Mobile App lõi | `2027-01-15` | `#12` – `#15` |
| 4 | `Tuần 7–8 - Hoàn thiện Mobile, kiểm thử & thực nghiệm` | `4.0` – Hoàn thiện Mobile, QA & Thực nghiệm | `2027-01-29` | `#16` – `#19` |
| 5 | `Tuần 9–10 - Tổng kết & nghiệm thu` | `5.0` – Tổng kết & Nghiệm thu | `2027-02-12` | `#20` – `#22` |

---

## 3. Bộ Nhãn Phân Loại Chuẩn (Labels)

Nhóm đã thiết lập đầy đủ 11 nhãn chuẩn theo 3 nhóm chức năng trên `iam-mia/project-qldacnttt`:

| Nhóm nhãn | Tên nhãn (`Label`) | Ý nghĩa sử dụng |
| :--- | :--- | :--- |
| **Loại công việc** | `type:research` | Nghiên cứu bối cảnh, khảo sát người dùng, phân tích số liệu thực nghiệm |
| **Loại công việc** | `type:docs` | Tài liệu quản lý dự án, đặc tả, báo cáo tổng kết, slide |
| **Loại công việc** | `type:design` | Thiết kế kiến trúc, sơ đồ ERD, hợp đồng API, bộ luật gợi ý |
| **Loại công việc** | `type:dev` | Khởi tạo CSDL, lập trình Backend FastAPI, Frontend Next.js, sửa lỗi |
| **Loại công việc** | `type:test` | Lập kế hoạch kiểm thử, Test Cases, kiểm thử tích hợp & Test Report |
| **Loại công việc** | `type:change-request` | Yêu cầu thay đổi phạm vi phát sinh (`Change Request`) |
| **Mức độ ưu tiên** | `priority:high` | Gói công việc đường găng / ưu tiên cao |
| **Mức độ ưu tiên** | `priority:medium` | Gói công việc ưu tiên trung bình |
| **Mức độ ưu tiên** | `priority:low` | Gói công việc ưu tiên thấp |
| **Kiểm soát trạng thái / phạm vi** | `blocked` | Đang bị chặn bởi công việc phụ thuộc hoặc vướng mắc kỹ thuật |
| **Kiểm soát trạng thái / phạm vi** | `out-of-scope` | Hạng mục nằm ngoài phạm vi giai đoạn hiện tại (ngăn Scope Creep) |

---

## 4. Cấu Hình Custom Fields & 3 Khung Nhìn (Views)

### 4.1. Các trường dữ liệu trên GitHub Project #8
- **Status (Single Select – 4 cột chuẩn):** `Todo` → `In Progress` → `In Review` → `Done`
- **Phase (Single Select):** `GĐ1 - Khởi tạo & Phạm vi`, `GĐ2 - Kế hoạch & Thiết kế`, `GĐ3 - Prototype Web & CSDL`, `GĐ4 - Kiểm thử & Thực nghiệm`, `GĐ5 - Tổng kết & Nghiệm thu`
- **Priority (Single Select):** `High`, `Medium`, `Low`
- **Estimate (h) (Number):** Ước lượng nỗ lực giờ công (theo PERT)
- **Start Date (Date):** Ngày bắt đầu dự kiến
- **Target Date (Date):** Ngày hoàn thành dự kiến

### 4.2. Cấu hình 3 khung nhìn (Views)
1. **View 1 — Table (`Danh mục WBS chi tiết`):** Hiển thị đầy đủ các cột `Title`, `Assignees`, `Status`, `Milestone`, `Labels`, `Priority`, `Estimate (h)`, `Start Date`, `Target Date`; thiết lập nhóm (`Group by`) theo `Milestone` hoặc `Phase`.
2. **View 2 — Board (`Bảng Kanban`):** Hiển thị theo cột `Status` gồm 4 cột (`Todo`, `In Progress`, `In Review`, `Done`).
3. **View 3 — Roadmap (`Biểu đồ tiến độ`):** Cấu hình mốc thời gian theo cặp `Start Date` và `Target Date` để theo dõi trực quan lịch trình 05 tuần.

---

## 5. Biểu Mẫu Mô Tả Issue Chuẩn (Issue Template)

Mọi Issue gói công việc WBS Cấp 3 khi tạo hoặc cập nhật đều tuân thủ cấu trúc 5 mục bắt buộc sau:

```markdown
1. **Mã WBS:** `<x.y>` (Giai đoạn <k> - Tuần <k>)
2. **Mô tả công việc:** <Mô tả chi tiết phạm vi và nội dung cần thực hiện theo Từ điển WBS>
3. **Sản phẩm đầu ra (Deliverable):** <Tên tệp / module sản phẩm SP1–SP5 dự kiến>
4. **Phụ thuộc công việc:** Depends on #<id> (hoặc "Không có")
5. **Tiêu chí nghiệm thu (Acceptance Criteria):**
- [ ] <Tiêu chí kiểm tra định lượng/định tính số 1>
- [ ] <Tiêu chí kiểm tra định lượng/định tính số 2>
```

---

## 6. Minh Chứng Giao Diện GitHub Project & Vòng Đời Issue

### 6.1. View 1 — Table (Danh mục WBS chi tiết)
![Table View - GitHub Project #8](images/table_view.png)

### 6.2. View 2 — Board (Bảng Kanban 4 trạng thái)
![Board View - GitHub Project #8](images/board_view.png)

### 6.3. View 3 — Roadmap (Biểu đồ tiến độ 05 tuần)
![Roadmap View - GitHub Project #8](images/roadmap_view.png)

### 6.4. Minh chứng Issue đã Review & Đóng hoàn tất / Change Request
![Issue Review Sample](images/issue_review_sample.png)

