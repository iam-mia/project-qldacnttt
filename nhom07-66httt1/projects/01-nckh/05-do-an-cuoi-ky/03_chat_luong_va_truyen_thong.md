# 03. Kế Hoạch Quản Lý Chất Lượng (QA/QC) Và Truyền Thông – Bên Liên Quan

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`) · **Nhiệm vụ:** Đồ án Cuối kỳ – Tệp 03 (Chương 6 & Chương 8)  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Trần Thị Anh Thư (`ahnhtu22` – QA) · **Ngày lập:** 30/12/2026 · **Issue liên kết:** [`Closes #26`](https://github.com/iam-mia/project-qldacnttt/issues/26)  
> **Đường cơ sở tham chiếu:** [`01_tong_hop_du_an_va_baseline.md`](01_tong_hop_du_an_va_baseline.md) (`CR-03`: 10 tuần / 69 ngày / 338.00h, Mobile React Native/Expo + FastAPI + PostgreSQL 15 + Cloud AI/ML), [`02_tuyen_bo_pham_vi.md`](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md), [GitHub Project #8](https://github.com/users/iam-mia/projects/8).

---

## PHẦN 1 — KẾ HOẠCH QUẢN LÝ CHẤT LƯỢNG (CHƯƠNG 6)

### 1.1. 05 Chỉ Tiêu Chất Lượng Định Lượng Theo Chuẩn ISO/IEC 25010 Cho SmartOutfit

Dựa trên tiêu chuẩn chất lượng sản phẩm phần mềm **ISO/IEC 25010** và các mục tiêu SMART (`MT1`–`MT6`) đã khoá ở đường cơ sở `CR-03`, nhóm thiết lập **05 đặc tính chất lượng cốt lõi** với ngưỡng đo lường cụ thể như sau:

| STT | Đặc tính ISO/IEC 25010 | Chỉ tiêu định lượng cho SmartOutfit | Phương pháp đo & Công cụ kiểm chứng | WBS / Issue liên quan | Ngưỡng Đạt (Pass) |
| :-: | :--- | :--- | :--- | :---: | :--- |
| **1** | **Tính phù hợp chức năng** *(Functional Suitability)* | - Vận hành đủ **05 luồng nghiệp vụ chính** (Hồ sơ, Tủ đồ CRUD/lọc, Gợi ý bối cảnh, Phản hồi Thích/Không thích, Lịch sử mặc).<br>- Tỷ lệ bộ phối hợp lệ trên bộ kịch bản chuẩn **`>= 90%`** (`>= 15` kịch bản).<br>- Mức độ phù hợp gợi ý thực nghiệm **`MT4 >= 70%`**; tỷ lệ tận dụng tủ đồ **`MT5 >= 60%`**.<br>- **0 lỗi Blocker/Critical** tại mốc nghiệm thu. | Thực thi bộ `>= 30` Test Cases (`2.5`, `4.2`), đối chiếu log `feedback` & `suggestion_item` trong đợt thực nghiệm `>= 10` người dùng (`4.4`, `5.1`). | `2.5`, `3.2`, `3.4`, `4.2`, `4.4` (`#11`, `#13`, `#15`, `#17`, `#19`) | Pass **100%** luồng lõi; `>= 90%` kịch bản luật; `MT4 >= 70%`; `MT5 >= 60%`; `0` Blocker/Critical. |
| **2** | **Hiệu năng** *(Performance Efficiency)* | - Thời gian phản hồi trung bình API gợi ý & inference AI/ML (`MobileNetV3` ONNX + `LightGBM` + Hard Rules trên FastAPI) **`<= 3.0 giây/lượt`**, trả về **`>= 3` bộ phối** (`MT2`).<br>- Thời gian thao tác thêm 01 món đồ mới qua Mobile App **`<= 1 phút`** (`MT1`).<br>- Dung lượng ảnh sau nén tải lên Supabase Storage/Cloudinary **`<= 300 KB/ảnh`**. | Đo thời gian phản hồi qua FastAPI Swagger `/docs`, Postman/curl (trung bình `>= 20` lượt gọi liên tiếp) và đo thực tế từ log `opened_at`/`chosen_at` (`4.2`, `4.4`). | `3.2`, `3.3`, `4.2` (`#13`, `#14`, `#17`) | Trung bình API/inference `<= 3.0s`; `p95 <= 3.5s`; ảnh `<= 300 KB`; nhập món `<= 1 phút`. |
| **3** | **An toàn thông tin** *(Security)* | - **100% dữ liệu người dùng thực nghiệm được ẩn danh** bằng mã `U01–U17` (không lưu họ tên, SĐT, email cá nhân hay ảnh khuôn mặt lên kho GitHub/báo cáo).<br>- **0 tệp bí mật (`.env`, API key, DB credential)** bị commit lên kho Git (chặn bằng `.gitignore`, chỉ push `.env.example`).<br>- Mật khẩu tài khoản demo lưu dạng băm (bcrypt/Argon2), phân quyền truy cập tủ đồ theo `user_id`. | Kiểm tra lịch sử Git (`git log --stat`, rà soát secret), đối chiếu ảnh thực nghiệm & CSV xuất báo cáo trước khi phân tích (`4.4`, `5.3`). | `3.1`, `3.2`, `4.4`, `5.3` (`#12`, `#13`, `#19`, `#22`) | **0** dữ liệu định danh cá nhân lộ lọt; **0** tệp `.env`/secret trong kho Git. |
| **4** | **Tính dễ sử dụng** *(Usability)* | - Giao diện **Mobile App (React Native / Expo Go)** hiển thị chuẩn, không tràn/lệch khung trên cả **Android** (`iQOO Z9 Turbo`) và **iOS** (`iPhone 14 Pro Max`, `iPhone 15`).<br>- Người dùng hoàn thành luồng chọn bối cảnh → xem bộ phối trong **`<= 3` thao tác chạm**.<br>- Rút ngắn thời gian chọn trang phục trung bình **`MT3 >= 30%`** trên `>= 10` người dùng thử. | Kiểm thử đa màn hình trên máy thật qua Expo Go (`3.3`, `4.2`); đo bấm giờ trước–sau (*within-subject*) và ghi nhận phản hồi định tính (`4.4`). | `3.3`, `4.1`, `4.2`, `4.4` (`#14`, `#16`, `#17`, `#19`) | `0` lỗi vỡ layout trên Android & iOS; luồng gợi ý `<= 3` chạm; `MT3 >= 30%`. |
| **5** | **Khả năng bảo trì** *(Maintainability)* | - Kiến trúc tách bạch 3 tầng (`Mobile Expo` / `FastAPI + AI Engine` / `PostgreSQL 15`), tài liệu API tự sinh tại `/docs`.<br>- Có `README.md` + `.env.example` + script `seed` để thành viên khác hoặc GVHD dựng môi trường chạy sạch trong **`<= 15 phút`**.<br>- 100% tài liệu Markdown và GitHub Issues đồng bộ Baseline `CR-03`, commit đúng quy chuẩn, **0 tệp rác** (`node_modules/`, `venv/`, `~$*`). | Kiểm thử dựng sạch trên máy thành viên khác (QA/PM không phải người code); rà soát `git status`, cấu trúc thư mục và checklist nghiệm thu (`4.3`, `5.3`). | `2.3`, `4.3`, `5.3`, `#26` (`#9`, `#18`, `#22`, `#26`) | Dựng chạy sạch `<= 15 phút`; `100%` tài liệu khớp `CR-03`; `0` tệp rác trên nhánh nhóm. |

---

### 1.2. Definition of Done (DoD) Cho Mỗi GitHub Issue

Trên [GitHub Project #8](https://github.com/users/iam-mia/projects/8), **mọi Issue chỉ được phép chuyển từ cột `In Review` sang cột `Done`** khi thoả mãn đầy đủ **05 điều kiện bắt buộc** dưới đây:

| Mã DoD | Tên điều kiện | Tiêu chí kiểm chứng bắt buộc | Người xác nhận |
| :-: | :--- | :--- | :---: |
| **DoD-01** | **Hoàn thiện phạm vi & Tiêu chí nghiệm thu** | Đáp ứng 100% mô tả đầu ra và *Acceptance Criteria* của gói WBS/Issue tương ứng; không bỏ sót công việc ẩn và tuyệt đối không đưa hạng mục *Out-of-Scope* vào sản phẩm. | Người thực hiện (`R`) |
| **DoD-02** | **Đạt ngưỡng chất lượng ISO/IEC 25010** | - *Với Issue mã nguồn:* Pass 100% Test Cases luồng chính, **0 lỗi Blocker/Critical**, thời gian phản hồi API `<= 3s`, kiểm thử thành công trên Expo Go.<br>- *Với Issue tài liệu:* Khớp 100% số liệu đường cơ sở `CR-03` (`10 tuần`, `69 ngày`, `338.00h`), không lỗi số học CPM/PERT và không lỗi hiển thị Mermaid/Markdown. | QA (`ahnhtu22`) / Tech Lead (`XuanMinh833`) |
| **DoD-03** | **An toàn thông tin & Kỷ luật Git** | Chỉ commit trên nhánh `nhom07-66httt1` (không đụng `main` hay `README.md` gốc); đúng cú pháp Conventional Commits kèm `Refs #<id>` hoặc `Closes #<id>`; không chứa `.env`, API key, ảnh chứa khuôn mặt người dùng hay tệp rác (`node_modules/`, `venv/`). | QA (`ahnhtu22`) / PM (`iam-mia`) |
| **DoD-04** | **Kiểm tra chéo (Peer Review / QA Sign-off)** | Có ít nhất **01 thành viên khác vai trò** (QA đối với tài liệu/chức năng; Tech Lead hoặc Dev đối với kiến trúc/code) đọc duyệt chéo và ghi nhận đạt (`Pass`) qua bình luận Issue hoặc bảng Checklist. | Reviewer chéo |
| **DoD-05** | **Đồng bộ trường dữ liệu GitHub Project #8** | Issue đã cập nhật đầy đủ `Assignees`, `Estimate (h)`, `Start Date`, `Target Date`, `Milestone`, `Labels` (bao gồm `critical-path`, `quality-gate` nếu áp dụng) và gắn link tệp/SHA commit minh chứng trước khi đóng Issue. | PM (`iam-mia`) |

---

### 1.3. Nhật Ký Kiểm Soát Chất Lượng & Review Mẫu (Thực Tế Nhóm `nhom07-66httt1`)

Bảng dưới đây ghi nhận **08 đợt rà soát chất lượng (QC/Peer Review)** thực tế đã thực hiện xuyên suốt Task 01–04 và đầu giai đoạn Đồ án Cuối kỳ, kèm kết quả `Pass / Fail` và liên kết minh chứng thật trên kho GitHub:

| Mã QC | Ngày review | Đối tượng kiểm tra / Gói WBS | Người thực hiện (`R`) | Người review (`QC`) | Nội dung phát hiện & Biện pháp xử lý | Kết quả | Minh chứng (Issue / Commit thật) |
| :-: | :-: | :--- | :---: | :---: | :--- | :---: | :--- |
| **QC-01** | `2026-12-16` | Bảng ước lượng PERT 22 gói (`2.1` / Task 03) | `iam-mia`, `ahnhtu22` | `XuanMinh833`, `tuankhanh594` | Bản nháp đầu (`150h`) gán `O/P` đối xứng và thiếu cột phương sai $V_i$, $\sigma_{\text{tổng}}$ & khoảng tin cậy. Đã chuẩn hoá lại công thức phân bố lệch phải, thêm $V_i$, $Z$-score và tái ước lượng theo ISBSG/`CR-03`. | **Fail → Pass** *(đã sửa)* | [Issue #7](https://github.com/iam-mia/project-qldacnttt/issues/7) · Commit [`dd84b75`](https://github.com/iam-mia/project-qldacnttt/commit/dd84b75), [`0a0c46f`](https://github.com/iam-mia/project-qldacnttt/commit/0a0c46f) |
| **QC-02** | `2026-12-16` | Thiết kế kiến trúc 3 lớp, ERD 5 bảng & Đặc tả API (`2.3`) | `XuanMinh833` | `HuyHoang5906`, `ahnhtu22` | Đủ 5 bảng CSDL (`Users`, `ClothingItems`, `Outfits`, `WearHistory`, `Feedbacks`), rõ ràng endpoint request/response, tương thích PostgreSQL 15. Đạt `DoD-01`–`DoD-05`. | **Pass** | [Issue #9](https://github.com/iam-mia/project-qldacnttt/issues/9) · Commit [`a90b822`](https://github.com/iam-mia/project-qldacnttt/commit/a90b822) |
| **QC-03** | `2026-12-16` | Đặc tả bộ luật phối đồ Rule-based & Scoring cá nhân hoá (`2.4`) | `XuanMinh833` | `tuankhanh594`, `ahnhtu22` | Rõ ràng Hard Rules (thời tiết, dịp mặc, loại đồ), Soft Rules (màu sắc, sở thích) và cơ chế giảm điểm chống lặp đồ; dùng trực tiếp làm cơ sở thiết kế 15 kịch bản test chuẩn. | **Pass** | [Issue #10](https://github.com/iam-mia/project-qldacnttt/issues/10) · Commit [`4a9d7bb`](https://github.com/iam-mia/project-qldacnttt/commit/4a9d7bb) |
| **QC-04** | `2026-12-19` | Cơ cấu nguồn lực RBS 4 nhóm & Dự toán `0 VNĐ` (`2.1` / Task 03) | `iam-mia`, `HuyHoang5906` | `XuanMinh833`, `ahnhtu22` | Phát hiện thiếu thông số GPU/VRAM máy cá nhân, chưa ghi rõ `0 token` LLM API và thiếu chữ "lịch thi" ở bảng quỹ giờ. Đã bổ sung đầy đủ cả 4 nhóm RBS và phương án thay thế Free Tier. | **Fail → Pass** *(đã sửa)* | [Issue #7](https://github.com/iam-mia/project-qldacnttt/issues/7) · Commit [`7e1112f`](https://github.com/iam-mia/project-qldacnttt/commit/7e1112f), [`c58ecce`](https://github.com/iam-mia/project-qldacnttt/commit/c58ecce) |
| **QC-05** | `2026-12-23` | Đồng bộ Tổng quan mục tiêu (`1.2`) & Đặc tả nghiệp vụ (`2.2`) sang `CR-03` | `tuankhanh594` | `ahnhtu22`, `iam-mia` | Kiểm tra khớp 100% khung 10 tuần, chuyển đổi sang Mobile App React Native/Expo, PostgreSQL 15, Cloud AI/ML (Colab/Kaggle) và giữ nguyên mục tiêu SMART `MT1`–`MT6`. | **Pass** | [Issue #2](https://github.com/iam-mia/project-qldacnttt/issues/2), [Issue #8](https://github.com/iam-mia/project-qldacnttt/issues/8) · Commit [`ab3fc14`](https://github.com/iam-mia/project-qldacnttt/commit/ab3fc14), [`63ae5a1`](https://github.com/iam-mia/project-qldacnttt/commit/63ae5a1) |
| **QC-06** | `2026-12-23` | Rà soát chéo số học CPM 22 gói, mạng PDM Mermaid & Gantt Baseline (Task 04) | `tuankhanh594`, `XuanMinh833`, `HuyHoang5906` | `ahnhtu22` | Kiểm chứng độc lập 22/22 dòng thoả `EF=ES+D`, `LS=LF-D`, `0<=FF<=TF` (`0` lỗi); `D_CP = 69 ngày`, `Z = +0.19`; cú pháp Mermaid (`flowchart LR`, `gantt`) không lỗi; lập Checklist `S01–S15`. | **Pass** | [Issue #13](https://github.com/iam-mia/project-qldacnttt/issues/13), [Issue #14](https://github.com/iam-mia/project-qldacnttt/issues/14) · Commit [`981fb71`](https://github.com/iam-mia/project-qldacnttt/commit/981fb71), [`b112920`](https://github.com/iam-mia/project-qldacnttt/commit/b112920), [`79295ed`](https://github.com/iam-mia/project-qldacnttt/commit/79295ed) |
| **QC-07** | `2026-12-25` | Đồng bộ GitHub Project #8, nhãn `critical-path` & cấu hình thiết bị 5/5 TV | `iam-mia` | `ahnhtu22` | Xác nhận đủ 22 Issues cập nhật `Start/Target Date` khớp Baseline 69 ngày, gắn đủ 15 nhãn `critical-path`, có ảnh `roadmap_baseline.png` và đủ cấu hình laptop/mobile 5/5 thành viên. | **Pass** | [Project #8](https://github.com/users/iam-mia/projects/8) · Commit [`e357ef4`](https://github.com/iam-mia/project-qldacnttt/commit/e357ef4) |
| **QC-08** | `2026-12-30` | Review Project Charter, khoá 3 Baseline & khởi tạo `M_FINAL` (`#24`–`#32`) | `iam-mia` | `ahnhtu22` | Số liệu Scope (22 gói), Resource (`338.00h`, `72.22%–84.44%`), Schedule (`69 ngày`, `Z = +0.19`) và danh sách 9 Issue `M_FINAL` nhất quán 100% với hồ sơ Task 01–04. | **Pass** | [Issue #24](https://github.com/iam-mia/project-qldacnttt/issues/24) · Commit [`b84abf0`](https://github.com/iam-mia/project-qldacnttt/commit/b84abf0) |

---

## PHẦN 2 — QUẢN LÝ TRUYỀN THÔNG VÀ CÁC BÊN LIÊN QUAN (CHƯƠNG 8)

### 2.1. Phân Tích Độ Phức Tạp Kênh Giao Tiếp

Số lượng kênh giao tiếp tiềm năng trong dự án được xác định theo công thức chuẩn PMBOK:

$$K = \frac{n(n - 1)}{2}$$

- **Trường hợp 1 — Nội bộ nhóm thực hiện ($n = 5$ thành viên: PM, BA, TL, Dev, QA):**
  $$K_{\text{nội bộ}} = \frac{5 \times (5 - 1)}{2} = \frac{5 \times 4}{2} = \mathbf{10\text{ kênh giao tiếp}}$$
- **Trường hợp 2 — Mở rộng tính thêm Giảng viên hướng dẫn ($n = 6$: 5 thành viên + ThS. Đỗ Oanh Cường):**
  $$K_{\text{mở rộng}} = \frac{6 \times (6 - 1)}{2} = \frac{6 \times 5}{2} = \mathbf{15\text{ kênh giao tiếp}}$$

> **Ý nghĩa quản trị:** Khi thêm chỉ 01 bên liên quan (GVHD), số kênh giao tiếp tăng thêm **5 kênh** (từ 10 lên 15 kênh, tăng `50%`). Nếu cộng thêm `>= 10` người dùng thử nghiệm ở Tuần 7–8 ($n \ge 16 \implies K \ge 120$ kênh), giao tiếp tự phát sẽ gây nhiễu thông tin và thất lạc yêu cầu. Do đó nhóm áp dụng cơ chế **tập trung đầu mối (Hub-and-Spoke)**:
> 1. **PM (`iam-mia`)** là đầu mối chính báo cáo và xin phê duyệt CR từ **GVHD**.
> 2. **BA (`tuankhanh594`) & QA (`ahnhtu22`)** là đầu mối duy nhất tuyển chọn, hướng dẫn và tổng hợp phản hồi từ **`>= 10` người dùng thử nghiệm**.
> 3. Mọi quyết định kỹ thuật, lỗi kiểm thử và thay đổi tiến độ phải được ghi vết công khai tại **GitHub Issues / Project #8** thay vì chỉ nhắn tin cá nhân.

---

### 2.2. Sổ Đăng Ký Các Bên Liên Quan (Stakeholder Register) & Ma Trận Power / Interest

| Mã | Bên liên quan | Vai trò trong dự án | Kỳ vọng / Mối quan tâm chính | Quyền lực (*Power*) | Quan tâm (*Interest*) | Chiến lược quản trị (Power/Interest) |
| :-: | :--- | :--- | :--- | :-: | :-: | :--- |
| **SH-01** | **ThS. Đỗ Oanh Cường** | Giảng viên hướng dẫn (GVHD) & Người nghiệm thu | Dự án tuân thủ quy trình QLDA CNTT, 3 Baseline nhất quán, sản phẩm có giá trị thực nghiệm NCKH, nộp đúng hạn `12/02/2027`. | **Cao** | **Cao** | **Manage Closely** *(Quản lý chặt)*: Báo cáo tiến độ theo mốc Milestone, trình duyệt ngay khi có CR lớn (Mức 3). |
| **SH-02** | **Phùng Minh Anh** (`iam-mia`) | Quản lý dự án (PM) | Kiểm soát 15 gói đường găng (`D_CP = 69 ngày`), giữ 5/5 thành viên không quá tải, hoàn thiện hồ sơ & slide bảo vệ. | **Cao** | **Cao** | **Manage Closely**: Chủ trì họp tuần, điều phối rủi ro `#30`–`#32` và quản trị GitHub Project #8. |
| **SH-03** | **Đặng Xuân Minh** (`XuanMinh833`) | Kiến trúc sư & Tech Lead (TL) | Kiến trúc 3 lớp ổn định, huấn luyện AI/ML mượt trên Colab/Kaggle GPU (không quá tải laptop 4 GB RAM), đúng chuẩn kỹ thuật. | **Cao** | **Cao** | **Manage Closely**: Đồng quyết định giải pháp kỹ thuật, kiểm duyệt API Contract và làm Backup Mobile. |
| **SH-04** | **Vũ Tuấn Khanh** (`tuankhanh594`) | Phân tích nghiệp vụ (BA) | Đặc tả rõ 5 luồng nghiệp vụ, thu thập & làm sạch `3.000–5.000` ảnh Kaggle hợp pháp, tuyển đủ `>= 10` người thử nghiệm. | **Trung bình** | **Cao** | **Keep Informed / Phối hợp chặt**: Cập nhật sát lịch thi Tuần 4 (`26/12`, `29/12`), phối hợp QA trong thực nghiệm & HSMT. |
| **SH-05** | **Vũ Huy Hoàng** (`HuyHoang5906`) | Lập trình viên chính (Dev) | API Contract ổn định, xây dựng Mobile App React Native/Expo chạy mượt trên máy thật, kiểm soát gói rủi ro cao `3.3`. | **Trung bình** | **Cao** | **Keep Informed / Phối hợp chặt**: Pair Work trực tiếp với Tech Lead ở `3.2`/`3.3`, nhận phản hồi bug kịp thời từ QA. |
| **SH-06** | **Trần Thị Anh Thư** (`ahnhtu22`) | Đảm bảo chất lượng (QA) | Bảo vệ cổng chất lượng (`DoD`, ISO/IEC 25010), kiểm thử sớm trên Expo Go (`Android/iOS`), đảm bảo `0` lỗi nghiêm trọng & biên bản đầy đủ. | **Trung bình** | **Cao** | **Keep Informed / Phối hợp chặt**: Tham gia review từ sớm, theo dõi trạng thái lỗi và xác nhận `In Review → Done`. |
| **SH-07** | **Người dùng thử nghiệm** (`>= 10` sinh viên / người đi làm trẻ) | Người dùng cuối tham gia thực nghiệm (`SP4`) | App dễ dùng, gợi ý nhanh `<= 3s`, trải nghiệm thuận tiện không tốn nhiều thời gian, đảm bảo ẩn danh & bảo mật ảnh cá nhân. | **Thấp – Trung bình** | **Trung bình** | **Keep Informed**: Hướng dẫn rõ bằng kịch bản/Google Forms, nhắc lịch qua Zalo, cam kết ẩn danh bằng mã `Uxx`. |

**Tóm tắt Ma trận Power / Interest:**
- **Power Cao – Interest Cao (*Manage Closely*):** GVHD (ThS. Đỗ Oanh Cường), PM, Tech Lead.
- **Power Trung bình – Interest Cao (*Keep Informed & Collaborate*):** BA, Dev, QA.
- **Power Thấp/Trung bình – Interest Trung bình (*Keep Informed*):** Nhóm `>= 10` người dùng thử nghiệm.
- **Power Thấp – Interest Thấp (*Monitor*):** Nhà cung cấp dịch vụ Free Tier (OpenWeatherMap, Supabase, Render, Google Colab/Kaggle) — chỉ theo dõi hạn mức quota để kích hoạt fallback khi cần.

---

### 2.3. Ma Trận Truyền Thông (Communication Matrix)

| STT | Hạng mục / Nội dung truyền thông | Người gửi | Người nhận | Kênh giao tiếp chính | Tần suất | Đầu ra & Nơi lưu vết |
| :-: | :--- | :--- | :--- | :--- | :---: | :--- |
| **1** | **Cập nhật tiến độ task, lỗi & review chéo** | Cả 5 thành viên | Cả nhóm (5 TV) | **GitHub Issues & Project #8** (`@mention`, Labels) | Liên tục (hằng ngày / theo commit) | Trạng thái cột Board (`Todo → In Progress → In Review → Done`), lịch sử bình luận Issue. |
| **2** | **Họp định kỳ tuần (Weekly Sync)** | PM (`iam-mia`) chủ trì; QA (`ahnhtu22`) ghi biên bản | Cả nhóm (5 TV) | **Discord** (họp trực tuyến 30–45 phút) + nhắc lịch **Zalo nhóm** | **1 lần / tuần** (Chủ nhật hoặc đầu tuần) | Biên bản họp lưu tại thư mục tài liệu nhóm & cập nhật hành động lên Issues. |
| **3** | **Trao đổi nhanh, cảnh báo vướng mắc / rủi ro** | Thành viên gặp vướng mắc | PM, Tech Lead & người liên quan | **Zalo nhóm `nhom07-66httt1`** (phản hồi `<= 4h` trong ngày) | Khi phát sinh | Chốt giải pháp nhanh; nếu ảnh hưởng đường găng phải mở/cập nhật Issue `[RISK]` (`#30`–`#32`). |
| **4** | **Báo cáo tiến độ mốc & Xin duyệt CR lớn** | PM (`iam-mia`) đại diện nhóm | **GVHD** (ThS. Đỗ Oanh Cường) | **Trên lớp / Email / GitHub PR & Issues** | Theo từng Milestone (Tuần 1, 3, 6, 8, 10) hoặc khi có CR Mức 3 | Nhận xét GVHD, xác nhận nghiệm thu Task/CR trong `05_kiem_soat_thay_doi_pham_vi.md`. |
| **5** | **Phiên kỹ thuật Pair Work (API Contract / Mock / Debug)** | Tech Lead (`XuanMinh833`), Dev (`HuyHoang5906`) | TL, Dev, QA | **Discord (share màn hình)** + **GitHub Commits/Issues** | 2 lần/tuần (trong giai đoạn `3.2`, `3.3`, `4.1`) | Swagger `/docs`, JSON mẫu, ghi chú fix bug trên `#13`, `#14`, `#16`. |
| **6** | **Tuyển mẫu, hướng dẫn & thu thập phản hồi thực nghiệm** | BA (`tuankhanh594`), QA (`ahnhtu22`) | `>= 10` người dùng thử nghiệm | **Zalo cá nhân / Google Forms / Trực tiếp** | Theo mốc D1–D4 (Tuần 7–8) | Phiếu đồng ý ẩn danh (`Uxx`), số đo bấm giờ, file CSV phân tích `MT3`–`MT5`. |

---

### 2.4. Hai Biên Bản Họp Định Kỳ Thực Tế (Từ Ngày 28/12/2026 Trở Đi)

#### Biên bản họp số 01 — Họp định kỳ đầu Tuần 4 & Khởi động Đồ án Cuối kỳ

- **Thời gian:** `20:00 – 20:45`, Thứ Hai, ngày **28/12/2026**
- **Hình thức:** Họp trực tuyến qua **Discord** (nhắc lịch & gửi tổng kết qua Zalo nhóm `nhom07-66httt1`)
- **Thành phần tham dự (5/5):** Phùng Minh Anh (PM – Chủ trì), Vũ Tuấn Khanh (BA), Đặng Xuân Minh (TL), Vũ Huy Hoàng (Dev), Trần Thị Anh Thư (QA – Thư ký)
- **Mục tiêu buổi họp:** Đánh giá hoàn tất Task 04, kiểm tra tiến độ đường găng `3.2`–`3.3` giữa Tuần 4 (trùng lịch thi của BA) và phân công khởi tạo gói Đồ án Cuối kỳ (`M_FINAL`).

**1. Công việc đã hoàn thành:**
- **PM (`iam-mia`):** Đã đồng bộ đủ 22 Issues, 5 Milestones, 15 nhãn `critical-path` lên GitHub Project #8, bổ sung `roadmap_baseline.png`, hoàn thiện cấu hình thiết bị PM và chốt Checklist `S13–S15` (commit `e357ef4`, ngày `25/12/2026`).
- **QA (`ahnhtu22`):** Hoàn tất rà soát chéo số học CPM (`D_CP = 69 ngày`, `Z = +0.19`), lập Checklist `S01–S15` và điền cấu hình thiết bị QA (commit `79295ed`).
- **TL (`XuanMinh833`) & Dev (`HuyHoang5906`):** Đã chốt đặc tả ERD/API (`#9`) và bộ luật Hybrid (`#10`), đang triển khai gói `3.2` (huấn luyện AI/ML trên Colab GPU & dựng khung FastAPI) và bắt đầu gói `3.3` (Mobile App React Native/Expo từ `26/12`).

**2. Vướng mắc & Rủi ro ghi nhận:**
- **Lịch thi cuối kỳ của BA (Tuần 4):** Vũ Tuấn Khanh có lịch thi ngày `26/12` và `29/12` nên quỹ giờ Tuần 4 giảm còn `5.89h` (đã dự trù trong Task 04).
- **Rủi ro kỹ thuật `3.2` & `3.3`:** Google Colab Free có nguy cơ ngắt phiên khi huấn luyện `MobileNetV3` (`#31`); Mobile App cần sớm thống nhất schema trường `image_url` để tránh lỗi khi upload ảnh lên Supabase Storage/Cloudinary (`#30`).
- **Nghỉ Tết Dương lịch (`01/01/2027`) & Tết Nguyên đán (Tuần 9–10):** Cần lập sẵn Issue theo dõi rủi ro lịch nghỉ (`#32`) để tránh trượt mốc tích hợp `3.4` (`08/01/2027`).

**3. Phân công công việc tiếp theo & Deadline:**

| Thành viên | Nhiệm vụ cụ thể | Issue liên quan | Deadline |
| :--- | :--- | :---: | :---: |
| **PM (`iam-mia`)** | Tạo Milestone `M_FINAL`, 3 nhãn mới (`final-project`, `risk:high`, `quality-gate`), mở 9 Issue (`#24`–`#32`), soạn Tệp `01_tong_hop_du_an_va_baseline.md` | `#24`, `#30`–`#32` | `30/12/2026` |
| **TL (`XuanMinh833`)** | Lưu checkpoint mô hình trên Google Drive/Kaggle sau mỗi epoch (`3.2`); chuẩn bị khung dự toán `BAC` & 6 chỉ số EVM cho Tệp `02_` | `#13`, `#25`, `#31` | `02/01/2027` (`#13`)<br>`05/01/2027` (`#25`) |
| **Dev (`HuyHoang5906`)** | Hoàn thiện màn hình Tủ đồ & Mock Data API Contract cho `3.3`, kiểm thử chạy trên Expo Go Android (`iQOO Z9 Turbo`) | `#14`, `#30` | `02/01/2027` (bản lõi) |
| **QA (`ahnhtu22`)** | Chuẩn bị khung Tệp `03_chat_luong_va_truyen_thong.md` (ISO/IEC 25010, DoD, bảng review mẫu & biên bản họp) | `#26` | `30/12/2026` |
| **BA (`tuankhanh594`)** | Hoàn thành thi ngày `29/12`, sau đó rà soát lại danh mục tiêu chí chuẩn bị cho Hồ sơ mời thầu (HSMT) rút gọn | `#27` | `05/01/2027` |

**Xác nhận:** Chủ trì: *Phùng Minh Anh (PM)* · Thư ký: *Trần Thị Anh Thư (QA)*.

---

#### Biên bản họp số 02 — Họp rà soát tiến độ Đồ án Cuối kỳ (`M_FINAL`) & Kiểm tra cổng chất lượng

- **Thời gian:** `19:30 – 20:15`, Thứ Tư, ngày **30/12/2026**
- **Hình thức:** Họp trực tuyến qua **Discord** (lưu tổng kết lên Zalo nhóm & đối chiếu trên GitHub Project #8)
- **Thành phần tham dự (5/5):** Phùng Minh Anh (PM – Chủ trì), Vũ Tuấn Khanh (BA), Đặng Xuân Minh (TL), Vũ Huy Hoàng (Dev), Trần Thị Anh Thư (QA – Thư ký)
- **Mục tiêu buổi họp:** Review nghiệm thu Tệp `01_` (`#24`), rà soát tiến độ các tệp Đồ án Cuối kỳ (`#25`, `#26`, `#27`) trước kỳ nghỉ Tết Dương lịch `01/01/2027` và kiểm tra tiến độ nhánh đường găng `3.2`/`3.3`.

**1. Công việc đã hoàn thành:**
- **PM (`iam-mia`):** Đã tạo Milestone `M_FINAL`, mở đủ 9 Issue (`#24`–`#32`), hoàn thành và push Tệp `01_tong_hop_du_an_va_baseline.md` khoá 3 Baseline (commit `b84abf0`, ngày `30/12/2026`).
- **QA (`ahnhtu22`):** Đã review chéo Tệp `01_` (kết quả **Pass** — ghi nhận tại `QC-08`) và hoàn thiện dự thảo Tệp `03_chat_luong_va_truyen_thong.md` (5 chỉ tiêu ISO/IEC 25010, DoD 5 điều kiện, 8 dòng QC Review, kênh truyền thông $K = 10$ / $K = 15$, Stakeholder Register, Communication Matrix & 2 biên bản họp).
- **BA (`tuankhanh594`):** Đã thi xong môn ngày `29/12`, quay lại công suất bình thường (`8.25h/tuần`) để bắt đầu Tệp `04_` (`#27`).
- **TL (`XuanMinh833`) & Dev (`HuyHoang5906`):** Đã thống nhất cấu trúc JSON trả về `image_url` giữa FastAPI và React Native/Expo, giảm nguy cơ trễ gói `3.3` như kịch bản giả lập ở Task 04.

**2. Vướng mắc & Rủi ro cần theo dõi:**
- **Đồng bộ số liệu ngân sách `BAC` giữa Tệp `01_` và Tệp `02_`:** Tệp `01_` đã chốt tham chiếu `BAC = 70.312.000 VNĐ` (đơn giá `150k–250k/h` + dự phòng `10%` theo khung CSE392); Tech Lead cần đảm bảo toàn bộ bảng `PV`, `EV`, `AC`, `CPI`, `SPI` trong Tệp `02_` khớp tuyệt đối con số này.
- **Lịch nghỉ Tết Dương lịch (`01/01/2027`):** Nhóm thống nhất không để dồn việc sát ngày `02/01`; các tài liệu ưu tiên commit/push sớm để QA kiểm tra chéo kịp thời.

**3. Phân công công việc tiếp theo & Deadline:**

| Thành viên | Nhiệm vụ cụ thể | Issue liên quan | Deadline |
| :--- | :--- | :---: | :---: |
| **QA (`ahnhtu22`)** | Hoàn tất kiểm tra cú pháp, commit & push `03_chat_luong_va_truyen_thong.md` (`Closes #26`); chuẩn bị test sớm bản dựng Expo Go trên `iPhone 15` | `#26`, `#14` | `30/12/2026` (`#26`)<br>`05/01/2027` (test `#14`) |
| **TL (`XuanMinh833`)** | Hoàn thiện & push `02_chi_phi_evm_va_rui_ro.md` (BAC `70.312.000 VNĐ`, 6 chỉ số EVM, Risk Register >= 8 rủi ro) và chốt xong gói `3.2` | `#25`, `#13` | `02/01/2027` (`#13`)<br>`06/01/2027` (`#25`) |
| **BA (`tuankhanh594`)** | Soạn & push `04_mua_sam_va_cham_thau.md` (HSMT rút gọn & chấm thầu 3 nhà thầu theo tiêu chí kỹ thuật/giá) | `#27` | `10/01/2027` |
| **Dev (`HuyHoang5906`)** | Tiếp tục hoàn thiện các màn hình Mobile lõi (`3.3`) ghép API thật từ FastAPI; chuẩn bị khung `05_danh_gia_dong_du_an.md` (`Plan vs Actual`) | `#14`, `#28` | `09/01/2027` (`#14`)<br>`25/01/2027` (`#28`) |
| **PM (`iam-mia`)** | Kiểm tra trạng thái 3 Issue rủi ro (`#30`–`#32`) hàng tuần, cập nhật cột Board Project #8 sau mỗi đợt `DoD` pass | `#24`, `#29`, `#32` | Hàng tuần (Chủ nhật) |

**Xác nhận:** Chủ trì: *Phùng Minh Anh (PM)* · Thư ký: *Trần Thị Anh Thư (QA)*.
