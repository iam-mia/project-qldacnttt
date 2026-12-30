# 02. Dự Toán Chi Phí, Phân Bổ PV, Phân Tích EVM Và Sổ Đăng Ký Rủi Ro

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`) · **Nhiệm vụ:** Đồ án Cuối kỳ (`FINAL-02`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Đặng Xuân Minh (`XuanMinh833` – Tech Lead) · **Ngày lập:** 30/12/2026 · **Issue liên kết:** `Closes #25`  
> **Kho lưu trữ:** `https://github.com/iam-mia/project-qldacnttt` (nhánh `nhom07-66httt1`) · **GitHub Project:** [Project #8](https://github.com/users/iam-mia/projects/8)  
> **Tham chiếu:** [`01_tong_hop_du_an_va_baseline.md`](01_tong_hop_du_an_va_baseline.md), [`05_du_toan_chi_phi_va_ha_tang.md`](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md), [`07_phan_tich_skill_gap_va_spof.md`](../03-uoc-luong-nguon-luc/07_phan_tich_skill_gap_va_spof.md), [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md)

---

## 1. Dự Toán Chi Phí & Tổng Ngân Sách Cơ Sở (`BAC`)

### 1.1. Dự toán chi phí nhân công quy đổi (khung Junior/Fresher IT VN `150k–250k VNĐ/h`)

Khối lượng giờ công giữ nguyên theo **Resource Baseline (`CR-03`)** tại Task 03 (**22 gói WBS**, **338 giờ** trong 10 tuần).

| STT | Vai trò | Thành viên (GitHub) | Số giờ (h) | Đơn giá quy đổi (VNĐ/h) | Thành tiền quy đổi (VNĐ) | Thực chi tiền mặt |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **PM** | Phùng Minh Anh (`iam-mia`) | 65 | 200.000 | 13.000.000 | 0 VNĐ |
| 2 | **BA** | Vũ Tuấn Khanh (`tuankhanh594`) | 61 | 160.000 | 9.760.000 | 0 VNĐ |
| 3 | **Tech Lead** | Đặng Xuân Minh (`XuanMinh833`) | 76 | 220.000 | 16.720.000 | 0 VNĐ |
| 4 | **Dev** | Vũ Huy Hoàng (`HuyHoang5906`) | 76 | 190.000 | 14.440.000 | 0 VNĐ |
| 5 | **QA** | Trần Thị Anh Thư (`ahnhtu22`) | 60 | 160.000 | 9.600.000 | 0 VNĐ |
| | **Tổng nhân công** | | **338** | **TB: 187.929** | **63.520.000** | **0 VNĐ** |

> Đơn giá trung bình gia quyền = `63.520.000 / 338 = 187.928,99 ≈ 187.929 VNĐ/h`.

### 1.2. Dự phòng hạ tầng Cloud/VPS và tổng hợp `BAC`

| Khoản mục | Chi tiết | Giá trị quy đổi / dự toán (VNĐ) | Thực chi mặc định |
| :--- | :--- | :---: | :---: |
| **1. Chi phí nhân công** | 338 giờ × đơn giá TB `187.929 VNĐ/h` | 63.520.000 | 0 VNĐ |
| **2. Dự phòng hạ tầng Cloud/VPS** | Google Colab Pro `~250.000 VNĐ` (nếu hết quota Free T4) + VPS cơ bản `~150.000 VNĐ/tháng` (nếu Render Free ngủ đông ảnh hưởng demo). Mặc định dùng Free Tier (Colab/Kaggle GPU, Supabase, Cloudinary, Render, OpenWeatherMap). | 400.000 | 0 VNĐ *(Free Tier)* |
| **Tổng trước dự phòng** | `(1) + (2)` | **63.920.000** | **0 VNĐ** |
| **3. Dự phòng rủi ro (10%)** | `10% × 63.920.000` (Contingency Reserve) | 6.392.000 | 0 VNĐ |
| **Tổng ngân sách (`BAC`)** | **`(1) + (2) + (3)`** | **70.312.000** | **0 VNĐ** |

### 1.3. Giải thích khác biệt so với dự toán thực tập sinh tại Task 03

| Tiêu chí | Task 03 (`05_du_toan_chi_phi_va_ha_tang.md`) | Tệp 02 — Đồ án Cuối kỳ (`CSE392`) |
| :--- | :--- | :--- |
| **Cấp bậc tham chiếu** | Lương thuần thực tập sinh / Fresher IT Việt Nam | Đơn giá quy đổi đầy đủ khung **Junior/Fresher IT VN** (tính cả chi phí vận hành, quản lý, phúc lợi) |
| **Khung đơn giá** | `70.000 – 90.000 VNĐ/h` | `150.000 – 250.000 VNĐ/h` (TB `187.929 VNĐ/h`) |
| **Hạ tầng Cloud/VPS (`400.000 VNĐ`)** | Ghi riêng phần dự phòng, không cộng vào tổng nhân công | Cộng trực tiếp vào cơ sở tính `BAC` để kiểm soát đồng bộ |
| **Tỷ lệ dự phòng rủi ro** | `15%` (`3.988.500 VNĐ`) | `10%` (`6.392.000 VNĐ`) |
| **Tổng dự toán** | `30.578.500 VNĐ` (`26.590.000` + `15%`) | **`70.312.000 VNĐ` (`BAC`)** |
| **Khối lượng giờ & thực chi** | `338 giờ` · thực chi mặc định **`0 VNĐ`** | **`338 giờ`** · thực chi mặc định **`0 VNĐ`** |

**Kết luận:** Việc thay đổi sang `BAC = 70.312.000 VNĐ` **chỉ chuẩn hoá mặt bằng định giá theo chuẩn Đồ án Cuối kỳ `CSE392`**, không làm thay đổi phạm vi (`22 gói WBS`), giờ công (`338h`) hay chi phí thực chi mặc định (`0 VNĐ` trên Free Tier).

---

## 2. Phân Bổ Giá Trị Kế Hoạch (`PV`) Theo 5 Milestone

### 2.1. Quy tắc phân bổ
- Đơn giá phân bổ giờ công đã bao gồm dự phòng `10%`:
  `Đơn giá phân bổ = (63.520.000 × 1,10) / 338 = 69.872.000 / 338 ≈ 206.721,89 VNĐ/h`
- Dự phòng hạ tầng Cloud/VPS đã bao gồm dự phòng `10%` được phân bổ toàn bộ vào **M3** (giai đoạn huấn luyện AI/ML trên Cloud GPU, dựng PostgreSQL/Storage và Backend FastAPI):
  `400.000 × 1,10 = 440.000 VNĐ`

### 2.2. Bảng phân bổ `PV` theo 5 Milestone (khớp đúng `BAC = 70.312.000 VNĐ`)

| Milestone | Tên giai đoạn & Gói WBS | Khung ngày (`Baseline`) | Số giờ (h) | Nhân công + 10% (VNĐ) | Hạ tầng + 10% (VNĐ) | `PV` kỳ (VNĐ) | `PV` lũy kế (VNĐ) | Tỷ trọng `% BAC` |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **M1** | Khởi tạo & xác định phạm vi (`1.1–1.6`) | `2026-12-05` → `2026-12-12` | 28 | 5.788.213 | 0 | **5.788.213** | 5.788.213 | 8,23% |
| **M2** | Kế hoạch & thiết kế hệ thống (`2.1–2.5`) | `2026-12-10` → `2026-12-23` | 66 | 13.643.645 | 0 | **13.643.645** | 19.431.858 | 19,40% |
| **M3** | Dữ liệu, Cloud AI & Mobile lõi (`3.1–3.4`) | `2026-12-17` → `2027-01-12` | 114 | 23.566.296 | 440.000 | **24.006.296** | 43.438.154 | 34,14% |
| **M4** | Hoàn thiện, kiểm thử & thực nghiệm (`4.1–4.4`) | `2027-01-11` → `2027-02-02` | 79 | 16.331.030 | 0 | **16.331.030** | 59.769.184 | 23,23% |
| **M5** | Tổng kết, báo cáo & nghiệm thu (`5.1–5.3`) | `2027-02-01` → `2027-02-11` | 51 | 10.542.816* | 0 | **10.542.816** | **70.312.000** | 14,99% |
| | **Tổng cộng** | **`69 ngày lịch`** | **338** | **69.872.000** | **440.000** | **70.312.000** | **70.312.000** | **100%** |

> *Ghi chú làm tròn: `M5` tính chính xác là `10.542.816,57 VNĐ`; điều chỉnh giảm `1 VNĐ` bù làm tròn các mốc trước để đảm bảo **Tổng `PV` = `70.312.000 VNĐ` = `BAC`** (chênh lệch **`0 VNĐ`**).*

### 2.3. Đường cong ngân sách kế hoạch (PV S-Curve)

```mermaid
xychart-beta
    title "Duong cong PV luy ke theo 5 Milestone (Trieu VND)"
    x-axis ["M1 (28h)", "M2 (66h)", "M3 (114h)", "M4 (79h)", "M5 (51h)"]
    y-axis "Gia tri luy ke (Trieu VND)" 0 --> 75
    bar [5.79, 13.64, 24.01, 16.33, 10.54]
    line [5.79, 19.43, 43.44, 59.77, 70.31]
```

---

## 3. Phân Tích EVM Giả Lập Tại Mốc 50% Thời Gian

### 3.1. Giả định đầu vào (giữa dự án — khoảng ngày 35/69, cuối giai đoạn `M3`)

- **`BAC`** (Budget at Completion): **`70.312.000 VNĐ`**
- **`PV`** (Planned Value — `50% BAC`): **`35.156.000 VNĐ`**
- **`EV`** (Earned Value — `45% BAC`): **`31.640.400 VNĐ`** *(giả lập gói `3.3` Mobile React Native/Expo chậm do lỗi `image_url`)*
- **`AC`** (Actual Cost — `48% BAC`): **`33.749.760 VNĐ`** *(giả lập tăng giờ sửa lỗi & nguy cơ phải dùng quota Cloud trả phí)*

### 3.2. Tính toán đầy đủ 6 chỉ số EVM

| STT | Chỉ số | Công thức | Phép tính | Kết quả | Đánh giá trạng thái |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **`SV`** *(Schedule Variance)* | `EV − PV` | `31.640.400 − 35.156.000` | **`-3.515.600 VNĐ`** | `< 0`: **Chậm tiến độ** (thiếu 5% khối lượng kế hoạch) |
| 2 | **`CV`** *(Cost Variance)* | `EV − AC` | `31.640.400 − 33.749.760` | **`-2.109.360 VNĐ`** | `< 0`: **Vượt chi phí** (đang chi vượt 3% giá trị hoàn thành) |
| 3 | **`SPI`** *(Schedule Performance Index)* | `EV / PV` | `31.640.400 / 35.156.000` | **`0,90`** | `< 1`: Đạt **90%** tốc độ tiến độ kế hoạch |
| 4 | **`CPI`** *(Cost Performance Index)* | `EV / AC` | `31.640.400 / 33.749.760` | **`0,94`** *(chính xác: `45/48 = 0,9375`)* | `< 1`: Mỗi `1 VNĐ` chi ra chỉ tạo `0,9375 VNĐ` giá trị |
| 5 | **`EAC`** *(Estimate at Completion)* | `BAC / CPI` | `70.312.000 / 0,9375` | **`74.999.467 VNĐ`** | Dự báo tổng chi phí khi hoàn thành **vượt `BAC`** |
| 6 | **`VAC`** *(Variance at Completion)* | `BAC − EAC` | `70.312.000 − 74.999.467` | **`-4.687.467 VNĐ`** | `< 0`: Nguy cơ thiếu hụt **`4.687.467 VNĐ`** khi đóng dự án |

> *Ghi chú tính toán:* `EAC` và `VAC` được tính từ giá trị `CPI` chính xác chưa làm tròn (`45/48 = 0,9375` → `70.312.000 / 0,9375 = 74.999.466,67 ≈ 74.999.467 VNĐ`) để tránh sai số dây chuyền do làm tròn trung gian.

### 3.3. Đề xuất 02 hành động điều chỉnh cụ thể

| STT | Hành động điều chỉnh | Mục tiêu chỉ số | Nội dung triển khai cụ thể & liên kết Task 03–04 | Người chịu trách nhiệm |
| :-: | :--- | :---: | :--- | :--- |
| **1** | **Tối ưu tiến độ bằng Fast Tracking + Crashing (gói `3.3`)** | Kéo **`SPI`: `0,90` → `1,00`** | Áp dụng phương án **kết hợp** tại [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) (Mục 2.2):<br>• **Fast Tracking (rút 3 ngày):** Chốt cứng API Contract & Mock JSON cho `GET /api/items`, `POST /api/items`, `POST /api/recommendations` để FE chạy song song BE sớm (`SS+6d` → `SS+3d`).<br>• **Crashing (rút 4 ngày):** TL đảm nhận các component dùng chung (`8h` đã phân bổ, không nhân đôi giờ), QA kiểm thử sớm trên Expo Go theo từng bản dựng ổn định (bổ sung `+4h` từ quỹ dự phòng: 2h T4 + 2h T5).<br>• Giữ tổng thời lượng đường găng `D_CP = 69 ngày`, không cắt kiểm thử hồi quy `4.3`. | Dev (`HuyHoang5906`), TL (`XuanMinh833`), QA (`ahnhtu22`) |
| **2** | **Kiểm soát chặt chi phí quy đổi & hạ tầng Cloud Colab/VPS** | Kéo **`CPI`: `0,9375` → `≥ 1,00`** | • Duy trì **thực chi `0 VNĐ` trên Free Tier**: chạy chéo **Google Colab Free T4 ↔ Kaggle GPU (`30h/tuần`)**, lưu checkpoint mô hình định kỳ lên Google Drive; nén ảnh đầu vào `≤ 300 KB/ảnh` hoặc tách sang Cloudinary Free (`25 GB`) nếu Supabase chạm ngưỡng `1 GB`.<br>• **Cổng kiểm soát ngân sách dự phòng `400.000 VNĐ`:** chỉ chi `~250.000 VNĐ` (Colab Pro) hoặc `~150.000 VNĐ` (VPS) khi có phê duyệt của PM và minh chứng chạm trần Free Tier.<br>• Rà soát giờ công thực tế (`AC`) định kỳ mỗi tuần, chặn phát sinh *Out-of-Scope* qua quy trình Change Request (`1.6`) để ngăn rework. | TL (`XuanMinh833`), PM (`iam-mia`) |

---

## 4. Sổ Đăng Ký Rủi Ro (`Risk Register` — 10 Rủi Ro Thực Tế)

### 4.1. Thang đánh giá xác suất (`P`), tác động (`I`) và ngưỡng mức độ
- **Thang `P` (Xác suất xảy ra):** `1` (Rất thấp `<10%`) · `2` (Thấp `10–30%`) · `3` (Trung bình `30–50%`) · `4` (Cao `50–75%`) · `5` (Rất cao `>75%`)
- **Thang `I` (Mức độ tác động tới tiến độ/chi phí/chất lượng):** `1` (Không đáng kể) · `2` (Nhẹ) · `3` (Trung bình) · `4` (Lớn) · `5` (Nghiêm trọng — ảnh hưởng trực tiếp đường găng/hạn nộp)
- **Điểm rủi ro (`R = P × I`):** **Cao (`15–25`)** · **Trung bình (`8–12`)** · **Thấp (`1–6`)**

### 4.2. Bảng Risk Register (10 rủi ro của SmartOutfit)

| Mã | Mô tả rủi ro & gói WBS | `P` | `I` | `P×I` | Mức | Chiến lược | Kế hoạch phòng ngừa / ứng phó cụ thể | Risk Owner | GitHub Issue |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: |
| **`RISK-01`** | Xung đột thư viện Mobile React Native/Expo & lỗi trường `image_url` (`3.3`, `σ_D = 2,72 ngày` lớn nhất đường găng) | 4 | 5 | **20** | **Cao** | **Mitigate** | Khoá phiên bản package trong `package.json`, chốt cứng API Contract & Mock JSON, chạy song song FE/BE (`Fast Tracking`) và huy động TL/QA (`Crashing`). | Vũ Huy Hoàng (`HuyHoang5906`) | [#30](https://github.com/iam-mia/project-qldacnttt/issues/30) |
| **`RISK-02`** | Gián đoạn phiên / hết quota Google Colab GPU & laptop TL chỉ có `4 GB RAM` (`3.2`) | 4 | 4 | **16** | **Cao** | **Mitigate** *(+ Contingency)* | 100% huấn luyện AI/ML chạy trên Cloud; luân phiên Colab ↔ Kaggle GPU (`30h/tuần`), lưu checkpoint lên Drive định kỳ; dự phòng `250.000 VNĐ` mua Colab Pro 1 tháng nếu thiếu quota; bố trí máy `≥ 8 GB RAM` khi TL cần backup `3.3`/`3.4`. | Đặng Xuân Minh (`XuanMinh833`) | [#31](https://github.com/iam-mia/project-qldacnttt/issues/31) |
| **`RISK-03`** | Trùng lịch thi cuối kỳ (Tuần 4–6) & nghỉ Tết Nguyên Đán (Tuần 9–10); xác suất kịp hạn Baseline mới đạt `57,52%` (`Z = +0,19`) | 3 | 5 | **15** | **Cao** | **Mitigate** | Đẩy sớm `2h` khung báo cáo từ Tuần 9–10 sang Tuần 7–8 (PM & BA mỗi người `1h/tuần`), kích hoạt Backup đạt Skill `≥ 3/5`, chốt lịch trực và bàn giao trước kỳ nghỉ Tết. | Phùng Minh Anh (`iam-mia`) | [#32](https://github.com/iam-mia/project-qldacnttt/issues/32) |
| **`RISK-04`** | Rủi ro điểm lỗi đơn lẻ (**SPOF-01, SPOF-02, SPOF-03**) ở `3.3`, `3.2`, `4.2` khi thành viên chính bận đột xuất | 3 | 4 | **12** | **TB** | **Mitigate** | Pair-work giữa Dev–TL (`3.2`, `3.3`) và phân công PM chạy thử một phần Test Cases (`4.2`); kích hoạt người dự phòng nếu thành viên chính không cập nhật Issue/commit trong `2 ngày`. | Phùng Minh Anh (`iam-mia`) & Đặng Xuân Minh (`XuanMinh833`) | — |
| **`RISK-05`** | Lỗ hổng kỹ năng (**Skill Gap**) khi ghép nối Mobile–FastAPI–PostgreSQL–AI (`GAP-01`, `3.4`) và dựng máy sạch (`GAP-03`, `4.3`) | 3 | 4 | **12** | **TB** | **Mitigate** | Điều chuyển Dev (`4h`) và TL (`3h`) trực tiếp ghép hệ thống ở `3.4`; Dev kèm PM `1h` chạy thử từ `README.md` + `.env.example` trên máy sạch ở `4.3`. | Đặng Xuân Minh (`XuanMinh833`) & Trần Thị Anh Thư (`ahnhtu22`) | — |
| **`RISK-06`** | Supabase DB (`500 MB`) / Storage (`1 GB`) chạm trần hoặc Render Free ngủ đông sau 15 phút làm thời gian gợi ý `> 3 giây` | 3 | 3 | **9** | **TB** | **Transfer** | Chuyển lưu trữ ảnh sang hạ tầng **Cloudinary Free (`25 GB`)** khi vượt hạn mức Supabase và nén ảnh `≤ 300 KB/ảnh`; dùng Backend cục bộ qua `ngrok`/LAN hoặc VPS dự phòng (`150.000 VNĐ`) khi bảo vệ. | Vũ Huy Hoàng (`HuyHoang5906`) | — |
| **`RISK-07`** | Phát sinh yêu cầu ngoài phạm vi (**Scope Creep**: AR/VR 3D Try-On, GPS thời tiết tự động như `CR-01`, TMĐT) làm vỡ lịch `69 ngày` | 2 | 4 | **8** | **TB** | **Avoid** | Từ chối ngay mọi tính năng thuộc danh mục *Out-of-Scope* đã khóa; áp dụng nghiêm quy trình Change Request (`1.6`), chỉ đưa vào backlog giai đoạn sau khi có phê duyệt của PM. | Phùng Minh Anh (`iam-mia`) | — |
| **`RISK-08`** | OpenWeatherMap API hết hạn mức miễn phí, phản hồi chậm hoặc mất kết nối mạng trong buổi thử nghiệm / demo | 2 | 4 | **8** | **TB** | **Mitigate** | Tích hợp sẵn bộ chọn/giả lập thời tiết cục bộ trong Backend FastAPI làm phương án dự phòng (`fallback`), cache phản hồi theo khu vực để giảm số lượng request API. | Đặng Xuân Minh (`XuanMinh833`) | — |
| **`RISK-09`** | Không tuyển đủ `≥ 10` người dùng thật ở gói `4.4` hoặc dữ liệu đo thời gian chọn đồ bị thiếu / nhiễu | 2 | 4 | **8** | **TB** | **Mitigate** | Lập danh sách người dùng thử từ cuối Tuần 6 (bạn cùng lớp/nhóm sinh viên), chuẩn hoá biểu mẫu đo thời gian & kịch bản thử nghiệm trước `4.4`, bố trí QA hỗ trợ đo trực tiếp. | Vũ Tuấn Khanh (`tuankhanh594`) | — |
| **`RISK-10`** | Ảnh Kaggle không đồng nhất góc chụp hoặc sai lệch nhẹ giữa người gán nhãn (`3.1`), ảnh hưởng nhỏ độ chính xác mô hình | 2 | 3 | **6** | **Thấp** | **Accept** | Chấp nhận mức sai số nhỏ đối với đồ án nguyên mẫu sinh viên; QA kiểm tra chéo mẫu `30 ảnh` theo quy ước nhãn trước khi huấn luyện (mục tiêu khớp `≥ 90%`) và theo dõi thêm ở bước đánh giá `5.1`. | Vũ Tuấn Khanh (`tuankhanh594`) | — |

### 4.3. Tổng hợp liên kết 3 rủi ro mức cao trên GitHub (`risk:high`)
- **`RISK-01` (`P×I = 20`):** https://github.com/iam-mia/project-qldacnttt/issues/30
- **`RISK-02` (`P×I = 16`):** https://github.com/iam-mia/project-qldacnttt/issues/31
- **`RISK-03` (`P×I = 15`):** https://github.com/iam-mia/project-qldacnttt/issues/32