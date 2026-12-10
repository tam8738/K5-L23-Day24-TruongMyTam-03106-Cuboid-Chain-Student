# Quyết định lô · QC 5

**Rework**

## Căn cứ (theo thứ tự luật quyết định)
1. Mẫu: 60 cuboid trong 50 m, 20 hộp mỗi phần việc, từ `r2_L<n>_K2.csv`. Lớp: Car 46, Pedestrian 7, Cyclist 5, Truck 2.
2. Lỗi trong mẫu: 1/60 lỗi chính (E7, 1,7%), 0 lỗi nặng. Dưới ngưỡng 5%.
3. Quét frame: 6 frame (2 mỗi phần việc, xem `qc5-frames.csv`) cho 38 cụm điểm ngoài hộp trong 30 m. Đối chiếu camera: **15 cụm là vật thật chưa có hộp** (xe buýt 24 m ở L2 `s01f13` và 28 m ở L1 `s01f00`, ô tô, xe van, người đi xe máy, tất cả ≤ 30 m), 16 cụm là bụi cây hoặc công trình, 7 cụm còn chờ phân xử.
4. Luật: E5 nặng đã xác minh ở lượt quét dẫn đến **Rework**, kể cả khi mẫu hộp đạt (1/60 lỗi chính).

## Hạn chế
Mẫu được kiểm bằng 8 luật của `checks.py` và điểm LiDAR, chưa xem camera. Quét chỉ phủ 2 frame mỗi phần việc, nên số E5 thực tế có thể lớn hơn 15. Hành động: vẽ hộp cho các vật đã xác minh, quét lại cả 18 frame rồi QC lại.

Người ký: Nhóm ATV (Ánh · Tâm · Việt)
