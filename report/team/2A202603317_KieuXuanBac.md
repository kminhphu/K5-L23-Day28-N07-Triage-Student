# Báo cáo cá nhân · Day 28

- MSSV: `2A202603317`
- Họ và tên: Kiều Xuân Bắc
- Mã nhóm và vai trò: `N07` · P1 (Trưởng đánh giá)

## Việc đã thực hiện

- Chặng T2: Chạy `evalkit` tái lập toàn bộ chỉ số gộp và theo 5 sequence cho v1 & v2, kiểm định độ nhạy giao thức (`--iou 0.5`, `--consecutive-idsw`) và hoàn thiện [ket-qua/metrics_repro.md](../../ket-qua/metrics_repro.md).
- Chặng T3 & T6: Thực hiện cắt lát Recall đa chiều (khoảng cách, class 1–5, mật độ điểm LiDAR, vị trí frame & khoảng đứt dữ liệu) trong [ket-qua/slices.md](../../ket-qua/slices.md) và tính Recall có trọng số theo class cho [report/team/group_report.md](group_report.md).
- Chặng T4: Phân loại 10 episode (mục `#11–#20` trong `ket-qua/sample40.json`) và phản biện chéo ≥ 5 episode của thành viên khác trong [ket-qua/triage.json](../../ket-qua/triage.json).

## Kiểm chứng và điều đã học

- **Kết quả & cách kiểm chứng:** Tôi đã kiểm chứng tính bền vững của mức suy giảm Recall v1 → v2 (`83,4% [5683/6816] → 79,8% [5438/6816]`, −3,60 điểm %) bằng cách tăng ngưỡng khớp lên `BEV IoU ≥ 0,5` (`82,1% → 78,6%`, vẫn giảm −3,5 điểm %) và cắt lát theo từng lớp `Class 1–5` trên cùng tập mẫu số 6816 hộp nhãn. Phép cắt lát chỉ ra riêng `Class 5` sụt từ `84,5% (441/522)` xuống `44,3% (231/522)` (−40,2 điểm %), đóng góp đúng `210 / 245` TP bị mất (85,7%), và tổng TP mất của 5 class (`21 + 0 + 0 + 14 + 210 = 245`) khớp chính xác 100% với chênh lệch gộp.
- **Điều đã học:** Chỉ số gộp (`pooled`) rất dễ che giấu lỗi nghiêm trọng ở các lớp ít mẫu nhưng quan trọng về an toàn (`Class 5` chỉ chiếm 7,7% số hộp nhãn nên khi sập −40,2 điểm % chỉ làm Recall gộp giảm 3,6 điểm %); luôn phải báo cáo kèm tử số/mẫu số theo từng lát cắt và dùng Recall có trọng số trước khi kết luận chất lượng mô hình.
