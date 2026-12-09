# 03. Đánh Giá Nguồn Lực Và Kế Hoạch Cân Bằng Tải

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (Thành viên / QA – STT 5) · **Phiên bản:** 1.0 · **Ngày:** 09/12/2026  
> **Đầu vào đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Capacity & Skill Matrix), `02_bang_uoc_luong_pert_wbs.md` (Demand PERT).

---

## 1. Đánh Giá Cân Bằng Tải Nhân Lực Trước Điều Chỉnh (Capacity vs. Demand)

### 1.1. Công thức đánh giá
$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

Ngưỡng phân loại:
- `< 60%`: Dư tải (*Under-utilized*)
- `60% – 85%`: Tối ưu / An toàn (*Optimal*)
- `86% – 100%`: Cận biên (*High Risk*)
- `> 100%`: **Quá tải (*Over-allocated*)** — bắt buộc cân bằng tải.

### 1.2. Bảng đối chiếu Demand vs. Capacity theo vai trò ban đầu (Trước điều chỉnh)

| Thành viên | Vai trò | Available Hours (5 tuần) | Tổng giờ `E` được giao (ban đầu) | `Utilization (%)` | Trạng thái | Nhận xét |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Phùng Minh Anh | PM | 45.00 giờ | 34.00 giờ | **75.56%** | Tối ưu (*Optimal*) | Cân đối ở Tuần 1–2, hơi dồn ở Tuần 5 (`5.2`, `5.3`). |
| Vũ Tuấn Khanh | BA | 41.25 giờ | 26.00 giờ | **63.03%** | Tối ưu (*Optimal*) | Rảnh ở Tuần 3 (0 giờ), dồn ở Tuần 4–5 (`4.4`, `5.1`). |
| Đặng Xuân Minh | TL | 45.00 giờ | 17.00 giờ | **37.78%** | **Dư tải (*Under-utilized*)** | Chỉ phụ trách chính `1.4`, `2.3`, `2.4`; Tuần 3–5 chưa nhận tải `R`. |
| **Vũ Huy Hoàng** | **Dev** | **45.00 giờ** | **50.00 giờ** | **111.11%** | **Quá tải (*Over-allocated*)** | **Vượt ngưỡng 11.11%**, đặc biệt Tuần 3 gánh tới **32.00 giờ** (`3.1`+`3.2`+`3.3`) so với quỹ 9.00 giờ/tuần! |
| Trần Thị Anh Thư | QA | 37.50 giờ | 23.00 giờ | **61.33%** | Tối ưu (*Optimal*) | Còn dư quỹ giờ ở Tuần 3–4 để hỗ trợ thực nghiệm & kiểm tra chéo. |
| **Toàn nhóm** | **5 TV** | **213.75 giờ** | **150.00 giờ** | **70.18%** | **Tối ưu tổng thể** | **Chênh lệch tải Max–Min = `73.33%` (cần cân bằng lại).** |

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

Đối chiếu **Skill Matrix** trong `01_co_cau_va_nang_luc_nguon_luc.md` (mức yêu cầu tối thiểu `= 3`) với yêu cầu kỹ thuật của 22 gói WBS:

### 2.1. Phân tích Skill Gap

| Kỹ năng thiếu hụt / nhạy cảm | Gói WBS liên quan | Thực trạng theo Skill Matrix | Biện pháp khắc phục cụ thể |
| :--- | :---: | :--- | :--- |
| **K3, K4** (Kiến trúc ERD, API & Thuật toán gợi ý Python) | `2.3`, `2.4`, `3.2` | Chỉ có **Tech Lead (4)** và **Dev (3)** đạt mức `>= 3`; 3 thành viên còn lại ở mức `2`. | Tech Lead viết tài liệu đặc tả thuật toán & hợp đồng API thật tường minh ở Tuần 2, đồng thời trực tiếp code module gợi ý Python cùng Dev ở Tuần 3. |
| **K5, K6** (FastAPI + Next.js/Tailwind CSS) | `3.2`, `3.3`, `4.1` | **Dev (4)** mạnh cả Frontend/Backend; **Tech Lead** mạnh Backend (`4`) và trung bình Frontend (`3`). | Tách Backend Engine gợi ý & Script CSDL cho Tech Lead đảm nhiệm chính; Dev tập trung Frontend Next.js & ghép API. |
| **K2, K7** (Khảo sát thực nghiệm & Kiểm thử tích hợp) | `3.4`, `4.2`, `4.4`, `5.1` | **BA (4)** mạnh khảo sát, **QA (4)** mạnh kiểm thử; mức độ phối hợp cần đồng bộ. | Ghép cặp **BA + QA** trong công tác thực nghiệm `>= 10` người dùng (`4.4`) và phân tích số liệu (`5.1`). |

### 2.2. Phân tích Điểm nghẽn đơn điểm (Single Point of Failure – SPOF)

| Điểm nghẽn SPOF | Rủi ro nếu thành viên bận/ốm | Phương án dự phòng (`Backup` & `Pair Work`) |
| :--- | :--- | :--- |
| **SPOF-01: Dev Vũ Huy Hoàng** giữ toàn bộ Frontend Next.js (`K6 = 4`) | Nếu Dev gặp sự cố ở Tuần 3–4, giao diện Prototype Web bị đình trệ. | Chỉ định **Đặng Xuân Minh (TL, `K6 = 3`)** làm người dự phòng (*Backup*) cho Frontend; dùng Tailwind CSS + component chuẩn để dễ bàn giao/tiếp quản qua Git. |
| **SPOF-02: Tech Lead Đặng Xuân Minh** giữ thiết kế thuật toán (`K4 = 4`) | Nếu TL bận, luồng gợi ý thiếu người tinh chỉnh trọng số ở Tuần 4. | **Vũ Huy Hoàng (Dev, `K4 = 3`)** tham gia *Pair Work* ngay từ bước cài đặt `3.2` để nắm trọn logic scoring và tự tinh chỉnh được khi cần. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

1. **Tính khả thi về Dữ liệu (`SP3`, `SP4`):**
   - Tủ đồ mẫu (`>= 50` món đồ) do nhóm tự biên soạn/chụp ảnh trang phục phổ thông và gán 5 thuộc tính cơ bản qua form/script seed — hoàn toàn hợp pháp, không phụ thuộc bộ dữ liệu bản quyền bên ngoài.
   - Chia nhỏ công tác nhập/chuẩn hoá dữ liệu mẫu (`3.1`) cho 3 thành viên (TL, Dev, BA) giúp hoàn thành nhanh trong Tuần 3.
   - Mẫu thực nghiệm `>= 10` người dùng (sinh viên cùng lớp/khoa, bạn bè) khả thi 100% trong Tuần 4 và được ẩn danh hoàn toàn.
2. **Tính khả thi về Hạ tầng & Phần mềm (`C3`):**
   - Prototype Web dùng **Next.js + FastAPI + SQLite**, không huấn luyện Deep Learning nên không cần GPU chuyên dụng hay Colab/Kaggle trả phí; cả 05 laptop cá nhân (RAM 8–16 GB) đều chạy mượt trên `localhost`.
   - Bối cảnh thời tiết hỗ trợ chọn/giả lập ổn định để demo và kiểm thử lặp lại; nếu mở rộng sang OpenWeatherMap Free Tier thì vẫn trong hạn mức miễn phí (60 calls/phút).
3. **Tính khả thi về Ngân sách (`C4`):**
   - Chi phí thực chi bằng **0 VNĐ**, phù hợp 100% điều kiện sinh viên.

---

## 4. Phương Án Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

Để giải quyết tình trạng **Dev quá tải (111.11%)** và **Tech Lead dư tải (37.78%)**, nhóm áp dụng kỹ thuật **Resource Smoothing / điều chuyển RACI** trên các gói công việc sau (giữ nguyên mốc 05 tuần):

1. **Gói `3.1` (8.00 giờ – Tuần 3):** Chia tải từ Dev sang **TL (4.00 giờ)** viết script schema/seed + **Dev (2.00 giờ)** chuẩn hoá dữ liệu ảnh + **BA (2.00 giờ)** nhập thuộc tính món đồ mẫu.
2. **Gói `3.2` (12.00 giờ – Tuần 3):** Chia đôi **TL (6.00 giờ)** code Engine gợi ý Python & API gợi ý + **Dev (6.00 giờ)** code API tủ đồ, hồ sơ & upload ảnh.
3. **Gói `3.4` (5.00 giờ – Tuần 3):** **QA (3.00 giờ)** kiểm thử tích hợp + **PM (2.00 giờ)** rà soát tiến độ Tuần 3.
4. **Gói `4.1` (8.00 giờ – Tuần 4):** **Dev (6.00 giờ)** hoàn thiện Frontend/API phản hồi & lịch sử + **TL (2.00 giờ)** tinh chỉnh trọng số cá nhân hoá.
5. **Gói `4.4` (8.00 giờ – Tuần 4) & `5.1` (8.00 giờ – Tuần 5):** Ghép cặp **BA (5.00 giờ)** + **QA (3.00 giờ)** ở mỗi gói để chia đều tải thực nghiệm và phân tích số liệu.
6. **Gói `5.2` (12.00 giờ – Tuần 5):** **PM (8.00 giờ)** chủ trì báo cáo & rà soát + **BA (4.00 giờ)** viết phần kết quả nghiên cứu & slide.
7. **Gói `5.3` (10.00 giờ – Tuần 5):** **PM (6.00 giờ)** tổng rà soát PR + **QA (2.00 giờ)** kiểm tra chéo hồ sơ + **TL (2.00 giờ)** kiểm tra mã nguồn sạch trên Git.

### 4.1. Bảng so sánh Trước và Sau điều chỉnh

| Thành viên (Vai trò) | Available Hours | Trước điều chỉnh (`E` / `Util %`) | Sau điều chỉnh (`E` / `Util %`) | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :---: |
| Phùng Minh Anh (**PM**) | 45.00 giờ | 34.00 giờ (`75.56%`) | **28.00 giờ (`62.22%`)** | **Tối ưu (*Optimal*)** |
| Vũ Tuấn Khanh (**BA**) | 41.25 giờ | 26.00 giờ (`63.03%`) | **26.00 giờ (`63.03%`)** | **Tối ưu (*Optimal*)** |
| Đặng Xuân Minh (**TL**) | 45.00 giờ | 17.00 giờ (`37.78%`) | **31.00 giờ (`68.89%`)** | **Tối ưu (*Optimal*)** |
| Vũ Huy Hoàng (**Dev**) | 45.00 giờ | 50.00 giờ (`111.11%`) | **36.00 giờ (`80.00%`)** | **Tối ưu (*Optimal*)** |
| Trần Thị Anh Thư (**QA**) | 37.50 giờ | 23.00 giờ (`61.33%`) | **29.00 giờ (`77.33%`)** | **Tối ưu (*Optimal*)** |
| **Tổng / Chênh lệch Max–Min** | **213.75 giờ** | **150.00 giờ (`37.78%–111.11%`, lệch `73.33%`)** | **150.00 giờ (`62.22%–80.00%`, lệch `17.78%`)** | **100% Optimal (Lệch `<= 20%`)** |

### 4.2. Phân bổ giờ công sau cân bằng theo từng tuần (Đã làm phẳng đỉnh tuần – Resource Smoothing)

Để giải quyết triệt để các điểm quá tải cục bộ ở bảng phân bổ thô theo mốc tuần (TL Tuần 2 `13.00h`, Dev Tuần 3 `20.00h`, QA Tuần 4 `11.00h`, PM Tuần 5 `14.00h`), nhóm áp dụng **Resource Smoothing (gối đầu thực hiện sớm / rải đều trong khung 05 tuần)** mà không làm thay đổi tổng giờ `E = 150.00h`:

- **Tech Lead (31.00h, quỹ 9.00h/tuần):** Khởi tạo khung thiết kế ERD & API (`2.3`) sớm `2.00h` vào cuối Tuần 1; thực hiện trước phần khung script schema (`3.1`, `2.00h`) ở cuối Tuần 2 và dãn phần tinh chỉnh/đồng code kiểm thử cá nhân hoá (`4.1`) sang Tuần 4 (`+3.00h` thành `5.00h`).
- **Dev (36.00h, quỹ 9.00h/tuần):** Tận dụng trọn vẹn quỹ `9.00h` trống ở Tuần 2 để dựng khung Next.js + FastAPI và chuẩn hoá dữ liệu ảnh (`3.1`, `3.3` làm sớm); phần tối ưu giao diện/hỗ trợ kiểm tra trước nghiệm thu (`4.3`, `5.3`) chuyển `4.00h` sang Tuần 5.
- **QA (29.00h, quỹ 7.50h/tuần):** Chuẩn bị trước dữ liệu & kịch bản test tự động cho `4.2` (`3.50h`) ngay từ Tuần 3 song song với tích hợp bản lõi.
- **PM (28.00h, quỹ 9.00h/tuần) & BA (26.00h, quỹ 8.25h/tuần):** Dựng khung báo cáo `baocao_doan.pdf` và slide (`5.2`) từ Tuần 4 (`PM +6.00h`, `BA +1.00h`) để giảm áp lực Tuần 5.

| Thành viên | Quỹ tuần | Tuần 1 | Tuần 2 | Tuần 3 | Tuần 4 | Tuần 5 | Tổng 5 tuần |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Phùng Minh Anh (PM) | 9.00h | 6.00h | 6.00h | 2.00h | 6.00h | 8.00h | **28.00h** |
| Vũ Tuấn Khanh (BA) | 8.25h | 4.00h | 6.00h | 2.00h | 6.00h | 8.00h | **26.00h** |
| Đặng Xuân Minh (TL) | 9.00h | 6.00h | 9.00h | 9.00h | 5.00h | 2.00h | **31.00h** |
| Vũ Huy Hoàng (Dev) | 9.00h | 5.00h | 9.00h | 9.00h | 9.00h | 4.00h | **36.00h** |
| Trần Thị Anh Thư (QA) | 7.50h | 4.00h | 6.00h | 6.50h | 7.50h | 5.00h | **29.00h** |
| **Tổng cộng theo tuần** | **42.75h** | **25.00h** | **36.00h** | **28.50h** | **33.50h** | **27.00h** | **150.00h** |

*(100% thành viên ở tất cả các tuần đều có giờ công `<= Quỹ tuần`, không còn điểm quá tải cục bộ `> 100%`.)*

### 4.3. Dữ liệu đồng bộ lên GitHub Projects (Task 02)

Bảng dưới đây là giá trị `Estimate` (theo `E`) và phân công cập nhật cần đồng bộ lên các Issues tương ứng trên **GitHub Projects**:

| Mã WBS | Estimate (giờ) | Assignees sau cân bằng | Mốc Milestone (Tuần) |
| :-: | :-: | :--- | :-: |
| `1.1` – `1.6` | 3, 4, 5, 4, 4, 3 | PM (`1.1`, `1.6`), BA (`1.2`), Dev (`1.3`), TL (`1.4`), QA (`1.5`) | Tuần 1 |
| `2.1` – `2.5` | 6, 6, 6, 7, 6 | PM (`2.1`), BA (`2.2`), TL (`2.3`, `2.4`), QA (`2.5`) | Tuần 2 |
| `3.1` – `3.4` | 8, 12, 12, 5 | TL+Dev+BA (`3.1`), TL+Dev (`3.2`), Dev (`3.3`), QA+PM (`3.4`) | Tuần 3 |
| `4.1` – `4.4` | 8, 8, 5, 8 | Dev+TL (`4.1`), QA (`4.2`), Dev (`4.3`), BA+QA (`4.4`) | Tuần 4 |
| `5.1` – `5.3` | 8, 12, 10 | BA+QA (`5.1`), PM+BA (`5.2`), PM+QA+TL (`5.3`) | Tuần 5 |
