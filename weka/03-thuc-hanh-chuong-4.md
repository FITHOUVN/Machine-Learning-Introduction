# Bài thực hành Chương 4 trên WEKA: Phân lớp tập dữ liệu Iris

Tài liệu này hướng dẫn thực hành phân lớp trên giao diện WEKA Explorer, tương ứng với bài thực hành Python ở Mục 4.4 của giáo trình. Các bước dưới đây được trình bày độc lập để người học thực hiện trọn vẹn sáu thuật toán ngay trên WEKA.

Bài thực hành dùng tệp `iris.arff` trong thư mục `data/` của WEKA (hoặc tại `datasets/weka/iris.arff`, xem Bảng 2 trong [01-su-dung-weka.md](01-su-dung-weka.md)). Tập dữ liệu có `150` mẫu hoa thuộc ba loài cân bằng (`50` mẫu mỗi loài), gồm `4` đặc trưng số và cột nhãn `class`. Tệp `.arff` này theo bản UCI cũ nên có hai giá trị khác nhẹ ở mẫu 35 và mẫu 38 so với hàm `load_iris()` của `scikit-learn` (đã sửa theo bài báo gốc của Fisher). Tuy nhiên, kết quả kiểm chứng cho thấy hai mẫu này không làm đổi chỉ số của các mô hình trong bài.

Mục tiêu của bài là chạy sáu thuật toán phân lớp trên cùng tập dữ liệu và cùng thiết lập đánh giá, đọc báo cáo `Classifier output` của từng mô hình rồi so sánh kết quả.

## Nạp dữ liệu và cố định cách đánh giá

- Bước 1. Mở *WEKA GUI Chooser* và chọn `Explorer`.
- Bước 2. Trong thẻ `Preprocess`, nhấn `Open file...` và mở tệp `iris.arff` (xem Hình 1 trong [01-su-dung-weka.md](01-su-dung-weka.md)).
- Bước 3. Kiểm tra đúng `150` mẫu, `5` thuộc tính và chọn `class` làm thuộc tính nhãn.
- Bước 4. Chuyển sang thẻ `Classify` (xem Hình 2 trong [01-su-dung-weka.md](01-su-dung-weka.md)).
- Bước 5. Trong `Test options`, chọn kiểm chứng chéo (`Cross-validation`) và đặt `Folds = 10`. Nhấn `More options...` và kiểm tra `seed = 1`.

Cần giữ nguyên thiết lập đánh giá này cho cả sáu thuật toán để các con số so sánh được với nhau. Mỗi lần nhấn `Start` sẽ tạo một dòng mới trong `Result list`. Người học nhấp chuột phải vào dòng đó, chọn `Save result buffer` để lưu kết quả hoặc chọn `Visualize threshold curve` để xem đường cong ROC. Cách chạy tự động từ dòng lệnh xem thêm tại [01-su-dung-weka.md](01-su-dung-weka.md).

## 1. KNN với IBk (`k = 5`)

- Bước 1. Trong thẻ `Classify`, nhấn `Choose` và chọn `weka > classifiers > lazy > IBk`.
- Bước 2. Nhấp vào dòng cấu hình `IBk`, đặt `KNN = 5` và giữ `distanceWeighting = No distance weighting`.
- Bước 3. Nhấn `OK` rồi nhấn `Start`, sau đó đọc kết quả trong `Classifier output`.

```text
Correctly Classified Instances        143              95.3333 %
Incorrectly Classified Instances        7               4.6667 %
Kappa statistic                        0.93
Mean absolute error                    0.041
Root mean squared error                0.1444
Total Number of Instances             150

=== Detailed Accuracy By Class ===
Class           TP     FP     Prec   Recall F1     MCC    ROC    PRC
Iris-setosa     1.000  0.000  1.000  1.000  1.000  1.000  1.000  1.000
Iris-versicolor 0.940  0.040  0.922  0.940  0.931  0.896  0.993  0.983
Iris-virginica  0.920  0.030  0.939  0.920  0.929  0.895  0.993  0.983
Weighted Avg.   0.953  0.023  0.953  0.953  0.953  0.930  0.995  0.989

=== Confusion Matrix ===
    a   b   c   <-- classified as
  50   0   0 |  a = Iris-setosa
   0  47   3 |  b = Iris-versicolor
   0   4  46 |  c = Iris-virginica
```

Mô hình đạt `Accuracy = 95.33%` và `Kappa = 0.93`. Lớp `Iris-setosa` được phân lớp đúng cả `50` mẫu. Toàn bộ `7` mẫu sai nằm ở vùng chồng lấn giữa `Iris-versicolor` và `Iris-virginica` (`3 + 4` mẫu nhầm qua lại).

## 2. Naive Bayes

- Bước 1. Nhấn `Choose` và chọn `bayes > NaiveBayes`.
- Bước 2. Giữ cấu hình mặc định (`useKernelEstimator = False`, `useSupervisedDiscretization = False`) rồi nhấn `Start`.

```text
Correctly Classified Instances        144              96.0000 %
Incorrectly Classified Instances        6               4.0000 %
Kappa statistic                        0.94
Mean absolute error                    0.0342
Root mean squared error                0.155
Total Number of Instances             150

=== Detailed Accuracy By Class ===
Class           TP     FP     Prec   Recall F1     MCC    ROC    PRC
Iris-setosa     1.000  0.000  1.000  1.000  1.000  1.000  1.000  1.000
Iris-versicolor 0.960  0.040  0.923  0.960  0.941  0.911  0.992  0.983
Iris-virginica  0.920  0.020  0.958  0.920  0.939  0.910  0.992  0.986
Weighted Avg.   0.960  0.020  0.960  0.960  0.960  0.940  0.994  0.989

=== Confusion Matrix ===
    a   b   c   <-- classified as
  50   0   0 |  a = Iris-setosa
   0  48   2 |  b = Iris-versicolor
   0   4  46 |  c = Iris-virginica
```

Mô hình đạt `Accuracy = 96.00%` (chỉ sai `6` mẫu). Kết quả vẫn rất cao dù bốn kích thước cánh hoa và đài hoa có tương quan chặt với nhau, không thỏa giả định độc lập của Naive Bayes.

## 3. Cây quyết định J48

- Bước 1. Nhấn `Choose` và chọn `trees > J48` (bản cài đặt thuật toán C4.5).
- Bước 2. Giữ cấu hình mặc định (`confidenceFactor = 0.25`, `minNumObj = 2`) rồi nhấn `Start`.
- Bước 3. Nhấp chuột phải vào dòng kết quả trong `Result list` và chọn `Visualize tree` để xem sơ đồ cây.
- Bước 4. Mở lại cấu hình `J48`, tăng `minNumObj = 6` và chạy lại để xem cây thu gọn ra sao.

Báo cáo của lần chạy mặc định đã được in làm mẫu ở mục đọc kết quả trong [01-su-dung-weka.md](01-su-dung-weka.md), đạt `Accuracy = 96.00%` (bằng `NaiveBayes`). Cây chỉ dùng hai cột là `petalwidth` và `petallength`, trong đó ngay nhánh đầu tiên theo `petalwidth` đã tách riêng được cả `50` mẫu `Iris-setosa`. Hai lá cuối cùng mỗi lá chỉ chứa `3` mẫu để cố chia vùng chồng lấn giữa hai loài còn lại, nên rất dễ quá khớp. Khi đặt `minNumObj = 6`, WEKA cắt bỏ nhánh nhỏ này, cây chỉ còn ba lá mà `Accuracy` gần như không giảm.

## 4. Mạng nơ-ron với MultilayerPerceptron

- Bước 1. Nhấn `Choose` và chọn `functions > MultilayerPerceptron`.
- Bước 2. Giữ các tham số mặc định `hiddenLayers = a` (bằng trung bình cộng của số đặc trưng và số lớp), `learningRate = 0.3`, `momentum = 0.2` và `trainingTime = 500`.
- Bước 3. Nhấn `Start` và chờ mô hình huấn luyện xong.

```text
Correctly Classified Instances        146              97.3333 %
Incorrectly Classified Instances        4               2.6667 %
Kappa statistic                        0.96
Mean absolute error                    0.0327
Root mean squared error                0.1291
Total Number of Instances             150

=== Detailed Accuracy By Class ===
Class           TP     FP     Prec   Recall F1     MCC    ROC    PRC
Iris-setosa     1.000  0.000  1.000  1.000  1.000  1.000  1.000  1.000
Iris-versicolor 0.960  0.020  0.960  0.960  0.960  0.940  0.996  0.993
Iris-virginica  0.960  0.020  0.960  0.960  0.960  0.940  0.996  0.993
Weighted Avg.   0.973  0.013  0.973  0.973  0.973  0.960  0.998  0.995

=== Confusion Matrix ===
    a   b   c   <-- classified as
  50   0   0 |  a = Iris-setosa
   0  48   2 |  b = Iris-versicolor
   0   2  48 |  c = Iris-virginica
```

Mô hình đạt `Accuracy = 97.33%` (sai `4` mẫu), cao nhất trong sáu thuật toán trên WEKA nhưng cũng chạy lâu nhất. Lưu ý `MultilayerPerceptron` của WEKA dùng hàm kích hoạt sigmoid và lan truyền ngược có quán tính (`momentum = 0.2`). Trong khi đó, `MLPClassifier` ở Mục 4.4 của giáo trình dùng hàm ReLU và thuật toán tối ưu Adam. Vì vậy, hai công cụ không nhất thiết cho ra cùng một con số.

## 5. Các phương pháp học kết hợp

### Random Forest

- Bước 1. Nhấn `Choose` và chọn `trees > RandomForest`.
- Bước 2. Giữ `numIterations = 100` (rừng gồm 100 cây) rồi nhấn `Start`.

```text
Correctly Classified Instances        143              95.3333 %
Incorrectly Classified Instances        7               4.6667 %
Kappa statistic                        0.93
Mean absolute error                    0.0408
Root mean squared error                0.1621
Total Number of Instances             150

=== Detailed Accuracy By Class ===
Class           TP     FP     Prec   Recall F1     MCC    ROC    PRC
Iris-setosa     1.000  0.000  1.000  1.000  1.000  1.000  1.000  1.000
Iris-versicolor 0.940  0.040  0.922  0.940  0.931  0.896  0.991  0.984
Iris-virginica  0.920  0.030  0.939  0.920  0.929  0.895  0.991  0.982
Weighted Avg.   0.953  0.023  0.953  0.953  0.953  0.930  0.994  0.989

=== Confusion Matrix ===
    a   b   c   <-- classified as
  50   0   0 |  a = Iris-setosa
   0  47   3 |  b = Iris-versicolor
   0   4  46 |  c = Iris-virginica
```

Mô hình đạt `Accuracy = 95.33%`. Trên một tập dữ liệu nhỏ và ít nhiễu như Iris, gộp 100 cây chưa tạo lợi thế hơn một cây `J48` đơn lẻ (`96.00%`). Thế mạnh của Random Forest sẽ bộc lộ rõ hơn trên dữ liệu có nhiều đặc trưng và nhiều nhiễu.

### AdaBoost

- Bước 1. Nhấn `Choose` và chọn `meta > AdaBoostM1`.
- Bước 2. Mở cấu hình, giữ `classifier` là `trees > DecisionStump` (cây một tầng) và `numIterations = 50`, sau đó nhấn `Start`.

```text
Correctly Classified Instances        143              95.3333 %
Incorrectly Classified Instances        7               4.6667 %
```

Kết quả đạt `95.33%`, ngang với `RandomForest`. Dù mỗi cây một tầng rất yếu, việc kết hợp 50 mô hình yếu có trọng số giúp tổng thể đạt độ chính xác cao.

### Mở rộng: Stacking

Người học có thể thử thêm `meta > Stacking`: mở mục `classifiers` để thêm ba mô hình cơ sở gồm `J48`, `IBk` và `NaiveBayes`, chọn `metaClassifier` là `functions > Logistic` rồi nhấn `Start`.

## Tổng hợp kết quả và mở rộng

*Bảng 1. Kết quả sáu thuật toán trên tập dữ liệu Iris trong WEKA (kiểm chứng chéo 10 phần, `seed = 1`)*

| Thuật toán | Accuracy | Số mẫu phân lớp sai |
|---|---|---|
| `IBk` (`k = 5`) | 95.33% | 7 |
| `NaiveBayes` | 96.00% | 6 |
| `J48` | 96.00% | 6 |
| `MultilayerPerceptron` | 97.33% | 4 |
| `RandomForest` (100 cây) | 95.33% | 7 |
| `AdaBoostM1` (`DecisionStump`, 50 vòng) | 95.33% | 7 |

Khoảng cách giữa các thuật toán chỉ từ `4` đến `7` mẫu sai trên `150` mẫu. Tập dữ liệu Iris khá đơn giản nên chưa thấy rõ sự khác biệt giữa các thuật toán. Cuối Mục 4.4 của giáo trình giải thích chi tiết bốn nguyên nhân làm kết quả giữa WEKA và `scikit-learn` lệch nhau vài mẫu.

Để thấy rõ sự khác nhau giữa các mô hình, người học có thể làm lại bài này trên hai tập dữ liệu nhị phân trong thư mục `data/` là `breast-cancer.arff` và `diabetes.arff`. Lưu ý `breast-cancer.arff` của WEKA là bộ dữ liệu *Ljubljana* (`286` mẫu, `9` cột danh mục, dự đoán tái phát bệnh) được dùng tiếp ở [04-thuc-hanh-chuong-6.md](04-thuc-hanh-chuong-6.md). Bộ này khác hẳn bộ *Wisconsin Diagnostic* (`569` mẫu, `30` đặc trưng số, phân biệt u lành và u ác) trong hàm `load_breast_cancer()` của `scikit-learn`, nên không so sánh trực tiếp `Accuracy` giữa hai bộ.

Sản phẩm nộp gồm sáu tệp *Classifier output* lưu bằng `Save result buffer` và bảng tổng hợp theo mẫu Bảng 1 từ số liệu tự chạy. Đính kèm ảnh chụp màn hình của mô hình có độ chính xác cao nhất cùng một trang nhận xét về nhầm lẫn giữa `Iris-versicolor` và `Iris-virginica`.
