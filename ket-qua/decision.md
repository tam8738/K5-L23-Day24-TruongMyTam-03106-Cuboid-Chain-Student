# Quyết định lô · QC 5

**Rework**

## Căn cứ (theo thứ tự luật quyết định)
1. Mẫu: 60 cuboid trong 50 m, 20 hộp mỗi phần việc, từ `r2_L<n>_K2.csv`. Lớp: Car 46, Pedestrian 7, Cyclist 5, Truck 2.
2. Sàng lọc mẫu: 1/60 hộp có cờ E7 (`Q17`, `#2038`), đang chờ phân xử. 59 hộp còn lại không có cờ từ 8 luật tự động. Tỷ lệ 1/60 (1,7%) là tỷ lệ cờ trong mẫu.
3. Quét frame: 6 frame (2 mỗi phần việc, xem `qc5-frames.csv`) cho 38 cụm điểm ngoài hộp trong 30 m. Đối chiếu camera: **15 cụm là vật thật chưa có hộp** (xe buýt 24 m ở L2 `s01f13` và 28 m ở L1 `s01f00`, ô tô, xe van, người đi xe máy, tất cả ≤ 30 m), 16 cụm là bụi cây hoặc công trình, 7 cụm còn chờ phân xử.
4. Luật: theo các dòng xác minh trong nhật ký quét, E5 nặng dẫn đến **Rework** ngay khi đã đối chiếu phạm vi lô.

## Hạn chế
Mẫu được sàng lọc bằng 8 luật của `checks.py` và điểm LiDAR. Kết quả camera ở mục 3 dựa trên nhật ký nhóm có sẵn. Lượt quét bao phủ 2 frame mỗi phần việc. Vẽ hộp cho các vật đã xác minh, phân xử 7 cụm và ca Q17, quét lại cả 18 frame rồi QC lại.

Người ký: Nhóm ATV (Ánh · Tâm · Việt)
