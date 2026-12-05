# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`) · **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án từ đề tài NCKH
> **Người phụ trách tệp:** Đặng Xuân Minh (STT 3 – MSSV: `2251172421`) · **Phiên bản:** 0.1 · **Ngày:** 05/12/2026
>
> *Ghi chú:* Tài liệu này cụ thể hoá phạm vi, danh mục sản phẩm bàn giao và tiêu chí nghiệm thu dựa trên định hướng tại tệp `01_tong_quan_va_muc_tieu.md`. Các mục đánh dấu **[Giả định]** cần được nhóm và PM thống nhất trước khi chốt hồ sơ nộp bài.

---

## 1. Thông Tin Chung Dự Án

| Hạng mục | Nội dung |
| :--- | :--- |
| **Tên đề tài NCKH** | Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng |
| **Tên dự án (viết tắt)** | SmartOutfit **[Giả định]** |
| **Giảng viên hướng dẫn** | ThS. Đỗ Oanh Cường |
| **Quản lý dự án (PM)** | Phùng Minh Anh |
| **Người lập tuyên bố phạm vi** | Đặng Xuân Minh |
| **Thời gian thực hiện dự kiến** | 12 tuần trong học kỳ **[Giả định]** |

---

## 2. Mục Đích Và Mô Tả Phạm Vi Sản Phẩm

### 2.1. Mục đích của Tuyên bố phạm vi
Tài liệu này thiết lập ranh giới rõ ràng về những gì dự án **sẽ thực hiện** và **không thực hiện**, làm căn cứ để:
- Phân rã công việc (WBS) và ước lượng tiến độ, nguồn lực ở các giai đoạn sau.
- Kiểm soát thay đổi phạm vi (tránh phát sinh tính năng ngoài kế hoạch – *Scope Creep*).
- Làm tiêu chuẩn nghiệm thu các sản phẩm bàn giao của nhóm.

### 2.2. Mô tả phạm vi sản phẩm (Product Scope Description)
Hệ thống **SmartOutfit** (mẫu thử – *prototype*) hỗ trợ người dùng cá nhân quản lý tủ đồ số và nhận gợi ý bộ phối trang phục nhanh chóng dựa trên:
- **Thuộc tính món đồ trong tủ đồ cá nhân:** loại trang phục, màu sắc, chất liệu, mùa phù hợp, mức độ trang trọng, hình ảnh minh họa.
- **Ngữ cảnh sử dụng:** điều kiện thời tiết/nhiệt độ tại thời điểm gợi ý (thông qua API thời tiết) và dịp sử dụng (đi học, đi làm, đi chơi, dự tiệc...).
- **Cá nhân hoá:** ghi nhận phản hồi thích/không thích của người dùng và lịch sử trang phục đã mặc để giảm trùng lặp và tăng độ phù hợp theo thời gian.

---

## 3. Ranh Giới Phạm Vi Dự Án

### 3.1. Trong phạm vi dự án (In-Scope)
1. **Khối hồ sơ Quản lý dự án CNTT & NCKH:**
   - Khởi tạo dự án: Tổng quan, mục tiêu SMART, xác định các bên liên quan, tuyên bố phạm vi.
   - Lập kế hoạch: WBS, ma trận phân công RACI, lịch trình tiến độ, kế hoạch nhân lực và ước lượng chi phí/nguồn lực.
   - Giám sát & kiểm soát: Sổ đăng ký rủi ro (*Risk Register*), quy trình kiểm soát thay đổi, biên bản họp/báo cáo tiến độ.
   - Kết thúc dự án: Báo cáo tổng kết đồ án (`baocao_doan.pdf`) và slide thuyết trình.
2. **Khối nghiên cứu & mẫu thử hệ thống (Prototype):**
   - Chức năng quản lý tài khoản và hồ sơ sở thích người dùng cơ bản.
   - Chức năng số hoá tủ đồ (thêm, sửa, xóa, xem danh sách và lọc món đồ kèm ảnh và thuộc tính).
   - Bộ luật phối đồ (*rule-based*) kết hợp dữ liệu thời tiết (gói API miễn phí) và dịp sử dụng để trả về gợi ý bộ phối.
   - Cơ chế ghi nhận phản hồi thích/không thích và lịch sử trang phục đã chọn/đã mặc.
   - Bộ dữ liệu tủ đồ mẫu phục vụ demo và thử nghiệm.
   - Thử nghiệm đánh giá hiệu quả trên nhóm người dùng thử (đo thời gian chọn đồ, mức độ phù hợp và tỷ lệ tận dụng tủ đồ).

### 3.2. Ngoài phạm vi dự án (Out-of-Scope)
Để đảm bảo tính khả thi trong khung thời gian 12 tuần, dự án **không** bao gồm các hạng mục sau:
- **Không** tích hợp chức năng mua sắm, thanh toán trực tuyến, giỏ hàng hoặc liên kết sàn thương mại điện tử.
- **Không** xây dựng tính năng thử đồ ảo 3D / AR (*Virtual Try-On*) hoặc tạo ảnh người mẫu mặc đồ bằng mô hình sinh ảnh phức tạp.
- **Không** bắt buộc huấn luyện mô hình Computer Vision / Deep Learning tự động nhận diện chi tiết trang phục từ ảnh chụp (người dùng nhập/chọn thuộc tính qua biểu mẫu để đảm bảo độ chính xác và tiến độ).
- **Không** tích hợp mạng xã hội (chia sẻ công khai, bình luận, kết bạn, bảng tin cộng đồng).
- **Không** triển khai hạ tầng chịu tải lớn ở quy mô thương mại; hệ thống dừng ở mức mẫu thử phục vụ nghiên cứu, demo và thử nghiệm đánh giá.

---

## 4. Danh Mục Sản Phẩm Bàn Giao Và Tiêu Chí Nghiệm Thu

Các sản phẩm dưới đây tương ứng trực tiếp với bảng sản phẩm cốt lõi (`SP1`–`SP5`) và mục tiêu (`MT1`–`MT6`) đã nêu trong `01_tong_quan_va_muc_tieu.md`:

| Mã SP | Sản phẩm bàn giao | Thành phần / Tài liệu cụ thể | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :---: | :--- | :--- | :--- |
| **SP1** | **Mẫu thử ứng dụng gợi ý trang phục** | Mã nguồn (backend/frontend/database) hoặc bản prototype chạy được cho luồng chính | - Người dùng thêm/sửa/xóa được ≥ 20 món đồ vào tủ đồ; thao tác thêm 1 món hoàn thành trong ≤ 1 phút (**MT1**).<br>- Mỗi yêu cầu gợi ý trả về ≥ 3 bộ phối trong thời gian ≤ 3 giây (**MT2**).<br>- Ghi nhận được phản hồi thích/không thích và lưu lịch sử trang phục đã chọn. |
| **SP2** | **Bộ luật và mô hình gợi ý** | Tài liệu đặc tả luật phối đồ + mã nguồn xử lý gợi ý | - Có tập luật rõ ràng kết hợp ít nhất 4 nhóm yếu tố: loại đồ, màu sắc, mức độ trang trọng, thời tiết/nhiệt độ.<br>- Có cơ chế ưu tiên/loại trừ dựa trên lịch sử mặc gần nhất và phản hồi người dùng. |
| **SP3** | **Cơ sở dữ liệu tủ đồ mẫu** | Bộ dữ liệu mẫu (JSON/SQL/CSV) các món đồ và bộ phối | - Dữ liệu đủ đa dạng về loại trang phục (áo, quần/váy, giày, phụ kiện), màu sắc, mùa và dịp sử dụng để chạy đầy đủ kịch bản demo và kiểm thử không lỗi. |
| **SP4** | **Báo cáo thử nghiệm người dùng** | Bảng tổng hợp số liệu khảo sát, nhật ký thử nghiệm và phân tích kết quả | - Thử nghiệm trên tối thiểu **10 người dùng** (**MT3**).<br>- Thời gian chọn trang phục trung bình giảm **≥ 30%** so với trước khi dùng hệ thống (**MT3**).<br>- Tỷ lệ gợi ý được đánh giá "phù hợp" đạt **≥ 70%** (**MT4**).<br>- Tỷ lệ món đồ trong tủ đồ được gợi ý ít nhất 1 lần trong 2 tuần thử nghiệm đạt **≥ 60%** (**MT5**). |
| **SP5** | **Hồ sơ QLDA và báo cáo NCKH** | `danhsachnhom.md`, hồ sơ phạm vi, WBS, RACI, kế hoạch tiến độ/chi phí, Risk Register, `baocao_doan.pdf`, slide | - Đầy đủ 100% tài liệu theo cấu trúc quy định trong `README.md` (**MT6**).<br>- Toàn bộ tệp được lưu đúng thư mục `nhom07-66httt1/` và push đúng nhánh `nhom07-66httt1` đúng hạn, không chứa tệp rác bị cấm. |

---

## 5. Ràng Buộc Và Giả Định Dự Án

### 5.1. Ràng buộc (Constraints)
- **Thời gian:** Hoàn thành toàn bộ hồ sơ và sản phẩm minh họa trong vòng **12 tuần** theo lịch học phần **[Giả định]**.
- **Nhân lực:** Nhóm gồm **5 thành viên** làm việc bán thời gian song song với các học phần khác.
- **Chi phí:** Ngân sách phần mềm/hạ tầng bằng **0 đồng** (ưu tiên mã nguồn mở, lưu trữ cục bộ hoặc dịch vụ/API thời tiết gói miễn phí).
- **Quy chuẩn nộp bài:** Tuân thủ tuyệt đối quy trình Git/GitHub của học phần (chỉ thao tác trong `nhom07-66httt1/`, không sửa tệp gốc hay thư mục nhóm khác, không commit trực tiếp vào `main`).

### 5.2. Giả định (Assumptions)
- Các thành viên nắm được kiến thức cơ bản về Git/GitHub và công cụ soạn thảo Markdown/Office để cộng tác đồng bộ trên nhánh nhóm.
- API thời tiết miễn phí (ví dụ OpenWeatherMap) hoạt động ổn định và đáp ứng đủ hạn mức truy vấn trong quá trình phát triển và thử nghiệm **[Giả định]**.
- Có thể huy động tối thiểu 10 người dùng (sinh viên/bạn bè) tham gia dùng thử và phản hồi trung thực trong giai đoạn kiểm thử.

---

## 6. Cơ Chế Kiểm Soát Thay Đổi Phạm Vi (Tóm Tắt)

Mọi đề xuất thêm, bớt hoặc thay đổi tính năng/tiêu chí nghiệm thu sau khi tài liệu này được nhóm thống nhất phải thực hiện theo quy trình:
1. Thành viên đề xuất nêu rõ lý do thay đổi và phần ảnh hưởng (tiến độ, khối lượng, chất lượng).
2. Nhóm trưởng (PM) cùng các thành viên đánh giá tác động đối với mốc thời gian 12 tuần.
3. Chỉ áp dụng thay đổi khi được **PM phê duyệt** và cập nhật lại phiên bản tài liệu phạm vi, WBS tương ứng *(chi tiết quy trình xem thêm tại `04_raci_va_kiem_soat_pham_vi.md`)*.
