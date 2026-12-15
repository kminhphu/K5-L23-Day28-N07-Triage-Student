# Báo cáo gửi đội mô hình — Nhóm N07

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Tuyên bố của đội mô hình rằng toàn bộ sự suy giảm từ v1 sang v2 do nhãn dữ liệu là **không đúng**: trên cùng bộ 6816 hộp nhãn cố định, riêng lỗi hồi quy của mô hình v2 trên **`Class 5`** (`84,5% → 44,3%`, mất 210 TP) đã chiếm **85,7% tổng mức giảm Recall** (210/245 TP), tracker v2 làm **IDSW tăng gấp đôi từ 49 lên 94** trên cả 5/5 sequence, và trong mẫu 40 episode lỗi của v2 thì **`MDL` cũng chiếm đa số áp đảo với 26/40 episode (65,0%)**. Tuy nhiên, bộ dữ liệu vẫn tồn tại vùng thưa điểm cảm biến (`SNS`: 7/40 episode; 888 hộp `< 8 điểm LiDAR` có Recall ~8% ở cả hai bản), lỗi nhãn cục bộ (`LBL`: 5/40 episode) và lỗi quy trình quanh khoảng đứt (`PRC`: 2/40 episode, điển hình sau `gap 21` của `sequence_03`), nên nhóm quyết định **Rework** mô hình v2 (ưu tiên P0) song song với làm sạch nhãn và kiểm định đồng bộ sau khoảng đứt (P1).

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = **83,4%** (`5683 / 6816`), v2 = **79,8%** (`5438 / 6816`). Chênh lệch = **−3,60 điểm phần trăm** (mất thêm 245 TP trên cùng 6816 hộp nhãn); IDSW tăng từ **49** lên **94** (+45); Frag tăng từ **207** lên **225** (+18).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | ---: | ---: |
| MDL | 26 | 40 |
| LBL | 5 | 40 |
| SNS | 7 | 40 |
| PRC | 2 | 40 |

**Giới hạn suy luận khi quy phần chênh lệch Recall cho từng nguyên nhân:**
- Tỷ lệ trong mẫu 40 episode (`65,0% MDL`, `17,5% SNS`, `12,5% LBL`, `5,0% PRC`) mô tả bức tranh lỗi của bản v2 trên mẫu phân tầng, **không nhân tuyến tính trực tiếp** vào −3,60 điểm % suy giảm Recall vì thuật toán `sample40` ưu tiên lấy tối đa 24 episode lỗi cấu trúc (`id`, `cls`, `yaw`, `size` — nơi hộp đã khớp `IoU ≥ 0,3` nên không làm giảm Recall) trước khi lấy `miss`/`fp`.
- Khi đối chiếu trực tiếp cùng tập 6816 hộp nhãn giữa v1 và v2 (`ket-qua/slices.md`), phần **suy giảm mới phát sinh từ v1 sang v2 (−245 TP)** thuộc về `MDL` ở mức áp đảo: riêng `Class 5` mất 210 TP (−40,2 điểm %) và riêng các hộp rất rõ nét `≥ 30 điểm LiDAR` mất 182 TP (`95,4% → 91,0%`). Ngược lại, phần **Recall trần bị mất chung ở cả hai bản** (1133 FN ở v1) nằm chủ yếu ở lát `< 8 điểm LiDAR` (815/888 hộp cùng bị miss ở cả v1 và v2 do giới hạn `SNS` hoặc hộp nhãn rỗng `LBL`) và cụm sập đồng loạt ngay sau `gap 21` tại `sequence_03` (`PRC`).

## Căn cứ sửa nhãn

Nhóm nộp **25 / 30 thao tác** trong `ket-qua/fixes.csv` (phân bố trên cả 5 sequence: `seq_02` 9 dòng, `seq_01` 6 dòng, `seq_05` 6 dòng, `seq_04` 3 dòng, `seq_03` 1 dòng). Toàn bộ 25 thao tác được xác lập thuần túy từ **đám mây điểm LiDAR và tính nhất quán động học nội tại của nhãn** (tuyệt đối không sao chép hộp dự đoán v2) và đã kiểm chứng trực quan trên BEV của `error_triage.html`:
- **Dòng 1–2 (`delete_label`, 2 thao tác):** Xóa các track nhãn rỗng có **0 điểm LiDAR xuyên suốt mọi frame** ở cự ly gần (`< 25 m`) sau khi kiểm tra hình học tia quét xác nhận không bị phương tiện nào phía trước che khuất.
- **Dòng 3–14 (`merge`, 12 thao tác):** Gộp các cặp track nhãn không trùng frame, kết thúc tại `f` và nối tiếp ngay tại `f+1` (không qua `gap`), cùng class, cả hai đầu đều có cụm điểm LiDAR thực (`≥ 5` điểm) và độ lệch vị trí sau bù chuyển động `ego` dưới `0,75 m` trên cùng một vật thể.
- **Dòng 15–16 (`set_size`, 2 thao tác):** Khôi phục kích thước `l, w, h` cho các track có ≥ 75% số frame ổn định bám sát cụm `≥ 15` điểm LiDAR nhưng bị 1–2 frame nhảy kích thước đột biến `> 1,9×`, đưa về kích thước trung vị lành của chính track nhãn đó.
- **Dòng 17–25 (`set_yaw`, 9 thao tác):** Sửa các frame đơn lẻ bị lật hướng `yaw` ngược `~180°` (`> 150°`) so với cả hai frame liền kề `f-1` và `f+1` của chính track nhãn đó (khi hướng giữa `f-1` và `f+1` ổn định `< 25°`).
- **Giới hạn công cụ sửa & cách kiểm chứng:** Các lỗi thiếu nhãn trên vật thể thực (gây `fp` ở cả v1 và v2) không có lệnh thêm track trong `fixes.csv` nên được đưa vào bảng Khuyến nghị. Mọi phép tính tổng hợp/gợi ý hỗ trợ đều được nhóm kiểm chứng độc lập lại bằng `evalkit` và đối chiếu mắt thường trên BEV. *(Phần chất lượng nhãn khôi phục khi Coach trả kết quả: …).*

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** (Hồi quy phát hiện `Class 5` & tăng đổi ID trên v2) | Chiếm **26/40 (65,0%)** mẫu phân loại; Recall `Class 5` sập từ **84,5% (441/522)** xuống **44,3% (231/522)** (−40,2 điểm %, chiếm **210/245 = 85,7%** TP mất mát); hộp `≥ 30 điểm LiDAR` giảm từ **95,4% (3973/4164)** xuống **91,0% (3791/4164)**; `IDSW` tăng **49 → 94** (+91,8%, riêng `seq_02` từ `0 → 11`). | Kiểm tra nhánh head/ngưỡng score của `Class 5` trên detector v2 và sửa logic liên kết ID của tracker v2 trước khi phát hành. | **P0 (Cao nhất)** |
| 2 | **LBL** (Đứt/nhảy ID nhãn, sai kích thước/hướng/class, thiếu nhãn & hộp rỗng) | Chiếm **5/40 (12,5%)** mẫu phân loại; toàn gói có **649** hộp nhãn `0 điểm LiDAR` (Recall ~7% ở cả 2 bản); `sequence_03` có Precision thấp ở cả v1 (**86,4%, 137 FP**) và v2 (**85,1%, 144 FP**) một phần do vật thể thật có điểm LiDAR nhưng thiếu nhãn. | Áp dụng bản sửa nhãn có kiểm chứng LiDAR (`ket-qua/fixes.csv`), rà bổ sung các track vật thể thật bị thiếu nhãn (`fp` xuất hiện ở cả v1 & v2) và khóa kích thước theo track khi gán nhãn. | **P1** |
| 3 | **PRC** (Lỗi đồng bộ/xử lý quanh khoảng đứt dữ liệu) | Chiếm **2/40 (5,0%)** mẫu phân loại; ngay sau `gap = 21` của `sequence_03`, cả v1 và v2 cùng `miss` đồng loạt **`33/35` hộp ở `f22` (94,3%)**, **`23/24` ở `f23`**, **`15/16` ở `f24`**; đoạn cuối `seq_05` (`f45–f46`) cả hai bản cùng `miss` `22/37` và `15/24` hộp. | Kiểm tra pipeline ghép timestamp LiDAR – nhãn và cơ chế reset bù chuyển động `ego` sau các frame `ego = null` trước khi tính chỉ số đánh giá. | **P1** |
| 4 | **SNS** (Thưa điểm LiDAR ở xa / bị che khuất) | Chiếm **7/40 (17,5%)** mẫu phân loại; lát `< 8 điểm LiDAR` chỉ đạt Recall **8,2% (73/888)** ở v1 và **8,0% (71/888)** ở v2; lát khoảng cách `≥ 40 m` đạt ~**78%** ở cả hai bản (thấp hơn `91–92%` ở `0–10 m`). | Báo cáo tách bạch chỉ số đánh giá mô hình trên vùng đủ tín hiệu (`≥ 8 điểm LiDAR`) và vùng giới hạn cảm biến (`< 8 điểm LiDAR`). | **P2** |

## Recall có trọng số theo class

Chọn trọng số ưu tiên nhóm đối tượng tham gia giao thông dễ tổn thương / kích thước nhỏ cần độ an toàn cao (`Class 4, 5` có trọng số **2**; các lớp phương tiện lớn/phổ biến `Class 1, 2, 3` có trọng số **1**). Áp dụng cùng bộ trọng số `{1: 1, 2: 1, 3: 1, 4: 2, 5: 2}` và cùng giao thức khớp (`BEV IoU ≥ 0,3`, class-agnostic) trên toàn bộ 6816 hộp nhãn cho cả v1 và v2:

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | 7231 | 8658 | **83,5%** (83,52%) |
| v2 | 6762 | 8658 | **78,1%** (78,10%) |

- **So với Recall thường:** Recall thường giảm **−3,60 điểm %** (`83,38% → 79,78%`), nhưng **Recall có trọng số giảm mạnh tới −5,42 điểm %** (`83,52% → 78,10%`, mức suy giảm lớn hơn gấp **1,5 lần**). Lý do là v2 suy giảm nghiêm trọng nhất ở **`Class 5`** (`84,5% [441/522] → 44,3% [231/522]`, mất 210 TP, chiếm 85,7% tổng TP mất mát), đúng vào lớp có trọng số an toàn cao (`w = 2`).
- **IDSW (báo riêng):** Tăng từ **49** lần đổi ID (v1) lên **94** lần đổi ID (v2), tức **+45 sự kiện (+91,8%)**, xuất hiện đồng loạt trên cả 5/5 sequence (ngay cả khi chỉ đếm frame liền kề `--consecutive-idsw`, v2 vẫn tăng từ **27** lên **51** lần đổi ID).

## Quyết định: **Rework** (cả Mô hình v2 và Bộ nhãn / Quy trình quanh khoảng đứt) — điều kiện: khôi phục Recall `Class 5 ≥ 84%`, giảm `IDSW ≤ 49`, và làm sạch nhãn / đồng bộ frame sau `gap` trước khi đánh giá phát hành lại.

Chi tiết trong `ket-qua/decision.md`.
