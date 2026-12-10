# Phân công Day 24 · Dây chuyền cuboid

**Nhóm** — Ánh (A), Tâm (T), Việt (V)

**Dữ liệu:** `sequence_01.zip`, chọn 18 frame khác nhau, mỗi người phụ trách 6 frame.

## 1. Frame và lịch kiểm chéo

| Phần việc | Tác giả | Sáu frame |
| --- | --- | --- |
| L1 | Ánh | `s01f00`, `s01f09`, `s01f18`, `s01f27`, `s01f36`, `s01f45` |
| L2 | Tâm | `s01f04`, `s01f13`, `s01f22`, `s01f31`, `s01f40`, `s01f49` |
| L3 | Việt | `s01f08`, `s01f17`, `s01f26`, `s01f35`, `s01f44`, `s01f53` |

| Phần việc | Vòng 1 · Tác giả → K1 → K2 | Vòng 2 · Tác giả → K1 → K2 |
| --- | --- | --- |
| L1 | Ánh → Tâm → Việt | Ánh → Việt → Tâm |
| L2 | Tâm → Việt → Ánh | Tâm → Ánh → Việt |
| L3 | Việt → Ánh → Tâm | Việt → Tâm → Ánh |

Tác giả tạo hoặc mở task 3D trên CVAT local, kiểm đủ 6 frame, nạp pre-label và xuất CSV `r0` trước khi sửa. K1 và K2 kiểm trên máy của tác giả. Sau mỗi lượt, người vừa thực hiện lưu nhãn, xuất snapshot và ghi audit trước khi bàn giao. Vòng 2 bắt đầu từ bản K2 vòng 1, áp dụng guideline v1 và chạy cổng QC trước khi chuyền.

## 2. Trách nhiệm và đầu ra

| Người | Việc phụ trách | Tệp bàn giao trong `ket-qua/` |
| --- | --- | --- |
| **Ánh** | Tạo lịch và ghi phiên làm việc. Tổng hợp guideline, mã lỗi và đề xuất của nhóm. Cập nhật v1 theo đề xuất đã duyệt. Soát hồ sơ và ghép 5 slide từ nội dung ba người. | `TEAM.md`, `session.md`, `schedule.csv`, `schedule_r2.csv`, `guideline_v0.md`, `guideline_v1.md`, `cr_form.csv`, `present.pdf` |
| **Tâm** | Chọn cấu hình PointPillars chung và hướng dẫn chạy pre-label. Gom luật từ ba thành viên, chạy đo precision/recall và hướng dẫn dùng cổng QC vòng 2. Chuẩn bị số liệu pre-label và script cho slide. | `checks.py` có ít nhất 6 luật, `script_report.md` |
| **Việt** | Gom audit và snapshot. Tổng hợp số liệu trước/sau của từng người. Chốt mẫu, chia lượt quét frame và gom kết quả QC5. Ghi quyết định lô và số Gold do Coach công bố. | `audit_log_r1.csv`, `audit_log_r2.csv`, `member_report_v0.md`, `member_report_v1.md`, `qc5.csv`, `qc5-frames.csv`, `decision.md` hoặc `qc5.pdf`, `gold_report.md` |

Mỗi người đóng góp ít nhất một luật mới, ghi một điểm yếu có số liệu vòng 1, mục tiêu vòng 2 và kết quả đo lại. Việt chia khoảng 20 cuboid/người theo mẫu QC5 của cả nhóm và phân công quét ít nhất một frame mỗi phần việc. Bản dùng để QC5 và đối chiếu Gold là bộ snapshot K2 vòng 2 đã khóa.

## 3. Snapshot cần giao

Đặt dưới `ket-qua/snapshots/`. Áp dụng đủ 7 tệp cho từng phần việc `L1`, `L2`, `L3`, tổng 21 CSV.

| Mốc | Ví dụ cho L1 |
| --- | --- |
| Pre-label gốc | `r0_L1.csv` |
| Vòng 1 | `r1_L1_T.csv`, `r1_L1_K1.csv`, `r1_L1_K2.csv` |
| Vòng 2 | `r2_L1_T.csv`, `r2_L1_K1.csv`, `r2_L1_K2.csv` |

## 4. Danh sách để tạo lịch

Chép vào `local/frames.txt` và giữ nguyên thứ tự.

```text
s01f00
s01f09
s01f18
s01f27
s01f36
s01f45
s01f04
s01f13
s01f22
s01f31
s01f40
s01f49
s01f08
s01f17
s01f26
s01f35
s01f44
s01f53
```

Chạy từ thư mục gốc repo Day 24. Ghi SHA256 in trên terminal vào `session.md`.

```powershell
python scripts/session.py local/frames.txt A T V --out ket-qua/schedule.csv
python scripts/session.py local/frames.txt A T V --round 2 --out ket-qua/schedule_r2.csv
```
