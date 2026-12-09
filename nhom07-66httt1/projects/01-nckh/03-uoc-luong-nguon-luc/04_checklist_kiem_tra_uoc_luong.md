# 04. Checklist Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Người lập kiểm tra:** Trần Thị Anh Thư (QA – STT 5) & Phùng Minh Anh (PM – STT 1) · **Ngày:** 09/12/2026

---

## Nhóm A — Kiểm Tra Phạm Vi Và Độ Bao Phủ Ước Lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2) liệt kê đầy đủ 22/22 gói WBS Cấp 3 (`1.1`–`5.3`) khớp 1-1 với `03_wbs_phan_ra_cong_viec.md`.
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 & Mục 2) tính rõ trong các gói `1.1`, `2.1`, `2.5`, `3.1`, `3.4`, `4.2`, `4.3`, `4.4`, `5.2`, `5.3`.
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng:* Đối chiếu `02_tuyen_bo_pham_vi.md` (Mục 4.2): không có Native Mobile App, AI Computer Vision, Virtual Try-On 3D/AR, Deep Learning, TMĐT hay triển khai Cloud trả phí trong 22 gói ước lượng.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1 & 4) và `02_bang_uoc_luong_pert_wbs.md` (Mục 2 dùng thống nhất `giờ công`, Mục 4 ước lượng hạ tầng, phần mềm, dữ liệu & dự toán VNĐ).

---

## Nhóm B — Kiểm Tra Phương Pháp Và Độ Tin Cậy Số Liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & Mục 3), tổng `E = 150.00` giờ công cho 22 gói.
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & 3) đánh dấu cảnh báo **Cao** cho `3.2` (`\sigma = 1.33` giờ) và `3.3` (`\sigma = 1.00` giờ).
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - *Minh chứng:* Cột *Cơ sở ước lượng (Basis of Estimates)* tại Mục 2 của `02_bang_uoc_luong_pert_wbs.md`.
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2) áp dụng `Focus Factor = 0.75`; `02_bang_uoc_luong_pert_wbs.md` (Mục 3 & 4.2) tách riêng dòng Contingency Reserve **15%** (`22.50` giờ / `1.764.000` VNĐ).

---

## Nhóm C — Kiểm Tra Đánh Giá Năng Lực Thực Tế Và Cân Bằng Nguồn Lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2.1 & 2.2), tổng quỹ giờ khả dụng toàn nhóm là `213.75` giờ.
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.1): xử lý quá tải Dev (`111.11% -> 80.00%`) và dư tải TL (`37.78% -> 68.89%`); cả 5 thành viên đạt mức Optimal (`62.22% – 80.00%`), chênh lệch Max–Min = `17.78%` (`<= 20%`).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng:* Skill Matrix tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3); phân tích Skill Gap, SPOF-01, SPOF-02 và phương án *Backup / Pair Work* tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3): dữ liệu tự biên soạn/ẩn danh, chạy cục bộ trên 05 laptop cá nhân, ngân sách thực chi `0 VNĐ`.

---

## Nhóm D — Kiểm Tra Tính Đồng Bộ Với GitHub Projects Và Kỷ Luật Git

- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng:* Đã đồng bộ đầy đủ 22 Issues (`#1`–`#22`) lên GitHub Project #8 (`https://github.com/users/iam-mia/projects/8`) khớp 100% với `Estimate (h)` (`150.00h`), `Assignees` và `Start Date`/`Target Date` tại Mục 4.3 của `03_danh_gia_va_can_bang_nguon_luc.md` và `02-anh-xa-nhiem-vu/01_anh_xa_nhiem_vu_va_github_projects.md`.
- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Trạng thái & Hành động:* Đã có commit `[task03]` của Phùng Minh Anh (`a65f410`), Trần Thị Anh Thư (`071c557`) và phần rà soát kỹ thuật + cân bằng tải tuần của Đặng Xuân Minh (Tech Lead); **đang chờ Vũ Tuấn Khanh và Vũ Huy Hoàng rà soát/bổ sung commit `[task03]`** từ tài khoản cá nhân.
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng:* Kiểm tra `git status` và `git log`: toàn bộ tệp Task 03 nằm trong `nhom07-66httt1/projects/01-nckh/03-uoc-luong-nguon-luc/` trên nhánh `nhom07-66httt1`.
