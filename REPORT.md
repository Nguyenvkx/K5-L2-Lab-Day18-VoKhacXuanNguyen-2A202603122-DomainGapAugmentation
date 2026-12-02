# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603122
Link fork GitHub: https://github.com/Nguyenvkx/K5-L2-Lab-Day18-VoKhacXuanNguyen-2A202603122-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Kaggle (GPU)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

- test: 107 car, 26 person · so với gán sẵn: giữ nguyên 129, chỉnh 2, thêm 2, xóa 12
- train: 140 car, 13 person · so với gán sẵn: giữ nguyên 148, chỉnh 2, thêm 3, xóa 27
- Lỗi gán vào người đi xe đạp, gán vào xe của mình và ảnh tối không xác định được class nào. (r018, r021)


## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 69.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 46.0 | 64.8 | 27.2 | 85.8 |
| synth_only | 30.7 | 45.7 | 15.6 | 99.8 |

Trong `results/synth_only_misses.jpg`, model chỉ học từ ảnh mô phỏng bỏ sót rất nhiều vật thể trên ảnh thật: ảnh `r028` sót 14 vật thể (hàng xe đỗ hai bên và người đi bộ sang đường), ảnh `r020` sót 10 xe nhỏ ở xa và sát lề. Nguyên nhân chính là **domain gap** (`99.8 - 30.7 = 69.1` điểm AP50): ảnh thật có độ tương phản nắng–bóng râm gắt, nhiều xe kích thước nhỏ, đỗ san sát hoặc bị che khuất; trong khi ảnh mô phỏng CARLA có bề mặt 3D mịn, ánh sáng phẳng và ít vật thể chồng lấp nên model không tổng quát hóa tốt sang ảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

- **Thử 1 (`thu1`)**:
  - **Giả thuyết & thay đổi**: Giữ nguyên `real: 1` (30 ảnh thật), thêm `synth.count: 200` (lấy ngẫu nhiên từ tập synth gốc, **chưa lọc**, không augmentation) để kiểm tra việc bổ sung ảnh mô phỏng có giúp tăng AP50 trên ảnh thật không.
  - **Kết quả**: `AP50 thật` đạt `47.4` (`car`: `67.5`, `person`: `27.3`, `Recall`: `52.6`, `Precision`: `69.3`), `AP50 synth`: `99.8` — tăng `+1.4` điểm so với `real_only` (`46.0`).
  - **Quan sát ảnh & quyết định**: Xem `results/thu1_batch.jpg` thấy batch train bị áp đảo bởi ảnh mô phỏng (gồm cả cảnh đêm/sương như `train-s-01-0010.jpg`, `train-s-02-0075.jpg` và xe buýt CARLA không gán nhãn ở `train-s-04-0058.jpg`), box khớp đúng vật thể `car`/`person` nhưng tỷ lệ ảnh thật quá thấp. Trong `results/thu1_misses.jpg`, `r028` đã nhận ra xe trắng lớn sát mép phải nhưng vẫn sót nhiều xe đỗ xa và người đi bộ. Quyết định: giảm số ảnh synth từ `200` xuống `100` để cân bằng hơn với 30 ảnh thật.
- **Thử 2 (`thu2`)**:
  - **Giả thuyết & thay đổi**: Giữ `real: 1`, giảm `synth.count` từ `200` xuống `100` (**chưa lọc**, chưa dùng augmentation) với kỳ vọng giảm tỷ lệ ảnh synth giúp model bớt lệch sang miền mô phỏng.
  - **Kết quả**: `AP50 thật` tăng lên `48.8` (`car`: `66.6`, `person`: `30.9`, `Recall`: `54.1`, `Precision`: `73.5`), `AP50 synth`: `99.8` — cao hơn `thu1` `+1.4` điểm (đặc biệt `person` tăng `+3.6`) và cao hơn `real_only` `+2.8` điểm.
  - **Quan sát ảnh & quyết định**: Xem `results/thu2_batch.jpg` đã thấy xuất hiện thêm ảnh thật (`r059.jpg`, `r046.jpg`) với box bám sát các xe ở xa, tuy nhiên vẫn còn lẫn ảnh mô phỏng tối/mưa (`train-s-01-0056.jpg`, `train-s-01-0065.jpg`). Trong `results/thu2_misses.jpg`, `r028` bắt thêm được một số người đi bộ qua đường và `r015` nhận đúng các xe chính diện/bên phải. Quyết định: giữ mốc `100` ảnh synth và lọc bỏ các ảnh đêm, sương mù, lỗi nhãn ở lượt tiếp theo.
- **Thử 3 (`thu3`)**:
  - **Giả thuyết & thay đổi**: Giữ `real: 1`, `synth.count: 100`, thêm `"exclude": "experiments/synth_exclude.txt"` để loại `321/448` ảnh synth ban đêm, sương mù, lỗi nhãn (chỉ chọn `100` ảnh từ `127` ảnh còn lại), chưa dùng augmentation.
  - **Kết quả**: `AP50 thật` đạt `47.3` (`car`: `66.1`, `person`: `28.6`, `Recall`: `53.4`, `Precision`: `72.4`), `AP50 synth`: `100.0` — giảm `-1.5` điểm so với `thu2` (`48.8`) do bớt đa dạng điều kiện ánh sáng.
  - **Quan sát ảnh & quyết định**: Trong `results/thu3_batch.jpg`, các ảnh synth (`train-s-03-0073.jpg`, `train-s-03-0017.jpg`, `train-s-03-0030.jpg`) sáng rõ hơn và box bám sát vật thể; trong `results/thu3_misses.jpg`, `r020` nhận ra hầu hết xe ở ngã tư, nhưng `r028` vẫn sót nhiều xe nhỏ ở xa. Quyết định: giữ bộ `100` ảnh synth đã lọc và thử thêm augmentation đơn giản (`fliplr`) để tăng đa dạng góc nhìn.
- **Thử 4 (`thu4`)**:
  - **Giả thuyết & thay đổi**: Giữ nguyên `thu3` (`real: 1`, `synth.count: 100` với `experiments/synth_exclude.txt`), chỉ thêm augmentation đơn giản `"augment": {"fliplr": 0.5}` (lật ngang ảnh với xác suất 0.5).
  - **Kết quả**: `AP50 thật` tăng mạnh lên **`53.2`** (`car`: `71.5`, `person`: `34.9`, `Recall`: `56.4`, `Precision`: `79.8`), `AP50 synth`: `99.8` — tăng `+5.9` điểm so với `thu3` và `+7.2` điểm so với `real_only`.
  - **Quan sát ảnh & quyết định**: Trong `results/thu4_batch.jpg`, ảnh `r059.jpg` và `train-s-03-0026.jpg` được lật ngang tự nhiên, các box `car` và `person` vẫn khớp chính xác theo vật thể sau lật; trong `results/thu4_misses.jpg`, số khung đỏ trên `r028` và `r015` giảm rõ rệt. Quyết định: thử thêm một lượt augmentation nâng cao ở `thu5` (tắt `fliplr`) để đánh giá riêng tác động của biến đổi offline.
- **Thử 5 (`thu5`)**:
  - **Giả thuyết & thay đổi**: Giữ `real: 1`, `synth.count: 100` (đã lọc qua `experiments/synth_exclude.txt`), tắt `augment` và dùng augmentation nâng cao `"offline": {"copies": 1, "style": "hist", "apply_to": "synth", "paste_person": 2}` (tạo thêm `100` bản sao synth đổi màu theo ảnh thật và dán thêm tối đa 2 người).
  - **Kết quả**: `AP50 thật` giảm xuống `45.2` (`car`: `60.2`, `person`: `30.1`, `Recall`: `51.1`, `Precision`: `69.4`), `AP50 synth`: `99.6` — thấp hơn cả `thu3` và `thu4`.
  - **Quan sát ảnh & quyết định**: Xem `results/thu5_augmented.jpg` và `results/thu5_batch.jpg` (`train-s-03-0039_c1.jpg`, `train-s-03-0010_c1.jpg`, `train-s-04-0009_c1.jpg`), phép `style: "hist"` làm màu bị ám xanh/tương phản gắt giả tạo và người được `paste_person` dán vào đôi khi thiếu tự nhiên (đứng sát gầm xe buýt ở `thu5_augmented.jpg`), khiến `car` tụt xuống `60.2` và `thu5_misses.jpg` sót nhiều xe hơn `thu4`. Quyết định: không dùng cấu hình offline này, chốt **`thu4`** là cấu hình tốt nhất.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 46.0 | 64.8 | 27.2 | 56.4 | 68.2 | 85.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.7 | 45.7 | 15.6 | 29.3 | 86.7 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 53.2 | 71.5 | 34.9 | 56.4 | 79.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 48.8 | 66.6 | 30.9 | 54.1 | 73.5 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 47.4 | 67.5 | 27.3 | 52.6 | 69.3 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 47.3 | 66.1 | 28.6 | 53.4 | 72.4 | 100.0 |
| thu5 | 30+100+100 | 400 | 480 | 10 | 45.2 | 60.2 | 30.1 | 51.1 | 69.4 | 99.6 |

- **Cấu hình đã chọn**: `thu4` (`real: 1` với 30 ảnh thật, `synth.count: 100` đã lọc qua `experiments/synth_exclude.txt`, `augment.fliplr: 0.5`, `iterations: 400`, `imgsz: 480`, `freeze: 10`), đạt `AP50 thật = 53.2` (`car`: `71.5`, `person`: `34.9`, `Recall`: `56.4`, `Precision`: `79.8`, `AP50 synth`: `99.8`).
- **Chênh lệch so với `real_only`**: `AP50 thật` tăng **`+7.2` điểm** (`53.2 - 46.0`), trong đó `car` tăng `+6.7` (`64.8` lên `71.5`) và `person` tăng `+7.7` (`27.2` lên `34.9`), đồng thời `Precision` tăng từ `68.2` lên `79.8`.
- **Giới hạn của việc đánh giá**: Việc so sánh và chọn cấu hình đều thực hiện trên cùng một tập `test_real` chỉ gồm 24 ảnh (107 `car`, 26 `person`), nên dễ xảy ra hiện tượng khớp ngẫu nhiên (overfit/selection bias) vào 24 ảnh này; ngoài ra kết quả còn phụ thuộc vào `seed` lấy mẫu ảnh synth nên mức cải thiện thực tế trên tập chấm riêng có thể dao động.
