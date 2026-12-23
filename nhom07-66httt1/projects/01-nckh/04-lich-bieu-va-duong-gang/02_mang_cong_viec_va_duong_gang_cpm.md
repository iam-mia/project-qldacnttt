# 02. Mạng Công Việc PDM, Bảng Tính Đường Găng CPM Và Phân Tích Xác Suất Z-Score

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 04 – Lịch biểu & Đường găng CPM (Bước 3, Bước 4, Bước 5)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Đặng Xuân Minh (`XuanMinh833` – Tech Lead) · **Ngày:** 23/12/2026  
> **Đầu vào đồng bộ:** [01_quan_he_phu_thuoc_va_thoi_luong.md](01_quan_he_phu_thuoc_va_thoi_luong.md) (`D`, `Σh`, 31 quan hệ PDM), [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) (`E`, `σ_E`), [03_bieu_do_gantt_va_toi_uu_tien_do.md](03_bieu_do_gantt_va_toi_uu_tien_do.md) (điều phối `3.2 → 3.3 = SS+6d` chốt Schedule Baseline **69 ngày**).

---

## 1. Bảng Tính CPM Đầy Đủ 22 Gói WBS Cấp 3 (Baseline 69 Ngày)

> **So sánh trước và sau nén (lý do phải nén tiến độ):** Nếu thực hiện tuần tự đơn nhân sự theo quỹ giờ sinh viên thực tế (không dùng Backup và không gối đầu `SS/Lead`), mạng kéo dài **`101 ngày`** (chỉ có R, xem mục 5 tệp `01_...`) và thậm chí tới **`130 ngày`** nếu xếp nối tiếp toàn bộ không song song — vượt xa mốc **`70 ngày` (10 tuần)** của `CR-03` (`2026-12-05` → `2027-02-12`). Nhóm áp dụng **Crashing** (huy động Backup đủ `Skill >= 3/5`) và **Fast Tracking** (31 quan hệ PDM gồm FS-Lead, SS-Lag, FF-Lag, điều phối `3.2 → 3.3` = `SS+6d`, **không xóa gói WBS In-Scope**) để chốt `D_CP = 69 ngày`.

*(Quy ước: Ngày 0 là `2026-12-05`; `Start Date = Ngày 0 + ES`; `Target Date = Ngày 0 + EF − 1` — khớp 1-1 với tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md`.)*

| Mã WBS | Issue | Tên gói công việc | `D` | `Predecessors` | `ES` | `EF` | `LS` | `LF` | `TF` | `FF` | Găng? |
| :-: | :-: | :--- | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `1.1` | `#1` | Khởi tạo dự án, `danhsachnhom.md` & nhánh/thư mục | 2 | — | 0 | 2 | 0 | 2 | 0 | 0 | **Có** |
| `1.2` | `#2` | Bối cảnh, mục tiêu SMART & các bên liên quan | 3 | `1.1 FS-1d` | 1 | 4 | 1 | 4 | 0 | 0 | **Có** |
| `1.3` | `#3` | Tuyên bố phạm vi & tiêu chí nghiệm thu | 3 | `1.2 FS-1d` | 3 | 6 | 3 | 6 | 0 | 0 | **Có** |
| `1.4` | `#4` | WBS 3 cấp & Từ điển WBS | 2 | `1.3 FS-1d` | 5 | 7 | 27 | 29 | 22 | 0 | Không |
| `1.5` | `#5` | Ma trận RACI & kiểm soát phạm vi | 2 | `1.4 FS-1d` | 6 | 8 | 28 | 30 | 22 | 0 | Không |
| `1.6` | `#6` | Quy trình kiểm soát thay đổi & Change Log | 2 | `1.3 SS+1d` | 4 | 6 | 28 | 30 | 24 | 2 | Không |
| `2.1` | `#7` | Kế hoạch tiến độ 10 tuần, Sổ rủi ro & lịch họp | 4 | `1.4 FS, 1.5 FS, 1.6 FS` | 8 | 12 | 30 | 34 | 22 | 22 | Không |
| `2.2` | `#8` | Đặc tả nghiệp vụ & bảng khảo sát người dùng | 5 | `1.2 FS, 1.3 SS+2d` | 5 | 10 | 5 | 10 | 0 | 0 | **Có** |
| `2.3` | `#9` | Kiến trúc, ERD PostgreSQL 15, Storage & API | 7 | `2.2 SS+2d` | 7 | 14 | 8 | 15 | **1** | **0** | Không *(Cận găng)* |
| `2.4` | `#10` | Đặc tả hệ thống Hybrid (Rule-based + AI/ML) | 7 | `2.2 SS+3d` | 8 | 15 | 8 | 15 | 0 | 0 | **Có** |
| `2.5` | `#11` | Test Plan & bộ kịch bản kiểm thử chuẩn | 6 | `2.2 FS-2d, 2.4 FS-2d` | 13 | 19 | 38 | 44 | 25 | 25 | Không |
| `3.1` | `#12` | Script PostgreSQL; thu thập, lọc & gán nhãn ảnh | 5 | `2.3 FS-2d` | 12 | 17 | 13 | 18 | **1** | **1** | Không *(Cận găng)* |
| `3.2` | `#13` | Huấn luyện AI/ML trên Cloud & Backend FastAPI | 14 | `2.3 FS, 2.4 FS, 3.1 SS+2d` | 15 | 29 | 15 | 29 | 0 | 0 | **Có** |
| `3.3` | `#14` | Mobile App React Native/Expo & kết nối API | 15 | `2.3 FS, 3.2 SS+6d` | 21 | 36 | 21 | 36 | 0 | 0 | **Có** |
| `3.4` | `#15` | Tích hợp hệ thống, kiểm thử tích hợp & họp rủi ro | 5 | `2.1 FS, 3.2 FS-2d, 3.3 FS-2d` | 34 | 39 | 34 | 39 | 0 | 0 | **Có** |
| `4.1` | `#16` | Phản hồi Thích/Không thích, cá nhân hoá & lịch sử | 9 | `3.4 FS-2d` | 37 | 46 | 37 | 46 | 0 | 0 | **Có** |
| `4.2` | `#17` | Kiểm thử toàn diện, hiệu năng `<= 3s` & Test Report | 10 | `2.5 FS, 4.1 FS-2d` | 44 | 54 | 44 | 54 | 0 | 0 | **Có** |
| `4.3` | `#18` | Kiểm thử hồi quy, sửa lỗi & viết lại tài liệu | 4 | `4.2 FF+2d` | 52 | 56 | 52 | 56 | 0 | 0 | **Có** |
| `4.4` | `#19` | Thực nghiệm `>= 10` người dùng & thu thập số liệu | 6 | `4.3 FS-2d` | 54 | 60 | 54 | 60 | 0 | 0 | **Có** |
| `5.1` | `#20` | Phân tích số liệu `MT3`–`MT5` & báo cáo thử nghiệm | 4 | `4.4 FS-2d` | 58 | 62 | 58 | 62 | 0 | 0 | **Có** |
| `5.2` | `#21` | Báo cáo NCKH, slide & kịch bản bảo vệ | 7 | `5.1 SS+2d` | 60 | 67 | 60 | 67 | 0 | 0 | **Có** |
| `5.3` | `#22` | Rà soát Git/GitHub, kiểm tra chéo & bàn giao | 4 | `5.2 FS-2d` | 65 | **69** | 65 | **69** | 0 | 0 | **Có** |

*(Ghi chú: Điều phối `3.2 → 3.3` từ `SS+3d` ở lượt đi sơ bộ `66 ngày` thành `SS+6d` giúp tránh chồng chéo nặng giữa Backend/Mobile, đưa tổng `D_CP` đúng `69 ngày`, bàn giao `2027-02-11` — khớp tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md`.)*

---

## 2. Tự Kiểm Tra Số Học (Arithmetic Verification)

- [x] **`EF = ES + D`:** Đúng cho **22/22** gói công việc (ví dụ: `3.2`: `15 + 14 = 29`; `3.3`: `21 + 15 = 36`; `4.2`: `44 + 10 = 54`; `5.3`: `65 + 4 = 69`).
- [x] **`LS = LF - D`:** Đúng cho **22/22** gói công việc (ví dụ: `1.4`: `29 - 2 = 27`; `2.3`: `15 - 7 = 8`; `3.1`: `18 - 5 = 13`; `2.5`: `44 - 6 = 38`).
- [x] **`TF = LS - ES = LF - EF`:** Đúng cho **22/22** gói (`15` gói găng `TF = 0`; `2.3`, `3.1` có `TF = 1`; `1.4, 1.5, 2.1` có `TF = 22`; `1.6` có `TF = 24`; `2.5` có `TF = 25`).
- [x] **`0 ≤ FF ≤ TF`:** Đúng cho **22/22** gói công việc (tính theo công thức độ dư quan hệ PDM: `FS(k): ES_s − EF_p − k`, `SS(k): ES_s − ES_p − k`, `FF(k): EF_s − EF_p − k`):
  - `2.3`: `0 ≤ 0 ≤ 1` (`2.3 → 3.1 FS-2d`: `12 − 14 − (−2) = 0`).
  - `3.1`: `0 ≤ 1 ≤ 1` (`3.1 → 3.2 SS+2d`: `15 − 12 − 2 = 1`).
  - `1.6`: `0 ≤ 2 ≤ 24` (`1.6 → 2.1 FS`: `8 − 6 = 2`).
  - `1.4, 1.5`: `0 ≤ 0 ≤ 22`; `2.1`: `0 ≤ 22 ≤ 22`; `2.5`: `0 ≤ 25 ≤ 25`.
  - 15 gói găng: `0 ≤ 0 ≤ 0`.
- [x] **`T_dự án = max(EF) = 69 ngày`** (kết thúc `2027-02-11`, sớm hơn hạn `2027-02-12` đúng `1 ngày`).

---

## 3. Sơ Đồ Mạng Công Việc PDM (Mermaid)

```mermaid
flowchart LR
    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B
    classDef near fill:#FFFBEB,stroke:#D97706,stroke-width:2px,color:#92400E
    classDef norm fill:#F8FAFC,stroke:#64748B,stroke-width:1.5px,color:#1E293B

    N11["1.1 Khởi tạo dự án<br/>D=2d | ES=0, EF=2 | TF=0"]:::crit
    N12["1.2 Bối cảnh & SMART<br/>D=3d | ES=1, EF=4 | TF=0"]:::crit
    N13["1.3 Tuyên bố phạm vi<br/>D=3d | ES=3, EF=6 | TF=0"]:::crit
    N14["1.4 WBS & Từ điển<br/>D=2d | ES=5, EF=7 | TF=22"]:::norm
    N15["1.5 RACI & Kiểm soát<br/>D=2d | ES=6, EF=8 | TF=22"]:::norm
    N16["1.6 Change Log<br/>D=2d | ES=4, EF=6 | TF=24"]:::norm

    N21["2.1 KH 10 tuần & Risk<br/>D=4d | ES=8, EF=12 | TF=22"]:::norm
    N22["2.2 SRS & Khảo sát<br/>D=5d | ES=5, EF=10 | TF=0"]:::crit
    N23["2.3 Kiến trúc, ERD & API<br/>D=7d | ES=7, EF=14 | TF=1, FF=0"]:::near
    N24["2.4 Đặc tả Hybrid AI<br/>D=7d | ES=8, EF=15 | TF=0"]:::crit
    N25["2.5 Test Plan & Cases<br/>D=6d | ES=13, EF=19 | TF=25"]:::norm

    N31["3.1 DB & Dữ liệu Kaggle<br/>D=5d | ES=12, EF=17 | TF=1, FF=1"]:::near
    N32["3.2 Train AI & FastAPI<br/>D=14d | ES=15, EF=29 | TF=0"]:::crit
    N33["3.3 Mobile App lõi<br/>D=15d | ES=21, EF=36 | TF=0"]:::crit
    N34["3.4 Tích hợp & E2E<br/>D=5d | ES=34, EF=39 | TF=0"]:::crit

    N41["4.1 Phản hồi & Cá nhân hoá<br/>D=9d | ES=37, EF=46 | TF=0"]:::crit
    N42["4.2 QA & Hiệu năng <=3s<br/>D=10d | ES=44, EF=54 | TF=0"]:::crit
    N43["4.3 Bug fix & README<br/>D=4d | ES=52, EF=56 | TF=0"]:::crit
    N44["4.4 Thực nghiệm >=10 user<br/>D=6d | ES=54, EF=60 | TF=0"]:::crit

    N51["5.1 Phân tích MT3-MT5<br/>D=4d | ES=58, EF=62 | TF=0"]:::crit
    N52["5.2 Báo cáo NCKH & Slide<br/>D=7d | ES=60, EF=67 | TF=0"]:::crit
    N53["5.3 Rà soát & Nghiệm thu<br/>D=4d | ES=65, EF=69 | TF=0"]:::crit

    %% 14 cạnh Đường găng (index 0 -> 13)
    N11 -->|"FS-1d"| N12
    N12 -->|"FS-1d"| N13
    N13 -->|"SS+2d"| N22
    N22 -->|"SS+3d"| N24
    N24 -->|"FS"| N32
    N32 -->|"SS+6d"| N33
    N33 -->|"FS-2d"| N34
    N34 -->|"FS-2d"| N41
    N41 -->|"FS-2d"| N42
    N42 -->|"FF+2d"| N43
    N43 -->|"FS-2d"| N44
    N44 -->|"FS-2d"| N51
    N51 -->|"SS+2d"| N52
    N52 -->|"FS-2d"| N53

    %% 17 cạnh không găng & cận găng
    N13 -->|"FS-1d"| N14
    N14 -->|"FS-1d"| N15
    N13 -->|"SS+1d"| N16
    N14 -->|"FS"| N21
    N15 -->|"FS"| N21
    N16 -->|"FS"| N21
    N12 -->|"FS"| N22
    N22 -->|"SS+2d"| N23
    N22 -->|"FS-2d"| N25
    N24 -->|"FS-2d"| N25
    N23 -->|"FS-2d"| N31
    N23 -->|"FS"| N32
    N31 -->|"SS+2d"| N32
    N23 -->|"FS"| N33
    N21 -->|"FS"| N34
    N32 -->|"FS-2d"| N34
    N25 -->|"FS"| N42

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13 stroke:#B91C1C,stroke-width:2.5px
```

> *Chú giải màu sắc:* **Đỏ đậm** = 15 nút & 14 cạnh Đường găng (`TF = 0`) · **Vàng cam** = 2 nút cận găng (`2.3`, `3.1`, `TF = 1`) · **Xám xanh** = 5 nút không găng (`TF >= 22`).

---

## 4. Tổng Hợp Đường Găng Chính Và 2 Nhánh Cận Găng

| Loại đường / nhánh | Chuỗi / Gói WBS | Tổng / `D` | `TF` | `FF` | Rủi ro & Hành động kiểm soát |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Đường găng chính (`CP1`)** | `1.1 → 1.2 → 1.3 → 2.2 → 2.4 → 3.2 → 3.3 → 3.4 → 4.1 → 4.2 → 4.3 → 4.4 → 5.1 → 5.2 → 5.3` (15 gói) | **69 ngày** | `0` | `0` | Mọi chậm trễ trên chuỗi này đều đẩy ngày bàn giao vượt `11/02/2027`. |
| **Nhánh cận găng 1** | `2.3` *(Kiến trúc, ERD PostgreSQL 15, Cloud Storage & API)* | 7 ngày | **`1`** | **`0`** | Vì `FF = 0`, trễ 1 ngày sẽ đẩy lùi ngay `ES` của `3.1`; trễ `>= 2 ngày` sẽ biến thành đường găng mới. |
| **Nhánh cận găng 2** | `3.1` *(Script PostgreSQL, lọc & gán nhãn ảnh Kaggle + mẫu)* | 5 ngày | **`1`** | **`1`** | Trễ 1 ngày chưa đẩy `3.2` nhưng hết sạch đệm; trễ `>= 2 ngày` sẽ đẩy lùi `3.2` và làm găng nhánh dữ liệu. |

---

## 5. Quy Đổi `σ_D` Cho 15 Gói Đường Găng Và Tính Chỉ Số `Z-score`

**Công thức (chỉ tính cho 15 gói trên Đường găng `CP1`):**

$$\sigma_D = \frac{\sigma_E}{\sum h_{\text{tuần}}} \times 7 \qquad \sigma_D^2 = (\sigma_D)^2 \qquad \sigma_{CP} = \sqrt{\sum_{i \in CP1} \sigma_{D,i}^2}$$

*(Cột `Σh` lấy theo đúng bảng quy đổi `01_quan_he_phu_thuoc_va_thoi_luong.md` mục 2.3; cột `σ_E` lấy từ `02_bang_uoc_luong_pert_wbs.md`.)*

| STT | Mã WBS | `σ_E` (h) | `Σh` (h/tuần) | `σ_D` (ngày) | `σ²_D` (ngày²) |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | `1.1` | 0.50 | 18.00 | 0.19 | 0.04 |
| 2 | `1.2` | 1.00 | 17.25 | 0.41 | 0.16 |
| 3 | `1.3` | 1.00 | 18.00 | 0.39 | 0.15 |
| 4 | `2.2` | 2.50 | 17.25 | 1.01 | 1.03 |
| 5 | `2.4` | 3.00 | 18.00 | 1.17 | 1.36 |
| 6 | `3.2` | **6.67** | 18.00 | **2.59** | **6.73** |
| 7 | `3.3` | **7.00** | 18.00 | **2.72** | **7.41** |
| 8 | `3.4` | 3.00 | 24.75 | 0.85 | 0.72 |
| 9 | `4.1` | 3.67 | 18.00 | 1.43 | 2.04 |
| 10 | `4.2` | 4.33 | 16.50 | 1.84 | 3.37 |
| 11 | `4.3` | 3.00 | 34.50 | 0.61 | 0.37 |
| 12 | `4.4` | 3.00 | 24.75 | 0.85 | 0.72 |
| 13 | `5.1` | 2.50 | 24.75 | 0.71 | 0.50 |
| 14 | `5.2` | 3.67 | 24.75 | 1.04 | 1.08 |
| 15 | `5.3` | 2.33 | 25.50 | 0.64 | 0.41 |
| | **Tổng CP1** | — | — | **`σ_CP = 5.11`** *(từ `Σh` gồm cả Backup)* | **`26.09`** |

**Tính chỉ số `Z-score` cho mốc mục tiêu `T = 70 ngày` (10 tuần):**

- Theo đúng `Σh` có Backup của tệp `01_...` (`σ_CP = √26.09 = 5.11 ngày`):
  $$Z = \frac{70 - 69}{5.11} = \mathbf{+0.196 \approx +0.20} \implies P(X \le 70) = \mathbf{57.76\%}$$
- Đối chiếu tham chiếu thận trọng đồng bộ với tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` (khi hạn chế bớt nhân sự phụ ở các gói `3.4–5.3`, `∑σ²_D = 27.84 ngày²`, `σ_CP = 5.28 ngày`):
  $$Z = \frac{70 - 69}{5.28} = \mathbf{+0.19} \implies P(X \le 70) = \mathbf{57.52\%}$$

> **Kết luận xác suất:** Dù tính theo giả định `Σh` nào, do chỉ có **1 ngày đệm** (`70 − 69 = 1`) so với độ lệch chuẩn **`~5.1–5.3 ngày`**, xác suất hoàn thành đúng hạn chỉ xấp xỉ **`57.5%–57.8%`**. Nhóm cần theo dõi sát tiến độ hằng tuần, đặc biệt là 3 gói chiếm tỷ trọng phương sai cao nhất (`3.3`, `3.2`, `4.2`).

---

## 6. Phân Tích Ý Nghĩa Của Đường Găng Đối Với Quản Lý Dự Án

1. **Xác định chính xác các gói không được phép trễ (`TF = 0`):** 15 gói trên `CP1` quyết định trực tiếp ngày bàn giao (`11/02/2027`). Bất kỳ trễ hạn nào trên `CP1` (nếu không phục hồi như phương án kết hợp ở tệp `03_...`) đều đẩy dự án vượt hạn `12/02/2027`. Hai gói cận găng **`2.3`** và **`3.1`** (`TF = 1`) cũng cần giám sát sát vì chỉ cần trễ từ `2 ngày` là trở thành đường găng mới.
2. **Tập trung nguồn lực giám sát các gói có độ bất định (`σ_D`) cao:** Chỉ riêng 3 gói **`3.3`** (`σ_D = 2.72 ngày`, `σ²_D = 7.41 ngày²`), **`3.2`** (`σ_D = 2.59 ngày`, `σ²_D = 6.73 ngày²`) và **`4.2`** (`σ_D = 1.84 ngày`, `σ²_D = 3.37 ngày²`) đã chiếm **`67.1%`** tổng phương sai đường găng (`17.51 / 26.09`). PM và Tech Lead cần ưu tiên kiểm soát hàng ngày các gói này bằng Mock Data/API Contract sớm, lưu checkpoint Colab/Kaggle GPU và kích hoạt Backup đủ `Skill >= 3/5` kịp thời.
3. **Phân biệt `TF` / `FF` khi điều phối nguồn lực và không nén gói có `TF > 0`:**
   - **`TF` (Total Float)** cho biết số ngày gói có thể trễ mà **không trễ hạn toàn dự án**; **`FF` (Free Float)** cho biết số ngày gói có thể trễ mà **không đẩy lùi `ES` của gói kế tiếp**. Ví dụ: `2.3` có `TF = 1, FF = 0` (trễ 1 ngày sẽ đẩy ngay `ES` của `3.1`), còn `3.1` có `TF = 1, FF = 1` (trễ 1 ngày vẫn chưa đẩy `3.2`).
   - Khi cần rút ngắn tiến độ (**Crashing / Fast Tracking**), **chỉ nén các gói thuộc Đường găng (`TF = 0`)**. Nén các gói có `TF > 0` (như `1.4`, `1.5`, `1.6`, `2.1`, `2.5` với `TF = 22–25 ngày`) không giúp giảm `T_dự án` mà chỉ lãng phí nguồn lực và gây quá tải thành viên.