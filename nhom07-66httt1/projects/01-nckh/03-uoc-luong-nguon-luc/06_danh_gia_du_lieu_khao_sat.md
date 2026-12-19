# 06. Đánh Giá Tính Khả Thi Dữ Liệu Khảo Sát Và Thực Nghiệm Người Dùng

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người phụ trách tệp:** Vũ Tuấn Khanh (BA – STT 2, GitHub `tuankhanh594`) · **Phiên bản:** 1.1 (đồng bộ **CR-02**: 08 tuần / 280.00h) · **Ngày:** 19/12/2026  
> **Đầu vào đối chiếu:** `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2 – phân bổ BA + QA cho `4.4`, `5.1`; Mục 3 – đánh giá khả thi), `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1 – hạng mục *Data*), `01_tong_quan_va_muc_tieu.md` (`MT3`–`MT5`), `02_tuyen_bo_pham_vi.md` (tiêu chí nghiệm thu `SP4`).  
> **Issue liên quan:** `#7` (Task 02–03), `#8` (`2.2`), `#19` (`4.4`), `#20` (`5.1`).

---

## 1. Mục Đích Và Phạm Vi Đánh Giá

Giả định `A2` tại `02_tuyen_bo_pham_vi.md` cho rằng nhóm huy động được tối thiểu 10 người dùng thử mà không phát sinh chi phí. Tệp này kiểm tra lại giả định đó ở mức chi tiết hơn, vì `MT3`, `MT4`, `MT5` và sản phẩm `SP4` phụ thuộc hoàn toàn vào dữ liệu người dùng thật. Phạm vi gồm:

1. Nguồn tuyển và quy mô mẫu thử (`>= 10` người dùng hợp lệ).
2. Bảng hỏi baseline (gói `2.2` / `#8`) dùng làm mốc "trước khi dùng hệ thống".
3. Cách đo, công thức và điều kiện dữ liệu cho `MT3`, `MT4`, `MT5`.
4. Rủi ro về mẫu thử, dữ liệu và phương án dự phòng.
5. Kết luận khả thi và các việc cần chốt với nhóm.

---

## 2. Khả Thi Về Mẫu Thử (`>= 10` Người Dùng)

### 2.1. Tiêu chí người tham gia

| Tiêu chí | Yêu cầu | Lý do |
| :--- | :--- | :--- |
| Đối tượng | Sinh viên hoặc người đi làm trẻ (18–30 tuổi), tự chọn trang phục hằng ngày | Đúng nhóm người dùng mục tiêu tại `01_tong_quan_va_muc_tieu.md`. |
| Thiết bị | Có điện thoại hoặc laptop mở được trình duyệt | Prototype Web responsive chạy `localhost` / mạng LAN khi thực nghiệm. |
| Tủ đồ | Sẵn sàng nhập `>= 20` món đồ của chính mình | Điều kiện để đo `MT5` và đồng bộ `MT1`. |
| Thời gian | Tham gia đủ **3 buổi** (baseline, hướng dẫn, phiên đo sau) | Đảm bảo có cặp dữ liệu trước–sau cho `MT3`. |
| Đồng ý | Ký phiếu đồng ý tham gia (Google Forms), được ẩn danh bằng mã `U01`, `U02`, … | Không lưu họ tên, SĐT, ảnh khuôn mặt trong dữ liệu phân tích. |
| Loại trừ | Thành viên nhóm 07 | Tránh sai lệch do người làm hệ thống tự đánh giá. |

### 2.2. Quy mô tuyển dự kiến

| Hạng mục | Số lượng | Ghi chú |
| :--- | :-: | :--- |
| Số người dùng hợp lệ tối thiểu (`SP4`) | **10** | Ngưỡng bắt buộc theo `MT3` và tiêu chí nghiệm thu. |
| Tỷ lệ bỏ cuộc / dữ liệu lỗi dự phòng | 30% | Ước lượng thận trọng cho đợt thực nghiệm ngắn, có thể trùng lịch ôn thi. |
| **Số người cần tuyển** | **14** | `10 / (1 - 0.3) ≈ 14.3` → tuyển 14, danh sách chờ thêm 3 người. |
| Nguồn tuyển | Mỗi thành viên giới thiệu 3 người (5 × 3 = 15) | Bạn cùng lớp 66HTTT1, cùng khoa, bạn cùng phòng trọ, người thân đi làm. |

### 2.3. Lịch thu thập dữ liệu (khớp mốc Milestone trên Project #8)

| Mốc | Thời gian | Hoạt động | Issue | Người thực hiện |
| :-: | :-: | :--- | :-: | :--- |
| D1 | Tuần 2–3 (`2026-12-12` → `2026-12-25`) | Hoàn thiện bảng hỏi baseline, phiếu đồng ý, kịch bản buổi thử; chạy thử form với 2 bạn ngoài nhóm; chốt danh sách 14 người + 3 dự bị | `#8` | BA (chính), QA (soát) |
| D2 | Tuần 4–5 (`2026-12-26` → `2027-01-08`) | Phát bảng hỏi baseline, đo baseline có bấm giờ (Mục 4.1) | `#8`, `#19` | BA, cả nhóm giới thiệu người |
| D3 | Đầu Tuần 6 (`2027-01-09` → `2027-01-11`) | Pilot 2 người trên bản Prototype sau `#15`; sửa kịch bản/ghi log nếu lỗi | `#19` | BA + QA, Dev hỗ trợ |
| D4 | Tuần 6–7 (`2027-01-12` → `2027-01-22`) | Nhập tủ đồ, dùng hệ thống `>= 3` lượt chọn đồ / người, đánh giá Thích/Không thích | `#19` | BA (12.00h) + QA (4.00h), gồm cả D3 |
| D5 | Tuần 8 (`2027-01-23` → `2027-01-29`) | Làm sạch, xuất CSV, tính `MT3`–`MT5`, vẽ biểu đồ | `#20` | BA (8.00h) + QA (4.00h) |

---

## 3. Bảng Hỏi Baseline (Gói `2.2` / Issue `#8`)

Hình thức: **Google Forms**, 12 câu, làm trong `<= 5` phút, không thu thập thông tin định danh. Mỗi người điền mã tham gia `Uxx` do BA cấp.

| STT | Câu hỏi | Kiểu trả lời | Dùng cho |
| :-: | :--- | :--- | :--- |
| Q1 | Mã người tham gia | Văn bản ngắn (`U01`–`U17`) | Ghép dữ liệu trước–sau |
| Q2 | Nhóm đối tượng | Sinh viên / Người đi làm / Khác | Mô tả mẫu |
| Q3 | Số món quần áo thường mặc (ước lượng) | `< 20` / `20–40` / `41–60` / `> 60` | Kiểm tra điều kiện `MT5` |
| Q4 | Số ngày tự chọn trang phục trong tuần | 0–7 | Mô tả thói quen |
| Q5 | Thời gian **tự ước lượng** để chọn trang phục đi học/đi làm một buổi sáng | Số phút | Đối chiếu với số đo bấm giờ (`MT3`) |
| Q6 | Thời gian tự ước lượng khi chọn đồ cho dịp đặc biệt (tiệc, phỏng vấn) | Số phút | Mô tả bối cảnh dịp |
| Q7 | Mức độ khó khăn khi chọn trang phục | Likert 1–5 | Mô tả vấn đề, so sánh định tính |
| Q8 | Có xem thời tiết trước khi chọn đồ không | Luôn / Thỉnh thoảng / Không | Liên hệ `MT2` |
| Q9 | Tần suất mặc lặp lại cùng một bộ trong tuần | Likert 1–5 | Đối chiếu `MT5` |
| Q10 | Ước lượng tỷ lệ món đồ hầu như không mặc tới | `< 20%` / `20–40%` / `41–60%` / `> 60%` | Đối chiếu `MT5` |
| Q11 | Đã từng dùng ứng dụng quản lý tủ đồ / gợi ý phối đồ chưa | Có / Chưa | Mô tả mẫu, phân tích hạn chế |
| Q12 | Đồng ý tham gia thử nghiệm 3 buổi và cho phép dùng dữ liệu ẩn danh | Có / Không | Điều kiện bắt buộc |

> **Ghi chú:** Q5 là số liệu tự khai nên có sai số nhớ lại. Vì vậy `MT3` không lấy Q5 làm mốc chính mà dùng **số đo bấm giờ** ở Mục 4.1; Q5 chỉ dùng để đối chiếu và nêu trong phần hạn chế.

---

## 4. Cách Đo `MT3`, `MT4`, `MT5`

### 4.1. `MT3` – Rút ngắn thời gian lựa chọn (mục tiêu giảm `>= 30%`)

- **Thiết kế:** So sánh trước–sau trên cùng một người (*within-subject*), cùng loại dịp (đi học/đi làm thường ngày).
- **Đo trước (baseline):** Người tham gia chọn một bộ trang phục từ tủ đồ thật như thường ngày; BA/QA bấm giờ từ lúc bắt đầu xem tủ đồ tới lúc chốt bộ đồ. Đo **2 lần** ở 2 ngày khác nhau, lấy trung bình → `T_truoc`.
- **Đo sau:** Trên Prototype Web, hệ thống ghi log thời điểm mở màn hình gợi ý và thời điểm người dùng bấm chọn bộ phối. Đo **>= 3 lượt**, lấy trung bình → `T_sau`. Thời gian nhập tủ đồ ban đầu **không** tính vào `T_sau` (chi phí một lần, báo cáo riêng).
- **Công thức:**

$$\text{Giảm}_i (\%) = \frac{T_{truoc,i} - T_{sau,i}}{T_{truoc,i}} \times 100\%, \qquad \text{MT3} = \text{trung bình Giảm}_i \text{ trên } n \ge 10$$

- **Báo cáo kèm:** trung vị, min–max và số người đạt `>= 30%`. Với `n` khoảng 10–14, nhóm trình bày kết quả như nghiên cứu thăm dò; có thể bổ sung kiểm định Wilcoxon cặp đôi nhưng không dùng làm tiêu chí đạt/không đạt.

### 4.2. `MT4` – Mức độ phù hợp của gợi ý (mục tiêu `>= 70%`)

- **Nguồn dữ liệu:** Nút Thích / Không thích trên từng bộ phối (luồng phản hồi của gói `4.1` / `#16`).
- **Quy mô tối thiểu:** mỗi người đánh giá `>= 5` bộ phối → `>= 50` lượt để kết quả ổn định hơn.
- **Công thức:**

$$\text{MT4} = \frac{\text{Số lượt "Thích"}}{\text{Tổng số lượt đánh giá}} \times 100\%$$

- **Kiểm tra lệch mẫu:** tính thêm tỷ lệ Thích theo từng người; nếu một người chiếm `> 25%` tổng lượt đánh giá thì báo cáo thêm tỷ lệ trung bình theo người.

### 4.3. `MT5` – Tận dụng tủ đồ (mục tiêu `>= 60%`)

- **Điều kiện:** mỗi người dùng thử có `>= 20` món đồ trong hệ thống (đồng bộ `MT1`).
- **Nguồn dữ liệu:** bảng lịch sử gợi ý (mỗi lần API trả về bộ phối, ghi lại `item_id` của từng món).
- **Công thức (theo từng người rồi lấy trung bình):**

$$\text{MT5}_i = \frac{\text{Số món khác nhau được gợi ý} \ge 1 \text{ lần}}{\text{Tổng số món trong tủ đồ của người } i} \times 100\%$$

- **Lưu ý:** số món được gợi ý phụ thuộc số lượt gọi gợi ý. Nhóm chốt cùng một số lượt gọi cho mọi người (`>= 5` lượt, mỗi lượt `>= 3` bộ phối) để so sánh công bằng.
- **Mẫu số của `MT5`:** bảng `outfits` trong thiết kế `#9` chỉ có 4 vị trí (áo, quần/váy, áo khoác, giày), nên món loại `accessory` không bao giờ được gợi ý. Đề xuất **không tính phụ kiện** vào tổng số món, cần QA và Tech Lead xác nhận.

### 4.4. Yêu cầu dữ liệu gửi Dev và Tech Lead

Để đo tự động `MT3`–`MT5`, Prototype cần ghi log tối thiểu các trường sau (đề xuất bổ sung vào phạm vi `#13` / `#16`, không phát sinh hạng mục ngoài phạm vi):

| Bảng / Sự kiện | Trường bắt buộc | Phục vụ |
| :--- | :--- | :--- |
| `suggestion_session` | `participant_code`, `session_id`, `opened_at`, `chosen_at`, `chosen_outfit_id`, `occasion` | `MT3` |
| `suggestion_item` | `session_id`, `outfit_id`, `item_id` | `MT5` |
| `feedback` | `participant_code`, `outfit_id`, `rating` (`like` / `dislike`), `created_at` | `MT4` |
| Xuất dữ liệu | Script / endpoint xuất CSV cho 3 bảng trên | `5.1` / `#20` |

**Đối chiếu với ERD/API đã nộp ở `#9`** (`docs/02_ke_hoach/01_kien_truc_erd_va_api.md`, 16/12/2026):

| Nhu cầu đo | Thiết kế `#9` hiện có | Kết luận |
| :--- | :--- | :--- |
| `MT4` – lượt đánh giá | `feedbacks.is_liked`, `feedbacks.created_at` | **Đủ** |
| `MT5` – món được gợi ý | `outfits.top_item_id`, `bottom_item_id`, `outerwear_item_id`, `shoes_item_id` | **Đủ**, nếu `outfits` chỉ lưu bộ phối đã trả về cho người dùng |
| `MT3` – thời gian chọn | Chưa có `opened_at`, `chosen_at`, `session_id` | **Thiếu**, cần bổ sung trước khi làm `#13` |
| Mã người tham gia | `users.name`, `users.email` (bắt buộc) | Nhập mã `Uxx` thay cho tên và email thật |
| Xuất CSV | Chưa có trong 10 endpoint | **Thiếu**, có thể làm bằng script |

---

## 5. Rủi Ro Mẫu Thử Và Phương Án Dự Phòng

| Mã | Rủi ro | Khả năng | Ảnh hưởng | Dấu hiệu nhận biết | Phương án phòng ngừa | Phương án dự phòng khi xảy ra | Người theo dõi |
| :-: | :--- | :-: | :-: | :--- | :--- | :--- | :--- |
| DR-01 | Không đủ `>= 10` người hoàn thành 3 buổi | Trung bình | Cao | Cuối D2 có `< 12` người điền baseline | Tuyển 14 người + 3 dự bị; nhắc lịch qua Zalo trước mỗi buổi | Gọi danh sách dự bị; gộp buổi hướng dẫn và phiên đo sau thành 1 buổi trực tiếp | BA |
| DR-02 | Đợt thực nghiệm Tuần 6–7 (`2027-01-09` → `2027-01-22`) trùng lịch ôn thi / thi cuối kỳ của người tham gia; đợt đo baseline có ngày nghỉ Tết Dương lịch (`2027-01-01`) | Cao | Trung bình | Người tham gia báo bận, xin đổi buổi | Hỏi lịch thi khi chốt danh sách; dồn phiên đo sau vào Tuần 6; cho phép làm online qua tunnel tạm | Kéo dài thu thập tối đa tới `2027-01-24` (đầu Tuần 8), báo PM để ghi Change Log nếu lệch mốc | BA, PM |
| DR-03 | Prototype chưa ổn định đúng lúc thực nghiệm (`#17`, `#18`, `#19` cùng Tuần 6–7) | Trung bình | Cao | Pilot D3 gặp lỗi Blocker / Critical | Pilot 2 người ngay sau `#15`; QA ưu tiên test luồng gợi ý + phản hồi trước | Dùng bản ổn định gần nhất (tag Git) cho thực nghiệm; lỗi còn lại ghi vào phần hạn chế | QA, Dev |
| DR-04 | Người dùng không nhập đủ `>= 20` món đồ | Cao | Cao (`MT5`) | Sau buổi hướng dẫn có người `< 20` món | Buổi hướng dẫn có BA ngồi cùng nhập; cho phép chụp nhanh, chỉ cần 5 thuộc tính | Cho chọn món tương tự từ tủ đồ mẫu (`>= 50` món, `#12`) và đánh dấu "có món tương đương"; báo cáo riêng nhóm này | BA |
| DR-05 | Baseline tự khai sai lệch, làm `MT3` bị phóng đại | Cao | Trung bình | Q5 chênh lớn so với số đo bấm giờ | Dùng số đo bấm giờ làm mốc chính (Mục 4.1) | Báo cáo cả hai cách tính; kết luận theo số đo bấm giờ | BA, QA |
| DR-06 | Thiên lệch thiện cảm: người quen đánh giá "Thích" để ủng hộ nhóm | Cao | Trung bình (`MT4`) | Tỷ lệ Thích gần 100% ở nhiều người | Hướng dẫn trung lập, nhấn mạnh cần đánh giá thật; ẩn danh; người hướng dẫn không đứng cạnh khi chấm | Báo cáo phân bố theo người; nêu rõ trong phần hạn chế | QA |
| DR-07 | Log thiếu trường hoặc mất dữ liệu (`chosen_at` rỗng, mất file SQLite) | Trung bình | Cao | Kiểm tra cuối mỗi ngày thấy bản ghi thiếu | Chốt danh sách trường ở Mục 4.4 với Dev/TL trước khi bắt đầu `#13` (`2026-12-26`); QA kiểm tra log ở pilot | Sao lưu CSV cuối mỗi ngày lên Google Drive nhóm; ghi tay thời gian bằng đồng hồ bấm giờ song song | QA, Dev |
| DR-08 | Lộ thông tin cá nhân (ảnh quần áo kèm mặt, tên thật) | Thấp | Cao | Ảnh có khuôn mặt, tên trong form | Chỉ dùng mã `Uxx`; hướng dẫn chụp riêng món đồ; không đưa ảnh vào repo | Xoá ảnh vi phạm, giữ lại thuộc tính; không đưa dữ liệu thô lên GitHub | BA |

---

## 6. Kết Luận Khả Thi

| Hạng mục | Đánh giá | Điều kiện để giữ mức khả thi |
| :--- | :-: | :--- |
| Mẫu `>= 10` người dùng | **Khả thi có điều kiện** | Chốt danh sách 14 + 3 dự bị trong Tuần 3; chạy xong phiên đo sau trước `2027-01-22`. |
| Bảng hỏi baseline (`#8`) | **Khả thi** | Chốt form trước `2026-12-25`, chạy thử với 2 người ngoài nhóm. |
| Đo `MT3` | **Khả thi có điều kiện** | Có số đo bấm giờ trước–sau và log `opened_at` / `chosen_at`. |
| Đo `MT4` | **Khả thi** | Luồng Thích / Không thích của `#16` hoạt động; `>= 50` lượt đánh giá. |
| Đo `MT5` | **Rủi ro cao nhất** | Người dùng nhập đủ `>= 20` món; lưu đủ bộ phối đã gợi ý trong `outfits`. |
| Nguồn lực BA + QA (`4.4`, `5.1`) | **Khả thi** | Giữ phân bổ `4.4`: BA `12.00h` + QA `4.00h`; `5.1`: BA `8.00h` + QA `4.00h` như `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2). |
| Chi phí | **0 VNĐ** | Google Forms, Google Drive, đồng hồ bấm giờ trên điện thoại. |

Kết luận: giả định `A2` được đánh giá là **khả thi có điều kiện**. Ba điều kiện quyết định là tuyển dư 40% người tham gia, chốt yêu cầu ghi log trước khi lập trình Backend (`2026-12-26`) và hoàn thành phiên đo trong Tuần 6–7.

### 6.1. Việc cần chốt với nhóm

| Việc | Người nhận | Hạn |
| :--- | :--- | :-: |
| Duyệt bảng hỏi 12 câu và phiếu đồng ý | PM (`iam-mia`), QA (`ahnhtu22`) | `2026-12-24` |
| Xác nhận ghi log các trường ở Mục 4.4 | TL (`XuanMinh833`), Dev (`HuyHoang5906`) | `2026-12-22` |
| Mỗi thành viên gửi 3 người tham gia | Cả nhóm | `2026-12-23` |
| Bổ sung DR-01 → DR-08 vào Sổ đăng ký rủi ro (`docs/03_giam_sat_rui_ro/`) | PM | `2026-12-25` |
