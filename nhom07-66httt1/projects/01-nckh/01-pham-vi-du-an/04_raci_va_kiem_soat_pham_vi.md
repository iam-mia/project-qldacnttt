# 04. Ma Trận Trách Nhiệm RACI Và Kiểm Soát Phạm Vi

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án từ đề tài NCKH  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng  
> **Người phụ trách tệp:** Trần Thị Anh Thư (Thành viên / QA – STT 5) · **Phiên bản:** 0.1 · **Ngày:** 05/12/2026  
> **Đường cơ sở (Baseline):** 05 tuần, có xây dựng Prototype Web (React/Next.js + Tailwind CSS, Python FastAPI, SQLite/PostgreSQL) — đồng bộ theo **CR-01** tại `05_kiem_soat_thay_doi_pham_vi.md`.
>
> *Lưu ý đồng bộ WBS:* Tại thời điểm lập tài liệu này, tệp `03_wbs_phan_ra_cong_viec.md` (do Đặng Xuân Minh phụ trách) chưa được đẩy lên nhánh `nhom07-66httt1`. Do đó, ma trận RACI dưới đây được ánh xạ theo **05 giai đoạn chuẩn của dự án 05 tuần** (đồng bộ với `02_tuyen_bo_pham_vi.md` – Mục 2 & Mục 6.1) và sẽ được rà soát, khớp mã WBS chi tiết ngay sau khi tệp `03_wbs_phan_ra_cong_viec.md` được cập nhật.

---

## 1. Mục Đích Và Quy Ước Ma Trận RACI

### 1.1. Mục đích
Tài liệu này phân định rõ ràng vai trò và trách nhiệm của **05 thành viên** nhóm `nhom07-66httt1` đối với từng gói công việc xuyên suốt **05 tuần** thực hiện dự án **SmartOutfit**, đồng thời tóm tắt cơ chế kiểm soát phạm vi nhằm:
- Tránh chồng chéo nhiệm vụ hoặc bỏ sót đầu việc giữa PM, BA, Tech Lead, Dev và QA.
- Đảm bảo mọi sản phẩm bàn giao (`SP1`–`SP5`) đều có người thực hiện chính và người chịu trách nhiệm phê duyệt/nghiệm thu cuối cùng.
- Gắn kết chặt chẽ việc phân công trách nhiệm với quy trình kiểm soát thay đổi phạm vi tại `05_kiem_soat_thay_doi_pham_vi.md`.

### 1.2. Quy ước ký hiệu RACI

| Ký hiệu | Thuật ngữ | Ý nghĩa trong dự án |
| :-: | :--- | :--- |
| **R** | **Responsible** (Người thực hiện) | Thành viên trực tiếp thực thi công việc, tạo ra tài liệu, mã nguồn hoặc kết quả kiểm thử. |
| **A** | **Accountable** (Người chịu trách nhiệm cuối cùng) | Thành viên chịu trách nhiệm giải trình về kết quả đầu ra và có quyền phê duyệt hoàn thành gói công việc (mỗi gói công việc chỉ có **01 A**). |
| **C** | **Consulted** (Người được tham vấn) | Thành viên đóng góp ý kiến chuyên môn (nghiệp vụ, kỹ thuật, kiểm thử) trước khi chốt kết quả (giao tiếp hai chiều). |
| **I** | **Informed** (Người được thông báo) | Thành viên được cập nhật tiến độ hoặc kết quả sau khi công việc hoàn thành (giao tiếp một chiều). |

> *Ghi chú ký hiệu kết hợp (`A/R`):* Thành viên vừa là người trực tiếp thực hiện chính (`R`), vừa là người chịu trách nhiệm phê duyệt/giải trình cuối cùng (`A`) cho gói công việc đó.

---

## 2. Danh Sách Thành Viên Tham Gia Ma Trận

| Ký hiệu cột | Họ và tên | Vai trò | Trách nhiệm trọng tâm |
| :-: | :--- | :--- | :--- |
| **PM** | Phùng Minh Anh | Nhóm trưởng (PM) | Điều phối chung, quản lý tiến độ 05 tuần, kiểm soát thay đổi phạm vi (`05_kiem_soat_thay_doi_pham_vi.md`), tổng hợp hồ sơ QLDA. |
| **BA** | Vũ Tuấn Khanh | Thành viên (BA) | Tổng quan & mục tiêu SMART (`01_tong_quan_va_muc_tieu.md`), phân tích nghiệp vụ, khảo sát & đánh giá số liệu người dùng thử. |
| **TL** | Đặng Xuân Minh | Thành viên (Tech Lead) | Thiết kế kiến trúc, CSDL, thuật toán gợi ý (`SP2`, `SP3`), lập WBS (`03_wbs_phan_ra_cong_viec.md`), hỗ trợ kỹ thuật Backend. |
| **Dev** | Vũ Huy Hoàng | Thành viên (Dev) | Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), lập trình chính Prototype Web Frontend & Backend (`SP1`, `SP2`, `SP3`). |
| **QA** | Trần Thị Anh Thư | Thành viên (QA) | Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`), thiết kế kịch bản kiểm thử, kiểm thử chất lượng phần mềm & đồng kiểm tra thực nghiệm (`SP4`). |

---

## 3. Ma Trận Trách Nhiệm RACI Theo 05 Giai Đoạn Chuẩn (Dự Án 05 Tuần)

| Mã GĐ / CV | Gói công việc theo WBS chuẩn 05 tuần | Sản phẩm liên quan | PM<br>(Minh Anh) | BA<br>(Tuấn Khanh) | TL<br>(Xuân Minh) | Dev<br>(Huy Hoàng) | QA<br>(Anh Thư) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.0** | **Giai đoạn 1 (Tuần 1): Khởi tạo & Xác định phạm vi (Task 01)** | | | | | | |
| 1.1 | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | `SP5` | **A/R** | I | I | I | I |
| 1.2 | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | `SP5` | **A** | **R** | C | I | C |
| 1.3 | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | `SP5` | **A** | C | C | **R** | C |
| 1.4 | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | `SP5` | **A** | C | **R** | C | I |
| 1.5 | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | `SP5` | **A** | C | C | I | **R** |
| 1.6 | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | `SP5` | **A/R** | C | C | I | C |
| **2.0** | **Giai đoạn 2 (Tuần 2): Lập kế hoạch & Thiết kế hệ thống** | | | | | | |
| 2.1 | Lập kế hoạch tiến độ 05 tuần (Gantt), nhân lực & Sổ đăng ký rủi ro | `SP5` | **A/R** | C | C | C | C |
| 2.2 | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | `SP4`, `SP5` | **A** | **R** | C | I | C |
| 2.3 | Thiết kế kiến trúc hệ thống, lược đồ CSDL (ERD – SQLite/PostgreSQL) & API | `SP3` | I | C | **A/R** | C | I |
| 2.4 | Đặc tả bộ luật phối đồ (Rule-based) & cơ chế chấm điểm cá nhân hoá | `SP2` | I | C | **A/R** | C | C |
| 2.5 | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | `SP4` | I | C | C | I | **A/R** |
| **3.0** | **Giai đoạn 3 (Tuần 3): Xây dựng Prototype Web lõi & CSDL mẫu** | | | | | | |
| 3.1 | Khởi tạo script CSDL & bộ dữ liệu tủ đồ mẫu (`>= 50` món đồ, `>= 02` hồ sơ) | `SP3` | I | C | **A** | **R** | C |
| 3.2 | Lập trình Backend API (Python FastAPI) & tích hợp module gợi ý trang phục | `SP1`, `SP2` | I | I | **A** | **R** | I |
| 3.3 | Lập trình Frontend Web responsive (React/Next.js + Tailwind CSS) các luồng lõi | `SP1` | I | C | C | **A/R** | I |
| 3.4 | Kiểm thử tích hợp bản lõi Tuần 3 & rà soát tiến độ đường cơ sở | `SP1`, `SP5` | **A** | I | C | C | **R** |
| **4.0** | **Giai đoạn 4 (Tuần 4): Hoàn thiện tính năng, Kiểm thử QA & Thực nghiệm** | | | | | | |
| 4.1 | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc | `SP1`, `SP2` | I | C | **A** | **R** | I |
| 4.2 | Kiểm thử toàn diện chức năng, hiệu năng (`<= 3s`) & lập Test Report | `SP1`, `SP4` | I | C | C | C | **A/R** |
| 4.3 | Khắc phục lỗi (Bug fixing) & hoàn thiện hướng dẫn chạy cục bộ (`README`, `.env.example`) | `SP1` | I | I | **A** | **R** | C |
| 4.4 | Triển khai thực nghiệm trên `>= 10` người dùng thử & thu thập dữ liệu đo lường | `SP4` | C | **A/R** | I | C | **R** |
| **5.0** | **Giai đoạn 5 (Tuần 5): Tổng kết nghiên cứu, Hoàn thiện hồ sơ & Nghiệm thu** | | | | | | |
| 5.1 | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | `SP4` | **A** | **R** | C | I | **R** |
| 5.2 | Biên soạn báo cáo tổng kết NCKH (`baocao_doan.pdf`) & Slide thuyết trình | `SP5` | **A/R** | **R** | C | C | C |
| 5.3 | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | `SP5` | **A/R** | C | C | C | **R** |

---

## 4. Tóm Tắt Cơ Chế Kiểm Soát Phạm Vi

Cơ chế kiểm soát phạm vi của nhóm `nhom07-66httt1` nhằm bảo vệ đường cơ sở **05 tuần** (xác lập tại **CR-01**) và ngăn chặn tình trạng **trượt phạm vi (*Scope Creep*)**. Toàn bộ quy trình chi tiết, biểu mẫu và nhật ký thay đổi được quy định tại tệp `05_kiem_soat_thay_doi_pham_vi.md`, với các nội dung cốt lõi như sau:

### 4.1. Nguyên tắc giữ vững đường cơ sở phạm vi
- **Đối chiếu ranh giới In-Scope / Out-of-Scope:** Mọi hạng mục đề xuất mới phải được đối chiếu với Mục 4 của `02_tuyen_bo_pham_vi.md`. Các tính năng ngoài phạm vi (như Native Mobile App, AI Computer Vision tự nhận diện ảnh, Virtual Try-On 3D/AR, Deep Learning quy mô lớn, TMĐT, mạng xã hội, triển khai Cloud trả phí) không được tự ý đưa vào phát triển nếu chưa có yêu cầu thay đổi được duyệt.
- **Không tự ý thay đổi đơn phương:** Không thành viên nào được tự ý thêm tính năng, cắt bớt tiêu chí nghiệm thu hoặc thay đổi tech stack (React/Next.js + Tailwind CSS, FastAPI, SQLite/PostgreSQL) khi chưa qua quy trình xét duyệt.

### 4.2. Tóm tắt quy trình xử lý thay đổi phạm vi (05 bước)
*(Tham chiếu chi tiết tại Mục 2 – `05_kiem_soat_thay_doi_pham_vi.md`)*

1. **Bước 1 – Đề xuất CR (Submit CR):** Thành viên nhóm hoặc Giảng viên hướng dẫn lập phiếu yêu cầu thay đổi (*Change Request*) theo mẫu chuẩn (Mục 4 của tệp `05`).
2. **Bước 2 – Kiểm tra sơ bộ (Initial Screening):** PM (Phùng Minh Anh) kiểm tra tính hợp lệ và đối chiếu với danh mục In-Scope / Out-of-Scope trong `02_tuyen_bo_pham_vi.md`.
3. **Bước 3 – Đánh giá tác động (Impact Analysis):**
   - **Tech Lead (Đặng Xuân Minh):** Đánh giá tác động kỹ thuật (Frontend, Backend, CSDL).
   - **BA (Vũ Tuấn Khanh):** Đánh giá tác động nghiệp vụ và mục tiêu NCKH (`MT1`–`MT6`).
   - **QA (Trần Thị Anh Thư):** Đánh giá tác động đến phạm vi kiểm thử, Test Cases và tiêu chí nghiệm thu.
4. **Bước 4 – Phê duyệt / Từ chối (Approve / Reject):** Quyết định *Chấp thuận*, *Hoãn* hoặc *Từ chối* dựa trên phân cấp thẩm quyền ở Mục 4.3.
5. **Bước 5 – Cập nhật & Thông báo (Update & Communicate):** Khi CR được chấp thuận, cập nhật đồng bộ bộ tài liệu Task 01 (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`), ghi nhận vào **Nhật ký thay đổi (Change Log)** ở Mục 5 của tệp `05` và thông báo tới toàn bộ thành viên.

### 4.3. Tóm tắt phân cấp thẩm quyền phê duyệt
*(Tham chiếu chi tiết tại Mục 3 – `05_kiem_soat_thay_doi_pham_vi.md`)*

| Mức độ thay đổi | Phạm vi ảnh hưởng | Thẩm quyền phê duyệt |
| :--- | :--- | :--- |
| **Mức 1 – Nhỏ (Minor)** | Điều chỉnh nhỏ giao diện, bộ lọc hoặc mô tả tài liệu; **không đổi mốc 05 tuần**. | **PM** thống nhất cùng **Tech Lead**. |
| **Mức 2 – Trung bình (Moderate)** | Thêm/bớt chức năng phụ trong Prototype Web hoặc đổi phương pháp khảo sát (**ảnh hưởng `<= 3` ngày**). | **Cả nhóm (5 thành viên)** biểu quyết đa số + **PM** chốt phương án bù tiến độ. |
| **Mức 3 – Lớn (Major)** | Thay đổi mục tiêu NCKH cốt lõi, đổi sản phẩm bàn giao hoặc kéo dài thời hạn **ngoài 05 tuần**. | **PM** trình **Giảng viên hướng dẫn (ThS. Đỗ Oanh Cường)** phê duyệt. |
