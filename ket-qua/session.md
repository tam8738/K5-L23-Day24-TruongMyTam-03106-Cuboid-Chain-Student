# Session · Day 24

- Nhóm: Nhom-ATV (A, T, V) · Dữ liệu: `sequence_01` (18 frame, mỗi người 6 frame)
- SEED: Hồ sơ hiện tại chưa ghi SEED của Coach.
- Danh sách frame: `local/frames.txt` (giữ nguyên thứ tự Coach/nhóm giao)
- SHA256 danh sách frame: `f81a269ab656295e5bc87c1a72792919718ff0431c6bff3585928bebb0abd713`

Lệnh tạo lịch:

```
python scripts/session.py local/frames.txt A T V --out ket-qua/schedule.csv
python scripts/session.py local/frames.txt A T V --round 2 --out ket-qua/schedule_r2.csv
```

| Phần việc | T | K1 v1 | K2 v1 | K1 v2 | K2 v2 | Frame |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | A | T | V | V | T | s01f00 s01f09 s01f18 s01f27 s01f36 s01f45 |
| L2 | T | V | A | A | V | s01f04 s01f13 s01f22 s01f31 s01f40 s01f49 |
| L3 | V | A | T | T | A | s01f08 s01f17 s01f26 s01f35 s01f44 s01f53 |

Pre-label: PointPillars (Day 14), cấu hình mặc định (score_thr/min_points mặc định), cùng cấu hình cho cả ba phần việc.
