# TEAM · Track 5 · Day 09

- **Tên nhóm** CBS
- **Lớp** L3-Track 5
- **Nhóm đọc chéo sổ đăng ký AI của chúng tôi** 3TH

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 9 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenhung1901 | | | TV1: Ba tuyến quản trị AI (chu trình 1), sổ đăng ký AI Capstone cho 11 hệ thống, kiểm toán sổ đăng ký so với production câu 4 (phần B), chuẩn bị dữ liệu câu 5 |
| 2 | ZuyNoNguyen | | | TV2: Ba sử dụng bị cấm (chu trình 2), tiếp nhận T1–T4 và ghi chép Lab 9 (Lab 9 phần A), kiểm toán hàng chờ câu 2 (phần B) |
| 3 | buiquyanh9-ai | | | TV3: Ủy ban quyết định DriverFast v2 (chu trình 3), đánh giá tác động BonusFit (Lab 9 phần A), kiểm toán câu 3 (phần B), đánh giá tác động Capstone |
| 4 | Danh1126 | Nguyễn Duy Anh |2A202603796 | TV4: Chính sách AI (9 mục, Capstone), mục Bộ máy quản trị AI trong Charter, kiểm toán đồng thuận câu 1 (phần B), ghép tờ trả lời kiểm toán tra-loi.md |
## Vai trong ba chu trình và Lab 9

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to phiếu, hồ sơ, đối chiếu quy tắc phân cấp, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-09/lab-9.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba tuyến | nguyenhung1901 | ZuyNoNguyen | buiquyanh9-ai |
| Chu trình 2 · Chính sách và tiếp nhận | ZuyNoNguyen | Danh1126 | buiquyanh9-ai |
| Chu trình 3 · Ủy ban quyết định | buiquyanh9-ai | Danh1126 | nguyenhung1901 |
| Lab 9 | ZuyNoNguyen | nguyenhung1901 | Danh112 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenhung1901

- Việc đã làm: Phân loại V1–V7 theo ba tuyến và cơ quan quản trị trong `ngay-09/ba-tuyen.csv`; lập sổ đăng ký Capstone cho 11 hệ thống AI kế thừa Ngày 8, bổ sung bốn công cụ shadow AI; chạy đối chiếu sổ với production bằng `scripts/kt4_so_dang_ky.py` và chuẩn bị số liệu bàn giao cho người tổng hợp kiểm toán.
- Điều học được: Tuyến 1 phải sở hữu rủi ro, tuyến 2 thách thức và kiểm định độc lập, tuyến 3 báo cáo cơ quan quản trị. Một hệ thống đang được sử dụng không đồng nghĩa đã được phê duyệt hoặc kiểm định; sổ đăng ký cần được đối chiếu định kỳ với triển khai thực tế.

### @buiquyanh9-ai

- Việc đã làm: Ra quyết định Ủy ban cho DriverFast v2 trong `ngay-09/hoi-dong.md`; viết đánh giá tác động BonusFit và Capstone A10 trong `ngay-09/danh-gia-tac-dong.md` và `capstone/khung-ai/danh-gia-tac-dong.md`; chạy kiểm toán câu 3 bằng `scripts/kt3_thach_thuc.py` và bàn giao số liệu cho TV4; đưa danh mục 15 mục và bảng xếp loại 11 hệ thống AI của Ngày 8 vào `capstone/khung-ai/`, đối chiếu với sổ đăng ký.
- Điều học được: Một quy trình có thể nhanh hơn nhưng vẫn chỉ là “đóng dấu” nếu tỷ lệ duyệt tăng lên 100%, câu hỏi giảm 10,93 lần mà còn 11 lần chấp nhận rủi ro sai thẩm quyền; thách thức hiệu quả phải được đo bằng phát hiện dẫn tới sửa mô hình và đúng người có thẩm quyền mới được chấp nhận rủi ro.

### @ZuyNoNguyen

- Việc đã làm: Viết 3 sử dụng bị cấm cụ thể trong `ngay-09/cam-su-dung.md`; tiếp nhận và phân cấp 4 đề xuất T1–T4 trong `ngay-09/tiep-nhan.csv` để sinh `ket-qua/so-dang-ky-lab.md`; hoàn thành ghi chép `ngay-09/lab-9.md` và chạy mô phỏng hàng chờ câu 2 bằng `scripts/kt2_hang_doi.py` để bàn giao số liệu cho TV4.
- Điều học được: Chính sách cấm chỉ kiểm được khi gắn với dữ liệu, quyết định hoặc hệ thống cụ thể; mô hình phê duyệt “một cửa” qua Ủy ban sẽ bị nghẽn cổ chai (96,67% quá SLA, tồn 48 hồ sơ cuối năm) dù tăng sức chứa phiên, nên cần phân tầng thẩm quyền để Ủy ban tập trung vào các hệ thống rủi ro cao (`CAP_3`).

### @Danh1126

- Việc đã làm: Soạn bản thảo chính sách AI 9 mục (`capstone/khung-ai/chinh-sach-ai.md`), dựng nội dung mục "Bộ máy quản trị AI" cho `capstone/van-hanh/charter-v0.md`, chạy `kt1_dong_thuan.py` và điền bản nháp `ngay-09/lab-9-kiem-toan/tra-loi.md` (câu 1–5).

- Điều học được: Đồng thuận phân cấp giữa các nhóm mới ở mức vừa phải (Fleiss κ = 0.49) do dễ nhầm giữa các cấp/quy tắc; mô hình một cửa dễ nghẽn hàng chờ (quá SLA 96.67%) vì chu kỳ họp cố định; kiểm định độc lập chỉ thực chất khi tách bạch vai trò, có quyền lực buộc thay đổi và sổ đăng ký bám sát thực tế vận hành thay vì chạy hình thức (governance theatre).
