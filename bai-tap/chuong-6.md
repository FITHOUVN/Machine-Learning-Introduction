# Chương 6: Đánh giá và xây dựng mô hình

> Tệp này thuộc Sách bài tập của học phần *Nhập môn Khai phá dữ liệu và Máy học*. Các dẫn chiếu dạng "Mục x.y" đều trỏ về mục tương ứng trong giáo trình.

## B. Bài tập tự luận và tính toán thủ công

Trình bày rõ từng bước lập luận và tính toán. Người học có thể dùng máy tính cầm tay hoặc Python để kiểm tra lại đáp số cuối.

**Bài B.1. Đánh giá bộ lọc thư rác**

Một công ty vận hành mô hình lọc thư rác (*spam*) và thống kê kết quả trên `10,000` email nhận được trong tháng:

- Thực tế có `9,000` email hợp lệ và `1,000` email rác.
- Mô hình phát hiện đúng `850` email rác và bỏ lọt `150` email rác.
- Mô hình chặn nhầm `200` email hợp lệ vào mục thư rác.

Thực hiện các yêu cầu sau (coi thư rác là lớp dương):

- (a) Lập ma trận nhầm lẫn và tính `Accuracy`, `Precision`, `Recall`, `F1`.
- (b) Trong bối cảnh lọc email công việc, chỉ số nào quan trọng nhất? Vì sao?
- (c) Nên chỉnh ngưỡng xác suất theo hướng nào để tăng chỉ số ưu tiên ở câu (b), và phải chấp nhận đánh đổi điều gì?
- (d) Giả sử mỗi email công việc bị chặn nhầm gây thiệt hại `500,000` đồng và mỗi email rác lọt qua gây tốn kém `10,000` đồng. Hãy tính tổng thiệt hại của mô hình hiện tại.

**Bài B.2. Chẩn đoán quá khớp và thiếu khớp**

Một sinh viên huấn luyện ba cây quyết định trên tập dữ liệu `500` mẫu và ghi nhận kết quả:

- Mô hình 1 (độ sâu `3`): `Accuracy` tập huấn luyện `75%`, `Accuracy` tập kiểm tra `73%`.
- Mô hình 2 (độ sâu `7`): `Accuracy` tập huấn luyện `92%`, `Accuracy` tập kiểm tra `89%`.
- Mô hình 3 (độ sâu `20`): `Accuracy` tập huấn luyện `100%`, `Accuracy` tập kiểm tra `70%`.

Hãy trả lời các câu hỏi sau:

- (a) Nhận xét tình trạng của từng mô hình (thiếu khớp, vừa phải hay quá khớp) dựa vào số liệu trên.
- (b) Đề xuất cách điều chỉnh cho Mô hình 1 và Mô hình 3.
- (c) Nếu cần chọn một mô hình để đưa vào sử dụng, nên chọn mô hình nào? Vì sao?
- (d) Phác họa hình dáng dự kiến của đường cong học tập (*learning curve*) cho từng mô hình.

**Bài B.3. Chọn ngưỡng quyết định cho bài toán sàng lọc y tế**

Một mô hình dự đoán xác suất ung thư phổi cho kết quả tại ba mức ngưỡng như sau:

- Ngưỡng `0.3`: `Sensitivity = 0.95`, `Specificity = 0.60`.
- Ngưỡng `0.5`: `Sensitivity = 0.85`, `Specificity = 0.80`.
- Ngưỡng `0.7`: `Sensitivity = 0.70`, `Specificity = 0.95`.

Thực hiện các yêu cầu sau:

- (a) Tính tọa độ $(\text{FPR}, \text{TPR})$ với $\text{FPR} = 1 - \text{Specificity}$ và biểu diễn 3 điểm này lên hệ trục ROC.
- (b) Khi khám sàng lọc diện rộng trong cộng đồng, nên chọn ngưỡng nào? Vì sao?
- (c) Khi chẩn đoán xác nhận (cần tránh báo nhầm người khỏe mạnh là có bệnh), nên chọn ngưỡng nào?
- (d) Nếu chi phí xét nghiệm xác nhận rất cao mà ngân sách bệnh viện hạn hẹp, bệnh viện nên chọn ngưỡng nào?

## C. Bài thực hành trên máy

Ba bài dưới đây đánh số nối tiếp Thực hành 6.1 đã in trong giáo trình (mã đối chiếu của bài cuối Chương 6 đặt tại [`ma/thuc-hanh-chuong-6.py`](ma/thuc-hanh-chuong-6.py)). Lưu ý chung: tập kiểm tra tách ra ở đầu bài chỉ được dùng đúng một lần sau khi đã chốt mô hình và ngưỡng quyết định.

**Thực hành 6.2. Tìm siêu tham số với Grid Search và Random Search**

Sử dụng tập dữ liệu *Breast Cancer Wisconsin* (`sklearn.datasets.load_breast_cancer`), chia `70%` tập huấn luyện và `30%` tập kiểm tra với `stratify=y` và `random_state=42`. Toàn bộ bước dò tham số chỉ thực hiện trên tập huấn luyện:

- (a) Tạo `Pipeline` gồm `StandardScaler` và một mô hình phân lớp đã học (cây quyết định, KNN hoặc hồi quy logistic).
- (b) Khai báo lưới gồm `2` đến `3` siêu tham số, mỗi siêu tham số có `4` đến `5` giá trị.
- (c) Chạy `GridSearchCV` với kiểm chứng chéo 5 phần. Báo cáo tổ hợp tốt nhất, điểm cao nhất và tổng số lần khớp mô hình.
- (d) Khai báo các phân phối tương ứng cho `RandomizedSearchCV` và chạy với `N = 50` tổ hợp. So sánh với Grid Search về thời gian chạy và điểm số, sau đó đánh giá mô hình đã chốt một lần trên tập kiểm tra.
- (e) Nếu lưới có đúng 2 siêu tham số, hãy vẽ biểu đồ nhiệt (*heatmap*) điểm kiểm chứng chéo. Biểu đồ này cho biết thêm điều gì so với việc chỉ in ra một tổ hợp tốt nhất?

**Thực hành 6.3. Đóng gói mô hình thành dịch vụ REST API**

Dùng lại `Pipeline` tốt nhất từ Thực hành 6.2 để xây dựng dịch vụ dự đoán theo mẫu Phần 6.4.G của giáo trình:

- (a) Lưu toàn bộ `Pipeline` ra tệp bằng `joblib` với tên tệp có ghi số phiên bản.
- (b) Viết tệp Flask `app.py` có đường dẫn `/predict` nhận dữ liệu JSON và trả về nhãn dự đoán kèm xác suất.
- (c) Khởi động máy chủ và viết mã Python dùng thư viện `requests` gửi thử một mẫu hợp lệ tới `/predict`.
- (d) Viết thêm các ca kiểm thử dữ liệu không hợp lệ (thiếu cột hoặc sai kiểu số) để xác nhận dịch vụ trả mã lỗi HTTP `400` rõ ràng.
- (e) Bổ sung đường dẫn `/health` trả về trạng thái sẵn sàng của máy chủ và phiên bản mô hình.

**Thực hành 6.4. Chính quy hóa L1, L2 và tìm siêu tham số bằng Optuna**

Bài này giúp quan sát sự khác nhau giữa phạt L1 và L2 qua số lượng hệ số khác `0` còn lại. Người học cũng so sánh một lượt tìm tham số tự động bằng `Optuna` với các cấu hình đặt sẵn. Dữ liệu dùng bộ *Breast Cancer Wisconsin* (`569` mẫu, `30` đặc trưng số), gán lớp dương là ác tính `y = (target == 0).astype(int)` theo đúng quy ước ở Mục 6.4 của giáo trình.

Chuẩn bị: kiểm tra thư viện bằng lệnh `python -c "import optuna"`; nếu chưa có thì cài bằng `python -m pip install optuna`. Nếu máy thực hành không cài thêm được thư viện, hãy làm câu (e) bằng `RandomizedSearchCV` (Mục 6.3.1) với cùng không gian tham số và 40 tổ hợp, đồng thời ghi rõ trong báo cáo.

- (a) Chia `70%` tập huấn luyện và `30%` tập kiểm tra với `stratify=y`, `random_state=42`. Giữ riêng tập kiểm tra để dùng đúng một lần ở cuối câu (f). Mọi bước kiểm chứng chéo đều dùng `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`.
- (b) Tạo `Pipeline` gồm `StandardScaler` và `LogisticRegression`. Theo Mục 6.4, đặt `l1_ratio = 0.0` cho L2 thuần và `l1_ratio = 1.0` cho L1 thuần (bản L1 cần `solver='saga'` và `max_iter=5000`, `random_state=42`).
- (c) Thử `C` lần lượt ở sáu mức `0.001; 0.01; 0.1; 1; 10; 100` cho cả L2 và L1. Lập bảng `Accuracy` kiểm chứng chéo trên tập huấn luyện kèm số hệ số khác `0` trên 30, rồi vẽ đồ thị `Accuracy` theo `C` (trục hoành thang logarit) của hai dạng phạt trên cùng một hình.
- (d) Từ bảng số liệu, cho biết dạng phạt nào không bao giờ đưa hệ số về `0`? Ở mức `C` nào thì L1 giữ dưới 15 đặc trưng mà `Accuracy` vẫn trên `0.95`? Tại `C = 0.001`, L1 còn bao nhiêu hệ số khác `0` và `Accuracy` bằng bao nhiêu? Hãy so con số đó với tỷ lệ lớp đa số trong tập huấn luyện để kết luận đây là quá khớp hay thiếu khớp.
- (e) Dùng `Optuna` với `TPESampler(seed=42)` trong `40` lượt thử (`n_trials=40`), chấm điểm theo `F1`. Tìm đồng thời `l1_ratio` liên tục trên đoạn `[0; 1]` và `C` trên đoạn `[0.001; 100]` theo thang logarit (`log=True` trong `suggest_float`). Báo cáo tổ hợp và điểm `F1` tốt nhất.
- (f) So sánh điểm `F1` của `Optuna` với ba cấu hình cố định tại `C = 1` gồm L2, ElasticNet (`l1_ratio = 0.5`) và L1. Nếu `Optuna` không vượt được cấu hình cố định thì rút ra nhận xét gì cho bài toán này? Cuối cùng, khớp lại cấu hình đã chọn trên toàn bộ tập huấn luyện và đánh giá một lần trên tập kiểm tra.

### Kết quả đối chiếu Thực hành 6.4

Với `scikit-learn 1.9.0` và `Optuna 4.9.0`, tập huấn luyện có `398` mẫu (tỷ lệ ác tính `0.3719`), tập kiểm tra có `171` mẫu:

- Câu (c), chính quy hóa L2: giữ đủ `30` hệ số khác `0` ở mọi giá trị `C`, đạt `Accuracy` kiểm chứng chéo lần lượt là `0.8667; 0.9521; 0.9698; 0.9824; 0.9623; 0.9547`.
- Câu (c) và (d), chính quy hóa L1: đạt `Accuracy` lần lượt là `0.6282; 0.6810; 0.9622; 0.9698; 0.9623; 0.9572`, ứng với số hệ số khác `0` là `0; 2; 7; 15; 26; 30`. Tại `C = 0.001`, cả 30 hệ số của L1 đều bằng `0` nên mô hình luôn dự đoán lớp đa số. Mức `Accuracy = 0.6282` khớp với tỷ lệ lớp đa số `250 / 398 ≈ 0.6281`, cho thấy mô hình bị thiếu khớp do phạt quá mạnh. Hai số này chỉ lệch ở chữ số thứ tư vì 5 phần chia không bằng nhau chẵn.
- Câu (e) và (f): tại `C = 1`, điểm `F1` kiểm chứng chéo là `0.9757` (L2), `0.9622` (ElasticNet `l1_ratio = 0.5`) và `0.9592` (L1). Sau 40 lượt thử, `Optuna` chọn `l1_ratio ≈ 0.113` và `C ≈ 0.718` với `F1 = 0.9755`, tức không vượt cấu hình L2 tại `C = 1` (`RandomizedSearchCV` 40 tổ hợp cũng đạt `0.9755`). Khi đánh giá trên tập kiểm tra, cấu hình của `Optuna` giữ `28` trên `30` hệ số và đạt `F1 = 0.9677`, còn L2 tại `C = 1` đạt `F1 = 0.9600`.

Sản phẩm nộp cho Mục C gồm một tệp Jupyter Notebook chạy lại được từ đầu đến cuối (kèm tệp `app.py` cho Thực hành 6.3). Đính kèm đủ các bảng số liệu, biểu đồ và phần nhận xét dài `300` đến `500` từ cho mỗi bài.
