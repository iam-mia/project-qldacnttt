# Kiểm Soát Thay Đổi Phạm Vi Dự Án (Scope Change Control)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng  
> **Người phụ trách tệp:** Phùng Minh Anh (Nhóm trưởng / PM)  
> **Thời gian dự án:** 10 tuần (đã điều chỉnh theo `CR-03`: Mobile App + Cloud AI/ML + PostgreSQL)

---

## 1. Mục Đích

Tài liệu này quy định quy trình chính thức để tiếp nhận, đánh giá tác động và phê duyệt các yêu cầu thay đổi phạm vi (*Change Request – CR*) nhằm:
- Ngăn chặn tình trạng **trượt phạm vi (*Scope Creep*)** trong khung thời gian giới hạn **05 tuần**.
- Đảm bảo mọi thay đổi đối với tài liệu NCKH hoặc tính năng Prototype Web (React/Next.js + Python FastAPI) đều được cân nhắc kỹ lưỡng về khối lượng công việc, tiến độ và nhân lực trước khi thực hiện.
- Duy trì sự đồng bộ giữa `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md` và `04_raci_va_kiem_soat_pham_vi.md`.

---

## 2. Quy Trình Xử Lý Yêu Cầu Thay Đổi Phạm Vi (5 Bước)

```text
[1. Đề xuất CR] --> [2. Kiểm tra sơ bộ] --> [3. Đánh giá tác động] --> [4. Phê duyệt / Từ chối] --> [5. Cập nhật & Theo dõi]
```

### Bước 1: Đề xuất yêu cầu thay đổi (Submit CR)
- Bất kỳ thành viên nào (BA, Tech Lead, Dev, QA) hoặc Giảng viên hướng dẫn khi nhận thấy cần thêm, bớt hoặc điều chỉnh hạng mục đều lập phiếu CR (theo mẫu ở Mục 4).
- Ví dụ tình huống phát sinh CR:
  - Thêm tích hợp API thời tiết thực tế thay vì dữ liệu thời tiết giả lập.
  - Bổ sung hoặc cắt giảm bộ lọc gợi ý (màu sắc, chất liệu, dịp mặc) để kịp tiến độ 5 tuần.
  - Điều chỉnh cấu trúc bảng khảo sát đánh giá thời gian lựa chọn của người dùng.

### Bước 2: Kiểm tra sơ bộ (Initial Screening)
- **Người thực hiện:** Nhóm trưởng (PM – Phùng Minh Anh).
- Kiểm tra tính hợp lệ, tránh trùng lặp với các hạng mục đã có trong In-Scope hoặc Out-of-Scope của `02_tuyen_bo_pham_vi.md`.

### Bước 3: Đánh giá tác động (Impact Analysis)
- **Người thực hiện:** Tech Lead (Đặng Xuân Minh) đánh giá kỹ thuật; BA (Vũ Tuấn Khanh) đánh giá nghiệp vụ; QA (Trần Thị Anh Thư) đánh giá phạm vi kiểm thử.
- Các tiêu chí bắt buộc đánh giá:
  1. **Tác động thời gian:** Có làm trễ mốc bàn giao 05 tuần không? Cần thêm bao nhiêu giờ công?
  2. **Tác động kỹ thuật:** Có ảnh hưởng kiến trúc Frontend (React/Next.js), Backend (FastAPI) hay CSDL (SQLite/PostgreSQL) không?
  3. **Tác động nhân lực:** Thành viên phụ trách có bị quá tải không, có cần điều chuyển nhiệm vụ không?

### Bước 4: Phê duyệt hoặc Từ chối (Approve / Reject)
- Áp dụng **Ma trận thẩm quyền phê duyệt** ở Mục 3 để ra quyết định: *Chấp thuận (Approved)*, *Hoãn sang giai đoạn sau (Deferred)* hoặc *Từ chối (Rejected)*.

### Bước 5: Cập nhật tài liệu & Thông báo (Update & Communicate)
- Nếu CR được **Chấp thuận**:
  - Cập nhật lại `02_tuyen_bo_pham_vi.md` (In/Out-of-Scope), `03_wbs_phan_ra_cong_viec.md` (gói công việc WBS mới) và `04_raci_va_kiem_soat_pham_vi.md` (nếu đổi phân công).
  - Ghi nhận vào **Nhật ký thay đổi (Change Log)** ở Mục 5 và thông báo tới toàn bộ nhóm qua nhóm trao đổi/GitHub.

---

## 3. Phân Cấp Thẩm Quyền Phê Duyệt Thay Đổi

| Mức độ thay đổi | Mô tả ví dụ | Người có thẩm quyền phê duyệt |
| :--- | :--- | :--- |
| **Mức 1 – Nhỏ (Minor)** | Thay đổi chi tiết giao diện UI, tinh chỉnh bộ lọc nhỏ, điều chỉnh nội dung mô tả không đổi mốc thời gian 5 tuần. | **Nhóm trưởng (PM)** thống nhất cùng **Tech Lead**. |
| **Mức 2 – Trung bình (Moderate)** | Thêm/bớt một chức năng phụ trong Prototype Web hoặc đổi phương pháp thu thập dữ liệu khảo sát (ảnh hưởng <= 3 ngày). | **Họp cả nhóm (5 thành viên)** biểu quyết đa số + **PM** chốt phương án bù tiến độ. |
| **Mức 3 – Lớn (Major)** | Thay đổi mục tiêu NCKH cốt lõi, đổi phạm vi sản phẩm bàn giao hoặc kéo dài thời hạn ngoài kế hoạch 5 tuần. | **Nhóm trưởng** trình **Giảng viên hướng dẫn (ThS. Đỗ Oanh Cường)** phê duyệt. |

---

## 4. Biểu Mẫu Yêu Cầu Thay Đổi Phạm Vi (Change Request Form)

```markdown
- **Mã CR:** CR-01
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và tên – Vai trò]
- **Hạng mục liên quan:** [Mã WBS / Tên tài liệu hoặc module Prototype Web]
- **Mô tả thay đổi:** [Nêu rõ nội dung cần thêm / sửa / bỏ]
- **Lý do đề xuất:** [Vì sao cần thay đổi?]
- **Đánh giá tác động:**
  - Tiến độ (5 tuần): [Không đổi / Tăng X ngày]
  - Kỹ thuật (Frontend / Backend / DB): [Mô tả]
  - Nhân lực & Kiểm thử: [Mô tả]
- **Quyết định:** [Chấp thuận / Hoãn / Từ chối] — **Người duyệt:** [Tên] — **Ngày:** DD/MM/YYYY
```

---

## 5. Nhật Ký Theo Dõi Thay Đổi Phạm Vi (Change Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Nội dung tóm tắt | Tác động tiến độ | Trạng thái | Người phê duyệt |
| :-: | :-: | :--- | :--- | :--- | :-: | :--- |
| CR-01 | 05/12/2026 | Phùng Minh Anh (PM) | Chốt khung thời gian thực hiện dự án ban đầu và bổ sung sản phẩm Prototype Web minh họa. | Đường cơ sở (Baseline) | Đã duyệt | Nhóm trưởng & cả nhóm |
| CR-02 | 16/12/2026 | Phùng Minh Anh (PM) | Tái ước lượng PERT theo chuẩn ISBSG/Sizing: điều chỉnh tổng nỗ lực từ `150.00h` → `280.00h` (+15% dự phòng) và dãn tiến độ từ `05 tuần` → `08 tuần`. | `+03 tuần` (`08 tuần`) | Đã duyệt | Nhóm trưởng & cả nhóm |
| CR-03 | 23/12/2026 | Phùng Minh Anh (PM) | Chuyển giao diện sang **Mobile App (React Native/Expo)**, dùng **PostgreSQL 15** + **Cloud Storage** (bỏ SQLite), bổ sung **huấn luyện mô hình AI/ML trên Cloud** kết hợp Rule-based; tái ước lượng lên `338.00h` / `10 tuần` & bổ sung Backup theo Skill Matrix. | `+02 tuần` (`10 tuần`) | Đã duyệt | Nhóm trưởng & cả nhóm |

