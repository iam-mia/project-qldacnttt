# Tôn Chỉ Dự Án (Project Charter) và Tuyên Bố Phạm Vi

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (66HTTT1)
> **Người soạn:** Vũ Tuấn Khanh (STT 2) · **Phiên bản:** 0.1 (bản nháp) · **Ngày:** 05/12/2026
>
> *Ghi chú:* Các mục đánh dấu **[Giả định]** là đề xuất ban đầu của người soạn, cần nhóm thống nhất và chỉnh sửa trước khi nộp.

---

## 1. Thông Tin Chung Về Dự Án

| Hạng mục | Nội dung |
| :--- | :--- |
| **Tên dự án** | Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng |
| **Tên viết tắt** | SmartOutfit **[Giả định]** |
| **Nhà tài trợ dự án (Sponsor)** | ThS. Đỗ Oanh Cường – Giảng viên hướng dẫn |
| **Quản lý dự án (PM)** | Phùng Minh Anh |
| **Thời gian dự kiến** | 12 tuần, theo lịch học kỳ **[Giả định]** |
| **Ngân sách dự kiến** | Chi phí giả lập, chủ yếu là công sức thành viên; ưu tiên công cụ miễn phí (xem mục 8) **[Giả định]** |

---

## 2. Bối Cảnh và Lý Do Thực Hiện

Nhiều người mất từ 10 đến 20 phút mỗi sáng để chọn trang phục, nhất là khi tủ đồ nhiều món, thời tiết thay đổi hoặc có sự kiện cần ăn mặc phù hợp. Việc phối đồ thường dựa vào cảm tính, dễ lặp lại một vài bộ quen thuộc trong khi nhiều món đồ khác ít được dùng.

Dự án nghiên cứu và xây dựng mẫu thử (prototype) một hệ thống gợi ý trang phục cá nhân: người dùng số hoá tủ đồ của mình, hệ thống kết hợp thông tin thời tiết, dịp sử dụng và sở thích cá nhân để đề xuất các bộ phối đồ phù hợp, qua đó rút ngắn thời gian lựa chọn.

---

## 3. Mục Tiêu Dự Án

### 3.1. Mục tiêu tổng quát
Xây dựng mẫu thử hệ thống gợi ý trang phục giúp người dùng chọn được bộ đồ phù hợp nhanh hơn, đồng thời vận dụng đầy đủ quy trình quản lý dự án CNTT (khởi tạo, lập kế hoạch, thực thi, giám sát, kết thúc).

### 3.2. Mục tiêu cụ thể (SMART) **[Giả định – chỉ tiêu cần nhóm thống nhất]**
| # | Mục tiêu | Chỉ số đo lường | Thời hạn |
| :-: | :--- | :--- | :-: |
| M1 | Cho phép người dùng số hoá tủ đồ | Thêm/sửa/xoá món đồ kèm ảnh, loại, màu, chất liệu, mùa | Tuần 8 |
| M2 | Gợi ý bộ phối đồ theo thời tiết và dịp | Mỗi lần yêu cầu trả về tối thiểu 3 bộ phối | Tuần 9 |
| M3 | Rút ngắn thời gian chọn đồ | Thời gian chọn trung bình giảm ≥ 30% trong thử nghiệm với ≥ 10 người | Tuần 11 |
| M4 | Mức độ hài lòng với gợi ý | ≥ 70% gợi ý được người dùng thử nghiệm đánh giá "phù hợp" | Tuần 11 |
| M5 | Hoàn thiện bộ hồ sơ quản lý dự án | Đủ Charter, WBS, Gantt, Risk Register, biên bản họp, báo cáo tổng kết | Tuần 12 |

---

## 4. Tuyên Bố Phạm Vi (Scope Statement)

### 4.1. Trong phạm vi (In-scope)
1. **Quản lý tài khoản:** đăng ký, đăng nhập, hồ sơ cá nhân (giới tính, phong cách ưa thích, màu yêu thích).
2. **Quản lý tủ đồ số:** thêm món đồ bằng ảnh chụp, gắn thuộc tính (loại, màu, chất liệu, mùa, mức độ trang trọng).
3. **Gợi ý trang phục:** đề xuất bộ phối dựa trên thời tiết (qua API thời tiết miễn phí), dịp sử dụng (đi học, đi làm, đi chơi, sự kiện) và lịch sử mặc.
4. **Phản hồi người dùng:** thích / không thích / đã mặc, dùng để cải thiện gợi ý ở lần sau.
5. **Lịch sử trang phục:** lưu các bộ đã mặc, tránh gợi ý lặp lại trong thời gian ngắn.
6. **Hồ sơ quản lý dự án:** đầy đủ theo cấu trúc thư mục `docs/` của học phần.

### 4.2. Ngoài phạm vi (Out-of-scope)
- Chức năng mua sắm, thanh toán hoặc liên kết sàn thương mại điện tử.
- Nhận diện món đồ hoàn toàn tự động bằng mô hình học sâu tự huấn luyện (chỉ ở mức thử nghiệm nếu còn thời gian).
- Phát hành ứng dụng lên App Store / Google Play.
- Mạng xã hội, chia sẻ bộ phối cho người khác.

### 4.3. Sản phẩm bàn giao (Deliverables)
| Mã | Sản phẩm | Vị trí lưu |
| :-: | :--- | :--- |
| D1 | Tôn chỉ dự án và tuyên bố phạm vi (tài liệu này) | `docs/01_project_charter/` |
| D2 | WBS, biểu đồ Gantt, kế hoạch chi phí và nhân lực | `docs/02_ke_hoach/` |
| D3 | Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ | `docs/03_giam_sat_rui_ro/` |
| D4 | Mẫu thử hệ thống gợi ý trang phục | `src/` |
| D5 | Báo cáo tổng kết và slide thuyết trình | `docs/baocao_doan.pdf` |

### 4.4. Tiêu chí nghiệm thu
- Mẫu thử chạy được các chức năng 4.1 (mục 1 đến 5) trên môi trường demo.
- Đạt tối thiểu mục tiêu M1, M2 và M5; M3, M4 có số liệu thử nghiệm thực tế kèm theo.
- Hồ sơ nộp đúng thư mục `nhom07-66httt1/`, đúng nhánh và đúng quy chuẩn của học phần.

---

## 5. Các Bên Liên Quan (Stakeholders)

| Bên liên quan | Vai trò | Mong đợi chính |
| :--- | :--- | :--- |
| ThS. Đỗ Oanh Cường | Nhà tài trợ, giảng viên hướng dẫn, người nghiệm thu | Dự án tuân thủ quy trình QLDA, hồ sơ đầy đủ, đúng hạn |
| Phùng Minh Anh | Quản lý dự án (PM) | Điều phối nhóm, kiểm soát tiến độ, tổng hợp tài liệu |
| Vũ Tuấn Khanh, Đặng Xuân Minh, Vũ Huy Hoàng, Trần Thị Anh Thư | Thành viên nhóm dự án | Phân công rõ ràng, khối lượng hợp lý, được ghi nhận đóng góp |
| Người dùng thử nghiệm (sinh viên, người đi làm) | Người dùng cuối | Gợi ý nhanh, phù hợp, ứng dụng dễ dùng |

*Vai trò chi tiết từng thành viên (BA, Dev, QA, ...) cập nhật theo `danhsachnhom.md`.*

---

## 6. Mốc Thời Gian Chính (Milestones) **[Giả định]**

| Mốc | Nội dung | Tuần |
| :-: | :--- | :-: |
| MS1 | Phê duyệt tôn chỉ dự án và phạm vi | 1–2 |
| MS2 | Hoàn thành kế hoạch (WBS, Gantt, chi phí, rủi ro) | 3 |
| MS3 | Hoàn thành phân tích yêu cầu và thiết kế hệ thống | 5 |
| MS4 | Hoàn thành mẫu thử phiên bản 1 (tủ đồ + gợi ý cơ bản) | 8 |
| MS5 | Thử nghiệm với người dùng, thu thập số liệu M3, M4 | 10–11 |
| MS6 | Nộp báo cáo tổng kết, thuyết trình, mở Pull Request nộp bài | 12 |

---

## 7. Giả Định và Ràng Buộc

### 7.1. Giả định
- Các thành viên tham gia đầy đủ, mỗi người dành khoảng 6–8 giờ/tuần cho dự án.
- Có API thời tiết miễn phí đủ dùng cho giai đoạn demo (ví dụ OpenWeatherMap gói free).
- Tìm được ít nhất 10 người dùng thử nghiệm.

### 7.2. Ràng buộc
- **Thời gian:** gói gọn trong một học kỳ.
- **Chi phí:** không có ngân sách thực, chỉ dùng công cụ và dịch vụ miễn phí.
- **Nhân lực:** 5 thành viên, đồng thời học các học phần khác.
- **Quy chuẩn:** nộp bài qua GitHub theo hướng dẫn của học phần (nhánh `nhom07-66httt1`, chỉ thao tác trong thư mục nhóm).

---

## 8. Ước Tính Nguồn Lực và Chi Phí Sơ Bộ **[Giả định]**

| Hạng mục | Ước tính | Ghi chú |
| :--- | :--- | :--- |
| Nhân lực | 5 người × 12 tuần × ~7 giờ ≈ 420 giờ công | Chi tiết theo WBS ở `02_ke_hoach/` |
| Công cụ quản lý | GitHub, Trello/Jira (free), Excel / MS Project, Draw.io | Miễn phí với tài khoản sinh viên |
| Hạ tầng demo | Firebase / Supabase gói free hoặc máy cá nhân | 0 đồng |
| API bên ngoài | API thời tiết gói free | 0 đồng |

---

## 9. Rủi Ro Cấp Cao

| # | Rủi ro | Khả năng | Ảnh hưởng | Hướng xử lý sơ bộ |
| :-: | :--- | :-: | :-: | :--- |
| R1 | Trễ tiến độ do trùng lịch thi, bài tập các môn khác | Cao | Cao | Chia nhỏ công việc, họp tiến độ hằng tuần, có người dự phòng |
| R2 | Chất lượng gợi ý chưa tốt do ít dữ liệu tủ đồ | Trung bình | Cao | Bắt đầu bằng luật phối đồ (rule-based), bổ sung dần phản hồi người dùng |
| R3 | Thành viên thiếu kỹ năng công nghệ được chọn | Trung bình | Trung bình | Chọn công nghệ quen thuộc, chia sẻ tài liệu nội bộ |
| R4 | API thời tiết giới hạn lượt gọi hoặc ngừng dịch vụ | Thấp | Trung bình | Lưu đệm kết quả, có phương án nhập thời tiết thủ công |
| R5 | Xung đột khi làm việc chung trên Git | Trung bình | Thấp | Luôn `git pull` trước khi sửa, mỗi người phụ trách tệp riêng |

*Chi tiết đầy đủ được quản lý trong Sổ đăng ký rủi ro tại `docs/03_giam_sat_rui_ro/`.*

---

## 10. Phê Duyệt

| Vai trò | Họ và tên | Chữ ký / Xác nhận | Ngày |
| :--- | :--- | :--- | :--- |
| Nhà tài trợ / Giảng viên hướng dẫn | ThS. Đỗ Oanh Cường | | |
| Quản lý dự án | Phùng Minh Anh | | |
| Người soạn thảo | Vũ Tuấn Khanh | | 05/12/2026 |
