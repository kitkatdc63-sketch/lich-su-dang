# Báo Cáo Rà Soát Học Thuật & Kiểm Định Dữ Liệu — Ngân Hàng Câu Hỏi Lịch Sử Đảng
- **File nguồn PDF**: `TEST LỊCH SỬ ĐẢNG.pdf` (188 trang, trang 77 và 176 là trang trắng)
- **File JSON đã xuất**: `lich_su_dang_bank.json`
- **Tổng số câu hỏi**: **538 câu** (**522** câu trắc nghiệm 4 lựa chọn `mcq` + **16** câu bảng Đúng/Sai 5 ý `true_false_study`)
- **Nguyên tắc xử lý**: Bảo toàn **100% nguyên văn** câu hỏi, lời dẫn, đáp án gốc (`Đ` / `Thuộc mục 1-2`) theo đúng file PDF để không lệch khóa chấm của trường; mọi sai sót học thuật/lỗi gõ đều được gắn trực tiếp trường `lecturerNote` trong JSON và tổng hợp dưới đây để giảng viên/người học đối chiếu trước khi duyệt làm web.

## 1. Thống Kê Cấu Trúc Theo Chương & Mức Độ
| Phần trong PDF | Trang | Số câu | Dạng `mcq` | Dạng `true_false_study` | Ghi chú đánh số trong PDF |
|---|---|---:|---:|---:|---|
| Chương 1 - Dễ (tr. 1-17) | 1–17 | 50 | 50 | 0 | Đánh số 1–50; đầu tr.1 ghi `DỄ: 50`, `TB; 125 CÂU`, `KHÓ: 40`; Câu 19 ghi `K=2` |
| Chương 1 - Trung bình (tr. 18-62) | 18–62 | 125 | 112 | 13 | Đánh số 1–125; câu 95–107 (13 câu) là bảng Đúng/Sai; Câu 112, 118 ghi `K=1` |
| Chương 1 - Khó (tr. 63-76) | 63–76 | 39 | 36 | 3 | Đánh số 1–13 rồi nhảy 15–40 (khuyết số 14 → thực tế 39 câu); Câu 25, 37, 38 là bảng Đúng/Sai sắp xếp trình tự |
| Chương 2 - Dễ (tr. 78-88) | 78–88 | 37 | 37 | 0 | Đánh số Câu 1–24 rồi nhảy lại Câu 17–29 (37 câu) |
| Chương 2 - Trung bình (tr. 89-114) | 89–114 | 85 | 85 | 0 | Đánh số 1–84, có `Câu 6` xen giữa 42–43 (tr.103) và hai `Câu 46` (tr.104, khuyết 47) → 85 câu |
| Chương 2 - Khó (tr. 115-124) | 115–124 | 31 | 31 | 0 | Đánh số 1–31; Câu 16, 23 ghi `K : 3` |
| Chương 3 - Dễ (tr. 125-136) | 125–136 | 34 | 34 | 0 | Đánh số 1–34 (Câu 23 tr.131 chỉ ghi số `23`) |
| Chương 3 - Trung bình (tr. 137-175) | 137–175 | 103 | 103 | 0 | Đánh số 1–103 (C1 tr.137 không ghi nhãn; Câu 100 tr.174 thiếu ô `H`; không có phần Khó) |
| Phần in lặp cuối file (tr. 177-188) | 177–188 | 34 | 34 | 0 | **Trùng lặp 100%** với 34 câu Chương 3 - Dễ (ID 368–401), được đánh dấu `isDuplicateBlock: true` |
| **Tổng cộng** | **1–188** | **538** | **522** | **16** | Khớp 100% tất cả bảng câu hỏi trong PDF |

## 2. Danh Sách Câu Nghi Ngờ Sai Đáp Án / Chưa Chuẩn Học Thuật (Giáo Trình Lịch Sử Đảng)
> Các câu dưới đây vẫn giữ nguyên đáp án `Đ` (hoặc `isCorrect`) theo PDF gốc và đã có `lecturerNote` đi kèm.

| ID | Trang / Nhãn PDF | Nội dung câu hỏi (tóm tắt) | Đáp án PDF đang chọn | Nhận định giảng viên & Phương án chuẩn giáo trình |
|---:|---|---|---|---|
| 20 | tr.7 (Câu 20) | Anh (Chị) hãy chọn đáp án đúng Cuộc khai thác thuộc địa lần thứ hai của thực dân Pháp ở Đông... | Tạo điều kiện cho giai cấp công nhân ra đời. | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Tạo điều kiện cho giai cấp công nhân ra đời.'. Theo Giáo trình Lịch sử Đảng, giai cấp công nhân Việt Nam ra đời từ cuộc khai thác thuộc địa lần thứ nhất (1897-1914); tác động của cuộc khai thác lần thứ hai (1919-1929) đúng hơn là T2 ('Cơ cấu ngành kinh tế chuyển biến rõ nét hơn'). |
| 177 | tr.63 (Câu 2) | Anh (chị) hãy lựa chọn phương án trả lời đúng nhất Cuộc khai thác thuộc địa lần thứ hai của ... | Tạo điều kiện cho giai cấp công nhân ra đời. | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Tạo điều kiện cho giai cấp công nhân ra đời.' (trùng câu ID 20). Giai cấp công nhân ra đời từ cuộc khai thác thuộc địa lần thứ nhất (1897-1914); đáp án đúng theo giáo trình là T2 ('Cơ cấu ngành kinh tế chuyển biến rõ nét hơn'). |
| 35 | tr.12 (Câu 35) | Anh (Chị) hãy chọn đáp án đúng? Phong trào công nhân Việt Nam hoàn toàn trở thành một phong ... | Năm 1925 (cuộc bãi công Ba Son). | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Năm 1925 (cuộc bãi công Ba Son).'. Theo Giáo trình Lịch sử Đảng, cuộc bãi công Ba Son (8/1925) đánh dấu bước chuyển BƯỚC ĐẦU từ tự phát sang tự giác; phong trào công nhân chỉ HOÀN TOÀN trở thành tự giác vào năm 1930 khi Đảng Cộng sản Việt Nam ra đời (T3). |
| 62 | tr.21 (Câu 12) | Phong trào yêu nước và cách mạng ở Việt Nam từ đầu thế kỷ XX đến năm 1914 có điểm gì mới so ... | Do giai cấp tư sản mới ra đời lãnh đạo | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Do giai cấp tư sản mới ra đời lãnh đạo'. Trước năm 1914 giai cấp tư sản Việt Nam chưa hình thành với tư cách một giai cấp; lãnh đạo phong trào yêu nước đầu TK XX - 1914 là các sĩ phu yêu nước tiến bộ theo khuynh hướng dân chủ tư sản, với điểm mới là T3 ('Gắn cứu nước với canh tân đất nước'). |
| 93 | tr.31 (Câu 43) | Đối tượng của cách mạng Việt Nam được xác định trong Cương lĩnh chính trị đầu của Đảng (2/19... | Thực dân Pháp và tư sản mại bản | [Lưu ý học thuật] PDF đặt Đ là 'Thực dân Pháp và tư sản mại bản'. Cương lĩnh chính trị đầu tiên (2/1930) xác định đánh đổ đế quốc chủ nghĩa Pháp và bọn phong kiến (cùng tư sản phản cách mạng, đại địa chủ phản cách mạng); phương án T1 ('Đế quốc, phong kiến và tư sản phản cách mạng') sát văn kiện hơn. |
| 115 | tr.38 (Câu 65) | Vì sao nói cuộc đấu tranh của công nhân Ba Son (8/1925) đã “đánh dấu một bước tiến mới của p... | Là cuộc đấu tranh có tổ chức, có quy mô và bước đầu giành được thắng lợi của công nhân Việt Nam | [Lưu ý học thuật] PDF đặt Đ là 'Là cuộc đấu tranh có tổ chức, có quy mô và bước đầu giành được thắng lợi của công nhân Việt Nam'. Theo giáo trình, ý nghĩa tiêu biểu nhất của bãi công Ba Son (8/1925) là chuyển từ đấu tranh tự phát vì quyền lợi kinh tế sang bước đầu có mục tiêu chính trị và tinh thần đoàn kết quốc tế. |
| 148 | tr.50 (Câu 98) | Chọn ý đúng nếu cho là đúng, chọn ý sai nếu cho là sai trong các câu sau đây? | ý d = Sai (2) | [Cảnh báo đáp án bảng Đúng/Sai] Ở ý d ('Các phong trào yêu nước cuối thế kỷ XIX đầu thế kỷ XX đều thất bại'), PDF ghi Thuộc mục 2 (Sai). Theo Giáo trình Lịch sử Đảng, các phong trào yêu nước cuối TK XIX đầu TK XX trước khi Đảng ra đời đều thất bại; ý d đúng ra là Đúng (1). |
| 152 | tr.53 (C 102) | chọn ý đúng nếu cho là đúng, chọn ý sai nếu cho là sai Luận cương chính trị tháng 10-1930 đã... | ý d = Sai (2); ý e = Đúng (1) | [Lưu ý học thuật bảng Đúng/Sai] Câu về Luận cương chính trị 10/1930: (1) Ý d ('Phương hướng chiến lược... làm tư sản dân quyền cách mạng và thổ địa cách mạng để đi tới xã hội cộng sản') PDF ghi Sai (2) vì câu chữ bám Cương lĩnh 2/1930, dù thực chất Luận cương 10/1930 cũng xác định bỏ qua TBCN tiến thẳng XHCN; (2) Ý e ('Chỉ có các phần tử lao khổ ở đô thị... mới đi theo cách mạng mà thôi') PDF lại ghi Đúng (1) dù Luận cương 10/1930 xác định động lực chính là công nhân và nông dân (những phần tử lao khổ ở đô thị chỉ là lực lượng có thể đi theo, không phải 'chỉ có'). |
| 184 | tr.65 (Câu 9) | Anh (chị) hãy lựa chọn phương án trả lời đúng nhất Cương lĩnh chính trị đầu tiên của Đảng Cộ... | Xác định đúng nhiệm vụ cách mạng là đánh đổ đế quốc | [Cảnh báo đáp án - Chưa chuẩn] PDF đặt Đ là 'Xác định đúng nhiệm vụ cách mạng là đánh đổ đế quốc'. Cả Cương lĩnh 2/1930 và Luận cương 10/1930 đều xác định chống đế quốc và chống phong kiến; điểm khác biệt thực sự trong 4 lựa chọn là T3 ('Đánh giá đúng khả năng chống đế quốc của giai cấp bóc lột.'). |
| 193 | tr.68 (Câu 19) | Anh (chị) hãy lựa chọn phương án trả lời đúng nhất Ở Việt Nam, căn cứ địa trong cách mạng th... | có thể bị đối phương bao vây và tiến công | [Lưu ý học thuật] PDF đặt Đ là 'có thể bị đối phương bao vây và tiến công'. Trong chuẩn đề thi, điểm chung cơ bản giữa căn cứ địa CMT8 và hậu phương 1945-1954 thường chọn T3 ('Cung cấp sức người, sức của cho tiền tuyến'). |
| 217 | tr.78 (Câu 3) | Đại hội đại biểu lần thứ II của Đảng Cộng sản Đông Dương (tháng 2-1951) đánh dấu bước phát t... | Xác định những nhiệm vụ cơ bản trong tiến trình đi lên chủ nghĩa xã hội | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Xác định những nhiệm vụ cơ bản trong tiến trình đi lên chủ nghĩa xã hội'. Đại hội II (2/1951) xác định đường lối hoàn thành cách mạng dân tộc dân chủ nhân dân; nhiệm vụ đi lên CNXH ở miền Bắc được xác định tại Đại hội III (1960). Trong 4 lựa chọn, T3 sát Chính cương 1951 hơn. |
| 220 | tr.79 (Câu 6) | Cuộc Tổng tiến công và nổi dậy Mậu Thân năm 1968 của quân dân Việt Nam đã buộc chính quyền M... | Tuyên bố “Mĩ hóa” trở lại cuộc chiến tranh xâm lược Việt Nam | [Cảnh báo đáp án - Sai nghiêm trọng] PDF đặt Đ là 'Tuyên bố “Mĩ hóa” trở lại cuộc chiến tranh xâm lược Việt Nam'. Cuộc Tổng tiến công và nổi dậy Mậu Thân 1968 buộc Mĩ phải tuyên bố 'PHI Mĩ hóa' chiến tranh (khớp với Câu 18 tr.94 / ID 269). Việc 'Mĩ hóa trở lại' là hệ quả của cuộc tiến công chiến lược năm 1972. |
| 366 | tr.123 (Câu 30) | Nội dung nào sau đây phản ánh đúng tư tưởng chỉ đạo xuyên suốt của Đảng lao động Việt Nam tr... | Kết hợp đấu tranh trên 3 mặt trận :quân sự,chính trị,ngoại giao | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Kết hợp đấu tranh trên 3 mặt trận :quân sự,chính trị,ngoại giao'. Tại Hội nghị TW 15 (1/1959) chưa mở mặt trận ngoại giao; tư tưởng xuyên suốt cả TW 15 (1959) và TW 21 (1973) là T3 ('Con đường giải phóng miền Nam là tiến công bằng bạo lực cách mạng'). |
| 367 | tr.124 (Câu 31) | Nội dung nào sau đây phản ánh đúng một trong những thành quả của phong trào cách mạng 1930-1... | Xây dựng được mặt trận dân tộc trên nền tảng liên minh công- nông | [Cảnh báo đáp án & Nhầm chương] (1) Câu hỏi về phong trào 1930-1931 thuộc Chương 1 nhưng đặt nhầm vào Chương 2 Khó. (2) PDF đặt Đ là 'Xây dựng được mặt trận dân tộc trên nền tảng liên minh công- nông', nhưng Mặt trận dân tộc thống nhất rộng rãi chỉ được đặt nền từ sau 1936/1941; thành quả 1930-1931 là hình thành liên minh công-nông và T2 ('Hai giai cấp chủ lực của cách mạng đoàn kết ,trưởng thành trong chiến đấu'). |
| 397 | tr.134 (C30) | Anh/Chị hãy lựa chọn phương án trả lời đúng nhất Trung Quốc xâm lược và chiếm đóng trái phép... | 1979 | [Cảnh báo đáp án - Sai nghiêm trọng] PDF đặt Đ là '1979'. Trung Quốc đánh chiếm trái phép quần đảo Hoàng Sa của Việt Nam vào tháng 1/1974 (T2: '1974'). Năm 1979 là cuộc chiến tranh bảo vệ biên giới phía Bắc. |
| 534 | tr.186 (C30) | Anh/Chị hãy lựa chọn phương án trả lời đúng nhất Trung Quốc xâm lược và chiếm đóng trái phép... | 1979 | [Cảnh báo đáp án - Sai nghiêm trọng & Bản in lặp] Bản sao của ID 397 (tr.134). PDF đặt Đ là '1979'; thực tế lịch sử Trung Quốc chiếm trái phép Hoàng Sa vào năm 1974 (T2). |
| 405 | tr.138 (C4) | Anh/Chị hãy lựa chọn phương án trả lời đúng nhất Tìm đáp án không đúng với các bước “đột phá... | Kết luận của Bộ chính trị về ba quan điểm kinh tế 8/1986 | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Kết luận của Bộ chính trị về ba quan điểm kinh tế 8/1986'. Theo Giáo trình Lịch sử Đảng, 3 bước đột phá tư duy kinh tế trước ĐH VI gồm: (1) HN TW 6 khóa IV (8/1979), (2) HN TW 8 khóa V (6/1985), (3) Kết luận Bộ Chính trị 8/1986. Do đó phương án KHÔNG đúng với 3 bước đột phá phải là T3 ('Chỉ thị 100 (1981) công nhận một phần khoán hộ.'). |
| 502 | tr.174 (C101) | Anh/Chị hãy chọn phương án trả lời đúng nhất Tại Đại hội nào của Đảng Cộng sản Việt Nam coi ... | Đại hội lần thứ VI | [Cảnh báo đáp án - Sai kiến thức] PDF đặt Đ là 'Đại hội lần thứ VI'. Đại hội VII (6/1991) mới là Đại hội xác định giáo dục và đào tạo cùng khoa học và công nghệ là quốc sách hàng đầu (T2: 'Đại hội lần thứ VII' — khớp với chính câu C98 tr.173 / ID 499). |

## 3. Lỗi Mốc Thời Gian, Cụt Chữ, Trùng Phương Án Nhiễu & Nhầm Chương
| ID | Trang / Nhãn PDF | Loại lỗi | Chi tiết trong PDF gốc |
|---:|---|---|---|
| 19 | tr.7 (Câu 19) | Lỗi phân loại K | Câu nằm trong phần Chương 1 - Dễ (tr.1-17) nhưng cột K trong PDF ghi 2. |
| 158 | tr.57 (C 108) | Lỗi định dạng gốc | Phương án T1 bắt đầu bằng dấu chấm thừa ('.Chủ nghĩa Mác...'). |
| 162 | tr.58 (Câu 112) | Lỗi phân loại K | Câu nằm trong phần Chương 1 - Trung bình (tr.18-62) nhưng cột K trong PDF ghi 1. |
| 168 | tr.60 (Câu 118) | Lỗi phân loại K | Câu nằm trong phần Chương 1 - Trung bình (tr.18-62) nhưng cột K trong PDF ghi 1. |
| 199 | tr.70 (Câu 25) | Nhầm chương | Câu sắp xếp các sự kiện 1945-1946 (thuộc Chương 2) nhưng đặt trong Chương 1 Khó. |
| 210 | tr.74 (Câu 36) | Lỗi chính tả cụt chữ | Phương án T1 trong PDF bị cụt chữ cuối: 'Công nhâ' (đúng: 'Công nhân'). |
| 211 | tr.75 (Câu 37) | Nhầm chương | Câu sắp xếp các sự kiện 1945-1946 (thuộc Chương 2) nhưng đặt trong Chương 1 Khó. |
| 212 | tr.75 (Câu 38) | Nhầm chương | Câu sắp xếp các sự kiện 1945-1946 (thuộc Chương 2) nhưng đặt trong Chương 1 Khó. |
| 258 | tr.91 (Câu 7) | Lỗi định dạng gốc | Phương án T1 bắt đầu bằng dấu chấm thừa ('.Giành thắng lợi...'). |
| 262 | tr.92 (Câu 11) | Lỗi trùng đáp án nhiễu | Hai phương án nhiễu T2 và T3 trong PDF giống hệt nhau ('Tình đoàn kết chiến đấu giữa Việt Nam, Lào và Campuchia.'). |
| 266 | tr.93 (Câu15) | Sai mốc ngày trong đề | Đề bài ghi Chiến thắng 'Điện Biên Phủ trên không' diễn ra '(14/12- 29/12/1972)'; mốc chính xác theo lịch sử là 18/12 - 29/12/1972. |
| 268 | tr.94 (Câu17) | Lỗi trùng đáp án nhiễu | Hai phương án nhiễu T1 và T2 trong PDF giống hệt nhau ('Cuộc tiến công lớn đầu tiên của quân dân ta giành thắng lợi.'). |
| 273 | tr.96 (Câu 22) | Nhầm chương & Lỗi chính tả | Câu hỏi về Hội Việt Nam Cách mạng Thanh niên thuộc Chương 1 nhưng đặt ở Chương 2; đồng thời trong đề có lỗi gõ 'đói với' (đúng: 'đối với'). |
| 274 | tr.96 (Câu 23) | Lỗi cụt nội dung đáp án Đ | Phương án Đ trong PDF bị cắt cụt vế cuối ('Mở rộng chiến tranh phá hoại miền Bắc, tiến hành chiến tranh' — thiếu cụm 'xâm lược Campuchia, Lào' / 'Đông Dương hóa chiến tranh'). |
| 294 | tr.103 (Câu 6) | Lỗi đánh số | Câu bị đánh nhãn nhầm là 'Câu 6' xen giữa Câu 42 và Câu 43. |
| 295 | tr.103 (Câu 43) | Lỗi định dạng gốc | Phương án T1 thiếu dấu ngoặc đóng: 'Đại hội III(1960'. |
| 298 | tr.104 (Câu 46) | Lỗi đánh số | Hai câu liên tiếp trên tr.104 đều đánh số 'Câu 46' (khuyết Câu 47). |
| 299 | tr.104 (Câu 46) | Lỗi đánh số | Câu thứ hai mang nhãn 'Câu 46' trên tr.104 (lẽ ra là Câu 47). |
| 324 | tr.111 (Câu 72) | Lỗi định dạng gốc | Phương án T2 có dấu gạch ngang thừa ở cuối: 'Quân Anh-'. |
| 343 | tr.117 (Câu 7) | Nhầm chương | Câu hỏi về phong trào 'vô sản hóa' (1928) thuộc Chương 1 nhưng đặt ở Chương 2 Khó. |
| 357 | tr.120 (Câu 21) | Lỗi định dạng gốc | Phương án T2 có dấu chấm thừa ở đầu: '. 7/ 1946'. |
| 362 | tr.122 (Câu 26) | Nhầm chương | Câu hỏi về Đại hội I (3/1935) thuộc Chương 1 nhưng đặt ở Chương 2 Khó. |
| 364 | tr.123 (Câu 28) | Lỗi chính tả cụt chữ | Phương án T1 bị cụt chữ cuối: '...trong hoàn cảnh cụ th' (đúng: 'cụ thể'). |
| 384 | tr.129 (C17) | Lỗi gõ năm | Phương án nhiễu T2 trong PDF bị thiếu chữ số cuối: '12/6/199'. |
| 388 | tr.131 (C21) | Lỗi gõ ngày | Phương án nhiễu T3 ghi ngày không hợp lệ: '33/7/1976'. |
| 402 | tr.137 (C1 (không ghi nhãn)) | Lỗi trình bày gốc | Câu mở đầu phần Chương 3 - Trung bình (tr.137) không ghi nhãn 'C1' và có dòng 'Kho Trung bình' xen ngay dưới. |
| 428 | tr.147 (C27) | Lỗi trùng đáp án nhiễu | Hai phương án nhiễu T2 và T3 trong PDF giống hệt nhau ('Năm 1989'). |
| 452 | tr.156 (C51) | Sai mốc năm trong đề | Đề bài ghi 'Cương lĩnh xây dựng đất nước... (bổ sung, sửa đổi năm 2021)'; thực tế Cương lĩnh bổ sung, phát triển được thông qua tại Đại hội XI năm 2011 (không có Cương lĩnh năm 2021). |
| 467 | tr.163 (C66) | Lỗi trùng đáp án nhiễu | Hai phương án nhiễu T1 và T3 trong PDF giống hệt nhau ('Đại hội IV'). |
| 482 | tr.168 (C81) | Lỗi cụt chữ | Phương án T3 bị cụt chữ cuối: 'Là thành tựu của chủ nghĩa xã' (đúng: 'chủ nghĩa xã hội'). |
| 491 | tr.171 (C90) | Sai mốc ngày trong đề | Đề bài ghi 'Ngày 31/11/1978'; tháng 11 chỉ có 30 ngày, ngày ký Hiệp ước hữu nghị và hợp tác toàn diện Việt - Xô chính xác là 03/11/1978. |
| 499 | tr.173 (C98) | Lỗi ký tự gốc | Trong PDF ô T3 ghi ',T3 An ninh- quốc phòng' (đã tách sạch tiền tố ',T3', giữ nguyên nội dung). |
| 500 | tr.174 (Câu 99) | Lỗi ký tự gốc | Trong PDF ô T3 ghi ',T3 Phát triển kinh tế' (đã tách sạch tiền tố ',T3', giữ nguyên nội dung). |
| 501 | tr.174 (Câu 100) | Lỗi trình bày & Nhầm chương | Trong PDF Câu 100 bị thiếu ô nhãn 'H' bên trái; nội dung về nhiệm vụ xây dựng văn hóa năm 1945-1946 thuộc Chương 2 nhưng đặt ở Chương 3. |
| 521 | tr.181 (C17) | Lỗi gõ năm & Bản in lặp | Bản sao của ID 384 (tr.129-130); T2 bị thiếu chữ số cuối ('12/6/199'). |
| 525 | tr.183 (C21) | Lỗi gõ ngày & Bản in lặp | Bản sao của ID 388 (tr.131); T3 ghi ngày không hợp lệ ('33/7/1976'). |
| 54 | tr.19 (Câu 4) | Nhầm chương | Câu hỏi về Hiệp định Sơ bộ (6/3/1946) thuộc giai đoạn 1945–1975 (Chương 2) nhưng trong PDF đặt ở Chương 1 Trung bình. |
| 84 | tr.28 (Câu 34) | Nhầm chương | Câu hỏi về Hiệp ước Hoa-Pháp (28/2/1946) thuộc giai đoạn 1945–1975 (Chương 2) nhưng trong PDF đặt ở Chương 1 Trung bình. |
| 91 | tr.30 (Câu 41) | Nhầm chương | Câu hỏi về chủ trương đối với thù trong, giặc ngoài (9/1945–19/12/1946) thuộc Chương 2 nhưng trong PDF đặt ở Chương 1 Trung bình. |
| 118 | tr.39 (Câu 68) | Nhầm chương | Câu hỏi về Chiến dịch Việt Bắc thu-đông 1947 thuộc Chương 2 nhưng trong PDF đặt ở Chương 1 Trung bình. |
| 179 | tr.64 (Câu 4) | Nhầm chương | Câu hỏi về Chiến thắng Việt Bắc thu-đông 1947 thuộc Chương 2 nhưng trong PDF đặt ở Chương 1 Khó. |
| 185 | tr.66 (Câu 10) | Nhầm chương | Câu hỏi về Chiến dịch Biên giới thu-đông 1950 thuộc Chương 2 nhưng trong PDF đặt ở Chương 1 Khó. |
| 155 | tr.55 (C-105) | Lưu ý học thuật bảng Đúng/Sai | Chỉ thị 'Nhật - Pháp bắn nhau và hành động của chúng ta' được Ban Thường vụ TW Đảng thông qua tối 9/3/1945 và ban hành chính thức ngày 12/3/1945 (đề thi thường ghi chung đêm 9/3/1945). |
| 156 | tr.56 (C-106) | Lưu ý học thuật bảng Đúng/Sai | Chỉ thị 'Nhật - Pháp bắn nhau và hành động của chúng ta' được thông qua tối 9/3/1945 và ban hành ngày 12/3/1945 (đề thi ghi đêm 9/3/1945). |
| 281 | tr.98 (Câu 30) | Lưu ý mốc tháng & Nhầm chương | Hội nghị TW 24 khóa III diễn ra tháng 8/1975 (nhiều đề thi ghi 9/1975 theo thời điểm công bố, đối chiếu T1 câu ID 404); nội dung thống nhất đất nước 1975 thuộc Chương 3 nhưng đặt ở Chương 2 Trung bình. |
| 311 | tr.107 (Câu 59) | Lưu ý số liệu & Chính tả gốc | Tính từ 2/1930 đến Đại hội II (2/1951) là 21 năm (1930–1945 là 15 năm); đề gốc ghi '16 năm' và gõ lặp 'Đại hội Đại hội Đảng' ở cả 4 lựa chọn. |
| 446 | tr.154 (C45) | Lưu ý nguồn văn kiện gốc | PDF ghi 'Hội nghị Trung ương 5 khóa X đã ban hành Nghị quyết số 23-NQ/TW ngày 16/6/2008'; thực tế NQ 23-NQ/TW ngày 16/6/2008 là của Bộ Chính trị khóa X về tiếp tục xây dựng và phát triển văn học, nghệ thuật trong thời kỳ mới (đồng thời T1 trong PDF gõ 'sức chiến đầu'). |
| 448 | tr.155 (C47) | Lưu ý mốc WTO | Việt Nam ký Nghị định thư gia nhập WTO vào 11/2006 (7/11/2006 — khớp đáp án Đ của PDF) và chính thức trở thành thành viên thứ 150 có hiệu lực từ 11/1/2007 (tránh nhầm với T1 '11/2007'). |
| 3 | tr.2 (Câu 3) | Lỗi chính tả gốc | Phương án nhiễu T2 trong PDF gõ 'Việt Nam Quốc dân đáng' (đúng: 'Việt Nam Quốc dân đảng'). |
| 37 | tr.13 (Câu 37) | Lỗi chính tả gốc | Lời dẫn thiếu dấu cách ('Anh (Chị)hãy') và T1 gõ 'xung quang' (đúng: 'xung quanh'). |
| 53 | tr.18 (Câu 3) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'Đề tập trung...' (đúng: 'Để tập trung...'). |
| 97 | tr.32 (Câu 47) | Lỗi chính tả gốc | Đáp án Đ trong PDF gõ 'Quốc tế thứ Cộng sản' (dư chữ 'thứ'; đúng: 'Quốc tế Cộng sản' / 'Quốc tế thứ ba'). |
| 108 | tr.36 (Câu 58) | Lỗi chính tả gốc | Phương án T1 trong PDF gõ lặp từ 'đánh đánh phong kiến' (đúng: 'đánh phong kiến'). |
| 113 | tr.38 (Câu 63) | Lỗi chính tả gốc | Đề bài trong PDF gõ lặp từ 'các hội nghị Hội nghị Trung ương...'. |
| 139 | tr.46 (Câu 89) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'Đề tập trung...' (đúng: 'Để tập trung...'). |
| 221 | tr.80 (Câu 7) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'Đề tăng cường...' (đúng: 'Để tăng cường...'). |
| 223 | tr.80 (Câu 9) | Lỗi chính tả gốc | Đáp án Đ trong PDF gõ thiếu chữ/dấu 'Phông ten n b lô' (đúng: 'Phông-ten-nơ-blô' / Fontainebleau). |
| 256 | tr.90 (Câu 5) | Lỗi cụt chữ gốc | Đề bài trong PDF gõ thiếu chữ 'năm': 'Thực tiễn 30 chiến tranh...' (đúng: '30 năm chiến tranh...'). |
| 270 | tr.95 (Câu19) | Lỗi cụt chữ gốc | Đề bài trong PDF gõ thiếu chữ 'chiến': '...về kết thúc tranh lập lại hòa bình' (đúng: 'kết thúc chiến tranh'). |
| 403 | tr.137 (C2) | Lỗi cụt chữ gốc | Đề bài trong PDF gõ 'Dân chủ Cộng hợp phiên' (thiếu 'hòa họp'; đúng: 'Việt Nam Dân chủ Cộng hòa họp phiên'). |
| 404 | tr.137 (C3) | Lỗi gõ gốc | Phương án T1 trong PDF gõ lặp từ 'Trung ương Đảng Đảng khóa III (8/1975)'. |
| 425 | tr.146 (C24) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'Tìm nội luận điểm...' (đúng: 'Tìm luận điểm...' / 'Tìm nội dung...'). |
| 449 | tr.155 (C48) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'ra nhập WTO' (đúng: 'gia nhập WTO'). |
| 475 | tr.166 (Câu 74) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'cái cách' (đúng: 'cải cách'). |
| 477 | tr.166 (Câu 76) | Lỗi định dạng gốc | Đáp án Đ trong PDF gõ thừa dấu phẩy/ngoặc mở: 'Hội nghị Trung ương 7,( khóa VII, (7 – 1994)'. |
| 480 | tr.167 (Câu 79) | Lỗi định dạng gốc | Phương án T2 trong PDF gõ thừa dấu phẩy/ngoặc mở: 'Hội nghị Trung ương 7, ( khóa VII, (7 – 1994)'. |
| 483 | tr.168 (C82) | Lỗi chính tả gốc | Phương án T3 trong PDF gõ 'thành tựu chủ chủ nghĩa xã hội' (đúng: 'thành tựu của chủ nghĩa xã hội'). |
| 488 | tr.170 (Câu 87) | Lỗi chính tả gốc | Đề bài trong PDF gõ 'văn kiên nào' (đúng: 'văn kiện nào'). |
| 43 | tr.15 (Câu 43) | Lỗi cụt chữ gốc | Phương án T2 trong PDF gõ thiếu chữ 'cấp': 'Giai công nhân và nông dân với đế quốc và phong kiến' (đúng: 'Giai cấp công nhân...'). |
| 174 | tr.62 (Câu 124) | Lỗi cụt chữ gốc | Phương án T2 trong PDF gõ thiếu chữ 'cấp' (trùng câu ID 43): 'Giai công nhân và nông dân với đế quốc và phong kiến'. |
| 215 | tr.78 (Câu 1) | Lỗi chính tả gốc | Phương án T3 trong PDF viết dính chữ: 'Đờ Lát đơTátxinhi.' (đúng: 'Đờ Lát đơ Tátxinhi'). |
| 438 | tr.150 (C37) | Lỗi chính tả gốc | Phương án T1 trong PDF gõ 'sức chiến đầu' (đúng: 'sức chiến đấu'). |
| 445 | tr.153 (C44) | Lỗi chính tả gốc | Phương án T1 trong PDF gõ 'sức chiến đầu' (đúng: 'sức chiến đấu'). |

## 4. Thống Kê Câu Hỏi Trùng Lặp Trong Ngân Hàng
### 4.1. Khối 34 câu in lặp nguyên bản ở cuối file (tr.177–188)
- **ID 505–538** (34 câu, tr.177–188) trùng khớp **100% từng ký tự** (câu hỏi, 4 đáp án, giá trị `K`, `M`) với **ID 368–401** (34 câu Chương 3 - Dễ, tr.125–136).
- Đã gắn trường `"isDuplicateBlock": true` và `"duplicateOfId"` để nếu sau này làm web ôn thi, bạn có thể chọn **hiển thị đầy đủ 538 câu** hoặc **tự động ẩn khối lặp còn 504 câu**.

### 4.2. Các câu trùng/gần trùng nội dung nằm rải rác trong 504 câu đầu (26 nhóm)
| STT | Các câu cùng nhóm (ID - Trang - Nhãn) | Nội dung câu hỏi | Ghi chú khác biệt |
|---:|---|---|---|
| 1 | ID 1 (tr.1 - Câu 1), ID 138 (tr.46 - Câu 88) | Trong thời kì 1919-1930, Nguyễn Ái Quốc đã | Cùng đáp án đúng (trùng câu hỏi) |
| 2 | ID 2 (tr.1 - Câu 2), ID 136 (tr.45 - Câu 86) | Trong khởi nghĩa từng phần (từ tháng 3 đến giữa tháng 8-1945), Nhân dân Việt Nam đấu tranh... | Cùng đáp án đúng (trùng câu hỏi) |
| 3 | ID 4 (tr.2 - Câu 4), ID 135 (tr.45 - Câu 85) | Sự kiện lịch sử thế giới nào sau đây có ảnh hưởng đến cách mạng Việt Nam thời kì 1919-1930... | Cùng đáp án đúng (trùng câu hỏi) |
| 4 | ID 5 (tr.2 - Câu 5), ID 18 (tr.7 - Câu 18) | Trong phong trào dân chủ 1936-1939, Nhân dân Việt Nam đã | Cùng đáp án đúng (trùng câu hỏi) |
| 5 | ID 17 (tr.6 - Câu 17), ID 57 (tr.19 - Câu 7) | Luận cương chính trị (tháng 10-1930) của Đảng Cộng sản Đông Dương xác định | Cùng đáp án đúng (trùng câu hỏi) |
| 6 | ID 20 (tr.7 - Câu 20), ID 177 (tr.63 - Câu 2) | Anh (Chị) hãy chọn đáp án đúng Cuộc khai thác thuộc địa lần thứ hai của thực dân Pháp ở Đô... | Cùng đáp án đúng (trùng câu hỏi) |
| 7 | ID 31 (tr.11 - Câu 31), ID 159 (tr.57 - C109) | Anh (Chị)hãy chọn đáp án đúng? Đông Dương Cộng sản Đảng và An nam Cộng sản Đảng được ra đờ... | Cùng đáp án đúng (trùng câu hỏi) |
| 8 | ID 33 (tr.12 - Câu 33), ID 173 (tr.61 - Câu 123) | Anh (Chị)hãy chọn đáp án đúng? Dưới chế độ thực dân phong kiến, giai cấp nông dân Việt Nam... | Cùng đáp án đúng (trùng câu hỏi) |
| 9 | ID 34 (tr.12 - Câu 34), ID 46 (tr.16 - Câu 46) | Anh (Chị)hãy chọn đáp án đúng? Nguyên nhân dẫn đến việc thực dân Pháp xâm lược Việt Nam: | Cùng đáp án đúng (trùng câu hỏi) |
| 10 | ID 36 (tr.13 - Câu 36), ID 166 (tr.60 - Câu 116) | Anh (Chị)hãy chọn đáp án đúng? Phong trào Vô sản hoá (1928) của Hội Việt Nam cách mạng tha... | Cùng đáp án đúng (trùng câu hỏi) |
| 11 | ID 37 (tr.13 - Câu 37), ID 165 (tr.59 - Câu 115) | Anh (Chị)hãy chọn đáp án đúng? Tại Đại hội đại biểu của Hội Việt Nam Cách mạng Thanh niên ... | Cùng đáp án đúng (trùng câu hỏi) |
| 12 | ID 39 (tr.14 - Câu 39), ID 50 (tr.17 - Câu 50) | Anh (Chị)hãy chọn đáp án đúng? Khẩu hiệu thể hiện cho xu hướng cải cách của Phan Chu Trinh... | Cùng đáp án đúng (trùng câu hỏi) |
| 13 | ID 43 (tr.15 - Câu 43), ID 174 (tr.62 - Câu 124) | Anh (Chị)hãy chọn đáp án đúng? Mâu thuẫn cơ bản và chủ yếu ở Việt Nam đầu thế kỷ XX là giữ... | Cùng đáp án đúng (trùng câu hỏi) |
| 14 | ID 51 (tr.18 - Câu 1), ID 141 (tr.47 - Câu 91) | Phong trào cách mạng 1930-1931, phong trào dân chủ 1936-1939 và phong trào giải phóng dân ... | Cùng đáp án đúng (trùng câu hỏi) |
| 15 | ID 52 (tr.18 - Câu 2), ID 140 (tr.46 - Câu 90) | Nội dung nào sau đây không phản ánh đúng bối cảnh lịch sử của phong trào cách mạng 1930-19... | Cùng đáp án đúng (trùng câu hỏi) |
| 16 | ID 53 (tr.18 - Câu 3), ID 139 (tr.46 - Câu 89) | Đề tập trung vào nhiệm vụ giải phóng dân tộc, Hội nghị lần thứ 8 Ban Chấp hành Trung ương ... | Cùng đáp án đúng (trùng câu hỏi) |
| 17 | ID 55 (tr.19 - Câu 5), ID 137 (tr.45 - Câu 87) | Một trong những hoạt động của Nguyễn Ái Quốc ở Pháp trong những năm 1919- 1923 là | Cùng đáp án đúng (trùng câu hỏi) |
| 18 | ID 58 (tr.20 - Câu 8), ID 216 (tr.78 - Câu 2) | Trong hơn một năm kể từ ngày Cách mạng tháng Tám năm 1945 thành công. Nhân dân Việt Nam đã | Cùng đáp án đúng (trùng câu hỏi) |
| 19 | ID 63 (tr.21 - Câu 13), ID 343 (tr.117 - Câu 7) | Phong trào “vô sản hóa” do Hội Việt Nam Cách mạng Thanh niên phát động và thực hiện là | Cùng đáp án đúng (trùng câu hỏi) |
| 20 | ID 142 (tr.47 - Câu 92), ID 178 (tr.63 - Câu 3) | Trong thời gian ở Quảng Châu (Trung Quốc) từ năm 1924 đến năm 1927, Nguyễn Ái Quốc có hoạt... | Cùng đáp án đúng (trùng câu hỏi) |
| 21 | ID 144 (tr.47 - Câu 94), ID 158 (tr.57 - C 108) | Anh (Chị)hãy chọn đáp án đúng? Đảng Cộng sản Việt Nam ra đời là sự kết hợp của: | Cùng đáp án đúng (trùng câu hỏi) |
| 22 | ID 147 (tr.49 - Câu 97), ID 148 (tr.50 - Câu 98) | Chọn ý đúng nếu cho là đúng, chọn ý sai nếu cho là sai trong các câu sau đây? | Cùng câu dẫn bảng Đúng/Sai, khác các mệnh đề a–e bên dưới |
| 23 | ID 149 (tr.50 - Câu 99), ID 150 (tr.51 - C100) | chọn ý đúng nếu cho là đúng, chọn ý sai nếu cho là sai Đại hội lần thứ VII của Quốc tế cộn... | Cùng câu dẫn bảng Đúng/Sai, khác các mệnh đề a–e bên dưới |
| 24 | ID 155 (tr.55 - C-105), ID 156 (tr.56 - C-106) | chọn ý đúng nếu cho là đúng, chọn ý sai nếu cho là sai Đêm 9-3-1945, Ban Thường vụ Trung ư... | Cùng câu dẫn bảng Đúng/Sai, khác các mệnh đề a–e bên dưới |
| 25 | ID 482 (tr.168 - C81), ID 483 (tr.168 - C82) | Anh/Chị hãy lựa chọn phương án trả lời đúng nhất Một trong những quan điểm của Đảng ta về ... | Cùng thân câu hỏi nhưng **khác đáp án đúng** (hỏi khía cạnh khác) |
| 26 | ID 492 (tr.171 - C91), ID 493 (tr.171 - C92) | Anh/Chị hãy lựa chọn phương án trả lời đúng nhất So với Đại hội VII, chủ trương đối ngoại ... | Cùng thân câu hỏi nhưng **khác đáp án đúng** (hỏi khía cạnh khác) |
