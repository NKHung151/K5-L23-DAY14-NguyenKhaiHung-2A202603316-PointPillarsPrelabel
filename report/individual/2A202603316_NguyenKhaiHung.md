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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603316/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603316/frames_B.txt --config d14_2A202603316/best_config.json --gt d14_2A202603316/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
