# 03. Biểu đồ Gantt và tối ưu tiến độ SmartOutfit

> **Nhóm:** `nhom07-66httt1` · **Task 04:** Lịch biểu và đường găng – Bước 6 & Bước 7
>
> **Người phụ trách:** Vũ Huy Hoàng (`HuyHoang5906` – Dev) · **Ngày lập:** 23/12/2026 · **Phạm vi:** `CR-03`

**Schedule Baseline:** 22 gói, 5 milestone, 15 gói găng. Dự án bắt đầu **05/12/2026**, bàn giao **11/02/2027** sau **69 ngày lịch**, trước hạn 12/02/2027 một ngày. Nếu phần Mobile trễ 7 ngày, phương án chọn là làm song song Backend và Mobile sớm hơn 3 ngày, đồng thời rút 4 ngày chờ kiểm thử để giữ ngày bàn giao.

## 1. Cơ sở chốt lịch

- Lấy thời lượng `D` và 31 quan hệ từ [bảng quy đổi và mạng PDM, mục 2.3 và 3.2](01_quan_he_phu_thuoc_va_thoi_luong.md). Lượt đi sơ bộ ở mục 4.3 cho **66 ngày**, kết thúc 08/02/2027. Đây là lịch sớm, chưa xét việc Dev và Tech Lead cùng làm `3.2` và `3.3`.
- **Giả định điều phối cho lịch 69 ngày:** dành thêm 3 ngày để ổn định API tủ đồ, tải ảnh và dữ liệu trả về trước khi ghép Mobile. Giữ `3.2` bắt đầu 20/12, đặt `3.3` vào đầu tuần 4 (**26/12** thay vì 23/12). Khi tính CPM, quan hệ số 20 `3.2 → 3.3` có độ trễ hiệu dụng **SS+6d** thay cho **SS+3d**. Giữ nguyên 30 quan hệ còn lại và thời lượng của cả 22 gói. Không cộng thêm 3 ngày vào cuối dự án.
- Quy ước ngày 0 là 05/12/2026. Ngày bắt đầu = ngày 0 + `ES`; ngày kết thúc tính cả ngày cuối = ngày 0 + `EF − 1`. Ví dụ, `3.3` có `ES = 21`, `EF = 36`, chạy 15 ngày từ 26/12 đến 09/01. Quan hệ `FS−2d` cho phép `3.4` bắt đầu từ 08/01.

**Đường găng sau điều phối** (độ dự trữ toàn phần `TF = LS − ES = 0`, tính lùi từ ngày 69):

`1.1 → 1.2 → 1.3 → 2.2 → 2.4 → 3.2 → 3.3 → 3.4 → 4.1 → 4.2 → 4.3 → 4.4 → 5.1 → 5.2 → 5.3`

Bảy gói ngoài đường găng: `2.3` và `3.1` còn **1 ngày**; `1.4`, `1.5`, `2.1` còn **22 ngày**; `1.6` còn **24 ngày**; `2.5` còn **25 ngày**. Khoảng cách một ngày từ mốc bàn giao đến hạn chót không phải là dự trữ riêng của từng gói găng.

## 2. Bước 6 – Giả lập trễ 7 ngày và chọn phương án phục hồi

### 2.1. Gói găng có độ bất định lớn nhất

Chọn **`3.3` – Mobile App React Native/Expo và kết nối API** ([Issue #14](https://github.com/iam-mia/project-qldacnttt/issues/14)). Theo [PERT Task 03, mục 2](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), `O = 26h`, `M = 33.5h`, `P = 68h`, nên `E = 38h` và `σ_E = (68 − 26) / 6 = 7h`. Với quỹ quy đổi 18 giờ/tuần của Dev và TL, **`σ_D = 7 × 7 / 18 = 2.72 ngày`**, cao nhất trên đường găng (kế tiếp là `3.2`: 2.59 ngày).

**Tình huống:** ứng dụng nhận sai trường `image_url` sau khi tải ảnh và phải kiểm thử lại trên thiết bị thật. Giữ nguyên ngày bắt đầu, giả lập `D` của `3.3` tăng từ 15 lên 22 ngày. Nếu không can thiệp, cả mốc tích hợp `3.4` và bàn giao `5.3` cùng lùi 7 ngày.

| Chỉ tiêu | Baseline | Trễ 7 ngày, chưa xử lý | Thay đổi |
| :--- | :---: | :---: | :---: |
| Kết thúc `3.3` | 2027-01-09 | 2027-01-16 | +7 ngày |
| Bắt đầu `3.4` | 2027-01-08 | 2027-01-15 | +7 ngày |
| Bàn giao `5.3` | 2027-02-11 | 2027-02-18 | +7 ngày |
| `D_CP` | **69 ngày** | **76 ngày** | +7 ngày |
| Dư thời gian so với hạn 70 ngày | +1 ngày | −6 ngày | −7 ngày |
| `Z` | **+0.19** | **−1.14** | −1.33 |
| `P(X ≤ 70)` | **57.52%** | **12.71%** | −44.81 điểm phần trăm |

`Z = (70 − D_CP) / σ_CP`, với `σ_CP` là độ lệch chuẩn của **cả đường găng**, không phải `σ_D` của riêng `3.3`. Bảng dùng cặp Z và xác suất theo kịch bản Bước 6, tương ứng `σ_CP` xấp xỉ 5.26 ngày. Cần thu hồi ít nhất **6 ngày** để kịp hạn, hoặc **7 ngày** để giữ nguyên baseline.

### 2.2. So sánh ba phương án

Các phương án dưới đây đều tính từ mốc trễ **76 ngày**. Số ngày rút ngắn là mục tiêu mô phỏng, không phải kết quả triển khai thực tế.

| Chọn | Phương án | Thay đổi kỹ thuật | Rút ngắn và ngày bàn giao | Tác động Utilization trong 10 tuần | Rủi ro làm lại / đường găng mới |
| :---: | :--- | :--- | :--- | :--- | :--- |
| ☐ | Fast Tracking | TL và Dev chốt API Contract, tạo Mock Data cho `GET /api/items`, `POST /api/items` và `POST /api/recommendations`. Cho FE chạy song song BE từ 23/12, đưa `SS+6d` về `SS+3d`. | **3 ngày** → 73 ngày, **15/02**; trễ hạn 3 ngày. | Chuyển 3h của Dev từ T4 sang T3; tổng vẫn 338h, mức cao nhất 84.44%. | Nếu kiểu dữ liệu, mã lỗi hoặc luồng tải ảnh thay đổi, FE phải sửa lại. `2.3` và `3.1` chỉ còn 1 ngày dự trữ. |
| ☐ | Crashing | TL nhận component dùng chung; QA chạy kiểm thử nhanh trên Expo Go theo từng bản dựng, không chờ Dev hoàn tất toàn bộ UI. Giữ ngày bắt đầu 26/12, giảm `D` giả lập từ 22 xuống 18 ngày. | **4 ngày** → 72 ngày, **14/02**; trễ hạn 2 ngày. | Dùng 4h dự phòng cho QA: 60 → 64h (85.33%). TL vẫn 76/90h, không tính hai lần giờ Backup. | Nếu rút TL khỏi FastAPI, nhánh `3.2 → 3.4` có thể trở thành găng. Bản dựng thay đổi phải kiểm thử lại. |
| ☑ | **Kết hợp** | Bắt đầu FE với dữ liệu giả ngày 23/12 **và** kiểm thử song song trên bản dựng đã cố định. Đổi sang API thật trước khi nghiệm thu tích hợp. | **3 + 4 = 7 ngày** → **69 ngày, 11/02**; sớm 1 ngày. | Tổng 342h; Dev và TL 84.44%, QA 85.33%. Sau điều phối không tuần nào vượt 100% (mục 2.3). | Nếu hợp đồng API đổi hoặc kiểm thử thất bại, dừng ghép, sửa ca lỗi và tính lại CPM trước khi báo mốc mới. |

**Cách kiểm chứng 7 ngày thu hồi:**

1. **Thu hồi 3 ngày ở đầu gói.** Chốt trường bắt buộc, mẫu phản hồi thành công/lỗi và ảnh mẫu trước 23/12. Dev chuyển nguồn dữ liệu bằng cấu hình mock/API thật. TL dùng cùng mẫu để kiểm tra FastAPI, tránh duy trì hai đặc tả.
2. **Thu hồi 4 ngày trong gói.** Giả định hai đợt 4 ngày vốn nối tiếp nhau là hoàn thiện component tủ đồ/tải ảnh và kiểm thử Expo Go trên luồng đã có. TL tách component; QA kiểm thử luồng ổn định trên bản dựng có mã phiên bản trong cùng 4 ngày. Hai đợt từ 8 còn 4 ngày lịch; không cắt kiểm thử hồi quy hay nghiệm thu cuối.
3. **Kiểm tra điểm hội tụ.** Với phương án kết hợp, `3.3` chạy **23/12–09/01** (18 ngày trong kịch bản phục hồi). `3.2` kết thúc 02/01, cho phép tích hợp từ 01/01; `3.3` cho phép từ 08/01. Lấy mốc muộn hơn là **08/01**, đúng baseline `3.4`. Chỉ bàn giao khi luồng tủ đồ → tải ảnh → gợi ý chạy với API thật, không còn lỗi chặn. Nếu ngày kết thúc `3.2` lùi tới 09/01 thì hai nhánh cùng chi phối `3.4`.

### 2.3. Kiểm tra tải và điều kiện kích hoạt Backup

Áp dụng [Skill Matrix, mục 3.1](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md) và [quỹ giờ theo tuần của Task 03](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md). Dev (`K6=4`) giữ phần kết nối API. TL (`K6=3`) dùng **8h component đã phân bổ** cho `3.3`, không cộng thêm 8h vào lịch TL. QA (`K7=4`) nhận thêm **2h ở T4 và 2h ở T5** để test Expo Go, không nhận lập trình Mobile. Đây là 4h trong quỹ dự phòng 50.70h, còn 46.70h.

Bảng sau là **giờ công dự kiến theo tuần khi chọn kết hợp**, không phải thời lượng Gantt. Để xử lý các ô vượt quỹ ở T9–T10 trong bảng gốc, PM và BA mỗi người chuyển 1h chuẩn bị báo cáo từ T9 sang T7 và 1h từ T10 sang T8. Chỉ làm trước khung báo cáo, không chốt số liệu trước thực nghiệm.

| Vai trò | Quỹ h/tuần | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | Tổng / quỹ 10 tuần | Utilization | Đỉnh tuần |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PM | 9 | 8 | 5 | 5 | 4 | 4 | 5 | 8 | 8 | 9 | 9 | 65 / 90 | 72.22% | 100% |
| BA | 8.25 | 5 | 6 | 6 | 5 | 5 | 4 | 7 | 7 | 8 | 8 | 61 / 82.5 | 73.94% | 96.97% |
| TL | 9 | 5 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 4 | 4 | 76 / 90 | 84.44% | 100% |
| Dev | 9 | 6 | 4 | 7 | 6 | 9 | 9 | 9 | 9 | 9 | 8 | 76 / 90 | 84.44% | 100% |
| QA | 7.5 | 4 | 6 | 6 | 7 | 7 | 6 | 7.5 | 7.5 | 6.5 | 6.5 | 64 / 75 | 85.33% | 100% |

`Utilization = giờ phân bổ / quỹ khả dụng`. Cột 10 tuần dùng quỹ danh nghĩa Task 03 để so sánh. Riêng T4, BA có lịch thi nên chỉ dùng 5/5.89h (84.89%); tính cả giảm quỹ này, BA dùng 61/80.14h (76.12%). PM cần xác nhận lại lịch Tết trước T9. Dev và TL phải chia sẻ quỹ tuần giữa `3.2` và `3.3`, không cấp trọn 18h/tuần cho từng gói cùng lúc. Nếu phát sinh giờ ngoài bảng, PM cân lại tải trước khi kích hoạt, không mặc định làm thêm giờ.

## 3. Bước 7 – Biểu đồ Gantt Mermaid

Biểu đồ và bảng ở mục 4 dùng **lịch cơ sở**, không ghi đè bằng lịch sự cố. Mỗi thanh dùng ngày bắt đầu và số ngày lịch `D`, bao gồm cuối tuần. `crit` đánh dấu 15 gói găng. Điểm cuối thanh là đầu ngày kế tiếp sau `Target Date`; ví dụ `5.3` bắt đầu 08/02, kéo dài 4 ngày, ngày làm việc cuối là 11/02.

```mermaid
gantt
    title SmartOutfit – Lịch cơ sở 69 ngày
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    tickInterval 1week
    todayMarker off

    section M1 – Khởi tạo và phạm vi
    1.1 Khởi tạo dự án             :crit, w11, 2026-12-05, 2d
    1.2 Bối cảnh và mục tiêu       :crit, w12, 2026-12-06, 3d
    1.3 Tuyên bố phạm vi           :crit, w13, 2026-12-08, 3d
    1.4 WBS và từ điển             :w14, 2026-12-10, 2d
    1.5 Ma trận RACI               :w15, 2026-12-11, 2d
    1.6 Kiểm soát thay đổi         :w16, 2026-12-09, 2d

    section M2 – Kế hoạch và thiết kế
    2.1 Tiến độ và rủi ro          :w21, 2026-12-13, 4d
    2.2 Nghiệp vụ và khảo sát      :crit, w22, 2026-12-10, 5d
    2.3 Kiến trúc, ERD và API      :w23, 2026-12-12, 7d
    2.4 Luật và mô hình Hybrid     :crit, w24, 2026-12-13, 7d
    2.5 Kế hoạch kiểm thử          :w25, 2026-12-18, 6d

    section M3 – Dữ liệu, Cloud và Mobile lõi
    3.1 PostgreSQL và nhãn ảnh     :w31, 2026-12-17, 5d
    3.2 Huấn luyện và FastAPI      :crit, w32, 2026-12-20, 14d
    3.3 React Native/Expo và API   :crit, w33, 2026-12-26, 15d
    3.4 Tích hợp và kiểm thử       :crit, w34, 2027-01-08, 5d

    section M4 – Hoàn thiện và thực nghiệm
    4.1 Phản hồi và lịch sử mặc    :crit, w41, 2027-01-11, 9d
    4.2 Kiểm thử Mobile và API     :crit, w42, 2027-01-18, 10d
    4.3 Sửa lỗi và hồi quy         :crit, w43, 2027-01-26, 4d
    4.4 Thử nghiệm người dùng      :crit, w44, 2027-01-28, 6d

    section M5 – Tổng kết và nghiệm thu
    5.1 Phân tích thực nghiệm      :crit, w51, 2027-02-01, 4d
    5.2 Báo cáo và bảo vệ          :crit, w52, 2027-02-03, 7d
    5.3 Rà soát và bàn giao        :crit, w53, 2027-02-08, 4d
```

## 4. Bước 7 – Schedule Baseline cho 22 gói WBS

Mã Issue và milestone theo [bảng ánh xạ Task 02](../02-github-projects/02_bang_anh_xa_wbs_issues.md); ngày cụ thể lấy từ lịch điều phối ở mục 1, không sao chép khoảng tuần chung của milestone. Cột R theo [ma trận RACI](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md): riêng `3.3`, TL cùng được gán Issue #14 nhưng là Backup cho Dev. Không tính Issue thay đổi phạm vi #23.

**PM** = Phùng Minh Anh · **BA** = Vũ Tuấn Khanh · **TL** = Đặng Xuân Minh · **Dev** = Vũ Huy Hoàng · **QA** = Trần Thị Anh Thư.

| Mã WBS | Issue # | Milestone | Phụ trách (R) | Start Date | Target Date | D (ngày) | Đường găng? |
| :---: | :---: | :---: | :--- | :---: | :---: | ---: | :---: |
| 1.1 | [#1](https://github.com/iam-mia/project-qldacnttt/issues/1) | M1 | PM | 2026-12-05 | 2026-12-06 | 2 | Có |
| 1.2 | [#2](https://github.com/iam-mia/project-qldacnttt/issues/2) | M1 | BA | 2026-12-06 | 2026-12-08 | 3 | Có |
| 1.3 | [#3](https://github.com/iam-mia/project-qldacnttt/issues/3) | M1 | Dev | 2026-12-08 | 2026-12-10 | 3 | Có |
| 1.4 | [#4](https://github.com/iam-mia/project-qldacnttt/issues/4) | M1 | TL | 2026-12-10 | 2026-12-11 | 2 | Không |
| 1.5 | [#5](https://github.com/iam-mia/project-qldacnttt/issues/5) | M1 | QA | 2026-12-11 | 2026-12-12 | 2 | Không |
| 1.6 | [#6](https://github.com/iam-mia/project-qldacnttt/issues/6) | M1 | PM | 2026-12-09 | 2026-12-10 | 2 | Không |
| 2.1 | [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) | M2 | PM | 2026-12-13 | 2026-12-16 | 4 | Không |
| 2.2 | [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) | M2 | BA | 2026-12-10 | 2026-12-14 | 5 | Có |
| 2.3 | [#9](https://github.com/iam-mia/project-qldacnttt/issues/9) | M2 | TL | 2026-12-12 | 2026-12-18 | 7 | Không |
| 2.4 | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | M2 | TL | 2026-12-13 | 2026-12-19 | 7 | Có |
| 2.5 | [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) | M2 | QA | 2026-12-18 | 2026-12-23 | 6 | Không |
| 3.1 | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | M3 | BA, TL, Dev | 2026-12-17 | 2026-12-21 | 5 | Không |
| 3.2 | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | M3 | TL, Dev | 2026-12-20 | 2027-01-02 | 14 | Có |
| 3.3 | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | M3 | Dev | 2026-12-26 | 2027-01-09 | 15 | Có |
| 3.4 | [#15](https://github.com/iam-mia/project-qldacnttt/issues/15) | M3 | QA, PM | 2027-01-08 | 2027-01-12 | 5 | Có |
| 4.1 | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | M4 | Dev, TL | 2027-01-11 | 2027-01-19 | 9 | Có |
| 4.2 | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | M4 | QA | 2027-01-18 | 2027-01-27 | 10 | Có |
| 4.3 | [#18](https://github.com/iam-mia/project-qldacnttt/issues/18) | M4 | PM, Dev, QA | 2027-01-26 | 2027-01-29 | 4 | Có |
| 4.4 | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | M4 | BA, QA | 2027-01-28 | 2027-02-02 | 6 | Có |
| 5.1 | [#20](https://github.com/iam-mia/project-qldacnttt/issues/20) | M5 | BA, QA | 2027-02-01 | 2027-02-04 | 4 | Có |
| 5.2 | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | M5 | PM, BA | 2027-02-03 | 2027-02-09 | 7 | Có |
| 5.3 | [#22](https://github.com/iam-mia/project-qldacnttt/issues/22) | M5 | PM | 2027-02-08 | 2027-02-11 | 4 | Có |

### Roadmap Baseline

PM Phùng Minh Anh bổ sung ảnh chụp [GitHub Projects – Roadmap](https://github.com/users/iam-mia/projects/8) sau khi đối chiếu ngày bắt đầu và kết thúc của cả 22 Issue với bảng trên.

![Roadmap Baseline](images/roadmap_baseline.png)
