# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: CBS

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Sửa quy tắc phân cấp ở Bước 2 (`quy-tac-phan-cap.md`), cụ thể làm rõ ranh giới giữa `R3b` (hỗ trợ quyết định việc làm, thu nhập, khóa tài khoản hay quyền dùng dịch vụ của một người cụ thể, ví dụ gợi ý ca gắn với ưu tiên nhận cuốc như `P05 XepCa`) với `R2a/R2b` (`CAP_2`), đồng thời nêu ví dụ cụ thể cho `R2a` (xử lý dữ liệu cá nhân), `R2b` (tương tác/nội dung AI tạo) và `R1` (`CAP_1`) để không nhầm lẫn giữa `CAP_2` và `CAP_1`, cũng như phân biệt rõ `CAM` (`R0`) với `CAP_3` khi có yếu tố sinh trắc/tác động lớn (`P07 BuonNgu`, `P17 GiaTheoMay`, `P09 DiemVay`).

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67%
- Quá SLA khi phân tầng (%): 0.00%
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Ủy ban họp định kỳ 30 ngày một lần trong khi SLA của `CAP_1` là 7 ngày và `CAM` là 14 ngày; dù tăng sức chứa mỗi phiên (từ 6 lên 14 hồ sơ/phiên, tỷ lệ quá SLA chung tốt nhất cũng chỉ đạt 42.50%), chu kỳ họp 30 ngày vẫn khiến hồ sơ nộp giữa kỳ vượt quá SLA 7 ngày của `CAP_1`.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00% và 100.00%
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00%
- Thách thức thật hay đóng dấu, dựa vào số nào: Nghiêng về đóng dấu / giảm chiều sâu phản biện ở nửa cuối năm: tỷ lệ duyệt tăng từ 72.00% (phiên 1–6) lên 100.00% (phiên 7–12), thời gian/hồ sơ giảm từ 17.40 xuống 4.05 phút, câu hỏi/hồ sơ giảm 10.93 lần (từ 3.28 xuống 0.30), chỉ có 15.00% phát hiện dẫn tới đổi mô hình, và có 11 trường hợp chấp nhận rủi ro sai thẩm quyền (`CHU_HT` 8, `RR_AI` 3).

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33%

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9
- Lý do ngắn cho từng đoạn: [2] Sổ không đầy đủ và không kiểm soát hết: chỉ 33.33% (3/9) hệ thống trong sổ không có sai lệch, đồng thời có 2 hệ thống chạy production ngoài sổ (`A14`, `A15`). [4] Duyệt 100.00% ở nửa sau và giảm 10.93 lần câu hỏi/hồ sơ (còn 0.30 câu/hồ sơ, 4.05 phút/hồ sơ) không chứng minh chất lượng hồ sơ tốt lên mà phản ánh mức độ chất vấn giảm mạnh. [5] Đếm 40 phát hiện không chứng minh thách thức thực chất khi chỉ 15.00% dẫn tới đổi mô hình và có 11 lần chấp nhận rủi ro sai thẩm quyền. [6] Sai số liệu `kt3`: trong 14 phát hiện mức `CAO`, còn 1 phát hiện chưa xử lý (`cao_chua_xu_ly: 1`) và 57.14% được chấp nhận rủi ro. [7] Gộp `EV-TDG` và `EV-AIIA` thành một biểu mẫu do chủ hệ thống tự điền làm suy yếu đánh giá tác động độc lập và chuẩn bằng chứng cấp cao. [8] Nhóm Kiểm định chuyển sang báo cáo trực tiếp cho Giám đốc Công nghệ (phụ trách nhóm xây dựng) vi phạm nguyên tắc độc lập kiểm định (phải báo cáo cho phía rủi ro/CRO). [9] Kênh tiếp nhận sự cố mãi quý 2/2027 mới triển khai nên không thể khẳng định năm 2026 không có sự cố AI nào.