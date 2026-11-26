# Báo cáo Day 14 — Dinh Duc Hieu — 2A202603327

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `327`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.5
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn hẳn box sót: ở cấu hình gốc phải xóa 81 hộp (24.3/30.3 chi phí) trong khi chỉ thêm 5. Trên ảnh BEV và review_A.md, nhiều hộp thừa có score thấp khoảng 0.2–0.3, nên tăng `score_thr` sẽ loại bớt chúng. Rủi ro là một số vật thật có score thấp (ví dụ Cyclist nhiều điểm) cũng bị loại, làm tăng số hộp phải thêm, nhưng vì hộp thừa nhiều hơn hẳn nên tôi dự đoán tổng chi phí vẫn giảm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 81 | 5 | 2 | 30.3 |
| `best_config.json` | 19 | 9 | 2 | 15.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5; `min_points` 0 → 5
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f10: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 7.3 (tốt nhất có thể 7.3)
  s02f41: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 3.5 (tốt nhất có thể 3.5)
  s03f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 4.9 (tốt nhất có thể 4.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_327/compare/s03f33.jpg)

- `scripts/pp_compare.py` báo giảm 48% công sửa trên tập A (30.3 → 15.7; s01f10 9.7 → 7.3, s02f41 8.8 → 3.5, s03f33 11.8 → 4.9).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_327/frames_B.txt --config d14_327/best_config.json --gt d14_327/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
