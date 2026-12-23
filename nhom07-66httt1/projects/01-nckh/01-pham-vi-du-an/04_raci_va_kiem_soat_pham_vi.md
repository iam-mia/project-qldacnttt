# 04. Ma Trận Trách Nhiệm RACI, Phân Công Dự Phòng (Backup) Và Kiểm Soát Phạm Vi

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án từ đề tài NCKH  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng  
> **Người phụ trách tệp:** Trần Thị Anh Thư (Thành viên / QA – STT 5) · **Phiên bản:** 2.0 (`CR-03`) · **Ngày:** 23/12/2026  
> **Đường cơ sở (Baseline):** 10 tuần, Prototype Mobile App (**React Native / Expo**, **Python FastAPI**, **PostgreSQL 15** trên Supabase, **Supabase Storage / Cloudinary**, **Hybrid AI/ML trên Google Colab/Kaggle GPU + Rule-based**) — đồng bộ theo **CR-03** tại `05_kiem_soat_thay_doi_pham_vi.md`.

---

## 1. Mục Đích Và Quy Ước Ma Trận RACI + Backup (`B`)

### 1.1. Mục đích
Tài liệu này phân định rõ ràng vai trò và trách nhiệm của **05 thành viên** nhóm `nhom07-66httt1` đối với từng gói công việc xuyên suốt **10 tuần** thực hiện dự án **SmartOutfit**, đồng thời chỉ định **người dự phòng (`Backup – B`) có năng lực phù hợp theo Skill Matrix** (`>= 3/5` ở kỹ năng tương ứng) cho từng nhiệm vụ nhằm:
- Tránh chồng chéo nhiệm vụ hoặc bỏ sót đầu việc giữa PM, BA, Tech Lead, Dev và QA.
- Đảm bảo **khi có thành viên nghỉ/bận đột xuất**, luôn có người dự phòng đủ kỹ năng tiếp quản ngay mà không làm đứt gãy tiến độ.
- Gắn kết chặt chẽ việc phân công trách nhiệm với quy trình kiểm soát thay đổi phạm vi tại `05_kiem_soat_thay_doi_pham_vi.md`.

### 1.2. Quy ước ký hiệu RACI & Backup

| Ký hiệu | Thuật ngữ | Ý nghĩa trong dự án |
| :-: | :--- | :--- |
| **R** | **Responsible** (Người thực hiện chính) | Thành viên trực tiếp thực thi công việc, tạo ra tài liệu, mã nguồn hoặc kết quả kiểm thử. |
| **A** | **Accountable** (Người chịu trách nhiệm cuối cùng) | Thành viên chịu trách nhiệm giải trình về kết quả đầu ra và phê duyệt hoàn thành gói công việc (mỗi gói chỉ có **01 A**). |
| **B** | **Backup** (Người dự phòng theo Skill Matrix) | Thành viên có điểm kỹ năng `>= 3/5` ở kỹ năng lõi của gói công việc, sẵn sàng hỗ trợ/thay thế nếu `R` vắng mặt. |
| **C** | **Consulted** (Người được tham vấn) | Thành viên đóng góp ý kiến chuyên môn trước khi chốt kết quả. |
| **I** | **Informed** (Người được thông báo) | Thành viên được cập nhật tiến độ hoặc kết quả sau khi hoàn thành. |

---

## 2. Danh Sách Thành Viên Tham Gia Ma Trận

| Ký hiệu cột | Họ và tên | Vai trò | Trách nhiệm trọng tâm |
| :-: | :--- | :--- | :--- |
| **PM** | Phùng Minh Anh | Nhóm trưởng (PM) | Điều phối chung, quản lý tiến độ 10 tuần, kiểm soát thay đổi phạm vi (`CR-01`–`CR-03`), tổng hợp hồ sơ QLDA. |
| **BA** | Vũ Tuấn Khanh | Thành viên (BA) | Tổng quan & mục tiêu SMART, đặc tả nghiệp vụ, thu thập/làm sạch/gán nhãn dữ liệu ảnh & thực nghiệm người dùng. |
| **TL** | Đặng Xuân Minh | Thành viên (Tech Lead) | Kiến trúc hệ thống, PostgreSQL 15, huấn luyện mô hình AI/ML trên Cloud (Colab/Kaggle GPU) & thuật toán Hybrid. |
| **Dev** | Vũ Huy Hoàng | Thành viên (Dev) | Tuyên bố phạm vi, lập trình chính Mobile App (**React Native / Expo**) & tích hợp API FastAPI + Cloud Storage. |
| **QA** | Trần Thị Anh Thư | Thành viên (QA) | Ma trận RACI & Backup, thiết kế Test Cases, kiểm thử tích hợp/hồi quy & đồng kiểm tra thực nghiệm. |

---

## 3. Ma Trận Trách Nhiệm RACI & Backup Theo 05 Giai Đoạn (Dự Án 10 Tuần)

| Mã WBS | Gói công việc theo WBS chuẩn 10 tuần | Sản phẩm | PM | BA | TL | Dev | QA | Người Backup (`B` – Skill phù hợp) |
| :---: | :--- | :---: | :-: | :-: | :-: | :-: | :-: | :--- |
| **1.0** | **Giai đoạn 1 (Tuần 1): Khởi tạo & Xác định phạm vi** | | | | | | | |
| 1.1 | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | `SP5` | **A/R** | I | **B** | I | I | **TL (`K1=4/5`)** |
| 1.2 | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | `SP5` | **A/B** | **R** | C | I | C | **PM (`K2=3/5`, `K8=4/5`)** |
| 1.3 | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | `SP5` | **A/B** | C | C | **R** | C | **PM (`K1=4/5`, `K8=4/5`)** |
| 1.4 | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | `SP5` | **A/B** | C | **R** | C | I | **PM (`K1=4/5`)** |
| 1.5 | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | `SP5` | **A/B** | C | C | I | **R** | **PM (`K1=4/5`)** |
| 1.6 | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | `SP5` | **A/R** | C | **B** | I | C | **TL (`K1=4/5`)** |
| **2.0** | **Giai đoạn 2 (Tuần 2–3): Lập kế hoạch & Thiết kế hệ thống** | | | | | | | |
| 2.1 | Lập kế hoạch tiến độ 10 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | `SP5` | **A/R** | C | **B** | C | C | **TL (`K1=4/5`)** |
| 2.2 | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | `SP4, SP5` | **A/B** | **R** | C | I | C | **PM (`K2=3/5`)** hoặc **QA (`K2=3/5`)** |
| 2.3 | Thiết kế kiến trúc hệ thống, lược đồ PostgreSQL 15 (ERD), Cloud Storage & API | `SP3` | I | C | **A/R** | **B** | I | **Dev (`K3=3/5`, `K5=4/5`)** |
| 2.4 | Đặc tả hệ thống Hybrid (Rule-based + mô hình AI/ML phân loại ảnh & ranking) | `SP2` | I | C | **A/R** | **B** | C | **Dev (`K4=3/5`)** |
| 2.5 | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | `SP4` | **B** | C | C | I | **A/R** | **PM (`K7=3/5`)** hoặc **BA (`K7=3/5`)** |
| **3.0** | **Giai đoạn 3 (Tuần 4–6): Dữ liệu mẫu, Huấn luyện Cloud & Mobile App lõi** | | | | | | | |
| 3.1 | Khởi tạo script PostgreSQL; thu thập, làm sạch và gán nhãn dữ liệu ảnh Kaggle + tủ đồ mẫu | `SP3` | I | **R** | **A/R** | **R** | **B** | **QA (`K2=3/5`)** & **TL (`K5=4/5`)** |
| 3.2 | Huấn luyện mô hình AI/ML trên Cloud (Colab GPU) & lập trình Backend API (FastAPI) | `SP1, SP2` | I | I | **A/R** | **R/B** | I | **Dev (`K4=3/5`, `K5=4/5`)** & **TL (`K4=4/5`, `K5=4/5`)** |
| 3.3 | Lập trình Mobile App (React Native / Expo) các luồng lõi & kết nối API | `SP1` | I | C | **B** | **A/R** | I | **TL (`K6_Mobile=3/5`)** |
| 3.4 | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | `SP1, SP5` | **A/R** | **B** | C | C | **R** | **BA (`K7=3/5`)** & **TL (`K1=4/5`)** |
| **4.0** | **Giai đoạn 4 (Tuần 7–8): Hoàn thiện Mobile App, Kiểm thử QA & Thực nghiệm** | | | | | | | |
| 4.1 | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc trên Mobile | `SP1, SP2` | I | C | **A/R** | **R/B** | I | **TL (`K4=4/5`, `K6=3/5`)** |
| 4.2 | Kiểm thử toàn diện chức năng Mobile/API, hiệu năng (`<= 3s`) & lập Test Report | `SP1, SP4` | **B** | C | C | C | **A/R** | **PM (`K7=3/5`)** hoặc **BA (`K7=3/5`)** |
| 4.3 | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | `SP1` | **R** | I | **A/B** | **R** | **R** | **TL (`K5=4/5`, `K6=3/5`)** |
| 4.4 | Triển khai thực nghiệm trên `>= 10` người dùng thử Mobile App & thu thập dữ liệu đo lường | `SP4` | **B** | **A/R** | I | C | **R** | **PM (`K2=3/5`, `K8=4/5`)** |
| **5.0** | **Giai đoạn 5 (Tuần 9–10): Tổng kết nghiên cứu, Hoàn thiện hồ sơ & Nghiệm thu** | | | | | | | |
| 5.1 | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | `SP4` | **A/B** | **R** | C | I | **R** | **PM (`K8=4/5`)** |
| 5.2 | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | `SP5` | **A/R** | **R** | C | C | **B** | **QA (`K8=4/5`)** |
| 5.3 | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | `SP5` | **A/R** | C | **B** | C | **B** | **TL (`K1=4/5`)** & **QA (`K7=4/5`)** |

---

## 4. Tóm Tắt Cơ Chế Kiểm Soát Phạm Vi

Cơ chế kiểm soát phạm vi của nhóm `nhom07-66httt1` nhằm bảo vệ đường cơ sở **10 tuần** (xác lập tại **CR-03**) và ngăn chặn tình trạng **trượt phạm vi (*Scope Creep*)**. Toàn bộ quy trình chi tiết, biểu mẫu và nhật ký thay đổi được quy định tại tệp `05_kiem_soat_thay_doi_pham_vi.md`:

### 4.1. Nguyên tắc giữ vững đường cơ sở phạm vi
- **Đối chiếu ranh giới In-Scope / Out-of-Scope:** Mọi hạng mục đề xuất mới phải được đối chiếu với Mục 4 của `02_tuyen_bo_pham_vi.md`. Các tính năng ngoài phạm vi (như AR/VR Virtual Try-On 3D, phát hành App Store/Google Play thương mại, huấn luyện mô hình lớn từ đầu, TMĐT, mạng xã hội, Production Cloud HA) không được tự ý đưa vào phát triển nếu chưa có CR được duyệt.
- **Không tự ý thay đổi đơn phương:** Không thành viên nào được tự ý thêm tính năng, cắt bớt tiêu chí nghiệm thu hoặc thay đổi tech stack (**React Native/Expo**, **FastAPI**, **PostgreSQL 15**, **Supabase Storage/Cloudinary**, **Colab/Kaggle GPU**) khi chưa qua quy trình xét duyệt.

### 4.2. Tóm tắt quy trình xử lý thay đổi phạm vi (05 bước)
1. **Bước 1 – Đề xuất CR (Submit CR):** Thành viên nhóm hoặc Giảng viên hướng dẫn lập phiếu yêu cầu thay đổi (*Change Request*) theo mẫu chuẩn.
2. **Bước 2 – Kiểm tra sơ bộ (Initial Screening):** PM (Phùng Minh Anh) kiểm tra tính hợp lệ và đối chiếu với danh mục In-Scope / Out-of-Scope.
3. **Bước 3 – Đánh giá tác động (Impact Analysis):** Tech Lead đánh giá tác động kỹ thuật & Cloud GPU; BA đánh giá nghiệp vụ (`MT1`–`MT6`); QA đánh giá phạm vi kiểm thử.
4. **Bước 4 – Phê duyệt / Từ chối (Approve / Reject):** Quyết định dựa trên phân cấp thẩm quyền ở Mục 4.3.
5. **Bước 5 – Cập nhật & Thông báo (Update & Communicate):** Cập nhật đồng bộ bộ tài liệu Task 01, ghi nhận vào **Change Log** và thông báo tới toàn bộ thành viên.

### 4.3. Tóm tắt phân cấp thẩm quyền phê duyệt

| Mức độ thay đổi | Phạm vi ảnh hưởng | Thẩm quyền phê duyệt |
| :--- | :--- | :--- |
| **Mức 1 – Nhỏ (Minor)** | Điều chỉnh nhỏ giao diện Mobile, tinh chỉnh tham số mô hình/luật; **không đổi mốc 10 tuần**. | **PM** thống nhất cùng **Tech Lead**. |
| **Mức 2 – Trung bình (Moderate)** | Thêm/bớt chức năng phụ trong Mobile App hoặc đổi phương pháp khảo sát (**ảnh hưởng `<= 3` ngày**). | **Cả nhóm (5 thành viên)** biểu quyết đa số + **PM** chốt phương án bù tiến độ. |
| **Mức 3 – Lớn (Major)** | Thay đổi mục tiêu NCKH cốt lõi, đổi sản phẩm bàn giao hoặc kéo dài thời hạn **ngoài 10 tuần**. | **PM** trình **Giảng viên hướng dẫn (ThS. Đỗ Oanh Cường)** phê duyệt. |
