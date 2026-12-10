# 03. Xác Nhận Phân Công Và Lộ Trình Kỹ Thuật Issue Dev (Prototype Web)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 02 – Ánh xạ nhiệm vụ & Quản lý trên GitHub Projects  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người xác nhận:** Vũ Huy Hoàng (Dev – Tài khoản GitHub: `HuyHoang5906`, STT 4) · **Ngày:** 10/12/2026  
> **Tham chiếu:** `01_anh_xa_nhiem_vu_va_github_projects.md` ([GitHub Project #8](https://github.com/users/iam-mia/projects/8)), `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `05_du_toan_chi_phi_va_ha_tang.md`.

---

## 1. Xác Nhận Phân Công Nhiệm Vụ Dev (`HuyHoang5906`)

Tôi xác nhận đã tiếp nhận đầy đủ các GitHub Issues được phân công trên **GitHub Project #8** cho vai trò **Dev (`HuyHoang5906`)**, với tổng quỹ giờ công sau cân bằng tải là **36.00 giờ** (`80.00%` quỹ khả dụng `45.00` giờ, `9.00 giờ/tuần` với `Focus Factor = 0.75`):
- **Đã hoàn thành (`Done`):** `#3` (`1.3` – Tuyên bố phạm vi `02_tuyen_bo_pham_vi.md`, `5.00h`, commit `29065fa`).
- **05 Issues triển khai lập trình Prototype Web trong Tuần 2 – Tuần 5 (`31.00h`):** `#12`, `#13`, `#14`, `#16`, `#18`.

| GitHub Issue | Mã WBS | Milestone (Tuần) | Thời gian (`Start` → `Target`) | Vai trò Dev & Phối hợp | Giờ công Dev (`E`) / Tổng Issue | Sản phẩm |
| :-: | :-: | :-: | :---: | :--- | :-: | :-: |
| **`#12`** | `3.1` | Tuần 3 | `2026-12-19` → `2026-12-25` | Đồng thực hiện (**R**) cùng TL (`4h`) & BA (`2h`) | **2.00h** / 8.00h | `SP3` |
| **`#13`** | `3.2` | Tuần 3 | `2026-12-19` → `2026-12-25` | Đồng thực hiện (**R**) cùng TL (`6h`) | **6.00h** / 12.00h | `SP1, SP2` |
| **`#14`** | `3.3` | Tuần 3 | `2026-12-19` → `2026-12-25` | Phụ trách chính (**A/R**), TL làm Backup (`SPOF-01`) | **12.00h** / 12.00h | `SP1` |
| **`#16`** | `4.1` | Tuần 4 | `2026-12-26` → `2027-01-01` | Phụ trách chính (**R**), phối hợp TL (`2h`) | **6.00h** / 8.00h | `SP1, SP2` |
| **`#18`** | `4.3` | Tuần 4 | `2026-12-26` → `2027-01-01` | Phụ trách chính (**A/R**) | **5.00h** / 5.00h | `SP1` |

---

## 2. Lộ Trình Kỹ Thuật Chi Tiết Cho 05 Issue Prototype Web (`#12`, `#13`, `#14`, `#16`, `#18`)

### 2.1. Ngăn xếp công nghệ & Kiến trúc thống nhất (Ràng buộc `C3`)
- **Frontend:** **React / Next.js + Tailwind CSS** chạy trên **Node.js >= 18.x** (`nhom07-66httt1/src/frontend/`).
- **Backend & Module gợi ý:** **Python >= 3.10 + FastAPI + Uvicorn**, sinh tài liệu API tự động qua Swagger UI `/docs` (`nhom07-66httt1/src/backend/`).
- **Cơ sở dữ liệu:** **SQLite 3** (mặc định chạy nhanh cục bộ) có lược đồ ORM chuẩn tương thích **PostgreSQL 15** (`nhom07-66httt1/src/database/`).

### 2.2. Kế hoạch kỹ thuật & Tiêu chí nghiệm thu từng Issue

| Issue | Mục tiêu & Hạng mục kỹ thuật Dev phụ trách | Đầu vào phụ thuộc (*Dependencies*) | Đầu ra bàn giao & Vị trí mã nguồn | Tiêu chí nghiệm thu kỹ thuật (*Acceptance Criteria*) |
| :-: | :--- | :--- | :--- | :--- |
| **`#12`** | • Chuẩn hoá bộ ảnh trang phục mẫu (nén `.webp`/`.jpg`, `<= 1–2 MB`/ảnh) cho `>= 50` món đồ đa dạng (áo, quần/váy, áo khoác, giày/phụ kiện).<br>• Hỗ trợ TL hoàn thiện script nạp dữ liệu (`seed data`) cho `>= 02` hồ sơ mẫu, kiểm tra tính toàn vẹn khoá ngoại và đường dẫn ảnh cục bộ. | Lược đồ ERD 5 bảng từ `#9` (TL) & danh sách thuộc tính nghiệp vụ từ `#8` (BA). | • Tập ảnh mẫu + script kiểm tra seed tại `nhom07-66httt1/src/database/`. | • Nạp thành công `100%` không lỗi trên SQLite 3 (tương thích PostgreSQL 15).<br>• Đạt tối thiểu `>= 50` món đồ (mỗi món `>= 5` thuộc tính), `>= 02` hồ sơ mẫu (`>= 20` món/hồ sơ). |
| **`#13`** | • Khởi tạo cấu trúc dự án FastAPI, kết nối ORM SQLite/PostgreSQL và cấu hình CORS cho Next.js.<br>• Lập trình các RESTful API cốt lõi: quản lý hồ sơ/sở thích (`Users`), CRUD món đồ tủ đồ (`ClothingItems`), upload & phục vụ ảnh cục bộ (`StaticFiles`), endpoint chọn/giả lập bối cảnh thời tiết & dịp mặc.<br>• Phối hợp TL ghép API gợi ý (`Engine Rule-based`) vào endpoint chung. | Schema CSDL (`#12`), đặc tả hợp đồng API (`#9`) & bộ luật phối đồ (`#10`) từ TL. | • Mã nguồn API Backend tại `nhom07-66httt1/src/backend/` hoạt động qua `/docs` (Swagger UI). | • Toàn bộ API hồ sơ, tủ đồ, upload ảnh & bối cảnh phản hồi đúng chuẩn JSON.<br>• API gợi ý trả về `>= 3` bộ phối hợp lệ kèm giải thích với thời gian phản hồi trung bình `<= 3 giây` trên `localhost`. |
| **`#14`** | • Khởi tạo dự án Next.js + Tailwind CSS với layout responsive cho cả PC và trình duyệt di động.<br>• Xây dựng các màn hình lõi: (1) Chọn/tạo hồ sơ & thiết lập sở thích; (2) Quản lý tủ đồ số (thêm/xem/sửa/xoá/lọc/tìm kiếm kèm ảnh); (3) Chọn bối cảnh thời tiết & dịp mặc để nhận danh sách gợi ý bộ phối kèm lý do phù hợp. | Đặc tả 5 luồng UI (`#8`), bộ Test Cases (`#11`) & các API lõi từ `#13`. | • Mã nguồn giao diện Web tại `nhom07-66httt1/src/frontend/`. | • Giao diện hiển thị rõ ràng, không vỡ layout trên màn hình PC & mobile.<br>• Thao tác thêm mới 01 món đồ qua biểu mẫu web mất `<= 1 phút`; thông suốt tích hợp với Backend (`#15`). |
| **`#16`** | • Xây dựng nút đánh giá **Thích / Không thích** cho từng bộ phối gợi ý và nút xác nhận **"Chọn mặc hôm nay"** trên Frontend.<br>• Lập trình API ghi nhận `Feedbacks` & `WearHistory`, trang xem **Lịch sử trang phục đã mặc** theo ngày.<br>• Phối hợp TL (`2h`) kiểm chứng vòng lặp cập nhật trọng số ưu tiên & giảm lặp lại món đồ vừa mặc gần đây. | Prototype Web bản lõi đã pass tích hợp Tuần 3 (`#15`). | • Bản cập nhật hoàn thiện 05 luồng chức năng cốt lõi tại `src/frontend/` và `src/backend/`. | • Kiểm chứng được thứ hạng gợi ý thay đổi sau đánh giá Thích/Không thích và món vừa mặc bị giảm ưu tiên.<br>• Tỷ lệ bộ phối hợp lệ đạt `>= 90%` trên `>= 15` kịch bản chuẩn. |
| **`#18`** | • Xử lý toàn bộ lỗi chức năng, hiệu năng & giao diện được QA ghi nhận trong Test Report (`#17`).<br>• Chuẩn hoá `requirements.txt`, `package.json`, `.env.example` và viết hướng dẫn cài đặt – khởi chạy sạch tại `nhom07-66httt1/README.md`.<br>• Hỗ trợ rà soát mã nguồn sạch trước ngày thực nghiệm (`#19`) và bàn giao (`#22`). | Test Report từ QA (`#17`) & biên bản tích hợp (`#15`). | • Mã nguồn ổn định + `nhom07-66httt1/README.md`, `.env.example`. | • **0 lỗi Blocker/Critical**, đạt **100%** Test Cases luồng chính.<br>• Thành viên khác hoặc Giảng viên clone nhánh về chạy thành công từ `README.md` trên `localhost`, không có tệp rác Git. |

---

## 3. Kế Hoạch Triển Khai Gối Đầu Theo Tuần (Resource Smoothing) & Kiểm Soát Rủi Ro SPOF

### 3.1. Phân bổ giờ công thực tế của Dev (Khớp 100% Task 03)
Để tránh quá tải cục bộ ở Tuần 3 (`20.00h` theo mốc thô ban đầu), toàn bộ **36.00 giờ** của Dev được rải đều theo phương án *Resource Smoothing* tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.2) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 6):

| Tuần | Quỹ khả dụng/tuần | Giờ công phân bổ | Chi tiết công việc triển khai theo tuần | Mức tải tuần |
| :-: | :-: | :-: | :--- | :-: |
| **Tuần 1** | 9.00h | **5.00h** | Hoàn thiện `#3` (`02_tuyen_bo_pham_vi.md`, đã đóng `Done`). | `55.56%` |
| **Tuần 2** | 9.00h | **9.00h** | Chuẩn hoá ảnh seed `#12` (`2.00h`) + dựng khung FastAPI `#13` (`2.00h`) + dựng khung Next.js & UI tủ đồ `#14` (`5.00h`). | `100.00%` |
| **Tuần 3** | 9.00h | **9.00h** | Hoàn tất API Backend `#13` (`4.00h`) + hoàn tất màn hình gợi ý `#14` (`5.00h`) để kịp mốc tích hợp `#15`. | `100.00%` |
| **Tuần 4** | 9.00h | **9.00h** | Tối ưu responsive `#14` (`2.00h`) + hoàn thiện cá nhân hoá & lịch sử `#16` (`6.00h`) + khởi đầu sửa lỗi `#18` (`1.00h`). | `100.00%` |
| **Tuần 5** | 9.00h | **4.00h** | Hoàn tất bug fixing cuối, kiểm tra chạy sạch `README.md` & `.env.example` ở `#18` (`4.00h`) phục vụ nghiệm thu `#22`. | `44.44%` |
| **Tổng** | **45.00h** | **36.00h** | **100% tuần `<= 9.00h`, tổng `Utilization = 80.00%` (Optimal).** | **Optimal** |

### 3.2. Kiểm soát gói rủi ro PERT cao & Điểm nghẽn đơn điểm (SPOF)
1. **Kiểm soát 02 gói bất định cao (`#13` `\sigma = 1.33h`, `#14` `\sigma = 1.00h`):** Khởi tạo khung Backend/Frontend ngay trong Tuần 2 ngay khi Tech Lead chốt hợp đồng API (`#9`), chia component rõ ràng để phát hiện sớm lỗi tích hợp trước mốc `#15`.
2. **Dự phòng `SPOF-01` (Frontend Next.js):** Giao diện sử dụng component Tailwind CSS chuẩn và đẩy commit thường xuyên lên nhánh `nhom07-66httt1` để Tech Lead (`XuanMinh833`, `K6 = 3`) có thể tiếp quản ngay khi Dev bận đột xuất.
3. **Phối hợp `SPOF-02` (Engine gợi ý) & Kiểm thử (`#15`, `#17`):** Tham gia *Pair Work* cùng Tech Lead ở `#13` và `#16` để nắm vững công thức scoring, đồng thời phản hồi/vá lỗi nhanh theo mức độ ưu tiên từ Test Report của QA (`ahnhtu22`).

---

## 4. Cam Kết Quy Trình Git, GitHub Projects & Kỷ Luật Mã Nguồn

1. **Cập nhật trạng thái trên GitHub Project #8:** Chuyển Issue (`#12`, `#13`, `#14`, `#16`, `#18`) từ **Todo** → **In Progress** ngay khi bắt đầu code và chuyển sang **Done** khi hoàn tất đầy đủ tiêu chí nghiệm thu và kiểm tra tích hợp với QA/PM.
2. **Quy ước Commit trên nhánh `nhom07-66httt1`:**
   - Sử dụng thông điệp chuẩn `feat(nhom07-66httt1): ... Refs #<Issue>` / `fix(nhom07-66httt1): ... Refs #<Issue>` khi đang thực hiện và `Closes #<Issue>` ở commit hoàn tất.
   - Luôn `git pull origin nhom07-66httt1` trước khi làm việc; tuyệt đối không commit vào `main` và không sửa tệp ngoài thư mục `nhom07-66httt1/`.
3. **Kỷ luật mã nguồn sạch (`.gitignore`):** Tuyệt đối không đưa `node_modules/`, `venv/`, `.venv/`, `__pycache__/`, `.env`, tệp nén (`*.zip`, `*.rar`) hay tệp tạm lên kho lưu trữ.
