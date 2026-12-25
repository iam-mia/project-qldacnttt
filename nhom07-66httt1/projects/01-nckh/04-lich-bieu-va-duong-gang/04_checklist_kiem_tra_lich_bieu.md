# 04. Checklist Kiểm Tra Lịch Biểu, Nhật Ký Cập Nhật Issues Và Danh Sách Commit (Task 04)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 04 – Rà soát chéo & Kiểm tra lịch biểu (`S01`–`S15`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người lập kiểm tra:** Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày:** 23/12/2026  
> **Tài liệu rà soát:** `01_quan_he_phu_thuoc_va_thoi_luong.md`, `02_mang_cong_viec_va_duong_gang_cpm.md`, `03_bieu_do_gantt_va_toi_uu_tien_do.md`.

---

## 1. Kết Quả Rà Soát Chéo Tài Liệu Task 04 (`01_`, `02_`, `03_`)

- **Độ bao phủ WBS & Phạm vi:** Đủ **22/22 gói WBS Cấp 3** (`1.1`–`5.3`), khớp 1-1 với `#1`–`#22`, không bỏ sót gói ẩn và không đưa hạng mục Out-of-Scope vào lịch biểu.
- **Kiểm tra số học CPM (`02_`):** Kiểm tra độc lập 22/22 dòng thoả mãn `EF = ES + D`, `LS = LF - D`, `TF = LS - ES = LF - EF`, `0 <= FF <= TF` (`0` lỗi). `D_CP = 69 ngày`, `σ_CP = 5.28 ngày` (tham chiếu thận trọng khớp `03_`; `5.11 ngày` khi tính đủ Backup), `Z = +0.19` (`P(X <= 70) = 57.52%`).
- **Kiểm tra cú pháp Mermaid (`02_` & `03_`):**
  - `02_` (`flowchart LR`): Toàn bộ nhãn nút (`["..."]`) và nhãn cạnh (`|"..."|`) đều bọc ngoặc kép hợp lệ, không xung đột dấu hai chấm/ngoặc đơn.
  - `03_` (`gantt`): Đúng chuẩn `dateFormat YYYY-MM-DD`, dùng `crit` cho 15 gói găng, không chứa ký tự gây lỗi parser trong tên task.

---

## 2. Bảng Tự Kiểm Tra 15 Tiêu Chí Lịch Biểu (`S01`–`S15` — Bài Thực Hành 04 Mục 9.2)

| Mã | Tiêu chí kiểm tra | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :-: | :--- |
| **S01** | Bao phủ 100% gói WBS Cấp 3 In-Scope (khớp 1-1 với Task 01, 02, 03), không bỏ sót gói, không đưa Out-of-Scope vào lịch | **Đạt** | `01_` (Mục 2.3), `02_` (Mục 1), `03_` (Mục 4): đủ 22/22 gói `1.1`–`5.3` khớp `#1`–`#22`. |
| **S02** | Quy đổi `E -> D` theo quỹ giờ khả dụng thực tế/tuần (`Focus Factor = 0.75`), có xét lịch học & tuần thi; không chia máy móc cho `8h/ngày` | **Đạt** | `01_` (Mục 1.2, 1.3, 2.1–2.4): dùng `Σh` (7.50–9.00h/tuần/người), làm tròn lên ngày lịch, kiểm tra tuần thi T4 của BA. |
| **S03** | Mạng PDM hợp lệ (DAG, không vòng lặp, không nút mồ côi, 1 điểm đầu, 1 điểm cuối) | **Đạt** | `01_` (Mục 3.1, 4.1): 31 quan hệ đi từ WBS nhỏ → lớn, chỉ `1.1` đầu và `5.3` cuối. |
| **S04** | Mọi quan hệ `SS`, `FF`, `Lead`, `Lag` đều có giải trình lý do kỹ thuật hợp lý | **Đạt** | `01_` (Mục 3.2): bảng 31 dòng giải thích chi tiết từng quan hệ `FS-Lead`, `SS+Lag`, `FF+Lag`. |
| **S05** | Tính đúng 100% `ES`, `EF`, `LS`, `LF`, `TF`, `FF` trên toàn bộ mạng (`EF = ES + D`, `LS = LF - D`, `0 <= FF <= TF`) | **Đạt** | `02_` (Mục 1 & 2): đã rà soát độc lập 22/22 dòng, `0` lỗi số học. |
| **S06** | Xác định đúng Đường găng chính (`TF = 0`) và các nhánh cận găng (`TF` nhỏ) | **Đạt** | `02_` (Mục 4): Đường găng `CP1` gồm 15 gói (`D_CP = 69 ngày`), 2 nhánh cận găng `2.3` (`TF=1, FF=0`) & `3.1` (`TF=1, FF=1`). |
| **S07** | Có sơ đồ mạng công việc PDM (Mermaid) thể hiện rõ Đường găng bằng màu/viền nổi bật | **Đạt** | `02_` (Mục 3): `flowchart LR` tô đỏ đậm 15 nút & 14 cạnh `CP1`, vàng cam cho `2.3`, `3.1`. |
| **S08** | Quy đổi đúng $\sigma_D$ cho các gói trên đường găng và tính đúng $\sigma_{CP} = \sqrt{\sum \sigma_{D,i}^2}$ (không cộng tuyến tính) | **Đạt** | `02_` (Mục 5): tính đủ 15 gói `CP1` (`σ_CP = 5.11 ngày` đủ Backup; `5.28 ngày` thận trọng khớp `03_`). |
| **S09** | Tính đúng chỉ số `Z-score` và xác suất hoàn thành đúng hạn $P(X \le T)$, kèm kết luận định lượng | **Đạt** | `02_` (Mục 5) & `03_` (Mục 2.1): `Z = +0.19`, `P(X <= 70) = 57.52%` (57.76% theo `5.11 ngày`). |
| **S10** | Giả lập trễ hạn trên gói găng có $\sigma_D$ lớn nhất (`3.3`) và đề xuất ≥ 02 phương án phục hồi (`Fast Tracking` / `Crashing` / `Kết hợp`) | **Đạt** | `03_` (Mục 2.1 & 2.2): giả lập `3.3` trễ 7 ngày (`D_CP = 76`, `Z = -1.14`, `P = 12.71%`), so sánh 3 phương án và chọn **Kết hợp** thu hồi 7 ngày. |
| **S11** | Kiểm chứng lại `Utilization %` và điều kiện kích hoạt Backup theo `Skill Matrix` sau khi nén lịch | **Đạt** | `03_` (Mục 2.3): kiểm tra 10 tuần, đỉnh tuần `<= 100%`, Dev/TL `84.44%`, QA `85.33%` (dùng 4h dự phòng). |
| **S12** | Có biểu đồ Gantt Mermaid (`crit` cho gói găng) và bảng `Schedule Baseline` cho 100% gói WBS | **Đạt** | `03_` (Mục 3 & 4): biểu đồ Gantt 5 section + bảng Baseline 22 gói khớp ngày `05/12/2026 – 11/02/2027`. |
| **S13** | Đã cập nhật `Start Date`, `Target Date` và nhãn `critical-path` lên GitHub Projects #8 và có ảnh chụp Roadmap | **Đạt** | Đã đồng bộ 100% `Start Date`/`Target Date` 22 Issues, 5 Milestones & nhãn `critical-path` (`#B60205`) cho 15 Issues găng trên Project #8; đã có ảnh `images/roadmap_baseline.png` nhúng trong `03_`. |
| **S14** | 100% thành viên (5/5) có ít nhất 01 commit `[task04]` từ tài khoản GitHub cá nhân | **Đạt** *(chốt khi PM push)* | BA (`40a71b0`, `6dbbb17`), Dev (`b112920`), TL (`981fb71`), QA (`79295ed`) & PM (`iam-mia` commit chốt cuối Task 04). |
| **S15** | Không commit lên `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác | **Đạt** | Toàn bộ tệp Task 04 nằm trong `nhom07-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/` trên nhánh `nhom07-66httt1`. |

---

## 3. Nhật Ký Đối Chiếu Cập Nhật GitHub Issues (`#1`–`#22`)

*(Đối chiếu từ `03_bieu_do_gantt_va_toi_uu_tien_do.md` Mục 4 và `02_mang_cong_viec_va_duong_gang_cpm.md` Mục 1 để PM cập nhật đồng bộ lên [GitHub Project #8](https://github.com/users/iam-mia/projects/8).)*

| Issue | Mã WBS | Start Date mới | Target Date mới | Gắn `critical-path`? | Link Issue |
| :-: | :-: | :---: | :---: | :---: | :--- |
| `#1` | `1.1` | `2026-12-05` | `2026-12-06` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/1 |
| `#2` | `1.2` | `2026-12-06` | `2026-12-08` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/2 |
| `#3` | `1.3` | `2026-12-08` | `2026-12-10` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/3 |
| `#4` | `1.4` | `2026-12-10` | `2026-12-11` | Không | https://github.com/iam-mia/project-qldacnttt/issues/4 |
| `#5` | `1.5` | `2026-12-11` | `2026-12-12` | Không | https://github.com/iam-mia/project-qldacnttt/issues/5 |
| `#6` | `1.6` | `2026-12-09` | `2026-12-10` | Không | https://github.com/iam-mia/project-qldacnttt/issues/6 |
| `#7` | `2.1` | `2026-12-13` | `2026-12-16` | Không | https://github.com/iam-mia/project-qldacnttt/issues/7 |
| `#8` | `2.2` | `2026-12-10` | `2026-12-14` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/8 |
| `#9` | `2.3` | `2026-12-12` | `2026-12-18` | Không *(Cận găng)* | https://github.com/iam-mia/project-qldacnttt/issues/9 |
| `#10` | `2.4` | `2026-12-13` | `2026-12-19` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/10 |
| `#11` | `2.5` | `2026-12-18` | `2026-12-23` | Không | https://github.com/iam-mia/project-qldacnttt/issues/11 |
| `#12` | `3.1` | `2026-12-17` | `2026-12-21` | Không *(Cận găng)* | https://github.com/iam-mia/project-qldacnttt/issues/12 |
| `#13` | `3.2` | `2026-12-20` | `2027-01-02` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/13 |
| `#14` | `3.3` | `2026-12-26` | `2027-01-09` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/14 |
| `#15` | `3.4` | `2027-01-08` | `2027-01-12` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/15 |
| `#16` | `4.1` | `2027-01-11` | `2027-01-19` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/16 |
| `#17` | `4.2` | `2027-01-18` | `2027-01-27` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/17 |
| `#18` | `4.3` | `2027-01-26` | `2027-01-29` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/18 |
| `#19` | `4.4` | `2027-01-28` | `2027-02-02` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/19 |
| `#20` | `5.1` | `2027-02-01` | `2027-02-04` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/20 |
| `#21` | `5.2` | `2027-02-03` | `2027-02-09` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/21 |
| `#22` | `5.3` | `2027-02-08` | `2027-02-11` | **Có** | https://github.com/iam-mia/project-qldacnttt/issues/22 |

---

## 4. Danh Sách Commit Cá Nhân (`[task04]`)

| STT | Thành viên | GitHub | Vai trò | Mã Commit SHA (`[task04]`) | Nội dung chính |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | Phùng Minh Anh | `iam-mia` | PM | `[Chờ PM điền SHA cuối]` | Cập nhật GitHub Project #8, chụp `roadmap_baseline.png`, cấu hình thiết bị PM & chốt `S13`, `S14` |
| 2 | Vũ Tuấn Khanh | `tuankhanh594` | BA | `40a71b0`, `6dbbb17` | Lập bảng quy đổi `E -> D`, mạng PDM 31 quan hệ (`01_`) & liên kết baseline 69 ngày |
| 3 | Đặng Xuân Minh | `XuanMinh833` | TL | `981fb71` | Tính CPM 22 gói, vẽ mạng PDM Mermaid, tính `Z-score` (`02_`) & bổ sung cấu hình thiết bị TL |
| 4 | Vũ Huy Hoàng | `HuyHoang5906` | Dev | `b112920` | Lập biểu đồ Gantt Mermaid, giả lập trễ 7 ngày & Schedule Baseline (`03_`), bổ sung cấu hình thiết bị Dev |
| 5 | Trần Thị Anh Thư | `ahnhtu22` | QA | `79295ed` | Rà soát chéo CPM/Mermaid, lập checklist `S01–S15` (`04_`) & bổ sung cấu hình thiết bị QA |
