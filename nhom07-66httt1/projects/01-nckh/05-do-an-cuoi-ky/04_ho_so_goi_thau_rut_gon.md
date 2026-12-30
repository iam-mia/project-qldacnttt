# 04. Hồ Sơ Mời Thầu (HSMT) Rút Gọn Và Thực Hành Chấm Thầu 3 Nhà Thầu

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`) · **Nhiệm vụ:** Đồ án Cuối kỳ – Tệp 04 (`FINAL-04`)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Vũ Tuấn Khanh (`tuankhanh594` – BA, MSV: `2251172386`, Lớp `64KTPM4`) · **Ngày lập:** 30/12/2026 · **Issue liên kết:** [`Closes #27`](https://github.com/iam-mia/project-qldacnttt/issues/27)  
> **Kho lưu trữ:** `https://github.com/iam-mia/project-qldacnttt` (nhánh `nhom07-66httt1`) · **GitHub Project:** [Project #8](https://github.com/users/iam-mia/projects/8)  
> **Tài liệu tham chiếu:** [`01_tong_hop_du_an_va_baseline.md`](01_tong_hop_du_an_va_baseline.md), [`02_chi_phi_evm_va_rui_ro.md`](02_chi_phi_evm_va_rui_ro.md), [`03_chat_luong_va_truyen_thong.md`](03_chat_luong_va_truyen_thong.md), [`01_tong_quan_va_muc_tieu.md`](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md), [`03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [`03_dac_ta_yeu_cau_nghiep_vu.md`](../../../docs/02_ke_hoach/03_dac_ta_yeu_cau_nghiep_vu.md), [`06_danh_gia_du_lieu_khao_sat.md`](../03-uoc-luong-nguon-luc/06_danh_gia_du_lieu_khao_sat.md), [`01_quan_he_phu_thuoc_va_thoi_luong.md`](../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md), [`02_mang_cong_viec_va_duong_gang_cpm.md`](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md)  
> **Căn cứ pháp lý:** Luật Đấu thầu số `22/2023/QH15` (Luật Đấu thầu 2023), Nghị định số `24/2024/NĐ-CP` quy định chi tiết thi hành một số điều của Luật Đấu thầu về lựa chọn nhà thầu, Luật Thương mại `2005` (Điều 301 về mức phạt vi phạm).

---

> [!NOTE]
> **Bối cảnh giả lập học phần:** Theo đường cơ sở dự án SmartOutfit, nhóm tự thực hiện toàn bộ `22 gói WBS` với thực chi mặc định **`0 VNĐ`** (sử dụng dịch vụ Free Tier). Trong phạm vi Đồ án Cuối kỳ `CSE392` (Chương 12 — Quản lý Mua sắm & Hợp đồng), tài liệu này **giả lập kịch bản thuê ngoài toàn bộ gói phát triển & kiểm thử SmartOutfit** với giá gói thầu quy đổi bằng **`BAC = 70.312.000 VNĐ`** (khớp Tệp `02_`) nhằm thực hành lập Hồ sơ mời thầu (HSMT) rút gọn và đánh giá lựa chọn nhà thầu minh bạch, đúng pháp luật.

---

## PHẦN 1 — HỒ SƠ MỜI THẦU (HSMT) RÚT GỌN

### 1.1. Thông Tin Gói Thầu

| Hạng mục | Nội dung chi tiết | Căn cứ / Đối chiếu |
| :--- | :--- | :--- |
| **Tên gói thầu** | Tư vấn & phát triển hệ thống nguyên mẫu (*Prototype*) gợi ý trang phục cá nhân **SmartOutfit** (Mobile App, Backend API, CSDL & Hybrid AI/ML) | `CR-03`, Tệp `01_` |
| **Chủ đầu tư / Bên mời thầu** | Nhóm dự án `nhom07-66httt1` — Đại diện: Phùng Minh Anh (`PM`) | `danhsachnhom.md` |
| **Mã gói thầu (mô phỏng)** | `GT-SO-2026-01` | — |
| **Nguồn vốn (mô phỏng)** | Ngân sách đề tài NCKH / học phần `CSE392` | Tệp `02_` |
| **Giá gói thầu** | **`70.312.000 VNĐ`** *(Bằng chữ: Bảy mươi triệu ba trăm mười hai nghìn đồng chẵn — đã bao gồm dự phòng `10%` và thuế/phí quy đổi)* | **Khớp `BAC`** tại [`02_chi_phi_evm_va_rui_ro.md`](02_chi_phi_evm_va_rui_ro.md) |
| **Thời gian thực hiện gói thầu** | **`69 ngày lịch`** (`2026-12-05` → `2027-02-11`, hoàn thành sớm hơn hạn chót `2027-02-12` đúng `01 ngày`) | Khớp Schedule Baseline Task 04 (`D_CP = 69 ngày`) |
| **Hình thức lựa chọn nhà thầu** | **Chào hàng cạnh tranh** *(mô phỏng mời cạnh tranh 03 nhà thầu)* — có đủ điều kiện áp dụng **Chỉ định thầu rút gọn** theo ngưỡng giá trị | Giải thích chi tiết ngay bên dưới |
| **Phương thức lựa chọn nhà thầu** | **01 giai đoạn, 01 túi hồ sơ** *(đánh giá kỹ thuật đạt ngưỡng `>= 75/100` trước, sau đó xét giá và chấm tổng hợp)* | Luật Đấu thầu 2023 |
| **Phương pháp đánh giá HSDT** | **Kết hợp giữa kỹ thuật và giá** (`30%` Kỹ thuật + `70%` Giá) | Mục 2.1 bên dưới |
| **Loại hợp đồng** | **Hợp đồng trọn gói** (*Fixed-Price / Lump Sum*) | Điểm a Khoản 1 Điều 64 Luật Đấu thầu 2023 |
| **Địa điểm thực hiện** | Triển khai trực tuyến (GitHub/Cloud) & bàn giao nghiệm thu tại lớp học phần `66HTTT1` (học phần `CSE392`) | `danhsachnhom.md` |

#### Giải thích lựa chọn hình thức & loại hợp đồng theo Luật Đấu thầu 2023

1. **Về hình thức lựa chọn nhà thầu (so sánh theo ngưỡng giá trị `70.312.000 VNĐ`):**
   - **Chỉ định thầu rút gọn** *(Điều 23 Luật Đấu thầu 2023 & Điều 78 Nghị định `24/2024/NĐ-CP`)*: Với quy mô **`70.312.000 VNĐ`**, gói thầu nằm **dưới hạn mức chỉ định thầu** theo quy định hiện hành (ngưỡng cơ bản theo Luật Đấu thầu 2023 & NĐ `24/2024/NĐ-CP`: `<= 500 triệu VNĐ` đối với gói tư vấn thuộc dự án; `<= 100 triệu VNĐ` đối với mua sắm thường xuyên — và các quy định sửa đổi sau đó còn mở rộng hạn mức linh hoạt hơn). Tuy nhiên, chỉ định thầu chỉ làm việc với **01 nhà thầu** nên không thể hiện đầy đủ tính cạnh tranh về giá và chất lượng.
   - **Chào hàng cạnh tranh** *(Điều 24 Luật Đấu thầu 2023)*: Áp dụng cho gói dịch vụ phi tư vấn thông dụng, đơn giản, hàng hoá/xây lắp đơn giản có giá gói thầu **`<= 5 tỷ VNĐ`**. Lưu ý pháp lý: theo đúng Điều 24, *dịch vụ tư vấn thuần tuý không áp dụng chào hàng cạnh tranh*; ở đây gói thầu có tính chất **gia công/cung cấp giải pháp phần mềm nguyên mẫu theo đặc tả đầu ra đã khoá chặt** và được mô phỏng theo quy trình **Chào hàng cạnh tranh (mời tối thiểu 03 nhà thầu)** để đảm bảo công bằng, minh bạch, có cơ sở so sánh kỹ thuật – giá thực tiễn cho bài thực hành `CSE392`.
2. **Về loại hợp đồng — Hợp đồng trọn gói (*Lump Sum*):**
   - Căn cứ **Điểm a Khoản 1 Điều 64 Luật Đấu thầu 2023**, hợp đồng trọn gói phù hợp khi **phạm vi công việc, yêu cầu kỹ thuật và thời gian thực hiện đã được xác định rõ ràng, ít khả năng thay đổi khối lượng**.
   - Dự án SmartOutfit đã **khoá cứng 3 Baseline** từ Task 01–04: **22 gói WBS Cấp 3** (*In-Scope*, loại trừ rõ `8` hạng mục *Out-of-Scope*), kiến trúc `CR-03` và tiến độ **`69 ngày lịch`**. Do đó, dùng **Hợp đồng trọn gói** giúp Chủ đầu tư khoá trần ngân sách ở mức không vượt `BAC = 70.312.000 VNĐ`, chuyển rủi ro vượt công/trượt giá sang phía nhà thầu trong phạm vi đã ký kết (chỉ điều chỉnh khi có Change Request hợp lệ hoặc bất khả kháng).

---

### 1.2. Yêu Cầu Năng Lực Và Kinh Nghiệm

Nhà thầu tham dự phải đáp ứng đồng thời **03 nhóm tiêu chí đạt/không đạt (Pass/Fail)** về tư cách, năng lực tài chính – kinh nghiệm và nhân sự chủ chốt:

#### A. Năng lực tài chính & Hợp đồng tương tự

| STT | Tiêu chí | Yêu cầu tối thiểu trong HSMT rút gọn | Minh chứng cần nộp |
| :-: | :--- | :--- | :--- |
| 1 | **Tư cách hợp lệ** | Đăng ký hoạt động hợp pháp trong lĩnh vực CNTT/phần mềm; không trong thời gian bị cấm tham gia hoạt động đấu thầu; không đang giải thể/phá sản (theo Điều 5 Luật Đấu thầu 2023). | Giấy ĐKKD / hồ sơ năng lực nhóm & bản cam kết tư cách hợp lệ. |
| 2 | **Doanh thu bình quân năm** | Tối thiểu **`>= 105.000.000 VNĐ/năm`** *(xấp xỉ `1,5 × giá gói thầu` `70.312.000 VNĐ`)* trong `02` năm tài chính gần nhất (`2024–2025`), hoặc xác nhận năng lực tài chính tương đương cho nhóm dự án độc lập. | Báo cáo tài chính / tờ khai thuế hoặc sao kê doanh thu hợp lệ. |
| 3 | **Hợp đồng tương tự** | Đã hoàn thành tối thiểu **`01` hợp đồng tương tự** trong `03` năm gần đây (`2023–2026`) có tính chất phát triển ứng dụng Web/Mobile tích hợp REST API/CSDL hoặc hệ thống gợi ý/AI, giá trị tối thiểu **`>= 35.000.000 VNĐ`** *(~`50%` giá gói thầu)*. | Hợp đồng, biên bản nghiệm thu thanh lý hoặc link sản phẩm thực tế đã bàn giao. |

#### B. Nhân sự chủ chốt tối thiểu (`03` vị trí cốt lõi)

| STT | Vị trí | Số lượng | Trình độ & Kinh nghiệm tối thiểu | Yêu cầu chuyên môn gắn với SmartOutfit |
| :-: | :--- | :-: | :--- | :--- |
| 1 | **Quản lý dự án (PM)** | 01 | Cử nhân CNTT/HTTT/KTPM trở lên; tối thiểu **`02 năm`** kinh nghiệm quản lý dự án phần mềm hoặc đã chủ trì `>= 02` dự án theo Agile/CPM. | Quản lý tiến độ `69 ngày`, kiểm soát phạm vi `22 gói WBS`, điều phối rủi ro, báo cáo theo `M1–M5` và kiểm soát thay đổi (CR). |
| 2 | **Trưởng nhóm kỹ thuật (Tech Lead)** | 01 | Cử nhân CNTT/KTPM/KHMT trở lên; tối thiểu **`02 năm`** kinh nghiệm Backend/Full-stack và `>= 01` dự án có tích hợp AI/ML. | Thiết kế & triển khai **Python FastAPI**, **PostgreSQL 15** (Supabase), Storage/Cloudinary, fine-tune **MobileNetV3 + LightGBM** trên Cloud GPU và hướng dẫn ghép nối **React Native/Expo**. |
| 3 | **Kỹ sư đảm bảo chất lượng (QA)** | 01 | Cử nhân CNTT/KTPM trở lên (hoặc chứng chỉ kiểm thử tương đương); tối thiểu **`01 năm`** kinh nghiệm kiểm thử Web/Mobile App & API. | Xây dựng Test Plan, bộ `>= 30` Test Cases *(bộ chuẩn `35` Test Cases tại gói `2.5`, gồm `>= 15` kịch bản gợi ý)*, kiểm thử hiệu năng `<= 3s` trên Android/iOS (Expo Go), rà soát chuẩn **ISO/IEC 25010** & an toàn dữ liệu. |

*(Ghi chú: Nhà thầu được phép bố trí thêm Dev Mobile/BA hỗ trợ để đáp ứng đủ nỗ lực `338 giờ công` quy đổi trong `69 ngày lịch` nhưng không thay thế 03 vị trí chủ chốt nêu trên.)*

---

### 1.3. Yêu Cầu Kỹ Thuật (TOR — Terms of Reference)

#### A. Phạm vi phân hệ kỹ thuật (tóm tắt từ 22 gói WBS Cấp 3 & `CR-03`)

Nhà thầu phải bàn giao đầy đủ **05 sản phẩm cốt lõi (`SP1`–`SP5`)** tương ứng **22 gói WBS (`1.1`–`5.3`)** theo đúng kiến trúc 3 tầng đã khoá:

| Phân hệ / Tầng | Công nghệ bắt buộc | Chức năng & Đầu ra bàn giao | Gói WBS liên quan |
| :--- | :--- | :--- | :---: |
| **1. Ứng dụng di động (Frontend)** | **React Native + Expo** *(chạy ổn định qua Expo Go trên Android & iOS)* | `05` luồng nghiệp vụ lõi (`UC-01`–`UC-05`): (`UC-01`) Hồ sơ & sở thích cá nhân; (`UC-02`) Quản lý tủ đồ CRUD + lọc/tìm kiếm + tải ảnh (`<= 1 phút`/món); (`UC-03`) Chọn bối cảnh thời tiết/dịp mặc nhận `>= 3` bộ phối kèm giải thích; (`UC-04`) Đánh giá *Thích/Không thích* & chọn mặc hôm nay; (`UC-05`) Lịch sử trang phục đã mặc. Luồng chọn bối cảnh → xem gợi ý `<= 3` chạm. | `3.3`, `3.4`, `4.1` |
| **2. Dịch vụ Backend API** | **Python FastAPI** *(tài liệu Swagger tự sinh tại `/docs`)* | RESTful API (`12` endpoint theo thiết kế gói `2.3`/`3.2`) cho hồ sơ người dùng, CRUD tủ đồ, upload ảnh qua `image_url`, bối cảnh thời tiết *(mặc định `WEATHER_MODE=mock` chọn/giả lập ổn định, có cache & sẵn sàng mở rộng/fallback OpenWeatherMap)*, phản hồi, lịch sử mặc và endpoint gợi ý phối đồ `POST /api/recommendations` kèm log `opened_at`/`chosen_at`. | `2.3`, `3.2`, `3.4`, `4.1` |
| **3. Cơ sở dữ liệu & Lưu trữ ảnh** | **PostgreSQL 15** *(Supabase)* + **Supabase Storage / Cloudinary** | Lược đồ ERD chuẩn hoá `05` bảng chính (`Users`, `ClothingItems`, `Outfits`, `WearHistory`, `Feedbacks`); script migration/seed chạy sạch 100% không lỗi; **`>= 50` món tủ đồ mẫu** (`>= 02` hồ sơ, mỗi hồ sơ `>= 20` món); ảnh **đầu vào `<= 2 MB` (`.jpg`/`.webp`), sau nén tải lên cloud `<= 300 KB/ảnh`**. | `2.3`, `3.1` |
| **4. Engine Gợi ý Hybrid AI/ML** | **MobileNetV3** *(ONNX / Transfer Learning)* + **LightGBM** + **Hard Rules** | Huấn luyện **100% trên Cloud GPU** (Google Colab T4 / Kaggle GPU) trên `3.000–5.000` ảnh sạch từ Kaggle (giấy phép MIT/CC0); kết hợp tập luật cứng (*thời tiết, dịp mặc, loại đồ*) và chấm điểm cá nhân hoá/giảm lặp đồ từ lịch sử mặc. | `2.4`, `3.1`, `3.2`, `4.1` |
| **5. Kiểm thử, Thực nghiệm & Bàn giao** | Test Cases, Git/GitHub, `README.md`, `.env.example` | Bộ `>= 30` Test Cases *(bộ chuẩn `35` Test Cases tại gói `2.5`, gồm `>= 15` kịch bản gợi ý chuẩn)*, Test Report, sửa hết lỗi nghiêm trọng, thực nghiệm **`>= 10` người dùng hợp lệ** *(tuyển dự phòng `14` người + `3` dự bị qua `03` buổi, `>= 50` lượt đánh giá, đo bấm giờ `T_truoc` 2 lần & log `opened_at`/`chosen_at` cho `T_sau` `>= 3` lượt)* đo `MT3–MT5`, báo cáo `baocao_doan.pdf`, slide bảo vệ và bàn giao mã nguồn sạch (không `node_modules/`, `venv/`, `.env`). | `1.1–1.6`, `2.1–2.2`, `2.5`, `4.2–4.4`, `5.1–5.3` |

> **Ranh giới loại trừ (`Out-of-Scope` — không được tự ý đưa vào dự toán):** Không làm AR/VR 3D Try-On, tách nền ảnh phức tạp (`Mask-RCNN`), phát hành App Store/Play Store thương mại, huấn luyện LLM/model từ đầu, tính năng TMĐT, mạng xã hội thời trang, tích hợp Google Calendar/GPS trả phí hay hạ tầng Production HA quy mô lớn.

#### B. Cam kết chất lượng dịch vụ (SLA) & 05 tiêu chí ISO/IEC 25010 (khớp Tệp `03_`)

| STT | Đặc tính ISO/IEC 25010 | Chỉ tiêu SLA / Nghiệm thu bắt buộc | Cách thức kiểm chứng |
| :-: | :--- | :--- | :--- |
| **1** | **Tính phù hợp chức năng** *(Functional Suitability)* | - Pass **100%** `05` luồng nghiệp vụ chính (`UC-01`–`UC-05`).<br>- Tỷ lệ bộ phối hợp lệ **`>= 90%`** trên `>= 15` kịch bản chuẩn.<br>- Thực nghiệm: **`MT4 >= 70%`** (mức độ phù hợp, `>= 50` lượt đánh giá), **`MT5 >= 60%`** (tận dụng tủ đồ).<br>- **`0` lỗi Blocker/Critical** khi nghiệm thu. | Thực thi `>= 30` Test Cases *(bộ chuẩn `35` Test Cases tại gói `2.5`)*, đối chiếu log `feedback` & `suggestion_item`. |
| **2** | **Hiệu năng** *(Performance Efficiency)* | - Thời gian phản hồi trung bình API gợi ý & inference AI/ML **`<= 3,0 giây/lượt`** (`p95 <= 3,5s`), trả về **`>= 3` bộ phối** (`MT2`).<br>- Thêm `01` món đồ qua app **`<= 1 phút`** (`MT1`).<br>- Ảnh **đầu vào `<= 2 MB` (`.jpg`/`.webp`), sau nén tải lên cloud `<= 300 KB/ảnh`**. | Swagger `/docs`, Postman/curl (trung bình `>= 20` lượt gọi liên tiếp) & log `opened_at`/`chosen_at`. |
| **3** | **An toàn thông tin** *(Security)* | - **100% dữ liệu thực nghiệm ẩn danh** (`U01–U17`), không lưu tên/SĐT/email/ảnh khuôn mặt.<br>- **`0` tệp bí mật** (`.env`, API key, DB credential) trên kho Git.<br>- Prototype hiện tại chọn hồ sơ trực tiếp qua mã `Uxx`, không yêu cầu mật khẩu *(theo `BR-03` tại `03_dac_ta_yeu_cau_nghiep_vu.md`)*; trường hợp gói thuê ngoài mở rộng đăng nhập tài khoản thì bắt buộc băm mật khẩu (`bcrypt`/`Argon2`) và phân quyền dữ liệu theo `user_id`. | Kiểm tra lịch sử Git, cấu hình `.gitignore`, đối chiếu dữ liệu xuất báo cáo. |
| **4** | **Tính dễ sử dụng** *(Usability)* | - Hiển thị chuẩn, **0 lỗi vỡ layout** trên Android (`iQOO Z9 Turbo`) và iOS (`iPhone 14 Pro Max`, `iPhone 15`).<br>- Luồng chọn bối cảnh → xem bộ phối **`<= 3` chạm**.<br>- Giảm thời gian chọn đồ trung bình **`MT3 >= 30%`** (`>= 10` người dùng). | Kiểm thử trên thiết bị thật qua Expo Go & đo bấm giờ trước–sau (*within-subject*). |
| **5** | **Khả năng bảo trì** *(Maintainability)* | - Tách bạch 3 tầng (`Mobile Expo` / `FastAPI + AI Engine` / `PostgreSQL 15`), có tài liệu `/docs`.<br>- Có `README.md`, `.env.example`, script `seed` dựng sạch trong **`<= 15 phút`**.<br>- **`0` tệp rác** trên kho lưu trữ. | Kiểm thử dựng lại môi trường từ máy sạch bởi QA/PM & rà soát `git status`. |

---

### 1.4. Điều Khoản Hợp Đồng, Bảo Đảm Và Thang Điểm Kỹ Thuật

#### A. Lịch thanh toán 03 đợt (`30% – 40% – 30%`)

| Đợt thanh toán | Tỷ lệ | Giá trị tham chiếu theo BAC (`70.312.000 VNĐ`) | Điều kiện giải ngân & Hồ sơ nghiệm thu |
| :-: | :-: | :---: | :--- |
| **Đợt 1 (Tạm ứng & Thiết kế)** | **`30%`** | `21.093.600 VNĐ` | Trong vòng `05` ngày làm việc sau khi ký hợp đồng, nhận **Bảo đảm thực hiện HĐ (`5%`)** và nghiệm thu xong **M1 + M2** (Project Charter/WBS, SRS, kiến trúc, ERD PostgreSQL 15, API Contract, đặc tả Hybrid AI & Test Plan). |
| **Đợt 2 (Hoàn thiện lõi & Tích hợp)** | **`40%`** | `28.124.800 VNĐ` | Sau khi nghiệm thu **M3** (bản lõi Mobile App React Native/Expo + Backend FastAPI + CSDL PostgreSQL 15 `>= 50` món + mô hình AI/ML Cloud chạy tích hợp E2E đạt SLA `<= 3s` trên dữ liệu mẫu). |
| **Đợt 3 (Nghiệm thu cuối & Bàn giao)** | **`30%`** | `21.093.600 VNĐ` | Sau khi nghiệm thu **M4 + M5** (Test Report `0` lỗi Blocker/Critical, kết quả thực nghiệm `>= 10` người dùng, `baocao_doan.pdf`, slide, mã nguồn sạch dựng lại `<= 15 phút`, ký biên bản nghiệm thu tổng thể & kích hoạt nghĩa vụ bảo hành). |
| **Tổng cộng** | **`100%`** | **`70.312.000 VNĐ`** | *(Khi ký hợp đồng chính thức, các đợt tính theo **giá hợp đồng trúng thầu**.)* |

#### B. Bảo đảm, bảo hành và chế tài phạt chậm tiến độ

| Điều khoản | Quy định áp dụng trong HSMT rút gọn | Ghi chú pháp lý / Cơ chế thực hiện |
| :--- | :--- | :--- |
| **Bảo đảm dự thầu** | **`2%` giá gói thầu** = **`1.406.240 VNĐ`** *(hiệu lực `>= 60 ngày` kể từ thời điểm đóng thầu)* | Thực hiện bằng thư bảo lãnh ngân hàng hoặc đặt cọc chuyển khoản vào tài khoản chỉ định. Hoàn trả cho nhà thầu không trúng thầu trong `05` ngày làm việc sau khi có kết quả lựa chọn nhà thầu. *(Lưu ý: Điều 14 Luật Đấu thầu 2023 quy định khung `1%–3%`; gói dịch vụ phi tư vấn/hàng hoá `<= 10 tỷ` thường `1%–1,5%`, bài tập mô phỏng chọn mức **`2%`** để tăng tính ràng buộc cam kết.)* |
| **Bảo đảm thực hiện hợp đồng** | **`5%` giá hợp đồng** *(ví dụ: `3.515.600 VNĐ` theo BAC; **`3.250.000 VNĐ`** theo giá NT-B)* | Phải nộp trước hoặc tại thời điểm hợp đồng có hiệu lực; hiệu lực đến khi hoàn tất nghiệm thu tổng thể và chuyển sang giai đoạn bảo hành. Phù hợp khung **`2%–10%` giá hợp đồng** tại Khoản 3 Điều 68 Luật Đấu thầu 2023 *(ghi chú: gói thuộc hạn mức chỉ định thầu có thể được miễn, nhưng vẫn áp dụng trong mô phỏng chào hàng cạnh tranh để bảo vệ tiến độ `69 ngày`)*. |
| **Bảo hành sản phẩm** | **`12 tháng`** kể từ ngày ký biên bản nghiệm thu bàn giao Đợt 3 | Miễn phí sửa toàn bộ lỗi phát sinh (*bug fixing*) thuộc phạm vi `22 gói WBS`: lỗi nghiêm trọng (Blocker/Critical) phản hồi & khắc phục trong **`<= 24 giờ`**, lỗi thông thường trong **`<= 72 giờ`**. |
| **Phạt chậm tiến độ** | **`0,2%` giá trị phần hợp đồng bị chậm / ngày lịch chậm tiến độ**; tổng mức phạt tối đa **`8%`** giá trị phần nghĩa vụ hợp đồng bị vi phạm | Căn cứ Điều 301 Luật Thương mại `2005` *(ví dụ trên giá NT-B `65.000.000 VNĐ`: chậm `1 ngày` phạt `130.000 VNĐ`, trần tối đa `8%` = `5.200.000 VNĐ`)*. Nếu chậm quá **`15 ngày lịch`** không có lý do bất khả kháng, Chủ đầu tư có quyền chấm dứt hợp đồng và tịch thu bảo đảm thực hiện hợp đồng (`5%`). |
| **Chấm dứt & Bất khả kháng** | Miễn phạt nếu xảy ra sự kiện bất khả kháng có thông báo bằng văn bản trong `03` ngày làm việc | Áp dụng cho thiên tai, dịch bệnh, sự cố diện rộng từ hạ tầng bên thứ ba (Colab/Supabase/Render) đã được xác minh; các bên thoả thuận gia hạn tương ứng qua phụ lục hợp đồng. |

#### C. Thang 100 điểm đánh giá kỹ thuật (ngưỡng đạt `>= 75 / 100`)

| STT | Tiêu chí đánh giá kỹ thuật | Điểm tối đa | Chi tiết thang chấm |
| :-: | :--- | :---: | :--- |
| **1** | **Kiến trúc kỹ thuật & Công nghệ lõi** | **`30`** | Stack đúng `CR-03` (`React Native/Expo` `10đ`; `FastAPI` + `PostgreSQL 15`/Storage `10đ`; `Hybrid AI/ML: MobileNetV3 + LightGBM + Hard Rules` chạy Cloud GPU `10đ`). |
| **2** | **Đáp ứng nghiệp vụ & Phạm vi 22 gói WBS** | **`20`** | Đủ `05` luồng nghiệp vụ (`8đ`); dữ liệu `>= 50` món mẫu & `3.000–5.000` ảnh Kaggle hợp pháp (`6đ`); thực nghiệm `>= 10` người dùng & đủ tài liệu bàn giao (`6đ`). |
| **3** | **SLA, Chất lượng ISO/IEC 25010 & Bảo mật** | **`20`** | Cam kết hiệu năng `<= 3s`, `>= 3` bộ phối, ảnh `<= 300 KB` (`7đ`); an toàn thông tin/ẩn danh `Uxx`/không lộ secret (`5đ`); kế hoạch kiểm thử `>= 30` Test Cases, đa thiết bị Android/iOS & dựng sạch `<= 15 phút` (`8đ`). |
| **4** | **Kế hoạch triển khai, Tiến độ `69 ngày` & Rủi ro** | **`15`** | Tiến độ chi tiết bám `M1–M5` & đường găng `15` gói (`8đ`); giải pháp quản trị rủi ro Colab GPU, lỗi `image_url`, fallback thời tiết & lịch nghỉ Tết/thi (`7đ`). |
| **5** | **Năng lực nhân sự chủ chốt & Kinh nghiệm** | **`15`** | Kinh nghiệm PM (`4đ`), Tech Lead AI/ML + FastAPI (`6đ`), QA (`3đ`) và mức độ tương đồng của hợp đồng tương tự (`2đ`). |
| | **Tổng điểm kỹ thuật (`Đ_KT`)** | **`100`** | **Ngưỡng đạt tối thiểu: `Đ_KT >= 75 / 100` điểm.** Hồ sơ dưới `75` điểm bị **LOẠI** ngay tại vòng đánh giá kỹ thuật và **không** đưa vào xét giá (`G_min`). |

---

## PHẦN 2 — THỰC HÀNH CHẤM THẦU 03 NHÀ THẦU MẪU

### 2.1. Phương Pháp Và Công Thức Chấm Điểm Tổng Hợp

Áp dụng **phương pháp kết hợp giữa kỹ thuật và giá** với cơ cấu trọng số: **`30% Kỹ thuật + 70% Giá`**.

1. **Bước 1 — Sàng lọc kỹ thuật:**
   - Chấm điểm kỹ thuật (`Đ_KT`) theo thang `100` điểm ở Mục `1.4.C`.
   - Điều kiện vượt qua: **`Đ_KT >= 75 / 100`**. Nhà thầu có `Đ_KT < 75` bị **LOẠI** ngay, không mở/không xét điểm giá và **không** được dùng làm `G_min`.
2. **Bước 2 — Tính điểm giá (`Đ_Giá`):**
   - Xác định **`G_min đạt KT`**: giá dự thầu thấp nhất trong các nhà thầu **đã vượt qua bước kỹ thuật** và **không vượt giá gói thầu (`BAC = 70.312.000 VNĐ`)**.
   - Công thức:

   ```math
   \text{Đ}_{\text{Giá}, i} = \frac{G_{\min \text{ đạt KT}}}{G_i} \times 100
   ```

3. **Bước 3 — Tính điểm tổng hợp (`Đ_TH`):**

   ```math
   \text{Đ}_{\text{TH}, i} = 0{,}30 \times \text{Đ}_{\text{KT}, i} + 0{,}70 \times \text{Đ}_{\text{Giá}, i}
   ```

   - Nhà thầu có **`Đ_TH` cao nhất** và có giá đề nghị trúng thầu **`<= BAC`** (`70.312.000 VNĐ`) sẽ được xếp **Hạng 1 — Đề nghị trúng thầu**.

---

### 2.2. Hồ Sơ Dự Thầu Và Bảng Chấm Điểm Chi Tiết 03 Nhà Thầu (`NT-A`, `NT-B`, `NT-C`)

#### A. Bảng chấm chi tiết điểm kỹ thuật (`Đ_KT` — thang 100 điểm)

| STT | Tiêu chí đánh giá kỹ thuật | Tối đa | **`NT-A`** *(Giá thấp)* | **`NT-B`** *(Cân bằng)* | **`NT-C`** *(Giá cao)* |
| :-: | :--- | :---: | :---: | :---: | :---: |
| 1 | Kiến trúc kỹ thuật & Công nghệ lõi (`Expo`, `FastAPI`, `PostgreSQL 15`, `Hybrid AI/ML`) | 30 | 19 | 27 | 26 |
| 2 | Đáp ứng nghiệp vụ & Phạm vi `22` gói WBS | 20 | 14 | 18 | 17 |
| 3 | SLA (`<= 3s`), Chất lượng ISO/IEC 25010 & Bảo mật | 20 | 12 | 18 | 17 |
| 4 | Kế hoạch triển khai, Tiến độ `69 ngày` & Quản trị rủi ro | 15 | 11 | 14 | 13 |
| 5 | Năng lực nhân sự chủ chốt & Hợp đồng tương tự | 15 | 12 | 13 | 13 |
| | **Tổng điểm kỹ thuật (`Đ_KT`)** | **100** | **`68`** | **`90`** | **`86`** |
| | **Kết luận vòng kỹ thuật (ngưỡng `>= 75`)** | — | **KHÔNG ĐẠT → LOẠI** | **ĐẠT** | **ĐẠT** |

*Nhận xét nhanh về kỹ thuật từng nhà thầu:*
- **`NT-A` (`68/100` — LOẠI):** Đề xuất chỉ dùng gợi ý *rule-based* đơn giản (bỏ qua huấn luyện `MobileNetV3` + `LightGBM` trên Cloud GPU), chưa cam kết cơ chế đo SLA `<= 3s` và bộ `>= 30` Test Cases đa nền tảng Android/iOS, đồng thời thiếu kế hoạch dự phòng khi Colab/Supabase chạm hạn mức → không đạt chất lượng cốt lõi của đề tài NCKH `SmartOutfit`.
- **`NT-B` (`90/100` — ĐẠT):** Đáp ứng trọn vẹn kiến trúc `CR-03` (`React Native/Expo`, `FastAPI`, `PostgreSQL 15`, `MobileNetV3 + LightGBM`), cam kết rõ SLA `<= 3,0s` (`p95 <= 3,5s`), quy trình ẩn danh dữ liệu `Uxx`, kế hoạch quản trị rủi ro Colab GPU/`image_url`/lịch nghỉ Tết bám sát `69 ngày lịch` và nhân sự giàu kinh nghiệm.
- **`NT-C` (`86/100` — ĐẠT):** Đáp ứng đầy đủ yêu cầu kỹ thuật và phạm vi `22 gói WBS`, tuy nhiên phương án kiểm thử tự động và kịch bản fallback khi mất kết nối OpenWeatherMap / hết quota Free Tier chưa chi tiết bằng `NT-B`.

#### B. Bảng tổng hợp chấm điểm kỹ thuật – giá & xếp hạng (`30% KT + 70% Giá`)

- **`G_min đạt KT`** = `min(G_NT-B, G_NT-C)` = `min(65.000.000; 70.000.000)` = **`65.000.000 VNĐ`** *(KHÔNG lấy `G_NT-A = 52.000.000 VNĐ` vì `NT-A` bị loại ở bước kỹ thuật).*
- **`BAC` (Giá gói thầu trần):** **`70.312.000 VNĐ`**.

| Nhà thầu | `Đ_KT` (`/100`) | Đạt KT (`>= 75`)? | Giá dự thầu `G_i` (VNĐ) | So với `BAC` (`70.312.000`) | `Đ_Giá` `= (G_min / G_i) × 100` | Điểm KT quy đổi (`0,30 × Đ_KT`) | Điểm Giá quy đổi (`0,70 × Đ_Giá`) | Tổng điểm `Đ_TH` | Xếp hạng / Kết luận |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`NT-A`** | **`68`** | **Không** (`< 75`) | `52.000.000` | `-18.312.000` (`-26,04%`) | *Không xét* | *Không xét* | *Không xét* | *Không xét* | **LOẠI** *(không đạt kỹ thuật)* |
| **`NT-B`** | **`90`** | **Có** | **`65.000.000`** *(G_min đạt KT)* | **`-5.312.000` (`-7,55%`)** | **`100,00`** | `27,00` | `70,00` | **`97,00`** | **Hạng 1 — TRÚNG THẦU** |
| **`NT-C`** | **`86`** | **Có** | `70.000.000` | `-312.000` (`-0,44%`) | **`92,86`** | `25,80` | `65,00` | **`90,80`** | **Hạng 2** *(dự phòng)* |

*(Kiểm chứng số học chi tiết:*
- *`NT-B`: `Đ_Giá = (65.000.000 / 65.000.000) × 100 = 100,00`; `Đ_TH = 0,30 × 90 + 0,70 × 100,00 = 27,00 + 70,00 = 97,00`.*
- *`NT-C`: `Đ_Giá = (65.000.000 / 70.000.000) × 100 = 92,8571... ≈ 92,86`; `Đ_TH = 0,30 × 86 + 0,70 × (65.000.000 / 70.000.000 × 100) = 25,80 + 65,00 = 90,80` — nếu tính từ giá trị làm tròn `92,86` thì `25,80 + 65,002 = 90,802 ≈ 90,80`, hoàn toàn nhất quán.)*

#### C. Biểu đồ so sánh điểm kỹ thuật và giá dự thầu của 03 nhà thầu

```mermaid
xychart-beta
    title "So sanh Gia du thau (Trieu VND) so voi BAC = 70.31 Trieu VND"
    x-axis ["NT-A (LOAI KT=68)", "NT-B (HANG 1 KT=90)", "NT-C (HANG 2 KT=86)", "Tran BAC"]
    y-axis "Trieu VND" 0 --> 78
    bar [52.00, 65.00, 70.00, 70.31]
```

---

### 2.3. Phân Tích Quyết Định: Vì Sao Loại `NT-A` Và Chọn `NT-B`?

#### 1. Vì sao KHÔNG chọn `NT-A` dù giá dự thầu thấp nhất (`52.000.000 VNĐ`)?
- **Vi phạm ngưỡng kỹ thuật bắt buộc (`Đ_KT = 68 < 75`):** Theo Luật Đấu thầu 2023 và quy định tại HSMT, nhà thầu phải đáp ứng yêu cầu chất lượng tối thiểu trước khi được xét giá. `NT-A` cắt giảm mô hình Hybrid AI/ML, thiếu cam kết SLA `<= 3s` và kế hoạch kiểm thử theo **ISO/IEC 25010** nên **không đảm bảo đạt mục tiêu NCKH & QLDA `MT1`–`MT6`**.
- **Không được đưa giá của `NT-A` vào `G_min`:** Nếu sai nguyên tắc lấy `52.000.000 VNĐ` làm `G_min`, điểm giá của các nhà thầu đạt kỹ thuật sẽ bị bóp méo do so sánh với một giải pháp *thiếu phạm vi*. Khi `NT-A` bị loại, giá `52.000.000 VNĐ` mất tư cách tham chiếu.
- **Rủi ro chi phí ẩn & vỡ tiến độ (*False Economy*):** Tiết kiệm danh nghĩa `13.000.000 VNĐ` so với `NT-B` nhưng kéo theo nguy cơ phải làm lại (*rework*) phần AI/ML, Mobile/API và kiểm thử bảo mật — chi phí sửa đổi có thể vượt xa `BAC = 70.312.000 VNĐ` và chắc chắn trễ hạn chót **`2027-02-11` (`69 ngày`)**.

#### 2. Vì sao CHỌN `NT-B` là nhà thầu trúng thầu?
- **Điểm kỹ thuật cao nhất (`90/100`):** Vượt ngưỡng `75` tới **`+15` điểm** và cao hơn `NT-C` **`+4` điểm** ở kiến trúc Hybrid AI/ML, kiểm soát rủi ro và kế hoạch chất lượng ISO/IEC 25010.
- **Tổng điểm tổng hợp vượt trội (`97,00/100`):** Dẫn đầu tuyệt đối (cao hơn `NT-C` **`+6,20` điểm**), đồng thời có **giá thấp nhất trong các nhà thầu đạt kỹ thuật** (`G_min đạt KT = 65.000.000 VNĐ` → `Đ_Giá = 100,00`).
- **Tối ưu ngân sách, không vượt `BAC`:** Giá trúng thầu **`65.000.000 VNĐ`** thấp hơn giá gói thầu **`BAC = 70.312.000 VNĐ`**, giúp tiết kiệm **`5.312.000 VNĐ`** (tỷ lệ tiết kiệm **`7,55%`**) để giữ lại làm quỹ dự phòng quản trị thay đổi (CR) hoặc chi phí phát sinh ngoài dự kiến của Chủ đầu tư.
- **Cơ cấu giải ngân & bảo đảm hợp đồng khi ký kết với `NT-B` (`65.000.000 VNĐ`):**
  - **Bảo đảm thực hiện hợp đồng (`5%`):** **`3.250.000 VNĐ`**
  - **Đợt 1 (`30%`):** **`19.500.000 VNĐ`** *(sau ký HĐ + bảo đảm + nghiệm thu M1–M2)*
  - **Đợt 2 (`40%`):** **`26.000.000 VNĐ`** *(sau nghiệm thu M3 tích hợp E2E)*
  - **Đợt 3 (`30%`):** **`19.500.000 VNĐ`** *(sau nghiệm thu tổng thể M4–M5 & bàn giao bảo hành 12 tháng)*

---

### 2.4. Kết Luận & Kiến Nghị Phê Duyệt Kết Quả Lựa Chọn Nhà Thầu

1. **Nhà thầu trúng thầu:** **`NT-B`** — Giá đề nghị trúng thầu trọn gói: **`65.000.000 VNĐ`** *(Sáu mươi lăm triệu đồng chẵn)*.
2. **Thời gian thực hiện hợp đồng:** **`69 ngày lịch`** (`2026-12-05` → `2027-02-11`), loại hợp đồng **Trọn gói**, bảo hành **`12 tháng`**.
3. **Nhà thầu xếp hạng 2 (dự phòng):** **`NT-C`** (`Đ_TH = 90,80`, giá `70.000.000 VNĐ`) — chỉ mời thương thảo khi `NT-B` từ chối ký hợp đồng (khi đó `NT-B` mất bảo đảm dự thầu `2%`).
4. **Nhà thầu bị loại:** **`NT-A`** (`Đ_KT = 68/100 < 75`, hoàn trả bảo đảm dự thầu `1.406.240 VNĐ` theo quy định).

---

*Tài liệu lập bởi Vũ Tuấn Khanh (`tuankhanh594` – BA) phục vụ Đồ án Cuối kỳ học phần `CSE392` (`Closes #27`). Chờ PM (`iam-mia`) và QA (`ahnhtu22`) kiểm tra chéo (`DoD-04`) trước khi đóng Issue.*
