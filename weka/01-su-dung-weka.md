# Hướng dẫn sử dụng WEKA

## Định dạng dữ liệu ARFF

ARFF (*Attribute-Relation File Format*) là định dạng tệp mặc định của WEKA. Phần mềm này cũng đọc được tệp CSV và một số định dạng bảng khác, nhưng tệp ARFF khai báo rõ kiểu dữ liệu của từng thuộc tính nhất.

### Cấu trúc tệp ARFF

Một tệp ARFF gồm ba phần xếp theo thứ tự từ trên xuống:

- Phần 1. Khai báo quan hệ (`@relation`): đặt tên cho tập dữ liệu ở đầu tệp.
- Phần 2. Khai báo thuộc tính (`@attribute`): liệt kê từng cột kèm tên và kiểu dữ liệu.
- Phần 3. Dữ liệu (`@data`): chứa các dòng mẫu thực tế, các giá trị trên mỗi dòng phân cách bằng dấu phẩy. Các dòng mở đầu bằng dấu `%` là chú thích.

### Ví dụ tệp ARFF

Tệp `weather.nominal.arff` có sẵn trong thư mục `data/` của WEKA (và trong `datasets/weka/` của kho học phần) có nội dung như sau:

```text
@relation weather

@attribute outlook {sunny, overcast, rainy}
@attribute temperature {hot, mild, cool}
@attribute humidity {high, normal}
@attribute windy {TRUE, FALSE}
@attribute play {yes, no}

@data
sunny,hot,high,FALSE,no
sunny,hot,high,TRUE,no
overcast,hot,high,FALSE,yes
rainy,mild,high,FALSE,yes
rainy,cool,normal,FALSE,yes
rainy,cool,normal,TRUE,no
overcast,cool,normal,TRUE,yes
% Cac dong bat dau bang dau % la chu thich
```

### Các kiểu dữ liệu trong ARFF

*Bảng 1. Bốn kiểu dữ liệu cơ bản trong ARFF*

| Kiểu dữ liệu | Cú pháp | Ví dụ |
|---|---|---|
| `numeric` (số) | `@attribute <tên> numeric` | `@attribute age numeric` |
| `nominal` (phân loại) | `@attribute <tên> {v1, v2, v3}` | `@attribute color {red, blue, green}` |
| `string` (chuỗi ký tự) | `@attribute <tên> string` | `@attribute comment string` |
| `date` (ngày giờ) | `@attribute <tên> date '<định_dạng>'` | `@attribute dob date 'yyyy-MM-dd'` |

Trong tệp ARFF, giá trị thiếu được ghi bằng dấu chấm hỏi `?`. Chẳng hạn, dòng `sunny, ?, high, FALSE, yes` cho biết mẫu này bị khuyết giá trị ở cột thứ hai (`temperature`).

### Chuyển tệp CSV sang ARFF

Người học có thể chuyển tệp CSV sang ARFF theo hai cách:

- Cách 1. Mở trực tiếp tệp CSV bằng nút `Open file...` trong thẻ `Preprocess` để WEKA tự nhận diện kiểu cột, sau đó nhấn `Save...` để lưu thành tệp `.arff`.
- Cách 2. Chạy công cụ chuyển đổi từ cửa sổ dòng lệnh:

```bash
java -cp weka.jar weka.core.converters.CSVLoader \
    input.csv > output.arff
```

> Lưu ý khi chuyển CSV sang ARFF:
> - Tên cột ở dòng đầu tiên không nên chứa dấu cách hoặc ký tự đặc biệt.
> - Cần kiểm tra lại kiểu dữ liệu sau khi mở vì WEKA dễ đoán nhầm cột mã phân loại dạng số thành `numeric` hoặc ngược lại.
> - Các ô trống hoặc chuỗi báo khuyết như `NA` trong tệp CSV cần đổi thống nhất thành dấu `?`.
> - Nên lưu tệp theo bảng mã UTF-8 (không có BOM) bằng VS Code hoặc Notepad++ để tránh lỗi hiển thị tiếng Việt.

## Giao diện WEKA Explorer

Explorer là giao diện đồ họa chính dùng trong học phần, gồm sáu thẻ chức năng đặt ở thanh ngang phía trên cửa sổ.

### Thẻ Preprocess

Đây là thẻ đầu tiên dùng trong mọi bài thực hành. Thẻ này giúp nạp dữ liệu từ máy tính (`Open file...`), từ địa chỉ mạng (`Open URL...`) hoặc từ cơ sở dữ liệu (`Open DB...`). Tại đây, người học cũng xem được thống kê tổng quan, vẽ biểu đồ tần suất của từng cột và áp dụng các bộ lọc tiền xử lý.

Giao diện thẻ `Preprocess` chia thành năm khu vực:

- Hàng nút trên cùng gồm `Open file...`, `Open URL...`, `Open DB...`, `Generate...`, `Undo`, `Edit...` và `Save...`.
- Khung `Filter` có nút `Choose` để chọn bộ lọc và nút `Apply` để thực hiện biến đổi.
- Khung `Current relation` hiển thị tên tập dữ liệu, số mẫu (*Instances*) và số thuộc tính (*Attributes*).
- Khung `Attributes` ở bên trái liệt kê danh sách các cột kèm ô đánh dấu để chọn hoặc xóa cột.
- Khung `Selected attribute` ở bên phải trình bày kiểu dữ liệu, số giá trị phân biệt, số giá trị thiếu và biểu đồ phân bố của cột đang chọn.

![](hinh/weka-01.png)

*Hình 1. Giao diện thẻ Preprocess với tập dữ liệu Iris*

### Thẻ Classify

Thẻ `Classify` phục vụ bài toán phân lớp (Chương 4) và đánh giá mô hình (Chương 6). Các thành phần chính gồm:

- Nút `Choose` trong khung `Classifier` dùng để chọn thuật toán như `IBk` (KNN), `J48`, `NaiveBayes`, `MultilayerPerceptron`, `RandomForest` hoặc `Logistic`. Nhấp trực tiếp vào dòng tên thuật toán để mở hộp thoại chỉnh tham số.
- Khung `Test options` gồm bốn chế độ đánh giá: tập huấn luyện (`Use training set`), kiểm chứng chéo (`Cross-validation`, mặc định 10 phần), chia theo tỷ lệ (`Percentage split`) và tệp kiểm tra riêng (`Supplied test set`).
- Nút `More options...` cho phép chỉnh hạt giống ngẫu nhiên và các thông tin cần in thêm.
- Hộp chọn cột nhãn nằm ngay dưới khung `Test options` (mặc định chọn cột cuối cùng), đi kèm nút `Start` ở phía dưới để bắt đầu chạy.
- Khung `Result list` lưu danh sách các lượt chạy (nhấp chuột phải vào một dòng để lưu báo cáo hoặc xem đường cong ROC), còn khung `Classifier output` ở bên phải in chi tiết kết quả.

![](hinh/weka-02.png)

*Hình 2. Giao diện thẻ Classify khi chạy J48 trên tập dữ liệu Iris*

### Thẻ Cluster

Thẻ `Cluster` dùng cho bài toán phân cụm ở Chương 5. Phần thực hành chính ở Mục 5.4 của giáo trình được viết bằng Python, nên thẻ này chủ yếu dùng để chạy thử nhanh và đối chiếu kết quả.

Trong khung `Clusterer`, nhấn `Choose` để chọn thuật toán như `SimpleKMeans`, `EM` hoặc `HierarchicalClusterer`. Riêng thuật toán `DBSCAN` trên WEKA 3.8 cần cài thêm gói `optics_dbScan` trong mục `Tools > Package manager`. Trước khi nhấn `Start`, có thể dùng nút `Ignore attributes` để loại các cột định danh hoặc cột nhãn ra khỏi phép phân cụm.

![](hinh/weka-03.png)

*Hình 3. Giao diện thẻ Cluster với thuật toán SimpleKMeans*

### Thẻ Associate

Thẻ `Associate` dùng để khai phá luật kết hợp ở Chương 3. Người học nhấn `Choose` để chọn thuật toán (trong học phần tập trung vào `Apriori`, `FPGrowth` và `FilteredAssociator`), sau đó nhấp vào dòng cấu hình để đặt ngưỡng `Support`, độ đo lọc luật và số luật cần xuất.

Sau khi nhấn `Start`, danh sách luật kèm các chỉ số sẽ hiện trong khung `Associator output`. Có thể nhấp chuột phải vào lượt chạy trong `Result list` và chọn `Save result buffer` để lưu kết quả ra tệp văn bản. Lưu ý rằng thẻ `Associate` chỉ nhận thuộc tính phân loại hoặc nhị phân. Nếu bảng có cột số, cần rời rạc hóa trước ở thẻ `Preprocess` hoặc bọc qua `FilteredAssociator`.

### Thẻ Select attributes

Thẻ này hỗ trợ xếp hạng và chọn các thuộc tính quan trọng (Mục 2.5.2 của giáo trình). Người học cần chọn hai thành phần:

- `Attribute Evaluator`: tiêu chí chấm điểm thuộc tính như `InfoGainAttributeEval`, `CfsSubsetEval` hoặc `ChiSquaredAttributeEval`.
- `Search Method`: chiến lược tìm kiếm như `Ranker` (xếp hạng từng cột), `BestFirst` hoặc `GreedyStepwise` (tìm tập con thuộc tính).

### Thẻ Visualize

Thẻ `Visualize` vẽ ma trận biểu đồ phân tán giữa từng cặp thuộc tính, trong đó màu của điểm biểu thị nhãn lớp. Nhấp vào một ô nhỏ để mở cửa sổ phóng to, giúp quan sát nhanh mối liên hệ giữa hai cột và mức độ tách lớp.

## Quy trình thực hành 5 bước

Khi giải một bài toán mới trên WEKA Explorer, người học làm theo năm bước sau:

- Bước 1. Mở tệp `.arff` hoặc `.csv` trong thẻ `Preprocess`, kiểm tra số mẫu, số cột và kiểu dữ liệu.
- Bước 2. Xem thống kê từng cột và áp dụng bộ lọc tiền xử lý nếu cần.
- Bước 3. Chuyển sang thẻ tương ứng với bài toán (`Classify`, `Cluster` hoặc `Associate`).
- Bước 4. Nhấn `Choose` chọn thuật toán, nhấp vào dòng tham số để cấu hình và chọn cách đánh giá (kiểm chứng chéo 10 phần là lựa chọn mặc định an toàn).
- Bước 5. Nhấn `Start`, đọc báo cáo kết quả, sau đó thử thuật toán hoặc bộ tham số khác để so sánh ngay trên `Result list`.

Lưu ý chống rò rỉ dữ liệu ở Bước 2: khi đánh giá bằng kiểm chứng chéo, không chạy trước các bộ lọc có học tham số trên toàn bộ bảng dữ liệu. Các bước chuẩn hóa, điền khuyết hoặc chọn đặc trưng phải bọc cùng thuật toán phân lớp vào `FilteredClassifier` ở thẻ `Classify` để khớp riêng trên phần huấn luyện của từng vòng.

## Cách đọc báo cáo Classifier output

Báo cáo trong khung `Classifier output` luôn gồm sáu phần cố định:

- Phần 1 (`Run information`): ghi tên thuật toán, tham số, tên tập dữ liệu, số mẫu và chế độ đánh giá.
- Phần 2 (`Classifier model`): in mô hình học được trên toàn bộ dữ liệu (như cấu trúc cây, bảng xác suất hoặc hệ số hồi quy).
- Phần 3 (`Time taken`): thời gian huấn luyện và đánh giá mô hình.
- Phần 4 (`Stratified cross-validation` hoặc chế độ kiểm thử đã chọn): tổng hợp số mẫu đúng, số mẫu sai, hệ số `Kappa` và các sai số trung bình.
- Phần 5 (`Detailed Accuracy By Class`): bảng chỉ số `TP Rate`, `FP Rate`, `Precision`, `Recall`, `F1`, `MCC`, `ROC Area` cho từng lớp và dòng trung bình có trọng số (`Weighted Avg.`).
- Phần 6 (`Confusion Matrix`): ma trận nhầm lẫn đối chiếu nhãn thật (theo hàng) với nhãn dự đoán (theo cột).

### Ví dụ đọc kết quả J48 trên tập Iris

```text
=== Run information ===
Scheme:       weka.classifiers.trees.J48 -C 0.25 -M 2
Relation:     iris
Instances:    150
Attributes:   5
Test mode:    10-fold cross-validation

=== Classifier model (full training set) ===
J48 pruned tree
petalwidth <= 0.6: Iris-setosa (50.0)
petalwidth > 0.6
|   ...

=== Stratified cross-validation ===
Correctly Classified Instances     144   96 %
Incorrectly Classified Instances     6    4 %

=== Detailed Accuracy By Class ===
Class              TP    FP    Prec   Recall  F1     ROC
Iris-setosa       0.98  0.00  1.000  0.980   0.990  0.990
Iris-versicolor   0.94  0.03  0.940  0.940   0.940  0.952
Iris-virginica    0.96  0.03  0.941  0.960   0.950  0.961
Weighted Avg.     0.96  0.02  0.960  0.960   0.960  0.968

=== Confusion Matrix ===
  a   b   c   <-- classified as
 49   1   0 |  a = Iris-setosa
  0  47   3 |  b = Iris-versicolor
  0   2  48 |  c = Iris-virginica
```

Khi đọc khối kết quả trên, người học kiểm tra lần lượt các điểm sau:

- Xem dòng `Test mode` để biết các con số đến từ kiểm chứng chéo 10 phần chứ không phải từ tập huấn luyện.
- Độ chính xác chung đạt `96%` (144 mẫu đúng, 6 mẫu sai). Ở bảng theo lớp, `Iris-setosa` có `Precision = 1.000` nhưng `Recall` bằng `0.980`, tức vẫn có 1 mẫu bị xếp nhầm sang lớp khác.
- Ma trận nhầm lẫn chỉ ra đúng chỗ nhầm: 1 mẫu `Iris-setosa` bị gán sang `Iris-versicolor`, còn `Iris-versicolor` và `Iris-virginica` nhầm qua lại 5 mẫu (`3 + 2`).
- Cần nhớ hai quy ước cố định của WEKA: cột `TP Rate` chính là `Recall`, và giá trị `Recall` ở dòng `Weighted Avg.` luôn bằng `Accuracy` chung.

## Các tập dữ liệu đi kèm WEKA

Thư mục `data/` trong bộ cài WEKA có sẵn nhiều tập dữ liệu quen thuộc dùng trong giảng dạy máy học.

*Bảng 2. Một số tập dữ liệu thường dùng trong WEKA*

| Tập dữ liệu | Bài toán | Số mẫu | Đặc trưng | Số lớp |
|---|---|---|---|---|
| `iris.arff` | Phân lớp hoa Iris | 150 | 4 | 3 |
| `weather.nominal.arff` | Dự đoán chơi thể thao (rời rạc) | 14 | 4 | 2 |
| `weather.numeric.arff` | Dự đoán chơi thể thao (có cột số) | 14 | 4 | 2 |
| `supermarket.arff` | Luật kết hợp giỏ hàng siêu thị | 4,627 | 217 | – |
| `breast-cancer.arff` | Dự đoán tái phát ung thư vú (Ljubljana) | 286 | 9 | 2 |
| `diabetes.arff` | Chẩn đoán bệnh tiểu đường | 768 | 8 | 2 |
| `segment-test.arff` | Phân lớp vùng ảnh phân đoạn | 810 | 19 | 7 |
| `vote.arff` | Hồ sơ bỏ phiếu Quốc hội Hoa Kỳ | 435 | 16 | 2 |
| `glass.arff` | Phân loại mẫu kính | 214 | 9 | 7 |
| `soybean.arff` | Chẩn đoán bệnh cây đậu nành | 683 | 35 | 19 |

Thư mục `data/` thường nằm tại `C:\Program Files\Weka-3-8\data\` trên Windows, `/Applications/weka-3-8/data/` trên macOS hoặc thư mục `data/` bên trong bản giải nén trên Linux.

## Bộ lọc tiền xử lý (Filters)

Các bộ lọc trong WEKA chia thành hai nhánh là `unsupervised` (không dùng cột nhãn) và `supervised` (có dùng cột nhãn). Mỗi nhánh lại chia tiếp thành nhóm tác động lên cột (`attribute`) và nhóm tác động lên dòng mẫu (`instance`).

*Bảng 3. Các bộ lọc thường dùng trong WEKA*

| Tên bộ lọc | Đường dẫn | Chức năng |
|---|---|---|
| `Normalize` | `unsupervised > attribute` | Đưa các cột số về đoạn `[0, 1]` |
| `Standardize` | `unsupervised > attribute` | Chuẩn hóa về trung bình `0`, độ lệch chuẩn `1` |
| `Discretize` | `unsupervised > attribute` | Chia khoảng rời rạc cho các cột số |
| `ReplaceMissingValues` | `unsupervised > attribute` | Điền giá trị thiếu bằng trung bình hoặc yếu vị |
| `Remove` | `unsupervised > attribute` | Xóa các cột theo vị trí chỉ định |
| `NominalToBinary` | `unsupervised > attribute` | Chuyển cột phân loại sang các cột nhị phân |
| `SMOTE` | `supervised > instance` | Sinh mẫu cân bằng lớp thiểu số (cài qua `Package manager`) |
| `Resample` | `supervised > instance` | Lấy mẫu lại theo tỷ lệ chỉ định |
| `AttributeSelection` | `supervised > attribute` | Giữ lại các thuộc tính quan trọng |

![](hinh/weka-04.png)

*Hình 4. Cửa sổ Package Manager khi cài gói SMOTE*

### Cách áp dụng và lưu ý

Để dùng bộ lọc trong thẻ `Preprocess`, nhấn `Choose` trong khung `Filter`, tìm theo cây thư mục (ví dụ `filters > unsupervised > attribute > Normalize`), chỉnh tham số nếu cần rồi nhấn `Apply`.

![](hinh/weka-05.png)

*Hình 5. Hộp thoại chọn bộ lọc trong WEKA*

Khi thao tác với bộ lọc, cần lưu ý:

- Thứ tự chạy các bộ lọc ảnh hưởng trực tiếp đến kết quả. Chẳng hạn, chạy `Normalize` trước rồi `Discretize` sẽ khác với làm ngược lại.
- Mỗi lần nhấn `Apply` sẽ sửa trực tiếp bảng dữ liệu đang mở. Có thể nhấn `Undo` để quay lại bước trước hoặc nhấn `Save...` để lưu ra tệp mới.
- Khi đánh giá mô hình phân lớp, hãy đặt bộ lọc bên trong `FilteredClassifier` ở thẻ `Classify` để tránh rò rỉ dữ liệu.

## Chạy WEKA từ dòng lệnh

Mọi thuật toán của WEKA đều gọi được từ cửa sổ dòng lệnh, thuận tiện khi cần chạy lặp lại nhiều thí nghiệm. Cú pháp chung như sau:

```bash
java -cp weka.jar weka.classifiers.<nhóm>.<ThuậtToán> \
    -t <tệp_dữ_liệu.arff> \
    [các_tham_số]
```

Ví dụ sau chạy cây quyết định `J48` trên `data/iris.arff` với kiểm chứng chéo 10 phần (`-x 10`):

```bash
java -cp weka.jar weka.classifiers.trees.J48 \
    -t data/iris.arff \
    -x 10
```

*Bảng 4. Một số tham số dòng lệnh thông dụng*

| Tham số | Ý nghĩa |
|---|---|
| `-t <tệp>` | Tệp dữ liệu huấn luyện |
| `-T <tệp>` | Tệp dữ liệu kiểm tra riêng |
| `-x <K>` | Kiểm chứng chéo `K` phần |
| `-c <N>` | Chỉ số cột nhãn (mặc định là cột cuối) |
| `-d <tệp>` | Lưu mô hình đã học ra tệp |
| `-l <tệp>` | Nạp mô hình có sẵn từ tệp |
| `-p <N>` | In dự đoán cho từng mẫu |

Khi muốn chạy nhiều thuật toán liên tiếp trên cùng một tệp dữ liệu, có thể viết kịch bản shell ngắn:

```bash
#!/bin/bash
for algo in trees.J48 lazy.IBk bayes.NaiveBayes trees.RandomForest; do
    echo "--- $algo ---"
    java -cp weka.jar weka.classifiers.${algo} \
         -t data/iris.arff -x 10
done
```

## Lỗi thường gặp và cách khắc phục

### Lỗi 1: OutOfMemoryError

WEKA báo `OutOfMemoryError: Java heap space` khi mở tệp lớn hoặc chạy mô hình nặng. Trên Windows, mở tệp `RunWeka.ini` trong thư mục cài đặt và tăng dòng `maxheap=2048m` lên `4096m` hoặc `8192m`. Trên macOS và Linux, khởi động từ dòng lệnh kèm cờ cấp bộ nhớ `java -Xmx4096m -jar weka.jar`.

### Lỗi 2: Không chọn được thuật toán

Tên thuật toán bị mờ hoặc báo `Cannot handle numeric attributes` khi kiểu cột không phù hợp (chẳng hạn `Apriori` chỉ nhận cột phân loại). Cần rời rạc hóa cột số bằng bộ lọc `Discretize` hoặc `NumericToNominal` trước khi chạy.

### Lỗi 3: Thuật toán dừng vì có giá trị thiếu

Một số mô hình không tự xử lý được dấu `?`. Hãy áp dụng bộ lọc `ReplaceMissingValues` (đặt trong `FilteredClassifier` khi đánh giá phân lớp) trước khi huấn luyện.

### Lỗi 4: Chạy lại ra số khác nhau

Các thuật toán có bước ngẫu nhiên như `RandomForest`, `MultilayerPerceptron` hoặc `SMOTE` sẽ đổi kết quả nếu đổi hạt giống. Hãy giữ cố định tham số `seed` (ví dụ `1` hoặc `42`) trong cấu hình thuật toán.

### Lỗi 5: Mở tệp CSV bị lỗi cột hoặc lỗi phông chữ

Cần lưu tệp CSV ở bảng mã UTF-8 không có BOM, dùng dấu phẩy làm dấu tách cột, bỏ ký tự lạ trong tên cột và đổi các ô trống thành dấu `?`.

### Lỗi 6: Tệp lưu mô hình quá nặng

Lưu `RandomForest` với hàng trăm cây trên tập dữ liệu lớn sẽ sinh ra tệp dung lượng cao. Có thể giảm số cây hoặc dùng mô hình gọn hơn như `J48` hay `Logistic`.

### Lỗi 7: Cửa sổ WEKA không phản hồi sau khi nhấn Start

Khi chạy mô hình nhiều vòng lặp như `MultilayerPerceptron`, hãy mở *Task Manager* (Windows) hoặc *Activity Monitor* (macOS) để xem tiến trình Java còn dùng CPU hay không. Nếu CPU vẫn hoạt động thì chỉ cần chờ chạy xong. Nếu CPU đứng ở `0%` trong thời gian dài thì chương trình đã treo, cần tắt WEKA và mở lại.

## Tài nguyên đọc thêm và bài tập làm quen

### Tài liệu tham khảo thêm

- Tài liệu chính thức: WEKA Wiki (https://waikato.github.io/weka-wiki/) và kho hướng dẫn sử dụng theo phiên bản (https://sourceforge.net/projects/weka/files/documentation/).
- Khóa học trực tuyến miễn phí: *Data Mining with Weka* của GS. Ian Witten tại Đại học Waikato (https://www.futurelearn.com/courses/data-mining-with-weka).
- Sách giáo khoa đi kèm WEKA: Witten, I. H., Frank, E., Hall, M. A., & Pal, C. J. (2016), *Data Mining: Practical Machine Learning Tools and Techniques* (4th ed.), Morgan Kaufmann.
- Diễn đàn trao đổi: *WEKA Mailing List* (https://list.waikato.ac.nz/mailman/listinfo/wekalist) và thẻ `weka` trên *Stack Overflow*.

### Bài tập tự luyện

- Bài 1. Khám phá tập `glass.arff`: mở tệp trong WEKA Explorer, ghi lại số mẫu, số thuộc tính và số lớp. Lần lượt chạy `J48`, `NaiveBayes`, `IBk` và `RandomForest` với kiểm chứng chéo 10 phần, sau đó lập bảng so sánh `Accuracy` và `Kappa` của bốn mô hình.
- Bài 2. So sánh trước và sau chuẩn hóa với KNN: mở tệp `diabetes.arff`, chạy `IBk` (`KNN = 5`) trên dữ liệu gốc với kiểm chứng chéo 10 phần và ghi lại `Accuracy`. Sau đó dùng `FilteredClassifier` kết hợp `IBk` lần lượt với bộ lọc `Normalize` và `Standardize`, so sánh kết quả ba lần chạy và giải thích ảnh hưởng của bước chuẩn hóa đến khoảng cách.
- Bài 3. Tự chuyển tệp CSV sang ARFF: tải một tập dữ liệu dạng CSV từ kho UCI Repository, kiểm tra dòng tiêu đề và giá trị thiếu, chuyển sang tệp `.arff` rồi mở trong WEKA. Ghi lại các bước đã làm và cách xử lý lỗi phát sinh nếu có.
