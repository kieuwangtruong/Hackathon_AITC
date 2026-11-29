# Rà soát nhãn ngày 28/11/2026 (Asia/Bangkok)

Kiểm tra snapshot `b924659` trên `origin/main`, gồm cả hai bộ đã được merge. **150 ảnh / 150 tệp nhãn / 1.774 instance vượt kiểm tra định dạng YOLO-seg dùng cho YOLO26n-seg. Chưa đủ căn cứ xác nhận toàn bộ nhãn đạt guideline hoặc sẵn sàng nộp.** Lượt này không sửa polygon hay tự nâng trạng thái QA.

## Cập nhật lượt 10:52 ngày 29/11

`main` vẫn ở `b924659`; không có thay đổi nhãn được merge. Nhánh huấn luyện đã lên `da66df3`, nhưng từ snapshot `6c312db` chỉ thay đổi `colab/rounds.json` và `docs/datasets_log.md`, không sửa nhãn, split hay mã chuyển đổi. Vì vậy các phát hiện về 125 ảnh nháp, 55 cặp mask chồng, các ngưỡng sau resize và validation thiếu lớp vẫn chưa được giải quyết trong mã được kiểm tra.

Nhật ký nhánh ghi điểm public mới: v3 **47,00**, v4 **52,75**, v5 **52,23**, v6 **51,70**, v7 **53,04**, v8 **51,74**, v9 **53,33** (cao nhất được ghi). Cấu hình v10/v11 đã được thêm nhưng chưa có điểm tương ứng trong nhật ký. Đây là số liệu từ repo, chưa xác minh bằng kết quả nộp hoặc tự chấm checkpoint. Project local vẫn không có `best.pt`, `model.onnx` hay `run_report.json` để tái hiện.

Cần đối chiếu cấu hình thực chạy: nhật ký mô tả **v6/v8 không dùng nhãn Sign giả**, nhưng cấu hình hai vòng này trong `rounds.json` vẫn truyền `--sign-model {PREV_BEST}`; `build_round.py` gọi bước thêm nhãn khi tham số này có giá trị. Vì vậy chưa thể dùng mô tả đó để kết luận tác động của việc bỏ pseudo-label. Giữ lại manifest, zip dữ liệu, hash nhãn và checkpoint thực tế trước khi so sánh các vòng; chưa tự sửa cấu hình hoặc lịch sử điểm vì chưa biết tham số nào đã được dùng lúc chạy.

Commit bổ sung `6fd9351` của lượt trước đã được push thành công ở lượt này sau lần gián đoạn. Báo cáo vẫn phân biệt đúng định dạng YOLO-seg với đạt QA nội dung; chưa nâng trạng thái duyệt hoặc chứng nhận nhãn COCO đầu ra.

## Cập nhật lượt 07:43 ngày 28/11

`main` và các tệp nhãn không thay đổi. PR #14 vẫn mở. Đã chạy lại verifier Ultralytics 8.4.214 và kiểm tra notebook trên 150 ảnh gốc: đủ 1.774 segment, không lỗi. Các vấn đề QA bên dưới vẫn còn; không có bằng chứng mới để nâng trạng thái duyệt.

Nhánh huấn luyện `claude/project-thread-0ms80x` có cập nhật tới commit `6c312db8f70f0fe04e67880f2fac714e5e6cf5e6` (chưa merge vào main). Đã kiểm tra mã build và split của nhánh này, **chưa kiểm tra được dữ liệu COCO thực xuất hoặc checkpoint** vì chúng không có trong project local.

- `docs/datasets_log.md` của nhánh ghi **điểm public vòng 1 = 39,44**. Đây là số liệu được ghi trong repo, chưa đối chiếu với bảng điểm hoặc artifact của lần nộp. Chưa tìm thấy `best.pt`, `model.onnx`, `run_report.json` để tự chấm lại; không gán điểm này cho v4/v5/v6.
- `configs/val_v1.txt` gồm **33 ảnh hợp lệ**, không tên trùng, để lại **117 ảnh train**. Không nhóm nào trong metadata hiện có xuất hiện ở cả train và val. Tuy nhiên, val có **0 Bicycle, 0 Cyclist**, trong khi train có lần lượt 4 và 1. Không dùng điểm val VN này để kết luận chất lượng hai lớp đó. Cần mẫu độc lập để đánh giá; không chuyển bản sao của ảnh train sang val.
- `tools/build_round.py` đổi ảnh VN thành **640×360**, giữ tọa độ chuẩn hóa. Tọa độ vẫn đúng theo phép co ảnh nhưng diện tích và ngưỡng đối tượng thay đổi: tính bằng công thức `area_at_imgsz` của notebook, **23 polygon xuống dưới 64 px** (13 train, 10 val); **67 polygon có cạnh ngắn <7,99 px** sau resize. Các con số này là kiểm tra trên phép biến đổi được khai báo trong mã, chưa phải chứng nhận zip đầu ra. Xem từng ảnh/dòng trong [round_audit_0743.json](label-audit-2026-11-28/round_audit_0743.json). Chạy QA lại trên ảnh sau resize và chấm các checkpoint so sánh trên cùng phiên bản dữ liệu; không so trực tiếp điểm val từ hai kích thước như thể ground truth không đổi.
- **Nhãn Sign tự động có thể đi vào COCO val:** `build_round.py` gọi `add_signs.py` trên toàn bộ COCO trước khi chọn val. Nhãn từ model trước chưa được duyệt độc lập không nên được coi là ground truth tin cậy để chọn `best.pt` hoặc báo cáo AP Sign. Cần giữ validation được duyệt riêng; nếu cần bổ sung biển báo còn thiếu, phải duyệt trước khi đóng băng val. Không chỉ bỏ bước thêm nhãn mà để biển báo nhìn thấy trở thành nhãn âm.
- **Chuyển đổi COCO chưa đủ để kết luận đúng guideline:** `convert.py` chọn người ngồi trên xe bằng giao bbox, ưu tiên mask nhỏ hơn khi chồng nhau, và có fallback bỏ các mảnh nhỏ/chỉ giữ contour lớn nhất hoặc dùng convex hull. Các thao tác này có thể ghép nhầm người dắt xe, làm mất phần nhìn thấy hoặc phủ vùng bị che. Cần overlay QA đầu ra, nhất là Motorcyclist/Cyclist và các instance có fallback. Kiểm tra polygon hợp lệ chỉ xác nhận hình học, không xác nhận đúng instance/biên.

Chưa sửa nhãn gốc hoặc cấu hình chạy của nhánh huấn luyện. Đã push bổ sung kết quả kiểm tra vào PR #14 để review trước khi dùng dữ liệu cho bản nộp cuối.

## Tiến độ và phân bố lớp

| Bộ | Ảnh | Instance | Trạng thái ghi trong dữ liệu |
| --- | ---: | ---: | --- |
| pov_hard_ez | 100 | 930 | 25 ảnh REVIEWED_PENDING_FINAL_QA, 75 ảnh PENDING |
| pov_med | 50 | 844 | 50 ảnh PENDING_CVAT_QA; nguồn ghi 82 instance chưa chắc chắn |
| Tổng | 150 | 1.774 | 125 ảnh nháp; 25 ảnh đã qua một lượt nhưng còn QA cuối |

| Lớp | Số instance |
| --- | ---: |
| Car | 261 |
| Bus | 33 |
| Truck | 36 |
| Other vehicle | 36 |
| Motorcycle | 37 |
| Motorcyclist | 746 |
| Bicycle | 4 |
| Cyclist | 1 |
| Pedestrian | 61 |
| Sign | 474 |
| Traffic light | 85 |

Đủ 11 id lớp trong tổng dữ liệu; rất thiếu mẫu Bicycle/Cyclist. Bản sửa 0409 từ Bicycle sang Cyclist đã có trên main và được giữ nguyên. Metadata của cả 150 ảnh đều ghi `day`; chưa có mẫu được đánh dấu đêm. Metadata không đủ để kết luận bao nhiêu ảnh mưa. Không suy ra số đối tượng bị sót chỉ từ số lượng lớp.

## Kiểm tra định dạng và toàn vẹn

- Không thiếu/thừa tệp nhãn so với ảnh; không tệp nhãn rỗng, không dòng nhãn trùng hoàn toàn.
- Id 0–10, tọa độ hữu hạn trong [0,1], ít nhất 3 điểm; không đa giác tự cắt theo `tools/check_labels.py`.
- Ultralytics **8.4.214**, đúng phiên bản requirements: `verify_image_label` nhận đủ 150 ảnh và 1.774 segment, không lỗi hoặc mất instance.
- Chạy các hàm kiểm tra đa giác/diện tích trích trực tiếp từ `colab/shared.ipynb`: 0 polygon lỗi, 0 instance diện tích <64 px ở thang 640. Đây là kiểm tra dữ liệu, chưa phải chấm model.
- Metadata đủ đúng một dòng mỗi ảnh: 41 nhóm hard/ez và 25 nhóm med. Không ảnh trùng byte SHA-256. Không cặp dHash khoảng cách ≤4 giữa hai bộ; điều này không chứng minh mọi cảnh/video đã được gom nhóm chính xác.
- 194 cảnh báo đỉnh lặp/cầu nối ở hard/ez, 15 ở med. Cầu nối không bị coi là tự cắt nhưng vẫn phải xem topology. Sửa số thống kê hard/ez cũ 193 thành 194.

Kết quả máy đọc: [summary.json](label-audit-2026-11-28/summary.json).

## Nhãn cần sửa hoặc xác minh

[review_queue.csv](label-audit-2026-11-28/review_queue.csv) ghi đầy đủ tên ảnh và số dòng nhãn (1-based, tại snapshot trên).

1. **55 cặp mask chồng đáng kể trên 29 ảnh med.** Tiêu chí phát hiện: giao ít nhất 64 pixel raster và chiếm ≥10% mask nhỏ hơn, raster hóa bằng OpenCV ở 640×640. Đây là danh sách ứng viên, không phải 55 instance thừa. Đã xem crop 12 cặp có tỷ lệ cao nhất và xác nhận mask vật phía sau phủ lên vùng bị vật trước che: ví dụ 0259 dòng 1/2 (bus/xe máy), 2621 dòng 4/5 (ô tô/xe máy), 2724 dòng 2/3 (hai xe máy). Cần cắt theo phần nhìn thấy và duyệt lại viền cả hai mask. Không tự trừ mask theo diện tích vì chưa xác định thứ tự che khuất cho mọi cặp. Hard/ez không có cặp vượt ngưỡng phát hiện này; không có nghĩa hoàn toàn không chồng pixel biên.
2. **27 polygon có bbox cạnh ngắn tính liên tục dưới 8 px:** 21 hard/ez và 6 med. Trong đó **18 dưới 7,99 px**, **9 sát 8 px do lượng tử/làm tròn**. Đã xem crop của cả 27. Cần đo phần đối tượng thực sự nhìn thấy: mask bị vẽ thiếu cũng có thể tạo bbox quá nhỏ. Ví dụ 0356 dòng 7 cần xem lại phần hộp đèn thay vì chỉ vùng sáng. Không xóa hàng loạt theo bbox nhãn; chỉ bỏ vật thực sự dưới 1,25% cạnh dài ảnh theo guideline. Ngưỡng cạnh ngắn và ngưỡng diện tích 64 px là hai điều kiện khác nhau.
3. **Chưa kiểm đủ đối tượng bị sót trên toàn bộ ảnh.** Lượt này chỉ kiểm tra tự động toàn bộ và xem crop rủi ro (27 trường hợp kích thước, 12 cặp chồng). Giữ nguyên trạng thái 125 ảnh nháp; chưa xác nhận 25 ảnh còn lại đạt QA cuối. Tiếp tục xem overlay toàn ảnh, ưu tiên med, người trên xe/người dắt xe, tấm biển/hộp đèn và lớp hiếm.

## Validation và điểm theo README

Đã chạy chia theo metadata với seed 48 bằng `tools/split_dataset.py`, riêng từng bộ để kiểm tra hướng dẫn hiện có:

| Bộ | Train | Val | Cyclist trong val |
| --- | ---: | ---: | ---: |
| hard/ez | 80 | 20 | 0 |
| med | 40 | 10 | 0 |

Bộ med còn có 0 Bicycle trong train. Chi tiết: [hard/ez](label-audit-2026-11-28/split_hard_ez.json), [med](label-audit-2026-11-28/split_med.json). Đây là hai phép kiểm tra độc lập, chưa phải một split gộp được phê duyệt; khi gộp phải thống nhất nhóm cảnh/video giữa hai bộ rồi chia một lần. Không lấy cùng một ảnh Cyclist cho cả train và val để lấp thiếu lớp.

**Chưa chấm mAP:** không tìm thấy `best.pt`, `model.onnx` hoặc `run_report.json` trong project local. Model tạo nhãn YOLOE/SAM không thay thế checkpoint YOLO26n-seg đã train. Không gán điểm 0 hoặc lấy tỷ lệ nhãn hợp lệ làm điểm thi. Sau khi có checkpoint và val cố định, chạy Bước 4–6 notebook chung theo `guide.md`; điểm = 100 × mask mAP@[.50:.95]. Điểm private chỉ có từ BTC.

## Cách tái kiểm tra phần định dạng

```bash
python tools/check_labels.py --images datasets/pov_hard_ez/images --labels datasets/pov_hard_ez/labels
python tools/check_labels.py --images datasets/pov_med/images --labels datasets/pov_med/labels
python -m unittest discover -s tools -p test_check_labels.py
```

Cả hai lệnh kiểm nhãn thành công; 6 test checker thành công. Đối chiếu quy tắc với README, `docs/labeling-guideline-v1.md`, `guide.md` và notebook đang có trong repository. URL guideline BTC không truy cập được bằng công cụ web ở lượt này, nên chưa xác minh có thay đổi mới ngoài repository.
