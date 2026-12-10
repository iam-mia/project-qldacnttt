# 05. Dự Toán Chi Phí, Hạ Tầng, Dữ Liệu Và Xác Nhận Ước Lượng Phần Việc BA – Dev

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Vũ Tuấn Khanh (Thành viên / BA – `tuankhanh594`, STT 2) & Vũ Huy Hoàng (Thành viên / Dev – `HuyHoang5906`, STT 4) · **Phiên bản:** 1.1 · **Ngày:** 10/12/2026  
> **Tài liệu liên kết:** `02-anh-xa-nhiem-vu/01_anh_xa_nhiem_vu_va_github_projects.md` ([Project #8](https://github.com/users/iam-mia/projects/8)), `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `04_checklist_kiem_tra_uoc_luong.md`.

---

## 1. Mục Đích Tài Liệu

Thực hiện theo hướng dẫn tách tệp cho nhóm 05 thành viên của **Task 03**, tài liệu này cụ thể hoá phần **ước lượng nguồn lực phi nhân sự** (Hạ tầng/Thiết bị, Phần mềm/API/CSDL mẫu, Dữ liệu NCKH), **dự toán chi phí theo tuần đã làm phẳng tải** cùng **phương án miễn phí**, đồng thời ghi nhận phần **tự rà soát ước lượng PERT & xác nhận phân công của cả hai vai trò BA (Vũ Tuấn Khanh) và Dev (Vũ Huy Hoàng)** khớp 100% với GitHub Project #8 và bộ tài liệu `01`–`04` (`nhom07-66httt1`).

---

## 2. Ước Lượng Chi Tiết Hạ Tầng Tính Toán & Phần Mềm (`RBS 2.0 & 3.0`)

### 2.1. Hạ tầng tính toán và thiết bị phần cứng (`RBS 2.0`)

| Mã RBS | Thiết bị / Hạ tầng | Cấu hình tối thiểu thực tế | Số lượng | Thời lượng sử dụng dự kiến (5 tuần) | Mục đích & Gói WBS / Issue sử dụng | Rủi ro & Phương án dự phòng |
| :-: | :--- | :--- | :-: | :-: | :--- | :--- |
| **2.1** | Laptop cá nhân thành viên | CPU Intel Core i5 / AMD Ryzen 5 trở lên, RAM 8–16 GB, SSD >= 256 GB | 05 máy | ~`150.00 giờ` tổng (`~30 giờ/máy` chưa gồm dự phòng) | Soạn tài liệu Markdown, chạy Git, chạy thử cục bộ (`#1`–`#22`). | Nếu 01 máy hỏng đột xuất: code/tài liệu đã đồng bộ trên GitHub nhánh `nhom07-66httt1`, mượn máy thành viên khác hoặc dùng phòng máy khoa để demo. |
| **2.2** | Môi trường Localhost phục vụ Prototype Web | Node.js >= 18.x, Python >= 3.10, SQLite 3 (tuỳ chọn PostgreSQL 15) | 02 máy chính (Dev & TL) + 01 máy QA | ~`55.00 giờ` vận hành thử nghiệm & demo | Phát triển, tích hợp, kiểm thử hiệu năng `<= 3s` và thực nghiệm (`#12`–`#19`, `#21`). | SQLite dạng file `.db` cục bộ không cần cài dịch vụ phức tạp, dễ đóng gói/chạy lại trên bất kỳ laptop nào. |
| **2.3** | Thiết bị di động kiểm thử | Điện thoại Android / iOS cá nhân | 05 thiết bị | ~`6.00 giờ` kiểm thử responsive | Kiểm thử hiển thị giao diện Next.js + Tailwind CSS trên màn hình nhỏ (`#14`, `#17`, `#19`). | Dùng chế độ Device Toolbar (DevTools) trên trình duyệt Chrome/Edge nếu thiếu máy vật lý. |

> *Ghi chú phạm vi (`C03`, `C12`):* Vì mô hình gợi ý của đề tài là **Rule-based + Scoring cá nhân hoá** (không huấn luyện Computer Vision hay Deep Learning), dự án **không** phát sinh nhu cầu thuê GPU Cloud (Colab Pro/Kaggle/VPS).

**Chi tiết cấu hình & định mức môi trường lập trình Prototype Web (Dev – `HuyHoang5906`):**

| Thành phần môi trường cục bộ | Cổng / Giao thức vận hành | Dung lượng đĩa cục bộ ước tính | Tài nguyên RAM/CPU tiêu thụ | Ghi chú kỷ thuật & Kiểm soát Git |
| :--- | :---: | :---: | :---: | :--- |
| **Frontend Dev Server** (`Next.js + Tailwind CSS`, Node.js `>= 18.x`) | `http://localhost:3000` | `~400–600 MB` (gồm `node_modules`) | `~350–600 MB` RAM | Không commit `node_modules/` (`.gitignore`); chỉ push mã nguồn & `package.json`. |
| **Backend API & Swagger UI** (`FastAPI + Uvicorn`, Python `>= 3.10`) | `http://localhost:8000` (`/docs`) | `~150–250 MB` (gồm `venv`) | `~100–200 MB` RAM | Không commit `venv/`, `.env`; cung cấp `requirements.txt` & `.env.example`. |
| **CSDL & Thư mục ảnh mẫu** (`SQLite 3` + ảnh nén cục bộ) | File `.db` cục bộ (tương thích `PostgreSQL 15`) | `~50–100 MB` (ảnh) + `< 5 MB` (`.db`) | Không đáng kể | Tổng dung lượng toàn workspace Dev `< 1.5 GB`, chạy mượt trên laptop RAM 8 GB. |

### 2.2. Phần mềm, công cụ quản lý và API bên thứ ba (`RBS 3.1 – 3.3`)

| Mã RBS | Phần mềm / Công cụ / API | Giấy phép & Hạn mức | Định mức sử dụng dự kiến | Chi phí thực tế | Phương án thay thế nếu vượt hạn mức |
| :-: | :--- | :--- | :--- | :---: | :--- |
| **3.1** | VS Code, Git, GitHub, GitHub Projects | Miễn phí (GitHub Free) | 05 tài khoản cá nhân + 01 kho Fork + Project #8 (22 Issues) | **0 VNĐ** | Không có giới hạn gây cản trở cho repo nhóm sinh viên. |
| **3.1** | Draw.io, Excel / Google Sheets, Google Forms, PowerPoint | Miễn phí | 01 bảng Gantt, 01 bộ sơ đồ ERD/Kiến trúc, 01–02 form khảo sát | **0 VNĐ** | Dùng Markdown / Mermaid.js hoặc LibreOffice nếu ngoại tuyến. |
| **3.2** | Next.js + React + Tailwind CSS | Mã nguồn mở (MIT) | 01 dự án `src/frontend/` (~`400–600 MB` gồm `node_modules` cục bộ; không push lên Git) | **0 VNĐ** | Đã cấu hình `.gitignore` loại trừ `node_modules/`. |
| **3.2** | Python FastAPI, Uvicorn, SQLAlchemy / SQLite | Mã nguồn mở (MIT/BSD) | 01 dự án `src/backend/` (~`150–250 MB` trong `venv` cục bộ; không push lên Git) | **0 VNĐ** | Đã cấu hình `.gitignore` loại trừ `venv/` và `.env`. |
| **3.3** | Dữ liệu bối cảnh thời tiết (Chọn/giả lập + tuỳ chọn OpenWeatherMap Free) | Free Tier (60 calls/phút, 1.000.000 calls/tháng) | `~15` kịch bản thời tiết chuẩn hoặc `< 500` lượt gọi API trong đợt test Tuần 3–4 | **0 VNĐ** | Mặc định chạy bộ chọn bối cảnh/giả lập nội bộ (hoạt động 100% offline, không lo lỗi mạng hoặc hết quota khi bảo vệ). |

### 2.3. Tổng hợp phương án miễn phí & Dự phòng kỹ thuật (0 VNĐ)

| Hạng mục rủi ro / Giới hạn | Phương án miễn phí chính (`0 VNĐ`) | Phương án dự phòng offline / thay thế tức thời |
| :--- | :--- | :--- |
| **Thuê máy chủ Cloud / Hosting / Tên miền** | Trình diễn trực tiếp trên `localhost:3000` & `localhost:8000` theo phạm vi Prototype (`C3`, `C4`). | Đóng gói `README.md` + `.env.example` để chạy lại trên bất kỳ laptop nào của 5 thành viên trong `< 5 phút`. |
| **CSDL Cloud trả phí (RDS / Managed Postgres)** | Dùng **SQLite 3** dạng file cục bộ (hỗ trợ sẵn trong Python) với schema chuẩn ORM tương thích **PostgreSQL 15**. | Có thể chạy PostgreSQL 15 local miễn phí nếu cần kiểm chứng tương thích SQL nâng cao. |
| **Lưu trữ ảnh đám mây (AWS S3 / Cloudinary)** | Lưu tệp ảnh món đồ đã nén (`.webp`/`.jpg`, `<= 1–2 MB`/ảnh) tại thư mục cục bộ trong `src/backend/` phục vụ qua FastAPI StaticFiles. | Không phụ thuộc giới hạn băng thông hay dung lượng miễn phí của dịch vụ lưu trữ bên thứ ba. |
| **API thời tiết bên ngoài (OpenWeatherMap Free)** | Gói miễn phí 60 calls/phút, tách qua tầng service riêng để dễ bật/tắt bằng biến môi trường `.env`. | Chuyển ngay sang chế độ **chọn/giả lập thời tiết cục bộ** (15+ kịch bản chuẩn) khi mất mạng hoặc hết quota. |
| **Phòng kiểm thử đa thiết bị trả phí (BrowserStack)** | Dùng 05 điện thoại Android/iOS cá nhân của nhóm để test responsive. | Dùng **Chrome/Edge DevTools Device Toolbar** mô phỏng nhiều kích thước màn hình hoàn toàn miễn phí. |

---

## 3. Ước Lượng Chi Tiết Nguồn Lực Dữ Liệu NCKH (`RBS 3.4` – Trọng Tâm BA)

| Hạng mục dữ liệu | WBS / `#Issue` | Quy mô định lượng tối thiểu | Khối lượng / Dung lượng ước tính | Nguồn & Tính hợp pháp | Người chịu trách nhiệm |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **1. Dữ liệu tủ đồ mẫu (`seed data`)** | `3.1` / `#12` | `>= 50` món đồ đa dạng (áo, quần/váy, áo khoác, giày/phụ kiện) thuộc `>= 02` hồ sơ mẫu (`>= 20` món/hồ sơ) | `>= 50` bản ghi SQL + `50–100 MB` ảnh nén nhẹ (`.jpg`/`.webp`) | Nhóm tự chụp hoặc biên soạn ảnh mẫu phi thương mại, gắn thủ công `>= 5` thuộc tính chuẩn. | TL (`4h`), Dev (`2h`), **BA (`2h`)** |
| **2. Phiếu khảo sát trước sử dụng (Baseline)** | `2.2` / `#8` | `>= 10` người tham gia (sinh viên/người đi làm trẻ) | 01 biểu mẫu Google Forms (10–12 câu hỏi), thu thập thời gian chọn đồ truyền thống (10–20 phút/ngày) | Khảo sát tự nguyện, ẩn danh 100% thông tin định danh cá nhân. | **BA (`6h` tổng gói `2.2`)** |
| **3. Dữ liệu thực nghiệm Prototype Web** | `4.4` / `#19`, `5.1` / `#20` | `>= 10` người dùng thử nghiệm, mỗi người dùng đánh giá `>= 3` bộ phối | `>= 10` hồ sơ thử nghiệm + `>= 30` lượt đánh giá Thích/Không thích + log lịch sử chọn mặc | Đo trực tiếp trên `localhost` với sự hướng dẫn của BA & QA; dữ liệu xuất CSV/JSON phục vụ phân tích `MT3`, `MT4`, `MT5`. | **BA (`5h`)** & QA (`3h`) mỗi gói |

> **Đánh giá tính khả thi dữ liệu khảo sát (`C12`):** Với quy mô `>= 10` người dùng thử trong lớp `66HTTT1` và bạn bè cùng khoa, thời gian tiếp cận và hướng dẫn mỗi người chỉ khoảng `20–30 phút` (tổng ~`5.0` giờ công cho 10 người), hoàn toàn khả thi trong khung `8.00 giờ` của `#19` (WBS `4.4`) mà không phát sinh chi phí thuê người dùng thử.

**Chi tiết cấu trúc kỹ thuật CSDL tủ đồ mẫu `>= 50` món đồ (`#12` / WBS `3.1` – Dev & Tech Lead):**
- **Phân bổ chủng loại tối thiểu (`>= 50` món):** Áo (`>= 18` món: sơ mi, thun, polo, len...), Quần/Váy (`>= 14` món: jeans, kaki, quần âu, chân váy...), Áo khoác (`>= 8` món: blazer, cardigan, hoodie, áo gió...), Giày & Phụ kiện (`>= 10` món: sneaker, giày tây/búp bê, túi/mũ).
- **Chuẩn hoá thuộc tính & hồ sơ mẫu:** Mỗi món đồ gắn tối thiểu **05 thuộc tính chuẩn** (`loại đồ`, `màu sắc`, `chất liệu`, `mùa/khoảng nhiệt độ`, `mức độ trang trọng`) kèm ảnh `.webp`/`.jpg` đã nén; nạp vào tối thiểu **02 hồ sơ người dùng mẫu** (mỗi hồ sơ `>= 20` món đồ) qua script `seed` để đảm bảo API gợi ý luôn trả về `>= 3` bộ phối hợp lệ trong `<= 3 giây`.

---

## 4. Dự Toán Ngân Sách Chi Tiết Theo Thành Viên Và Theo Tuần (`RBS 4.0`)

Theo ràng buộc `C4` trong `02_tuyen_bo_pham_vi.md`, dự án có **ngân sách tiền mặt thực chi = 0 VNĐ**. Bảng dưới đây mô phỏng dự toán chi phí nhân công quy đổi giả định khớp 100% với đơn giá trong `02_bang_uoc_luong_pert_wbs.md` (Mục 4.2) và bảng phân bổ giờ công đã làm phẳng đỉnh tuần trong `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.2):

### 4.1. Dự toán chi phí quy đổi theo 05 tuần thực hiện (Đã Resource Smoothing)

| Vai trò | Đơn giá quy đổi (VNĐ/h) | Tuần 1 | Tuần 2 | Tuần 3 | Tuần 4 | Tuần 5 | Tổng giờ (h) | Thành tiền quy đổi (VNĐ) | Thực chi tiền mặt |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PM** – Phùng Minh Anh | 80.000 | 6.00h | 6.00h | 2.00h | 6.00h | 8.00h | **28.00** | **2.240.000** | 0 VNĐ |
| **BA** – Vũ Tuấn Khanh | 70.000 | 4.00h | 6.00h | 2.00h | 6.00h | 8.00h | **26.00** | **1.820.000** | 0 VNĐ |
| **TL** – Đặng Xuân Minh | 90.000 | 6.00h | 9.00h | 9.00h | 5.00h | 2.00h | **31.00** | **2.790.000** | 0 VNĐ |
| **Dev** – Vũ Huy Hoàng | 80.000 | 5.00h | 9.00h | 9.00h | 9.00h | 4.00h | **36.00** | **2.880.000** | 0 VNĐ |
| **QA** – Trần Thị Anh Thư | 70.000 | 4.00h | 6.00h | 6.50h | 7.50h | 5.00h | **29.00** | **2.030.000** | 0 VNĐ |
| **Tổng giờ công cơ sở (`E`)** | — | **25.00h** | **36.00h** | **28.50h** | **33.50h** | **27.00h** | **150.00** | — | — |
| **Chi phí quy đổi theo tuần** | — | **1.980.000** | **2.850.000** | **2.285.000** | **2.595.000** | **2.050.000** | — | **11.760.000** | **0 VNĐ** |

### 4.2. Tổng hợp dự toán ngân sách & Quỹ dự phòng rủi ro (`C08`)

| Thành phần dự toán | Giờ công (h) | Tỷ lệ | Giá trị quy đổi (VNĐ) | Thực chi tiền mặt |
| :--- | :---: | :---: | :---: | :---: |
| 1. Chi phí trực tiếp (Hạ tầng, Phần mềm, API, Dữ liệu, Khảo sát) | — | 0% | 0 | **0 VNĐ** |
| 2. Chi phí nhân công quy đổi cơ sở (100% Baseline `E`) | 150.00 | 100% | 11.760.000 | **0 VNĐ** |
| 3. **Quỹ dự phòng rủi ro ước lượng (Contingency Reserve)** | **22.50** | **15%** | **1.764.000** | **0 VNĐ** |
| **TỔNG DỰ TOÁN TOÀN DỰ ÁN** | **172.50** | — | **13.524.000** | **0 VNĐ** |

---

## 5. Xác Nhận Tự Ước Lượng Phần Việc Của Thành Viên BA (Vũ Tuấn Khanh – `C14`)

Đối chiếu với quỹ giờ khả dụng của **Vũ Tuấn Khanh (`tuankhanh594`)** tại `01_co_cau_va_nang_luc_nguon_luc.md` (`41.25 giờ` toàn dự án, tối đa `8.25 giờ/tuần`), lịch thực hiện và mốc GitHub Issues tại `02-anh-xa-nhiem-vu/01_anh_xa_nhiem_vu_va_github_projects.md` được xác nhận như sau:

| Mã WBS | `#Issue` | Nội dung phần việc BA đảm nhiệm | Tuần | Mốc ngày (`Start – Target`) | Giờ công sau làm phẳng (`E`) | Quỹ tuần BA | Trạng thái & Xác nhận khả thi |
| :-: | :-: | :--- | :-: | :---: | :---: | :---: | :--- |
| **1.2** | `#2` | Nghiên cứu bối cảnh, mục tiêu SMART & các bên liên quan (`01`) | 1 | `2026-12-05` – `2026-12-11` | **4.00 giờ** | 8.25h | **Done (`Closed`)** – Đạt `48.48%` quỹ tuần. |
| **2.2** | `#8` | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | 2 | `2026-12-12` – `2026-12-18` | **6.00 giờ** | 8.25h | **Todo** – Đạt `72.73%` quỹ tuần (`<= 8.25h`). |
| **3.1** | `#12` | Hỗ trợ nhập thuộc tính dữ liệu tủ đồ mẫu (`>= 20` món trong tổng `>= 50` món) | 3 | `2026-12-19` – `2026-12-25` | **2.00 giờ** | 8.25h | **Todo** – Đạt `24.24%` quỹ tuần, giúp giảm tải cho Dev. |
| **4.4** | `#19` | Chủ trì triển khai thực nghiệm trên `>= 10` người dùng thử *(cùng QA 3h)* | 4 | `2026-12-26` – `2027-01-01` | **5.00 giờ** | 8.25h | **Todo** – Kết hợp cùng `1.00h` làm sớm khung báo cáo `5.2` = `6.00h` (`72.73%` quỹ tuần). |
| **5.1** | `#20` | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & báo cáo thử nghiệm *(cùng QA 3h)* | 5 | `2027-01-02` – `2027-01-08` | **5.00 giờ** | 8.25h | **Todo** – Xử lý thống kê trên Excel/Google Sheets & vẽ biểu đồ. |
| **5.2** | `#21` | Biên soạn phần kết quả NCKH trong `baocao_doan.pdf` & Slide *(cùng PM 8h)* | 4–5 | `2027-01-02` – `2027-01-08` | **4.00 giờ** *(1h Tuần 4 + 3h Tuần 5)* | 8.25h | **Todo** – Tổng Tuần 5 = `8.00h` (`96.97%` quỹ tuần, không vượt `8.25h`). |
| **TỔNG** | **6 Issues** | **Toàn bộ phần việc BA (5 tuần)** | **1–5** | `2026-12-05` – `2027-01-08` | **26.00 giờ** | **41.25h** | **`Utilization = 63.03%` (Optimal) – 100% tuần `<= 8.25h`.** |

---

## 6. Xác Nhận Tự Ước Lượng Phần Việc Của Thành Viên Dev (Vũ Huy Hoàng – `HuyHoang5906` – `C14`)

Đối chiếu với quỹ giờ khả dụng của **Vũ Huy Hoàng (`HuyHoang5906`)** tại `01_co_cau_va_nang_luc_nguon_luc.md` (`45.00 giờ` toàn dự án, tối đa `9.00 giờ/tuần` với `Focus Factor = 0.75`), quá trình cân bằng tải tại `03_danh_gia_va_can_bang_nguon_luc.md` đã xử lý tình trạng quá tải ban đầu (`50.00h = 111.11%`) xuống **36.00 giờ (`80.00%`, trạng thái Optimal)** bằng cách chia tải `3.1`, `3.2`, `4.1` cùng Tech Lead (`XuanMinh833`) & BA (`tuankhanh594`), đồng thời áp dụng *Resource Smoothing* rải đều 5 tuần:

| Mã WBS | `#Issue` | Nội dung phần việc Dev đảm nhiệm | Tuần gốc | Mốc ngày (`Start – Target`) | Giờ công Dev / Tổng gói (`E`) | Phân bổ tuần thực tế (Smoothing) | Trạng thái & Xác nhận khả thi |
| :-: | :-: | :--- | :-: | :---: | :---: | :--- | :--- |
| **1.3** | `#3` | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | 1 | `2026-12-05` – `2026-12-11` | **5.00h** / 5.00h | Tuần 1: `5.00h` | **Done (`Closed`)** – Commit `29065fa` (`55.56%` quỹ Tuần 1). |
| **3.1** | `#12` | Chuẩn hoá ảnh tủ đồ mẫu (`>= 50` món) & kiểm thử nạp seed *(cùng TL 4h, BA 2h)* | 3 | `2026-12-19` – `2026-12-25` | **2.00h** / 8.00h | Tuần 2: `2.00h` *(làm sớm)* | **Todo** – Tận dụng quỹ trống Tuần 2 để chuẩn hoá ảnh trước khi code API. |
| **3.2** | `#13` | Lập trình Backend FastAPI: API hồ sơ, CRUD tủ đồ & upload ảnh cục bộ *(cùng TL 6h Engine gợi ý)* | 3 | `2026-12-19` – `2026-12-25` | **6.00h** / 12.00h | Tuần 2: `2.00h` + Tuần 3: `4.00h` | **Todo** – Gói rủi ro cao (`\sigma = 1.33h`); *Pair Work* trực tiếp với TL (`SPOF-02`). |
| **3.3** | `#14` | Lập trình Frontend Next.js + Tailwind CSS responsive các luồng lõi | 3 | `2026-12-19` – `2026-12-25` | **12.00h** / 12.00h | Tuần 2: `5.00h` + Tuần 3: `5.00h` + Tuần 4: `2.00h` | **Todo** – Gói rủi ro cao (`\sigma = 1.00h`); dựng khung UI sớm ở Tuần 2, TL làm Backup (`SPOF-01`). |
| **4.1** | `#16` | Hoàn thiện UI & API phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc *(cùng TL 2h)* | 4 | `2026-12-26` – `2027-01-01` | **6.00h** / 8.00h | Tuần 4: `6.00h` | **Todo** – Kết hợp cùng `2.00h` tinh chỉnh UI của `3.3` và `1.00h` khởi đầu `4.3` = `9.00h` Tuần 4. |
| **4.3** | `#18` | Khắc phục lỗi (Bug fixing) từ Test Report & hoàn thiện `README.md`, `.env.example` | 4 | `2026-12-26` – `2027-01-01` | **5.00h** / 5.00h | Tuần 4: `1.00h` + Tuần 5: `4.00h` | **Todo** – Sửa lỗi trước thực nghiệm & chốt hướng dẫn chạy sạch Tuần 5 (`44.44%` quỹ Tuần 5). |
| **TỔNG** | **6 Issues** | **Toàn bộ phần việc Dev (5 tuần)** | **1–5** | `2026-12-05` – `2027-01-08` | **36.00h** | **T1: 5.00h · T2: 9.00h · T3: 9.00h · T4: 9.00h · T5: 4.00h** | **`Utilization = 80.00%` (Optimal) – 100% tuần `<= 9.00h`.** |

> **Xác nhận cá nhân (`HuyHoang5906`):** Tôi thống nhất với định mức PERT (`36.00 giờ`), đơn giá quy đổi (`80.000 VNĐ/giờ` -> `2.880.000 VNĐ` quy đổi, thực chi `0 VNĐ`), phương án kỹ thuật miễn phí `0 VNĐ` và cam kết tuân thủ lịch *Resource Smoothing* (`9.00 giờ/tuần` ở Tuần 2–4) cùng cơ chế *Pair Work / Backup* (`SPOF-01`, `SPOF-02`) với Tech Lead Đặng Xuân Minh (`XuanMinh833`).
