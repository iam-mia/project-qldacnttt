# 03. Phân Rã Công Việc (WBS) Và Từ Điển WBS

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án từ đề tài NCKH  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng  
> **Người phụ trách tệp:** Đặng Xuân Minh (Thành viên / Tech Lead – STT 3) · **Phiên bản:** 1.0 · **Ngày:** 08/12/2026  
> **Đường cơ sở (Baseline):** **10 tuần**, có xây dựng Prototype Mobile App (**React Native + Expo**, **Python FastAPI**, **PostgreSQL 15 (Supabase) + Cloud Storage**) — đồng bộ 1-1 với `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `04_raci_va_kiem_soat_pham_vi.md` và **CR-03** tại `05_kiem_soat_thay_doi_pham_vi.md`.

---

## 1. Tổng Quan Cấu Trúc Phân Rã Công Việc (WBS)

Cấu trúc phân rã công việc (**Work Breakdown Structure – WBS**) của dự án **SmartOutfit** được xây dựng theo **3 cấp**, bám sát đường cơ sở **10 tuần**, phạm vi **In-Scope / Out-of-Scope** tại `02_tuyen_bo_pham_vi.md` và khớp mã 1-1 với ma trận trách nhiệm tại `04_raci_va_kiem_soat_pham_vi.md`:

- **Cấp 1 (`0.0` – Dự án):** Toàn bộ dự án nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*, 10 tuần).
- **Cấp 2 (`1.0` – `5.0` – Giai đoạn / Hạng mục chính):** 05 giai đoạn tương ứng với 10 tuần triển khai.
- **Cấp 3 (`1.1` – `5.3` – Gói công việc / Work Packages):** 22 gói công việc cụ thể, gắn trực tiếp với sản phẩm bàn giao (`SP1`–`SP5`), tiêu chí nghiệm thu và vai trò phụ trách.

---

## 2. Sơ Đồ Cây Phân Rã Công Việc WBS (3 Cấp)

```text
0.0 Dự án Nghiên cứu Hệ thống Gợi ý Trang phục Cá nhân - SmartOutfit (10 tuần)
├── 1.0 Giai đoạn 1 (Tuần 1): Khởi tạo & Xác định phạm vi (Task 01)
│   ├── 1.1 Khởi tạo dự án, lập danhsachnhom.md và thiết lập nhánh/thư mục nhóm
│   ├── 1.2 Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (01)
│   ├── 1.3 Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (02)
│   ├── 1.4 Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (03)
│   ├── 1.5 Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (04)
│   └── 1.6 Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (05)
├── 2.0 Giai đoạn 2 (Tuần 2–3): Lập kế hoạch & Thiết kế hệ thống
│   ├── 2.1 Lập kế hoạch tiến độ 10 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ
│   ├── 2.2 Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng
│   ├── 2.3 Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – PostgreSQL 15) & API
│   ├── 2.4 Đặc tả hệ thống Hybrid (Rule-based + mô hình AI/ML phân loại ảnh & ranking)
│   └── 2.5 Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases)
├── 3.0 Giai đoạn 3 (Tuần 4–6): Xây dựng Prototype Mobile App lõi & CSDL mẫu
│   ├── 3.1 Khởi tạo script CSDL; thu thập, làm sạch và gán nhãn dữ liệu tủ đồ mẫu (>= 50 món đồ, >= 02 hồ sơ)
│   ├── 3.2 Huấn luyện mô hình AI/ML trên Cloud (Colab GPU) & lập trình Backend API (FastAPI)
│   ├── 3.3 Lập trình Frontend Web responsive (React Native + Expo) các luồng lõi
│   └── 3.4 Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro
├── 4.0 Giai đoạn 4 (Tuần 7–8): Hoàn thiện tính năng, Kiểm thử QA & Thực nghiệm
│   ├── 4.1 Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc
│   ├── 4.2 Kiểm thử toàn diện chức năng, hiệu năng (<= 3s) & lập Test Report
│   ├── 4.3 Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (README, .env.example)
│   └── 4.4 Triển khai thực nghiệm trên >= 10 người dùng thử & thu thập dữ liệu đo lường
└── 5.0 Giai đoạn 5 (Tuần 9–10): Tổng kết nghiên cứu, Hoàn thiện hồ sơ & Nghiệm thu
    ├── 5.1 Phân tích số liệu thực nghiệm (MT3, MT4, MT5) & hoàn thiện báo cáo thử nghiệm
    ├── 5.2 Viết báo cáo NCKH (baocao_doan.pdf), chuẩn bị slide và kịch bản bảo vệ
    └── 5.3 Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu
```

---

## 3. Bảng Phân Rã Công Việc Theo Lộ Trình 05 Tuần

| Mã WBS | Cấp | Tên giai đoạn / Gói công việc | Thời gian | Sản phẩm liên quan | Phụ trách chính (R) |
| :-: | :-: | :--- | :-: | :-: | :--- |
| **0.0** | **1** | **Dự án Nghiên cứu Hệ thống Gợi ý Trang phục Cá nhân (*SmartOutfit*)** | **Tuần 1–10** | **SP1 – SP5** | **Cả nhóm (PM điều phối)** |
| **1.0** | **2** | **Giai đoạn 1: Khởi tạo & Xác định phạm vi (Task 01)** | **Tuần 1** | **SP5** | **PM điều phối** |
| 1.1 | 3 | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | Tuần 1 | SP5 | Phùng Minh Anh (PM) |
| 1.2 | 3 | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | Tuần 1 | SP5 | Vũ Tuấn Khanh (BA) |
| 1.3 | 3 | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | Tuần 1 | SP5 | Vũ Huy Hoàng (Dev) |
| 1.4 | 3 | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | Tuần 1 | SP5 | Đặng Xuân Minh (Tech Lead) |
| 1.5 | 3 | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | Tuần 1 | SP5 | Trần Thị Anh Thư (QA) |
| 1.6 | 3 | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | Tuần 1 | SP5 | Phùng Minh Anh (PM) |
| **2.0** | **2** | **Giai đoạn 2: Lập kế hoạch & Thiết kế hệ thống** | **Tuần 2** | **SP2, SP3, SP4, SP5** | **PM & Tech Lead** |
| 2.1 | 3 | Lập kế hoạch tiến độ 10 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | Tuần 2–3 | SP5 | Phùng Minh Anh (PM) |
| 2.2 | 3 | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | Tuần 2–3 | SP4, SP5 | Vũ Tuấn Khanh (BA) |
| 2.3 | 3 | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – PostgreSQL 15) & API | Tuần 2–3 | SP3 | Đặng Xuân Minh (Tech Lead) |
| 2.4 | 3 | Đặc tả hệ thống Hybrid (Rule-based + mô hình AI/ML phân loại ảnh & ranking) | Tuần 2–3 | SP2 | Đặng Xuân Minh (Tech Lead) |
| 2.5 | 3 | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | Tuần 2–3 | SP4 | Trần Thị Anh Thư (QA) |
| **3.0** | **2** | **Giai đoạn 3: Xây dựng Prototype Mobile App lõi & CSDL mẫu** | **Tuần 3** | **SP1, SP2, SP3, SP5** | **Tech Lead & Dev** |
| 3.1 | 3 | Khởi tạo script CSDL; thu thập, làm sạch và gán nhãn dữ liệu tủ đồ mẫu (`>= 50` món đồ, `>= 02` hồ sơ) | Tuần 4–6 | SP3 | Vũ Huy Hoàng (Dev) |
| 3.2 | 3 | Huấn luyện mô hình AI/ML trên Cloud (Colab GPU) & lập trình Backend API (FastAPI) | Tuần 4–6 | SP1, SP2 | Vũ Huy Hoàng (Dev) |
| 3.3 | 3 | Lập trình Frontend Web responsive (React Native + Expo) các luồng lõi | Tuần 4–6 | SP1 | Vũ Huy Hoàng (Dev) |
| 3.4 | 3 | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | Tuần 4–6 | SP1, SP5 | Trần Thị Anh Thư (QA) |
| **4.0** | **2** | **Giai đoạn 4: Hoàn thiện tính năng, Kiểm thử QA & Thực nghiệm** | **Tuần 4** | **SP1, SP2, SP4** | **Dev, QA & BA** |
| 4.1 | 3 | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | Tuần 7–8 | SP1, SP2 | Vũ Huy Hoàng (Dev) |
| 4.2 | 3 | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | Tuần 7–8 | SP1, SP4 | Trần Thị Anh Thư (QA) |
| 4.3 | 3 | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | Tuần 7–8 | SP1 | Vũ Huy Hoàng (Dev) |
| 4.4 | 3 | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | Tuần 7–8 | SP4 | Vũ Tuấn Khanh (BA) & QA |
| **5.0** | **2** | **Giai đoạn 5: Tổng kết nghiên cứu, Hoàn thiện hồ sơ & Nghiệm thu** | **Tuần 5** | **SP4, SP5** | **PM, BA & QA** |
| 5.1 | 3 | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | Tuần 9–10 | SP4 | BA & QA |
| 5.2 | 3 | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | Tuần 9–10 | SP5 | PM & BA |
| 5.3 | 3 | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | Tuần 9–10 | SP5 | PM & QA |

---

## 4. Từ Điển WBS (WBS Dictionary)

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :-: | :--- | :--- | :--- |
| **1.1** | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | Fork kho lưu trữ, khai báo `upstream`, tạo nhánh riêng `nhom07-66httt1`, thiết lập cây thư mục chuẩn (`docs/`, `src/`, `projects/`) và điền đầy đủ thông tin, vai trò, email 05 thành viên trong `danhsachnhom.md`. | Nhánh `nhom07-66httt1` hoạt động, thư mục `nhom07-66httt1/` đúng chuẩn `README.md` và tệp `nhom07-66httt1/danhsachnhom.md` đầy đủ thông tin (**SP5**). |
| **1.2** | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | Phân tích bài toán mất thời gian chọn trang phục, xác định hướng tiếp cận gợi ý từ tủ đồ sẵn có, thiết lập 06 mục tiêu SMART (`MT1`–`MT6`), danh mục sản phẩm `SP1`–`SP5` và bảng phân tích các bên liên quan. | Tệp `01_tong_quan_va_muc_tieu.md` hoàn chỉnh, thống nhất mốc 10 tuần và Prototype Mobile App (**SP5**). |
| **1.3** | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | Cụ thể hoá 05 sản phẩm bàn giao (`SP1`–`SP5`), tiêu chí nghiệm thu định lượng (`<= 1 phút`/món, `<= 3 giây`, `>= 3` bộ phối, `>= 10` người dùng thử), phân định rõ ranh giới In-Scope / Out-of-Scope, các giả định (`A1`–`A6`) và ràng buộc (`C1`–`C5`). | Tệp `02_tuyen_bo_pham_vi.md` đạt chuẩn làm Scope Baseline (**SP5**). |
| **1.4** | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | Chuyển hoá các Deliverables và mốc 10 tuần thành cây WBS 3 cấp (`0.0` -> `1.0`..`5.0` -> `1.1`..`5.3`) kèm bảng Từ điển WBS mô tả rõ phạm vi công việc và đầu ra từng gói để làm đầu vào cho lập lịch và phân công. | Tệp `03_wbs_phan_ra_cong_viec.md` đồng bộ với `01`, `02`, `04` (**SP5**). |
| **1.5** | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | Gán vai trò `R/A/C/I` cho 05 thành viên (PM, BA, TL, Dev, QA) trên toàn bộ 22 gói công việc thuộc 05 giai đoạn và tóm tắt nguyên tắc giữ vững Scope Baseline. | Tệp `04_raci_va_kiem_soat_pham_vi.md` phân định trách nhiệm rõ ràng, không trùng lặp (**SP5**). |
| **1.6** | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | Xây dựng quy trình xử lý Change Request (05 bước), phân cấp thẩm quyền phê duyệt (Mức 1–3), biểu mẫu CR và ghi nhận nhật ký thay đổi đường cơ sở `CR-03` (10 tuần & Prototype Mobile App). | Tệp `05_kiem_soat_thay_doi_pham_vi.md` hoàn tất trọn bộ hồ sơ Task 01 (**SP5**). |
| **2.1** | Lập kế hoạch tiến độ 10 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | Chuyển các gói công việc WBS thành lịch trình chi tiết 10 tuần (biểu đồ Gantt / bảng tiến độ), cân đối tải 8–12 giờ/người/tuần, thiết lập lịch họp định kỳ hàng tuần và lập Risk Register nhận diện rủi ro kỹ thuật, nhân lực, dữ liệu thử nghiệm kèm biện pháp phòng ngừa. | Tệp kế hoạch tiến độ (`docs/02_ke_hoach/`) và Sổ đăng ký rủi ro (`docs/03_giam_sat_rui_ro/`) (**SP5**). |
| **2.2** | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | Viết đặc tả nghiệp vụ cho 05 luồng chức năng chính của Prototype Mobile App, mô tả bộ thuộc tính chuẩn của món đồ (`>= 05` thuộc tính) và thiết kế phiếu khảo sát thu thập thời gian chọn trang phục ban đầu (baseline). | Tài liệu đặc tả yêu cầu nghiệp vụ (SRS rút gọn) và biểu mẫu khảo sát thực trạng (**SP4**, **SP5**). |
| **2.3** | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – PostgreSQL 15) & API | Thiết kế kiến trúc tách lớp (`React Native + Expo` ↔ REST API `Python FastAPI` ↔ `PostgreSQL 15 (Supabase)`), vẽ sơ đồ ERD (`Users`, `ClothingItems`, `Outfits`, `WearHistory`, `Feedbacks`) và đặc tả hợp đồng API (request/response JSON). | Tài liệu kiến trúc hệ thống, sơ đồ ERD và đặc tả danh sách API endpoints (**SP3**). |
| **2.4** | Đặc tả hệ thống Hybrid (Rule-based + mô hình AI/ML phân loại ảnh & ranking) | Định nghĩa tập *hard rules* (ghép thành phần áo–quần/váy–giày–áo khoác, lọc theo thời tiết/nhiệt độ, mức độ trang trọng theo dịp) và *soft rules* + công thức chấm điểm ưu tiên dựa trên phản hồi Thích/Không thích và lịch sử chống lặp đồ. | Tài liệu đặc tả thuật toán & bộ luật gợi ý trang phục (`docs/`) (**SP2**). |
| **2.5** | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | Xây dựng kế hoạch kiểm thử QA và bộ kịch bản kiểm thử chức năng, hiệu năng, cũng như tối thiểu **15 kịch bản kiểm thử chuẩn** cho thuật toán gợi ý theo nhiều tổ hợp thời tiết – dịp mặc. | Tài liệu Test Plan và bộ Test Cases (`>= 15` kịch bản gợi ý + test luồng web) (**SP4**). |
| **3.1** | Khởi tạo script CSDL; thu thập, làm sạch và gán nhãn dữ liệu tủ đồ mẫu (`>= 50` món đồ, `>= 02` hồ sơ) | Cài đặt schema/migration tương thích PostgreSQL 15 (Supabase) và Supabase Storage/Cloudinary; thực hiện thu thập, làm sạch ảnh/thuộc tính và gán nhãn dữ liệu tủ đồ mẫu (`>= 50` món đồ đa dạng loại, màu, chất liệu, mùa, độ trang trọng) cho `>= 02` hồ sơ người dùng mẫu (mỗi hồ sơ `>= 20` món). | Mã nguồn `nhom07-66httt1/src/database/` khởi tạo thành công 100% không lỗi (**SP3**). |
| **3.2** | Huấn luyện mô hình AI/ML trên Cloud (Colab GPU) & lập trình Backend API (FastAPI) | Xây dựng dự án Python FastAPI gồm API hồ sơ/sở thích, API CRUD tủ đồ kèm lưu ảnh cục bộ, API bối cảnh thời tiết/dịp mặc (hỗ trợ chọn/giả lập ổn định và sẵn sàng mở rộng API miễn phí) cùng module Engine gợi ý trả về `>= 3` bộ phối kèm giải thích. | Mã nguồn `nhom07-66httt1/src/backend/` chạy ổn định qua `/docs` (Swagger UI) (**SP1**, **SP2**). |
| **3.3** | Lập trình Frontend Web responsive (React Native + Expo) các luồng lõi | Khởi tạo ứng dụng React Native + Expo; hoàn thiện giao diện quản lý hồ sơ sở thích, quản lý/lọc/tìm kiếm tủ đồ số (`<= 1 phút`/món), màn hình chọn bối cảnh nhận gợi ý bộ phối và hiển thị lý do phù hợp. | Mã nguồn `nhom07-66httt1/src/frontend/` giao diện responsive cho PC và di động (**SP1**). |
| **3.4** | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | Tích hợp các thành phần (Frontend React Native (Expo), Backend FastAPI, Engine gợi ý và CSDL) và kiểm thử End-to-End bản lõi Tuần 3 trên dữ liệu mẫu; tổ chức họp định kỳ rà soát tiến độ so với Baseline 10 tuần và họp giải quyết rủi ro phát sinh. | Biên bản kiểm thử tích hợp bản lõi và báo cáo tiến độ Tuần 3 (**SP1**, **SP5**). |
| **4.1** | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | Bổ sung hoàn chỉnh tính năng đánh dấu *Thích / Không thích*, xác nhận *"Chọn mặc hôm nay"*, trang lịch sử trang phục đã mặc và tinh chỉnh cơ chế cập nhật trọng số ưu tiên / giảm lặp món vừa mặc trong Engine gợi ý. | Prototype Mobile App hoàn thiện đầy đủ 05 luồng chức năng cốt lõi (**SP1**, **SP2**). |
| **4.2** | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | Thực thi toàn bộ Test Cases (05 luồng web + `>= 15` kịch bản gợi ý), đo thời gian phản hồi API gợi ý (`<= 3 giây`), kiểm tra tỷ lệ hợp lệ (`>= 90%`) và tổng hợp danh sách lỗi theo mức độ nghiêm trọng. | Báo cáo kiểm thử QA (Test Report) xác nhận đạt 100% test luồng chính (**SP1**, **SP4**). |
| **4.3** | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | Xử lý triệt để các lỗi phát hiện trong `4.2` (đảm bảo 0 lỗi Blocker/Critical), kiểm thử hồi quy sau sửa lỗi, cấu hình file `.env.example`, `requirements.txt`, `package.json` và viết lại/cập nhật tài liệu kỹ thuật & hướng dẫn khởi chạy trong `nhom07-66httt1/README.md`. | Bản Prototype Mobile App ổn định trên `localhost` kèm tài liệu hướng dẫn chạy sạch, không có tệp rác (**SP1**). |
| **4.4** | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | Tổ chức cho tối thiểu `>= 10` người dùng (sinh viên, người đi làm) trải nghiệm chọn đồ bằng Prototype Mobile App; ghi nhận thời gian chọn trang phục sau khi dùng hệ thống, lượt đánh giá phù hợp và lịch sử gợi ý món đồ. | Tập dữ liệu thực nghiệm thô (thời gian chọn, phản hồi Thích/Không thích, độ phủ tủ đồ) từ `>= 10` người dùng (**SP4**). |
| **5.1** | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | Xử lý thống kê so sánh thời gian chọn trước–sau (`MT3`: giảm `>= 30%`), tỷ lệ gợi ý phù hợp (`MT4`: `>= 70%`), tỷ lệ tận dụng tủ đồ (`MT5`: `>= 60%`), vẽ biểu đồ trực quan và phân tích hạn chế của nghiên cứu. | Báo cáo khảo sát & thử nghiệm đánh giá người dùng hoàn chỉnh (**SP4**). |
| **5.2** | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | Tổng hợp toàn bộ nội dung nghiên cứu khoa học, hồ sơ quản lý dự án, kiến trúc Prototype Mobile App và kết quả thực nghiệm thành báo cáo NCKH hoàn chỉnh; chuẩn bị bộ Slide thuyết trình và kịch bản bảo vệ / demo sản phẩm. | Tệp `nhom07-66httt1/docs/baocao_doan.pdf` và bộ Slide thuyết trình bảo vệ (**SP5**). |
| **5.3** | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | Kiểm tra toàn bộ Checklist mục 8 tại `README.md` gốc (nhánh `nhom07-66httt1`, không file ngoài thư mục nhóm, không file rác, đầy đủ `danhsachnhom.md`, Task 01, kế hoạch, rủi ro, báo cáo) và mở Pull Request nộp bài. | Hồ sơ dự án hoàn chỉnh 100%, sẵn sàng trình Giảng viên hướng dẫn nghiệm thu (**SP5**). |
