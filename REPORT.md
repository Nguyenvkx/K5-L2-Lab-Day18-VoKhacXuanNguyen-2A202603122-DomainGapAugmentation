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

Domain gap (điểm AP50): 66,5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 43.6 | 61.4 | 25.9 | 90.7 |
| synth_only | 29.0 | 38.7 | 24.8 | 95.5 |



## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…
