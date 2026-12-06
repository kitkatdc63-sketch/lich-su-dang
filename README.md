# EduQuiz - Ôn Thi Lịch Sử Đảng | BY KIETTRAN-D4A

Ứng dụng web ôn thi trắc nghiệm học phần **Lịch sử Đảng Cộng sản Việt Nam** (Single-file React SPA + Supabase Sync), chuyển thể và kiểm định 100% nguyên văn từ ngân hàng câu hỏi PDF gốc (188 trang).

## Tổng quan dữ liệu chuẩn
- **Tổng số câu hỏi**: **538 câu**
  - **522** câu trắc nghiệm 4 lựa chọn (`mcq`, giữ nguyên 100% đáp án `Đ` từ PDF gốc)
  - **16** câu bảng Đúng/Sai 5 mệnh đề (`true_false_study`, 80 mệnh đề chuẩn thang điểm `0.1 / 0.2 / 0.3 / 0.6 / 1.0`)
- **Phân bổ chương**:
  - Chương 1 (1930–1945): `214` câu
  - Chương 2 (1945–1975): `153` câu
  - Chương 3 (1975–nay): `137` câu
  - Bản in lặp cuối file (tr.177–188): `34` câu (`isDuplicateBlock: true`)
- **Kiểm định giảng viên**: `122` câu có `lecturerNote` cảnh báo đáp án sai kiến thức, sai mốc thời gian, nhầm chương hoặc lỗi chính tả PDF gốc.

## Tính năng chính
- **Luyện tập (`Practice`)**: Lọc theo chương, xáo đáp án (`D`), ghim (`F`), sao chép câu hỏi (`Sao chép`), tự động hiện hộp `Lưu ý Giảng viên` sau khi trả lời.
- **Thi thử (`Exam Mode`)**: `Đề Chuẩn 50 Câu` (**45 phút**, phân bổ `20-16-14-0` từ 3 chương chính, không rút từ 34 câu lặp cuối file) & `Thi Theo Chương`.
- **Ôn ngắt quãng (`Spaced Repetition`)**: Hệ thống 3 hộp Leitner tự động gom câu làm sai.
- **Ma trận (`M`), Mốc lịch sử (`W`), Sổ tay (`H`), Ghi chú & Vẽ tay iPad (`N`), Bộ đếm giờ kép (`T`), Đồng bộ Cloud Supabase (`lsd:<uuid>`) & Sao lưu JSON**.
