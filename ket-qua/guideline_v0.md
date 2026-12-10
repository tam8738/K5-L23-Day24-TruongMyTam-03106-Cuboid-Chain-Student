# Guideline v0 · Nhóm ATV (A, T, V)

Lớp: Car, Truck, Bus, Cyclist, Pedestrian. Dùng cuboid **Shape**. Chỉ gán vật trong 50 m có đủ điểm LiDAR hoặc thấy rõ trên camera.

| Rule ID | Chủ đề | Quy tắc (đo được) |
| --- | --- | --- |
| R-ATV-01 | Che khuất | Bật `occluded` khi vật bị che từ 15% đến 20% diện tích trở lên trên camera. Vật bị che hơn 60% mà còn ≥ 10 điểm trong hộp vẫn gán, ghi chú "che nặng". |
| R-ATV-02 | Thưa điểm | Vật ≤ 30 m phải có hộp dù thưa, chỉ cần ≥ 5 điểm hoặc thấy rõ trên camera. Vật trong khoảng 30 m đến 50 m cần ≥ 10 điểm. Hộp có < 5 điểm và trùng mặt đất là hộp ma, xóa. |
| R-ATV-03 | Hướng đầu xe | Xác định đầu/đuôi bằng ảnh camera (đèn hậu = đuôi). Yaw lệch ≤ 30° so với hướng đúng là đạt. Lệch hơn 90° là ngược đầu (E1 nặng). Xe đỗ cùng dãy phải cùng hướng. |
| R-ATV-04 | Đáy chạm đường | Đáy hộp cách mặt đường ≤ 0,3 m, kiểm ở view Side. Hạ cả hộp, không kéo riêng cạnh đáy để giữ chiều cao. |
| R-ATV-05 | Ranh giới Car/Truck | Bán tải và van gán **Car** nếu dài ≤ 5,3 m và cao ≤ 2,1 m. Dài hơn 5,3 m hoặc cao hơn 2,1 m gán **Truck**. Xe buýt dài ≥ 10 m gán **Bus**. |
| R-ATV-06 | Kích thước và tâm | Dài, rộng, cao lệch tối đa 15% so với vật. Tâm hộp lệch cụm điểm tối đa 0,3 m. Hộp phải bao trọn cụm điểm, không cắt thân xe. |

## Mã lỗi chốt (E1–E8, mức mặc định)

| Mã | Lỗi | Mức |
| --- | --- | --- |
| E1 | Sai hướng (lệch 30–90° là chính, > 90° là nặng) | nặng/chính |
| E2 | Sai đáy z (> 0,3 m) | chính |
| E3 | Sai kích thước (> 15% hoặc ngoài Bảng 4.3) | chính |
| E4 | Sai lớp (Pedestrian ↔ Cyclist là nặng) | nặng/chính |
| E5 | Thiếu vật (≤ 30 m là nặng) | nặng/chính |
| E6 | Hộp ma hoặc hai hộp chồng nhau IoU > 0,3 | chính |
| E7 | Lệch tâm > 0,3 m | chính |
| E8 | Sai thuộc tính che khuất | nhẹ |

Không thêm mã riêng (E9, E10) ở v0. Ca mơ hồ: ghi bằng chứng quan sát được vào `ghi_chu` và chuyển phân xử.

Nguồn pre-label: PointPillars (Day 14), cấu hình mặc định, dùng chung cho cả ba phần việc.

## Ghi chú nguồn nhãn v0
Nhãn lượt tác giả (`r1_L<n>_T`) được sửa **bán tự động bằng script** từ pre-label r0 theo R-ATV-02/04/05/06: xóa hộp < 5 điểm hoặc xa mà < 10 điểm, xóa hộp ít điểm hơn khi IoU > 0,3, đổi Car sang Truck/Bus theo kích thước, kẹp kích thước và hạ đáy chạm đường. Lượt K1/K2 chưa phát hiện lỗi nào bằng mắt. Các hộp xóa theo luật chồng hộp cần kiểm tay (xem `local/deleted_check.csv`).
