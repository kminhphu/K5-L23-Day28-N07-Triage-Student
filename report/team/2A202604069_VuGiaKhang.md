# Báo cáo cá nhân · Day 28

- MSSV: `2A202604069`
- Họ và tên: Vũ Gia Khang
- Mã nhóm và vai trò: `N07` · P2 (Trưởng phân loại)

## Việc đã thực hiện

- Chặng T4: Điều phối phân chia mẫu 40 episode của mã `N07` ([ket-qua/sample40.json](../../ket-qua/sample40.json)), trực tiếp phân loại 10 episode (mục `#21–#30`), tổ chức phản biện chéo, hợp nhất và rà soát toàn bộ 40/40 mục có bằng chứng số cùng lập luận chặt chẽ trong [ket-qua/triage.json](../../ket-qua/triage.json) (`MDL: 26`, `SNS: 7`, `LBL: 5`, `PRC: 2`).
- Phối hợp đối chiếu các trường hợp lỗi nhãn (`LBL`) và cụm lỗi sau khoảng đứt dữ liệu (`PRC`) sang chặng T5 và T6.

## Kiểm chứng và điều đã học

- **Kết quả & cách kiểm chứng:** Khi rà soát các episode đổi ID (`id`) trong mẫu 40 episode, tôi đã kiểm chứng bằng cách đối chiếu chéo hành vi trên cùng track nhãn giữa bản **v1** và **v2** kết hợp xem quỹ đạo điểm LiDAR trên BEV. Chẳng hạn trên `sequence_02` (nơi v1 đạt `0 IDSW` nhưng v2 có `11 IDSW`), các track nhãn `id-L` vẫn bám mượt trên một cụm điểm xe và v1 giữ ổn định 1 ID dự đoán duy nhất, chứng minh lỗi đổi ID thuộc về tracker v2 (`MDL`) chứ không phải nhãn đứt ID (`LBL`).
- **Điều đã học:** Không bao giờ được gán nguyên nhân gốc hàng loạt chỉ dựa vào tên loại lỗi (`id`, `size`, `miss`, `fp`); cùng là lỗi `id` nhưng phía `id-L` khi v1 giữ nguyên ID là lỗi mô hình (`MDL`), trong khi hai track nhãn không trùng frame nối tiếp nhau trên cùng cụm điểm LiDAR (`id-P`) lại là lỗi nhãn (`LBL`).
