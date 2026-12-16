# 01. Thiết Kế Kiến Trúc Hệ Thống, Lược Đồ CSDL (ERD) Và Đặc Tả API

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Gói công việc / Issue:** WBS `2.3` – GitHub Issue **`#9`** (Tuần 2 · `SP3`)  
> **Người phụ trách:** Đặng Xuân Minh (Tech Lead – `XuanMinh833`, STT 3) · **Phiên bản:** 1.0 · **Ngày:** 16/12/2026  
> **Tham chiếu:** `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_xac_nhan_issue_tech_lead.md`, `05_du_toan_chi_phi_va_ha_tang.md`.

---

## 1. Kiến Trúc Hệ Thống Tách Lớp (3-Tier Architecture)

Hệ thống **SmartOutfit** được thiết kế theo kiến trúc tách lớp gọn nhẹ, chạy cục bộ với chi phí **0 VNĐ** (ràng buộc `C3`, `C4`), đảm bảo độ trễ phản hồi gợi ý `<= 3 giây` (`MT2`) và dễ dàng bàn giao kiểm thử:

```text
+-----------------------------------------------------------------------+
|  Tầng Giao Diện (Presentation Layer) - http://localhost:3000          |
|  React / Next.js + Tailwind CSS (Responsive PC & Mobile)              |
|  - Hồ sơ & sở thích | Quản lý tủ đồ số | Bối cảnh & Gợi ý | Lịch sử  |
+-----------------------------------+-----------------------------------+
                                    | RESTful JSON API (HTTP / CORS)
                                    v
+-----------------------------------------------------------------------+
|  Tầng Nghiệp Vụ & Giải Thuật (Application Layer) - localhost:8000     |
|  Python >= 3.10 + FastAPI + Uvicorn (Swagger UI tại /docs)            |
|  - Routers: Users, Wardrobe, Context, Recommend, Feedback, History    |
|  - Recommendation Engine: Hard Rules -> Soft Rules -> Scoring & Lý do |
|  - Weather Adapter: Giả lập 15+ kịch bản offline / OpenWeather Free   |
|  - StaticFiles: Phục vụ ảnh tủ đồ nén cục bộ (/uploads/items/...)     |
+-----------------------------------+-----------------------------------+
                                    | SQLAlchemy ORM (SQLite / Postgres)
                                    v
+-----------------------------------------------------------------------+
|  Tầng Dữ Liệu (Data Layer) - nhom07-66httt1/src/database/            |
|  SQLite 3 (.db cục bộ mặc định) — Schema tương thích PostgreSQL 15    |
|  - 5 Bảng: Users, ClothingItems, Outfits, WearHistory, Feedbacks      |
+-----------------------------------------------------------------------+
```

### Quy ước ngăn xếp kỹ thuật & thư mục triển khai
- **Frontend (`nhom07-66httt1/src/frontend/`):** Node.js `>= 18.x`, Next.js (App Router), Tailwind CSS. Giao tiếp backend qua biến môi trường `NEXT_PUBLIC_API_BASE_URL=http://localhost:8000`.
- **Backend (`nhom07-66httt1/src/backend/`):** Python `>= 3.10`, FastAPI, Uvicorn, SQLAlchemy, Pydantic v2. Cấu hình CORS cho phép `http://localhost:3000`.
- **Database (`nhom07-66httt1/src/database/`):** SQLite 3 (`smartoutfit.db`) làm mặc định chạy nhanh trên laptop RAM 8 GB, đồng thời không dùng cú pháp SQL đặc thù để chuyển sang PostgreSQL 15 chỉ bằng thay đổi `DATABASE_URL` trong `.env`.
- **Lưu trữ ảnh (`0 VNĐ`):** Ảnh món đồ (`.jpg` / `.webp`, `<= 2 MB`) lưu tại thư mục cục bộ `src/backend/uploads/items/` và mount qua FastAPI `StaticFiles`, không dùng AWS S3/Cloudinary.
- **Dịch vụ thời tiết:** Mặc định chạy chế độ `WEATHER_MODE=mock` (bộ 15+ kịch bản thời tiết–nhiệt độ nội bộ ổn định offline khi demo/thực nghiệm); hỗ trợ chuyển `WEATHER_MODE=openweather` khi có `OPENWEATHER_API_KEY` (Free Tier 60 calls/phút).

---

## 2. Thiết Kế Lược Đồ Cơ Sở Dữ Liệu (ERD – 5 Bảng Cốt Lõi)

### 2.1. Sơ đồ quan hệ thực thể (ERD)

```mermaid
erDiagram
    USERS ||--o{ CLOTHING_ITEMS : "owns (1:N)"
    USERS ||--o{ OUTFITS : "receives (1:N)"
    USERS ||--o{ WEAR_HISTORY : "logs (1:N)"
    USERS ||--o{ FEEDBACKS : "submits (1:N)"

    OUTFITS ||--o{ WEAR_HISTORY : "selected_in (1:N)"
    OUTFITS ||--o{ FEEDBACKS : "rated_by (1:N)"

    CLOTHING_ITEMS }o--o{ OUTFITS : "top/bottom/outerwear/shoes (N:1 per slot)"
```

*(Ghi chú thiết kế tinh gọn cho Prototype 05 tuần: Mỗi bản ghi `Outfits` lưu trực tiếp `top_item_id`, `bottom_item_id`, `outerwear_item_id` (nullable), `shoes_item_id` tham chiếu khoá ngoại tới `ClothingItems.id`, giúp truy vấn gợi ý & chống lặp cực nhanh trong `<= 3 giây` mà vẫn đảm bảo toàn vẹn khoá ngoại.)*

### 2.2. Đặc tả chi tiết 5 bảng (Tương thích SQLite 3 & PostgreSQL 15)

#### 1) Bảng `users` (`Users`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PK, AUTO_INCREMENT` | Mã định danh hồ sơ người dùng |
| `name` | `VARCHAR(100)` | `NOT NULL` | Tên hiển thị (VD: *Minh Anh - Sinh viên*) |
| `email` | `VARCHAR(150)` | `UNIQUE, NOT NULL` | Email đăng nhập / chọn hồ sơ mẫu |
| `preferred_styles` | `TEXT (JSON)` | `NOT NULL, DEFAULT '[]'` | Danh sách phong cách ưa thích (`minimalist`, `casual`, `smart_casual`, `formal`, `sporty`) |
| `favorite_colors` | `TEXT (JSON)` | `NOT NULL, DEFAULT '[]'` | Danh sách màu ưa thích (`white`, `black`, `navy`, `beige`...) |
| `avoided_colors` | `TEXT (JSON)` | `NOT NULL, DEFAULT '[]'` | Danh sách màu hạn chế / không thích |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Thời điểm tạo hồ sơ |

#### 2) Bảng `clothing_items` (`ClothingItems`) — Chứa tối thiểu 05 thuộc tính chuẩn (`MT1`, `SP3`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PK, AUTO_INCREMENT` | Mã món đồ |
| `user_id` | `INTEGER` | `FK -> users.id, NOT NULL, ON DELETE CASCADE` | Chủ sở hữu món đồ |
| `name` | `VARCHAR(120)` | `NOT NULL` | Tên món đồ (VD: *Áo sơ mi Oxford trắng*) |
| `category` | `VARCHAR(30)` | `NOT NULL` | **Thuộc tính 1 (Loại đồ):** `top` (áo), `bottom` (quần/váy), `outerwear` (áo khoác), `shoes` (giày), `accessory` (phụ kiện) |
| `sub_category` | `VARCHAR(50)` | `NULL` | Phân loại chi tiết (`t-shirt`, `shirt`, `jeans`, `trousers`, `skirt`, `blazer`, `sneaker`...) |
| `color` | `VARCHAR(30)` | `NOT NULL` | **Thuộc tính 2 (Màu sắc):** `white`, `black`, `gray`, `navy`, `blue`, `beige`, `brown`, `olive`, `pastel`, `red`... |
| `material` | `VARCHAR(40)` | `NOT NULL` | **Thuộc tính 3 (Chất liệu):** `cotton`, `linen`, `denim`, `wool`, `polyester`, `leather`, `knit` |
| `season_temp` | `VARCHAR(30)` | `NOT NULL` | **Thuộc tính 4 (Mùa/Nhiệt độ):** `hot` (`>= 28°C`), `mild` (`20–27°C`), `cool` (`14–19°C`), `cold` (`< 14°C`), `all_season` |
| `formality` | `INTEGER` | `NOT NULL, CHECK (1..5)` | **Thuộc tính 5 (Mức độ trang trọng):** `1` (Ở nhà/Thể thao), `2` (Đi chơi/Thường ngày), `3` (Đi học/Smart Casual), `4` (Đi làm/Công sở), `5` (Sự kiện trang trọng) |
| `image_url` | `VARCHAR(255)` | `NOT NULL` | Đường dẫn ảnh cục bộ (VD: `/uploads/items/item_01.webp`) |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Trạng thái còn sử dụng (`TRUE`) hoặc tạm ẩn/đang giặt (`FALSE`) |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Ngày thêm món đồ |

#### 3) Bảng `outfits` (`Outfits`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PK, AUTO_INCREMENT` | Mã bộ phối được hệ thống tạo/gợi ý |
| `user_id` | `INTEGER` | `FK -> users.id, NOT NULL` | Hồ sơ nhận gợi ý |
| `top_item_id` | `INTEGER` | `FK -> clothing_items.id, NOT NULL` | Áo trong bộ phối |
| `bottom_item_id` | `INTEGER` | `FK -> clothing_items.id, NOT NULL` | Quần/Váy trong bộ phối |
| `outerwear_item_id` | `INTEGER` | `FK -> clothing_items.id, NULL` | Áo khoác (bắt buộc khi `<= 19°C` hoặc tuỳ chọn) |
| `shoes_item_id` | `INTEGER` | `FK -> clothing_items.id, NULL` | Giày phù hợp (nếu tủ đồ có giày) |
| `occasion` | `VARCHAR(40)` | `NOT NULL` | Dịp mặc (`study`, `work`, `casual`, `date`, `formal_event`, `sport`) |
| `weather_condition` | `VARCHAR(40)` | `NOT NULL` | Trạng thái thời tiết (`sunny`, `cloudy`, `rainy`, `windy`, `cold`) |
| `temperature_c` | `FLOAT` | `NOT NULL` | Nhiệt độ bối cảnh (`°C`) |
| `total_score` | `FLOAT` | `NOT NULL` | Điểm xếp hạng từ Scoring Engine |
| `reason_text` | `TEXT` | `NOT NULL` | Giải thích lý do phù hợp (thời tiết, dịp mặc, màu sắc, sở thích) |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Thời điểm sinh gợi ý |

#### 4) Bảng `feedbacks` (`Feedbacks`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PK, AUTO_INCREMENT` | Mã phản hồi |
| `user_id` | `INTEGER` | `FK -> users.id, NOT NULL` | Người đánh giá |
| `outfit_id` | `INTEGER` | `FK -> outfits.id, NOT NULL` | Bộ phối được đánh giá |
| `is_liked` | `BOOLEAN` | `NOT NULL` | `TRUE` = Thích/Phù hợp (`MT4`), `FALSE` = Không thích |
| `note` | `VARCHAR(255)` | `NULL` | Ghi chú ngắn (tuỳ chọn cho thử nghiệm người dùng) |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Thời điểm đánh giá |

#### 5) Bảng `wear_history` (`WearHistory`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PK, AUTO_INCREMENT` | Mã nhật ký mặc |
| `user_id` | `INTEGER` | `FK -> users.id, NOT NULL` | Người dùng xác nhận mặc |
| `outfit_id` | `INTEGER` | `FK -> outfits.id, NOT NULL` | Bộ phối đã chọn *"Chọn mặc hôm nay"* |
| `worn_date` | `DATE` | `NOT NULL` | Ngày mặc (`YYYY-MM-DD`) |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | Thời điểm ghi nhận |

---

## 3. Đặc Tả Hợp Đồng RESTful API (10 Endpoints Cốt Lõi)

Mọi endpoint đều trả về JSON chuẩn UTF-8; tài liệu tương tác sinh tự động tại `http://localhost:8000/docs`.

| STT | Method & Path | Chức năng & Luồng liên quan | Request (Query / Body) | Response `200 / 201` (Tóm tắt JSON) |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `GET /api/health` | Kiểm tra trạng thái Backend & CSDL | — | `{"status": "ok", "db": "sqlite", "weather_mode": "mock"}` |
| **2** | `GET /api/users` | Lấy danh sách hồ sơ mẫu/người dùng | — | `[{"id": 1, "name": "...", "preferred_styles": [...], "favorite_colors": [...]}]` |
| **3** | `POST /api/users` | Tạo hồ sơ mới & thiết lập sở thích | `{"name", "email", "preferred_styles", "favorite_colors", "avoided_colors"}` | `201`: Đối tượng `User` vừa tạo |
| **4** | `PUT /api/users/{user_id}/preferences` | Cập nhật sở thích phong cách & màu sắc | `{"preferred_styles", "favorite_colors", "avoided_colors"}` | `200`: Đối tượng `User` đã cập nhật |
| **5** | `GET /api/items` | Lấy & lọc tủ đồ số theo `user_id`, `category`, `color`, `season_temp`, `q` | Query: `?user_id=1&category=top&q=so mi` | `{"total": 25, "items": [{"id", "name", "category", "color", "material", "season_temp", "formality", "image_url"}]}` |
| **6** | `POST /api/items` | Thêm món đồ mới kèm ảnh (`multipart/form-data`) | Form: `user_id`, `name`, `category`, `color`, `material`, `season_temp`, `formality`, `image` (file) | `201`: Món đồ vừa tạo kèm `image_url` cục bộ |
| **7** | `PUT /api/items/{item_id}` & `DELETE /api/items/{item_id}` | Chỉnh sửa thuộc tính hoặc xoá món đồ | JSON thuộc tính cần sửa / Path `item_id` | `200`: Món đồ cập nhật / `{"deleted": true, "id": item_id}` |
| **8** | `GET /api/context/weather-presets` | Lấy danh sách kịch bản thời tiết & dịp mặc chuẩn | Query: `?city=Hanoi` *(tuỳ chọn nếu dùng OpenWeather)* | `{"occasions": [...], "weather_presets": [{"id", "label", "condition", "temperature_c"}]}` |
| **9** | `POST /api/recommendations` | **Engine gợi ý phối đồ** (trả về `>= 3` bộ phối kèm điểm & lý do trong `<= 3s`) | `{"user_id": 1, "occasion": "study", "weather_condition": "cool", "temperature_c": 18, "limit": 5}` | `200`: `{"latency_ms": 42, "outfits": [{"outfit_id", "total_score", "reason_text", "items": {"top", "bottom", "outerwear", "shoes"}}]}` |
| **10** | `POST /api/feedbacks`, `POST /api/wear-history`, `GET /api/wear-history` | Ghi nhận **Thích/Không thích**, xác nhận **"Chọn mặc hôm nay"** & xem lịch sử mặc | `POST /api/feedbacks`: `{"user_id", "outfit_id", "is_liked"}`<br>`POST /api/wear-history`: `{"user_id", "outfit_id", "worn_date"}` | `201`: Bản ghi `Feedback` / `WearHistory`; `GET` trả về danh sách lịch sử kèm thông tin bộ phối theo ngày |

### Quy ước mã lỗi HTTP thống nhất cho Frontend (`#14`) & QA (`#11`)
- `400 Bad Request`: Thiếu thuộc tính bắt buộc, file ảnh sai định dạng/quá 2 MB, hoặc giá trị enum không hợp lệ.
- `404 Not Found`: Không tìm thấy `user_id`, `item_id` hoặc `outfit_id`.
- `422 Unprocessable Entity`: Lỗi validate schema Pydantic hoặc tủ đồ chưa đủ tối thiểu 1 áo + 1 quần/váy để ghép bộ (trả kèm thông báo hướng dẫn người dùng bổ sung món đồ).

---

## 4. Đầu Ra Bàn Giao Tiếp Theo (Chuyển Giao Sang `#11`, `#12`, `#13`, `#14`)

1. **QA (`#11`):** Dùng Bảng 10 API & mã lỗi ở Mục 3 để thiết kế Test Cases cho 5 luồng Web.
2. **Dev (`#13`, `#14`):** Dựng khung ORM 5 bảng theo Mục 2 và hợp đồng JSON theo Mục 3; không tự ý đổi tên trường khi chưa thống nhất qua Tech Lead.
3. **Tech Lead (`#10`, `#12`):** Cài đặt logic Engine gợi ý tại `02_dac_ta_bo_luat_va_scoring.md` và viết script khởi tạo/seed `>= 50` món đồ trong `src/database/`.
