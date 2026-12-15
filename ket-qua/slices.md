# Cắt lát — Nhóm N07

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số (gộp trên cùng tập 6816 hộp nhãn của 5 sequence ở giao thức chuẩn `BEV IoU ≥ 0,3`, `lab_match >= 0`). Không có lát nào dưới ngưỡng ít mẫu (`< 30` hộp).

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| **Theo khoảng cách BEV** | | | | |
| Khoảng cách 0–10 m | `hypot(x, y) < 10 m` | 92,3% (492/533) | 91,2% (486/533) | Giảm nhẹ −1,1 điểm % (−6 TP); vùng rất gần xe vẫn ổn định. |
| Khoảng cách 10–25 m | `10 m <= hypot(x, y) < 25 m` | 87,7% (1594/1818) | 79,8% (1451/1818) | **Suy giảm mạnh −7,9 điểm % (−143 TP)** dù là cự ly trung bình gần, nhiều điểm LiDAR. |
| Khoảng cách 25–40 m | `25 m <= hypot(x, y) < 40 m` | 83,7% (1684/2013) | 79,3% (1596/2013) | Giảm −4,4 điểm % (−88 TP). |
| Khoảng cách ≥ 40 m | `hypot(x, y) >= 40 m` | 78,0% (1913/2452) | 77,7% (1905/2452) | Gần như không đổi (−0,3 điểm %, −8 TP); cả hai bản đều thấp hơn cự ly gần do thưa điểm (`SNS`). |
| **Theo Class nhãn** | | | | |
| Class 1 | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | Ổn định (−0,5 điểm %, −21 TP); chiếm 67,4% tổng số hộp nhãn nên làm mờ lỗi khi nhìn số gộp. |
| Class 2 | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | Không đổi (0,0 điểm %). |
| Class 3 | `cls == 3` | 80,6% (125/155) | 80,6% (125/155) | Không đổi (0,0 điểm %). |
| Class 4 | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | Giảm nhẹ −1,1 điểm % (−14 TP). |
| **Class 5** | `cls == 5` | **84,5% (441/522)** | **44,3% (231/522)** | **Lát thay đổi hoàn toàn kết luận: sập −40,2 điểm % (−210 TP), chiếm 210/245 = 85,7% tổng TP suy giảm của v2!** |
| **Theo số điểm LiDAR trong hộp** | | | | |
| 0 điểm LiDAR | `n_points == 0` (`src=label`) | 7,1% (46/649) | 6,9% (45/649) | Cả v1 và v2 đều gần như không bắt được (−0,2 điểm %) — dấu hiệu hộp nhãn rỗng (`LBL`), mù cảm biến (`SNS`) hoặc lệch frame (`PRC`). |
| 1–7 điểm LiDAR | `1 <= n_points < 8` (`src=label`) | 11,3% (27/239) | 10,9% (26/239) | Cả hai bản đều rất thấp (−0,4 điểm %) do quá ít điểm phản xạ (`SNS`). |
| **< 8 điểm LiDAR (gộp)** | `n_points < 8` (`src=label`) | **8,2% (73/888)** | **8,0% (71/888)** | Không suy giảm giữa v1 và v2 (−0,2 điểm %), nhưng giải thích tới **815/1133 = 71,9%** tổng lỗi `miss` nền của v1. |
| 8–29 điểm LiDAR | `8 <= n_points < 30` (`src=label`) | 92,8% (1637/1764) | 89,3% (1576/1764) | Giảm −3,5 điểm % (−61 TP) trên hộp đủ điểm. |
| **≥ 30 điểm LiDAR** | `n_points >= 30` (`src=label`) | **95,4% (3973/4164)** | **91,0% (3791/4164)** | **Giảm −4,4 điểm % (−182 TP)** ngay trên các vật thể rất rõ nét → bằng chứng trực tiếp của lỗi mô hình v2 (`MDL`). |
| **Theo vị trí thời gian & khoảng đứt** | | | | |
| Đầu sequence (frame 0–19) | `0 <= frame <= 19` | 88,0% (2427/2758) | 83,8% (2310/2758) | Giảm −4,2 điểm % (−117 TP). |
| Giữa sequence (frame 20–39) | `20 <= frame <= 39` | 83,2% (1808/2174) | 79,2% (1722/2174) | Giảm −4,0 điểm % (−86 TP). |
| Cuối sequence (frame 40–59) | `40 <= frame <= 59` | 76,9% (1448/1884) | 74,6% (1406/1884) | Cả v1 và v2 đều thấp nhất ở đoạn cuối sequence (−2,2 điểm %, −42 TP). |
| Gần khoảng đứt (±1 frame) | `f ∈ [g-2, g+1]` quanh gap `g` | 89,9% (968/1077) | 85,7% (923/1077) | Giảm −4,2 điểm %; gộp chung chưa thấy sập vì phần lớn gap ở `seq_02, 04, 05` vẫn khớp bình thường (xem bóc tách theo sequence bên dưới). |
| Xa khoảng đứt (>1 frame) | `f ∉ [g-2, g+1]` quanh gap `g` | 82,2% (4715/5739) | 78,7% (4515/5739) | Giảm −3,5 điểm % (−200 TP). |
| Gần khoảng đứt (±2 frame) | `f ∈ [g-3, g+2]` quanh gap `g` | 89,2% (1333/1495) | 85,2% (1274/1495) | Giảm −3,9 điểm % (−59 TP). |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **`Class 5` là lát làm đảo ngược hoàn toàn bức tranh chung:** Trong khi các lớp `Class 1–4` gần như giữ nguyên (chỉ giảm từ `0,0` đến `−1,1` điểm %), riêng **`Class 5` sụt từ `84,5% (441/522)` ở v1 xuống `44,3% (231/522)` ở v2 (−40,2 điểm %)**. Chỉ riêng 522 hộp `Class 5` (chiếm 7,7% tập dữ liệu) đã đóng góp **210 / 245 TP bị mất (85,7% tổng mức suy giảm Recall toàn bộ gói)**.
- Kết hợp với lát **khoảng cách `10–25 m`** (`87,7% → 79,8%`, −7,9 điểm %, mất 143 TP) và lát **`≥ 30 điểm LiDAR`** (`95,4% → 91,0%`, −4,4 điểm %, mất 182 TP), có thể khẳng định **phần suy giảm từ v1 xuống v2 chủ yếu là lỗi hồi quy của chính mô hình v2 (`MDL`)** trên vật thể đủ điểm LiDAR (đặc biệt là `Class 5` ở cự ly 10–40 m), **không phải do nhãn dữ liệu gây ra** như đội mô hình kết luận.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

1. **Lát `< 8 điểm LiDAR` (`8,2% (73/888)` ở v1 và `8,0% (71/888)` ở v2):** Đặc biệt có tới **649 hộp nhãn có `0 điểm LiDAR`** (`7,1% (46/649)` ở v1; `6,9% (45/649)` ở v2) và **239 hộp có `1–7 điểm`** (`11,3%` v1; `10,9%` v2). Hai phiên bản có tỉ lệ gần như hệt nhau (chênh 0,2 điểm %), cho thấy đây là trần giới hạn của dữ liệu: hộp nhãn dư/trôi không bám vật thể (`LBL`), vùng khuất/cự ly xa `≥ 40 m` thưa tia LiDAR (`SNS`, Recall cả hai bản ~78%), hoặc hộp nhãn bị lệch vị trí do lỗi đồng bộ frame (`PRC`).
2. **Phân tích theo thời gian & khoảng đứt dữ liệu (`ego.json` có gaps ở `seq_02: [28, 49, 52]`, `seq_03: [5, 21]`, `seq_04: [4, 7]`, `seq_05: [3, 20, 26, 29, 36]`):**
   - Dù lát gộp `Gần khoảng đứt (±1 frame)` trên cả 5 sequence không thấp (`89,9%` v1 / `85,7%` v2), khi bóc tách theo từng sequence theo thời gian thì lộ ra **cụm lỗi đồng loạt nghiêm trọng ngay sau khoảng đứt `gap = 21` của `sequence_03`**: tại **`frame 22`**, có tới **`33/35` hộp nhãn (94,3%)** cùng bị `miss` ở **cả v1 lẫn v2**; kéo dài sang **`frame 23`** (`23/24` hộp miss ở cả v1 & v2) và **`frame 24`** (`15/16` hộp miss ở cả v1 & v2), đồng thời xuất hiện cụm lỗi ở cuối sequence (`seq_03` frame `48, 50`: `15/21` miss ở cả hai bản; `seq_05` frame `45`: `22/37` miss và frame `46`: `15/24` miss ở cả hai bản; khiến lát `Cuối sequence frame 40–59` tụt xuống `76,9%` v1 / `74,6%` v2).
   - Việc hàng chục track cùng lúc bị `miss` (kèm hàng loạt `fp` không khớp làm Precision `sequence_03` rơi xuống `86,4%` v1 / `85,1%` v2) giống hệt nhau trên cả v1 và v2 ngay sau `gap = 21` là bằng chứng điển hình của **lỗi quy trình ghép/đồng bộ frame quanh khoảng đứt (`PRC`)** hoặc lỗi dữ liệu nền, tách biệt hoàn toàn với lỗi suy giảm `Class 5` của mô hình v2.
