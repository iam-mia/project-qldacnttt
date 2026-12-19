# 07. Phân Tích Skill Matrix, Skill Gap Và SPOF

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người lập:** Vũ Tuấn Khanh (`tuankhanh594` – BA) · **Phiên bản:** 0.9 (dự thảo, chờ cả nhóm xác nhận và PM duyệt) · **Ngày:** 19/12/2026  
> **Tham chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3), `02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `02_bang_anh_xa_wbs_issues.md`.

**Kết luận chính:**
- Có **3 Skill Gap**: ghép FE–BE–DB ở `3.4` (thiếu 2 mức), hỗ trợ Frontend ở `3.3` (thiếu 1 mức), chạy thử trên máy sạch ở `4.3` (thiếu 1 mức).
- Có **3 SPOF**: Frontend (Dev), Engine gợi ý (Tech Lead) và kiểm thử toàn diện `4.2` (QA). SPOF thứ ba là phát hiện mới, hiện chưa có người dự phòng.
- Giờ học chưa có trong PERT. Đề xuất cộng **8.50h**: tổng `E` từ `280.00h` lên `288.50h`, vẫn trong quỹ `342.00h`.
- Số liệu ở Mục 5 và 6 là **đề xuất `CR-03`**. Đường cơ sở `280.00h` giữ nguyên cho tới khi PM duyệt.

---

## 1. Thang Điểm Và Skill Matrix

| Mức | Năng lực tương ứng |
| :-: | :--- |
| 1 | Chưa biết hoặc cần hướng dẫn nhiều |
| 2 | Hiểu cơ bản, chưa tự làm trọn vẹn |
| 3 | Làm được công việc cơ bản độc lập |
| 4 | Thành thạo, xử lý được vấn đề phức tạp |
| 5 | Chuyên gia, có thể hỗ trợ người khác |

Điểm lấy nguyên từ Mục 3 của tệp `01`. Hai cột cuối đếm số người đạt từng mức.

| Kỹ năng | PM<br>Minh Anh | BA<br>Tuấn Khanh | TL<br>Xuân Minh | Dev<br>Huy Hoàng | QA<br>Anh Thư | Số người `>= 3` | Số người `>= 4` |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `K1` Quản lý dự án, WBS, Git/GitHub | 4 | 3 | 4 | 3 | 3 | 5 | 2 |
| `K2` Nghiệp vụ & khảo sát | 3 | 4 | 3 | 2 | 3 | 4 | **1** (BA) |
| `K3` Kiến trúc, ERD, API | 2 | 2 | 4 | 3 | 2 | 2 | **1** (TL) |
| `K4` Thuật toán gợi ý | 2 | 2 | 4 | 3 | 2 | 2 | **1** (TL) |
| `K5` Backend FastAPI | 2 | 1 | 4 | 4 | 2 | 2 | 2 |
| `K6` Frontend Next.js | 2 | 2 | 3 | 4 | 2 | 2 | **1** (Dev) |
| `K7` Kiểm thử | 3 | 3 | 3 | 3 | 4 | 5 | **1** (QA) |
| `K8` Báo cáo & thuyết trình | 4 | 4 | 3 | 3 | 4 | 5 | 3 |

**Nhận xét:** không ai đạt mức 5. `K3`–`K6` chỉ có Tech Lead và Dev từ mức 3 trở lên, nên toàn bộ phần kỹ thuật dựa vào hai người.

---

## 2. Phân Tích Skill Gap

**Skill Gap** xảy ra khi mức kỹ năng của người phụ trách **thấp hơn** mức WBS yêu cầu.

**Quy ước mức yêu cầu** (nhóm cần thống nhất):
- **Mức 4** cho phần việc chính của gói rủi ro cao (`sigma >= 2.50h`), vì phải xử lý vấn đề phức tạp.
- **Mức 3** cho các gói còn lại và cho phần hỗ trợ chiếm `<= 25%` giờ của gói.

Bảng dùng phân công sau cân bằng tải (tệp `03`, Mục 2). Không xét 8 gói đã xong: `1.1`–`1.6`, `2.3`, `2.4`.

| WBS | Phần việc | Phụ trách | Kỹ năng | Yêu cầu | Hiện có | Gap |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: |
| `2.1` | Kế hoạch tiến độ, sổ rủi ro | PM | `K1` | 3 | 4 | 0 |
| `2.2` | Đặc tả nghiệp vụ, bảng khảo sát | BA | `K2` | 3 | 4 | 0 |
| `2.5` | Test Plan, Test Cases | QA | `K7` | 3 | 4 | 0 |
| `3.1` | Thu thập, làm sạch, gán nhãn (`10h`) | BA | `K2` | 4 | 4 | 0 |
| `3.1` | Script CSDL, seed (`4h`) | TL | `K5` | 3 | 4 | 0 |
| `3.1` | Chuẩn hoá ảnh (`2h`) | Dev | `K5` | 3 | 4 | 0 |
| `3.2` | Engine gợi ý (`14h`) | TL | `K4` | 4 | 4 | 0 |
| `3.2` | API CRUD, upload ảnh (`14h`) | Dev | `K5` | 4 | 4 | 0 |
| `3.3` | Luồng giao diện chính (`22h`) | Dev | `K6` | 4 | 4 | 0 |
| **`3.3`** | **Layout, component dùng chung (`8h`)** | **TL** | **`K6`** | **4** | **3** | **−1** |
| `3.4` | Kiểm thử E2E (`8h`) | QA | `K7` | 4 | 4 | 0 |
| `3.4` | Điều phối, họp rủi ro (`6h`) | PM | `K1` | 4 | 4 | 0 |
| **`3.4`** | **Ghép FE–BE–DB (`5h` trong cơ sở ước lượng)** | **QA, PM** | **`K5`, `K6`** | **4** | **2** | **−2** |
| `4.1` | UI/API phản hồi, lịch sử mặc (`12h`) | Dev | `K5`, `K6` | 4 | 4 | 0 |
| `4.1` | Tinh chỉnh trọng số (`4h`) | TL | `K4` | 3 | 4 | 0 |
| `4.2` | Chạy Test Cases, đo hiệu năng (`18h`) | QA | `K7` | 4 | 4 | 0 |
| `4.3` | Viết lại tài liệu hướng dẫn (`8h`) | PM | `K8` | 4 | 4 | 0 |
| **`4.3`** | **`.env.example`, chạy thử trên máy sạch (trong `8h` của PM)** | **PM** | **`K5`** | **3** | **2** | **−1** |
| `4.3` | Sửa lỗi (`4h`) | Dev | `K5`, `K6` | 4 | 4 | 0 |
| `4.3` | Kiểm thử hồi quy (`2h`) | QA | `K7` | 3 | 4 | 0 |
| `4.4` | Điều phối người dùng thử (`12h`) | BA | `K2` | 4 | 4 | 0 |
| `4.4` | Hỗ trợ đo thời gian (`4h`) | QA | `K2` | 3 | 3 | 0 |
| `5.1` | Phân tích số liệu (`8h` + `4h`) | BA, QA | `K2` | 3 | 4 / 3 | 0 |
| `5.2` | Báo cáo, slide (`14h` + `8h`) | PM, BA | `K8` | 4 | 4 / 4 | 0 |
| `5.3` | Rà soát Git, bàn giao (`12h`) | PM | `K1` | 3 | 4 | 0 |

| Mã | Gap | Vì sao đáng lo |
| :-: | :--- | :--- |
| **GAP-01** | `3.4` – ghép FE–BE–DB, thiếu 2 mức | Cơ sở ước lượng có 5h ghép hệ thống, nhưng gói chỉ giao QA và PM, đều mức 2 ở `K5`, `K6`. Gói nằm trên đường găng. |
| **GAP-02** | `3.3` – layout dùng chung, thiếu 1 mức | Cả 5 màn hình dùng lại phần này, nên lỗi sẽ lan ra toàn bộ giao diện. `sigma = 5.00h`. |
| **GAP-03** | `4.3` – chạy thử trên máy sạch, thiếu 1 mức | PM viết hướng dẫn cài đặt nhưng chưa tự dựng được FastAPI. |

---

## 3. Phân Tích SPOF

**SPOF** (*Single Point of Failure*) là gói quan trọng **chỉ có 1 người làm được** và không có người dự phòng.

**Cách xét:** gói quan trọng là gói nằm trên đường găng hoặc có `sigma >= 2.50h`. "Làm được" nghĩa là đạt mức yêu cầu ở Mục 2. Người dự phòng phải từ mức 3 trở lên.

| Mã | Gói | Người duy nhất đạt mức | Dự phòng hiện tại | Hậu quả nếu vắng | Mức độ |
| :-: | :--- | :--- | :--- | :--- | :-: |
| **SPOF-01** | Frontend: `3.3`, phần UI của `4.1` và `4.3` | Dev (`K6 = 4`) | TL mức 3, có tham gia `3.3`, `4.1`; **chưa có** ở `4.3` | Dừng giao diện, kéo trễ `3.4` và mọi gói sau | Cao |
| **SPOF-02** | Engine gợi ý: `3.2`, phần trọng số của `4.1` | TL (`K4 = 4`) | Dev mức 3, cùng gói nhưng làm phần API | Không ai tinh chỉnh được luật và trọng số | Cao |
| **SPOF-03** *(mới)* | Kiểm thử toàn diện `4.2` (`18h`), phần E2E của `3.4` | QA (`K7 = 4`) | **Không có.** Bốn người còn lại mức 3 nhưng không ai được phân công | Không có Test Report, `4.3` và `4.4` không bắt đầu được | Cao |

**Cần theo dõi, chưa xếp là SPOF:** phần gán nhãn của `3.1` và gói `4.4` cũng chỉ có BA đạt mức 4. Rủi ro thấp hơn vì gán nhãn làm theo bảng quy ước có sẵn, còn ở `4.4` QA (mức 3) trực tiếp làm cùng.

Hai gói `2.3` và `2.4` trước đây cũng chỉ Tech Lead làm được. Cả hai đã có tài liệu ngày 16/12/2026 (`a90b822`, `4a9d7bb`), nên rủi ro còn lại là chuyển giao kiến thức, gộp vào SPOF-02.

| | Skill Gap | SPOF |
| :--- | :--- | :--- |
| **Câu hỏi** | Người được giao có đủ giỏi không? | Người đó vắng thì ai làm? |
| **Ví dụ** | `3.4`: QA và PM mức 2, cần mức 4 | `4.2`: QA đủ mức 4, nhưng làm một mình |
| **Cách xử lý chính** | Đào tạo, kèm cặp, giao lại việc | Chỉ định và tập cho người dự phòng |

---

## 4. Năm Biện Pháp Xử Lý

### 4.1. Ghép cặp (Pair Work)

| Gói | Người kèm | Người được kèm | Nội dung | Xử lý |
| :-: | :--- | :--- | :--- | :-: |
| `3.4` | Dev (`K5`, `K6` = 4) | QA (`K5`, `K6` = 2) | Ngồi cùng buổi ghép, học đọc log và lỗi CORS | GAP-01 |
| `4.3` | Dev (`K5` = 4) | PM (`K5` = 2) | Dựng dự án từ đầu trên một máy chưa cài gì | GAP-03 |
| `3.3` | Dev (`K6` = 4) | TL (`K6` = 3) | Dev làm mẫu component đầu tiên, TL làm tiếp | GAP-02, SPOF-01 |
| `3.2` | TL (`K4` = 4) | Dev (`K4` = 3) | Cùng viết hàm chấm điểm và chống lặp đồ | SPOF-02 |

### 4.2. Đào tạo ngắn (Upskilling)

| Người học | Người hướng dẫn | Nội dung | Giờ | Thời điểm | Đạt khi |
| :--- | :--- | :--- | :-: | :-: | :--- |
| Dev | TL | Bộ luật và công thức chấm điểm (`#10`) | 3.00h | Tuần 3 | Tự tính tay đúng 3 ví dụ trong tài liệu `#10` |
| TL | Dev | Next.js, Tailwind CSS, responsive | 2.00h | Tuần 3 | Dựng được 1 màn hình hiển thị đúng trên PC và di động |
| QA | BA | Kịch bản đo thời gian chọn đồ | 1.50h | Tuần 5 | Đo thử trọn vẹn với 1 người |
| PM | QA | Test Plan và cách ghi lỗi | 1.00h | Tuần 5 | Chạy thử 3 Test Cases, kết quả khớp với QA |
| PM | Dev | Cài đặt và chạy dự án | 1.00h | Tuần 6 | Tự chạy được bản demo chỉ với `README.md` |

*(Bảng chỉ tính giờ của người học. Giờ của người hướng dẫn chưa cộng vào PERT, lấy từ quỹ dự phòng 15% nếu phát sinh.)*

### 4.3. Bố trí người dự phòng (Backup)

Mỗi gói quan trọng chưa hoàn thành có ít nhất 1 người dự phòng:

| Gói | Phụ trách chính | **Dự phòng** | Mức của dự phòng | Điều kiện để tiếp quản được |
| :-: | :--- | :--- | :-: | :--- |
| `2.2` | BA | **QA** | `K2` = 3 | Soát bản dự thảo SRS |
| `3.1` | BA, TL | **QA** (gán nhãn), **Dev** (script) | `K2` = 3, `K5` = 4 | Có bảng quy ước 5 nhãn |
| `3.2` – Engine | TL | **Dev** | `K4` = 3 | Học xong 3h ở Mục 4.2 |
| `3.2` – API | Dev | **TL** | `K5` = 4 | Đã đủ năng lực |
| `3.3` | Dev | **TL** | `K6` = 3 | Dev đẩy code lên nhánh sau mỗi buổi; TL có máy RAM `>= 8 GB` |
| `3.4` | Dev, QA | **TL** (ghép), **PM** (E2E) | `K5` = 4, `K7` = 3 | Có hợp đồng API `#9`; TL có máy RAM `>= 8 GB` |
| `4.1` | Dev, TL | **TL và Dev** thay nhau | `K6` = 3, `K4` = 3 | Đã ghép cặp ở `3.2`, `3.3` |
| `4.2` | QA | **PM** | `K7` = 3 | Học xong 1h ở Mục 4.2 |
| `4.3` | Dev, PM | **TL** (sửa lỗi), **QA** (tài liệu) | `K5` = 4, `K6` = 3, `K8` = 4 | Có danh sách lỗi từ `4.2` |
| `4.4` | BA | **QA** | `K2` = 3 | Đã đo thử 1 người |
| `5.1` | BA | **QA** | `K2` = 3 | Dùng chung bảng số liệu |
| `5.2` | PM | **BA** | `K8` = 4 | Dùng chung khung báo cáo |
| `5.3` | PM | **QA** | `K1` = 3 | Có checklist bàn giao |

**Ràng buộc thiết bị:** máy của TL chỉ có RAM 4 GB (tệp `01`, Mục 4), dễ thiếu RAM khi chạy song song IDE, Next.js và FastAPI. Cần chốt trước máy cho TL mượn, nếu không phương án dự phòng SPOF-01 khó dùng được khi Dev vắng.

**Khi nào dự phòng vào việc:** người phụ trách báo bận, hoặc không có commit hay cập nhật Issue trong 2 ngày khi gói đang `In Progress`.

### 4.4. Cộng giờ học vào PERT

Bản trước của tệp `01` ghi giờ đào tạo "đã tính trong `2.4` và `3.2`", nhưng cột cơ sở ước lượng của tệp `02` không có khoản này. Cách cộng và kết quả nằm ở Mục 5.

### 4.5. Điều chuyển phân công

| Gói | Trước | Sau | Lý do |
| :-: | :--- | :--- | :--- |
| `3.4` | QA `8h`, PM `6h` | **Dev `3h`, TL `2h`** (ghép hệ thống), QA `6h` (E2E), PM `3h` (họp) | Đóng GAP-01: giao cho người đạt `K5`, `K6` |
| `4.2` | QA `18h` | QA `14h`, **PM `4h`** | Đóng SPOF-03: PM chạy một phần Test Cases luồng web |
| `3.1` | BA `10h`, TL `4h`, Dev `2h` | BA `12h`, TL `4h` | Việc cắt, đổi cỡ ảnh không cần Dev; bù giờ Dev nhận ở `3.4` |

---

## 5. PERT Sau Khi Cộng Giờ Học (Đề Xuất `CR-03`)

**Cách cộng:** với `L` giờ học, lấy `M mới = M + L` và `P mới = P + 2L` (trường hợp xấu phải học gấp đôi), giữ nguyên `O`. Khi đó `E` tăng đúng `L` giờ.

| WBS | `L` (h) | `O` | `M` cũ → mới | `P` cũ → mới | `E` cũ → mới | `sigma` cũ → mới |
| :-: | ---: | ---: | :-: | :-: | :-: | :-: |
| `3.2` | 3.00 | 18.00 | 25.50 → 28.50 | 48.00 → 54.00 | 28.00 → **31.00** | 5.00 → 6.00 |
| `3.3` | 2.00 | 20.00 | 27.50 → 29.50 | 50.00 → 54.00 | 30.00 → **32.00** | 5.00 → 5.67 |
| `4.2` | 1.00 | 12.00 | 16.50 → 17.50 | 30.00 → 32.00 | 18.00 → **19.00** | 3.00 → 3.33 |
| `4.3` | 1.00 | 9.00 | 12.75 → 13.75 | 24.00 → 26.00 | 14.00 → **15.00** | 2.50 → 2.83 |
| `4.4` | 1.50 | 10.00 | 14.50 → 16.00 | 28.00 → 31.00 | 16.00 → **17.50** | 3.00 → 3.50 |
| **Tổng** | **8.50** | | | | | |

| Chỉ số toàn dự án | Hiện tại | Sau `CR-03` |
| :--- | ---: | ---: |
| Tổng `E` (22 gói) | 280.00h | **288.50h** |
| Phương sai `V` / `sigma` tổng | 144.11 / 12.00h | 169.36 / **13.01h** |
| Dự phòng 15% | 42.00h | 43.28h |
| Tổng kế hoạch | 322.00h | **331.78h** |
| Còn dư so với quỹ `342.00h` | 20.00h | **10.22h** |

---

## 6. Tải Công Việc Sau Điều Chỉnh

| Thành viên | Quỹ giờ | Hiện tại | Thay đổi | Sau `CR-03` | Mức sử dụng |
| :--- | ---: | ---: | :--- | ---: | ---: |
| PM – Minh Anh | 72.00h | 56.00h | `3.4` −3, `4.2` +4, học +2 | **59.00h** | 81.94% |
| BA – Tuấn Khanh | 66.00h | 53.00h | `3.1` +2 | **55.00h** | 83.33% |
| TL – Xuân Minh | 72.00h | 61.00h | `3.4` +2, học +2 | **65.00h** | 90.28% |
| Dev – Huy Hoàng | 72.00h | 60.00h | `3.1` −2, `3.4` +3, học +3 | **64.00h** | 88.89% |
| QA – Anh Thư | 60.00h | 50.00h | `3.4` −2, `4.2` −4, học +1.5 | **45.50h** | 75.83% |
| **Tổng** | **342.00h** | **280.00h** | **+8.50h** | **288.50h** | **84.36%** |

Không ai vượt 100% tính trên cả 8 tuần. Chênh lệch cao nhất – thấp nhất là `14.45%`, đạt tiêu chí C10 (`<= 20%`).

### 6.1. Cảnh báo: quá tải theo từng giai đoạn

Bảng trên chỉ đúng khi cộng cả 8 tuần. Xếp giờ theo `Start Date` và `Target Date` của Issue thì một số giai đoạn vượt quỹ, **kể cả với kế hoạch hiện tại**:

| Giai đoạn | Thành viên | Quỹ giờ | Hiện tại | Sau `CR-03` |
| :--- | :--- | ---: | ---: | ---: |
| Tuần 4–5 | **Dev** | 18.00h | 38.00h (211%) | 39.00h (217%) |
| Tuần 4–5 | **TL** | 18.00h | 26.00h (144%) | 28.00h (156%) |
| Tuần 6–7 | QA | 15.00h | 24.00h (160%) | 20.00h (133%) |
| Tuần 8 | PM | 9.00h | 26.00h (289%) | 26.00h (289%) |
| Tuần 8 | BA | 8.25h | 16.00h (194%) | 16.00h (194%) |

*(Cột "Sau `CR-03`" tính giờ học theo lịch ở Mục 4.2, nên giờ học của Dev và TL nằm ở Tuần 3.)*

Dev và TL vừa là hai SPOF vừa quá tải cùng lúc ở Tuần 4–5, nên đây là rủi ro lớn nhất của dự án. Đề xuất PM quyết định:
1. Cho Dev và TL bắt đầu `3.1`, `3.2`, `3.3` **ngay trong Tuần 3**, vì `#9` và `#10` đã xong.
2. Dời `Target Date` của `3.3` và `3.4` sang Tuần 6. TL chỉ dùng `4h / 18h` ở Tuần 6–7 nên có thể nhận thêm.
3. Viết khung báo cáo `5.2` từ Tuần 6 để giảm tải cho PM và BA ở Tuần 8.

---

## 7. Việc Cần Làm

- [ ] Cả 5 thành viên xác nhận điểm kỹ năng và vai trò dự phòng của mình.
- [ ] Chốt máy RAM `>= 8 GB` cho Tech Lead dùng khi dự phòng `3.3` và `3.4`.
- [ ] Nhóm thống nhất quy ước mức yêu cầu ở Mục 2.
- [ ] PM duyệt hoặc từ chối `CR-03`, ghi vào Change Log của `05_kiem_soat_thay_doi_pham_vi.md`.
- [ ] Nếu duyệt: cập nhật tệp `02`, `03`, `05` và trường `Estimate (h)`, `Assignees` của `#12`, `#13`, `#14`, `#15`, `#17`, `#18`, `#19` trên GitHub Project #8.
- [ ] PM đưa SPOF-01, SPOF-02, SPOF-03 và cảnh báo ở Mục 6.1 vào Sổ đăng ký rủi ro (`#7`).
- [ ] Tech Lead rà lại đường găng ở Mục 4.2 của tệp `02`: `#15` phụ thuộc `#14` nên `3.3` phải nằm trên đường găng. Đường găng đúng có 16 gói, `237.00h`, thay vì 15 gói, `207.00h`.
