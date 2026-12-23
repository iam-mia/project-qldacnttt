# 01. Quy Đổi Nỗ Lực Sang Thời Lượng Và Mạng Quan Hệ Phụ Thuộc PDM

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 04 – Lịch biểu và đường găng (Bước 1 & Bước 2)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Vũ Tuấn Khanh (`tuankhanh594` – BA) · **Phiên bản:** 1.0 · **Ngày:** 23/12/2026  
> **Đầu vào từ Task 01–03:** `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` (R và Backup), `01_co_cau_va_nang_luc_nguon_luc.md` (quỹ giờ), `02_bang_uoc_luong_pert_wbs.md` (`E`), `02_bang_anh_xa_wbs_issues.md` (`#1`–`#22`).

**Kết quả chính:**
- Đã quy đổi đủ **22/22 gói**, tổng `E = 338.00h`. Không gói nào bị xoá hay chia cho 8 giờ/ngày.
- Mạng PDM có **31 quan hệ**, không có vòng lặp, không có nút mồ côi.
- Tính nhanh lượt đi: mạng dài **66 ngày**, trong hạn 70 ngày (dư 4 ngày), **với điều kiện** người Backup tham gia làm thật và chưa xét quá tải do làm song song (Mục 5).

---

## 1. Khung Lịch Dự Án Và Quỹ Giờ Khả Dụng

### 1.1. Mốc thời gian
- **Ngày 0:** `2026-12-05` (Thứ Bảy) · **Hạn chót:** `2027-02-12` (Thứ Sáu) · **Tổng:** 10 tuần = **70 ngày lịch**.
- Mỗi tuần dự án chạy từ Thứ Bảy đến Thứ Sáu. Thời lượng, Lead và Lag đều tính bằng **ngày lịch**.

### 1.2. Quỹ giờ khả dụng mỗi tuần (Task 03, `Focus Factor = 0.75`)

| Thành viên | Vai trò | Giờ rảnh/tuần | Khả dụng/tuần (`h`) |
| :--- | :-: | -: | -: |
| Phùng Minh Anh | PM | 12.0 | **9.00** |
| Vũ Tuấn Khanh | BA | 11.0 | **8.25** |
| Đặng Xuân Minh | TL | 12.0 | **9.00** |
| Vũ Huy Hoàng | Dev | 12.0 | **9.00** |
| Trần Thị Anh Thư | QA | 10.0 | **7.50** |
| **Toàn nhóm** | | **57.0** | **42.75** |

### 1.3. Lịch 10 tuần và các tuần bận/thi

| Tuần | Từ – đến | Quỹ giờ nhóm | Đánh dấu |
| :-: | :-: | -: | :--- |
| T1 | 05/12 – 11/12 | 42.75h | Bình thường |
| T2 | 12/12 – 18/12 | 42.75h | Bình thường |
| T3 | 19/12 – 25/12 | 42.75h | Bình thường |
| T4 | 26/12 – 01/01 | 40.39h | **BA thi 26/12 và 29/12**; nghỉ Tết Dương lịch 01/01 |
| T5 | 02/01 – 08/01 | 42.75h | Bình thường |
| T6 | 09/01 – 15/01 | 42.75h | Bình thường |
| T7 | 16/01 – 22/01 | 42.75h | Bình thường |
| T8 | 23/01 – 29/01 | 42.75h | Bình thường |
| T9 | 30/01 – 05/02 | 42.75h | Giáp Tết Nguyên đán (30 Tết là 05/02) |
| T10 | 06/02 – 12/02 | 42.75h | **Tết Nguyên đán** (mùng 1 là 06/02). Chưa trừ giờ, cần cả nhóm xác nhận |

**Giảm công suất tuần thi của BA:** hai ngày thi không làm dự án, nên quỹ T4 còn `8.25 × 5/7 = 5.89h`.

Lịch thi của PM, TL, Dev và QA **chưa có trong hồ sơ nhóm**, nên bảng trên chưa trừ. Ai có lịch thi cần báo để tính lại theo Mục 2.4.

---

## 2. Bước 1 – Quy Đổi Effort (`E`) Sang Duration (`D`)

### 2.1. Công thức

$$D_{\text{tuần}} = \frac{E_{\text{gói}}}{\sum h_{\text{TV gói}}} \qquad D_{\text{ngày}} = \left\lceil \frac{E_{\text{gói}}}{\sum h_{\text{TV gói}}} \times 7 \right\rceil$$

- `E`: nỗ lực kỳ vọng PERT (giờ công), lấy từ Task 03.
- `Σh_TV_gói`: tổng giờ khả dụng mỗi tuần của những người làm gói, gồm **người thực hiện (R) và người Backup (B)** theo ma trận RACI.
- Luôn làm tròn lên, vì phần ngày lẻ vẫn chiếm một ngày trên lịch.

### 2.2. Ví dụ mẫu: gói `2.2`, `E = 12.00h`

1. Người làm: BA (R, `8.25h`) và PM (Backup, `9.00h`), nên `Σh = 17.25h/tuần`.
2. Đổi ra tuần: `12.00 / 17.25 = 0.696` tuần.
3. Đổi ra ngày: `0.696 × 7 = 4.87`, làm tròn lên thành **`D = 5` ngày lịch**.

**Vì sao không chia cho 8 giờ/ngày?** Lấy `12 / 8 = 1.5` rồi kết luận 2 ngày là sai. Phép chia đó coi thành viên là nhân sự toàn thời gian 40 giờ/tuần. Thực tế mỗi người chỉ có 7.50–9.00 giờ/tuần cho dự án vì còn học chính khoá và thi. Hai người cộng lại được 17.25 giờ/tuần, tức khoảng 2.5 giờ mỗi ngày lịch.

### 2.3. Bảng quy đổi 22 gói

Cột cuối là thời lượng nếu Backup không tham gia, dùng để đối chiếu.

| WBS | Issue | Gói công việc | `E` (h) | Người làm (R + B) | `Σh` (h/tuần) | `E/Σh × 7` | **`D` (ngày)** | `D` nếu chỉ có R |
| :-: | :-: | :--- | -: | :--- | -: | -: | -: | -: |
| `1.1` | [#1](https://github.com/iam-mia/project-qldacnttt/issues/1) | Khởi tạo dự án, `danhsachnhom.md`, nhánh/thư mục nhóm | 4.00 | PM + TL (B) | 18.00 | 1.56 | **2** | 4 |
| `1.2` | [#2](https://github.com/iam-mia/project-qldacnttt/issues/2) | Bối cảnh, mục tiêu SMART & các bên liên quan (`01`) | 5.00 | BA + PM (B) | 17.25 | 2.03 | **3** | 5 |
| `1.3` | [#3](https://github.com/iam-mia/project-qldacnttt/issues/3) | Tuyên bố phạm vi & tiêu chí nghiệm thu (`02`) | 6.00 | Dev + PM (B) | 18.00 | 2.33 | **3** | 5 |
| `1.4` | [#4](https://github.com/iam-mia/project-qldacnttt/issues/4) | WBS 3 cấp & Từ điển WBS (`03`) | 5.00 | TL + PM (B) | 18.00 | 1.94 | **2** | 4 |
| `1.5` | [#5](https://github.com/iam-mia/project-qldacnttt/issues/5) | Ma trận RACI & kiểm soát phạm vi (`04`) | 4.00 | QA + PM (B) | 16.50 | 1.70 | **2** | 4 |
| `1.6` | [#6](https://github.com/iam-mia/project-qldacnttt/issues/6) | Quy trình kiểm soát thay đổi & Change Log (`05`) | 4.00 | PM + TL (B) | 18.00 | 1.56 | **2** | 4 |
| `2.1` | [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) | Kế hoạch tiến độ 10 tuần, Sổ rủi ro & lịch họp | 10.00 | PM + TL (B) | 18.00 | 3.89 | **4** | 8 |
| `2.2` | [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) | Đặc tả nghiệp vụ & bảng khảo sát người dùng | 12.00 | BA + PM (B) | 17.25 | 4.87 | **5** | 11 |
| `2.3` | [#9](https://github.com/iam-mia/project-qldacnttt/issues/9) | Kiến trúc, ERD PostgreSQL 15, Cloud Storage & API | 16.00 | TL + Dev (B) | 18.00 | 6.22 | **7** | 13 |
| `2.4` | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | Đặc tả hệ thống Hybrid (Rule-based + AI/ML) | 16.00 | TL + Dev (B) | 18.00 | 6.22 | **7** | 13 |
| `2.5` | [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) | Test Plan & bộ Test Cases | 12.00 | QA + PM (B) | 16.50 | 5.09 | **6** | 12 |
| `3.1` | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | Script PostgreSQL; thu thập, làm sạch, gán nhãn dữ liệu | 24.00 | BA, TL, Dev + QA (B) | 33.75 | 4.98 | **5** | 7 |
| `3.2` | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | Huấn luyện AI/ML trên Cloud & Backend FastAPI | 36.00 | TL, Dev | 18.00 | 14.00 | **14** | 14 |
| `3.3` | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | Mobile App React Native/Expo & kết nối API | 38.00 | Dev, TL | 18.00 | 14.78 | **15** | 15 |
| `3.4` | [#15](https://github.com/iam-mia/project-qldacnttt/issues/15) | Tích hợp, kiểm thử tích hợp & họp rủi ro | 16.00 | QA, PM + BA (B) | 24.75 | 4.53 | **5** | 7 |
| `4.1` | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | Phản hồi Thích/Không thích, cá nhân hoá, lịch sử mặc | 21.00 | Dev, TL | 18.00 | 8.17 | **9** | 9 |
| `4.2` | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | Kiểm thử toàn diện, hiệu năng `<= 3s` & Test Report | 22.00 | QA + PM (B) | 16.50 | 9.33 | **10** | 21 |
| `4.3` | [#18](https://github.com/iam-mia/project-qldacnttt/issues/18) | Kiểm thử hồi quy, sửa lỗi & viết lại tài liệu | 18.00 | PM, Dev, QA + TL (B) | 34.50 | 3.65 | **4** | 5 |
| `4.4` | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | Thực nghiệm `>= 10` người dùng & thu thập số liệu | 18.00 | BA, QA + PM (B) | 24.75 | 5.09 | **6** | 8 |
| `5.1` | [#20](https://github.com/iam-mia/project-qldacnttt/issues/20) | Phân tích số liệu `MT3`–`MT5` & báo cáo thử nghiệm | 14.00 | BA, QA + PM (B) | 24.75 | 3.96 | **4** | 7 |
| `5.2` | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | Báo cáo NCKH, slide & kịch bản bảo vệ | 23.00 | PM, BA + QA (B) | 24.75 | 6.51 | **7** | 10 |
| `5.3` | [#22](https://github.com/iam-mia/project-qldacnttt/issues/22) | Rà soát Git/GitHub, kiểm tra chéo & bàn giao | 14.00 | PM + TL (B), QA (B) | 25.50 | 3.84 | **4** | 11 |
| | | **Tổng** | **338.00** | | | | | |

*Không cộng cột `D`, vì nhiều gói chạy song song. Độ dài dự án phải tính qua mạng ở Bước 2.*

**Ghi chú về người làm:** ở `3.2` và `4.1`, Dev vừa là R vừa là B nên chỉ tính một lần. Ở `3.3`, TL đã nằm trong Assignees của Issue `#14`. Ở `4.3`, TL là `A/B` trong RACI nên tính là Backup.

### 2.4. Kiểm tra trùng tuần thi

Theo lượt đi ở Mục 4.3, T4 (26/12 – 01/01) chỉ có `3.2` và `3.3`, do TL và Dev làm. BA không có gói nào trong tuần này, nên **`D` ở bảng trên không phải giãn**.

Nếu tiến độ thực tế trễ làm gói của BA rơi trọn vào T4, dùng thời lượng đã giãn sau:

| WBS | `Σh` bình thường | `Σh` tuần thi | `D` bình thường | `D` tuần thi |
| :-: | -: | -: | -: | -: |
| `2.2` | 17.25 | 14.89 | 5 | **6** |
| `3.1` | 33.75 | 31.39 | 5 | **6** |

---

## 3. Bước 2 – Bảng Quan Hệ Phụ Thuộc PDM

**Quy ước:**
- `FS`: gói trước xong thì gói sau mới bắt đầu. `SS`: gói sau bắt đầu sau khi gói trước bắt đầu. `FF`: gói sau kết thúc sau khi gói trước kết thúc.
- `-nd` là **Lead** (gối sớm n ngày). `+nd` là **Lag** (chờ thêm n ngày).

### 3.1. Tổng hợp theo gói

| WBS | Issue | `D` | Gói đứng trước (Predecessors) | Gói đứng sau (Successors) |
| :-: | :-: | -: | :--- | :--- |
| `1.1` | #1 | 2 | Không có (nút bắt đầu) | `1.2` FS-1d |
| `1.2` | #2 | 3 | `1.1` FS-1d | `1.3` FS-1d, `2.2` FS |
| `1.3` | #3 | 3 | `1.2` FS-1d | `1.4` FS-1d, `1.6` SS+1d, `2.2` SS+2d |
| `1.4` | #4 | 2 | `1.3` FS-1d | `1.5` FS-1d, `2.1` FS |
| `1.5` | #5 | 2 | `1.4` FS-1d | `2.1` FS |
| `1.6` | #6 | 2 | `1.3` SS+1d | `2.1` FS |
| `2.1` | #7 | 4 | `1.4` FS, `1.5` FS, `1.6` FS | `3.4` FS |
| `2.2` | #8 | 5 | `1.2` FS, `1.3` SS+2d | `2.3` SS+2d, `2.4` SS+3d, `2.5` FS-2d |
| `2.3` | #9 | 7 | `2.2` SS+2d | `3.1` FS-2d, `3.2` FS, `3.3` FS |
| `2.4` | #10 | 7 | `2.2` SS+3d | `2.5` FS-2d, `3.2` FS |
| `2.5` | #11 | 6 | `2.2` FS-2d, `2.4` FS-2d | `4.2` FS |
| `3.1` | #12 | 5 | `2.3` FS-2d | `3.2` SS+2d |
| `3.2` | #13 | 14 | `2.3` FS, `2.4` FS, `3.1` SS+2d | `3.3` SS+3d, `3.4` FS-2d |
| `3.3` | #14 | 15 | `2.3` FS, `3.2` SS+3d | `3.4` FS-2d |
| `3.4` | #15 | 5 | `2.1` FS, `3.2` FS-2d, `3.3` FS-2d | `4.1` FS-2d |
| `4.1` | #16 | 9 | `3.4` FS-2d | `4.2` FS-2d |
| `4.2` | #17 | 10 | `2.5` FS, `4.1` FS-2d | `4.3` FF+2d |
| `4.3` | #18 | 4 | `4.2` FF+2d | `4.4` FS-2d |
| `4.4` | #19 | 6 | `4.3` FS-2d | `5.1` FS-2d |
| `5.1` | #20 | 4 | `4.4` FS-2d | `5.2` SS+2d |
| `5.2` | #21 | 7 | `5.1` SS+2d | `5.3` FS-2d |
| `5.3` | #22 | 4 | `5.2` FS-2d | Không có (nút kết thúc) |

### 3.2. Lý do kỹ thuật của từng quan hệ

| # | Trước | Sau | Quan hệ | Lead/Lag | Lý do phụ thuộc |
| -: | :-: | :-: | :-: | :-: | :--- |
| 1 | `1.1` | `1.2` | FS | Lead 1 ngày | Cần có nhánh và thư mục nhóm để lưu tệp `01`. Ngày cuối của `1.1` chỉ còn hoàn thiện danh sách thành viên, không ảnh hưởng việc nghiên cứu bối cảnh. |
| 2 | `1.2` | `1.3` | FS | Lead 1 ngày | Phạm vi phải suy ra từ mục tiêu SMART. Khi `MT1`–`MT6` đã chốt, phần rà câu chữ cuối của `01` không làm đổi danh mục Deliverables. |
| 3 | `1.3` | `1.4` | FS | Lead 1 ngày | WBS phân rã từ Deliverables `SP1`–`SP5`. Ngày cuối của `1.3` là rà tiêu chí nghiệm thu, còn danh mục sản phẩm đã ổn định. |
| 4 | `1.4` | `1.5` | FS | Lead 1 ngày | Dòng của ma trận RACI chính là các gói WBS. Khi đã có đủ 22 mã gói thì gán vai trò được, không cần chờ viết xong Từ điển WBS. |
| 5 | `1.3` | `1.6` | SS | Lag 1 ngày | Quy trình CR cần ranh giới In/Out-of-Scope để phân loại thay đổi. Ranh giới này có bản nháp sau 1 ngày đầu của `1.3`. |
| 6 | `1.4` | `2.1` | FS | 0 | Lịch và Gantt lập trên đúng 22 gói WBS đã chốt. Thiếu WBS thì không có danh sách hoạt động. |
| 7 | `1.5` | `2.1` | FS | 0 | Cần RACI để biết ai làm gói nào, từ đó tính `Σh` và cân tải. |
| 8 | `1.6` | `2.1` | FS | 0 | Kế hoạch tiến độ là đường cơ sở. Phải có quy trình thay đổi trước khi chốt đường cơ sở. |
| 9 | `1.2` | `2.2` | FS | 0 | Luồng nghiệp vụ và câu hỏi khảo sát bám theo mục tiêu SMART và nhóm người dùng đã chốt ở `01`. |
| 10 | `1.3` | `2.2` | SS | Lag 2 ngày | Chỉ đặc tả chức năng In-Scope. Danh mục In/Out-of-Scope có sau khoảng 2 ngày đầu của `1.3`, đủ để bắt đầu đặc tả. |
| 11 | `2.2` | `2.3` | SS | Lag 2 ngày | Sau 2 ngày, luồng tủ đồ và thuộc tính món đồ đã có bản nháp. Tech Lead dựng được thực thể ERD và nhóm API trước, rồi cập nhật theo các luồng còn lại. |
| 12 | `2.2` | `2.4` | SS | Lag 3 ngày | Bộ luật cần danh mục thời tiết, dịp mặc và thuộc tính món đồ. Phần này viết sau luồng tủ đồ nên trễ hơn `2.3` một ngày. |
| 13 | `2.2` | `2.5` | FS | Lead 2 ngày | Test Case viết theo tiêu chí chấp nhận của từng luồng. Hai ngày cuối của `2.2` chỉ hoàn thiện phiếu khảo sát, không ảnh hưởng Test Case. |
| 14 | `2.4` | `2.5` | FS | Lead 2 ngày | 15 kịch bản gợi ý cần Hard Rules làm kết quả mong đợi. Hai ngày cuối của `2.4` là tinh chỉnh trọng số, không đổi luật cứng. |
| 15 | `2.3` | `3.1` | FS | Lead 2 ngày | Script tạo bảng và quy ước nhãn dựa trên ERD. ERD 5 bảng ổn định trước, hai ngày cuối của `2.3` dành cho đặc tả API. |
| 16 | `2.3` | `3.2` | FS | 0 | Backend cần hợp đồng API và ERD đã khoá. Đổi schema giữa chừng phải sửa lại cả 12 endpoint. |
| 17 | `2.4` | `3.2` | FS | 0 | Huấn luyện cần bộ 3 nhóm nhãn, kiến trúc mô hình và hàm xếp hạng đã chốt. Đổi nhãn thì phải train lại từ đầu. |
| 18 | `3.1` | `3.2` | SS | Lag 2 ngày | Sau 2 ngày có lô ảnh sạch đầu tiên, đủ để chạy thử pipeline trên Colab. Các lô sau nạp dần. |
| 19 | `2.3` | `3.3` | FS | 0 | Màn hình Mobile gọi API theo request/response đã đặc tả. Có hợp đồng API thì dùng được dữ liệu giả khi Backend chưa xong. |
| 20 | `3.2` | `3.3` | SS | Lag 3 ngày | Sau 3 ngày có khung FastAPI và API tủ đồ trên Swagger, đủ để Mobile nối thử API thật thay cho dữ liệu giả. |
| 21 | `2.1` | `3.4` | FS | 0 | Gói `3.4` gồm họp định kỳ và xử lý rủi ro, nên cần lịch họp và Sổ rủi ro từ `2.1`. |
| 22 | `3.2` | `3.4` | FS | Lead 2 ngày | Hai ngày cuối của `3.2` là tối ưu mô hình và xuất ONNX. Các endpoint đã chạy nên ghép hệ thống được. |
| 23 | `3.3` | `3.4` | FS | Lead 2 ngày | Hai ngày cuối của `3.3` là chỉnh giao diện. Luồng lõi đã gọi được API nên bắt đầu kiểm thử E2E được. |
| 24 | `3.4` | `4.1` | FS | Lead 2 ngày | Phản hồi và lịch sử mặc gắn vào luồng gợi ý đã thông suốt E2E. Hai ngày cuối của `3.4` là họp rủi ro và viết biên bản. |
| 25 | `2.5` | `4.2` | FS | 0 | Không thể chạy kiểm thử toàn diện khi chưa có Test Plan và 35 Test Case đã duyệt. |
| 26 | `4.1` | `4.2` | FS | Lead 2 ngày | Hai ngày cuối của `4.1` là tinh chỉnh trọng số. QA chạy trước các ca của luồng đã ổn định, ca cá nhân hoá chạy sau cùng. |
| 27 | `4.2` | `4.3` | FF | Lag 2 ngày | Lỗi được sửa ngay khi QA phát hiện nên hai gói chạy gối nhau. `4.3` chỉ được đóng sau khi có Test Report ít nhất 2 ngày, để sửa và kiểm thử hồi quy nhóm lỗi cuối. |
| 28 | `4.3` | `4.4` | FS | Lead 2 ngày | Người dùng thử cần bản không còn lỗi Blocker/Critical. Hai ngày cuối của `4.3` là viết `README` và `.env.example`, không ảnh hưởng bản cài. |
| 29 | `4.4` | `5.1` | FS | Lead 2 ngày | Hai ngày cuối của `4.4` là tổng hợp nốt phiếu. Có thể làm sạch số liệu và dựng khung thống kê từ những người thử đã xong. |
| 30 | `5.1` | `5.2` | SS | Lag 2 ngày | Sau 2 ngày có bảng thống kê sơ bộ, đủ để viết chương kết quả. Chương tổng quan và phương pháp không phụ thuộc số liệu. |
| 31 | `5.2` | `5.3` | FS | Lead 2 ngày | Hai ngày cuối của `5.2` là tổng duyệt thuyết trình. Nội dung báo cáo đã đóng nên rà soát hồ sơ Git được. |

### 3.3. Sơ đồ mạng

```mermaid
flowchart LR
    W1_1["1.1"] -->|"FS-1d"| W1_2["1.2"]
    W1_2["1.2"] -->|"FS-1d"| W1_3["1.3"]
    W1_3["1.3"] -->|"FS-1d"| W1_4["1.4"]
    W1_4["1.4"] -->|"FS-1d"| W1_5["1.5"]
    W1_3["1.3"] -->|"SS+1d"| W1_6["1.6"]
    W1_4["1.4"] -->|"FS"| W2_1["2.1"]
    W1_5["1.5"] -->|"FS"| W2_1["2.1"]
    W1_6["1.6"] -->|"FS"| W2_1["2.1"]
    W1_2["1.2"] -->|"FS"| W2_2["2.2"]
    W1_3["1.3"] -->|"SS+2d"| W2_2["2.2"]
    W2_2["2.2"] -->|"SS+2d"| W2_3["2.3"]
    W2_2["2.2"] -->|"SS+3d"| W2_4["2.4"]
    W2_2["2.2"] -->|"FS-2d"| W2_5["2.5"]
    W2_4["2.4"] -->|"FS-2d"| W2_5["2.5"]
    W2_3["2.3"] -->|"FS-2d"| W3_1["3.1"]
    W2_3["2.3"] -->|"FS"| W3_2["3.2"]
    W2_4["2.4"] -->|"FS"| W3_2["3.2"]
    W3_1["3.1"] -->|"SS+2d"| W3_2["3.2"]
    W2_3["2.3"] -->|"FS"| W3_3["3.3"]
    W3_2["3.2"] -->|"SS+3d"| W3_3["3.3"]
    W2_1["2.1"] -->|"FS"| W3_4["3.4"]
    W3_2["3.2"] -->|"FS-2d"| W3_4["3.4"]
    W3_3["3.3"] -->|"FS-2d"| W3_4["3.4"]
    W3_4["3.4"] -->|"FS-2d"| W4_1["4.1"]
    W2_5["2.5"] -->|"FS"| W4_2["4.2"]
    W4_1["4.1"] -->|"FS-2d"| W4_2["4.2"]
    W4_2["4.2"] -->|"FF+2d"| W4_3["4.3"]
    W4_3["4.3"] -->|"FS-2d"| W4_4["4.4"]
    W4_4["4.4"] -->|"FS-2d"| W5_1["5.1"]
    W5_1["5.1"] -->|"SS+2d"| W5_2["5.2"]
    W5_2["5.2"] -->|"FS-2d"| W5_3["5.3"]
```

---

## 4. Kiểm Tra Tính Hợp Lệ Của Mạng (DAG)

### 4.1. Danh sách kiểm tra

| Tiêu chí | Kết quả | Minh chứng |
| :--- | :-: | :--- |
| Đủ gói In-Scope | Đạt | 22/22 gói, khớp `#1`–`#22`, tổng `E = 338.00h` |
| Không vòng lặp | Đạt | Cả 31 quan hệ đều đi từ mã WBS nhỏ sang mã lớn hơn, nên không thể quay lại gói cũ |
| Không nút mồ côi | Đạt | Trừ nút đầu và nút cuối, gói nào cũng có ít nhất 1 gói trước và 1 gói sau |
| Một điểm đầu, một điểm cuối | Đạt | Chỉ `1.1` không có gói trước, chỉ `5.3` không có gói sau |
| Quan hệ SS, FF, Lead, Lag có lý do | Đạt | 7 SS, 1 FF, 14 quan hệ có Lead, 8 quan hệ có Lag đều được giải thích ở Mục 3.2 |
| Lead ngắn hơn thời lượng gói trước | Đạt | Mọi Lead đều nhỏ hơn `D` của gói đứng trước, nên gói sau không bắt đầu trước gói trước |

Thống kê 31 quan hệ: 9 FS không gối, 14 FS có Lead, 7 SS có Lag, 1 FF có Lag.

### 4.2. Một thứ tự thực hiện hợp lệ

`1.1 → 1.2 → 1.3 → 1.4 → 1.5 → 1.6 → 2.1 → 2.2 → 2.3 → 2.4 → 2.5 → 3.1 → 3.2 → 3.3 → 3.4 → 4.1 → 4.2 → 4.3 → 4.4 → 5.1 → 5.2 → 5.3`

### 4.3. Tính nhanh lượt đi

Bảng này chỉ để kiểm tra mạng có vừa 70 ngày không. `LS`, `LF`, độ dự trữ và đường găng chính thức thuộc Bước 3 (CPM). `ES`, `EF` đếm từ Ngày 0; ngày kết thúc trên lịch là ngày thứ `EF − 1`.

| WBS | `D` | `ES` | `EF` | Bắt đầu – kết thúc sớm |
| :-: | -: | -: | -: | :-: |
| `1.1` | 2 | 0 | 2 | 05/12 – 06/12 |
| `1.2` | 3 | 1 | 4 | 06/12 – 08/12 |
| `1.3` | 3 | 3 | 6 | 08/12 – 10/12 |
| `1.4` | 2 | 5 | 7 | 10/12 – 11/12 |
| `1.5` | 2 | 6 | 8 | 11/12 – 12/12 |
| `1.6` | 2 | 4 | 6 | 09/12 – 10/12 |
| `2.1` | 4 | 8 | 12 | 13/12 – 16/12 |
| `2.2` | 5 | 5 | 10 | 10/12 – 14/12 |
| `2.3` | 7 | 7 | 14 | 12/12 – 18/12 |
| `2.4` | 7 | 8 | 15 | 13/12 – 19/12 |
| `2.5` | 6 | 13 | 19 | 18/12 – 23/12 |
| `3.1` | 5 | 12 | 17 | 17/12 – 21/12 |
| `3.2` | 14 | 15 | 29 | 20/12 – 02/01 |
| `3.3` | 15 | 18 | 33 | 23/12 – 06/01 |
| `3.4` | 5 | 31 | 36 | 05/01 – 09/01 |
| `4.1` | 9 | 34 | 43 | 08/01 – 16/01 |
| `4.2` | 10 | 41 | 51 | 15/01 – 24/01 |
| `4.3` | 4 | 49 | 53 | 23/01 – 26/01 |
| `4.4` | 6 | 51 | 57 | 25/01 – 30/01 |
| `5.1` | 4 | 55 | 59 | 29/01 – 01/02 |
| `5.2` | 7 | 57 | 64 | 31/01 – 06/02 |
| `5.3` | 4 | 62 | 66 | 05/02 – 08/02 |

**Kết quả:** `5.3` xong ở ngày thứ 66, tức **08/02/2027**, sớm hơn hạn chót 4 ngày.

**Lịch chính thức là 69 ngày.** Đây chỉ là lượt đi sơ bộ. Khi lập CPM và Gantt, nhóm đổi `3.2 → 3.3` từ `SS+3d` thành `SS+6d` để giảm việc Dev và TL làm chồng hai gói. Mạng dài **69 ngày**, bàn giao **11/02/2027**, dư 1 ngày. Xem `02_mang_cong_viec_va_duong_gang_cpm.md` và `03_bieu_do_gantt_va_toi_uu_tien_do.md`.

---

## 5. Giả Định Và Điểm Cần Nhóm Xử Lý

| # | Vấn đề | Ảnh hưởng | Đề xuất |
| -: | :--- | :--- | :--- |
| 1 | `Σh` tính cả Backup, trong khi RACI định nghĩa Backup là người dự phòng | Nếu chỉ người R làm, mạng dài **101 ngày**, trễ hạn 31 ngày. Riêng `4.2` tăng từ 10 lên 21 ngày | PM xác nhận Backup tham gia trực tiếp, rồi cập nhật Assignees trên GitHub |
| 2 | TL và Dev phải làm song song `2.3` với `2.4`, và `3.2` với `3.3`, nhưng công thức tính mỗi gói như được dùng trọn quỹ giờ | Nếu làm tuần tự hai cặp này, mạng dài khoảng **83 ngày**, vượt hạn 13 ngày | Xử lý ở bước cân bằng nguồn lực và nén lịch (Fast Tracking hoặc Crashing), không xoá gói In-Scope |
| 3 | `5.3` rơi vào 05/02 – 08/02, đúng dịp Tết Nguyên đán | Khoảng dư 4 ngày cuối cũng nằm trong Tết | Cố gắng nộp trước 05/02, hoặc cả nhóm xác nhận làm trong Tết |
| 4 | Điểm kết thúc của `3.1` và `5.1` không ràng buộc gói nào, vì hai gói này chỉ nối tiếp bằng SS | Trễ nhãn dữ liệu hoặc số liệu sẽ không hiện ra trên mạng | Theo dõi thêm: `3.1` phải xong trước khi train bản cuối, `5.1` phải xong trước khi đóng báo cáo `5.2` |
| 5 | Mạng có thêm `1.6 → 2.1` và `2.1 → 3.4` so với cột `Depends on` ở tệp ánh xạ Issue | Hai nơi chưa khớp | Cập nhật Issue `#7` và `#15` khi chốt lịch |

Ngày trong tệp này là lịch lý thuyết tính từ Ngày 0. `Start Date` và `Target Date` trên GitHub Projects chỉ cập nhật sau khi có bảng CPM chính thức.
