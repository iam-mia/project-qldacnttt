# 04. Checklist Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực (`CR-02`: 08 tuần / 280.00h)  
> **Người lập kiểm tra:** Trần Thị Anh Thư (`ahnhtu22` – QA) & Phùng Minh Anh (`iam-mia` – PM) · **Ngày cập nhật:** 16/12/2026

---

## Nhóm A — Kiểm Tra Phạm Vi Và Độ Bao Phủ Ước Lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2) liệt kê đầy đủ 22/22 gói WBS Cấp 3 (`1.1`–`5.3`) khớp 1-1 với `03_wbs_phan_ra_cong_viec.md` và `#1`–`#22` trong `02_bang_anh_xa_wbs_issues.md`.
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 & 2) thể hiện rõ tại `1.1`, `2.1`, `2.5`, `3.1`, `3.4`, `4.2`, `4.3`, `4.4`, `5.2`, `5.3`.
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng:* Đối chiếu `02_tuyen_bo_pham_vi.md` (Mục 4.2): không có Native Mobile App, AI Computer Vision, Virtual Try-On 3D/AR, Deep Learning hay Cloud trả phí trong 22 gói.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1 & 4), `02_bang_uoc_luong_pert_wbs.md` (Mục 2 dùng thống nhất `giờ công`) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1 & 2).

---

## Nhóm B — Kiểm Tra Phương Pháp Và Độ Tin Cậy Số Liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `0 < O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & 3), tổng `E = 280.00` giờ công cho 22 gói (phân bố lệch phải, không đặt đối xứng `±20%`).
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & 5) đánh dấu **Rất cao** cho `3.2`, `3.3` (`sigma = 5.00h`) và **Cao** cho 9 gói có `sigma >= 2.50h`, kèm biện pháp giảm thiểu.
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - *Minh chứng:* Cột *Cơ sở ước lượng (Basis of Estimates)* tại Mục 2 của `02_bang_uoc_luong_pert_wbs.md` ghi rõ khối lượng định lượng (số API, số màn hình, số món đồ, số test case, số trang báo cáo) × hệ số kỹ năng `K`.
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2) áp dụng `Focus Factor = 0.75`; `02_bang_uoc_luong_pert_wbs.md` (Mục 3) tách riêng Contingency Reserve **15%** (`42.00` giờ / `3.297.000` VNĐ).

---

## Nhóm C — Kiểm Tra Đánh Giá Năng Lực Thực Tế Và Cân Bằng Nguồn Lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2.1 & 2.2), tổng quỹ giờ khả dụng toàn nhóm trong **08 tuần** là `342.00` giờ (`42.75` giờ/tuần).
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (`<= 20%`).
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2.1): xử lý quá tải Dev (`152.78% -> 83.33%`) và dư tải TL (`43.06% -> 84.72%`); cả 5 thành viên đạt mức Optimal (`77.78%–84.72%`), chênh lệch Max–Min chỉ `6.94%`.
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng:* Skill Matrix & bảng Skill Gap + giờ đào tạo + cặp ghép Pair Work tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3 & 3.1); phân tích Gap theo từng gói WBS, 3 SPOF và người dự phòng tại `07_phan_tich_skill_gap_va_spof.md` (dự thảo, chờ PM duyệt).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3 — trả lời đủ 5 câu hỏi khả thi) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1).

---

## Nhóm D — Kiểm Tra Tính Đồng Bộ Với GitHub Projects Và Kỷ Luật Git

- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng:* Đã đồng bộ đầy đủ 22 Issues (`#1`–`#22`) và 5 Milestones lên GitHub Project #8 (`https://github.com/users/iam-mia/projects/8`) khớp 100% với `Estimate (h)` (`280.00h`), `Assignees`, `Start Date`/`Target Date` (`08 tuần`) và ghi bình luận thay đổi kế hoạch trên các Issue điều chỉnh.
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng:* Đủ 5/5 thành viên có commit `[task03]`: Phùng Minh Anh (`a65f410`), Trần Thị Anh Thư (`071c557`), Đặng Xuân Minh (`2c65975`), Vũ Tuấn Khanh (`9754a2d`, `ab78385`), Vũ Huy Hoàng (`105077d`, `6872765`).
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng:* Toàn bộ tệp Task 03 nằm sạch sẽ trong `nhom07-66httt1/projects/01-nckh/03-uoc-luong-nguon-luc/` trên nhánh `nhom07-66httt1`.

---

## Nhóm E — Tự Kiểm Tra Báo Cáo PERT Bổ Sung (`P01`–`P10`)

- [x] **P01.** Bao phủ 22/22 gói WBS Cấp 3, khớp 1-1 với Issue `#1`–`#22`; không có Out-of-Scope (`02_bang_uoc_luong_pert_wbs.md` Mục 2).
- [x] **P02.** Đủ 6 nhóm công việc ẩn (`02_bang_uoc_luong_pert_wbs.md` Mục 1).
- [x] **P03.** 22/22 dòng thoả `0 < O <= M <= P`; 100% phân bố lệch phải thực tế (`E > M`).
- [x] **P04.** 22/22 dòng tính đúng `E`, `sigma`, `V = sigma^2`.
- [x] **P05.** 22/22 dòng có cơ sở ước lượng định lượng (`Sizing × K_kỹ năng`).
- [x] **P06.** Có tổng hợp Bottom-Up theo 5 Milestone và toàn dự án, tổng `E = 280.00h` (Mục 3).
- [x] **P07.** $\sigma_{\text{tổng}} = \sqrt{144.11} = 12.00\text{h}$ (cộng theo phương sai, không cộng tuyến tính).
- [x] **P08.** Dòng dự phòng 15% (`42.00h`) tách riêng, có căn cứ chọn tỷ lệ (Mục 3).
- [x] **P09.** 11 gói có `sigma >= 2.50h` đều được liệt kê nguyên nhân và biện pháp giảm thiểu (Mục 5).
- [x] **P10.** `E` (`280.00h`) khớp 100% với trường `Estimate (h)` trên GitHub Project #8, `02_bang_anh_xa_wbs_issues.md` và `03_danh_gia_va_can_bang_nguon_luc.md`.
