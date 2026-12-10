# Báo cáo script · vòng 1

`checks.py`: 8 luật. 3 luật mẫu (R_DAY→E2, R_SIZE→E3, R_PTS→E6) và 5 luật mới (R_DUP→E6, R_HEAD→E1, R_CLASS→E4, R_FAR_PTS→E6, R_CENTER→E7). Đo bằng `script_eval.py --round 1` trên `r1_L<n>_T` và `r1_L<n>_K1`.

| Chỉ số | Tử số / mẫu số |
| --- | --- |
| Dòng audit đối chiếu được | 9 |
| Recall (E6) | 9/9 = 1,00 |
| Precision tối thiểu | 9/15 = 0,60 |
| Cờ của script (trên T và K1) | 15 |

| Luật | Cờ | Khớp audit | Precision |
| --- | ---: | ---: | ---: |
| R_PTS | 6 | 6 | 6/6 |
| R_FAR_PTS | 6 | 6 | 6/6 |
| R_HEAD | 4 | 0 | 0/4 |
| R_CENTER | 2 | 0 | 0/2 |

Ba hộp trong số cờ R_HEAD và R_CENTER chưa xác minh được: L1 s01f00 #1945 và s01f09 #1976 (E1), s01f27 #2038 (E7). Chiếu hộp lên ảnh camera cho thấy hướng đầu không kết luận được ở độ phân giải này, nên giữ nguyên và ghi là cờ chưa xác minh, không tính là lỗi. R_HEAD và R_CENTER cần rà thêm hoặc chỉnh ngưỡng ở vòng 2.

## Hạn chế cần đọc kèm số đo
- Recall 9/9 mang tính vòng tròn: 9 dòng audit được xác minh bằng chính tiêu chí số điểm LiDAR mà R_PTS và R_FAR_PTS dùng, nên script bắt được chúng là đương nhiên. Số đo này chưa chứng minh script bắt được lỗi mà người nhìn thấy bằng mắt.
- Audit chỉ có 9 dòng, toàn bộ là E6. Chưa có lỗi E1–E5, E7, E8 do người kiểm bằng mắt.
- Nhãn lượt tác giả được sửa bán tự động bằng script (xem `guideline_v0.md`). Dòng audit ghi nhận hộp ma còn sót sau bước tự động, xóa ở lượt K1.
- Vì vậy recall/precision chỉ nên đọc là kết quả sơ bộ.
