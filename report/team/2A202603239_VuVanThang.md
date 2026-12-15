# Báo cáo cá nhân · Day 28

- MSSV: `2A202603239`
- Họ và tên: Vũ Văn Thắng
- Mã nhóm và vai trò: `N07` · P4 (Trưởng báo cáo)

## Việc đã thực hiện

- Chặng T4: Phân loại 10 episode (mục `#31–#40` trong `ket-qua/sample40.json`) và phản biện chéo ≥ 5 episode của thành viên khác trong [ket-qua/triage.json](../../ket-qua/triage.json).
- Chặng T6: Tổng hợp bằng chứng từ T2–T5 để hoàn thiện báo cáo một trang [report/team/group_report.md](group_report.md), bảng quyết định kèm điều kiện nghiệm thu [ket-qua/decision.md](../../ket-qua/decision.md) và bộ 5 slide trình bày `ket-qua/present.pdf`.

## Kiểm chứng và điều đã học

- **Kết quả & cách kiểm chứng:** Khi tổng hợp báo cáo nhóm, tôi đã kiểm chứng mối liên hệ giữa tỷ lệ nguyên nhân trên mẫu 40 episode (`65,0% MDL`, `17,5% SNS`, `12,5% LBL`, `5,0% PRC`) với mức suy giảm **Recall có trọng số theo class** (`83,52% [7231/8658] → 78,10% [6762/8658]`, giảm −5,42 điểm % so với −3,60 điểm % của Recall thường). Hai phép đo độc lập đều hội tụ ở cùng kết luận: mô hình v2 có lỗi hồi quy thật và nghiêm trọng trên nhóm đối tượng trọng số cao (`Class 5`) cùng sự gia tăng `IDSW` (`49 → 94`), bên cạnh cụm lỗi quy trình đồng bộ (`PRC`) ngay sau `gap 21` của `sequence_03` (`33/35` hộp miss ở `frame 22` trên cả hai bản).
- **Điều đã học:** Một mẫu phân loại có ưu tiên loại lỗi cấu trúc (`sample40` lấy tối đa 24 lỗi `id/cls/yaw/size`) giúp phát hiện đa dạng chế độ lỗi, nhưng không được nhân thẳng tỷ lệ mẫu đó vào độ sụt Recall mà phải nêu rõ giới hạn lấy mẫu và ra quyết định `Rework` kèm điều kiện định lượng cụ thể cho từng đội (Mô hình, Gán nhãn, Hạ tầng dữ liệu).
