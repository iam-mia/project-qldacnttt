# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** `nhom07-66httt1`
- **Tên lớp học phần:** 66HTTT1 - Quản Lý Dự Án Công Nghệ Thông Tin
- **Tên đề tài / dự án:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng
- **Giảng viên hướng dẫn:** ThS. Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công | Tỷ Lệ Đóng Góp (%) | Email |
| :-: | :--- | :-: | :-: | :--- | :--- | :-: | :--- |
| 1 | Phùng Minh Anh | 2351170574 | 65KTPM | Nhóm trưởng (PM) | Quản lý tiến độ, điều phối nhóm; Task 01: `05_kiem_soat_thay_doi_pham_vi.md` | 100% | pminhanh5002@gmail.com |
| 2 | Vũ Tuấn Khanh | 2251172386 | 64KTPM4 | Thành viên (BA) | Phân tích yêu cầu, tổng quan; Task 01: `01_tong_quan_va_muc_tieu.md` | 100% | tuankhanh594@gmail.com |
| 3 | Đặng Xuân Minh | 2251172421 | 64KTPM4 | Thành viên (Tech Lead) | Kiến trúc hệ thống, thiết kế WBS; Task 01: `03_wbs_phan_ra_cong_viec.md` | 100% | minh76720@gmail.com |
| 4 | Vũ Huy Hoàng | 2451160783 | 66HTTT1 | Thành viên (Dev) | Xây dựng prototype web, tuyên bố phạm vi; Task 01: `02_tuyen_bo_pham_vi.md` | 100% | huyhoang06900@gmail.com |
| 5 | Trần Thị Anh Thư | 2451160831 | 66HTTT1 | Thành viên (QA) | Kiểm thử, lập ma trận RACI; Task 01: `04_raci_va_kiem_soat_pham_vi.md` | 100% | tranhanhthu22022006@gmail.com |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) phải được đặt trong thư mục nhóm theo cấu trúc khuyến nghị:

```text
nhom07-66httt1/
├── danhsachnhom.md              # Tệp tin thông tin nhóm này
├── README.md                    # (Tùy chọn) Tổng quan dự án và hướng dẫn xem tài liệu/chạy demo
├── docs/                        # Hồ sơ quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/      # Tôn chỉ dự án, tuyên bố phạm vi
│   ├── 02_ke_hoach/             # WBS, biểu đồ Gantt (.mpp/.xlsx), kế hoạch chi phí và nhân lực
│   ├── 03_giam_sat_rui_ro/      # Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf          # Báo cáo tổng kết đồ án
└── src/                         # (Nếu có) Mã nguồn sản phẩm / prototype minh họa
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu
- Công cụ quản lý dự án: Git/GitHub, Markdown, Excel / Google Sheets, Draw.io
- Hệ điều hành (dự kiến cho prototype web): Windows 10/11 hoặc Linux/macOS
- Nền tảng thực thi (dự kiến cho prototype web): Node.js >= 18.x (Frontend React/Next.js + Tailwind CSS), Python >= 3.10 (Backend FastAPI & module gợi ý trang phục)
- Cơ sở dữ liệu (dự kiến): SQLite / PostgreSQL 15

### 4.2. Các bước cài đặt và khởi chạy
1. Bước 1: Thiết lập cấu hình môi trường (sao chép `.env.example` thành `.env` và điền tham số khi triển khai prototype).
2. Bước 2: Cài đặt các gói phụ thuộc cho backend (`pip install -r requirements.txt`) và frontend (`npm install`).
3. Bước 3: Khởi chạy backend API và frontend web để kiểm thử luồng gợi ý trang phục.
