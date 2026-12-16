# 02. Đặc Tả Bộ Luật Phối Đồ (Rule-Based) Và Cơ Chế Chấm Điểm Cá Nhân Hoá

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Gói công việc / Issue:** WBS `2.4` – GitHub Issue **`#10`** (Tuần 2 · `SP2`)  
> **Người phụ trách:** Đặng Xuân Minh (Tech Lead – `XuanMinh833`, STT 3) · **Phiên bản:** 1.0 · **Ngày:** 16/12/2026  
> **Tham chiếu:** `02_tuyen_bo_pham_vi.md` (`SP2`, `MT2`, `MT4`, `MT5`), `04_xac_nhan_issue_tech_lead.md`, `01_kien_truc_erd_va_api.md` (`#9`).

---

## 1. Tổng Quan Luồng Xử Lý Engine Gợi Ý Trang Phục

Để đảm bảo tính minh bạch khoa học (không dùng hộp đen Deep Learning, ràng buộc `Out-of-Scope` mục 4), trả về **`>= 3` bộ phối hợp lệ** trong thời gian **`<= 3 giây`** (`MT2`) và đạt **`>= 90%` độ hợp lệ** trên `>= 15` kịch bản chuẩn, Engine gợi ý xử lý theo 04 bước tuần tự:

```text
[Đầu vào: user_id, occasion, weather_condition, temperature_c]
   │
   ▼
[Bước 1: Lọc Hard Rules theo món đồ] -> Loại món đồ không hợp nhiệt độ / thời tiết / dịp mặc
   │
   ▼
[Bước 2: Sinh tổ hợp bộ phối hợp lệ] -> Ghép (Top + Bottom + Shoes + [Outerwear])
   │
   ▼
[Bước 3: Chấm điểm Soft Rules & Cá nhân hoá] -> Màu sắc + Sở thích + Feedbacks - RepeatPenalty
   │
   ▼
[Bước 4: Xếp hạng Top-K & Sinh lý do] -> Trả >= 3 bộ phối đa dạng kèm reason_text
```

---

## 2. Tập Luật Cứng (*Hard Rules* — Bắt Buộc Thoả Mãn)

Mọi bộ phối đầu ra không được vi phạm các ràng buộc sau:

### HR-01: Cấu trúc thành phần bộ phối hợp lệ
- Bắt buộc có đúng **01 Áo (`category = 'top'`)** và **01 Quần/Váy (`category = 'bottom'`)** còn hoạt động (`is_active = TRUE`).
- Bổ sung **01 Giày (`category = 'shoes'`)** nếu trong tủ đồ của người dùng có giày phù hợp.
- Bổ sung **01 Áo khoác (`category = 'outerwear'`)**:
  - **Bắt buộc** có áo khoác khi `temperature_c < 20°C` hoặc `weather_condition IN ('cold', 'windy', 'rainy')`.
  - **Không ghép áo khoác dày** (`season_temp = 'cold'`) khi `temperature_c >= 26°C`.

### HR-02: Lọc theo nhiệt độ và thời tiết (`season_temp` & `weather_condition`)
| Khoảng nhiệt độ bối cảnh | Nhóm `season_temp` hợp lệ | Loại trừ cứng |
| :--- | :--- | :--- |
| **Nóng (`>= 28°C`)** | `hot`, `all_season` | Loại `cold`, `cool`, chất liệu `wool` (len/nỉ dày) |
| **Ấm / Mát nhẹ (`20°C – 27°C`)** | `mild`, `hot`, `all_season` | Loại `cold` |
| **Se lạnh (`14°C – 19°C`)** | `cool`, `mild`, `all_season` | Loại `hot` cho lớp ngoài; ưu tiên có `outerwear` |
| **Lạnh (`< 14°C`)** | `cold`, `cool`, `all_season` | Loại `hot` (áo hai dây/sát nách/quần short) |
| **Trời mưa (`weather_condition = 'rainy'`)** | Áo/quần không quá dài quét đất, ưu tiên giày dễ vệ sinh | Hạn chế/loại chất liệu `leather` lộn hoặc giày trắng vải mỏng nếu có lựa chọn thay thế |

### HR-03: Lọc theo mức độ trang trọng của dịp mặc (`occasion` vs. `formality`)
| Dịp sử dụng (`occasion`) | Khoảng `formality` hợp lệ | Ràng buộc chênh lệch |
| :--- | :---: | :--- |
| `sport` (Thể thao / Vận động) | `1 – 2` | Không ghép giày tây hoặc sơ mi/blazer trang trọng (`formality >= 4`) |
| `casual` (Đi chơi / Cafe / Dạo phố) | `2 – 3` | Không ghép đồ quá trịnh trọng (`formality = 5`) |
| `study` (Đi học / Lên giảng đường) | `2 – 4` | Đảm bảo lịch sự, không chọn đồ ngủ/quá ngắn (`formality = 1`) |
| `date` (Hẹn hò / Gặp gỡ) | `2 – 4` | Cân đối thẩm mỹ; độ lệch `|formality(top) - formality(bottom)| <= 1` |
| `work` (Đi làm / Thực tập / Văn phòng) | `3 – 5` | Loại đồ thể thao/mặc nhà (`formality <= 2`) |
| `formal_event` (Hội thảo / Thuyết trình / Sự kiện) | `4 – 5` | Bắt buộc lịch sự; độ lệch giữa các món `<= 1` |

### HR-04: Cơ chế chống trả về rỗng (*Graceful Fallback*)
Nếu bộ lọc cứng cho ra `< 3` tổ hợp (do tủ đồ thực tế của người dùng còn ít món ở một mùa/dịp):
1. Giữ nguyên `HR-01` (đủ Áo + Quần/Váy) và `HR-02` (không gợi ý đồ mùa đông cho trời nóng và ngược lại).
2. Nới lỏng biên `formality` thêm `+-1` bậc (nhưng không lấy `formality = 1` cho `work`/`formal_event`), đồng thời ghi chú rõ trong `reason_text` để người dùng biết đây là phương án thay thế gần nhất.

---

## 3. Tập Luật Mềm (*Soft Rules*) & Công Thức Chấm Điểm (*Scoring*)

Mỗi bộ phối vượt qua *Hard Rules* được tính điểm tổng `TotalScore` trên thang chuẩn hoá `0 – 100+`:

$$\text{TotalScore}(\text{outfit}) = S_{\text{base}} + S_{\text{color}} + S_{\text{pref}} + S_{\text{feedback}} - P_{\text{repeat}}$$

### 3.1. Chi tiết từng thành phần điểm

1. **Điểm nền phù hợp ngữ cảnh ($S_{\text{base}}$, tối đa `40` điểm):**
   - `+20` điểm nếu `season_temp` của Áo & Quần/Váy khớp chính xác với khoảng nhiệt độ hiện tại (thay vì chỉ `all_season`).
   - `+20` điểm nếu `formality` trung bình của bộ phối nằm đúng tâm của `occasion` và độ lệch `|formality(top) - formality(bottom)| <= 1`.

2. **Điểm hài hoà màu sắc & chất liệu ($S_{\text{color}}$, từ `-10` đến `+25` điểm):**
   - Định nghĩa nhóm màu **Trung tính (*Neutral*):** `white`, `black`, `gray`, `beige`, `navy`, `brown`.
   - `+20` điểm nếu phối **Trung tính + Trung tính** hoặc **1 Trung tính + 1 Màu nhấn** (tổng số màu nổi trong bộ phối `<= 2`).
   - `+5` điểm nếu cùng tông tương đồng nhẹ (*Monochrome / Analogous*, VD: `navy` + `blue`, `beige` + `brown`).
   - `-10` điểm nếu có từ `>= 3` màu chói xung đột cùng lúc (VD: `red` + `olive` + `pastel` không qua màu trung tính đệm).

3. **Điểm sở thích hồ sơ cá nhân ($S_{\text{pref}}$, từ `-15` đến `+15` điểm — bảng `users`):**
   - `+5` điểm cho mỗi món đồ có `color IN user.favorite_colors` (tối đa `+15` điểm).
   - `-15` điểm nếu bộ phối chứa món có `color IN user.avoided_colors`.
   - `+5` điểm nếu mức độ trang trọng/loại món khớp với `user.preferred_styles` (VD: `minimalist` ưu tiên màu trung tính; `smart_casual` ưu tiên sơ mi/polo/blazer + jeans/kaki).

4. **Điểm học từ phản hồi Thích / Không thích ($S_{\text{feedback}}$, từ `-25` đến `+20` điểm — bảng `feedbacks`):**
   - Nếu bộ phối (hoặc cặp `top_item_id + bottom_item_id`) từng được đánh giá `is_liked = TRUE`: cộng **`+15`** điểm.
   - Nếu từng món thành phần xuất hiện nhiều trong các bộ được `is_liked = TRUE`: cộng **`+2` điểm/món** (tối đa `+5`).
   - Nếu cặp `top_item_id + bottom_item_id` từng bị đánh giá `is_liked = FALSE`: trừ **`-25`** điểm (đẩy xuống cuối danh sách).

5. **Hệ số phạt chống lặp lại theo lịch sử mặc ($P_{\text{repeat}}$, từ `0` đến `40` điểm — bảng `wear_history`, phục vụ `MT5 >= 60%`):**
   - Kiểm tra lịch sử mặc của `user_id` trong **07 ngày gần nhất**:
     - Món đồ (`top`, `bottom`, `outerwear`) đã mặc **hôm qua / 1–2 ngày trước**: phạt **`+20` điểm / món** (tối đa `40` điểm).
     - Món đồ đã mặc trong **3–5 ngày trước**: phạt **`+10` điểm / món**.
     - Món đồ chưa được gợi ý/mặc trong tuần qua: **`0` điểm phạt** (giúp xoay vòng tủ đồ tự nhiên).

### 3.2. Đa dạng hoá Top-K đầu ra (Chống trùng lặp trong cùng lần gợi ý)
- Khi chọn `K = 3..5` bộ phối trả về cho mỗi request:
  - Sắp xếp các bộ phối ứng viên theo `TotalScore` giảm dần.
  - Áp dụng quy tắc **đa dạng hoá**: không chọn quá **02 bộ phối có cùng `top_item_id` hoặc cùng `bottom_item_id`** trong Top 3 nếu vẫn còn ứng viên hợp lệ khác.

---

## 4. Cơ Chế Sinh Lý Do Giải Thích Minh Bạch (`reason_text`)

Mỗi bộ phối trả về phải kèm câu giải thích ngắn gọn bằng tiếng Việt được lắp ghép tự động từ các thành phần đạt điểm cao nhất:
- **Mẫu cấu trúc:**
  `"[Phù hợp thời tiết <nhiệt độ>°C & dịp <dịp mặc>]. [Phối màu hài hoà <mô tả màu>]. [Ưu tiên theo sở thích / Lâu chưa mặc lại giúp làm mới tủ đồ]."`
- **Ví dụ thực tế:**
  `"Phù hợp thời tiết se lạnh 18°C và dịp đi học; phối màu trung tính Trắng – Xanh navy thanh lịch kèm áo khoác mỏng giữ ấm; ưu tiên các món bạn chưa mặc trong 5 ngày gần đây."`

---

## 5. Bộ 15 Kịch Bản Kiểm Thử Chuẩn Tham Chiếu (Cho QA `#11` & Backend `#13`)

| STT | Dịp mặc (`occasion`) | Thời tiết & Nhiệt độ | Kỳ vọng kiểm chứng Engine |
| :-: | :--- | :--- | :--- |
| 1 | `study` (Đi học) | Nắng nóng (`33°C`, `sunny`) | Chọn áo cotton/linen mát, quần thoáng; không gợi ý áo len/áo khoác dày. |
| 2 | `study` (Đi học) | Se lạnh (`18°C`, `cloudy`) | Bắt buộc ghép thêm `outerwear` phù hợp (`formality 2–4`). |
| 3 | `study` (Đi học) | Mưa (`22°C`, `rainy`) | Có lớp khoác nhẹ chống gió/mưa, hạn chế giày vải mỏng sáng màu nếu có lựa chọn khác. |
| 4 | `work` (Đi làm) | Mát (`24°C`, `cloudy`) | Tất cả món đạt `formality 3–5`, độ lệch `formality` giữa áo–quần `<= 1`. |
| 5 | `work` (Đi làm) | Lạnh (`13°C`, `cold`) | Bắt buộc có áo khoác lịch sự (blazer/măng tô/cardigan dày), không có đồ `hot`. |
| 6 | `casual` (Đi chơi) | Nóng (`30°C`, `sunny`) | `formality 2–3`, màu sắc trẻ trung, không gợi ý vest/đồ quá trang trọng. |
| 7 | `casual` (Đi chơi) | Mát gió (`19°C`, `windy`) | Có áo khoác nhẹ (`hoodie`/`cardigan`/`jacket`). |
| 8 | `date` (Hẹn hò) | Ấm (`25°C`, `sunny`) | Phối màu hài hoà (`S_color >= 20`), ưu tiên màu yêu thích của `user`. |
| 9 | `date` (Hẹn hò) | Lạnh (`15°C`, `cool`) | Đủ ấm với `outerwear` + cân đối `|formality(top) - formality(bottom)| <= 1`. |
| 10 | `formal_event` (Thuyết trình/Sự kiện) | Ấm (`24°C`, `cloudy`) | `formality 4–5`, trang phục chỉn chu, loại bỏ toàn bộ đồ thể thao/dạo phố. |
| 11 | `formal_event` (Sự kiện) | Lạnh (`14°C`, `cold`) | Kết hợp sơ mi/quần âu/váy lịch sự + blazer/áo khoác trang trọng. |
| 12 | `sport` (Thể thao) | Nắng (`29°C`, `sunny`) | `formality 1–2`, chất liệu thoáng (`cotton`/`polyester`), đi sneaker. |
| 13 | Kiểm chứng cá nhân hoá (`Feedbacks`) | Bối cảnh giống kịch bản #1 | Sau khi bấm *Không thích* bộ hạng 1 và *Thích* bộ hạng 3 -> thứ hạng bộ hạng 3 tăng lên trên bộ bị *Không thích*. |
| 14 | Kiểm chứng chống lặp (`WearHistory`) | Bối cảnh giống kịch bản #4 | Sau khi bấm *"Chọn mặc hôm nay"* bộ hạng 1 -> lần gợi ý tiếp theo món vừa mặc bị giảm điểm và nhường chỗ cho món khác. |
| 15 | Kiểm chứng hiệu năng & Fallback (`MT2`) | Tủ đồ `>= 50` món (hoặc tủ thiếu 1 mức `formality`) | API trả về `>= 3` bộ phối hợp lệ trong thời gian `<= 3 giây` trên `localhost`. |
