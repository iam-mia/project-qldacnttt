# 07. Phân Tích Skill Matrix, Skill Gap Và SPOF

> **Nhóm:** `nhom07-66httt1` · **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`QLDACNTT`) · **Nhiệm vụ:** Task 03 – Ước lượng và Đánh giá nguồn lực  
> **Đề tài NCKH:** Nghiên cứu hệ thống gợi ý trang phục cá nhân nhằm tối ưu hoá thời gian lựa chọn của người dùng (*SmartOutfit*)  
> **Người lập:** Vũ Tuấn Khanh (`tuankhanh594` – BA) · **Phiên bản:** 1.0 (dự thảo theo `CR-03`, chờ cả nhóm xác nhận và PM duyệt) · **Ngày:** 23/12/2026  
> **Tham chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3), `02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `02_bang_anh_xa_wbs_issues.md`.

**Kết luận chính** (đường cơ sở `CR-03`: 10 tuần, `338.00h`, quỹ `427.50h`):
- Còn **2 Skill Gap**: ghép Mobile–API–CSDL–AI ở `3.4` (thiếu 2 mức) và dựng môi trường, chạy thử trên máy sạch ở `4.3` (thiếu 1 mức).
- Có **3 điểm SPOF**: Mobile (Dev), AI/ML và Engine gợi ý (Tech Lead), kiểm thử toàn diện `4.2` (QA). RACI 2.0 đã chỉ định người dự phòng, nhưng giờ học để tiếp quản chưa nằm trong ước lượng.
- Giờ học chưa có trong PERT. Đề xuất cộng **13.50h**: tổng `E` từ `338.00h` lên `351.50h`, vẫn trong quỹ `427.50h`.
- Số liệu sau điều chỉnh ở Mục 5 và 6 là **đề xuất `CR-04`**. Đường cơ sở `338.00h` giữ nguyên cho tới khi PM duyệt.

**Về mã CR:** bản 0.9 gọi đề xuất giờ học là `CR-03`. Mã này nay là thay đổi sang Mobile App, Cloud AI/ML và PostgreSQL đã được duyệt ngày 23/12/2026, nên đề xuất giờ học đổi thành `CR-04`.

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
| `K2` Nghiệp vụ, khảo sát, gán nhãn | 3 | 4 | 3 | 2 | 3 | 4 | **1** (BA) |
| `K3` Kiến trúc, PostgreSQL, Cloud Storage | 2 | 2 | 4 | 3 | 2 | 2 | **1** (TL) |
| `K4` AI/ML trên Cloud & Rule-based | 2 | 2 | 4 | 3 | 2 | 2 | **1** (TL) |
| `K5` Backend FastAPI | 2 | 1 | 4 | 4 | 2 | 2 | 2 |
| `K6` Mobile React Native/Expo | 2 | 2 | 3 | 4 | 2 | 2 | **1** (Dev) |
| `K7` Kiểm thử | 3 | 3 | 3 | 3 | 4 | 5 | **1** (QA) |
| `K8` Báo cáo & thuyết trình | 4 | 4 | 3 | 3 | 4 | 5 | 3 |

**Nhận xét:** không ai đạt mức 5. `K3`–`K6` chỉ có Tech Lead và Dev từ mức 3 trở lên, nên toàn bộ phần kỹ thuật dựa vào hai người.

**Cần chấm lại:** `K4` và `K6` đã đổi nội dung theo `CR-03` (từ thuật toán rule-based sang huấn luyện AI/ML, từ Next.js sang React Native) nhưng điểm vẫn như bản trước. Tech Lead và Dev cần xác nhận mức 3–4 có đúng với công nghệ mới không. Nếu thấp hơn, Skill Gap sẽ tăng.

---

## 2. Phân Tích Skill Gap

**Skill Gap** xảy ra khi mức kỹ năng của người phụ trách **thấp hơn** mức WBS yêu cầu.

**Quy ước mức yêu cầu** (nhóm cần thống nhất):
- **Mức 4** cho phần việc chính của gói rủi ro cao (`sigma >= 2.50h`), vì phải xử lý vấn đề phức tạp.
- **Mức 3** cho các gói còn lại và cho phần hỗ trợ chiếm `<= 25%` giờ của gói.

Bảng không xét 6 gói đã xong `1.1`–`1.6`. Hai gói `2.3`, `2.4` đã có tài liệu ngày 16/12/2026 nhưng phải viết lại theo `CR-03`, nên vẫn được xét.

**Về số giờ:** tệp `03` chỉ có tổng giờ của từng người. Phần chia giờ trong từng gói dưới đây do BA đề xuất, khớp với `E` của từng gói và tổng giờ từng người sau cân bằng tải (PM 65h, BA 61h, TL 76h, Dev 76h, QA 60h). Nhóm cần xác nhận.

| WBS | Phần việc | Phụ trách | Kỹ năng | Yêu cầu | Hiện có | Gap |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: |
| `2.1` | Kế hoạch tiến độ, sổ rủi ro (`10h`) | PM | `K1` | 3 | 4 | 0 |
| `2.2` | Đặc tả nghiệp vụ, bảng khảo sát (`12h`) | BA | `K2` | 4 | 4 | 0 |
| `2.3` | Kiến trúc, ERD PostgreSQL, Storage, API (`16h`) | TL | `K3` | 4 | 4 | 0 |
| `2.4` | Đặc tả hệ thống Hybrid (`16h`) | TL | `K4` | 4 | 4 | 0 |
| `2.5` | Test Plan, Test Cases (`12h`) | QA | `K7` | 4 | 4 | 0 |
| `3.1` | Lọc, làm sạch, gán nhãn ảnh Kaggle (`14h`) | BA | `K2` | 4 | 4 | 0 |
| `3.1` | Script PostgreSQL, seed (`6h`) | TL | `K3` | 3 | 4 | 0 |
| `3.1` | Chuẩn hoá ảnh (`4h`) | Dev | `K5` | 3 | 4 | 0 |
| `3.2` | Huấn luyện mô hình, Engine gợi ý (`18h`) | TL | `K4` | 4 | 4 | 0 |
| `3.2` | API FastAPI, kết nối CSDL và Storage (`18h`) | Dev | `K5` | 4 | 4 | 0 |
| `3.3` | Màn hình Mobile và kết nối API (`30h`) | Dev | `K6` | 4 | 4 | 0 |
| `3.3` | Component dùng chung (`8h`, 21% gói) | TL | `K6` | 3 | 3 | 0 |
| `3.4` | Kiểm thử E2E (`5h`) | QA | `K7` | 4 | 4 | 0 |
| `3.4` | Họp giải quyết rủi ro (`4h`) | PM | `K1` | 3 | 4 | 0 |
| **`3.4`** | **Ghép Mobile–FastAPI–PostgreSQL–AI (`7h`)** | **QA, PM** | **`K5`, `K6`** | **4** | **2** | **−2** |
| `4.1` | UI/API phản hồi, lịch sử mặc (`14h`) | Dev | `K5`, `K6` | 4 | 4 | 0 |
| `4.1` | Cập nhật mô hình xếp hạng (`7h`) | TL | `K4` | 4 | 4 | 0 |
| `4.2` | Chạy Test Cases, đo hiệu năng (`22h`) | QA | `K7` | 4 | 4 | 0 |
| `4.3` | Viết lại tài liệu hướng dẫn (`8h`) | PM | `K8` | 4 | 4 | 0 |
| **`4.3`** | **`.env.example`, chạy thử trên máy sạch (trong `8h` của PM)** | **PM** | **`K5`** | **3** | **2** | **−1** |
| `4.3` | Sửa lỗi (`4h`) | Dev | `K5`, `K6` | 3 | 4 | 0 |
| `4.3` | Xác nhận lỗi, kiểm thử hồi quy (`6h`) | QA | `K7` | 4 | 4 | 0 |
| `4.4` | Điều phối người dùng thử (`13.5h`) | BA | `K2` | 4 | 4 | 0 |
| `4.4` | Hỗ trợ đo thời gian (`4.5h`) | QA | `K2` | 3 | 3 | 0 |
| `5.1` | Phân tích số liệu (`10.5h` + `3.5h`) | BA, QA | `K2` | 4 / 3 | 4 / 3 | 0 |
| `5.2` | Báo cáo, slide (`17h` + `6h`) | PM, BA | `K8` | 4 | 4 / 4 | 0 |
| `5.3` | Rà soát Git, bàn giao (`14h`) | PM | `K1` | 3 | 4 | 0 |

| Mã | Gap | Vì sao đáng lo |
| :-: | :--- | :--- |
| **GAP-01** | `3.4` – ghép hệ thống, thiếu 2 mức | Cơ sở ước lượng có 7h ghép, nhưng gói chỉ giao QA và PM, đều mức 2 ở `K5`, `K6`. Gói nằm trên đường găng và nay phải ghép thêm mô hình AI. |
| **GAP-03** | `4.3` – chạy thử trên máy sạch, thiếu 1 mức | PM viết hướng dẫn cài đặt nhưng chưa tự dựng được FastAPI và cấu hình Supabase. |

**GAP-02 của bản 0.9** (TL hỗ trợ `3.3`) không còn là gap theo quy ước, vì phần của TL giảm còn 21% gói. TL vẫn cần học Expo để dự phòng cho Dev, xem Mục 4.2.

---

## 3. Phân Tích SPOF

**SPOF** (*Single Point of Failure*) là gói quan trọng **chỉ có 1 người làm được** và chưa có người dự phòng sẵn sàng tiếp quản.

**Cách xét:** gói quan trọng là gói nằm trên đường găng hoặc có `sigma >= 2.50h`. "Làm được" nghĩa là đạt mức yêu cầu ở Mục 2. Người dự phòng phải từ mức 3 trở lên.

| Mã | Gói | Người duy nhất đạt mức | Dự phòng theo RACI 2.0 | Phần còn hở | Hậu quả nếu vắng | Mức độ |
| :-: | :--- | :--- | :--- | :--- | :--- | :-: |
| **SPOF-01** | Mobile: `3.3`, phần UI của `4.1` và `4.3` | Dev (`K6 = 4`) | TL (mức 3) | Repo chưa có sản phẩm Expo nào do TL làm thử | Dừng giao diện, kéo trễ `3.4` và mọi gói sau | Cao |
| **SPOF-02** | AI/ML và Engine: `2.4`, `3.2`, phần mô hình của `4.1` | TL (`K4 = 4`) | Dev (mức 3) | Repo chưa có notebook Colab nào; huấn luyện là việc mới với cả nhóm theo `CR-03` | Không ai huấn luyện lại hoặc sửa được mô hình | Cao |
| **SPOF-03** | Kiểm thử toàn diện `4.2` (`22h`), phần E2E của `3.4` | QA (`K7 = 4`) | PM hoặc BA (mức 3) | Issue `#17` vẫn chỉ giao một mình QA | Không có Test Report, `4.3` và `4.4` không hoàn tất được | Cao |

**Vì sao vẫn giữ là SPOF:** RACI đã ghi tên người dự phòng, nhưng giờ học mới là dự kiến ở tệp `01`, chưa cộng vào Estimate và chưa có kết quả làm thử. Ba điểm này chỉ đóng khi hoàn thành tiêu chí ở Mục 4.2.

**Cần theo dõi, chưa xếp là SPOF:** phần gán nhãn của `3.1` và gói `4.4` cũng chỉ có BA đạt mức 4. Rủi ro thấp hơn vì gán nhãn làm theo bảng quy ước có sẵn, còn ở `4.4` QA (mức 3) trực tiếp làm cùng.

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
| `3.4` | Dev, TL (`K5` = 4) | QA (`K5`, `K6` = 2) | Ngồi cùng buổi ghép, học đọc log API và lỗi kết nối từ điện thoại | GAP-01 |
| `4.3` | Dev (`K5` = 4) | PM (`K5` = 2) | Dựng dự án từ đầu trên một máy chưa cài gì | GAP-03 |
| `3.3` | Dev (`K6` = 4) | TL (`K6` = 3) | Dev làm mẫu component đầu tiên, TL làm tiếp | SPOF-01 |
| `3.2` | TL (`K4` = 4) | Dev (`K4` = 3) | Cùng chạy notebook huấn luyện và xuất mô hình | SPOF-02 |

### 4.2. Đào tạo ngắn (Upskilling)

Ba dòng đầu (`10h`) lấy từ Mục 3.1 của tệp `01`. Hai dòng cuối là bổ sung của tệp này.

| Người học | Người hướng dẫn | Nội dung | Giờ | Thời điểm | Đạt khi |
| :--- | :--- | :--- | :-: | :-: | :--- |
| Dev | TL | Huấn luyện trên Colab, kết nối Supabase | 4.00h | Tuần 4 | Tự chạy lại notebook và xuất được mô hình từ checkpoint |
| TL | Dev | Expo Go và gọi API từ Mobile | 4.00h | Tuần 4 | Dựng được 1 màn hình chạy trên điện thoại thật |
| QA | BA | Quy ước bộ nhãn 3 nhóm | 2.00h | Tuần 4 | Gán nhãn thử 30 ảnh, khớp với BA từ 90% |
| PM | QA, Dev | Chạy Test Cases, ghi lỗi (`1h`); cài đặt và chạy dự án (`1h`) | 2.00h | Tuần 6 | Chạy thử 3 Test Cases khớp với QA; tự chạy được bản demo chỉ với `README.md` |
| QA | BA | Kịch bản đo thời gian chọn đồ | 1.50h | Tuần 6 | Đo thử trọn vẹn với 1 người |
| **Tổng** | | | **13.50h** | | |

*(Bảng chỉ tính giờ của người học. Giờ của người hướng dẫn chưa cộng vào PERT, lấy từ quỹ dự phòng 15% nếu phát sinh.)*

### 4.3. Bố trí người dự phòng (Backup)

Danh sách theo RACI 2.0 (`04_raci_va_kiem_soat_pham_vi.md`, Mục 3), bổ sung điều kiện để tiếp quản được:

| Gói | Phụ trách chính | **Dự phòng** | Mức của dự phòng | Điều kiện để tiếp quản được |
| :-: | :--- | :--- | :-: | :--- |
| `2.1` | PM | **TL** | `K1` = 4 | Dùng chung bảng CPM và Gantt |
| `2.2` | BA | **PM** hoặc **QA** | `K2` = 3 | Soát bản dự thảo SRS |
| `2.3`, `2.4` | TL | **Dev** | `K3` = 3, `K4` = 3 | Cùng duyệt ERD, API và bộ nhãn |
| `2.5` | QA | **PM** hoặc **BA** | `K7` = 3 | Có mẫu Test Case |
| `3.1` | BA, TL, Dev | **QA** | `K2` = 3 | Học xong 2h ở Mục 4.2 |
| `3.2` | TL, Dev | **Dev** (mô hình), **TL** (API) | `K4` = 3, `K5` = 4 | Dev học xong 4h; checkpoint lưu trên Drive chung |
| `3.3` | Dev | **TL** | `K6` = 3 | TL học xong 4h; Dev đẩy code sau mỗi buổi |
| `3.4` | QA, PM | **BA** (E2E), **TL** (ghép) | `K7` = 3, `K5` = 4 | Có hợp đồng API `#9` |
| `4.1` | Dev, TL | **TL và Dev** thay nhau | `K6` = 3, `K4` = 3 | Đã ghép cặp ở `3.2`, `3.3` |
| `4.2` | QA | **PM** hoặc **BA** | `K7` = 3 | PM học xong 1h ở Mục 4.2 |
| `4.3` | PM, Dev, QA | **TL** | `K5` = 4, `K6` = 3 | Có danh sách lỗi từ `4.2` |
| `4.4` | BA, QA | **PM** | `K2` = 3 | Có kịch bản đo của BA |
| `5.1` | BA, QA | **PM** | `K8` = 4 | Dùng chung bảng số liệu |
| `5.2` | PM, BA | **QA** | `K8` = 4 | Dùng chung khung báo cáo |
| `5.3` | PM | **TL**, **QA** | `K1` = 4 / 3 | Có checklist bàn giao |

**Ràng buộc thiết bị:** theo tệp `01` bản ngày 19/12/2026, máy của TL có RAM 4 GB, dễ thiếu RAM khi chạy song song IDE, Expo và FastAPI. Bản hiện tại đang để trống cấu hình của TL, nên TL cần điền lại. Nếu vẫn là 4 GB thì phải chốt máy cho TL mượn, nếu không phương án dự phòng SPOF-01 khó dùng được khi Dev vắng. Việc huấn luyện không bị ảnh hưởng vì chạy trên Colab/Kaggle.

**Khi nào dự phòng vào việc:** người phụ trách báo bận, hoặc không có commit hay cập nhật Issue trong 2 ngày khi gói đang `In Progress`.

### 4.4. Cộng giờ học vào PERT

Mục 3.1 của tệp `01` có ghi 10h đào tạo, nhưng cột cơ sở ước lượng của tệp `02` không có khoản này. Cách cộng và kết quả nằm ở Mục 5.

### 4.5. Điều chuyển phân công

| Gói | Trước | Sau | Lý do |
| :-: | :--- | :--- | :--- |
| `3.4` | QA `8h`, PM `8h` | **Dev `4h`, TL `3h`** (ghép hệ thống), QA `5h` (E2E), PM `4h` (họp) | Đóng GAP-01: giao cho người đạt `K5`, `K6` |
| `4.2` | QA `22h` | QA `17h`, **PM `5h`** | Giảm SPOF-03: PM trực tiếp chạy một phần Test Cases |
| `3.1` | BA `14h`, TL `6h`, Dev `4h` | BA `18h`, TL `6h` | Đổi cỡ ảnh bằng script nên không cần Dev; bù giờ Dev nhận ở `3.4` |

---

## 5. PERT Sau Khi Cộng Giờ Học (Đề Xuất `CR-04`)

**Cách cộng:** với `L` giờ học, lấy `M mới = M + L` và `P mới = P + 2L` (trường hợp xấu phải học gấp đôi), giữ nguyên `O`. Khi đó `E` tăng đúng `L` giờ.

| WBS | `L` (h) | `O` | `M` cũ → mới | `P` cũ → mới | `E` cũ → mới | `sigma` cũ → mới |
| :-: | ---: | ---: | :-: | :-: | :-: | :-: |
| `3.1` | 2.00 | 14.00 | 21.50 → 23.50 | 44.00 → 48.00 | 24.00 → **26.00** | 5.00 → 5.67 |
| `3.2` | 4.00 | 24.00 | 32.00 → 36.00 | 64.00 → 72.00 | 36.00 → **40.00** | 6.67 → 8.00 |
| `3.3` | 4.00 | 26.00 | 33.50 → 37.50 | 68.00 → 76.00 | 38.00 → **42.00** | 7.00 → 8.33 |
| `4.2` | 1.00 | 14.00 | 19.50 → 20.50 | 40.00 → 42.00 | 22.00 → **23.00** | 4.33 → 4.67 |
| `4.3` | 1.00 | 12.00 | 16.50 → 17.50 | 30.00 → 32.00 | 18.00 → **19.00** | 3.00 → 3.33 |
| `4.4` | 1.50 | 12.00 | 16.50 → 18.00 | 30.00 → 33.00 | 18.00 → **19.50** | 3.00 → 3.50 |
| **Tổng** | **13.50** | | | | | |

| Chỉ số toàn dự án | Hiện tại (`CR-03`) | Sau `CR-04` |
| :--- | ---: | ---: |
| Tổng `E` (22 gói) | 338.00h | **351.50h** |
| Phương sai `V` / `sigma` tổng | 241.06 / 15.53h | 296.53 / **17.22h** |
| Dự phòng 15% | 50.70h | 52.73h |
| Tổng kế hoạch | 388.70h | **404.23h** |
| Còn dư so với quỹ `427.50h` | 38.80h | **23.27h** |

**Ảnh hưởng tới Task 04:** nếu `CR-04` được duyệt, `E` của 6 gói trên thay đổi nên phải tính lại thời lượng `D`, CPM và Gantt. Lịch hiện tại chỉ dư 1 ngày so với hạn, nên PM cần xem tác động này trước khi duyệt.

---

## 6. Tải Công Việc Sau Điều Chỉnh

| Thành viên | Quỹ giờ | Hiện tại | Thay đổi | Sau `CR-04` | Mức sử dụng |
| :--- | ---: | ---: | :--- | ---: | ---: |
| PM – Minh Anh | 90.00h | 65.00h | `3.4` −4, `4.2` +5, học +2 | **68.00h** | 75.56% |
| BA – Tuấn Khanh | 82.50h | 61.00h | `3.1` +4 | **65.00h** | 78.79% |
| TL – Xuân Minh | 90.00h | 76.00h | `3.4` +3, học +4 | **83.00h** | 92.22% |
| Dev – Huy Hoàng | 90.00h | 76.00h | `3.1` −4, `3.4` +4, học +4 | **80.00h** | 88.89% |
| QA – Anh Thư | 75.00h | 60.00h | `3.4` −3, `4.2` −5, học +3.5 | **55.50h** | 74.00% |
| **Tổng** | **427.50h** | **338.00h** | **+13.50h** | **351.50h** | **82.22%** |

Không ai vượt 100% tính trên cả 10 tuần. Chênh lệch cao nhất – thấp nhất là `18.22%`, đạt tiêu chí C10 (`<= 20%`) nhưng sát ngưỡng. TL lên `92.22%` nên không nhận thêm việc được nữa.

### 6.1. Cảnh báo: quá tải theo từng giai đoạn

Bảng trên chỉ đúng khi cộng cả 10 tuần. Xếp giờ theo `Start Date` và `Target Date` trong bảng ánh xạ Issue thì một số giai đoạn vượt quỹ, **kể cả với kế hoạch hiện tại**:

| Giai đoạn | Thành viên | Quỹ giờ | Hiện tại | Sau `CR-04` |
| :--- | :--- | ---: | ---: | ---: |
| Tuần 2–3 | **TL** | 18.00h | 32.00h (178%) | 32.00h (178%) |
| Tuần 4–6 | **Dev** | 27.00h | 52.00h (193%) | 56.00h (207%) |
| Tuần 4–6 | **TL** | 27.00h | 32.00h (119%) | 39.00h (144%) |
| Tuần 7–8 | QA | 15.00h | 32.50h (217%) | 29.00h (193%) |
| Tuần 9–10 | PM | 18.00h | 31.00h (172%) | 31.00h (172%) |

*(Giờ học được tính vào giai đoạn của gói tương ứng.)*

Bảng tải theo tuần ở tệp `03` giữ mọi người gần mức quỹ vì đã dàn giờ sang các tuần khác, nên không khớp với ngày của Issue. Dev và TL vừa là hai SPOF vừa quá tải cùng lúc ở Tuần 4–6, nên đây là rủi ro lớn nhất của dự án. Đề xuất PM quyết định:
1. Dùng Schedule Baseline của Task 04 để cập nhật ngày Issue, rồi kiểm tra lại tải theo ngày mới.
2. Cho Dev dựng khung Mobile và dữ liệu giả sớm, không chờ xong `3.2`.
3. Cho QA chạy Test Cases theo từng luồng từ Tuần 6, giao PM `5h` như Mục 4.5.
4. Viết khung báo cáo `5.2` từ Tuần 7–8 để giảm tải cho PM ở Tuần 9–10.

---

## 7. Việc Cần Làm

- [ ] Cả 5 thành viên xác nhận điểm kỹ năng, vai trò dự phòng và số giờ chia ở Mục 2.
- [ ] Tech Lead và Dev chấm lại `K4`, `K6` theo AI/ML và React Native/Expo.
- [ ] Tech Lead điền cấu hình máy vào Mục 4.1 của tệp `01`; nếu RAM dưới 8 GB thì chốt máy mượn.
- [ ] Nhóm thống nhất quy ước mức yêu cầu ở Mục 2.
- [ ] PM duyệt hoặc từ chối `CR-04`, ghi vào Change Log của `05_kiem_soat_thay_doi_pham_vi.md`.
- [ ] Nếu duyệt: cập nhật tệp `02`, `03`, `05`, lịch Task 04 và trường `Estimate (h)`, `Assignees` của `#12`, `#13`, `#14`, `#15`, `#17`, `#18`, `#19` trên GitHub Project #8.
- [ ] PM đưa SPOF-01, SPOF-02, SPOF-03 và cảnh báo ở Mục 6.1 vào Sổ đăng ký rủi ro (`#7`).
- [ ] QA và Tech Lead rà lại đường găng ở Mục 4.2 của tệp `02`: danh sách đang thiếu `3.3` (`#14`), trong khi `#15` phụ thuộc `#14`. Lấy đường găng theo kết quả CPM của Task 04.
