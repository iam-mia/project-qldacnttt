# 03. Đặc Tả Yêu Cầu Nghiệp Vụ (SRS Rút Gọn) – 05 Luồng Chính

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Gói công việc / Issue:** WBS `2.2` – GitHub Issue **`#8`** (Tuần 2–3 · `SP4`, `SP5`)  
> **Người phụ trách:** Vũ Tuấn Khanh (BA – `tuankhanh594`, STT 2) · **Phiên bản:** 1.0 (dự thảo theo `CR-03`, chờ QA soát và PM duyệt) · **Ngày:** 23/12/2026  
> **Tham chiếu:** `02_tuyen_bo_pham_vi.md` (Mục 3.1, 4.1), `01_kien_truc_erd_va_api.md` (`#9`), `02_dac_ta_bo_luat_va_scoring.md` (`#10`), `06_danh_gia_du_lieu_khao_sat.md`.

---

## 1. Mục Đích Và Phạm Vi

Tài liệu mô tả hệ thống phải làm gì ở 05 luồng chính của Prototype Mobile App, để Dev lập trình (`#13`, `#14`, `#16`) và QA viết Test Case (`#11`). Thiết kế bảng, API và công thức chấm điểm nằm ở hai tài liệu `#9` và `#10`, không lặp lại ở đây.

**Thay đổi so với bản 0.9:** chuyển từ Web sang Mobile App, SQLite sang PostgreSQL 15, lưu ảnh trên cloud, thêm bước AI gợi ý nhãn khi thêm món đồ. Tài liệu `#9` và `#10` chưa cập nhật theo `CR-03`, các chỗ lệch được ghi ở Mục 8.

**Tác nhân:**

| Tác nhân | Mô tả |
| :--- | :--- |
| **Người dùng** | Sinh viên hoặc người đi làm, tự nhập tủ đồ và nhận gợi ý |
| **Hệ thống** | Prototype Mobile App (React Native + Expo), Backend FastAPI, PostgreSQL 15 (Supabase), Supabase Storage/Cloudinary và Engine gợi ý Hybrid (Rule-based + AI/ML) |
| **Người điều phối thực nghiệm** | BA/QA: cấp mã `Uxx`, hướng dẫn người dùng thử, xuất dữ liệu. Không phải người dùng cuối |

**Ngoài phạm vi:** toàn bộ 08 hạng mục tại Mục 4.2 của `02_tuyen_bo_pham_vi.md`, trong đó có tách nền ảnh tự động, thử đồ ảo 3D/AR, mua sắm, mạng xã hội và định vị GPS. Hạng mục số 1 của mục đó (ứng dụng di động gốc) đang mâu thuẫn với `CR-03`, xem điểm mở O9.

---

## 2. Tổng Quan 05 Luồng

```mermaid
flowchart LR
    A[UC-01<br/>Hồ sơ và sở thích] --> B[UC-02<br/>Quản lý tủ đồ]
    B --> C[UC-03<br/>Nhận gợi ý]
    C --> D[UC-04<br/>Phản hồi và chọn mặc]
    D --> E[UC-05<br/>Lịch sử mặc]
    D -. điểm phản hồi, điểm phạt lặp .-> C
```

| Mã | Luồng | Mục tiêu | API (`#9`) | Bảng | Issue lập trình |
| :-: | :--- | :-: | :--- | :--- | :-: |
| UC-01 | Tạo/chọn hồ sơ và thiết lập sở thích | `MT2`, `MT4` | `GET/POST /api/users`, `PUT /api/users/{user_id}/preferences` | `users` | `#13`, `#14` |
| UC-02 | Quản lý tủ đồ số | `MT1` | `GET/POST /api/items`, `PUT/DELETE /api/items/{item_id}` | `clothing_items` | `#13`, `#14` |
| UC-03 | Chọn bối cảnh và nhận gợi ý | `MT2`, `MT3`, `MT5` | `GET /api/context/weather-presets`, `POST /api/recommendations` | `outfits` | `#13`, `#14` |
| UC-04 | Phản hồi và chọn mặc | `MT3`, `MT4` | `POST /api/feedbacks`, `POST /api/wear-history` | `feedbacks`, `wear_history` | `#16` |
| UC-05 | Xem lịch sử trang phục đã mặc | `MT5` | `GET /api/wear-history` | `wear_history` | `#16` |

---

## 3. Bộ Thuộc Tính Chuẩn Của Món Đồ

Năm thuộc tính đầu là bắt buộc. Giá trị lưu khớp với bảng `clothing_items` của `#9`, nhãn hiển thị dùng tiếng Việt.

| STT | Thuộc tính | Trường | Giá trị lưu → Nhãn hiển thị | Bắt buộc |
| :-: | :--- | :--- | :--- | :-: |
| 1 | Loại đồ | `category` | `top` → Áo; `bottom` → Quần/Váy; `outerwear` → Áo khoác; `shoes` → Giày; `accessory` → Phụ kiện | Có |
| 2 | Màu sắc | `color` | `white` Trắng, `black` Đen, `gray` Xám, `navy` Xanh navy, `blue` Xanh dương, `beige` Be, `brown` Nâu, `olive` Xanh rêu, `pastel` Pastel, `red` Đỏ | Có |
| 3 | Chất liệu | `material` | `cotton` Cotton, `linen` Lanh, `denim` Denim, `wool` Len, `polyester` Polyester, `leather` Da, `knit` Dệt kim | Có |
| 4 | Mùa / Nhiệt độ | `season_temp` | `hot` Nóng (`>= 28°C`); `mild` Ấm, mát nhẹ (`20–27°C`); `cool` Se lạnh (`14–19°C`); `cold` Lạnh (`< 14°C`); `all_season` Quanh năm | Có |
| 5 | Mức độ trang trọng | `formality` | `1` Ở nhà/Thể thao; `2` Thường ngày; `3` Đi học/Smart casual; `4` Công sở; `5` Sự kiện trang trọng | Có |
| 6 | Tên món đồ | `name` | Chuỗi tối đa 120 ký tự | Có |
| 7 | Ảnh | `image_url` | Tệp `.jpg` / `.webp`, `<= 2 MB`; lưu trên Supabase Storage/Cloudinary, CSDL chỉ giữ đường dẫn | Có |
| 8 | Phân loại chi tiết | `sub_category` | Ví dụ `t-shirt`, `shirt`, `jeans`, `blazer`, `sneaker` | Không |
| 9 | Đang sử dụng | `is_active` | Bật (mặc định) / Tắt khi đang giặt hoặc cất đi | Không |

Món có nhiều màu thì chọn **màu chiếm diện tích lớn nhất**. Quy tắc này cũng áp dụng khi gán nhãn `>= 50` món đồ mẫu ở `#12`.

---

## 4. Đặc Tả Chi Tiết 05 Luồng

### 4.1. UC-01 – Tạo/Chọn Hồ Sơ Và Thiết Lập Sở Thích

| Mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Hệ thống biết ai đang dùng và người đó thích gì |
| **Điều kiện vào** | Backend hoạt động |
| **Kích hoạt** | Người dùng mở ứng dụng hoặc bấm "Đổi hồ sơ" |
| **Điều kiện ra** | Có một hồ sơ đang được chọn; sở thích đã lưu trong `users` |

**Luồng chính:**
1. Hệ thống hiển thị danh sách hồ sơ có sẵn và nút "Tạo hồ sơ mới".
2. Người dùng chọn "Tạo hồ sơ mới", nhập tên hiển thị và email.
3. Người dùng chọn phong cách ưa thích: tối giản, thường ngày, smart casual, trang trọng, thể thao.
4. Người dùng chọn màu ưa thích và màu hạn chế.
5. Người dùng bấm "Lưu". Hệ thống lưu, đặt hồ sơ này làm hồ sơ đang dùng và chuyển sang UC-02.

**Luồng thay thế và ngoại lệ:**
- **1a.** Người dùng chọn hồ sơ có sẵn: hệ thống mở tủ đồ của hồ sơ đó.
- **3a.** Bỏ qua sở thích: vẫn lưu được; Engine không cộng hoặc trừ điểm sở thích.
- **5a.** Thiếu tên, thiếu email hoặc email đã tồn tại: báo lỗi tại đúng ô nhập, giữ dữ liệu đã nhập.

**Quy tắc nghiệp vụ:**
- **BR-01:** Một màu không được vừa là màu ưa thích vừa là màu hạn chế.
- **BR-02:** Trong đợt thực nghiệm, tên hiển thị là mã `Uxx` và email là dạng giả (ví dụ `u01@example.com`). Không nhập tên hoặc email thật.
- **BR-03:** Prototype chọn hồ sơ trực tiếp, không yêu cầu mật khẩu.

**Tiêu chí nghiệm thu:**
- [ ] Tạo được hồ sơ mới và thấy lại hồ sơ sau khi đóng và mở lại ứng dụng.
- [ ] Sửa sở thích thì lần gợi ý kế tiếp dùng sở thích mới.
- [ ] Không lưu được khi một màu nằm ở cả hai danh sách.

### 4.2. UC-02 – Quản Lý Tủ Đồ Số

| Mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Số hoá tủ đồ làm dữ liệu đầu vào cho gợi ý (`MT1`) |
| **Điều kiện vào** | Đã chọn hồ sơ (UC-01) |
| **Kích hoạt** | Người dùng mở màn hình "Tủ đồ" |
| **Điều kiện ra** | Danh sách món đồ trong `clothing_items` đúng với thao tác vừa làm |

**Luồng chính (thêm món đồ):**
1. Hệ thống hiển thị danh sách món đồ và tổng số món.
2. Người dùng bấm "Thêm món đồ", chọn ảnh từ thư viện hoặc chụp mới. Ứng dụng chuyển ảnh sang `.jpg` và nén trước khi tải lên.
3. Mô hình AI gợi ý sẵn loại đồ, mùa và mức độ trang trọng.
4. Người dùng xác nhận hoặc sửa nhãn gợi ý, nhập tên, màu sắc và chất liệu cho đủ 05 thuộc tính bắt buộc ở Mục 3.
5. Người dùng bấm "Lưu". Hệ thống kiểm tra, lưu ảnh lên cloud, lưu dữ liệu vào PostgreSQL và hiển thị món mới ở đầu danh sách.

**Luồng thay thế và ngoại lệ:**
- **1a.** Lọc theo loại đồ, màu, mùa hoặc tìm theo tên.
- **1b.** Tủ đồ trống: hiển thị hướng dẫn thêm món đầu tiên.
- **2a.** Ảnh sai định dạng hoặc lớn hơn 2 MB: báo lỗi, giữ các ô đã nhập (API trả `400`).
- **2b.** Người dùng từ chối quyền camera hoặc thư viện ảnh: giải thích lý do cần quyền và cho chọn cách còn lại.
- **3a.** Mô hình lỗi, quá chậm hoặc không chắc chắn: bỏ qua gợi ý, người dùng nhập tay như bình thường.
- **4a.** Thiếu thuộc tính bắt buộc: không cho lưu, đánh dấu ô còn thiếu.
- **5a.** Mất mạng khi tải ảnh: báo lỗi, giữ dữ liệu đã nhập, cho bấm lại, không tạo món trùng.

**Thao tác khác trên món đồ:**
- **Sửa:** mở món đồ, đổi thuộc tính, bấm "Lưu".
- **Xoá:** hệ thống hỏi xác nhận trước khi xoá.
- **Tạm ẩn:** tắt "Đang sử dụng" để món không xuất hiện trong gợi ý.

**Quy tắc nghiệp vụ:**
- **BR-04:** Người dùng chỉ xem và sửa món đồ thuộc hồ sơ đang chọn.
- **BR-05:** Món đã có trong bộ phối hoặc lịch sử mặc thì không xoá hẳn mà chuyển `is_active = FALSE`, để giữ số liệu `MT5` và lịch sử *(chờ TL xác nhận – điểm mở O4)*.
- **BR-06:** Ảnh chỉ chụp món đồ, không có khuôn mặt.
- **BR-14:** Nhãn do AI gợi ý chỉ được lưu sau khi người dùng bấm "Lưu". Giá trị người dùng chọn luôn được ưu tiên.

**Tiêu chí nghiệm thu:**
- [ ] Một hồ sơ lưu và quản lý được `>= 20` món đồ.
- [ ] Thêm một món mất `<= 1 phút`, tính từ lúc bấm "Thêm món đồ" đến khi món xuất hiện trong danh sách.
- [ ] Thêm, xem, lọc, tìm, sửa, xoá đều chạy đúng trên Android và iOS qua Expo Go.
- [ ] Khi tắt mô hình AI, người dùng vẫn thêm được món đồ bằng cách nhập tay.

### 4.3. UC-03 – Chọn Bối Cảnh Và Nhận Gợi Ý

| Mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Đưa ra bộ phối phù hợp với thời tiết, dịp và sở thích trong thời gian ngắn (`MT2`, `MT3`) |
| **Điều kiện vào** | Tủ đồ có tối thiểu 01 áo và 01 quần/váy đang sử dụng |
| **Kích hoạt** | Người dùng mở màn hình "Gợi ý hôm nay" |
| **Điều kiện ra** | Các bộ phối đã hiển thị được lưu trong `outfits` |

**Luồng chính:**
1. Hệ thống mở màn hình gợi ý và ghi thời điểm bắt đầu (`opened_at`).
2. Người dùng chọn dịp: đi học, đi làm, đi chơi, hẹn hò, sự kiện trang trọng, thể thao.
3. Người dùng chọn một bối cảnh thời tiết có sẵn (trạng thái và nhiệt độ).
4. Người dùng bấm "Gợi ý cho tôi".
5. Hệ thống lọc bằng bộ luật ở `#10`, xếp hạng bằng mô hình cá nhân hoá và trả về `>= 3` bộ phối, xếp theo điểm giảm dần.
6. Mỗi bộ phối hiển thị ảnh từng món, lý do phù hợp và ba nút: Thích, Không thích, Chọn mặc hôm nay.

**Luồng thay thế và ngoại lệ:**
- **4a.** Thiếu dịp hoặc thời tiết: không gửi yêu cầu, nhắc chọn đủ.
- **4b.** Mất mạng hoặc Backend chưa phản hồi (gói Render miễn phí ngủ sau 15 phút): hiển thị trạng thái đang kết nối và cho thử lại.
- **5a.** Tủ đồ thiếu áo hoặc quần/váy: API trả `422`, màn hình nêu loại đồ còn thiếu và có nút sang UC-02.
- **5b.** Bộ lọc cho ít hơn 3 tổ hợp: áp dụng `HR-04` (nới mức trang trọng 1 bậc) và ghi rõ trong lý do.
- **5c.** Đã nới mà vẫn dưới 3 bộ: hiển thị số bộ hiện có và gợi ý bổ sung loại đồ còn ít *(điểm mở O3)*.
- **5d.** Mô hình xếp hạng lỗi hoặc chưa có dữ liệu phản hồi: xếp theo công thức chấm điểm ở `#10`.
- **6a.** Người dùng đổi dịp hoặc thời tiết rồi gợi ý lại: vẫn thuộc cùng một phiên, không đặt lại `opened_at`.

**Quy tắc nghiệp vụ:**
- **BR-07:** Mọi bộ phối phải thoả các luật cứng `HR-01` → `HR-03`, trừ phần nới lỏng của `HR-04`. Mô hình chỉ đổi thứ tự, không đưa lại bộ đã bị luật cứng loại.
- **BR-08:** Món có `is_active = FALSE` không được gợi ý.
- **BR-09:** `outfits` chỉ lưu bộ phối đã trả về cho người dùng, không lưu tổ hợp trung gian, để tính đúng `MT5`.

**Tiêu chí nghiệm thu:**
- [ ] Trả về `>= 3` bộ phối trong `<= 3 giây` khi tủ đồ đủ thành phần cơ bản.
- [ ] `>= 90%` bộ phối hợp lệ trên 15 kịch bản chuẩn ở Mục 5 của `02_dac_ta_bo_luat_va_scoring.md`.
- [ ] 100% bộ phối có lý do bằng tiếng Việt.

### 4.4. UC-04 – Phản Hồi Và Chọn Mặc

| Mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Ghi nhận sở thích thực tế và chốt bộ đồ (`MT3`, `MT4`) |
| **Điều kiện vào** | Đang có danh sách gợi ý từ UC-03 |
| **Kích hoạt** | Người dùng bấm Thích, Không thích hoặc Chọn mặc hôm nay |
| **Điều kiện ra** | Phản hồi nằm trong `feedbacks`; bộ đã chọn nằm trong `wear_history` |

**Luồng chính:**
1. Người dùng bấm Thích hoặc Không thích ở từng bộ phối. Hệ thống lưu và đổi trạng thái nút ngay.
2. Người dùng bấm "Chọn mặc hôm nay" ở một bộ phối.
3. Hệ thống lưu vào `wear_history` với ngày hiện tại, ghi thời điểm chọn (`chosen_at`) và báo thành công.

**Luồng thay thế và ngoại lệ:**
- **1a.** Đổi ý: bấm nút còn lại, hệ thống lấy lựa chọn mới nhất.
- **2a.** Không ưng bộ nào: quay lại bước 2 của UC-03 hoặc thoát. Phiên không có `chosen_at` và không tính vào `MT3`.
- **3a.** Lỗi kết nối: báo lỗi, cho bấm lại, không tạo bản ghi trùng.

**Quy tắc nghiệp vụ:**
- **BR-10:** Mỗi người dùng chỉ có một đánh giá có hiệu lực cho một bộ phối, là đánh giá mới nhất. `MT4` tính theo đánh giá này.
- **BR-11:** Có thể chọn mặc mà không cần bấm Thích.
- **BR-12:** Cùng một bộ phối trong cùng một ngày chỉ ghi một lần vào lịch sử.

**Tiêu chí nghiệm thu:**
- [ ] Kịch bản 13 của `#10`: bộ được Thích xếp trên bộ bị Không thích ở lần gợi ý sau.
- [ ] Kịch bản 14 của `#10`: món vừa mặc bị giảm ưu tiên ở lần gợi ý sau.
- [ ] Mỗi phiên có chọn mặc đều có đủ `opened_at` và `chosen_at`.

### 4.5. UC-05 – Xem Lịch Sử Trang Phục Đã Mặc

| Mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Xem lại những gì đã mặc, tránh lặp lại (`MT5`) |
| **Điều kiện vào** | Đã chọn hồ sơ (UC-01) |
| **Kích hoạt** | Người dùng mở màn hình "Lịch sử" |
| **Điều kiện ra** | Không thay đổi dữ liệu |

**Luồng chính:**
1. Hệ thống hiển thị các bộ đã mặc theo ngày, mới nhất ở trên.
2. Mỗi dòng có ngày mặc, ảnh các món, dịp và thời tiết.
3. Người dùng bấm một dòng để xem chi tiết bộ phối.

**Luồng thay thế và ngoại lệ:**
- **1a.** Chưa có lịch sử: hiển thị thông báo và nút sang UC-03.
- **2a.** Món đã bị ẩn: vẫn hiển thị, kèm nhãn "Không còn sử dụng".

**Quy tắc nghiệp vụ:**
- **BR-13:** Lịch sử trong 07 ngày gần nhất là dữ liệu đầu vào cho điểm phạt lặp `P_repeat` của `#10`.

**Tiêu chí nghiệm thu:**
- [ ] Bộ vừa chọn mặc xuất hiện ngay trong lịch sử.
- [ ] Chỉ hiển thị lịch sử của hồ sơ đang chọn.

---

## 5. Yêu Cầu Phi Chức Năng

| Mã | Yêu cầu | Cách kiểm tra |
| :-: | :--- | :--- |
| NFR-01 | Gợi ý phản hồi trung bình `<= 3 giây`, tính cả thời gian mô hình chạy | Đo `latency_ms` và thời gian trên Mobile App khi Backend đã khởi động (`#17`) |
| NFR-02 | Ứng dụng dùng được trên Android và iOS | Chạy Expo Go trên tối thiểu 01 máy Android và 01 máy iOS thật |
| NFR-03 | Nhãn, thông báo lỗi và lý do gợi ý bằng tiếng Việt | Rà soát giao diện |
| NFR-04 | Không thu thập tên thật, số điện thoại, ảnh khuôn mặt của người dùng thử | Kiểm tra CSDL trước khi xuất CSV |
| NFR-05 | Dùng gói miễn phí (Supabase, Render, Colab/Kaggle), mặc định 0 VNĐ, không phụ thuộc API trả phí | Chạy với `WEATHER_MODE=mock`; theo dõi hạn mức 500 MB CSDL và 1 GB ảnh |
| NFR-06 | Ảnh và dữ liệu người dùng thử trên cloud chỉ ứng dụng và thành viên nhóm truy cập được | Thử mở ảnh và gọi CSDL khi không có khoá truy cập |

---

## 6. Yêu Cầu Dữ Liệu Đo Lường

| Chỉ số | Dữ liệu cần ghi | Luồng | Tình trạng trong `#9` |
| :-: | :--- | :-: | :--- |
| `MT3` | `session_id`, `opened_at`, `chosen_at` | UC-03, UC-04 | **Thiếu** (điểm mở O1) |
| `MT4` | Đánh giá mới nhất theo từng bộ phối | UC-04 | Đủ |
| `MT5` | Các món có trong bộ phối đã gợi ý | UC-03 | Đủ, nếu áp dụng BR-09 |

Công thức tính và cỡ mẫu nằm ở Mục 4 của `06_danh_gia_du_lieu_khao_sat.md`.

---

## 7. Ma Trận Truy Vết

| Yêu cầu phạm vi (Mục 3.1 của `02_tuyen_bo_pham_vi.md`) | Luồng | Mục tiêu | Kiểm thử |
| :--- | :-: | :-: | :-: |
| (1) Hồ sơ và sở thích | UC-01 | `MT2`, `MT4` | `#11`, `#17` |
| (2) CRUD món đồ kèm ảnh và 05 thuộc tính | UC-02 | `MT1` | `#11`, `#17` |
| (3) Chọn bối cảnh và nhận gợi ý | UC-03 | `MT2`, `MT3`, `MT5` | `#11`, `#17`, `#19` |
| (4) Phản hồi và xác nhận chọn mặc | UC-04 | `MT3`, `MT4` | `#11`, `#17`, `#19` |
| (5) Lịch sử trang phục | UC-05 | `MT5` | `#11`, `#17` |

---

## 8. Điểm Mở Cần Chốt

Các điểm chưa khớp hoặc chưa rõ khi đối chiếu với `#9` và `#10`. Cột đề xuất là ý kiến của BA, chưa phải quyết định.

| Mã | Vấn đề | Đề xuất của BA | Người chốt |
| :-: | :--- | :--- | :-: |
| O1 | ERD chưa có trường đo `MT3` | Thêm bảng `suggestion_sessions` (`id`, `user_id`, `opened_at`, `chosen_at`, `chosen_outfit_id`) và cột `session_id` trong `outfits`. API `POST /api/recommendations` nhận thêm `opened_at`, `session_id` (khi gợi ý lại) và trả về `session_id`; `POST /api/wear-history` nhận thêm `session_id` | TL, Dev |
| O2 | Chưa có cách xuất CSV cho `#20` | Viết script xuất, không cần thêm endpoint | Dev |
| O3 | `#10` chưa nêu cách xử lý khi nới `HR-04` mà vẫn dưới 3 bộ, hoặc khi bắt buộc có áo khoác nhưng tủ đồ không có | Trả về số bộ hiện có kèm cảnh báo trong `reason_text` | TL |
| O4 | API `DELETE` xoá hẳn món đồ, trong khi `outfits` tham chiếu tới món đó | Chuyển `is_active = FALSE` nếu món đã được dùng (BR-05) | TL |
| O5 | Giá trị thời tiết chưa thống nhất: bảng `outfits` có `cold` nhưng không có `cool`, còn ví dụ API và kịch bản 9 dùng `cool` | Bổ sung `cool` vào danh sách hoặc sửa hai ví dụ | TL |
| O6 | Có loại `accessory` nhưng bộ phối không có vị trí cho phụ kiện | Vẫn cho lưu phụ kiện, không gợi ý, không tính vào mẫu số `MT5` | TL, QA |
| O7 | `#10` cộng 15 điểm nếu bộ phối **từng** được Thích và trừ 25 điểm nếu **từng** bị Không thích. Người dùng đổi ý sẽ bị tính cả hai, trái BR-10 | Mỗi cặp (`user_id`, `outfit_id`) chỉ giữ một bản ghi `feedbacks`, bấm lại thì cập nhật | TL, Dev |
| O8 | Điều kiện bắt buộc có áo khoác khác nhau: ERD ghi `<= 19°C`, `HR-01` ghi `< 20°C` hoặc trời lạnh, gió, mưa | Lấy theo `HR-01`, sửa ghi chú trong ERD | TL |
| O9 | Mục 4.2 của `02_tuyen_bo_pham_vi.md` vẫn xếp ứng dụng di động gốc vào ngoài phạm vi, trái `CR-03` | Bỏ hạng mục này, hoặc ghi rõ chỉ loại trừ việc phát hành lên App Store/Google Play | Dev, PM |
| O10 | `#9` vẫn mô tả Next.js, SQLite và ảnh lưu cục bộ; `#10` chưa có phần AI/ML | Cập nhật hai tài liệu theo `CR-03` trước khi bắt đầu code | TL |
| O11 | Chưa có API trả nhãn AI cho bước 3 của UC-02 | Thêm một endpoint nhận ảnh và trả về nhãn kèm độ tin cậy | TL, Dev |
| O12 | Bộ nhãn huấn luyện lệch với Mục 3: tệp `03` của Task 03 ghi `category` 8–10 lớp, `season_weather` 3 lớp, `formality` 3 lớp; ở đây lần lượt là 5, 5 và 5 giá trị | Lập bảng ánh xạ hai bộ nhãn trước khi gán nhãn ở `#12` | TL, BA |

---

## 9. Điều Kiện Hoàn Thành Issue `#8`

- [ ] 05 luồng được QA soát và PM duyệt.
- [ ] Các điểm mở O1–O12 đã chốt.
- [ ] Google Forms gồm phiếu đồng ý và 12 câu hỏi đã tạo. Liên kết: *(điền khi có)*
- [ ] Form đã chạy thử với 2 người ngoài nhóm. Kết quả: *(điền khi có)*

---

## Phụ Lục A. Phiếu Đồng Ý Tham Gia (Dự Thảo)

*Đặt ở trang đầu của Google Forms, trước 12 câu hỏi tại Mục 3 của `06_danh_gia_du_lieu_khao_sat.md`. Câu Q12 (đồng ý tham gia) nên chuyển lên cuối trang này, vì cần có sự đồng ý trước khi thu thập câu trả lời. Tắt chế độ thu thập email của Google Forms.*

> **Phiếu đồng ý tham gia thử nghiệm SmartOutfit**
>
> Chào bạn, nhóm 07 lớp 66HTTT1 đang nghiên cứu một ứng dụng di động gợi ý trang phục từ chính tủ đồ của người dùng. Nhóm mời bạn tham gia thử nghiệm để biết ứng dụng có giúp chọn đồ nhanh hơn không.
>
> **Bạn sẽ làm gì:** tham gia 3 buổi.
> 1. Trả lời 12 câu hỏi (khoảng 5 phút) và chọn đồ như thường ngày trong khi nhóm bấm giờ. Phần bấm giờ thực hiện 2 lần, ở 2 ngày khác nhau.
> 2. Được hướng dẫn cài ứng dụng trên điện thoại (qua Expo Go) và nhập khoảng 20 món đồ.
> 3. Dùng ứng dụng để chọn đồ và đánh giá các gợi ý.
>
> **Dữ liệu được ghi lại:** câu trả lời khảo sát, thời gian chọn đồ, ảnh và thuộc tính món đồ, lượt Thích/Không thích. Nhóm dùng mã như `U01` thay cho tên bạn. Vui lòng chỉ chụp món đồ, không chụp khuôn mặt.
>
> **Nơi lưu dữ liệu:** ảnh và dữ liệu trong ứng dụng được lưu trên dịch vụ đám mây (Supabase hoặc Cloudinary), chỉ thành viên nhóm truy cập được.
>
> **Dữ liệu được dùng để làm gì:** chỉ phục vụ báo cáo học phần và đề tài nghiên cứu của nhóm, gồm cả việc dùng lượt Thích/Không thích để cải thiện phần gợi ý. Báo cáo chỉ trình bày số liệu tổng hợp hoặc theo mã. Ảnh và dữ liệu thô không được đưa lên GitHub.
>
> **Quyền của bạn:** việc tham gia là tự nguyện. Bạn có thể dừng bất cứ lúc nào, không cần nêu lý do, và có thể yêu cầu nhóm xoá dữ liệu của mình.
>
> **Liên hệ:** Vũ Tuấn Khanh – tuankhanh594@gmail.com
>
> ☐ Tôi từ 18 tuổi trở lên, đã đọc thông tin trên và đồng ý tham gia.  
> ☐ Tôi không đồng ý tham gia.
