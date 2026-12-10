# Báo cáo cải thiện v1 · Nhóm ATV

Cùng chỉ số, đơn vị và cơ sở với v0: số lỗi E6 trên 100 hộp ở snapshot T. Vòng 2 bắt đầu từ bản K2 vòng 1 và chạy cổng QC (`checks.py`) trước khi chuyền. Vai đã đổi: K1/K2 hoán nhau theo `schedule_r2.csv`.

| Thành viên | Vòng 1 | Mục tiêu | Vòng 2 | Mức đạt |
| --- | ---: | ---: | ---: | ---: |
| A (L1) | 2,97 | 1,0 | 0,00 (0/98) | 100% |
| T (L2) | 0,00 | 0,0 | 0,00 (0/85) | 0% (vòng 1 không có lỗi để giảm) |
| V (L3) | 5,56 | 2,0 | 0,00 (0/102) | 100% |

Trung bình 66,7%, tức 4,67/7 điểm theo RUBRIC.

## Kết luận có số
1. Hai luật R_PTS và R_FAR_PTS không gắn cờ trên 285 hộp ở snapshot T vòng 2. Vòng 1 ghi nhận 12 cờ theo luật cho 9 hộp E6 ở snapshot T.
2. Số hộp: L1 98, L2 85, L3 102 (từ 101, 85, 108 ở vòng 1) vì 9 hộp ma được xóa ở K1.
3. Cổng QC còn 3 cờ chưa xác minh ở L1 (R_HEAD 2, R_CENTER 1), giữ lại vì chưa đối chiếu được camera.

## Hạn chế
- Mức đạt phản ánh việc K1 vòng 1 đã xóa 9 hộp ma. Snapshot r2_T giống r1_K2, vòng 2 chưa có chỉnh sửa nhãn nào khác, nên cải thiện đến từ việc xóa ở vòng 1, không phải từ một hành vi mới ở vòng 2.
- Audit vòng 2 chỉ có tiêu đề, nên chưa đo được recall và chưa có căn cứ từ audit để kết luận ba hộp được giữ là đúng.

## Phát hiện sau QC5
Quét frame bằng camera xác minh 15 vật thật chưa có hộp (E5 nặng, tất cả ≤ 30 m) trong 6 frame đã quét. Pre-label của PointPillars không phát hiện chúng và bước sửa bán tự động cũng không thêm hộp. Đây là lỗi lớn nhất còn lại, không nằm trong chỉ số E6 ở trên.
