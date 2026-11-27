# Báo cáo Day 14 — Dinh Duc Hieu — 2A202603327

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
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có. Trong cả 3 lần leave-one-out, cấu hình chọn từ 2 frame còn lại đều là `score_thr` 0.5 + `min_points` 5, và trên frame bị bỏ ra nó đạt đúng mức tốt nhất có thể (7.3 / 3.5 / 4.9). Chi phí cũng giảm trên cả 3 frame chứ không chỉ trung bình (9.7 → 7.3, 8.8 → 3.5, 11.8 → 4.9). Vì vậy tôi chọn cấu hình này. Tuy nhiên tập A chỉ có 3 frame, nên "ổn định" ở đây chỉ có nghĩa là ổn định trong 3 cảnh này, chưa chứng minh được cho cảnh khác (xem mục 4).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_327/compare/s03f33.jpg)

- `scripts/pp_compare.py` báo giảm 48% công sửa trên tập A (30.3 → 15.7; s01f10 9.7 → 7.3, s02f41 8.8 → 3.5, s03f33 11.8 → 4.9).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng về hướng. Tăng `score_thr` lên 0.5 là thay đổi chính: số box phải xóa giảm từ 81 xuống 19 (bớt 62 box, tương đương 18.6 điểm chi phí). Đổi lại, số box phải thêm tăng từ 5 lên 9 (+4 điểm) vì một vài vật thật có score thấp bị lọc mất, đúng như rủi ro tôi đã nêu. Số box phải sửa giữ nguyên ở 2. Phần lợi từ box thừa lớn hơn nhiều so với phần thiệt từ box sót, nên tổng chi phí giảm 48%. Điểm tôi chưa dự đoán: cấu hình tốt nhất còn cần thêm `min_points` = 5 để loại các box gần như không có điểm LiDAR.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_327/frames_B.txt --config d14_327/best_config.json --gt d14_327/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 34 | 37 | 6 | 50.2 |

- Loại box tốn công sửa nhất ở tập B: box phải **thêm**: 37 box, chiếm 37/50.2 chi phí. Tiếp theo là box phải xóa (34 box, 10.2 điểm), còn box phải sửa chỉ có 6 (3.0 điểm). Theo nhật ký sửa trên CVAT, phần lớn box phải thêm là vật bị sót hoàn toàn: người đi bộ, người đi xe máy/xe đạp ở ngã tư và vỉa hè, xe bị xe khác che, cùng xe buýt/xe tải. Box phải xóa chủ yếu nằm trên bụi cây, hàng rào hoặc xe đạp/xe máy dựng không người. Khác với tập A (lỗi chủ yếu là xóa: 81 xóa, 5 thêm), tập B có nhiều ngã tư và đường đông xe máy, người đi bộ, nên `score_thr` 0.5 chọn trên tập A đã cắt mất nhiều vật thật ở tập B. Script không tính hộp chỉ quay ngược 180° là "sửa", nên số sửa thấp dù nhiều hộp đã được chỉnh hướng.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Chỉ tune trên 3 frame:** tập A ít người đi bộ và xe máy, nên cấu hình tối ưu cho tập A (`score_thr` 0.5) lại làm sót nhiều Pedestrian/Cyclist ở tập B. Chi phí trung bình mỗi frame tương đương (15.7 trên 3 frame ≈ 5.2/frame so với 50.2 trên 12 frame ≈ 4.2/frame), nhưng cơ cấu lỗi khác hẳn: tập A chủ yếu là xóa, còn tập B chủ yếu là thêm (37 thêm, 34 xóa, 6 sửa).
  2. **Model KITTI không có lớp Truck/Bus:** mọi xe buýt, xe tải đều bị dự đoán là Car hoặc bị bỏ sót, nên luôn phải đổi lớp hoặc thêm tay. Ở tập B, các xe buýt, xe tải và xe van chở hàng đều phải đổi lớp từ Car hoặc vẽ thêm. Tùy độ lệch vị trí so với dự đoán, script tính box đổi lớp là "sửa" hoặc thành một cặp xóa + thêm. Không tham số `score_thr`/`min_points` nào sửa được lỗi này.
  3. **Chi phí là công thức, chưa phải thời gian thật:** thêm một box (1.0) và sửa một box (0.5) được tính cố định, trong khi thực tế thêm một xe buýt thưa điểm hay chỉnh hướng một xe máy tốn thời gian khác nhau. Định nghĩa "sửa" cũng phụ thuộc ngưỡng ghép box.
  4. **Ground truth do một người sửa:** một số ca chưa chắc chắn (xe van là Car hay Truck, vật thưa điểm gần ngưỡng 50 m, vật sau bụi cây) có thể được người khác gán khác, làm số đo tập B thay đổi vài điểm.