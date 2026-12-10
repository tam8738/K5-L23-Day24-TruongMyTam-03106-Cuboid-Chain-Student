# TEAM · Day 24

- Mã nhóm: Nhom-ATV (Ánh · Tâm · Việt)
- Lớp: K5-L23

Dùng bí danh hoặc mã vai. Điền lịch theo từng vòng. T là tác giả, K1 và K2 là hai người kiểm khác nhau.

| Phần việc | T | K1 vòng 1 | K2 vòng 1 | K1 vòng 2 | K2 vòng 2 |
| --- | --- | --- | --- | --- | --- |
| L1 | A | T | V | V | T |
| L2 | T | V | A | A | V |
| L3 | V | A | T | T | A |
| L4 | | | | | |
| L5 nếu có | | | | | |

| Trách nhiệm | Thành viên |
| --- | --- |
| Guideline và mã lỗi | A |
| Gom audit và snapshot | V |
| Sprint script | T |
| Nghiệm thu QC 5 | V |

Mỗi người ghi một việc đã làm và một thay đổi sẽ thử ở vòng 2. Đưa phần tự đánh giá và số liệu vào báo cáo riêng của nhóm.

- A: Soạn guideline v0/v1, tạo lịch chuyền và gán nhãn L1 · Xóa mọi hộp < 5 điểm trước khi lưu ở vòng 2 (ĐX-01)
- T: Chọn cấu hình PointPillars pre-label, gán nhãn L2, viết 8 luật trong `checks.py` và đo precision/recall · Chạy cổng QC tự động trước khi chuyền và đối chiếu camera mọi cờ `R_HEAD` (ĐX-02)
- V: Gán nhãn L3, gom snapshot/audit hai vòng và điều phối nghiệm thu QC5 · Xóa mọi hộp ở khoảng cách 30–50 m có < 10 điểm trước khi lưu ở vòng 2 (ĐX-01)
