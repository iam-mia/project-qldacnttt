# 05. Đánh giá đóng dự án và checklist F01–F12

**CSE392 · SmartOutfit · `nhom07-66httt1`**

**Phụ trách:** Vũ Huy Hoàng (`HuyHoang5906` – Dev) · [Issue #28](https://github.com/iam-mia/project-qldacnttt/issues/28) · [Project #8](https://github.com/users/iam-mia/projects/8)

> **Kết luận lúc 15:52 ngày 31/12/2026 (UTC+7): chưa đủ điều kiện đóng dự án.** GitHub ghi nhận **13/32 Issue đã đóng**: 12 hoàn thành và 1 không triển khai. Hai checklist Task 03–04 đều đạt 15/15, nhưng mới có **8/22 gói WBS** đóng. Kết quả rà soát hồ sơ không thay cho nghiệm thu ứng dụng.

## 1. Plan vs Actual

Đường cơ sở dùng để đối chiếu là [CR-03](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md) và [Tệp 01, mục 2–4](01_tong_hop_du_an_va_baseline.md). Số thực tế lấy từ lịch sử nhánh đến [af86429](https://github.com/iam-mia/project-qldacnttt/commit/af8642978ccd3ac2ac1f410ae80fc686af70eceb) (trước commit tạo Tệp 05) và [GitHub Issues](https://github.com/iam-mia/project-qldacnttt/issues?q=is%3Aissue) từ #1 đến #32, không tính pull request. EVM, chấm thầu và tình huống trễ 7 ngày là **giả lập**, không phải chi phí hoặc độ trễ đã phát sinh.

| Trục | Plan – Kế hoạch | Actual – Thực tế tại thời điểm đối chiếu | Chênh lệch và việc cần làm |
| :--- | :--- | :--- | :--- |
| Phạm vi | Nghiệm thu 22 gói WBS; quản lý riêng 1 yêu cầu thay đổi, 6 đầu ra cuối kỳ và 3 rủi ro. | Đóng **13/32 (40,63%)**; riêng WBS **8/22 (36,36%)**. | Còn **19 Issue mở**, gồm 14 gói WBS, 2 đầu ra cuối kỳ và 3 rủi ro. Không cộng #23 vào số tính năng hoàn thành. |
| Tiến độ | 69 ngày lịch, 05/12/2026–11/02/2027; hạn dự án 12/02/2027. | Tính đến 31/12, 8 trong 12 gói WBS đến hạn đã đóng. Hồ sơ Task 04 có ảnh Roadmap từ 25/12. | Còn 4 gói đến hạn chưa đóng: #7, #8, #11, #12. PM cần xác nhận đầu ra và cập nhật Issue trước khi dự báo lại ngày bàn giao. |
| Đóng góp | 5/5 thành viên có phần việc và ít nhất 1 commit cá nhân `[final]` cho #24–#28. | **5/5** đã đóng góp vào thư mục nhóm, **58 commit** không tính merge. Có 5 commit `[final]` của **4/5** thành viên tại mốc thống kê. | PM bổ sung SHA tạo Tệp 05 của Dev sau khi push. Số commit không quy đổi thành giờ công hay tỷ lệ điểm cá nhân. |
| Chất lượng | Đạt 15 tiêu chí Task 03, 15 tiêu chí Task 04 và 12 tiêu chí cuối kỳ. | [Task 03](../03-uoc-luong-nguon-luc/04_checklist_kiem_tra_uoc_luong.md): **15/15 (100%)**; [Task 04](../04-lich-bieu-va-duong-gang/04_checklist_kiem_tra_lich_bieu.md): **15/15 (100%)**; cuối kỳ: **8/12 (66,67%)** qua tự kiểm hồ sơ tại mục 4. | Bốn tiêu chí chờ chốt: F09, F10, F11, F12. Chỉ tính các dòng ghi **Đạt**. |

### 1.1. Phạm vi – đối soát đủ 32 Issue

| Nhóm Issue | Đã đóng | Còn mở | Đối chiếu trạng thái GitHub |
| :--- | ---: | ---: | :--- |
| [WBS #1–#22](../02-github-projects/02_bang_anh_xa_wbs_issues.md) | 8 | 14 | #1–#6 đóng ngày 09/12; #9 và #10 đóng ngày 16/12. #7, #8 và #11–#22 còn mở. |
| [Yêu cầu thay đổi #23](https://github.com/iam-mia/project-qldacnttt/issues/23) | 1 | 0 | Đóng ngày 16/12 với lý do `not_planned`: hoãn lấy GPS và thời tiết tự động. |
| [Hồ sơ cuối kỳ #24–#29](01_tong_hop_du_an_va_baseline.md) | 4 | 2 | #24, #25, #26 và [#27](https://github.com/iam-mia/project-qldacnttt/issues/27) đóng ngày 30/12. #28 và #29 còn mở tại thời điểm đối chiếu. |
| [Rủi ro mức cao #30–#32](02_chi_phi_evm_va_rui_ro.md) | 0 | 3 | Cả ba còn mở, có người phụ trách và nhãn `risk:high`. Có phương án ứng phó không đồng nghĩa rủi ro đã được xử lý. |
| **Tổng** | **13** | **19** | **32 Issue** = 12 `completed` + 1 `not_planned` + 19 `open`. |

### 1.2. Tiến độ – ngày kế hoạch và ngày có minh chứng

Task 01–04 là **bộ hồ sơ học phần**, không phải bốn giai đoạn phát triển M1–M4. Kho không ghi hạn nộp riêng cho từng bài thực hành. Bảng dùng mốc kết thúc M1 cho hồ sơ phạm vi và M2 cho nhóm hồ sơ lập kế hoạch theo [Schedule Baseline, mục 4](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md). Ngày commit là ngày có minh chứng; ngày đóng Issue lấy từ `closed_at` và quy về UTC+7.

| Giai đoạn | Kế hoạch đối chiếu | Ngày thực tế và căn cứ | Nhận xét |
| :--- | :--- | :--- | :--- |
| Task 01 – Phạm vi | 12/12/2026 (M1) | 08/12 có đủ bộ phạm vi với WBS `6286548`; **09/12/2026** đóng đủ #1–#6. | Đóng nhóm Issue sớm 3 ngày. Bản đồng bộ CR-03 ngày 23/12 (`ab3fc14`) là lần cập nhật sau đó. |
| Task 02 – GitHub Projects | 23/12/2026 (M2) | **16/12/2026** có 4 [ảnh minh chứng](../02-github-projects/01_cau_hinh_github_project.md) (`a80c20a`) và cập nhật ánh xạ (`5dec0fa`); 23/12 đồng bộ CR-03 (`6af4140`). | Bản cập nhật khớp mốc M2. Không suy ra cả 22 Issue đã hoàn thành. |
| Task 03 – Nguồn lực | 23/12/2026 (M2) | **23/12/2026** chốt PERT 338 giờ và checklist C01–C15 (`6af4140`); **25/12** đủ cấu hình thiết bị 5/5 (`e357ef4`). | Phần ước lượng đúng mốc; cấu hình cuối bổ sung sau 2 ngày. |
| Task 04 – Lịch và đường găng | 23/12/2026 (M2) | **23/12** có PDM, Gantt, CPM và rà soát QA (`40a71b0`, `b112920`, `981fb71`, `79295ed`); **25/12/2026** PM bổ sung [ảnh Roadmap cơ sở](../04-lich-bieu-va-duong-gang/images/roadmap_baseline.png) và chốt S13–S15 (`e357ef4`). | Lịch có đúng mốc; bộ minh chứng hoàn tất sau mốc đối chiếu 2 ngày. |
| Đồ án cuối kỳ | [Tệp 01, mục 4](01_tong_hop_du_an_va_baseline.md): #24–#27 lần lượt đến hạn 05/01, 12/01, 18/01, 24/01/2027; #28 ngày 04/02 và #29 ngày 11/02/2027. | **30/12/2026:** đóng #24–#27, đạt 4/6 đầu ra. **Chưa có ngày hoàn tất** vì #28 và #29 còn mở tại mốc thống kê. | [Milestone M_FINAL](https://github.com/iam-mia/project-qldacnttt/milestone/6) có `due_on` 10/02/2027, sớm hơn lịch #29 một ngày. PM cần thống nhất hai mốc trước khi khóa hồ sơ. |

**Ưu tiên xử lý:** căn cứ Target Date, [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) đến hạn 14/12, [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) 16/12, [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) 21/12 và [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) 23/12. BA và PM kiểm tra #8 trước vì đây là gói găng; TL kiểm tra lô ảnh sạch của #12 vì gói này chỉ có một ngày dự trữ. Issue mở cho thấy thiếu xác nhận trên GitHub, chưa đủ để kết luận sản phẩm trễ từng ấy ngày.

## 2. Đóng góp của 5/5 thành viên

Đếm mỗi commit một lần trong `nhom07-66httt1/`, không cộng trùng khi một commit sửa nhiều Task. Gộp hai tên tác giả `Vũ Huy Hoàng` và `HuyHoang5906` theo cùng email Git; `Miawith1i` là tên tác giả Git của PM `iam-mia`. Cột SHA cuối kỳ chỉ ghi commit có nhãn `[final]` đã có trong `git log`.

| Họ tên | GitHub / vai trò | Số commit | Phần việc có minh chứng | Issue cuối kỳ | Commit SHA `[final]` |
| :--- | :--- | ---: | :--- | :---: | :--- |
| Phùng Minh Anh | `iam-mia` · PM | 14 | Khởi tạo nhóm, Project #8, đồng bộ CR-03, chốt Roadmap (`e357ef4`); Charter và 3 baseline. | [#24](https://github.com/iam-mia/project-qldacnttt/issues/24) | [b84abf0](https://github.com/iam-mia/project-qldacnttt/commit/b84abf00e6dbbe68340dab6597b5f671672ab0ff) |
| Đặng Xuân Minh | `XuanMinh833` · TL | 10 | WBS, ERD/API, CPM (`981fb71`); dự toán BAC, phân bổ PV, EVM và 10 rủi ro. | [#25](https://github.com/iam-mia/project-qldacnttt/issues/25) | [e1bee7e](https://github.com/iam-mia/project-qldacnttt/commit/e1bee7ea7c4f2c451b3093175eb36239d80f1b52) |
| Trần Thị Anh Thư | `ahnhtu22` · QA | 6 | RACI, PERT, kiểm tra lịch (`79295ed`); kế hoạch QA/QC, nhật ký review và truyền thông. | [#26](https://github.com/iam-mia/project-qldacnttt/issues/26) | [58db656](https://github.com/iam-mia/project-qldacnttt/commit/58db65684cb149e1ae08dc15511b8859835a44b5) |
| Vũ Tuấn Khanh | `tuankhanh594` · BA | 22 | Đặc tả nghiệp vụ (`63ae5a1`), dữ liệu, Skill Gap và mạng PDM (`40a71b0`); lập [hồ sơ mời thầu và chấm 3 nhà thầu](04_ho_so_goi_thau_rut_gon.md). | [#27](https://github.com/iam-mia/project-qldacnttt/issues/27) | [e220c11](https://github.com/iam-mia/project-qldacnttt/commit/e220c11be19aae4f5dd2fdd815941e0c17280e05) (hồ sơ), [af86429](https://github.com/iam-mia/project-qldacnttt/commit/af8642978ccd3ac2ac1f410ae80fc686af70eceb) (định dạng công thức) |
| Vũ Huy Hoàng | `HuyHoang5906` · Dev | 6 | Tuyên bố phạm vi (`29065fa`), hạ tầng (`6872765`), Gantt và mô phỏng trễ (`b112920`); lập Plan vs Actual, bài học và checklist trong Tệp 05. | [#28](https://github.com/iam-mia/project-qldacnttt/issues/28) | PM chốt SHA tạo Tệp 05 từ [lịch sử tệp](https://github.com/iam-mia/project-qldacnttt/commits/nhom07-66httt1/nhom07-66httt1/projects/01-nckh/05-do-an-cuoi-ky/05_danh_gia_dong_du_an_va_checklist.md) sau khi push. |
| **Tổng** | **5/5 thành viên** | **58** | **Chỉ tính lịch sử đến `af86429`, chưa tính commit tạo Tệp 05.** | **5 Issue** | **4/5 thành viên có SHA tại mốc này** |

Hai lệnh đầu tái hiện số liệu tại mốc đối chiếu. Lệnh cuối lấy SHA tạo Tệp 05 trên nhánh nhóm để PM điền vào F11 sau khi Dev push:

```bash
git shortlog -sn --no-merges af86429 -- nhom07-66httt1/
git log --no-merges --format="%h %as %an %s" --fixed-strings --grep="[final]" af86429 -- nhom07-66httt1/projects/01-nckh/05-do-an-cuoi-ky/
git log -1 --diff-filter=A --format="%H %an %s" -- nhom07-66httt1/projects/01-nckh/05-do-an-cuoi-ky/05_danh_gia_dong_du_an_va_checklist.md
```

## 3. Lessons Learned – Bài học kinh nghiệm

### 3.1. Ba điểm làm tốt

| Việc đã làm | Giá trị và minh chứng |
| :--- | :--- |
| Ghi lại lý do thay đổi đường cơ sở | [Nhật ký CR](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md) cho phép truy từ kế hoạch Web 5 tuần qua CR-02 đến CR-03 ngày 23/12. Nhóm cập nhật lên 10 tuần, 338 giờ, React Native/Expo, PostgreSQL 15 và AI/ML trên Cloud mà vẫn giữ 22 mã WBS. |
| Phân công theo thiết bị thật | [Bảng thiết bị, mục 4.1](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md) ghi nhận laptop TL chỉ có **4 GB RAM**. Kế hoạch đưa huấn luyện lên Colab/Kaggle, dành máy cá nhân cho API và Expo Go, giúp tách yêu cầu GPU khỏi cấu hình laptop. |
| Kiểm tra phương án phục hồi trước khi có sự cố | [Kịch bản gói 3.3](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) lượng hóa tác động trễ 7 ngày: 69 → 76 ngày, Z từ +0,19 xuống −1,14, xác suất kịp hạn 57,52% → 12,71%. Nhóm có phương án thu hồi 3 ngày bằng làm song song và 4 ngày bằng hỗ trợ kiểm thử. |

### 3.2. Hạn chế và hành động cải tiến

| Hạn chế quan sát được | Hành động cụ thể | Người phụ trách và cách xác nhận |
| :--- | :--- | :--- |
| Sau CR-03, mô tả #7 vẫn nêu 5 tuần, #8 và #11 còn nhắc đến Web. | Khi duyệt CR, lập danh sách WBS, Issue, đặc tả và test case bị ảnh hưởng. Cập nhật cả nội dung Issue, không chỉ tiêu đề và nhãn. | PM và BA đối chiếu với QA trước khi đóng #7, #8, #11; ghi liên kết bản sửa vào từng Issue. |
| Phụ thuộc GPU miễn phí; laptop TL không thể huấn luyện thay thế nếu Colab mất phiên. | Lưu checkpoint sau mỗi epoch, ghi phiên bản dữ liệu và thử khôi phục trên Kaggle trước lượt huấn luyện dài. | TL ghi kết quả khôi phục và số epoch tiếp tục được tại [#31](https://github.com/iam-mia/project-qldacnttt/issues/31). Chỉ đề xuất trả phí khi cả hai nguồn miễn phí không đáp ứng. |
| Gói `3.3` có `σ_D = 2,72 ngày`; sai trường `image_url` có thể khiến Mobile phải kiểm thử lại. | Chốt hợp đồng API và JSON mẫu trước khi ghép. TL hỗ trợ component trong 8 giờ đã phân bổ; QA dùng 4 giờ dự phòng để kiểm tra hai bản dựng Expo Go trên Android/iOS. | Dev và QA đính kèm kết quả tải ảnh → hiển thị tủ đồ → nhận gợi ý với API thật vào [#30](https://github.com/iam-mia/project-qldacnttt/issues/30) trước tích hợp `3.4`. |
| Mốc cuối kỳ trên GitHub và Tệp 01 chênh một ngày, gần kỳ nghỉ Tết. | Thống nhất hạn khóa kho, chuyển phần khung báo cáo lên tuần 7–8 và phân công người dự phòng. | PM cập nhật [#32](https://github.com/iam-mia/project-qldacnttt/issues/32), đối chiếu lại lịch #29 và xác nhận lịch trực trước tuần 9. |

## 4. Checklist tự kiểm F01–F12

Đối chiếu đầu ra của [#24–#29](01_tong_hop_du_an_va_baseline.md) với tài liệu hiện có. **Đạt** là đã có minh chứng cho tiêu chí hồ sơ; **Chờ** không tính vào số đạt. Đây là kết quả tự kiểm tại thời điểm lập báo cáo, không phải biên bản nghiệm thu cuối cùng của PM hoặc giảng viên.

| Mã | Tiêu chí kiểm tra | Đạt? | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :---: | :--- |
| F01 | Project Charter nêu bài toán, mục tiêu SMART, ràng buộc và phân công. | Đạt | [Tệp 01, mục 1–1.1](01_tong_hop_du_an_va_baseline.md): 3 nhóm mục tiêu, 5 thành viên, giới hạn thời gian, chi phí và phạm vi. |
| F02 | Khóa và truy vết 3 baseline, có nhật ký sửa Task 01–04. | Đạt | [Tệp 01, mục 2–3](01_tong_hop_du_an_va_baseline.md): 22 gói, 338 giờ, 69 ngày; các SHA sửa lỗi và [lịch 22 gói](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md). |
| F03 | Có dự toán, phân bổ PV và EVM tại mốc giả lập 50%. | Đạt | [Tệp 02, mục 1–3](02_chi_phi_evm_va_rui_ro.md): dự phòng chi phí 10%, tổng PV của 5 mốc = BAC = 70.312.000 VNĐ; đủ SV, CV, SPI, CPI, EAC, VAC và 2 hành động điều chỉnh. |
| F04 | Sổ rủi ro có điểm, chủ sở hữu, chiến lược và Issue theo dõi. | Đạt | [Tệp 02, mục 4](02_chi_phi_evm_va_rui_ro.md): 10 rủi ro, ba mức cao liên kết [#30](https://github.com/iam-mia/project-qldacnttt/issues/30), [#31](https://github.com/iam-mia/project-qldacnttt/issues/31), [#32](https://github.com/iam-mia/project-qldacnttt/issues/32). |
| F05 | Kế hoạch QA/QC có chỉ tiêu đo được, DoD và nhật ký review. | Đạt | [Tệp 03, phần 1](03_chat_luong_va_truyen_thong.md): 5 chỉ tiêu ISO/IEC 25010, 5 điều kiện DoD, 8 dòng QC-01–QC-08. |
| F06 | Phân tích kênh liên lạc, bên liên quan, ma trận truyền thông và đủ 2 biên bản họp. | Đạt | [Tệp 03, mục 2.1–2.4](03_chat_luong_va_truyen_thong.md): 10 kênh nội bộ, 15 khi tính GVHD; 2 biên bản đề ngày 28 và 30/12. Chỉ xác nhận đủ hồ sơ: commit `58db656` lúc 13:14 có trước giờ họp 19:30 ngày 30/12, nên QA cần đối chiếu biên bản thứ hai với nội dung họp thực tế. |
| F07 | Hồ sơ mời thầu rút gọn và chấm 3 nhà thầu. | Đạt | [Tệp 04, mục 1.1–1.4 và 2.1–2.4](04_ho_so_goi_thau_rut_gon.md): đủ 4 phần; cả 3 giá đều dưới trần 70.312.000 VNĐ. Loại NT-A vì 68 < 75 điểm kỹ thuật. Với trọng số 30% kỹ thuật + 70% giá, NT-B đạt 97,00 điểm (65.000.000 VNĐ), NT-C đạt 90,80 điểm. |
| F08 | Plan vs Actual đủ 4 trục, có ít nhất 3 điểm tốt và 3 hạn chế kèm cải tiến. | Đạt | Tệp 05, mục 1–3: 32 Issue, mốc từng Task, số commit 5 thành viên, 3 điểm tốt và 4 hành động cải tiến. |
| F09 | GitHub Projects có Board và Roadmap cuối kỳ phản ánh trạng thái thực tế. | Chờ | PM bổ sung `images/board_final.png` và `images/roadmap_final.png` theo [#29](https://github.com/iam-mia/project-qldacnttt/issues/29) sau khi đồng bộ [Project #8](https://github.com/users/iam-mia/projects/8). Không dùng lại ảnh baseline Task 04. |
| F10 | Có slide bảo vệ và kịch bản trình bày đúng thời lượng. | Chờ | PM xuất `slide_bao_ve_cuoi_ky.pdf` theo [#29](https://github.com/iam-mia/project-qldacnttt/issues/29), kiểm tra 12–15 slide và diễn tập 10–12 phút. |
| F11 | 5/5 người có phần việc, username, Issue và SHA `[final]` cá nhân. | Chờ | Mục 2 đã có 5 thành viên, 4 người có SHA trước khi tạo Tệp 05. PM lấy SHA của #28 bằng lệnh cuối ở mục 2, cập nhật tổng commit và chốt SHA bản nộp sau khi bổ sung `board_final.png`, `roadmap_final.png` và `slide_bao_ve_cuoi_ky.pdf`. |
| F12 | Rà soát gói nộp, đúng nhánh, đúng thư mục và không có tệp rác. | Chờ | PM và QA kiểm tra 5 tệp, ảnh, PDF, liên kết và lịch sử Git theo [#29](https://github.com/iam-mia/project-qldacnttt/issues/29) trước giờ khóa kho 24 giờ; ghi kết quả kiểm tra và SHA bản nộp. |

**Điều kiện chốt:** PM bổ sung SHA của Dev, ảnh và slide theo [#29](https://github.com/iam-mia/project-qldacnttt/issues/29). QA đối chiếu biên bản, cập nhật trạng thái Issue và đếm lại các dòng đạt trước khi nộp. Với mỗi Issue còn mở, ghi rõ người tiếp nhận và hạn xử lý thay vì đánh dấu hoàn thành toàn bộ dự án.
