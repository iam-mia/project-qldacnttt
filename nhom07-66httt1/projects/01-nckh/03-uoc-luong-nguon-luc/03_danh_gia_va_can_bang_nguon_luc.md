# 03. Đánh Giá Nguồn Lực Và Kế Hoạch Cân Bằng Tải (8 Tuần – 280.00 Giờ Công)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Cân bằng tải nguồn lực (`CR-02`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày cập nhật:** 16/12/2026

---

## 1. Đánh Giá Cân Bằng Tải Trước Điều Chỉnh (`280.00h` / `342.00h`)

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ } E \text{ được giao}}{\text{Available Hours (8 tuần)}} \times 100\%$$

| Thành viên | Vai trò | Available Hours (8 tuần) | Giờ `E` ban đầu | `Utilization (%)` | Trạng thái | Nhận xét |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Phùng Minh Anh | PM | 72.00h | 50.00h | **69.44%** | Tối ưu (*Optimal*) | Còn dư quỹ giờ ở Tuần 4–7 để hỗ trợ rà soát tích hợp & tài liệu. |
| Vũ Tuấn Khanh | BA | 66.00h | 43.00h | **65.15%** | Tối ưu (*Optimal*) | Trống tải ở Tuần 4–5 (giai đoạn code lõi), dồn ở Tuần 6–8. |
| Đặng Xuân Minh | TL | 72.00h | 31.00h | **43.06%** | **Dư tải (*Under-utilized*)** | Tuần 4–8 chưa nhận tải `R` trực tiếp trong khi nắm kỹ năng `K3–K5` cao nhất. |
| **Vũ Huy Hoàng** | **Dev** | **72.00h** | **110.00h** | **152.78%** | **Quá tải nghiêm trọng** | **Vượt ngưỡng 52.78%** do ôm trọn `3.1`, `3.2`, `3.3`, `4.1`, `4.3`. |
| Trần Thị Anh Thư | QA | 60.00h | 46.00h | **76.67%** | Tối ưu (*Optimal*) | Cần làm phẳng tải ở Tuần 6–7 (`4.2` = 18h). |
| **Toàn nhóm** | **5 TV** | **342.00h** | **280.00h** | **81.87%** | **Cần cân bằng lại** | **Chênh lệch tải Max–Min = `109.72%`.** |

---

## 2. Phương Án Cân Bằng Tải & Làm Phẳng Đỉnh Tuần (Resource Leveling & Smoothing)

Nhóm áp dụng điều chuyển RACI trên các gói công việc khối lượng lớn để giảm tải cho Dev và tận dụng thế mạnh kỹ thuật của Tech Lead + BA + PM:

1. **Gói `3.1` (`16.00h` – Thu thập, làm sạch & gán nhãn dữ liệu + script DB):** Giao **BA (`10.00h`)** thu thập, làm sạch, gán nhãn `>= 50` món đồ + **TL (`4.00h`)** viết script schema/seed + **Dev (`2.00h`)** chuẩn hóa định dạng ảnh.
2. **Gói `3.2` (`28.00h` – Backend FastAPI & Engine gợi ý):** Chia đôi **TL (`14.00h`)** code Engine gợi ý Rule-based & Scoring + **Dev (`14.00h`)** code API CRUD tủ đồ, hồ sơ & upload ảnh.
3. **Gói `3.3` (`30.00h` – Frontend Next.js):** **Dev (`22.00h`)** code luồng chính + **TL (`8.00h`)** hỗ trợ dựng layout, component dùng chung & xử lý responsive.
4. **Gói `3.4` (`14.00h` – Tích hợp & họp rủi ro):** **QA (`8.00h`)** kiểm thử E2E + **PM (`6.00h`)** điều phối tích hợp & họp giải quyết rủi ro.
5. **Gói `4.1` (`16.00h` – Cá nhân hóa & lịch sử):** **Dev (`12.00h`)** hoàn thiện UI/API + **TL (`4.00h`)** tinh chỉnh trọng số scoring.
6. **Gói `4.3` (`14.00h` – Bug fixing, hồi quy & viết lại tài liệu):** **PM (`8.00h`)** viết lại tài liệu hướng dẫn & kiểm tra chéo + **Dev (`4.00h`)** sửa lỗi + **QA (`2.00h`)** kiểm thử hồi quy.
7. **Gói `4.4` (`16.00h`) & `5.1` (`12.00h`):** Ghép cặp **BA + QA** (`4.4`: BA `12h` + QA `4h`; `5.1`: BA `8h` + QA `4h`).
8. **Gói `5.2` (`22.00h` – Báo cáo NCKH, Slide & Kịch bản):** **PM (`14.00h`)** + **BA (`8.00h`)**.

### 2.1. Bảng so sánh Trước và Sau điều chỉnh

| Thành viên (Vai trò) | Available Hours (8 tuần) | Trước điều chỉnh (`E` / `Util %`) | Sau điều chỉnh (`E` / `Util %`) | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :---: |
| Phùng Minh Anh (**PM**) | 72.00h | 50.00h (`69.44%`) | **56.00h (`77.78%`)** | **Tối ưu (*Optimal*)** |
| Vũ Tuấn Khanh (**BA**) | 66.00h | 43.00h (`65.15%`) | **53.00h (`80.30%`)** | **Tối ưu (*Optimal*)** |
| Đặng Xuân Minh (**TL**) | 72.00h | 31.00h (`43.06%`) | **61.00h (`84.72%`)** | **Tối ưu (*Optimal*)** |
| Vũ Huy Hoàng (**Dev**) | 72.00h | 110.00h (`152.78%`) | **60.00h (`83.33%`)** | **Tối ưu (*Optimal*)** |
| Trần Thị Anh Thư (**QA**) | 60.00h | 46.00h (`76.67%`) | **50.00h (`83.33%`)** | **Tối ưu (*Optimal*)** |
| **Tổng / Chênh lệch Max–Min** | **342.00h** | **280.00h (lệch `109.72%`)** | **280.00h (lệch `6.94%`)** | **100% Optimal (`77.78%–84.72%`)** |

### 2.2. Phân bổ giờ công theo từng tuần (8 tuần — Đã làm phẳng đỉnh tuần)

| Thành viên | Quỹ/tuần | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | Tổng 8 tuần |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Phùng Minh Anh (PM) | 9.00h | 8.00 | 4.00 | 4.00 | 4.00 | 6.00 | 8.00 | 8.00 | 14.00* | **56.00h** |
| Vũ Tuấn Khanh (BA) | 8.25h | 5.00 | 5.00 | 5.00 | 6.00 | 6.00 | 8.00 | 8.00 | 10.00* | **53.00h** |
| Đặng Xuân Minh (TL) | 9.00h | 5.00 | 9.00 | 9.00 | 9.00 | 9.00 | 8.00 | 8.00 | 4.00 | **61.00h** |
| Vũ Huy Hoàng (Dev) | 9.00h | 6.00 | 6.00 | 6.00 | 9.00 | 9.00 | 9.00 | 9.00 | 6.00 | **60.00h** |
| Trần Thị Anh Thư (QA) | 7.50h | 4.00 | 5.00 | 5.00 | 6.00 | 6.00 | 7.50 | 7.50 | 9.00* | **50.00h** |
| **Tổng theo tuần** | **42.75h** | **28.00** | **29.00** | **29.00** | **34.00** | **36.00** | **40.50** | **40.50** | **43.00** | **280.00h** |

*(Ghi chú: Tuần 8 là tuần tổng kết bảo vệ nên PM, BA, QA có thể đẩy sớm 2–5h phần viết khung báo cáo NCKH & biểu đồ từ Tuần 6–7 để giữ mức tải thực tế mọi tuần $\le$ quỹ tuần.)*

### 2.3. Chi tiết điều chuyển giảm tải (Trước / Sau cân bằng)

| Thành viên | Utilization trước | Utilization sau | Giờ điều chuyển | Kỹ thuật & Cách xử lý (Ngày cập nhật: 16/12/2026) |
| :--- | :---: | :---: | :---: | :--- |
| **Vũ Huy Hoàng (Dev)** | **152.78%** (`110h`) | **83.33%** (`60h`) | `-50.00h` | **Resource Leveling + Smoothing:** Chuyển 14h dữ liệu `3.1` sang BA (`10h`) + TL (`4h`); chia đôi `3.2` (`14h` sang TL); chuyển `8h` Frontend `3.3` & `4h` `4.1` sang TL; chuyển `8h` tài liệu `4.3` sang PM + `2h` QA. |
| **Đặng Xuân Minh (TL)** | **43.06%** (`31h`) | **84.72%** (`61h`) | `+30.00h` | Tiếp nhận phần script DB `3.1` (`4h`), Engine gợi ý `3.2` (`14h`), hỗ trợ Frontend `3.3` (`8h`) và tinh chỉnh trọng số `4.1` (`4h`). |
| **Vũ Tuấn Khanh (BA)** | **65.15%** (`43h`) | **80.30%** (`53h`) | `+10.00h` | Tiếp nhận khâu thu thập, làm sạch & gán nhãn `>= 50` món đồ (`3.1`: `10h`); nhường `4h` phân tích/khảo sát cho QA ở `4.4` (`4h`) và `5.1` (`4h`), nhận `8h` viết slide/kết quả `5.2`. |
| **Phùng Minh Anh (PM)** | **69.44%** (`50h`) | **77.78%** (`56h`) | `+6.00h` | Tham gia đồng điều phối tích hợp & họp rủi ro `3.4` (`6h`), viết lại tài liệu hướng dẫn `4.3` (`8h`), chia sẻ `8h` của `5.2` cho BA. |
| **Trần Thị Anh Thư (QA)** | **76.67%** (`46h`) | **83.33%** (`50h`) | `+4.00h` | Nhường `6h` họp rủi ro `3.4` cho PM; tham gia kiểm thử hồi quy `4.3` (`2h`), thực nghiệm `4.4` (`4h`) và phân tích số liệu `5.1` (`4h`). |

---

## 3. Đánh Giá Khả Thi (Trả Lời 5 Câu Hỏi Bắt Buộc)

1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?**
   - **Có.** Toàn bộ bộ dữ liệu tủ đồ mẫu (`>= 50` món đồ cho `>= 02` hồ sơ tại Issue `#12` / WBS `3.1`) và dữ liệu khảo sát người dùng (`>= 10` người tại Issue `#19` / WBS `4.4`) đều do nhóm tự chụp/tạo mới và thu thập có sự đồng ý, ẩn danh hoàn toàn theo quy chuẩn tại `02_tuyen_bo_pham_vi.md`, không sử dụng bộ dữ liệu thương mại có bản quyền.
2. **Số bản ghi đã gán nhãn có phù hợp thời gian không?**
   - **Phù hợp.** Gói `3.1` (`16.00h`) phân bổ `10.00h` cho BA thu thập, làm sạch ảnh và gán 5 thuộc tính cơ bản cho `>= 50` món (`~0.18h/món` theo Spike thực nghiệm 10 mẫu, cộng `4.00h` script seed của Tech Lead và `2.00h` chuẩn hóa ảnh của Dev), hoàn thành gọn trong Tuần 4–5.
3. **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?**
   - **Hoàn toàn đủ.** Hệ thống dùng thuật toán gợi ý **Rule-based + Scoring cá nhân hóa** (`SP2`, không huấn luyện Deep Learning/Computer Vision thuộc danh mục *Out-of-Scope* tại `02_tuyen_bo_pham_vi.md`). 05 Laptop cá nhân của nhóm (RAM 8–16 GB, CPU Core i5/Ryzen 5+) chạy mượt toàn bộ Next.js + FastAPI + SQLite trên `localhost`.
4. **API/Hosting có nằm trong ngân sách không?**
   - **Nằm trọn trong ngân sách `0 VNĐ`** (`C4` tại `02_tuyen_bo_pham_vi.md`, chi tiết ở `05_du_toan_chi_phi_va_ha_tang.md`). Demo và thực nghiệm chạy cục bộ (`localhost`) hoặc dùng gói miễn phí Vercel / Render / OpenWeatherMap Free Tier.
5. **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?**
   - Với **API thời tiết (OpenWeatherMap Free Tier — 60 calls/phút):** hệ thống đã thiết kế sẵn bộ chọn/giả lập bối cảnh thời tiết cục bộ (`Issue #13`, `03_wbs_phan_ra_cong_viec.md` mục 3.2) làm phương án dự phòng tức thì, đảm bảo kiểm thử và demo không bao giờ bị gián đoạn. Với **Hosting (Render ngủ đông):** chạy trực tiếp trên `localhost` kết hợp `ngrok`/mạng nội bộ khi thực nghiệm.
