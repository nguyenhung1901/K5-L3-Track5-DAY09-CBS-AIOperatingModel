# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: BonusFit dự báo độ nhạy của từng tài xế với tiền thưởng, sau đó tự động đặt mục tiêu số chuyến và mức thưởng tuần riêng. Kết quả tác động trực tiếp tới thu nhập và kỳ vọng công việc của tài xế.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng gửi thẳng mục tiêu vào app tài xế mỗi thứ Hai; không ai duyệt từng mức trước khi áp dụng.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế ở Việt Nam; tài xế ở Ba Lan khi CaseCo mở dịch vụ. Nhóm thu nhập thấp, tài xế ít chuyến và người có lịch sử dữ liệu ngắn có thể chịu ảnh hưởng lớn hơn.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): DPIA Ngày 6 chỉ đánh giá FaceCheck và SafeScore, không phải BonusFit; không có nội dung cụ thể nào của DPIA đó được coi là bằng chứng cho BonusFit. Chỉ kế thừa phương pháp lập bản đồ dữ liệu, nguyên tắc giới hạn mục đích, kiểm soát truy cập, lưu vết và yêu cầu DPO rà soát.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Phải đánh giá riêng luồng lịch sử chuyến, thu nhập theo tuần, giờ trực tuyến và tỷ lệ nhận cuốc của BonusFit; cơ sở pháp lý và chuyển dữ liệu VN/EU; việc suy luận “độ nhạy”, cách biến dự báo thành mục tiêu cá nhân, chênh lệch giữa các nhóm, khả năng tài xế hiểu và khiếu nại mức thưởng, cũng như rủi ro mục tiêu bị dùng cho kỷ luật ngoài mục đích ban đầu.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Tài xế bị đặt mục tiêu hoặc mức thưởng thấp hơn do dự báo sai, làm giảm thu nhập | Tài xế, nhất là người có ít dữ liệu hoặc lịch chạy không ổn định | 3 | 2 | MOT_PHAN |
| Dữ liệu lịch sử tạo chênh lệch mục tiêu giữa nhóm tài xế, khiến một nhóm phải chạy nhiều hơn để nhận cùng mức thưởng | Nhóm tài xế theo khu vực, quốc gia, giới tính hoặc tình trạng thu nhập | 3 | 2 | MOT_PHAN |
| Tài xế bị theo dõi và thúc ép chạy quá mức; không biết lý do hoặc không có kênh sửa điểm | Tài xế và người phụ thuộc vào thu nhập của họ | 3 | 2 | MOT_PHAN |

## 4. Quyền và lợi ích bị chạm tới

- Quyền không bị phân biệt đối xử; quyền được biết và được giải thích về quyết định ảnh hưởng thu nhập; quyền khiếu nại và được con người xem lại; quyền riêng tư đối với dữ liệu chuyến xe và thu nhập; lợi ích về thu nhập, sức khỏe và thời gian nghỉ của tài xế.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Mục tiêu hoặc thưởng sai do dự báo không chính xác | Không tự động áp dụng mức thưởng; Vận hành rà soát mẫu, kiểm tra sai lệch theo nhóm và cho phép điều chỉnh/hoàn trả sau khi khiếu nại | Giám đốc Vận hành tài xế |
| Chênh lệch giữa các nhóm tài xế | Giám đốc Vận hành tài xế thực hiện kiểm tra và dừng áp dụng khi chênh lệch vượt ngưỡng; Nhóm Kiểm định mô hình kiểm tra độc lập trước mỗi phiên bản; loại biến nhạy cảm và biến thay thế không cần thiết | Giám đốc Vận hành tài xế |
| Theo dõi hoặc thúc ép chạy quá mức, thiếu giải thích | Hiển thị lý do ở mức dễ hiểu, giới hạn mục tiêu an toàn, có kênh khiếu nại và người xem xét độc lập; lưu nhật ký thay đổi mục tiêu | Trưởng phòng Chăm sóc khách hàng |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Vẫn còn rủi ro trung bình đến cao do mô hình suy luận về thu nhập và có thể ảnh hưởng lặp lại tới cùng một nhóm; tác động có thể chỉ đảo ngược một phần sau khi đã mất thu nhập hoặc sức khỏe.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Chỉ thử nghiệm giới hạn, không tự đặt mục tiêu bắt buộc, phải có kiểm định độc lập và kiểm định công bằng, giám sát an toàn, thông báo rõ và kênh khiếu nại trước khi mở rộng. Ủy ban Quản trị AI là cấp duy nhất chấp nhận rủi ro CAP_3; Giám đốc Vận hành tài xế chỉ là chủ hệ thống tuyến 1, chịu trách nhiệm thực hiện biện pháp và không được tự ký chấp nhận rủi ro.
