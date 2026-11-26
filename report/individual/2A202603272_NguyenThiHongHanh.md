# Báo cáo Day 14 — Nguyễn Thị Hồng Hạnh — 2A202603272

- Mã học viên dùng với `--student`: `272`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Có nhiều box thừa (false positive) và một số vật bị bỏ sót; ví dụ ở vùng cây cối (như quan sát trên `s02f53`), pre-label đặt sai nhiều box `Car` lên phần cây.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1, min_points=0`) | 27 | 1 | 2 | 10.1 |
| `best_config.json` (`score_thr=0.1, min_points=5`) | 26 | 1 | 2 | 9.8 |

- Tham số đã đổi trong `best_config.json`: `min_points: 0 -> 5` (giữ `score_thr: 0.1`).
- Kết quả leave-one-out (`scripts/pp_sweep.py`):
  - `s01f48: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 5.0 (tốt nhất có thể 5.0)`
  - `s02f16: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 2.1 (tốt nhất có thể 2.1)`
  - `s04f10: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 2.7 (tốt nhất có thể 1.5)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình `score_thr=0.1, min_points=5` ổn định trên 2/3 frame (`s01f48` đạt 5.0/5.0 và `s02f16` đạt 2.1/2.1), riêng `s04f10` đạt 2.7 so với mức tốt nhất có thể là 1.5 (khi `score_thr=0.5`). Tuy nhiên, tăng `score_thr` lên 0.5 làm tăng mạnh số box bị sót ở `s01f48` (từ 5.0 lên 12.1) và `s02f16` (từ 2.1 lên 4.6), nên tổng chi phí toàn tập A tăng từ 9.8 lên 18.2. Vì vậy vẫn chọn `score_thr=0.1, min_points=5` (giảm nhẹ 1 box thừa ít điểm so với cấu hình gốc mà không làm tăng box bị sót).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_272/compare/s04f10.jpg)

- `scripts/pp_compare.py` báo giảm **3%** công sửa trên tập A (tổng chi phí giảm từ `10.1` xuống `9.8`; riêng `s04f10` giảm từ `3.0` xuống `2.7`, hai frame còn lại giữ nguyên `5.0` và `2.1`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  1. Dự đoán `score_thr` chưa đúng với kết quả sweep: `best_config.json` giữ `score_thr=0.1` và tăng `min_points` từ 0 lên 5.
  2. Cấu hình này giảm 1 box xóa (`27 → 26`), giữ nguyên 1 box thêm và 2 box sửa; chi phí giảm từ `10.1` xuống `9.8` (**3%**). Tăng `score_thr` lên `0.3–0.5` giảm box xóa (`27 → 4`) nhưng làm box thêm tăng (`1 → 16`), khiến chi phí tăng lên `18.2`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --data "data\Data-VF" --frames d14_272/frames_B.txt --config d14_272/best_config.json --gt d14_272/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 236 | 15 | 10 | 90.8 |

*(Thống kê thêm: GT 174 box trong 50 m, dự đoán 395 box, khớp 159 box. Phân bố lớp: `pred_B` có 278 Car, 99 Cyclist, 18 Pedestrian; `ref_B` có 134 Car, 24 Cyclist, 11 Pedestrian, 4 Truck, 2 Bus.)*

- Loại box tốn công sửa nhất ở tập B: Các box dự đoán thừa (236 box bị xóa, chi phí `236 × 0.3 = 70.8` trên tổng `90.8`), tập trung nhiều ở lớp `Car` (278 dự đoán so với 134 trong `ref_B`) và `Cyclist` (99 dự đoán so với 24 trong `ref_B`). Ngoài ra, model KITTI không có lớp `Truck` (4 box) và `Bus` (2 box) nên phải thêm hoặc đổi lớp thủ công (15 box thêm mới, chi phí `15.0`).

## 5. Giới hạn

- Giới hạn của kết quả:
  1. Chỉ tune trên 3 frame (tập A), dễ overfit và chưa đại diện cho 12 frame của tập B (chi phí tập B vẫn là 90.8, chủ yếu do 236 box dự đoán thừa).
  2. Model PointPillars được huấn luyện trên KITTI (3 lớp `Car`, `Pedestrian`, `Cyclist`, LiDAR 64 tia góc nhìn phía trước), không có lớp `Truck` và `Bus` nên các xe tải/xe buýt trên dữ liệu VF bị bỏ sót hoặc nhận nhầm thành `Car`.
  3. Công thức chi phí (`0.3·xóa + 1.0·thêm + 0.5·sửa`) chỉ là thước đo ước lượng trong phạm vi 50 m, chưa phản ánh thời gian thao tác thực tế khi căn chỉnh 3D cuboid trên CVAT.
