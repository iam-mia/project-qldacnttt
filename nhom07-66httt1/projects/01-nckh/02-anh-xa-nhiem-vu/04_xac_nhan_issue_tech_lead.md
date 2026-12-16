# 04. Xác Nhận Phân Công Và Lộ Trình Kỹ Thuật Issue Tech Lead (Kiến Trúc & Giải Thuật)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 02 – Ánh xạ nhiệm vụ & Quản lý trên GitHub Projects  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người xác nhận:** Đặng Xuân Minh (Tech Lead – Tài khoản GitHub: `XuanMinh833`, STT 3) · **Ngày:** 10/12/2026  
> **Tham chiếu & Đối chiếu:** `01_anh_xa_nhiem_vu_va_github_projects.md` ([GitHub Project #8](https://github.com/users/iam-mia/projects/8)), `03_wbs_phan_ra_cong_viec.md`, `02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `04_checklist_kiem_tra_uoc_luong.md`, `05_du_toan_chi_phi_va_ha_tang.md` và commit `[task03] 2c65975`.

---

## 1. Xác Nhận Phân Công Nhiệm Vụ Tech Lead (`XuanMinh833`) & Đối Chiếu Commit `[task03] 2c65975`

Tôi xác nhận đã tiếp nhận đầy đủ các GitHub Issues được phân công trên **GitHub Project #8** cho vai trò **Tech Lead (`XuanMinh833`)**, đồng bộ 100% với phương án cân bằng tải và làm phẳng đỉnh tuần (*Resource Smoothing*) đã chốt tại commit **`[task03] 2c65975`** (`docs(nhom07-66httt1): [task03] ra soat PERT ky thuat va lam phang tai nguon luc theo tuan`). Tổng quỹ giờ công của Tech Lead sau cân bằng là **31.00 giờ** (`68.89%` quỹ khả dụng `45.00` giờ, định mức `9.00 giờ/tuần` với `Focus Factor = 0.75`, trạng thái **Optimal**):

- **Đã hoàn thành (`Done`):** `#4` (`1.4` – Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS `03_wbs_phan_ra_cong_viec.md`, `4.00h`, commit `6286548`).
- **Đang phối hợp (`In Progress` / `Todo` Tuần 5):** Rà soát PERT kỹ thuật và làm phẳng tải cho Task 03 tại `#7` (commit `2c65975`) và kiểm tra mã nguồn sạch trên Git tại `#22` (`5.3`, Tuần 5, `2.00h` / `10.00h`, phối hợp cùng PM `6.00h` & QA `2.00h`).
- **05 Issues trọng tâm về Kiến trúc & Giải thuật trong Tuần 2 – Tuần 4 (`25.00h`):** `#9`, `#10`, `#12`, `#13`, `#16`.

| GitHub Issue | Mã WBS | Milestone (Tuần) | Thời gian (`Start` → `Target`) | Vai trò Tech Lead & Phối hợp | Giờ công TL (`E`) / Tổng Issue | `\sigma` (PERT) | Sản phẩm |
| :-: | :-: | :-: | :---: | :--- | :-: | :-: | :-: |
| **`#9`** | `2.3` | Tuần 2 | `2026-12-12` → `2026-12-18` | Phụ trách chính (**A/R**) | **6.00h** / 6.00h | `1.00h` | `SP3` |
| **`#10`** | `2.4` | Tuần 2 | `2026-12-12` → `2026-12-18` | Phụ trách chính (**A/R**) | **7.00h** / 7.00h | `1.67h` (**Cao**) | `SP2` |
| **`#12`** | `3.1` | Tuần 3 | `2026-12-19` → `2026-12-25` | Đồng thực hiện chính (**R**) phần schema/seed, cùng Dev (`2h`) & BA (`2h`) | **4.00h** / 8.00h | `1.67h` (**Cao**) | `SP3` |
| **`#13`** | `3.2` | Tuần 3 | `2026-12-19` → `2026-12-25` | Đồng thực hiện (**R**) Engine gợi ý Python & API gợi ý, cùng Dev (`6h`) | **6.00h** / 12.00h | `2.33h` (**Rất cao**) | `SP1, SP2` |
| **`#16`** | `4.1` | Tuần 4 | `2026-12-26` → `2027-01-01` | Phối hợp (**R**) tinh chỉnh trọng số cá nhân hoá & chống lặp, cùng Dev (`6h`) | **2.00h** / 8.00h | `1.67h` (**Cao**) | `SP1, SP2` |

> **Đối chiếu kết quả rà soát từ commit `[task03] 2c65975` (theo bản PERT ngày 09/12/2026):**
> 1. Tại `02_bang_uoc_luong_pert_wbs.md`: Đã kiểm tra và thống nhất định mức PERT cho các gói thiết kế & lập trình lõi (`1.4`, `2.3`, `2.4`, `3.1`, `3.2`, `3.3`, `4.1`); giảm thiểu rủi ro của `3.2` (`#13`, `12.00h`, `\sigma = 1.33h`) và `4.1` (`#16`, `8.00h`) bằng việc tách phần Engine gợi ý & script CSDL sang Tech Lead đồng thực hiện và tái sử dụng bộ luật đã chốt ở `2.4` (`#10`).
> 2. Tại `03_danh_gia_va_can_bang_nguon_luc.md`: Áp dụng *Resource Smoothing* xử lý triệt để các đỉnh quá tải cục bộ ban đầu của Tech Lead ở Tuần 2 (`13.00h` -> `9.00h`) và Tuần 3 (`10.00h` -> `9.00h`), đảm bảo `100%` các tuần giữ mức `<= 9.00 giờ/tuần`.

---

## 2. Lộ Trình Kỹ Thuật Chi Tiết Cho 05 Issue Trọng Tâm (`#9`, `#10`, `#12`, `#13`, `#16`)

### 2.1. Kiến trúc hệ thống & Ngăn xếp công nghệ thống nhất (Ràng buộc `C3`, `C4`)
- **Tầng giao diện (Presentation – `nhom07-66httt1/src/frontend/`):** **React / Next.js + Tailwind CSS** (`Node.js >= 18.x`), giao tiếp Backend qua RESTful JSON API (`http://localhost:3000` ↔ `http://localhost:8000`).
- **Tầng nghiệp vụ & Giải thuật (Application / Engine – `nhom07-66httt1/src/backend/`):** **Python `>= 3.10` + FastAPI + Uvicorn** (tài liệu API tự động tại `/docs`), tách riêng module **Engine gợi ý (Rule-based + Scoring)** và tầng dịch vụ thời tiết (mặc định chọn/giả lập nội bộ `100%` offline ổn định, có biến môi trường `.env` sẵn sàng mở rộng OpenWeatherMap Free Tier).
- **Tầng dữ liệu (Data – `nhom07-66httt1/src/database/`):** **SQLite 3** (file `.db` chạy nhanh cục bộ với chi phí `0 VNĐ`) với lược đồ ORM chuẩn tương thích **PostgreSQL 15**.

### 2.2. Kế hoạch kỹ thuật, Đầu vào – Đầu ra & Tiêu chí nghiệm thu từng Issue

| Issue | Mục tiêu & Hạng mục kỹ thuật Tech Lead phụ trách | Đầu vào phụ thuộc (*Dependencies*) | Đầu ra bàn giao & Vị trí lưu trữ | Tiêu chí nghiệm thu kỹ thuật (*Acceptance Criteria*) |
| :-: | :--- | :--- | :--- | :--- |
| **`#9`** | • Thiết kế sơ đồ kiến trúc 3 lớp (`Next.js` ↔ `FastAPI` ↔ `SQLite/PostgreSQL 15`).<br>• Thiết kế sơ đồ ERD 5 bảng cốt lõi (`Users`, `ClothingItems`, `Outfits`, `WearHistory`, `Feedbacks`) chuẩn khoá ngoại & ràng buộc dữ liệu.<br>• Đặc tả hợp đồng API (~10 REST endpoints: hồ sơ, CRUD tủ đồ/upload ảnh, bối cảnh, gợi ý, phản hồi & lịch sử mặc) kèm mẫu request/response JSON. | Đặc tả 5 luồng nghiệp vụ & danh sách thuộc tính món đồ (`>= 5` thuộc tính) từ `#8` (BA). | • Tài liệu kiến trúc hệ thống, sơ đồ ERD và đặc tả API endpoints (`SP3`) trong `nhom07-66httt1/docs/`. | • Lược đồ ERD 5 bảng đầy đủ quan hệ 1-N/N-N, tương thích SQLite 3 & PostgreSQL 15.<br>• Hợp đồng API rõ ràng, không nhập nhằng kiểu dữ liệu để Dev (`#13`, `#14`) và QA (`#11`) làm việc song song ngay từ Tuần 2. |
| **`#10`** | • Đặc tả tập **luật cứng (*Hard Rules*)**: điều kiện ghép thành phần hợp lệ (Áo – Quần/Váy – Áo khoác – Giày/Phụ kiện), lọc theo bối cảnh thời tiết/nhiệt độ và mức độ trang trọng theo dịp mặc.<br>• Đặc tả tập **luật mềm (*Soft Rules*) & Công thức chấm điểm (*Scoring*)**: tương thích màu sắc, chất liệu, sở thích trong `Users`, hệ số cộng/trừ từ `Feedbacks` (Thích/Không thích) và cơ chế giảm điểm chống lặp từ `WearHistory`.<br>• Thiết kế cơ chế sinh lý do giải thích minh bạch cho từng bộ phối. | Yêu cầu nghiệp vụ (`#8`) & cấu trúc thuộc tính bảng trong ERD (`#9`). | • Tài liệu đặc tả bộ luật phối đồ & cơ chế chấm điểm cá nhân hoá (`SP2`) trong `nhom07-66httt1/docs/`. | • Bộ luật nhất quán, xử lý được các tổ hợp bối cảnh thông dụng và tránh trả về rỗng khi tủ đồ đạt chuẩn.<br>• QA (`#11`) kiểm chứng được ngay bằng `>= 15` kịch bản thời tiết–dịp mặc; tái sử dụng trực tiếp khi lập trình `#13` & `#16`. |
| **`#12`** | • Khởi tạo script tạo bảng/migration ORM tương thích **SQLite 3** & **PostgreSQL 15** cho 5 bảng từ `#9`.<br>• Viết script `seed data` nạp tự động `>= 50` món đồ mẫu (phân bổ tối thiểu `>= 18` áo, `>= 14` quần/váy, `>= 8` áo khoác, `>= 10` giày/phụ kiện; mỗi món `>= 5` thuộc tính chuẩn) cho `>= 02` hồ sơ người dùng (`>= 20` món/hồ sơ).<br>• Tích hợp tệp ảnh đã nén từ Dev (`2h`) và dữ liệu thuộc tính từ BA (`2h`). | Lược đồ ERD (`#9`), danh sách thuộc tính (`#8`), ảnh chuẩn hoá từ Dev & dữ liệu thuộc tính từ BA. | • Script schema/migration & seed data tại `nhom07-66httt1/src/database/`. | • Script khởi tạo & nạp seed chạy sạch `100%` không lỗi khoá ngoại trên SQLite 3.<br>• Dữ liệu mẫu đủ đa dạng để Engine gợi ý trả về `>= 3` bộ phối hợp lệ trên mỗi hồ sơ mẫu. |
| **`#13`** | • Lập trình **Module Engine gợi ý Python** (cài đặt đầy đủ *Hard Rules*, *Soft Rules*, công thức *Scoring* và hàm tạo lý do phù hợp từ `#10`).<br>• Xây dựng endpoint API gợi ý trên **FastAPI** và phối hợp *Pair Work* cùng Dev (`6h`: API hồ sơ, CRUD tủ đồ, upload ảnh `StaticFiles`, API bối cảnh thời tiết) để hoàn thiện backend.<br>• Tối ưu truy vấn/tính toán tổ hợp nhằm giữ độ trễ thấp. | Schema & seed (`#12`), hợp đồng API (`#9`), đặc tả thuật toán (`#10`). | • Mã nguồn Engine gợi ý & API FastAPI tại `nhom07-66httt1/src/backend/` (kiểm thử qua `/docs`). | • API gợi ý trả về `>= 3` bộ phối hợp lệ kèm lý do phù hợp; thời gian phản hồi trung bình `<= 3 giây` trên `localhost`.<br>• Đảm bảo tích hợp thông suốt với Frontend (`#14`) tại mốc kiểm thử `#15`. |
| **`#16`** | • Phối hợp cùng Dev (`6h`) rà soát và tinh chỉnh cơ chế **cập nhật trọng số ưu tiên** theo phản hồi **Thích / Không thích** (`Feedbacks`) và **giảm điểm lặp lại** đối với các món đồ vừa xuất hiện trong lịch sử mặc (`WearHistory`).<br>• Kiểm chứng sự thay đổi thứ hạng gợi ý trước–sau khi có phản hồi và sửa các ngoại lệ logic nếu phát sinh. | Bản lõi Prototype Web đã pass kiểm thử tích hợp Tuần 3 (`#15`). | • Cập nhật module Scoring cá nhân hoá & chống lặp tại `nhom07-66httt1/src/backend/`. | • Thứ hạng bộ phối thay đổi đúng hướng sau thao tác Thích/Không thích và *"Chọn mặc hôm nay"*.<br>• Tỷ lệ bộ phối hợp lệ đạt `>= 90%` trên `>= 15` kịch bản chuẩn tại Test Report (`#17`). |

---

## 3. Kế Hoạch Cân Bằng Tải Theo Tuần (Resource Smoothing) & Kiểm Soát Rủi Ro Kỹ Thuật

### 3.1. Phân bổ giờ công thực tế của Tech Lead (`31.00h`, đối chiếu commit `2c65975`)
Theo phương án *Resource Smoothing* tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.2, cập nhật bởi commit `2c65975`), toàn bộ **31.00 giờ** của Tech Lead được rải phẳng để loại bỏ đỉnh quá tải ở Tuần 2 (`13.00h` -> `9.00h`) và Tuần 3 (`10.00h` -> `9.00h`):

| Tuần | Quỹ khả dụng/tuần | Giờ công trước Smoothing | Giờ công sau Smoothing (`2c65975`) | Chi tiết phân bổ triển khai theo tuần | Mức tải tuần |
| :-: | :-: | :-: | :-: | :--- | :-: |
| **Tuần 1** | 9.00h | 4.00h | **6.00h** | Hoàn thiện `#4` (`03_wbs_phan_ra_cong_viec.md`, `4.00h`, đã đóng `Done`) + khởi tạo sớm khung thiết kế ERD & API `#9` (`2.00h`). | `66.67%` |
| **Tuần 2** | 9.00h | 13.00h* | **9.00h** | Hoàn thiện kiến trúc, ERD & API `#9` (`4.00h` còn lại) + triển khai đặc tả bộ luật phối đồ `#10` (`5.00h` lõi) & khởi tạo sớm khung schema `#12` (`2.00h` gối đầu cuối tuần; `2.00h` rà soát/tinh chỉnh luật gối sang tuần sau). | `100.00%` |
| **Tuần 3** | 9.00h | 10.00h* | **9.00h** | Hoàn tất script seed `#12` (`2.00h` còn lại) + lập trình Engine gợi ý & API gợi ý `#13` (`6.00h`, kèm tinh chỉnh luật chuyển tiếp từ `#10`). | `100.00%` |
| **Tuần 4** | 9.00h | 2.00h | **5.00h** | Thực hiện phần tinh chỉnh trọng số cá nhân hoá `#16` (`2.00h`) + đồng kiểm thử tích hợp, tối ưu độ trễ `<= 3s` và xử lý ngoại lệ logic gợi ý trước nghiệm thu (`+3.00h` làm phẳng từ Tuần 2–3). | `55.56%` |
| **Tuần 5** | 9.00h | 2.00h | **2.00h** | Kiểm tra mã nguồn sạch (`src/backend/`, `src/frontend/`, `src/database/`) trên Git ở `#22` (`2.00h`) phục vụ nghiệm thu & mở PR. | `22.22%` |
| **Tổng** | **45.00h** | **31.00h** | **31.00h** | **100% tuần `<= 9.00h`, tổng `Utilization = 68.89%` (Optimal).** | **Optimal** |

### 3.2. Kiểm soát rủi ro PERT cao & Điểm nghẽn đơn điểm (`SPOF-01`, `SPOF-02`)
1. **Giảm thiểu rủi ro gói PERT cao `#13` (`\sigma = 2.33h`) và vòng lặp `#16`:** Tách phần Engine gợi ý & script CSDL cho Tech Lead trực tiếp cài đặt và tái sử dụng bộ luật đã chuẩn hoá ở `#10` (`2.4`) để tránh viết lại logic trong Tuần 3–4 (đúng theo xác nhận tại commit `2c65975`).
2. **Xử lý `SPOF-02` (Tech Lead giữ thuật toán gợi ý, `K4 = 4`):** Thực hiện *Pair Work* trực tiếp với Dev (`HuyHoang5906`, `K4 = 3`) ngay từ bước ghép API `#13`, kèm docstring/comment giải thích rõ công thức scoring và trọng số trong mã Python để Dev có thể tự tinh chỉnh khi Tech Lead bận đột xuất.
3. **Đảm bảo vai trò Backup cho `SPOF-01` (Frontend Next.js, `K6 = 3`):** Theo dõi cấu trúc component Tailwind CSS của Dev từ Tuần 2–3 trên nhánh `nhom07-66httt1` để sẵn sàng hỗ trợ tiếp quản giao diện `#14` khi cần thiết.

---

## 4. Cam Kết Quy Trình Git, GitHub Projects & Kỷ Luật Mã Nguồn

1. **Cập nhật trạng thái trên GitHub Project #8:** Chuyển thẻ Issue (`#9`, `#10`, `#12`, `#13`, `#16`, `#22`) từ **Todo** → **In Progress** ngay khi bắt đầu thực hiện và chuyển sang **Done** sau khi hoàn tất đầu ra, kiểm tra chéo đạt tiêu chí nghiệm thu.
2. **Quy ước Commit trên nhánh `nhom07-66httt1`:**
   - Gắn `Refs #<Issue>` khi đang triển khai (`docs(nhom07-66httt1): ...`, `feat(nhom07-66httt1): ...`) và `Closes #<Issue>` khi hoàn tất toàn bộ đầu ra của Issue.
   - Luôn chạy `git pull origin nhom07-66httt1` trước khi làm việc; tuyệt đối không commit vào nhánh `main`, không sửa tệp ngoài thư mục `nhom07-66httt1/` hay tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`).
3. **Kỷ luật mã nguồn sạch (`.gitignore`):** Kiểm soát chặt ở cả `#12`, `#13`, `#16` và `#22` để tuyệt đối không đưa `venv/`, `.venv/`, `__pycache__/`, `node_modules/`, `.env`, tệp nén hoặc tệp tạm lên kho lưu trữ.
