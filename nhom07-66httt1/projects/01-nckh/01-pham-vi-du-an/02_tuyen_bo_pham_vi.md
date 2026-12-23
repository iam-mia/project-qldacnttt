# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án từ đề tài NCKH  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng  
> **Người phụ trách tệp:** Vũ Huy Hoàng (Thành viên / Dev – STT 4) · **Phiên bản:** 1.0 · **Ngày:** 05/12/2026  
> **Đường cơ sở (Baseline):** 10 tuần, có xây dựng Prototype Mobile App (React Native + Expo, Python FastAPI, PostgreSQL 15) — đồng bộ theo **CR-03** tại `05_kiem_soat_thay_doi_pham_vi.md`.

---

## 1. Mục Đích Và Cơ Sở Đồng Bộ Tài Liệu

Tài liệu **Tuyên bố phạm vi dự án (Project Scope Statement)** xác định chính thức đường cơ sở phạm vi (*Scope Baseline*) cho đề tài nghiên cứu khoa học **"Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng"** (tên dự án dự kiến: **SmartOutfit**).

Tài liệu làm rõ những gì dự án **phải bàn giao**, **tiêu chí nghiệm thu cụ thể**, ranh giới giữa **Trong phạm vi (In-Scope)** và **Ngoài phạm vi (Out-of-Scope)**, cùng các **Giả định (Assumptions)** và **Ràng buộc (Constraints)** nhằm:
- Đồng bộ trực tiếp với các mục tiêu SMART (`MT1`–`MT6`) và 05 nhóm sản phẩm cốt lõi (`SP1`–`SP5`) tại tệp `01_tong_quan_va_muc_tieu.md` cũng như đường cơ sở **10 tuần** (**CR-03**) tại `05_kiem_soat_thay_doi_pham_vi.md`.
- Làm căn cứ trực tiếp cho việc phân rã công việc trong `03_wbs_phan_ra_cong_viec.md`, phân công trách nhiệm trong `04_raci_va_kiem_soat_pham_vi.md` và kiểm soát trượt phạm vi (*Scope Creep*) trong `05_kiem_soat_thay_doi_pham_vi.md`.

### Bảng tóm tắt thông tin phạm vi cốt lõi

| Hạng mục | Nội dung đồng bộ |
| :--- | :--- |
| **Tên đề tài NCKH** | Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng |
| **Tên dự án (dự kiến)** | SmartOutfit |
| **Giảng viên hướng dẫn** | ThS. Đỗ Oanh Cường |
| **Thời gian thực hiện** | **10 tuần** (Baseline CR-03, đồng bộ với `01_tong_quan_va_muc_tieu.md` và `05_kiem_soat_thay_doi_pham_vi.md`) |
| **Nhân lực thực hiện** | **05 thành viên** (PM: Phùng Minh Anh, BA: Vũ Tuấn Khanh, Tech Lead: Đặng Xuân Minh, Dev: Vũ Huy Hoàng, QA: Trần Thị Anh Thư) |
| **Kiến trúc Prototype Mobile App** | Frontend: **React Native + Expo** · Backend: **Python FastAPI** · CSDL: **SQLite / PostgreSQL** |

---

## 2. Danh Mục Sản Phẩm Bàn Giao (Deliverables)

Toàn bộ kết quả đầu ra của dự án trong khung **10 tuần** được tổ chức thành **05 nhóm sản phẩm bàn giao chính (`SP1`–`SP5`)**, đồng bộ 1-1 với danh mục sản phẩm cốt lõi tại `01_tong_quan_va_muc_tieu.md` và cấu trúc thư mục tại `nhom07-66httt1/danhsachnhom.md`:

| Mã SP | Tên sản phẩm bàn giao | Mô tả chi tiết & Đầu ra cụ thể | Vị trí lưu trữ dự kiến | Phụ trách chính | Mốc bàn giao |
| :-: | :--- | :--- | :--- | :--- | :-: |
| **SP1** | **Prototype Mobile App ứng dụng gợi ý trang phục cá nhân** | Ứng dụng web hoàn chỉnh các luồng cốt lõi:<br>• **Mobile App (React Native + Expo – chọn Expo để tận dụng kỹ năng JS/React của Dev và test nhanh trên Android/iOS qua Expo Go):** Quản lý tài khoản/hồ sơ sở thích, quản lý tủ đồ số (CRUD món đồ kèm ảnh & thuộc tính), màn hình chọn bối cảnh (thời tiết, dịp mặc) & xem danh sách gợi ý bộ phối, đánh giá Thích/Không thích, xem lịch sử trang phục đã mặc.<br>• **Backend (Python FastAPI):** Bộ RESTful API xử lý nghiệp vụ tủ đồ, người dùng, lịch sử mặc và cung cấp endpoint gợi ý phối đồ.<br>• Tài liệu hướng dẫn cài đặt & khởi chạy cục bộ (`README.md`, `.env.example`). | `nhom07-66httt1/src/frontend/`<br>`nhom07-66httt1/src/backend/` | Vũ Huy Hoàng (Dev) & Đặng Xuân Minh (Tech Lead) | Tuần 3 (Bản lõi)<br>Tuần 4 (Hoàn thiện) |
| **SP2** | **Bộ luật và mô hình gợi ý trang phục (Rule-based + Cá nhân hoá)** | • Tài liệu đặc tả tập luật phối đồ: quy tắc ghép bộ hợp lệ (áo–quần/váy–giày–áo khoác), quy tắc hài hoà màu sắc, lọc theo điều kiện thời tiết/nhiệt độ và mức độ trang trọng theo dịp sử dụng.<br>• Cơ chế chấm điểm & xếp hạng (*scoring/ranking*) tích hợp phản hồi Thích/Không thích của người dùng và giảm ưu tiên các món vừa mặc gần đây nhằm tăng độ đa dạng tủ đồ.<br>• Mã nguồn module gợi ý tích hợp trực tiếp vào Backend FastAPI. | `nhom07-66httt1/src/backend/`<br>`nhom07-66httt1/docs/` | Đặng Xuân Minh (Tech Lead) & Vũ Huy Hoàng (Dev) | Tuần 2 (Đặc tả)<br>Tuần 3–4 (Cài đặt & tinh chỉnh) |
| **SP3** | **Cơ sở dữ liệu tủ đồ mẫu & Lược đồ dữ liệu** | • Thiết kế lược đồ cơ sở dữ liệu quan hệ (ERD & mô tả bảng: Người dùng/Sở thích, Món đồ tủ đồ, Bộ phối, Phản hồi, Lịch sử mặc) tương thích **SQLite** (mặc định demo nhanh) và **PostgreSQL 15**.<br>• Tập lệnh khởi tạo schema và bộ dữ liệu mẫu (*seed data*) gồm ảnh/thuộc tính đa dạng để kiểm thử và trình diễn trực tiếp. | `nhom07-66httt1/src/database/` | Đặng Xuân Minh (Tech Lead) & Vũ Huy Hoàng (Dev) | Tuần 2 (Thiết kế & seed v1)<br>Tuần 3 (Hoàn thiện) |
| **SP4** | **Báo cáo khảo sát và thử nghiệm đánh giá người dùng** | • Bảng câu hỏi khảo sát thực trạng thời gian lựa chọn trang phục ban đầu.<br>• Kế hoạch và biên bản kiểm thử chức năng Prototype Mobile App (Test Cases & Test Report của QA).<br>• Kết quả thực nghiệm trên nhóm người dùng thử (đo so sánh thời gian chọn trang phục trước–sau khi dùng hệ thống, tỷ lệ hài lòng/phù hợp của gợi ý và tỷ lệ khai thác món đồ trong tủ). | `nhom07-66httt1/docs/03_giam_sat_rui_ro/`<br>`nhom07-66httt1/docs/` | Trần Thị Anh Thư (QA) & Vũ Tuấn Khanh (BA) | Tuần 4 (Thực nghiệm)<br>Tuần 5 (Tổng hợp) |
| **SP5** | **Hồ sơ quản lý dự án và Báo cáo tổng kết NCKH** | • Hồ sơ thông tin nhóm (`danhsachnhom.md`).<br>• Bộ tài liệu Task 01 – Phạm vi dự án (`01` đến `05` tại `projects/01-nckh/01-pham-vi-du-an/`).<br>• Hồ sơ kế hoạch & giám sát: WBS, biểu đồ Gantt/kế hoạch tiến độ 10 tuần, ma trận RACI, sổ đăng ký rủi ro, biên bản họp/báo cáo tiến độ tuần.<br>• Báo cáo tổng kết đồ án/NCKH (`baocao_doan.pdf`) và bộ Slide thuyết trình bảo vệ. | `nhom07-66httt1/danhsachnhom.md`<br>`nhom07-66httt1/projects/01-nckh/`<br>`nhom07-66httt1/docs/` | Phùng Minh Anh (PM) chủ trì & Cả 5 thành viên | Tuần 1–5 (Liên tục)<br>Tuần 5 (Nghiệm thu) |

---

## 3. Tiêu Chí Nghiệm Thu Từng Sản Phẩm (Acceptance Criteria)

Mỗi sản phẩm bàn giao chỉ được xem là **hoàn thành và đạt nghiệm thu** khi thoả mãn đầy đủ các tiêu chí định lượng, kiểm chứng được dưới đây (đồng bộ với các mục tiêu SMART `MT1`–`MT6` trong khung thời gian 10 tuần tại `01_tong_quan_va_muc_tieu.md`):

### 3.1. Tiêu chí nghiệm thu SP1 – Prototype Mobile App ứng dụng gợi ý trang phục
- **Đầy đủ chức năng cốt lõi:** Vận hành trơn tru 05 luồng chính: (1) Tạo/chọn hồ sơ & thiết lập sở thích cá nhân; (2) Thêm/xem/sửa/xoá món đồ kèm ảnh và tối thiểu 05 thuộc tính (`loại đồ`, `màu sắc`, `chất liệu`, `mùa/nhiệt độ`, `mức độ trang trọng`); (3) Chọn bối cảnh thời tiết & dịp sử dụng để nhận gợi ý; (4) Đánh dấu phản hồi Thích/Không thích và xác nhận chọn mặc; (5) Xem lịch sử trang phục đã mặc.
- **Khả năng số hoá tủ đồ (đồng bộ `MT1`):** Cho phép một người dùng lưu trữ và quản lý `>= 20 món đồ`; thao tác nhập mới 01 món đồ qua biểu mẫu web mất `<= 1 phút`.
- **Hiệu năng & Đầu ra gợi ý (đồng bộ `MT2`):** Mỗi yêu cầu gợi ý từ Frontend tới API FastAPI có thời gian phản hồi trung bình `<= 3 giây` trên môi trường chạy cục bộ và trả về `>= 3 bộ phối` hợp lệ (khi tủ đồ đủ thành phần cơ bản).
- **Chất lượng phần mềm & Giao diện:** Giao diện xây dựng bằng React Native + Expo hiển thị rõ ràng, responsive trên màn hình máy tính và điện thoại; không tồn tại lỗi nghiêm trọng (**0 lỗi Blocker/Critical**), tỷ lệ đạt kiểm thử luồng chính đạt **100%** theo bộ Test Cases của QA.
- **Tính sẵn sàng triển khai cục bộ:** Có hướng dẫn cài đặt rõ ràng, thành viên khác trong nhóm hoặc Giảng viên có thể chạy lại hệ thống từ mã nguồn trong `nhom07-66httt1/src/` mà không phát sinh lỗi thiếu cấu hình; không commit tệp rác (`node_modules/`, `venv/`, `.env`).

### 3.2. Tiêu chí nghiệm thu SP2 – Bộ luật và mô hình gợi ý trang phục
- **Minh bạch về mặt khoa học:** Tài liệu mô tả rõ ràng cấu trúc đầu vào, bộ luật cứng (*hard rules* – không vi phạm thời tiết/dịp mặc/loại trang phục), luật mềm (*soft rules* – phối màu, sở thích cá nhân) và công thức chấm điểm xếp hạng (*scoring*).
- **Độ hợp lệ của bộ phối:** Đạt tỷ lệ `>= 90%` bộ phối hợp lệ (đủ thành phần trang phục, phù hợp thời tiết và dịp mặc được chọn) khi chạy qua bộ tối thiểu **15 kịch bản kiểm thử chuẩn** do BA và QA thiết kế.
- **Tính cá nhân hoá & Chống lặp đồ:** Kiểm chứng được hành vi thay đổi thứ hạng gợi ý sau khi người dùng đánh dấu Thích/Không thích và cơ chế giảm điểm ưu tiên đối với các món đồ đã ghi nhận trong lịch sử mặc gần nhất.

### 3.3. Tiêu chí nghiệm thu SP3 – Cơ sở dữ liệu tủ đồ mẫu & Lược đồ dữ liệu
- **Tính toàn vẹn thiết kế:** Có sơ đồ ERD và tài liệu mô tả các bảng, khoá chính, khoá ngoại, kiểu dữ liệu nhất quán với API Backend FastAPI.
- **Khả năng khởi tạo tự động:** Script tạo bảng và nạp dữ liệu mẫu (*migration/seed*) thực thi thành công 100% không lỗi trên **PostgreSQL 15** (Supabase).
- **Quy mô dữ liệu mẫu:** Chứa tối thiểu `>= 50 món đồ` phân bổ đa dạng theo loại (áo, quần/váy, áo khoác, giày/phụ kiện), màu sắc, mùa và mức độ trang trọng; có ít nhất `>= 02 hồ sơ người dùng mẫu` (mỗi hồ sơ `>= 20 món đồ`) cùng bộ kịch bản thời tiết–dịp mặc phục vụ demo trực tiếp.

### 3.4. Tiêu chí nghiệm thu SP4 – Báo cáo khảo sát và thử nghiệm đánh giá người dùng
- **Cỡ mẫu thực nghiệm:** Thu thập dữ liệu khảo sát trước sử dụng và kết quả thử nghiệm thực tế trên Prototype Mobile App với tối thiểu `>= 10 người dùng thử` (sinh viên/người đi làm) trong Tuần 4.
- **Đo lường đầy đủ chỉ số nghiên cứu (đồng bộ `MT3`, `MT4`, `MT5`):**
  - **Tối ưu hoá thời gian lựa chọn (`MT3`):** Thời gian chọn trang phục trung bình giảm `>= 30%` so với thời gian chọn truyền thống được khảo sát trước khi dùng hệ thống.
  - **Mức độ phù hợp của gợi ý (`MT4`):** Tỷ lệ bộ phối được người dùng thử đánh giá "phù hợp / thích" đạt `>= 70%` tổng số lượt đánh giá.
  - **Mức độ tận dụng tủ đồ (`MT5`):** Tỷ lệ món đồ trong tủ được hệ thống gợi ý ít nhất 01 lần trong đợt thực nghiệm đạt `>= 60%` tổng số món đồ của người dùng thử.
- **Tính đầy đủ của báo cáo:** Có bảng tổng hợp số liệu định lượng, biểu đồ minh hoạ trực quan, nhật ký kiểm thử QA và phần phân tích hạn chế – hướng phát triển.

### 3.5. Tiêu chí nghiệm thu SP5 – Hồ sơ quản lý dự án và Báo cáo tổng kết NCKH
- **Đầy đủ thành phần hồ sơ (đồng bộ `MT6`):** Có mặt 100% tài liệu theo kế hoạch học phần gồm `danhsachnhom.md`, trọn bộ 05 tài liệu Task 01 (`01`–`05`), WBS, biểu đồ Gantt/kế hoạch 10 tuần, ma trận RACI, sổ rủi ro, báo cáo tiến độ, báo cáo tổng kết `baocao_doan.pdf` và slide thuyết trình.
- **Tính nhất quán nội dung:** Không mâu thuẫn thông tin giữa các tài liệu về tên đề tài, khung 10 tuần, công nghệ sử dụng, mã sản phẩm bàn giao và tỷ lệ phân công 05 thành viên.
- **Tuân thủ quy chuẩn nộp bài (`README.md`):** 100% tệp tin nằm trong thư mục `nhom07-66httt1/` trên nhánh riêng `nhom07-66httt1`, lịch sử commit rõ ràng theo đúng cú pháp, được PM kiểm duyệt nội bộ và Giảng viên hướng dẫn (ThS. Đỗ Oanh Cường) xác nhận nghiệm thu đúng hạn Tuần 5.

---

## 4. Phân Định Phạm Vi: Trong Phạm Vi (In-Scope) Và Ngoài Phạm Vi (Out-of-Scope)

Để ngăn ngừa tình trạng **trượt phạm vi (*Scope Creep*)** trong khung thời gian 10 tuần, ranh giới thực hiện của dự án được phân định dứt khoát như sau:

### 4.1. Trong phạm vi dự án (In-Scope)

| Nhóm hạng mục | Nội dung thuộc phạm vi thực hiện (In-Scope) |
| :--- | :--- |
| **1. Quản lý tài khoản & Sở thích cá nhân** | • Đăng ký/đăng nhập cơ bản (hoặc chuyển đổi hồ sơ người dùng mẫu khi demo).<br>• Thiết lập hồ sơ sở thích: phong cách ưa thích (tối giản, năng động, thanh lịch...), bảng màu ưa thích/hạn chế. |
| **2. Số hoá & Quản lý tủ đồ cá nhân** | • Thêm, xem, lọc, tìm kiếm, chỉnh sửa và xoá món đồ trong tủ đồ cá nhân.<br>• Tải lên hình ảnh món đồ từ thiết bị (lưu cục bộ) và nhập thủ công thuộc tính chuẩn hoá (loại trang phục, màu sắc, chất liệu, mùa/khoảng nhiệt độ, mức độ trang trọng). |
| **3. Thuật toán & Luồng gợi ý trang phục** | • Xây dựng bộ luật phối đồ (*Rule-based*) kết hợp chấm điểm cá nhân hoá từ phản hồi Thích/Không thích.<br>• Lựa chọn bối cảnh gợi ý: **dịp sử dụng** (đi học, đi làm, đi chơi, sự kiện trang trọng...) và **điều kiện thời tiết** (chọn/giả lập bối cảnh thời tiết ổn định phục vụ demo; thiết kế cấu trúc mở rộng sẵn sàng gắn API thời tiết miễn phí như OpenWeatherMap khi cần).<br>• Trả về danh sách `>= 3` bộ phối kèm giải thích ngắn lý do phù hợp (theo thời tiết, dịp mặc, màu sắc). |
| **4. Phản hồi & Lịch sử mặc** | • Cho phép người dùng đánh dấu *Thích / Không thích* cho từng bộ gợi ý và xác nhận *"Chọn mặc hôm nay"*.<br>• Lưu lịch sử trang phục đã mặc theo ngày để hệ thống giảm lặp lại món vừa mặc gần đây. |
| **5. Prototype Mobile App & CSDL** | • Phát triển giao diện Web responsive bằng **React Native + Expo**.<br>• Phát triển API & module gợi ý bằng **Python FastAPI**.<br>• Lưu trữ dữ liệu bằng **PostgreSQL 15** (Supabase Free Tier 500 MB; không dùng SQLite); hình ảnh lưu trên **Supabase Storage / Cloudinary** qua `image_url`.<br>• Khởi chạy và trình diễn ổn định trên môi trường cục bộ (*localhost*). |
| **6. Nghiên cứu, Kiểm thử & QLDA** | • Khảo sát sơ bộ thời gian chọn trang phục và thực nghiệm đánh giá trên `>= 10` người dùng thử.<br>• Kiểm thử chức năng, hiệu năng cơ bản và tổng hợp báo cáo số liệu NCKH.<br>• Hoàn thiện toàn bộ hồ sơ QLDA (Phạm vi, WBS, RACI, Kiểm soát thay đổi, Gantt, Rủi ro, Báo cáo tổng kết & Slide) đúng chuẩn Git/GitHub của học phần. |

### 4.2. Ngoài phạm vi dự án (Out-of-Scope)

| STT | Hạng mục loại trừ (Out-of-Scope) | Lý do loại trừ trong phạm vi 10 tuần |
| :-: | :--- | :--- |
| 1 | **Ứng dụng di động gốc (Native Mobile App trên iOS / Android)** | Tập trung nguồn lực Dev cho 01 nền tảng **Prototype Mobile App responsive** (Next.js + Tailwind CSS) để tối ưu thời gian và dễ trình diễn trên cả PC lẫn trình duyệt di động. |
| 2 | **Tách nền ảnh tự động phức tạp (Image Segmentation / Mask-RCNN) & sinh ảnh thử đồ** | Chỉ huấn luyện mô hình phân loại thuộc tính trang phục (`MobileNetV3` trên Colab GPU) kết hợp form xác nhận nhanh, không làm tách nền phức tạp vượt khung 10 tuần. |
| 3 | **Thử đồ ảo 3D / AR Virtual Try-On (ghép trang phục lên ảnh cơ thể người dùng)** | Độ phức tạp kỹ thuật đồ hoạ/AI rất cao, không phải trọng tâm nghiên cứu tối ưu hoá thời gian quyết định chọn trang phục. |
| 4 | **Huấn luyện mô hình lớn từ đầu (Training from scratch trên hàng triệu ảnh / LLM tự host)** | Chỉ áp dụng **Transfer Learning (`MobileNetV3` / `LightGBM`)** trên Google Colab/Kaggle GPU miễn phí từ tập dữ liệu công khai Kaggle (`3.000–5.000` ảnh lọc) + Rule-based. |
| 5 | **Tính năng Thương mại điện tử (mua sắm, giỏ hàng, thanh toán, tiếp thị liên kết với sàn TMĐT)** | Lệch trọng tâm đề tài (tập trung tận dụng tủ đồ sẵn có của cá nhân, không phải hệ thống bán hàng). |
| 6 | **Mạng xã hội thời trang (bảng tin cộng đồng, theo dõi, bình luận, chia sẻ công khai)** | Phát sinh yêu cầu kiểm duyệt nội dung, phân quyền phức tạp và làm loãng mục tiêu rút ngắn thời gian chọn đồ cá nhân. |
| 7 | **Tích hợp tự động với lịch ngoài (Google Calendar/Outlook) và định vị GPS tự động kèm API thời tiết trả phí** | Phụ thuộc xác thực OAuth bên thứ ba và chi phí/giới hạn API; dữ liệu bối cảnh chọn tay/giả lập giúp chủ động kịch bản thực nghiệm. |
| 8 | **Triển khai Production quy mô lớn (Cloud HA, mua tên miền/server trả phí, CI/CD phức tạp, kiểm thử xâm nhập bảo mật chuyên sâu)** | Dự án ở mức **Prototype phục vụ NCKH và học phần QLDA** với ngân sách 0 đồng; demo trực tiếp trên môi trường cục bộ đã đáp ứng yêu cầu nghiệm thu. |

> **Nguyên tắc kiểm soát phạm vi:** Mọi yêu cầu chuyển bất kỳ hạng mục nào từ **Out-of-Scope** sang **In-Scope** (hoặc cắt giảm hạng mục **In-Scope**) đều bắt buộc phải lập **Phiếu yêu cầu thay đổi (CR)**, đánh giá tác động và phê duyệt theo đúng quy trình 05 bước tại tệp `05_kiem_soat_thay_doi_pham_vi.md`.

---

## 5. Các Giả Định Dự Án (Assumptions)

Kế hoạch phạm vi và tiến độ 10 tuần được xây dựng dựa trên các giả định sau (nếu giả định không đúng trong thực tế, cần chuyển thành rủi ro trong Sổ đăng ký rủi ro):

| Mã | Nhóm giả định | Mô tả chi tiết giả định |
| :-: | :--- | :--- |
| **A1** | **Dữ liệu đầu vào & Người dùng thử** | Người dùng thử nghiệm có nhu cầu thực tế trong việc chọn trang phục hằng ngày, sẵn sàng dành thời gian nhập tối thiểu 15–20 món đồ (hoặc dùng tủ đồ mẫu phù hợp) và ghi nhận trung thực thời gian lựa chọn trước–sau khi sử dụng hệ thống. |
| **A2** | **Khả năng huy động mẫu thực nghiệm** | Nhóm có thể huy động tối thiểu **10 người dùng thử** (sinh viên cùng lớp/khoa, bạn bè, người đi làm trẻ) tham gia đánh giá Prototype Mobile App trong Tuần 4 mà không phát sinh chi phí. |
| **A3** | **Hiệu lực của mô hình Rule-based** | Tập luật phối đồ được thiết kế dựa trên quy tắc thời trang phổ thông (loại đồ, phối màu, thời tiết, dịp sử dụng) kết hợp chấm điểm phản hồi là đủ để tạo ra các gợi ý có ý nghĩa và kiểm chứng giả thuyết nghiên cứu mà chưa cần Deep Learning. |
| **A4** | **Hạ tầng phát triển & Công cụ miễn phí** | Cả 05 thành viên đều có máy tính cá nhân cài đặt ổn định Git, Node.js (>= 18.x), Python (>= 3.10), trình duyệt web hiện đại và có kết nối Internet để đồng bộ tài liệu/mã nguồn trên GitHub; các thư viện mã nguồn mở (Next.js, Tailwind CSS, FastAPI, PostgreSQL 15) hoạt động ổn định, không thay đổi phá vỡ tương thích trong 10 tuần. |
| **A5** | **Năng lực đóng góp của nhóm** | Cả 05 thành viên duy trì tham gia đều đặn trong suốt 10 tuần theo đúng vai trò đã phân công (PM, BA, Tech Lead, Dev, QA) và không có biến cố gián đoạn kéo dài quá 03 ngày làm việc liên tiếp. |
| **A6** | **Phản hồi từ Giảng viên hướng dẫn** | Giảng viên hướng dẫn (ThS. Đỗ Oanh Cường) sẵn sàng góp ý, xác nhận hướng nghiên cứu và phê duyệt kịp thời đối với các quyết định phạm vi quan trọng (nếu có CR Mức 3). |

---

## 6. Các Ràng Buộc Dự Án (Constraints)

Dự án chịu sự chi phối bắt buộc của các giới hạn về **thời gian**, **nhân lực**, **công nghệ**, **ngân sách** và **quy chuẩn học phần**:

### 6.1. Ràng buộc về Thời gian (`C1` – Cố định 10 tuần)
- Tổng thời gian thực hiện toàn bộ dự án là **10 tuần liên tục** theo đường cơ sở **CR-03** (`05_kiem_soat_thay_doi_pham_vi.md`), không được tự ý kéo dài mốc nộp bài nếu không có phê duyệt Mức 3 từ Giảng viên hướng dẫn.
- Mọi tính năng của Prototype Mobile App phải được thiết kế theo tư duy **tinh gọn (MVP/Prototype)** để hoàn tất mã nguồn vào cuối Tuần 3 – đầu Tuần 4, dành đủ thời gian cho kiểm thử, thực nghiệm người dùng và tổng hợp báo cáo NCKH.

| Mốc thời gian | Trọng tâm công việc | Sản phẩm chính đạt mốc |
| :-: | :--- | :--- |
| **Tuần 1** | Khởi tạo dự án, xác định phạm vi (Task 01), khảo sát thực trạng ban đầu & chốt yêu cầu nghiệp vụ. | `danhsachnhom.md`, Bộ tài liệu phạm vi (`01`–`05`) |
| **Tuần 2–3** | Lập kế hoạch tiến độ (Gantt), sổ rủi ro; thiết kế kiến trúc hệ thống, ERD CSDL, đặc tả API & bộ luật phối đồ. | `SP2` (Đặc tả luật), `SP3` (Schema & dữ liệu mẫu v1), Hồ sơ kế hoạch |
| **Tuần 4–6** | Lập trình Prototype Mobile App lõi (Backend FastAPI + Module gợi ý + Frontend React/Next.js & Tailwind CSS). | `SP1` (Bản lõi), `SP2` (Mã nguồn gợi ý), `SP3` (Hoàn thiện) |
| **Tuần 7–8** | Hoàn thiện cá nhân hoá/lịch sử mặc, kiểm thử QA toàn diện và triển khai thực nghiệm với `>= 10` người dùng. | `SP1` (Hoàn thiện), `SP4` (Dữ liệu thực nghiệm & Test Report) |
| **Tuần 9–10** | Phân tích số liệu thực nghiệm, hoàn thiện báo cáo tổng kết NCKH, slide thuyết trình, rà soát Git/GitHub & nghiệm thu. | `SP4` (Báo cáo hoàn chỉnh), `SP5` (Hồ sơ QLDA & `baocao_doan.pdf`) |

### 6.2. Ràng buộc về Nhân lực (`C2` – Cố định 05 thành viên)
- Đội ngũ cố định gồm **05 sinh viên** của nhóm `nhom07-66httt1`, không bổ sung nhân sự bên ngoài:
  1. **Phùng Minh Anh** – Nhóm trưởng (PM): Điều phối chung, quản lý tiến độ, kiểm soát thay đổi phạm vi và tổng hợp hồ sơ.
  2. **Vũ Tuấn Khanh** – Thành viên (BA): Phân tích bài toán, đặc tả yêu cầu nghiệp vụ, thiết kế khảo sát & tổng hợp kết quả nghiên cứu.
  3. **Đặng Xuân Minh** – Thành viên (Tech Lead): Thiết kế kiến trúc, cơ sở dữ liệu, thuật toán gợi ý, lập WBS và hỗ trợ kỹ thuật Backend.
  4. **Vũ Huy Hoàng** – Thành viên (Dev): Tuyên bố phạm vi, phát triển chính Prototype Mobile App (Frontend React Native + Expo tích hợp Backend FastAPI).
  5. **Trần Thị Anh Thư** – Thành viên (QA): Xây dựng ma trận RACI, lập kịch bản kiểm thử, thực thi kiểm thử phần mềm và theo dõi chất lượng thực nghiệm.
- **Giới hạn quỹ thời gian làm việc:** Các thành viên đều là sinh viên thực hiện song song với các môn học khác (bán thời gian, ước tính khoảng **8–12 giờ/người/tuần**), do đó phải phân công song song rõ ràng và tránh chồng chéo công việc.
- **Nút thắt nhân lực lập trình:** Chỉ có 01 Dev chuyên trách kết hợp hỗ trợ từ Tech Lead, bắt buộc phải ưu tiên các công cụ phát triển nhanh (Tailwind CSS, FastAPI tự sinh tài liệu Swagger UI, SQLite) để đảm bảo tiến độ 10 tuần.

### 6.3. Ràng buộc về Công nghệ (`C3` – Kiến trúc & Tech Stack quy định)
- **Frontend:** Sử dụng **React / Next.js** kết hợp **Tailwind CSS**, chạy trên môi trường **Node.js >= 18.x**.
- **Backend & Module gợi ý:** Sử dụng **Python >= 3.10** với framework **FastAPI** (cung cấp RESTful API JSON chuẩn hoá).
- **Cơ sở dữ liệu:** Sử dụng **SQLite** (ưu tiên mặc định cho môi trường phát triển & trình diễn cục bộ không cần cài đặt dịch vụ phức tạp) hoặc **PostgreSQL 15** (tương thích qua tầng ORM chuẩn).
- **Môi trường vận hành & Quản lý mã nguồn:** Tương thích trên Windows 10/11, Linux hoặc macOS; toàn bộ tài liệu và mã nguồn quản lý bằng **Git/GitHub**, viết tài liệu chuẩn **Markdown**.
- **Giới hạn hạ tầng:** Không sử dụng dịch vụ đám mây trả phí, API thương mại trả phí hay mô hình AI yêu cầu GPU chuyên dụng.

### 6.4. Ràng buộc về Chi phí và Quy chuẩn học phần (`C4`, `C5`)
- **Ràng buộc ngân sách (`C4`):** Ngân sách tiền mặt bằng **0 VNĐ**; chỉ sử dụng phần mềm, thư viện mã nguồn mở và gói dịch vụ miễn phí.
- **Ràng buộc quy chuẩn nộp bài & Bảo mật (`C5`):**
  - Tuân thủ nghiêm ngặt hướng dẫn tại `README.md`: chỉ làm việc trên nhánh riêng `nhom07-66httt1`, toàn bộ tệp đặt trong thư mục `nhom07-66httt1/`, không chỉnh sửa tệp gốc hoặc dữ liệu nhóm khác, không đẩy tệp rác/bí mật (`node_modules/`, `venv/`, `.env`, tệp nén lớn).
  - Bảo vệ quyền riêng tư người dùng thử: dữ liệu khảo sát và ảnh trang phục chỉ phục vụ mục đích nghiên cứu nội bộ của đồ án, ẩn danh hoàn toàn thông tin cá nhân trong báo cáo công bố.

---

## 7. Liên Kết Với Các Tệp Khác Trong Task 01

Tài liệu này được đồng bộ với các tệp trong thư mục `nhom07-66httt1/projects/01-nckh/01-pham-vi-du-an/` theo phân công mới nhất tại `nhom07-66httt1/danhsachnhom.md`:

| Tệp tài liệu | Nội dung chính | Người phụ trách | Trạng thái đồng bộ |
| :--- | :--- | :--- | :--- |
| `01_tong_quan_va_muc_tieu.md` | Tổng quan đề tài, bài toán thực tiễn, mục tiêu SMART (`MT1`–`MT6`), sản phẩm cốt lõi (`SP1`–`SP5`) | Vũ Tuấn Khanh (BA) | Đã đồng bộ (10 tuần & Prototype Mobile App) |
| **`02_tuyen_bo_pham_vi.md`** | **Tuyên bố phạm vi, Deliverables, Acceptance Criteria, In/Out-of-Scope, Giả định & Ràng buộc *(tệp này)*** | **Vũ Huy Hoàng (Dev)** | **Hoàn thiện v1.0** |
| `03_wbs_phan_ra_cong_viec.md` | Cấu trúc phân rã công việc (WBS 3 cấp) và Từ điển WBS từ các Deliverables tại tệp này | Đặng Xuân Minh (Tech Lead) | Tham chiếu đầu ra từ mục 2 & mục 6 |
| `04_raci_va_kiem_soat_pham_vi.md` | Ma trận phân công trách nhiệm (RACI) cho 05 thành viên và kiểm soát phạm vi | Trần Thị Anh Thư (QA) | Tham chiếu vai trò & tiêu chí nghiệm thu |
| `05_kiem_soat_thay_doi_pham_vi.md` | Quy trình kiểm soát thay đổi phạm vi (CR), phân cấp phê duyệt và Change Log (`CR-03`) | Phùng Minh Anh (PM) | Đã đồng bộ đường cơ sở 10 tuần & Prototype Mobile App |
