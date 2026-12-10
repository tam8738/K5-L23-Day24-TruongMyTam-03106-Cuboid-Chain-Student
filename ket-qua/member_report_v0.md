# Báo cáo điểm yếu v0 · Nhóm ATV

Nguồn: `audit_log_r1.csv` (9 dòng, 9 lỗi tìm thấy sau lượt K1). Toàn bộ là E6 do pre-label (nguồn PL) còn sót ở bản tác giả.

## Bảng 1 · Mã lỗi × tác giả
| Tác giả | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng | Số hộp T |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A (L1) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 3 | 101 |
| T (L2) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 85 |
| V (L3) | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 6 | 108 |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm
K1 và K2 đều chưa bỏ lọt lỗi nào được xác minh. Gây thêm: 0. Chưa có hộp nào bị K1 làm hỏng.

## Mỗi người một điểm yếu, một hành động
Chỉ số: số lỗi E6 trên 100 hộp ở snapshot T.

| Thành viên | Điểm yếu (có số) | Hành động đo được ở vòng 2 | Chỉ số kiểm tra | Mục tiêu |
| --- | --- | --- | --- | --- |
| A | E6: 3/101 hộp (2,97 trên 100) | Xóa hộp < 5 điểm trước khi lưu | E6 trên 100 hộp | 1,0 |
| T | E6: 0/85 (0,00 trên 100), chưa có điểm yếu đo được | Đối chiếu camera mọi cờ R_HEAD | E6 trên 100 hộp | 0,0 |
| V | E6: 6/108 (5,56 trên 100) | Xóa hộp > 30 m có < 10 điểm trước khi lưu | E6 trên 100 hộp | 2,0 |

## Lỗi lặp lại cả nhóm
| Mã lỗi | Số lần | Quy tắc gây ra | Mã đề xuất |
| --- | --- | --- | --- |
| E6 | 9 | R-ATV-02 | ĐX-01 |

## Lưu ý
Phản hồi nghề nghiệp, không dùng để xếp hạng. Nhãn lượt tác giả được sửa bán tự động bằng script; lượt kiểm dùng điểm LiDAR (AI hỗ trợ).
