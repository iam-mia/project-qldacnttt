# 05. Xác Nhận Phân Công Và Kế Hoạch Kiểm Thử Issue QA

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 02 – Ánh xạ nhiệm vụ & Quản lý trên GitHub Projects  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người xác nhận:** Trần Thị Anh Thư (QA – Tài khoản GitHub: `ahnhtu22`) · **Ngày:** 09/12/2026  
> **Tham chiếu:** `01_anh_xa_nhiem_vu_va_github_projects.md` ([GitHub Project #8](https://github.com/users/iam-mia/projects/8)), `02_tuyen_bo_pham_vi.md`, `03_danh_gia_va_can_bang_nguon_luc.md`.

---

## 1. Xác Nhận Phân Công Nhiệm Vụ QA (`ahnhtu22`)

Tôi xác nhận đã tiếp nhận đầy đủ các GitHub Issues được phân công trên **GitHub Project #8** cho vai trò **QA (`ahnhtu22`)**, với tổng quỹ giờ công sau cân bằng tải là **29.00 giờ** (`77.33%` quỹ khả dụng `37.50` giờ):
- **Đã hoàn thành (`Done`):** `#5` (`1.5` – Ma trận RACI & kiểm soát phạm vi, `4.00h`, commit `3151ff5`).
- **Các Issue triển khai trong Tuần 2 – Tuần 5 (`25.00h`):** `#11`, `#15`, `#17`, `#19`, `#20`, `#22`.

| GitHub Issue | Mã WBS | Milestone (Tuần) | Thời gian (`Start` → `Target`) | Vai trò QA | Giờ công QA (`E`) / Tổng Issue | Sản phẩm |
| :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| **`#11`** | `2.5` | Tuần 2 | `2026-12-12` → `2026-12-18` | Phụ trách chính (**A/R**) | **6.00h** / 6.00h | `SP4` |
| **`#15`** | `3.4` | Tuần 3 | `2026-12-19` → `2026-12-25` | Phụ trách kiểm thử (**R**), phối hợp PM | **3.00h** / 5.00h | `SP1, SP5` |
| **`#17`** | `4.2` | Tuần 4 | `2026-12-26` → `2027-01-01` | Phụ trách chính (**A/R**) | **8.00h** / 8.00h | `SP1, SP4` |
| **`#19`** | `4.4` | Tuần 4 | `2026-12-26` → `2027-01-01` | Đồng thực hiện (**R**) cùng BA | **3.00h** / 8.00h | `SP4` |
| **`#20`** | `5.1` | Tuần 5 | `2027-01-02` → `2027-01-08` | Đồng thực hiện (**R**) cùng BA | **3.00h** / 8.00h | `SP4` |
| **`#22`** | `5.3` | Tuần 5 | `2027-01-02` → `2027-01-08` | Đồng thực hiện (**R**) cùng PM, TL | **2.00h** / 10.00h | `SP5` |

---

## 2. Kế Hoạch Kiểm Thử Chi Tiết Theo Từng Issue

| Issue | Mục tiêu & Nội dung kiểm thử | Đầu vào cần có | Đầu ra bàn giao & Tiêu chí đạt (*Acceptance Criteria*) |
| :-: | :--- | :--- | :--- |
| **`#11`** | Thiết kế **Test Plan** và bộ **Test Cases** chuẩn cho cả ứng dụng Web và Engine gợi ý trang phục. | Đặc tả nghiệp vụ (`#8`), ERD/API (`#9`), Bộ luật phối đồ (`#10`). | • Bộ Test Plan & Test Cases (`>= 15` test cases cho 5 luồng Web + `>= 15` kịch bản chuẩn thời tiết–dịp mặc cho thuật toán gợi ý). |
| **`#15`** | **Kiểm thử tích hợp (Integration Test)** bản Prototype Web lõi Tuần 3 giữa Frontend Next.js, Backend FastAPI và SQLite trên dữ liệu mẫu (`>= 50` món đồ). | CSDL & seed data (`#12`), Backend API (`#13`), Frontend lõi (`#14`). | • Biên bản kiểm thử tích hợp bản lõi Tuần 3.<br>• Luồng tạo hồ sơ, CRUD tủ đồ (`<= 1 phút`/món) và gọi API gợi ý (`>= 3` bộ phối) thông suốt. |
| **`#17`** | **Kiểm thử toàn diện (System Test)** chức năng, hiệu năng và giao diện responsive (PC + mobile) sau khi hoàn thiện tính năng cá nhân hoá & lịch sử mặc. | Prototype Web hoàn thiện (`#16`) & kết quả sửa lỗi (`#18`). | • Báo cáo kiểm thử (**Test Report**) xác nhận:<br>  - **100%** đạt luồng chính, **0 lỗi Blocker/Critical**.<br>  - Thời gian phản hồi API gợi ý `<= 3 giây`.<br>  - Tỷ lệ bộ phối hợp lệ đạt `>= 90%` trên `>= 15` kịch bản chuẩn. |
| **`#19`** | Đồng hành cùng BA hướng dẫn `>= 10` người dùng thử trải nghiệm thực tế, kiểm soát chất lượng dữ liệu ghi nhận (thời gian chọn đồ, đánh giá Thích/Không thích, lịch sử mặc). | Prototype Web ổn định (`#17`, `#18`) & phiếu khảo sát (`#8`). | • Dữ liệu thực nghiệm hợp lệ, đầy đủ và được ẩn danh từ `>= 10` người dùng thử trong Tuần 4. |
| **`#20`** | Phối hợp BA đối chiếu, kiểm tra độ chính xác số liệu thực nghiệm và tổng hợp báo cáo thử nghiệm (`SP4`). | Dữ liệu thực nghiệm thu thập từ `#19` & Test Report từ `#17`. | • Báo cáo thử nghiệm hoàn chỉnh chứng minh/đối chiếu các chỉ số `MT3` (giảm `>= 30%` thời gian), `MT4` (`>= 70%` phù hợp), `MT5` (`>= 60%` tủ đồ được gợi ý) kèm nhật ký QA. |
| **`#22`** | Kiểm tra chéo 100% hồ sơ QLDA (`01`–`05`, WBS, RACI, Gantt, Risk Register, báo cáo) và rà soát Checklist mục 8 của `README.md` gốc trước khi mở Pull Request. | Toàn bộ hồ sơ dự án & mã nguồn trên nhánh `nhom07-66httt1`. | • Xác nhận không có tệp ngoài `nhom07-66httt1/`, không có tệp rác, các tài liệu nhất quán đường cơ sở 05 tuần & sẵn sàng nghiệm thu. |

---

## 3. Cam Kết Quy Trình Cập Nhật Trên GitHub Projects & Git

1. Khi bắt đầu từng Issue (`#11`, `#15`, `#17`, `#19`, `#20`, `#22`), chuyển thẻ tương ứng từ **Todo** sang **In Progress** trên Project #8 và gắn `Refs #<Issue>` vào thông điệp commit.
2. Khi phát hiện lỗi trong quá trình kiểm thử (`#15`, `#17`), ghi nhận rõ mức độ nghiêm trọng (*Blocker / Critical / Major / Minor*) và phối hợp với Dev (`HuyHoang5906`) + Tech Lead (`XuanMinh833`) để xử lý dứt điểm trước mốc đóng Issue.
3. Khi hoàn tất đầu ra và đạt tiêu chí nghiệm thu, commit kèm `Closes #<Issue>` (hoặc xác nhận kiểm tra chéo với PM `iam-mia`) và chuyển thẻ sang **Done**.
