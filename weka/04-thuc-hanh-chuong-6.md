# Bài thực hành Chương 6 trên WEKA: Đánh giá mô hình và chống quá khớp

Tài liệu này hướng dẫn thực hành đánh giá mô hình và kiểm soát quá khớp trên WEKA Explorer, tương ứng với các Phần 6.4.A đến 6.4.E trong giáo trình. Người học có thể làm trọn vẹn bài này trên giao diện đồ họa mà không cần chạy mã Python trước.

Bài thực hành sử dụng tệp `breast-cancer.arff` trong thư mục `data/` của WEKA (hoặc tại `datasets/weka/breast-cancer.arff`, xem Bảng 2 trong [01-su-dung-weka.md](01-su-dung-weka.md)). Đây là bộ dữ liệu *Ljubljana*, gồm `286` bệnh nhân với `9` thuộc tính dự đoán dạng danh mục. Cột nhãn `class` gồm hai lớp là `no-recurrence-events` (`201` mẫu) và `recurrence-events` (`85` mẫu, chiếm `29.7%`).

Mục tiêu của bài là đọc đầy đủ các chỉ số trên dữ liệu mất cân bằng và phát hiện quá khớp qua chênh lệch giữa tập huấn luyện với kiểm chứng chéo. Sau đó, người học thực hành cắt tỉa cây, chính quy hóa L2 cho hồi quy logistic và dò siêu tham số tự động.

Lưu ý khi đối chiếu với giáo trình: không so trực tiếp các con số dưới đây với kết quả Python ở Chương 6. Cây `J48` của WEKA cài C4.5 có cắt tỉa sẵn nên mặc định chỉ chênh `0.35` điểm phần trăm. Ngược lại, `DecisionTreeClassifier` của `scikit-learn` cài CART không cắt tỉa sẵn nên chênh tới `33.07` điểm phần trăm. Ngoài ra, hai công cụ chia 10 phần theo hai quy tắc khác nhau, và từ Phần 6.4.D trở đi giáo trình chuyển sang bộ dữ liệu *Wisconsin Diagnostic* thay vì *Ljubljana*.

## 1. Đánh giá đầy đủ một mô hình (đối chiếu Phần 6.4.A)

- Bước 1. Trong thẻ `Preprocess`, mở tệp `breast-cancer.arff` và chọn `class` làm cột nhãn.
- Bước 2. Chuyển sang thẻ `Classify`, ở khung `Test options` chọn kiểm chứng chéo (`Cross-validation`) với `Folds = 10`. Mở `More options...` và kiểm tra `seed = 1`.
- Bước 3. Nhấn `Choose`, chọn `trees > J48` ở cấu hình mặc định rồi nhấn `Start`.
- Bước 4. Ghi lại `Precision`, `Recall`, `F1`, `ROC Area` của từng lớp và đối chiếu với số đếm trong `Confusion Matrix`.
- Bước 5. Nhấp chuột phải vào dòng kết quả trong `Result list`, chọn `Visualize threshold curve > recurrence-events` để xem đường cong ROC và lưu kết quả bằng `Save result buffer`.

```text
Correctly Classified Instances        216              75.5245 %
Incorrectly Classified Instances       70              24.4755 %
Kappa statistic                        0.2826
Mean absolute error                    0.3676
Root mean squared error                0.4324
Total Number of Instances             286

=== Detailed Accuracy By Class ===
Class                TP     FP     Prec   Recall F1     MCC    ROC    PRC
no-recurrence-events 0.960  0.729  0.757  0.960  0.846  0.339  0.584  0.736
recurrence-events    0.271  0.040  0.742  0.271  0.397  0.339  0.584  0.436
Weighted Avg.        0.755  0.524  0.752  0.755  0.713  0.339  0.584  0.647

=== Confusion Matrix ===
    a   b   <-- classified as
 193   8 |  a = no-recurrence-events
  62  23 |  b = recurrence-events
```

Mô hình đạt `Accuracy = 216 / 286 ≈ 75.52%`. Tuy nhiên, ở lớp tái phát (`recurrence-events`), `Recall` chỉ đạt `23 / 85 ≈ 0.271`, tức bỏ sót `62` trên `85` ca bệnh. Chỉ số `F1` của lớp này chỉ đạt `0.397` dù `Precision` là `23 / 31 ≈ 0.742`. Hai chỉ số `Kappa = 0.2826` và `ROC Area = 0.584` cũng đều thấp. Kết quả này minh họa rõ cảnh báo ở Mục 6.1 của giáo trình: mức `Accuracy` hơn `75%` nghe khá ổn nhưng mô hình lại bỏ lọt phần lớn ca bệnh ở lớp thiểu số.

## 2. Phát hiện quá khớp (đối chiếu Phần 6.4.B)

Phần này so sánh điểm trên tập huấn luyện với điểm kiểm chứng chéo để nhận diện quá khớp:

- Bước 1. Trong khung `Test options`, chọn `Use training set`, chạy `J48` mặc định và ghi lại `Accuracy`.
- Bước 2. Đổi `Test options` về `Cross-validation` (`Folds = 10`) để đối chiếu với mức `75.5245%` vừa chạy ở Phần 1.
- Bước 3. Nhấp vào dòng cấu hình `J48`, bật `unpruned = True` để tắt cắt tỉa (giữ nguyên các tham số khác), rồi chạy lại hai chế độ `Use training set` và `Cross-validation` (`Folds = 10`).

Kết quả của `J48` mặc định (`confidenceFactor = 0.25`):

```text
Evaluation on training set:   Accuracy  75.8741 %  (217/286)
10-fold cross-validation:     Accuracy  75.5245 %  (216/286)
```

Kết quả của `J48` không cắt tỉa (`unpruned = True`):

```text
J48 -U -M 2      Number of Leaves: 152      Size of the tree: 179

Evaluation on training set:   Accuracy  88.1119 %  (252/286)
10-fold cross-validation:     Accuracy  69.5804 %  (199/286)
```

*Bảng 1. Hai cấu hình J48 trên bộ Ljubljana: Accuracy tập huấn luyện và kiểm chứng chéo 10 phần*

| Cấu hình `J48` | Accuracy tập huấn luyện | Accuracy kiểm chứng chéo 10 phần | Chênh lệch |
|---|---|---|---|
| Mặc định (`confidenceFactor = 0.25`) | 75.8741% | 75.5245% | 0.35 điểm % |
| Không cắt tỉa (`unpruned = True`, 152 lá) | 88.1119% | 69.5804% | 18.53 điểm % |

Ở cấu hình mặc định, hai con số chỉ chênh `0.35` điểm phần trăm nhờ cây đã cắt tỉa sẵn. Khi tắt cắt tỉa, cây sinh tới `152` lá trên `286` mẫu, tức trung bình chưa tới hai mẫu một lá. Lúc này `Accuracy` trên tập huấn luyện tăng lên `88.11%` nhưng `Accuracy` kiểm chứng chéo giảm còn `69.58%`, chênh nhau `18.53` điểm phần trăm. Đây là dấu hiệu quá khớp điển hình như Mục 6.2.1 của giáo trình mô tả. Vì vậy, không dùng `Accuracy` trên tập huấn luyện làm căn cứ chọn mô hình.

## 3. Xử lý quá khớp bằng cắt tỉa cây (đối chiếu Phần 6.4.C)

- Bước 1. Mở hộp thoại tham số của `trees > J48` và trả `unpruned = False`. Đặt `confidenceFactor = 0.1` để cắt tỉa mạnh hơn mức `0.25` và đặt `minNumObj = 10` (mỗi lá ít nhất 10 mẫu).
- Bước 2. Chạy lại với chế độ `Cross-validation` 10 phần.

```text
Correctly Classified Instances        216              75.5245 %
Incorrectly Classified Instances       70              24.4755 %
Kappa statistic                        0.2766
Mean absolute error                    0.3709
Root mean squared error                0.4313
Total Number of Instances             286

=== Detailed Accuracy By Class ===
Class                TP     FP     Prec   Recall F1     MCC    ROC    PRC
no-recurrence-events 0.965  0.741  0.755  0.965  0.847  0.339  0.610  0.753
recurrence-events    0.259  0.035  0.759  0.259  0.386  0.339  0.610  0.443
Weighted Avg.        0.755  0.531  0.756  0.755  0.710  0.339  0.610  0.661

=== Confusion Matrix ===
    a   b   <-- classified as
 194   7 |  a = no-recurrence-events
  63  22 |  b = recurrence-events
```

So với cây không cắt tỉa, `Accuracy` kiểm chứng chéo tăng từ `69.58%` lên `75.52%` (`+5.94` điểm phần trăm). Tuy nhiên, so với cấu hình mặc định ở Phần 1 thì cắt tỉa mạnh hơn không cải thiện kết quả. Mức `Accuracy` vẫn là `75.52%`, trong khi `Recall` của lớp tái phát giảm từ `0.271` xuống `0.259` (sót thêm 1 ca bệnh) và `Kappa` giảm từ `0.2826` xuống `0.2766`. Chỉ số `ROC Area` nhích từ `0.584` lên `0.610`, cho thấy thứ tự xếp hạng xác suất khá hơn đôi chút.

Như vậy, tăng mức cắt tỉa không phải lúc nào cũng giúp mô hình tốt hơn. Nếu cắt tỉa quá mạnh, cây trở nên quá đơn giản mà khả năng khái quát hóa không tăng thêm. Mức cắt tỉa hợp lý nên được chọn qua bước dò tham số ở Phần 5. Nếu muốn biết khoảng chênh huấn luyện – kiểm chứng chéo của riêng cấu hình cắt tỉa mạnh, cần chạy lại `Use training set` trên chính cấu hình này chứ không lấy mức `0.35` điểm của cấu hình mặc định.

## 4. Chính quy hóa cho hồi quy logistic (đối chiếu Phần 6.4.D)

WEKA tích hợp sẵn hồi quy logistic kèm chính quy hóa L2:

- Bước 1. Nhấn `Choose` và chọn `functions > Logistic`.
- Bước 2. Mở cấu hình tham số, thử lần lượt `ridge` ở các mức `0.001`, `0.01`, `0.1`, `1` và `10` (mặc định là `1.0E-8`).
- Bước 3. Chạy kiểm chứng chéo 10 phần cho từng giá trị `ridge` và ghi lại `Accuracy`.

Khi đối chiếu với Mục 6.2.2 của giáo trình, cần lưu ý hai tham số ngược chiều nhau. Tham số `ridge` của WEKA cùng chiều với hệ số phạt $\lambda$, tức tăng `ridge` là phạt mạnh hơn. Ngược lại, tham số `C` của `LogisticRegression` trong `scikit-learn` là nghịch đảo của hệ số phạt, tức tăng `C` là phạt nhẹ hơn. Lớp `Logistic` của WEKA chỉ có phạt L2. Muốn thử phạt L1 hoặc ElasticNet, người học làm trên Python theo Phần 6.4.D của giáo trình.

## 5. Tối ưu siêu tham số với CVParameterSelection (đối chiếu Phần 6.4.E)

WEKA cung cấp bộ điều phối `CVParameterSelection` để tìm siêu tham số bằng kiểm chứng chéo, tương ứng với `GridSearchCV` của `scikit-learn` (Bảng B.3 của giáo trình):

- Bước 1. Nhấn `Choose` và chọn `meta > CVParameterSelection`.
- Bước 2. Mở cấu hình, chọn `classifier` là `J48`, đặt `numFolds = 10` và nhập `CVParameters` là `'C 0.1 0.4 4'` (thử `confidenceFactor` từ `0.1` đến `0.4` qua 4 mốc).
- Bước 3. Nhấn `OK` rồi nhấn `Start`, sau đó đọc giá trị tham số tối ưu ở đầu báo cáo `Classifier output`.

Lưu ý rằng điểm tốt nhất tìm được trong lúc dò tham số đã được dùng để chọn mô hình, nên chưa phải ước lượng độc lập. Sau khi chốt cấu hình, cần đánh giá lại mô hình một lần trên tập kiểm tra chưa từng dùng tới.

Sản phẩm nộp gồm ba tệp *Classifier output* của `J48` (mặc định, không cắt tỉa, cắt tỉa mạnh) và bảng bốn giá trị `Accuracy` theo mẫu Bảng 1. Đính kèm một trang nhận xét giải thích vì sao `Accuracy` trên tập huấn luyện không dùng để chọn mô hình.
