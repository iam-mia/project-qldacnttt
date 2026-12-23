# 03. Đánh Giá Nguồn Lực, Phân Công Backup Và Kế Hoạch Cân Bằng Tải (10 Tuần – 338.00h)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Cân bằng tải & Backup (`CR-03`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày cập nhật:** 23/12/2026

---

## 1. Đánh Giá Cân Bằng Tải Trước Và Sau Điều Chỉnh (`338.00h` / `427.50h` – 10 Tuần)

| Thành viên (Vai trò) | Available Hours (10 tuần) | Trước cân bằng (`E` / `Util %`) | Sau cân bằng (`E` / `Util %`) | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :---: |
| Phùng Minh Anh (**PM**) | 90.00h | 55.00h (`61.11%`) | **65.00h (`72.22%`)** | **Tối ưu (*Optimal*)** |
| Vũ Tuấn Khanh (**BA**) | 82.50h | 73.00h (`88.48%` – Cận biên) | **61.00h (`73.94%`)** | **Tối ưu (*Optimal*)** |
| Đặng Xuân Minh (**TL**) | 90.00h | 73.00h (`81.11%`) | **76.00h (`84.44%`)** | **Tối ưu (*Optimal*)** |
| Vũ Huy Hoàng (**Dev**) | 90.00h | 83.00h (`92.22%` – Cận biên) | **76.00h (`84.44%`)** | **Tối ưu (*Optimal*)** |
| Trần Thị Anh Thư (**QA**) | 75.00h | 54.00h (`72.00%`) | **60.00h (`80.00%`)** | **Tối ưu (*Optimal*)** |
| **Tổng / Chênh lệch Max–Min** | **427.50h** | **338.00h (lệch `31.11%`)** | **338.00h (lệch `12.22%`)** | **100% Optimal (`72.22%–84.44%`)** |

---

## 2. Phân Bổ Giờ Công Theo Tuần & Phương Án Backup Theo Skill Matrix

### 2.1. Bảng phân bổ 10 tuần (Resource Leveling & Smoothing)

| Thành viên | Quỹ/tuần | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | Tổng 10 tuần |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Phùng Minh Anh (PM) | 9.00h | 8.0 | 5.0 | 5.0 | 4.0 | 4.0 | 5.0 | 7.0 | 7.0 | 10.0* | 10.0* | **65.00h** |
| Vũ Tuấn Khanh (BA) | 8.25h | 5.0 | 6.0 | 6.0 | 5.0 | 5.0 | 4.0 | 6.0 | 6.0 | 9.0* | 9.0* | **61.00h** |
| Đặng Xuân Minh (TL) | 9.00h | 5.0 | 9.0 | 9.0 | 9.0 | 9.0 | 9.0 | 9.0 | 9.0 | 4.0 | 4.0 | **76.00h** |
| Vũ Huy Hoàng (Dev) | 9.00h | 6.0 | 4.0 | 4.0 | 9.0 | 9.0 | 9.0 | 9.0 | 9.0 | 9.0 | 8.0 | **76.00h** |
| Trần Thị Anh Thư (QA) | 7.50h | 4.0 | 6.0 | 6.0 | 5.0 | 5.0 | 6.0 | 7.5 | 7.5 | 6.5 | 6.5 | **60.00h** |
| **Tổng theo tuần** | **42.75h** | **28.0** | **30.0** | **30.0** | **32.0** | **32.0** | **33.0** | **38.5** | **38.5** | **38.5** | **37.5** | **338.00h** |

*(Ghi chú: Tuần 9–10, PM và BA có thể đẩy sớm 2–3h phần viết khung báo cáo NCKH từ Tuần 7–8 để giữ mọi tuần `<=` quỹ tuần.)*

### 2.2. Nguyên tắc kích hoạt Backup theo Skill Matrix (phòng trường hợp thành viên nghỉ)
- Bảng phân công Backup chi tiết cho cả 22 gói nằm tại Mục 3 của `04_raci_va_kiem_soat_pham_vi.md` và Mục 3.1 của `01_co_cau_va_nang_luc_nguon_luc.md`:
  - **Nhóm Mobile (`3.3`, `4.1`):** Dev (`K6=4/5`) làm chính → **Tech Lead (`K6=3/5`) làm Backup** (không giao cho BA/QA vì `K6=2/5`).
  - **Nhóm Cloud AI/ML & PostgreSQL (`2.3`, `2.4`, `3.2`):** Tech Lead (`K3=4, K4=4`) làm chính → **Dev (`K3=3, K4=3`) làm Backup** (không giao cho BA/PM vì `K3, K4=2/5`).
  - **Nhóm Dữ liệu & Nghiệp vụ (`1.2`, `2.2`, `3.1`, `4.4`, `5.1`):** BA (`K2=4/5`) làm chính → **QA (`K2=3, K7=4`) hoặc PM (`K2=3, K8=4`) làm Backup**.
  - **Nhóm Kiểm thử QA (`2.5`, `3.4`, `4.2`):** QA (`K7=4/5`) làm chính → **PM (`K7=3/5`) hoặc BA (`K7=3/5`) làm Backup**.

---

## 3. Đánh Giá Khả Thi (Trả Lời 5 Câu Hỏi Bắt Buộc)

1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?**
   - **Có.** Nhóm sử dụng 02 nguồn công khai uy tín trên Kaggle: **Fashion Product Images (Small)** (~`44.439` ảnh, giấy phép **MIT License**) và **Clothing Dataset (Full)** (~`5.000+` ảnh độ phân giải cao, 20 lớp, giấy phép **CC0: Public Domain**), kết hợp `>= 50` ảnh tủ đồ mẫu và `>= 10` người dùng thực nghiệm tự nguyện, ẩn danh hoàn toàn (`Issue #12`, `Issue #19`).
2. **Số bản ghi đã gán nhãn có phù hợp thời gian không?**
   - **Phù hợp.** Nhóm trích lọc tập con sạch **`3.000–5.000` ảnh** từ 2 bộ dữ liệu trên bằng script ánh xạ tự động từ `styles.csv` sang 3 nhóm nhãn chuẩn (`category` 8–10 lớp, `season_weather` 3 lớp, `formality` 3 lớp) và gán nhãn/kiểm tra kỹ `>= 50` món tủ đồ mẫu trong gói `3.1` (`24.00h` chia cho BA `14h` + TL `6h` + Dev `4h`), hoàn toàn khả thi trong Tuần 4–6.
3. **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?**
   - **Đủ 100% nhờ huấn luyện trên Cloud.** Nhóm **không huấn luyện trên laptop cá nhân** mà chạy Transfer Learning (`MobileNetV3` & `LightGBM`) trên **Google Colab (T4 GPU 16GB VRAM)** / **Kaggle GPU (30h/tuần)** miễn phí (`Issue #13`), sau đó xuất mô hình nhẹ (`.onnx` / `.pkl`) để Backend FastAPI chạy inference nhanh `<= 3s` trên CPU. Cấu hình laptop/mobile cá nhân của 5 thành viên đã được cập nhật đầy đủ tại Mục 4.1 của `01_co_cau_va_nang_luc_nguon_luc.md` để phân công build React Native / test thiết bị phù hợp.
4. **API/Hosting/DB/Storage có nằm trong ngân sách không?**
   - **Có (`0 VNĐ` mặc định, có dự phòng nâng cấp).** **PostgreSQL 15** (`500 MB`) + **Supabase Storage** (`1 GB`) / **Cloudinary** (`25 GB`), **OpenWeatherMap Free Tier**, **Expo Go** và **Render Free Tier** đều miễn phí (`05_du_toan_chi_phi_va_ha_tang.md`).
5. **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?**
   - **Cloud GPU:** Chuyển chéo giữa Google Colab ↔ Kaggle GPU (hoặc dùng quỹ dự phòng `~250.000 VNĐ` nâng cấp Colab Pro 1 tháng).
   - **Hosting & API thời tiết:** Chuyển FastAPI sang chạy LAN/`ngrok` khi bảo vệ (`~150.000 VNĐ` VPS dự phòng); API thời tiết fallback sang bộ giả lập bối cảnh tích hợp sẵn trong Backend.
   - **Storage ảnh:** Nén ảnh `<= 300 KB/ảnh` trước khi upload hoặc chuyển sang Cloudinary Free Tier (`25 GB`).
