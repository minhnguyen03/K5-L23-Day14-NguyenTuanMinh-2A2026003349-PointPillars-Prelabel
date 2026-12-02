# Báo cáo Day 14 — Nguyễn Tuấn Minh — 2A202603349

- Mã học viên dùng với `--student`: `349`
- `seed_tag`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: car
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Vì box đang thừa rất nhiêu

Mục dự đoán này đã có trong commit `c0a9ee5` (`5b: dự đoán`), trước các file kết quả sweep hiện có.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 0 | 0 | 0 | 0 |
| `best_config.json` (`score_thr=0.1`, `min_points=0`) | 0 | 0 | 0 | 0 |

- Tham số đã đổi trong `best_config.json`: Không có so với cấu hình gốc; file giữ `score_thr=0.1` và `min_points=0`.
- Kết quả sweep: chi phí thấp nhất là `0` (xóa 0, thêm 0, sửa 0). Dòng cấu hình đầu tiên trong `sweep.csv` là `score_thr=0.1`, `min_points=0`; cấu hình này có chi phí 0 trên cả `s01f28`, `s02f27` và `s05f02`.
- Leave-one-out suy ra từ các chi phí từng frame trong `sweep.csv`: giữ lại `s01f28` làm frame kiểm tra → cấu hình chọn trên hai frame còn lại `0.1/0`, chi phí trên frame kiểm tra 0; tương tự với `s02f27` và `s05f02`, chi phí kiểm tra đều 0. Kết quả bằng 0 ở cả ba lượt, nhưng chỉ đánh giá trên ba frame.
- Cấu hình ổn định trong các lượt leave-one-out này, nhưng không cải thiện so với cấu hình gốc. Kết quả hòa 0 cũng không chứng minh mô hình hoàn toàn đúng ngoài các phép đo và ba frame này.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên frame s01f28](../../d14_349/compare/s01f28.jpg)

Các ảnh trong `d14_349/compare/` cho thấy cấu hình gốc và cấu hình đã tune trùng nhau. `pp_compare.py` ghi chi phí mỗi cấu hình là 0 trên cả ba frame; tổng là 0 → 0. Script báo giảm 0%, do chi phí gốc bằng 0 nên không có mức giảm tuyệt đối để đo. Dự đoán ban đầu về nhiều box thừa không khớp với số liệu (xóa 0, thêm 0, sửa 0).

## 4. Tập B

Đối chiếu `pred_B.json` với `ref_B.json` (đủ 12 frame theo `frames_B.txt`) bằng cùng quy tắc `correction_cost`: chỉ tính box trong 50 m, ghép theo BEV IoU ≥ 0.3, chi phí `0.3 × xóa + thêm + 0.5 × sửa`.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 3 | 2 | 0 | 2.9 |

- Loại thao tác tốn công nhất là thêm box: có 2 box bị sót (1 Cyclist, 1 Truck), chi phí 2. Hai box này tốn công hơn 3 box Car thừa cần xóa (chi phí 0.9).

## 5. Giới hạn

- Sweep và leave-one-out chỉ dựa trên 3 frame tập A, nên kết quả có thể không đại diện cho các frame khác.
- Mô hình được huấn luyện trên KITTI, không có lớp Truck/Bus và có thể bỏ sót Pedestrian/Cyclist trên dữ liệu VF.
- Chi phí trong báo cáo là công thức ước lượng từ số box xóa, thêm và sửa; không phải thời gian thao tác thực tế.
