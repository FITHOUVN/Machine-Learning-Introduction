# Bài thực hành Chương 3 trên WEKA: Khai phá luật kết hợp

Tài liệu này hướng dẫn thực hành khai phá luật kết hợp trên WEKA Explorer, tương ứng với bài thực hành bằng Python ở Mục 3.4 của giáo trình. Các bước thao tác và đọc kết quả được trình bày đầy đủ để người học thực hiện độc lập trên giao diện đồ họa.

Bài thực hành sử dụng tệp `supermarket.arff` trong thư mục `data/` của WEKA (hoặc tại `datasets/weka/supermarket.arff`, xem Bảng 2 trong [01-su-dung-weka.md](01-su-dung-weka.md)). Tệp gồm `4,627` giao dịch của một chuỗi siêu thị ở New Zealand với `217` thuộc tính. Trong đó có `216` cột sản phẩm và một cột `total` cho biết giỏ hàng có giá trị cao (`high`) hay thấp (`low`). Ở mỗi cột sản phẩm, ô mang chữ `t` nghĩa là khách có mua, còn dấu `?` nghĩa là không mua. Đây là quy ước riêng của tệp gốc, không phải dữ liệu bị thiếu.

Mục tiêu của bài là tìm các luật kết hợp trên dữ liệu giỏ hàng, đọc đúng các chỉ số `Support`, `Confidence`, `Lift`, `Leverage`, `Conviction` và rút ra nhận xét thực tế. Giao diện thẻ `Associate` đã được mô tả trong [01-su-dung-weka.md](01-su-dung-weka.md) nên phần dưới đây đi thẳng vào cách chỉnh tham số và đọc kết quả.

## Tham số của Apriori trong WEKA

Nhấp vào dòng tên `Apriori` trong khung `Associator` để mở hộp thoại cấu hình. Năm tham số cần chú ý gồm:

- `lowerBoundMinSupport`: mức sàn của ngưỡng `Support` tối thiểu (mặc định `0.1`). Muốn tìm thêm luật ở các mặt hàng ít phổ biến hơn thì giảm giá trị này.
- `upperBoundMinSupport`: mức `Support` bắt đầu ở vòng quét đầu tiên (mặc định `1.0`).
- `metricType`: chỉ số dùng để lọc và sắp xếp luật (mặc định là `Confidence`, có thể đổi sang `Lift`, `Leverage` hoặc `Conviction` theo Mục 3.3.1 của giáo trình).
- `minMetric`: ngưỡng tối thiểu của chỉ số đã chọn tại `metricType` (mặc định `0.9`).
- `numRules`: số lượng luật tối đa cần in ra (mặc định `10`).

### Cơ chế giảm dần ngưỡng Support của WEKA

Thuật toán `Apriori` trong WEKA không chạy một lần với ngưỡng `Support` cố định. Chương trình bắt đầu từ `upperBoundMinSupport`, giảm dần theo từng bước `delta` (mặc định `0.05`) và tìm lại cho đến khi gom đủ `numRules` luật đạt `minMetric` hoặc chạm mức sàn `lowerBoundMinSupport`.

Vì cơ chế này, dòng `Minimum support` in ở đầu kết quả thường dừng ở mức cao hơn `lowerBoundMinSupport` đã nhập, còn dòng `Number of cycles performed` cho biết số vòng giảm ngưỡng đã chạy. Cách làm này khác với thư viện `mlxtend` ở Mục 3.4 của giáo trình, nơi người dùng truyền một ngưỡng cố định và thuật toán chỉ chạy đúng một lượt.

## Các bước chạy Apriori trên tập Supermarket

- Bước 1. Mở *WEKA GUI Chooser* và chọn `Explorer`. Trong thẻ `Preprocess`, nhấn `Open file...` và mở tệp `supermarket.arff`. Màn hình báo `4,627 instances` và `217 attributes`.
- Bước 2. Nhấp thử vào vài thuộc tính ở khung `Attributes` để xem tần suất mua. Một số mặt hàng như `bread and cake`, `vegetables`, `milk-cream` xuất hiện trong phần lớn giỏ hàng, trong khi nhiều mặt hàng khác rất ít gặp. Quan sát này giúp chọn ngưỡng `Support` phù hợp.
- Bước 3. Chuyển sang thẻ `Associate`. Thuật toán `Apriori` đã được chọn sẵn; nhấp vào dòng chữ `Apriori` để mở hộp thoại tham số.
- Bước 4. Đặt `lowerBoundMinSupport = 0.1`, `minMetric = 0.9`, `numRules = 20`, giữ `metricType = Confidence` rồi nhấn `OK`.
- Bước 5. Nhấn `Start`. Sau vài giây, kết quả hiện ra trong khung `Associator output`.
- Bước 6. Xem số tập mục phổ biến theo từng cỡ ở phần đầu và danh sách luật mạnh ở phần sau. Nhấp chuột phải vào lượt chạy trong `Result list` và chọn `Save result buffer` để lưu kết quả.

## Khối kết quả và cách đọc

Đoạn dưới đây là kết quả WEKA in ra với cấu hình mặc định (`numRules = 10`). Khi đặt `numRules = 20` như ở Bước 4, thuật toán có thể chạy thêm chu kỳ hạ ngưỡng tùy số luật tìm được.

```text
Apriori
=======

Minimum support: 0.15 (694 instances)
Minimum metric <confidence>: 0.9
Number of cycles performed: 17

Generated sets of large itemsets:
Size of set of large itemsets L(1): 44
Size of set of large itemsets L(2): 380
Size of set of large itemsets L(3): 910
Size of set of large itemsets L(4): 633
Size of set of large itemsets L(5): 105
Size of set of large itemsets L(6): 1

Best rules found:
1. biscuits=t frozen foods=t fruit=t total=high 788
       ==> bread and cake=t 723
   <conf:(0.92)> lift:(1.27) lev:(0.03) conv:(3.35)

2. baking needs=t biscuits=t fruit=t total=high 760
       ==> bread and cake=t 696
   <conf:(0.92)> lift:(1.27) lev:(0.03) conv:(3.28)
```

Dòng `Minimum support: 0.15 (694 instances)` cho biết sau 17 vòng hạ ngưỡng, thuật toán dừng ở mức `0.15`, tương ứng `694` trên `4,627` giao dịch. Ở luật số 1, có `788` giỏ hàng thỏa vế trái và `723` giỏ trong số đó có thêm `bread and cake`. Như vậy `Confidence = 723 / 788 ≈ 0.9175` (WEKA làm tròn thành `0.92`) và `Support` của cả luật là `723 / 4,627 ≈ 0.1563`. Chỉ số `Lift = 1.27` cho biết tỷ lệ mua `bread and cake` trong nhóm thỏa vế trái cao hơn khoảng `27%` so với tỷ lệ mua chung của mặt hàng này. Giá trị `Lift > 1` phản ánh mối liên hệ cùng chiều trong dữ liệu, nhưng chưa đủ để kết luận quan hệ nhân quả.

Khi so với kết quả `mlxtend` ở Mục 3.4.2 của giáo trình, bốn chỉ số `Support`, `Confidence`, `Lift` và `Leverage` khớp tới từng chữ số, riêng `Conviction` có chênh nhẹ. WEKA in `conv:(3.35)` và `conv:(3.28)` cho hai luật trên, còn `mlxtend` tính ra `3.40` và `3.33`. Hai con số khác nhau vì hai công cụ dùng công thức tính `Conviction` khác nhau, không phải do lỗi chạy sai.

### Lưu ý khi lọc và giải thích luật

Nếu phần lớn luật tìm được đều có vế phải là một mặt hàng quá phổ biến, hãy đổi `metricType` sang `Lift` hoặc lọc lại theo `Lift` kèm số giao dịch hỗ trợ. Không giảm `upperBoundMinSupport` để loại mặt hàng phổ biến, vì tham số này chỉ là điểm bắt đầu của quá trình hạ ngưỡng chứ không phải ngưỡng chặn trên của từng mặt hàng. Ngoài ra, các luật chứa `total=high` gắn với giỏ hàng có tổng tiền cao. Tổng tiền chỉ biết khi khách thanh toán nên cần cân nhắc trước khi dùng thuộc tính này để gợi ý mua hàng.

## Chạy lại bằng FPGrowth

Sau `Apriori`, người học nhấn `Choose` trong khung `Associator`, chọn `FPGrowth`, đặt bộ tham số tương đương rồi nhấn `Start`. Hai thuật toán cùng tìm tập mục phổ biến nên danh sách luật mạnh về cơ bản giống nhau, chỉ khác ở tốc độ chạy. Trên tập Supermarket có hơn `4,600` giao dịch, chênh lệch thời gian chưa lớn, nhưng trên tập dữ liệu hàng trăm nghìn giao dịch thì `FPGrowth` nhanh hơn rõ rệt. Lưu ý tên và giá trị mặc định của các tham số trong `FPGrowth` khác với `Apriori`, nên cần chỉnh khớp nhau trước khi so sánh.

## Xử lý cột số với FilteredAssociator

Theo Mục 3.2.3 của giáo trình, các thuộc tính số cần được chia khoảng rời rạc trước khi tìm luật kết hợp. Trong WEKA, bộ điều phối `FilteredAssociator` giúp ghép tự động bước chia khoảng với bước tìm luật:

- Bước 1. Trong thẻ `Associate`, nhấn `Choose` và chọn `FilteredAssociator`.
- Bước 2. Nhấp vào dòng chữ `FilteredAssociator` để mở hộp thoại tham số.
- Bước 3. Ở dòng `filter`, chọn `Discretize` (`filters > unsupervised > attribute > Discretize`) để chia các cột số thành từng khoảng rời rạc.
- Bước 4. Ở dòng `associator`, chọn `Apriori`. Lưu ý `FPGrowth` trong WEKA đòi hỏi mọi cột đầu vào đều ở dạng nhị phân và phải chỉ định giá trị dương. Trong khi đó, `Discretize` nhiều khoảng tạo ra cột phân loại nhiều giá trị nên ghép với `Apriori` thuận tiện hơn.
- Bước 5. Đặt các ngưỡng tìm luật như trước rồi nhấn `Start`. Chương trình sẽ rời rạc hóa dữ liệu rồi sinh các luật định lượng có dạng `tuổi ∈ [20; 30) AND thu_nhập ∈ [20; 40) → mua = Có`.

Người học cũng có thể chạy trước bộ lọc `Discretize` ngay ở thẻ `Preprocess` (xem [01-su-dung-weka.md](01-su-dung-weka.md)), sau đó sang thẻ `Associate` chạy `Apriori`. Cách làm tương đương bằng Python với `pandas` được trình bày ở Mục 3.4.4 của giáo trình.

## Lỗi thường gặp riêng ở thẻ Associate

Ngoài các lỗi chung của WEKA đã nêu trong [01-su-dung-weka.md](01-su-dung-weka.md) (như trường hợp dữ liệu còn cột số nên không bấm `Start` được), thẻ `Associate` thường gặp ba tình huống sau:

- Đặt ngưỡng `Support` quá thấp làm `Apriori` chạy rất lâu hoặc hết bộ nhớ: cần tăng `lowerBoundMinSupport`, đổi sang `FPGrowth` hoặc thử trên tập mẫu nhỏ trước.
- Giữ `metricType = Confidence` nhưng đặt `minMetric` quá cao (ví dụ `0.95`) khiến không có luật nào đạt ngưỡng: hạ dần `minMetric` theo từng nấc.
- Hầu hết luật thu được đều có vế phải là mặt hàng phổ biến: đổi `metricType` sang `Lift`. Sau đó chỉnh `minMetric` lớn hơn `1.0` và kiểm tra kèm số giao dịch hỗ trợ.

*Bảng 1. So sánh WEKA và Python (`mlxtend`) khi khai phá luật kết hợp*

| Tiêu chí | WEKA Explorer | Python (`mlxtend`) |
|---|---|---|
| Cách thao tác | Giao diện đồ họa | Viết mã lập trình |
| Mức độ làm quen ban đầu | Dễ bắt đầu | Cần biết Python và `pandas` |
| Thuật toán hỗ trợ | `Apriori`, `FPGrowth` | `apriori`, `fpgrowth` |
| Xử lý cột định lượng | `FilteredAssociator` kèm `Discretize` | `pandas.cut` hoặc `qcut`, sau đó `get_dummies` |
| Lọc lại kết quả và ghép vào hệ thống lớn | Hạn chế, hợp với khảo sát nhanh | Thuận tiện trên `DataFrame`, dễ đưa vào ứng dụng |

Bảng B.3 ở Phụ lục B của giáo trình đối chiếu chi tiết tên các lớp thuật toán tương ứng giữa hai công cụ.

Sản phẩm nộp gồm hai tệp văn bản *Associator output* lưu bằng `Save result buffer` (cho `Apriori` và `FPGrowth`). Đính kèm một trang nhận xét về năm luật rõ ý nghĩa thực tế nhất và giải thích lý do chọn chỉ số ở `metricType`.
