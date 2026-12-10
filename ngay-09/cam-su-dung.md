# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Dùng dữ liệu khuôn mặt, giọng nói hoặc dữ liệu sinh trắc học để suy luận cảm xúc, thái độ, mức độ bực bội hay hài lòng của tài xế và nhân viên (như đề xuất MoodCam hoặc GiongNoi), trừ ngoại lệ phát hiện buồn ngủ, mất tập trung vì an toàn đã được Ủy ban Quản trị AI duyệt riêng.
- Vì sao: Vi phạm quy tắc CM1 của CaseCo và hành vi bị cấm tại Điều 5(1)(f) EU AI Act về nhận dạng cảm xúc tại nơi làm việc; dễ gây sai lệch đánh giá, xâm phạm quyền riêng tư và tạo bất công khi gắn điểm thái độ vào điều phối cuốc hoặc thưởng phạt.
- Kiểm bằng cách: Phòng Rủi ro AI rà soát mục đích và danh sách biến đầu vào tại phiếu tiếp nhận (`EV-HS`), Nhóm Kiểm định mô hình kiểm tra đặc trưng mô hình trong báo cáo kiểm định (`EV-KD`), và Kiểm toán nội bộ đối chiếu nhật ký hệ thống định kỳ.

## Cấm 2

- Không được: Đưa dữ liệu dân tộc, tôn giáo, quốc tịch hoặc biến thay thế cho chúng (như quê quán, họ, nơi sinh) vào bất kỳ mô hình nào ra quyết định tuyển dụng, thưởng, kỷ luật hay khóa tài khoản tài xế (như DriverFast, SafeScore, BonusFit).
- Vì sao: Các hệ thống này tác động trực tiếp đến việc làm và thu nhập của tài xế; dùng biến nhạy cảm hoặc biến đại diện gây phân biệt đối xử gián tiếp có hệ thống, đi ngược quy tắc CM2 của CaseCo và phòng ngừa rủi ro pháp lý như bài học vụ trợ cấp tại Hà Lan.
- Kiểm bằng cách: Nhóm Kiểm định mô hình kiểm tra danh sách biến và kiểm thử công bằng trong Datasheet (`EV-DS`) và báo cáo kiểm định (`EV-KD`) trước khi phê duyệt; Phòng Rủi ro AI đối chiếu phiếu tiếp nhận (`EV-HS`) và Kiểm toán nội bộ rà soát nhật ký dữ liệu huấn luyện.

## Cấm 3

- Không được: Dùng dữ liệu hành vi ngoài nền tảng CaseCo (như mạng xã hội, danh bạ điện thoại) để chấm điểm quyền dùng dịch vụ hoặc nhận việc của tài xế và khách hàng, hoặc dùng điểm mô hình (như SafeScore, phát hiện gian lận) để tự động khóa tài khoản tài xế mà không có con người xem lại trong 24 giờ.
- Vì sao: Chấm điểm từ hành vi ngoài nền tảng vi phạm quy tắc CM3 và Điều 5(1)(c) EU AI Act; tự động khóa tài khoản không qua rà soát con người tước đoạt thu nhập tức thời khi mô hình có thể sai sót, vi phạm yêu cầu giám sát của con người.
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra luồng dữ liệu và thiết kế giám sát con người (`EV-CN`) trên phiếu tiếp nhận và sổ đăng ký AI; Kiểm toán nội bộ đối chiếu nhật ký khóa tài khoản và thời gian xử lý khiếu nại hàng quý.
