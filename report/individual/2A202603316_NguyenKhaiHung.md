# Báo cáo Day 14 — Nguyễn Khải Hưng — 2A202603316

- Mã học viên dùng với `--student`: `2A202603316`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, chỉ tăng vừa phải (khoảng 0.2–0.3).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn box sót (53 xóa, 10 thêm); chi phí xóa lớn nhất (15.9/29.4). Hộp thừa chủ yếu nằm ở bụi cây, cây trồng ven đường và dải phân cách giữa các làn xe. Tôi nghĩ tham số trên sẽ loại được các hộp này vì hộp ở bụi cây có nhiều điểm (56–286, còn nhiều hơn xe ở xa khoảng 45 m) nhưng score thấp (0.22–0.51), nên `min_points` gần như không lọc được, chỉ `score_thr` mới bỏ được. Rủi ro là mất những xe thật có nhiều điểm nhưng model chấm score lưng chừng (0.3–0.5), như chiếc van xanh ở Pha 1 hay mấy xe đậu score 0.34–0.49 ở s02f31, vì vậy không nên tăng lên 0.4.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 53 | 10 | 7 | 29.4 |
| `best_config.json` | 34 | 11 | 6 | 24.2 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.3; `min_points` 0 → 10.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
s01f07: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.8 (tốt nhất có thể 3.6)
s02f31: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 6.4 (tốt nhất có thể 3.6)
s05f26: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 14.2 (tốt nhất có thể 14.2)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chưa ổn định lắm. Frame nào cũng giảm chi phí so với gốc, nhưng khi xem leave-one-out thì chỉ có `s05f26` đạt đúng mức tốt nhất (14.2). Còn `s02f31` ra 6.4 và `s01f07` ra 8.8, trong khi tốt nhất đều là 3.6. Em vẫn chọn `score_thr=0.3`, `min_points=10` vì tổng chi phí của nó thấp nhất trong 15 cấu hình (24.2). Nhưng mới thử trên 3 frame nên em chưa dám chắc nó tốt cho frame khác.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603316/compare/s05f26.jpg)

- `scripts/pp_compare.py` báo giảm 18% công sửa trên tập A (29.4 → 24.2; s01f07: 6.0 → 3.6, s02f31: 7.9 → 6.4, s05f26: 15.5 → 14.2).
- Nhìn trên tập A: xóa 53 → 34, thêm 10 → 11, sửa 7 → 6. Riêng ảnh `s05f26`: xóa 15 → 9, thêm 10 → 11, sửa 2 → 1.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Theo em là đúng phần lớn.
  - Đúng: `score_thr` giúp nhiều nhất. Chỉ đổi nó thì chi phí từ 29.4 xuống 24.8, còn chỉ đổi `min_points` thì xuống 27.6. Mức tốt nhất là 0.3, nằm trong khoảng 0.2–0.3 em đoán (dù 0.2 gần như không giúp, vẫn 29.1).
  - Đúng: tăng ngưỡng cao quá thì mất vật thật. Số hộp phải thêm là 16 ở mức 0.4 và 23 ở mức 0.5.
  - Chưa đúng: em nghĩ `min_points` gần như không lọc được gì, nhưng thực ra `min_points=10` vẫn giảm được 1.8 khi dùng một mình, và giảm thêm 0.6 khi dùng cùng `score_thr=0.3`.
  - Tính ra, bớt 19 hộp phải xóa (lợi 5.7), thêm 1 hộp bị sót (mất 1.0), bớt 1 hộp phải sửa (lợi 0.5), tổng cộng giảm 5.2.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603316/frames_B.txt --config d14_2A202603316/best_config.json --gt d14_2A202603316/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 136 | 32 | 39 | 92.3 |

- Loại box tốn công sửa nhất ở tập B: là `Car`, chiếm 47.1 trên 92.3 (xóa 82, thêm 6, sửa 33). Tiếp theo là `Cyclist` 28.5 (xóa 45, thêm 12, sửa 6) và `Pedestrian` 11.7 (xóa 9, thêm 9). Nếu tính theo thao tác thì xóa tốn nhiều nhất (40.8), rồi đến thêm (32.0) và sửa (19.5).

## 5. Giới hạn

- Em chỉ tune trên 3 frame nên kết quả chưa chắc chắn. Ví dụ ở `s01f07`, cấu hình chọn từ 2 frame còn lại cho chi phí 8.8, trong khi tốt nhất có thể là 3.6.
- Model được train trên KITTI, chỉ biết Car, Cyclist, Pedestrian, nên sang dữ liệu VF vẫn bị sót vật và không giỏi nhận Truck, Bus.
- Chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là công thức có sẵn, không phải thời gian em sửa thật.
- Nhãn tham chiếu do em tự sửa từ pre-label, chưa có ai kiểm lại, nên nếu em gán sai thì số đo cũng sai theo.
