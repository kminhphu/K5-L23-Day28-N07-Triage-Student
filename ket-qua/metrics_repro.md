# Tái lập số liệu — Nhóm N07

Lệnh đã chạy (dán nguyên văn):

```sh
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% (83,38%) | 0,0 điểm % | 5683 / 6816 | Khớp hoàn toàn với công bố (làm tròn 1 chữ số thập phân từ 83,377%). |
| Recall | v2 | 79,8% | 79,8% (79,78%) | 0,0 điểm % | 5438 / 6816 | Khớp hoàn toàn với công bố (làm tròn 1 chữ số thập phân từ 79,783%). Suy giảm 245 TP (−3,60 điểm %). |
| Precision | v1 | 96,8% | 96,8% (96,83%) | 0,0 điểm % | 5683 / 5869 | Khớp hoàn toàn với công bố (186 FP trên 5869 hộp dự đoán). |
| Precision | v2 | 95,9% | 95,9% (95,86%) | 0,0 điểm % | 5438 / 5673 | Khớp hoàn toàn với công bố (235 FP trên 5673 hộp dự đoán). Đội mô hình ghi giảm 1,0 điểm vì tính trước làm tròn: 96,83% − 95,86% = 0,97% ≈ 1,0 điểm %. |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện đổi pred_id | Khớp 100%: đếm số lần `pred_id` đổi giữa hai lần khớp gần nhất trên cùng `track_id` nhãn (kể cả cách qua frame mất dấu, `consecutive_idsw=False`). |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện đổi pred_id | Khớp 100% theo cùng quy tắc đếm `consecutive_idsw=False` (tăng +45 sự kiện đổi ID so với v1). |
| Frag | v1 | 207 | 207 | 0 | 207 lần đứt đoạn khớp | Khớp 100%: tổng `(số đoạn dòng nhãn khớp liên tiếp − 1)` trên các track nhãn có ít nhất 1 lần khớp. |
| Frag | v2 | 225 | 225 | 0 | 225 lần đứt đoạn khớp | Khớp 100% theo cùng quy tắc đếm (tăng +18 đoạn đứt so với v1). |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |
| **GỘP** | **6816** | **5869** | **5683** | **83,4% (5683/6816)** | **96,8% (5683/5869)** | **49** | **207** |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |
| **GỘP** | **6816** | **5673** | **5438** | **79,8% (5438/6816)** | **95,9% (5438/5673)** | **94** | **225** |

## Giao thức đã kiểm

- **Ngưỡng IoU:** BEV IoU ≥ 0,3 (bỏ qua tọa độ `z` và chiều cao `h`, tính giao đa giác xoay 2D trên mặt phẳng BEV).
- **Cách khớp:** Tham lam (`greedy`) từng frame theo IoU giảm dần — cặp `(nhãn, dự đoán)` có BEV IoU cao nhất được ghép trước, mỗi hộp chỉ khớp tối đa một lần.
- **Có xét class không:** Không xét class (`class-agnostic matching`).
- **Cách gộp sequence:** Gộp vi mô (`micro/pooled`) — cộng tổng tử số (`TP`) và tổng mẫu số (`GT` hoặc `Pred`) của cả 5 sequence rồi mới chia (`5683/6816` cho v1; `5438/6816` cho v2). Nếu tính trung bình cộng không trọng số (`macro-average`) của 5 sequence thì Recall v1 = 83,34% và v2 = 79,68% (lệch nhẹ ~0,1 điểm % do số hộp nhãn mỗi sequence khác nhau từ 1079 đến 1662).
- **Phép thử độ nhạy giao thức & nhận xét bước đầu:**
  - *Đổi quy tắc đếm đổi ID sang frame liền kề (`--consecutive-idsw`, giữ `IoU ≥ 0,3`):* Recall và Precision không đổi; `IDSW` giảm từ `49` xuống **`27`** (v1) và từ `94` xuống **`51`** (v2). Điều này cho thấy gần một nửa số lần đổi ID xảy ra sau khi track bị gián đoạn ít nhất 1 frame, nhưng dù đếm theo quy tắc nào thì **IDSW của v2 vẫn cao gấp gần 2 lần v1** (`94 vs 49`, +91,8%; hoặc `51 vs 27`, +88,9%).
  - *Tăng ngưỡng khớp lên `--iou 0.5` (`consecutive_idsw=False`):*
    - **v1:** Recall = **82,1%** (`5598/6816`), Precision = **95,4%** (`5598/5869`), IDSW = **48**, Frag = **221**.
    - **v2:** Recall = **78,6%** (`5359/6816`), Precision = **94,5%** (`5359/5673`), IDSW = **92**, Frag = **233**.
    - Mức suy giảm Recall từ v1 sang v2 ở `IoU ≥ 0,5` vẫn là **−3,5 điểm %** (`82,1% → 78,6%`), khẳng định kết luận v2 suy giảm so với v1 hoàn toàn bền vững, không phải nhiễu do ngưỡng IoU thấp.
  - *Nhận xét quan trọng bác bỏ kết luận đơn giản của đội mô hình:*
    1. Trên **cùng bộ nhãn 6816 hộp GT cố định**, v2 bị tụt Recall và tăng IDSW ở **cả 5/5 sequence** (ví dụ `sequence_02` từ 0 IDSW ở v1 tăng lên 11 IDSW ở v2, mất 56 TP). Vì nhãn không đổi giữa hai lần đo, sự suy giảm từ v1 sang v2 có đóng góp trực tiếp từ bản thân mô hình/tracker v2 (`MDL`).
    2. Tuy nhiên, ở **`sequence_03`**, **cả v1 và v2** đều có Precision thấp bất thường (v1: 86,4% với 137 FP; v2: 85,1% với 144 FP, trong khi 4 sequence còn lại đều đạt Precision 97,5%–100,0%) và Recall thấp nhất (75,2% ở v1; 71,4% ở v2). Hiện tượng cả hai phiên bản cùng lỗi nặng tại một sequence gợi ý mạnh về lỗi dữ liệu/nhãn (`LBL`), cảm biến (`SNS`) hoặc quy trình (`PRC`) cần mổ xẻ ở T3 và T4.
