# 02. Bảng Ánh Xạ Truy Vết Phạm Vi (WBS Cấp 3 – GitHub Issues)

> **Nhóm:** `nhom07-66httt1` · **GitHub Project:** [`[QLDACNTT] nhom07-66httt1 - Nghiên cứu hệ thống gợi ý trang phục cá nhân`](https://github.com/users/iam-mia/projects/8)  
> **Kho lưu trữ:** `https://github.com/iam-mia/project-qldacnttt` (nhánh `nhom07-66httt1`)  
> **Phạm vi ánh xạ:** 22/22 gói công việc WBS Cấp 3 (*In-Scope*, tổng `338.00h` PERT theo `CR-03`, lộ trình **10 tuần**: Mobile App React Native/Expo + Cloud AI/ML + PostgreSQL 15) + 01 Issue kiểm soát thay đổi `[CR-01]` (`#23`, *Out-of-Scope*).

---

## 1. Ma Trận Truy Vết 100% WBS Cấp 3 Sang GitHub Issues (`#1`–`#22`)

| Mã WBS | Tên gói công việc | Mã & Link Issue | Milestone | Người thực hiện (`R` - GitHub Username) | Estimate | Start Date | Target Date | Phụ thuộc (`Depends on`) | Trạng thái |
| :-: | :--- | :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: |
| `1.1` | Khởi tạo dự án, lập `danhsachnhom.md` và thiết lập nhánh/thư mục nhóm | [#1](https://github.com/iam-mia/project-qldacnttt/issues/1) | Tuần 1 - Khởi tạo & xác định phạm vi | `@iam-mia` | 4.00h | 2026-12-05 | 2026-12-11 | Không có | `Done` |
| `1.2` | Nghiên cứu bối cảnh, xác định mục tiêu SMART & các bên liên quan (`01`) | [#2](https://github.com/iam-mia/project-qldacnttt/issues/2) | Tuần 1 - Khởi tạo & xác định phạm vi | `@tuankhanh594` | 5.00h | 2026-12-05 | 2026-12-11 | `Depends on #1` | `Done` |
| `1.3` | Lập Tuyên bố phạm vi, Deliverables, In/Out-of-Scope & tiêu chí nghiệm thu (`02`) | [#3](https://github.com/iam-mia/project-qldacnttt/issues/3) | Tuần 1 - Khởi tạo & xác định phạm vi | `@HuyHoang5906` | 6.00h | 2026-12-05 | 2026-12-11 | `Depends on #2` | `Done` |
| `1.4` | Phân rã cấu trúc công việc WBS 3 cấp & Từ điển WBS (`03`) | [#4](https://github.com/iam-mia/project-qldacnttt/issues/4) | Tuần 1 - Khởi tạo & xác định phạm vi | `@XuanMinh833` | 5.00h | 2026-12-05 | 2026-12-11 | `Depends on #3` | `Done` |
| `1.5` | Xây dựng Ma trận RACI & tổng hợp kiểm soát phạm vi (`04`) | [#5](https://github.com/iam-mia/project-qldacnttt/issues/5) | Tuần 1 - Khởi tạo & xác định phạm vi | `@ahnhtu22` | 4.00h | 2026-12-05 | 2026-12-11 | `Depends on #4` | `Done` |
| `1.6` | Thiết lập quy trình kiểm soát thay đổi phạm vi & Change Log (`05`) | [#6](https://github.com/iam-mia/project-qldacnttt/issues/6) | Tuần 1 - Khởi tạo & xác định phạm vi | `@iam-mia` | 4.00h | 2026-12-05 | 2026-12-11 | `Depends on #3` | `Done` |
| `2.1` | Lập kế hoạch tiến độ 10 tuần (Gantt), nhân lực, Sổ đăng ký rủi ro & lịch họp định kỳ | [#7](https://github.com/iam-mia/project-qldacnttt/issues/7) | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | `@iam-mia` | 10.00h | 2026-12-12 | 2026-12-25 | `Depends on #4, #5` | `In Progress` |
| `2.2` | Đặc tả yêu cầu nghiệp vụ chi tiết & thiết kế bảng khảo sát người dùng | [#8](https://github.com/iam-mia/project-qldacnttt/issues/8) | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | `@tuankhanh594` | 12.00h | 2026-12-12 | 2026-12-25 | `Depends on #2, #3` | `Todo` |
| `2.3` | Thiết kế kiến trúc hệ thống, lược đồ PostgreSQL 15 (ERD), Cloud Storage & API | [#9](https://github.com/iam-mia/project-qldacnttt/issues/9) | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | `@XuanMinh833` | 16.00h | 2026-12-12 | 2026-12-25 | `Depends on #8` | `Todo` |
| `2.4` | Đặc tả hệ thống Hybrid (Rule-based + mô hình AI/ML phân loại ảnh & ranking) | [#10](https://github.com/iam-mia/project-qldacnttt/issues/10) | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | `@XuanMinh833` | 16.00h | 2026-12-12 | 2026-12-25 | `Depends on #8` | `Todo` |
| `2.5` | Thiết kế kế hoạch kiểm thử & bộ kịch bản kiểm thử chuẩn (Test Cases) | [#11](https://github.com/iam-mia/project-qldacnttt/issues/11) | Tuần 2–3 - Lập kế hoạch & thiết kế hệ thống | `@ahnhtu22` | 12.00h | 2026-12-12 | 2026-12-25 | `Depends on #8, #10` | `Todo` |
| `3.1` | Khởi tạo script PostgreSQL; thu thập, làm sạch và gán nhãn dữ liệu ảnh Kaggle + tủ đồ mẫu | [#12](https://github.com/iam-mia/project-qldacnttt/issues/12) | Tuần 4–6 - Dữ liệu, Huấn luyện Cloud & Mobile lõi | `@tuankhanh594`, `@XuanMinh833`, `@HuyHoang5906` | 24.00h | 2026-12-26 | 2027-01-15 | `Depends on #9` | `Todo` |
| `3.2` | Huấn luyện mô hình AI/ML trên Cloud (Colab GPU) & lập trình Backend API (FastAPI) | [#13](https://github.com/iam-mia/project-qldacnttt/issues/13) | Tuần 4–6 - Dữ liệu, Huấn luyện Cloud & Mobile lõi | `@XuanMinh833`, `@HuyHoang5906` | 36.00h | 2026-12-26 | 2027-01-15 | `Depends on #9, #10, #12` | `Todo` |
| `3.3` | Lập trình Mobile App (React Native / Expo) các luồng lõi & kết nối API | [#14](https://github.com/iam-mia/project-qldacnttt/issues/14) | Tuần 4–6 - Dữ liệu, Huấn luyện Cloud & Mobile lõi | `@HuyHoang5906`, `@XuanMinh833` | 38.00h | 2026-12-26 | 2027-01-15 | `Depends on #9, #13` | `Todo` |
| `3.4` | Tích hợp các thành phần hệ thống, kiểm thử tích hợp & họp định kỳ giải quyết rủi ro | [#15](https://github.com/iam-mia/project-qldacnttt/issues/15) | Tuần 4–6 - Dữ liệu, Huấn luyện Cloud & Mobile lõi | `@ahnhtu22`, `@iam-mia` | 16.00h | 2026-12-26 | 2027-01-15 | `Depends on #13, #14` | `Todo` |
| `4.1` | Hoàn thiện luồng phản hồi Thích/Không thích, cá nhân hoá & lịch sử mặc trên Mobile | [#16](https://github.com/iam-mia/project-qldacnttt/issues/16) | Tuần 7–8 - Hoàn thiện Mobile, kiểm thử & thực nghiệm | `@HuyHoang5906`, `@XuanMinh833` | 21.00h | 2027-01-16 | 2027-01-29 | `Depends on #15` | `Todo` |
| `4.2` | Kiểm thử toàn diện chức năng Mobile/API, hiệu năng (`<= 3s`) & lập Test Report | [#17](https://github.com/iam-mia/project-qldacnttt/issues/17) | Tuần 7–8 - Hoàn thiện Mobile, kiểm thử & thực nghiệm | `@ahnhtu22` | 22.00h | 2027-01-16 | 2027-01-29 | `Depends on #11, #16` | `Todo` |
| `4.3` | Kiểm thử hồi quy, khắc phục lỗi (Bug fixing) & viết lại tài liệu hướng dẫn (`README`, `.env.example`) | [#18](https://github.com/iam-mia/project-qldacnttt/issues/18) | Tuần 7–8 - Hoàn thiện Mobile, kiểm thử & thực nghiệm | `@iam-mia`, `@HuyHoang5906`, `@ahnhtu22` | 18.00h | 2027-01-16 | 2027-01-29 | `Depends on #17` | `Todo` |
| `4.4` | Triển khai thực nghiệm trên `>= 10` người dùng thử Mobile App & thu thập dữ liệu đo lường | [#19](https://github.com/iam-mia/project-qldacnttt/issues/19) | Tuần 7–8 - Hoàn thiện Mobile, kiểm thử & thực nghiệm | `@tuankhanh594`, `@ahnhtu22` | 18.00h | 2027-01-16 | 2027-01-29 | `Depends on #18` | `Todo` |
| `5.1` | Phân tích số liệu thực nghiệm (`MT3`, `MT4`, `MT5`) & hoàn thiện báo cáo thử nghiệm | [#20](https://github.com/iam-mia/project-qldacnttt/issues/20) | Tuần 9–10 - Tổng kết & nghiệm thu | `@tuankhanh594`, `@ahnhtu22` | 14.00h | 2027-01-30 | 2027-02-12 | `Depends on #19` | `Todo` |
| `5.2` | Viết báo cáo NCKH (`baocao_doan.pdf`), chuẩn bị slide và kịch bản bảo vệ | [#21](https://github.com/iam-mia/project-qldacnttt/issues/21) | Tuần 9–10 - Tổng kết & nghiệm thu | `@iam-mia`, `@tuankhanh594` | 23.00h | 2027-01-30 | 2027-02-12 | `Depends on #20` | `Todo` |
| `5.3` | Rà soát chuẩn Git/GitHub, kiểm tra chéo hồ sơ QLDA & bàn giao nghiệm thu | [#22](https://github.com/iam-mia/project-qldacnttt/issues/22) | Tuần 9–10 - Tổng kết & nghiệm thu | `@iam-mia` | 14.00h | 2027-01-30 | 2027-02-12 | `Depends on #21` | `Todo` |

---

## 2. Xác Nhận Không Bao Gồm Hạng Mục Ngoài Phạm Vi (Out-of-Scope)

- Các hạng mục *Out-of-Scope* tại `02_tuyen_bo_pham_vi.md` (AR/VR 3D Virtual Try-On, phát hành App Store/Google Play thương mại, huấn luyện mô hình lớn từ đầu, TMĐT, mạng xã hội) **không được tạo thành Issue thực thi**.
- Yêu cầu phát sinh ngoài phạm vi được mô phỏng kiểm soát riêng tại Issue `[CR-01]` ([#23](https://github.com/iam-mia/project-qldacnttt/issues/23)).
