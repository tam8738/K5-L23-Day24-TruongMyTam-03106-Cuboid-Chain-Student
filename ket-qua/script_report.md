# Báo cáo script · Day 24 (Nhóm ATV)

## 1. Số liệu Pre-label (PointPillars Day 14 → Vòng 1 K2)

Cấu hình chung: PointPillars mặc định (Day 14), áp dụng đồng nhất cho cả 3 phần việc (`L1`, `L2`, `L3`). Công thức tính chi phí sửa: `0,3 × xóa + 1,0 × thêm + 0,5 × sửa`.

| Phần việc | Số frame | Hộp pre-label (`r0`) | Hộp cuối (`r1_K2`) | Giữ nguyên (`kept`) | Đã sửa (`edited`) | Đã xóa (`deleted`) | Vẽ thêm (`added`) | Chi phí sửa | Chi phí vẽ từ đầu | Tiết kiệm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **L1 (A)** | 6 | 211 | 98 | 73 | 21 | 117 | 4 | 49,6 | 98 | **49,4%** |
| **L2 (T)** | 6 | 185 | 85 | 61 | 23 | 101 | 1 | 42,8 | 85 | **49,6%** |
| **L3 (V)** | 6 | 213 | 102 | 75 | 26 | 112 | 1 | 47,6 | 102 | **53,3%** |
| **Tổng (18 frame)** | **18** | **609** | **285** | **209** | **70** | **330** | **6** | **140,0** | **285** | **50,9%** |

## 2. Bộ luật `checks.py` và Kết quả đánh giá Vòng 1

`checks.py` gồm **8 luật**:
- 3 luật mẫu: `R_DAY` → `E2` (đáy lệch mặt đường > 0,3 m), `R_SIZE` → `E3` (kích thước ngoài khoảng chuẩn ±15%), `R_PTS` → `E6` (< 5 điểm LiDAR trong hộp).
- 5 luật mới của nhóm:
  - `R_DUP` → `E6`: Hai hộp cùng frame có tâm cách nhau < 40% cạnh ngắn của hộp nhỏ hơn (hộp trùng).
  - `R_HEAD` → `E1`: Xe (`Car`/`Truck`/`Bus`) ngược hướng > 150° so với ≥ 2 xe cùng lớp trong bán kính 8 m và không có xe nào cùng hướng.
  - `R_CLASS` → `E4`: Kích thước lệch hẳn lớp đã gán (`Car` dài > 6,5 m hoặc cao > 2,4 m; `Pedestrian` dài/rộng > 1,2 m; `Cyclist` dài > 3,0 m và rộng > 1,4 m).
  - `R_FAR_PTS` → `E6`: Vật ở khoảng cách 30–50 m có < 10 điểm LiDAR (theo `R-ATV-02`).
  - `R_CENTER` → `E7`: Trọng tâm cụm điểm LiDAR (khi hộp có ≥ 15 điểm) lệch > 45% chiều dài hoặc chiều rộng hộp.

Đo bằng `script_eval.py --round 1` trên `r1_L<n>_T` và `r1_L<n>_K1`:

| Chỉ số | Tử số / mẫu số | Giá trị |
| --- | --- | --- |
| Dòng audit đối chiếu được | 9 | 9 |
| Recall tổng (và theo `E6`) | 9 / 9 | **1,00** |
| Recall các mã `E1`, `E7` | 0 / 0 | `null` (không có dòng audit đối chiếu) |
| Cờ của script (trên `T` và `K1`) | 15 | 15 |
| Precision tối thiểu | 9 / 15 | **0,60** |

### Phân rã theo mã lỗi (Vòng 1)

| Mã lỗi | Dòng audit | Số cờ | Khớp audit | Recall | Precision tối thiểu |
| --- | ---: | ---: | ---: | ---: | ---: |
| `E1` | 0 | 4 | 0 | `null` (0/0) | 0,00 (0/4) |
| `E6` | 9 | 9 | 9 | 1,00 (9/9) | 1,00 (9/9) |
| `E7` | 0 | 2 | 0 | `null` (0/0) | 0,00 (0/2) |

### Phân rã theo từng luật (Vòng 1)

| Luật | Cờ | Khớp audit | Precision tối thiểu |
| --- | ---: | ---: | ---: |
| `R_PTS` | 6 | 6 | 6/6 = **1,00** |
| `R_FAR_PTS` | 6 | 6 | 6/6 = **1,00** |
| `R_HEAD` | 4 | 0 | 0/4 = **0,00** |
| `R_CENTER` | 2 | 0 | 0/2 = **0,00** |
| `R_DAY`, `R_SIZE`, `R_DUP`, `R_CLASS` | 0 | 0 | `null` (0/0, đã xử lý ở bước lọc bán tự động) |

### Ví dụ cờ đúng và cờ chưa xác minh / cờ nhầm
- **3 ví dụ cờ đúng (`khop_audit=1`):**
  1. `L1` `s01f00` `#1947` (`Cyclist`): `R_PTS` gắn cờ `E6` (chỉ có 3 điểm LiDAR ở 25,5 m) — khớp audit lượt K1, đã xóa.
  2. `L1` `s01f18` `#2002` (`Car`): `R_FAR_PTS` gắn cờ `E6` (5 điểm LiDAR ở 46,6 m, dưới ngưỡng 10 điểm cho vùng 30–50 m) — khớp audit lượt K1, đã xóa.
  3. `L3` `s01f17` `#2368` (`Car`): cả `R_PTS` và `R_FAR_PTS` gắn cờ `E6` (0 điểm LiDAR ở 35,5 m) — khớp audit lượt K1, đã xóa.
- **3 hộp có cờ `khop_audit=0` (`R_HEAD` và `R_CENTER`):**
  - `L1` `s01f00` `#1945` và `s01f09` `#1976` (cờ `E1` từ `R_HEAD`, xuất hiện ở cả `_T` và `_K1` thành 4 cờ); `L1` `s01f27` `#2038` (cờ `E7` từ `R_CENTER`, 2 cờ ở `_T` và `_K1`).
  - Hướng đầu của hai xe còn chờ xác minh bằng camera. Với `#2038`, điểm LiDAR tập trung về một mép hộp, có thể do xe chỉ phản xạ ở một mặt hoặc do hộp lệch tâm. Giữ trạng thái chờ phân xử cho cả ba hộp.

## 3. Kết quả Cổng QC Vòng 2 (`script_eval.py --round 2`)

Ở Vòng 2, trước khi chuyền lượt, mỗi thành viên chạy `python ket-qua/checks.py <snapshot> --data-vf data`:
- Cờ `R_PTS` và `R_FAR_PTS` giảm từ **12 cờ** (ở Vòng 1) xuống **0 cờ** trên toàn bộ các snapshot `r2_L*_T.csv` và `r2_L*_K1.csv`.
- Tổng số cờ tính theo snapshot, hộp và mã lỗi giảm từ **15** xuống **6** trên 6 snapshot T/K1. Vòng 2 còn 3 hộp ở L1: `#1945`, `#1976` do `R_HEAD` và `#2038` do `R_CENTER`. Mỗi hộp xuất hiện ở cả T và K1.
- Audit vòng 2 có 0 dòng đối chiếu. Recall là `null` (0/0) và precision theo audit có cận dưới 0/6. [Kết quả chạy](script_eval_r2.json) · [Danh sách cờ](flags_eval_r2.csv).

## 4. Hạn chế cần đọc kèm số đo
- Recall `9/9` mang tính vòng tròn: 9 dòng audit được xác minh bằng chính tiêu chí số điểm LiDAR mà `R_PTS` và `R_FAR_PTS` dùng, nên script bắt được chúng là đương nhiên. Số đo này chưa chứng minh script bắt được lỗi mà người nhìn thấy bằng mắt.
- Audit Vòng 1 chỉ có 9 dòng, toàn bộ là `E6`. Chưa có lỗi `E1–E5`, `E7`, `E8` do người kiểm bằng mắt.
- Nhãn lượt tác giả được sửa bán tự động bằng script (xem `guideline_v0.md`). Dòng audit ghi nhận hộp ma còn sót sau bước tự động, xóa ở lượt K1.
- Vì vậy recall/precision chỉ nên đọc là kết quả sơ bộ.
