# 04. Checklist Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực (`CR-03`: 10 tuần / 338.00h)  
> **Người lập kiểm tra:** Trần Thị Anh Thư (`ahnhtu22` – QA) & Phùng Minh Anh (`iam-mia` – PM) · **Ngày cập nhật:** 23/12/2026

---

## Nhóm A — Kiểm Tra Phạm Vi Và Độ Bao Phủ Ước Lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2) liệt kê đầy đủ 22/22 gói WBS Cấp 3 (`1.1`–`5.3`) khớp 1-1 với `03_wbs_phan_ra_cong_viec.md` và `#1`–`#22`.
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên** (họp định kỳ & rủi ro, thu thập/làm sạch/gán nhãn dữ liệu, tích hợp, kiểm thử/bug fixing/viết lại tài liệu, báo cáo NCKH, slide & kịch bản bảo vệ).
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 & 2) thể hiện rõ tại `1.1`, `2.1`, `2.5`, `3.1`, `3.4`, `4.2`, `4.3`, `4.4`, `5.2`, `5.3`.
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (`02_tuyen_bo_pham_vi.md` Mục 4.2) vào bảng ước lượng.
  - *Minh chứng:* Không có AR/VR 3D Try-On, phát hành App Store/Play Store thương mại, huấn luyện mô hình lớn từ đầu, TMĐT hay mạng xã hội trong 22 gói.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự lẫn phi nhân sự (Cloud GPU, PostgreSQL 15, Cloud Storage, API, Dữ liệu, Ngân sách).
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1 & 4), `02_bang_uoc_luong_pert_wbs.md` (Mục 2 dùng thống nhất `giờ công`) và `05_du_toan_chi_phi_va_ha_tang.md`.

## Nhóm B — Kiểm Tra Phương Pháp Và Độ Tin Cậy Số Liệu

- [x] **C05.** Mọi gói WBS Cấp 3 đều áp dụng PERT 3 điểm thỏa mãn `0 < O <= M <= P`, `E = (O+4M+P)/6`, `sigma = (P-O)/6`.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & 3), tổng `E = 338.00h` (100% phân bố lệch phải).
- [x] **C06.** Các gói có độ bất định cao (`sigma >= 3.00h`) đã được đánh dấu cảnh báo rủi ro và có biện pháp giảm thiểu.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & 5) cảnh báo 11 gói từ **Cao** đến **Rất cao** (`3.3`, `3.2`, `3.1`...).
- [x] **C07.** Có cột **Cơ sở ước lượng (Basis of Estimates)** định lượng rõ ràng.
  - *Minh chứng:* Cột *Basis of Estimates* tại Mục 2 của `02_bang_uoc_luong_pert_wbs.md`.
- [x] **C08.** Quỹ giờ áp dụng `Focus Factor = 0.75` và tách riêng dòng **Contingency Reserve 15%** (`50.70h`).
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2) và `02_bang_uoc_luong_pert_wbs.md` (Mục 3).

## Nhóm C — Kiểm Tra Đánh Giá Năng Lực Thực Tế Và Cân Bằng Nguồn Lực

- [x] **C09.** Quỹ giờ khả dụng (`427.50h` / 10 tuần) đã trừ lịch học, thi và việc cá nhân.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2.1 & 2.2).
- [x] **C10.** Sau cân bằng tải, không có thành viên quá tải (`> 100%`), chênh lệch Max–Min `<= 20%`.
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 1): 5/5 thành viên đạt `72.22%–84.44%` (chênh lệch `12.22%`).
- [x] **C11.** Có **Skill Matrix**, chỉ rõ **Skill Gap / SPOF** và chỉ định **Người Backup (`B`) có kỹ năng phù hợp (`>= 3/5`)** cho từng nhiệm vụ.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3 & 3.1) và `04_raci_va_kiem_soat_pham_vi.md` (Mục 3).
- [x] **C12.** Đánh giá đầy đủ khả thi dữ liệu Kaggle, Cloud GPU (Colab/Kaggle), PostgreSQL 15, Cloud Storage & phương án thay thế; để trống bảng thiết bị cá nhân cho thành viên điền.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.1 & 4.2), `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3) và `05_du_toan_chi_phi_va_ha_tang.md`.

## Nhóm D — Kiểm Tra Tính Đồng Bộ Với GitHub Projects Và Kỷ Luật Git

- [x] **C13.** `Estimate`, `Start Date`/`Target Date`, `Assignees` trên GitHub Project #8 khớp với kết quả PERT sau cân bằng (`338.00h` / 10 tuần).
- [x] **C14.** 5/5 thành viên đã có commit `[task03]` từ tài khoản GitHub cá nhân.
- [x] **C15.** Đúng nhánh `nhom07-66httt1`, không sửa tệp gốc, không đẩy tệp rác.

## Nhóm E — Tự Kiểm Tra Báo Cáo PERT Bổ Sung (`P01`–`P10`)

- [x] **P01–P10.** Đạt 10/10 tiêu chí: bao phủ 22 gói (`338.00h`), $\sigma_{\text{tổng}} = \sqrt{241.06} = 15.53\text{h}$, dự phòng 15% (`50.70h`), khoảng tin cậy `99.73%` = `[291.42, 384.58]` < `427.50h`, đồng bộ 100% lên Project #8.
