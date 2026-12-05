# 01. Tổng Quan Và Mục Tiêu Dự Án

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin · **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án từ đề tài NCKH
> **Người phụ trách tệp:** Vũ Tuấn Khanh (STT 2) · **Phiên bản:** 0.1 · **Ngày:** 05/12/2026
>
> *Ghi chú:* Các mục đánh dấu **[Giả định]** là đề xuất ban đầu của người soạn, cần nhóm thống nhất trước khi nộp.

---

## 1. Thông Tin Đề Tài

| Hạng mục | Nội dung |
| :--- | :--- |
| **Tên đề tài NCKH** | Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng |
| **Tên dự án (viết tắt)** | SmartOutfit **[Giả định]** |
| **Giảng viên hướng dẫn** | ThS. Đỗ Oanh Cường |
| **Quản lý dự án (PM)** | Phùng Minh Anh |
| **Thành viên** | Vũ Tuấn Khanh, Đặng Xuân Minh, Vũ Huy Hoàng, Trần Thị Anh Thư |
| **Thời gian thực hiện** | 12 tuần trong học kỳ **[Giả định]** |

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn

### 2.1. Bối cảnh
- Sinh viên và người đi làm thường mất **10–20 phút mỗi ngày** để chọn trang phục, nhất là khi thời tiết thay đổi hoặc có sự kiện cần ăn mặc phù hợp **[Giả định – cần khảo sát xác nhận]**.
- Tủ đồ ngày càng nhiều món nhưng người dùng chỉ mặc lặp lại một phần nhỏ; nhiều món ít khi được dùng tới.
- Việc phối đồ chủ yếu dựa vào cảm tính và trí nhớ, chưa tận dụng dữ liệu sẵn có như thời tiết, lịch sinh hoạt và lịch sử đã mặc.
- Các ứng dụng thời trang hiện nay chủ yếu hướng tới bán hàng, ít ứng dụng tập trung vào việc **gợi ý từ chính tủ đồ của người dùng**.

### 2.2. Bài toán cần giải quyết
> Làm thế nào để người dùng chọn được bộ trang phục phù hợp với **thời tiết**, **dịp sử dụng** và **sở thích cá nhân** từ những món đồ họ đang có, trong thời gian ngắn nhất?

Các vấn đề cụ thể:
1. **Mất thời gian lựa chọn:** phải thử và loại nhiều phương án mỗi ngày.
2. **Phối đồ chưa phù hợp:** không hợp thời tiết hoặc tính chất sự kiện.
3. **Lãng phí tủ đồ:** nhiều món không được dùng, mặc lặp lại một vài bộ quen thuộc.
4. **Thiếu dữ liệu cá nhân hoá:** chưa có công cụ ghi nhận sở thích và lịch sử mặc để cải thiện lựa chọn.

### 2.3. Hướng tiếp cận đề xuất
Xây dựng mẫu thử (prototype) hệ thống cho phép người dùng **số hoá tủ đồ**, sau đó hệ thống **kết hợp thông tin thời tiết, dịp sử dụng, sở thích và lịch sử mặc** để đề xuất các bộ phối đồ. Giai đoạn đầu dùng luật phối đồ (rule-based), sau đó bổ sung cá nhân hoá dựa trên phản hồi của người dùng **[Giả định]**.

---

## 3. Mục Tiêu Dự Án

### 3.1. Mục tiêu tổng quát
Nghiên cứu và xây dựng mẫu thử hệ thống gợi ý trang phục cá nhân giúp người dùng **rút ngắn thời gian chọn trang phục**, đồng thời vận dụng đầy đủ quy trình quản lý dự án CNTT (khởi tạo, lập kế hoạch, thực thi, giám sát, kết thúc).

### 3.2. Mục tiêu cụ thể theo tiêu chí SMART **[Giả định – chỉ tiêu cần nhóm thống nhất]**

| Mã | Mục tiêu | S – Cụ thể | M – Đo lường | A – Khả thi | R – Liên quan | T – Thời hạn |
| :-: | :--- | :--- | :--- | :--- | :--- | :-: |
| MT1 | Số hoá tủ đồ | Người dùng thêm/sửa/xoá món đồ kèm ảnh và thuộc tính (loại, màu, chất liệu, mùa, mức độ trang trọng) | Một người dùng nhập được ≥ 20 món đồ; thao tác thêm 1 món ≤ 1 phút | Dùng form và chụp ảnh, không cần nhận diện tự động | Là dữ liệu đầu vào bắt buộc cho gợi ý | Tuần 8 |
| MT2 | Gợi ý theo thời tiết và dịp | Đề xuất bộ phối dựa trên nhiệt độ, thời tiết (API miễn phí) và dịp sử dụng | Mỗi yêu cầu trả về ≥ 3 bộ phối trong ≤ 3 giây | Luật phối đồ rule-based, API thời tiết gói free | Giải quyết trực tiếp vấn đề 1 và 2 | Tuần 9 |
| MT3 | Rút ngắn thời gian lựa chọn | So sánh thời gian chọn đồ trước và sau khi dùng hệ thống | Giảm ≥ 30% thời gian chọn trung bình trên ≥ 10 người dùng thử | Thử nghiệm trong 1 tuần với bạn bè, sinh viên | Là mục tiêu chính của đề tài | Tuần 11 |
| MT4 | Mức độ phù hợp của gợi ý | Người dùng đánh giá thích/không thích từng gợi ý | ≥ 70% gợi ý được đánh giá "phù hợp" | Có cơ chế phản hồi đơn giản trong ứng dụng | Đo chất lượng hệ thống gợi ý | Tuần 11 |
| MT5 | Tận dụng tủ đồ | Hệ thống hạn chế gợi ý lặp lại món vừa mặc | ≥ 60% số món trong tủ đồ được gợi ý ít nhất 1 lần trong 2 tuần thử nghiệm | Dùng lịch sử mặc để xoay vòng | Giải quyết vấn đề 3 | Tuần 11 |
| MT6 | Hoàn thành hồ sơ quản lý dự án | Đủ tài liệu phạm vi, WBS, RACI, kế hoạch, rủi ro, báo cáo | 100% tài liệu nộp đúng hạn, đúng thư mục và nhánh nhóm | Phân công mỗi thành viên phụ trách tệp riêng | Yêu cầu của học phần | Tuần 12 |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến

| Mã | Sản phẩm | Mô tả ngắn |
| :-: | :--- | :--- |
| SP1 | **Mẫu thử ứng dụng gợi ý trang phục** | Ứng dụng (web hoặc mobile) gồm: tài khoản và hồ sơ sở thích, quản lý tủ đồ số, gợi ý bộ phối theo thời tiết và dịp, phản hồi thích/không thích, lịch sử trang phục **[Giả định: nền tảng cụ thể do nhóm chọn]** |
| SP2 | **Bộ luật và mô hình gợi ý** | Tập luật phối đồ (màu sắc, loại đồ, mức độ trang trọng, nhiệt độ) và cơ chế cá nhân hoá từ phản hồi |
| SP3 | **Cơ sở dữ liệu tủ đồ mẫu** | Dữ liệu món đồ và bộ phối dùng để demo và thử nghiệm |
| SP4 | **Báo cáo thử nghiệm người dùng** | Số liệu đo MT3, MT4, MT5 trên nhóm người dùng thử |
| SP5 | **Hồ sơ quản lý dự án và báo cáo NCKH** | Tài liệu phạm vi, WBS, RACI, kế hoạch, rủi ro, báo cáo tổng kết và slide thuyết trình |

*Chi tiết tiêu chí nghiệm thu từng sản phẩm xem tệp `02_tuyen_bo_pham_vi.md`.*

---

## 5. Các Bên Liên Quan Chính (Stakeholders)

| Bên liên quan | Vai trò trong dự án | Mong đợi / Lợi ích | Mức ảnh hưởng | Mức quan tâm |
| :--- | :--- | :--- | :-: | :-: |
| ThS. Đỗ Oanh Cường | Giảng viên hướng dẫn, nhà tài trợ, người nghiệm thu | Dự án đúng quy trình QLDA, hồ sơ đầy đủ, đúng hạn, có giá trị NCKH | Cao | Cao |
| Phùng Minh Anh | Quản lý dự án (PM) | Kiểm soát tiến độ, điều phối nhóm, tổng hợp tài liệu | Cao | Cao |
| Vũ Tuấn Khanh, Đặng Xuân Minh, Vũ Huy Hoàng, Trần Thị Anh Thư | Thành viên nhóm thực hiện | Phân công rõ ràng, khối lượng hợp lý, được ghi nhận đóng góp | Trung bình | Cao |
| Người dùng thử nghiệm (sinh viên, người đi làm) | Người dùng cuối, cung cấp phản hồi | Gợi ý nhanh, phù hợp, dễ sử dụng, bảo mật ảnh và dữ liệu cá nhân | Trung bình | Trung bình |
| Nhà cung cấp API thời tiết (ví dụ OpenWeatherMap) **[Giả định]** | Bên cung cấp dữ liệu bên ngoài | Sử dụng đúng điều khoản và giới hạn gói miễn phí | Thấp | Thấp |
| Hội đồng đánh giá NCKH / Khoa **[Giả định]** | Đánh giá kết quả nghiên cứu | Kết quả có tính mới, có số liệu thực nghiệm | Cao | Trung bình |

---

## 6. Liên Kết Với Các Tệp Khác Của Task 01

| Tệp | Nội dung | Người phụ trách **[Giả định – theo phân công của nhóm trưởng]** |
| :--- | :--- | :--- |
| `01_tong_quan_va_muc_tieu.md` | Tổng quan và mục tiêu (tệp này) | Vũ Tuấn Khanh |
| `02_tuyen_bo_pham_vi.md` | Tuyên bố phạm vi, sản phẩm bàn giao, tiêu chí nghiệm thu | Đặng Xuân Minh |
| `03_wbs_phan_ra_cong_viec.md` | WBS 3 cấp và từ điển WBS | Vũ Huy Hoàng |
| `04_raci_va_kiem_soat_pham_vi.md` | Ma trận RACI và quy trình kiểm soát thay đổi | [Cập nhật theo phân công của nhóm trưởng] |
