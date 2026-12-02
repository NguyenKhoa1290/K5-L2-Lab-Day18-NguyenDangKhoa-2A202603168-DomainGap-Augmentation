# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603168
Link fork GitHub: https://github.com/NguyenKhoa1290/K5-L2L3-Lab-Day18-NguyenDangKhoa-2A202603168-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, GPU NVIDIA GeForce RTX 2080 Super

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Tập test_real (106 car, 19 person): giữ nguyên 123, chỉnh 2, thêm 0, xóa 18. Tập real_train (134 car, 12 person): giữ nguyên 141, chỉnh 3, thêm 2, xóa 33. Nhãn gán sẵn hay nhận nhầm ca-pô xe ở mép dưới thành car (r045.jpg, r058.jpg), gán người đạp xe thành person (r011.jpg) và sót hoặc cắt hụt người bị làm mờ mặt. Chỗ khó quyết định là nhóm người đi sát nhau và bị che mờ phần đầu trên vỉa hè ở r058.jpg khi cần xác định ranh giới từng box.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 66.8

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 44.6 | 63.9 | 25.3 | 89.2 |
| synth_only | 30.6 | 35.2 | 26.0 | 97.4 |

Ở synth_only, mô hình bỏ sót xe tải thùng trắng cùng người đi bộ dưới bóng cây trong r011.jpg và sót 14/15 vật thể trong r028.jpg (kể cả xe trắng lớn bị khuất góc phải). Khác với ảnh CARLA có đồ họa 3D sạch, sáng đều và ít kiểu xe, ảnh thật bị ngược sáng, đổ bóng cây, phản chiếu kính lái và có chủng loại xe đa dạng hơn.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

- thu1: Giả thuyết thêm dữ liệu mô phỏng sẽ bù việc thiếu mẫu (nhất là person). Thay đổi: trộn 30 ảnh thật với 200 ảnh synth ngẫu nhiên. Kết quả: AP50 thật tăng từ 44.6 lên 50.8 (person lên 35.7), nên giữ hướng trộn dữ liệu nhưng thử giảm lượng synth để kiểm tra lấn át miền.
- thu2: Giả thuyết giảm synth giúp mô hình bám sát ảnh thật hơn. Thay đổi: giảm synth xuống 100 ảnh. Kết quả: AP50 thật giảm còn 49.2, nên quay lại mức 200 ảnh synth nhưng chuyển sang lọc điều kiện môi trường.
- thu3: Giả thuyết bỏ ảnh tối và mù giúp thu hẹp domain gap với đường thật ban ngày. Thay đổi: lọc lấy 200 ảnh synth có night=0 và fog=0. Kết quả: AP50 thật tăng lên 51.8 (precision 77.5), nên giữ bộ lọc này và thêm biến đổi ảnh đơn giản.
- thu4: Giả thuyết biến đổi màu và hình học giúp mô hình bền vững hơn với nắng gắt và góc chụp. Thay đổi: bật fliplr 0.5, hsv_h 0.015, hsv_s 0.5, hsv_v 0.4, translate 0.1, scale 0.5. Kết quả: AP50 thật vọt lên 55.8 (person đạt 46.6). Soát results/thu4_batch.jpg thấy còn lọt ảnh mưa xám (train-s-04-0042.jpg) và thiếu vật nhỏ, nên bước sau thêm augmentation nâng cao.
- thu5: Giả thuyết ghép ảnh và dán thêm vật nhỏ giúp bắt vật ở xa và tăng mẫu person trên nền thật. Thay đổi: bật mosaic 0.8 và offline (copies=1 trên ảnh thật, paste_person=3, paste_car=2, chỉnh sáng và tương phản 0.2). Kết quả: AP50 thật lên 57.2. Soát results/thu5_augmented.jpg thấy người và xe cỡ nhỏ được dán đúng phối cảnh mặt đường, rõ nét.
- thu6: Giả thuyết lọc sạch ảnh mưa, cân bằng tỉ lệ ảnh thật và nâng độ phân giải sẽ tối ưu phát hiện vật nhỏ. Thay đổi: lọc 112 ảnh synth nắng ráo (night=0, fog=0, rain=0), tăng real=4 (120 lượt ảnh thật), offline copies=2 (60 ảnh dán vật thể), imgsz=640, freeze=6, iterations=800. Kết quả: AP50 thật đạt đỉnh 63.0 (car 71.3, person 54.7). Kiểm tra results/thu6_batch.jpg (như ô r079.jpg, r051_c2.jpg, r077_c1.jpg) thấy vật thể sau mosaic và thu phóng vẫn nhận diện rõ, các khung nhãn bám sát vật thể, chỉ có vài xe sát mép ghép mosaic ở ô giữa trên bị cắt hẹp nhưng vẫn đúng vị trí.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 44.6 | 63.9 | 25.3 | 53.6 | 74.4 | 89.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.6 | 35.2 | 26.0 | 28.8 | 64.3 | 97.4 |
| thu6 | 120+112+60 | 800 | 640 | 6 | 63.0 | 71.3 | 54.7 | 64.8 | 75.0 | 100.0 |
| thu5 | 30+200+30 | 400 | 480 | 10 | 57.2 | 66.7 | 47.7 | 56.8 | 69.6 | 99.8 |
| thu4 | 30+200+0 | 400 | 480 | 10 | 55.8 | 65.0 | 46.6 | 56.0 | 70.7 | 99.8 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 51.8 | 66.3 | 37.2 | 55.2 | 77.5 | 99.7 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.8 | 65.8 | 35.7 | 54.4 | 74.7 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 49.2 | 64.2 | 34.3 | 54.4 | 77.3 | 100.0 |

Cấu hình được chọn là thu6 với AP50 thật đạt 63.0, tăng +18.4 điểm AP50 so với baseline real_only (44.6), trong đó lớp car tăng +7.4 điểm (lên 71.3) và lớp person tăng +29.4 điểm (lên 54.7). Giới hạn chính của việc dùng chung tập test_real chỉ gồm 24 ảnh (đặc biệt chỉ có 19 mẫu person) để so sánh và ra quyết định qua nhiều lượt liên tiếp là nguy cơ quá khớp lựa chọn vào chính tập đánh giá nhỏ này: chỉ cần thêm hoặc bớt đúng vài vật thể là AP50 đã dao động đáng kể, nên mức cải thiện đo được trên 24 ảnh này có thể lạc quan hơn hiệu năng thực tế trên tập kiểm tra độc lập.
