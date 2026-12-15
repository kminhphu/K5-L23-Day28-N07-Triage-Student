# Báo cáo cá nhân · Day 28

- MSSV: `2A202603337`
- Họ và tên: Khưu Minh Phú
- Mã nhóm và vai trò: `N07` · P3 + P5 (Trưởng sửa nhãn kiêm Điều phối)

## Việc đã thực hiện

- Điều phối tiến độ nhóm `N07` trong suốt buổi lab, quản lý cấu trúc tệp nộp theo `SUBMISSION.md`, đảm bảo tuân thủ quy định bảo mật dữ liệu VinFast (`RULES.md`) và thực hiện commit/push hai mốc tag `fixes-d28`, `nop-d28`.
- Chặng T4: Phân loại 10 episode (mục `#01–#10` trong `ket-qua/sample40.json`) và phản biện chéo ≥ 5 episode của thành viên khác để hoàn thiện [ket-qua/triage.json](../../ket-qua/triage.json).
- Chặng T5: Kiểm chứng bằng chứng LiDAR trên trình xem BEV, rà soát thứ tự ràng buộc hợp lệ của **25/30 thao tác** (`2 delete_label`, `12 merge`, `2 set_size`, `9 set_yaw`) và xuất [ket-qua/fixes.csv](../../ket-qua/fixes.csv).

## Kiểm chứng và điều đã học

- **Kết quả & cách kiểm chứng:** Trước khi đưa một hộp nhãn `0 điểm LiDAR` vào lệnh `delete_label` hoặc một cặp track đứt ID vào lệnh `merge` trong `ket-qua/fixes.csv`, tôi đã kiểm chứng bằng hai lớp độc lập với dự đoán v2: (1) kiểm tra hình học góc chiếu tia LiDAR từ gốc xe thu và độ lệch quỹ đạo sau bù chuyển động `ego` (`< 0,75 m` giữa hai frame liền kề không qua `gap`), sau đó (2) mở trực tiếp trình xem BEV trên `error_triage.html` để xác nhận không có xe chắn phía trước và toàn bộ 25 dòng đều báo trạng thái hợp lệ.
- **Điều đã học:** Không phải mọi hộp nhãn `0 điểm LiDAR` đều là lỗi nhãn — trong tổng số 649 hộp `0 điểm` của gói dữ liệu (Recall ~7% ở cả v1 và v2), phần lớn là vật thể ở xa hoặc bị xe phía trước che khuất tia quét (`SNS`); nếu sửa nhãn mà không kiểm tra góc che khuất hoặc sửa theo hộp dự đoán v2 thì sẽ làm hỏng nhãn thật và làm sai lệch chuẩn đánh giá độc lập.
