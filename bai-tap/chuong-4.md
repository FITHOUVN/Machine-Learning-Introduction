# Chương 4: Phân lớp dữ liệu

> Tệp này thuộc Sách bài tập của học phần *Nhập môn Khai phá dữ liệu và Máy học*. Các dẫn chiếu dạng "Mục x.y" đều trỏ về mục tương ứng trong giáo trình.

## B. Bài tập tự luận và tính toán thủ công

Trình bày rõ từng bước lập luận và tính toán. Người học có thể dùng máy tính cầm tay hoặc Python để kiểm tra lại đáp số cuối.

**Bài B.1. Tính entropy và độ lợi thông tin (Information Gain)**

Cho tập dữ liệu 14 ngày ở Bảng B.1 với cột nhãn `Chơi tennis` gồm `9` ngày `Có` và `5` ngày `Không`. Khi chia theo thuộc tính `Thời tiết`, số lượng mẫu ở ba nhánh như sau:

- Nhánh `Nắng` (`5` ngày): `2` ngày `Có`, `3` ngày `Không`.
- Nhánh `Mưa` (`5` ngày): `3` ngày `Có`, `2` ngày `Không`.
- Nhánh `Râm` (`4` ngày): `4` ngày `Có`, `0` ngày `Không` (nhánh thuần nhất).

Thực hiện các yêu cầu sau:

- (a) Tính entropy của tập gốc gồm 14 ngày.
- (b) Tính entropy của từng nhóm con sau khi chia theo `Thời tiết`.
- (c) Tính độ lợi thông tin (*Information Gain*) của thuộc tính `Thời tiết`.
- (d) Biết thuộc tính `Gió` (`Mạnh` / `Yếu`) có độ lợi thông tin bằng `0.048`, thuộc tính nào giữa `Thời tiết` và `Gió` sẽ được chọn chia trước? Vì sao?

*Bảng B.1. Dữ liệu thời tiết 14 ngày dùng cho Bài B.1 và Bài B.2*

| Ngày | Thời tiết | Nhiệt độ | Độ ẩm | Gió | Chơi tennis |
|---|---|---|---|---|---|
| N1 | Nắng | Nóng | Cao | Yếu | Không |
| N2 | Nắng | Nóng | Cao | Mạnh | Không |
| N3 | Râm | Nóng | Cao | Yếu | Có |
| N4 | Mưa | Dịu | Cao | Yếu | Có |
| N5 | Mưa | Mát | Vừa | Yếu | Có |
| N6 | Mưa | Mát | Vừa | Mạnh | Không |
| N7 | Râm | Mát | Vừa | Mạnh | Có |
| N8 | Nắng | Dịu | Cao | Yếu | Không |
| N9 | Nắng | Mát | Vừa | Yếu | Có |
| N10 | Mưa | Dịu | Vừa | Yếu | Có |
| N11 | Nắng | Dịu | Vừa | Mạnh | Có |
| N12 | Râm | Dịu | Cao | Mạnh | Có |
| N13 | Râm | Nóng | Vừa | Yếu | Có |
| N14 | Mưa | Dịu | Cao | Mạnh | Không |

**Bài B.2. Xây dựng cây quyết định bằng thuật toán ID3**

Dùng cả bốn đặc trưng rời rạc (`Thời tiết`, `Nhiệt độ`, `Độ ẩm`, `Gió`) trong Bảng B.1 để xây dựng cây quyết định:

- (a) Thực hiện thuật toán ID3 (Mục 4.2.3) cho đến khi cây dừng. Lưu ý cả 4 ngày ở nhánh `Râm` đều nhận nhãn `Có` nên nhánh này trở thành nút lá ngay, chỉ cần chia tiếp hai nhánh `Nắng` và `Mưa` với ba đặc trưng còn lại.
- (b) Phác họa sơ đồ cây quyết định hoàn chỉnh.
- (c) Viết các luật phân lớp dạng `NẾU ... THÌ ...` ứng với từng đường đi từ gốc đến lá.
- (d) Cây thu được có bao nhiêu tầng? Kết quả của cây này có dễ giải thích cho người không chuyên về máy học không?

**Bài B.3. Naive Bayes và làm trơn Laplace**

Cho tập dữ liệu 8 sinh viên với hai đặc trưng (`đi học` đầy đủ: `Có`/`Không`; làm `bài tập`: `Có`/`Không`) và nhãn kết quả (`đạt` môn: `Có`/`Không`):

- `SV1`: `đi học = Có`, `bài tập = Có` → `đạt = Có`
- `SV2`: `đi học = Có`, `bài tập = Có` → `đạt = Có`
- `SV3`: `đi học = Có`, `bài tập = Không` → `đạt = Có`
- `SV4`: `đi học = Không`, `bài tập = Có` → `đạt = Có`
- `SV5`: `đi học = Có`, `bài tập = Không` → `đạt = Không`
- `SV6`: `đi học = Không`, `bài tập = Không` → `đạt = Không`
- `SV7`: `đi học = Không`, `bài tập = Không` → `đạt = Không`
- `SV8`: `đi học = Không`, `bài tập = Không` → `đạt = Không`

Thực hiện các yêu cầu sau:

- (a) Tính xác suất tiên nghiệm $P(\text{đạt} = \text{Có})$ và $P(\text{đạt} = \text{Không})$.
- (b) Tính các xác suất có điều kiện $P(\text{đi học} \mid \text{đạt})$ và $P(\text{bài tập} \mid \text{đạt})$ cho cả hai lớp.
- (c) Phân lớp một sinh viên mới có `đi học = Có`, `bài tập = Không`. Trình bày rõ phép tính và kết luận lớp dự đoán.
- (d) Trong tập dữ liệu này có xác suất điều kiện nào bằng `0` không? Hãy áp dụng làm trơn Laplace (với số mức giá trị $k = 2$) để tính lại câu (c).

**Bài B.4. Phân lớp KNN và vai trò của chuẩn hóa**

Cho hồ sơ 6 khách hàng của một ngân hàng với hai đặc trưng (`tuổi` tính theo năm, `dư nợ` thẻ tín dụng tính theo nghìn đồng) và nhãn `rủi ro` (`Cao` hoặc `Thấp`):

- `KH1`: `tuổi = 58`, `dư nợ = 29,500` → `rủi ro = Thấp`
- `KH2`: `tuổi = 50`, `dư nợ = 31,000` → `rủi ro = Thấp`
- `KH3`: `tuổi = 20`, `dư nợ = 32,500` → `rủi ro = Thấp`
- `KH4`: `tuổi = 29`, `dư nợ = 45,000` → `rủi ro = Cao`
- `KH5`: `tuổi = 31`, `dư nợ = 50,000` → `rủi ro = Cao`
- `KH6`: `tuổi = 36`, `dư nợ = 150,000` → `rủi ro = Cao`

Xét khách hàng mới `X` có `tuổi = 30` và `dư nợ = 30,000`:

- (a) Trên dữ liệu chưa chuẩn hóa, tính khoảng cách Euclidean từ `X` đến từng khách hàng đã có. Ở mỗi cặp, tính tỷ lệ đóng góp (theo phần trăm) của cột `tuổi` trong bình phương khoảng cách.
- (b) Với `k = 3`, ba láng giềng gần `X` nhất là ai và `X` được gán nhãn nào? Việc không chuẩn hóa gây ra vấn đề gì?
- (c) Chuẩn hóa Min-Max về đoạn `[0, 1]` dựa trên giá trị nhỏ nhất và lớn nhất của 6 khách hàng đã có, rồi áp dụng cùng phép biến đổi đó cho `X`. Tính lại 6 khoảng cách và phân lớp `X` với `k = 3`.
- (d) So sánh câu (b) và câu (c): ba láng giềng gần nhất và nhãn dự đoán có thay đổi không? Vì sao chỉ cần nhìn biên độ hai cột là biết trước đặc trưng nào lấn át khoảng cách?

*Gợi ý:* Biên độ cột `tuổi` là `38` năm, còn biên độ cột `dư nợ` là `120,500` nghìn đồng (gấp khoảng `3,171` lần). Cả danh sách ba láng giềng gần nhất lẫn nhãn dự đoán của `X` đều thay đổi sau khi chuẩn hóa. Có thể kiểm tra lại đáp số bằng `MinMaxScaler` và `KNeighborsClassifier` của `scikit-learn`.

**Bài B.5. Hai cách biểu quyết trong Random Forest**

Một mô hình Random Forest gồm 5 cây quyết định đang phân lớp nhị phân (`Lớp A` và `Lớp B`) cho một mẫu mới. Kết quả của từng cây như sau:

- Cây 1: `Lớp A` (xác suất `0.80`)
- Cây 2: `Lớp B` (xác suất `0.60`)
- Cây 3: `Lớp A` (xác suất `0.70`)
- Cây 4: `Lớp A` (xác suất `0.55`)
- Cây 5: `Lớp B` (xác suất `0.90`)

Quy ước: con số đi kèm mỗi cây là xác suất của chính lớp mà cây đó dự đoán. Vì bài toán chỉ có hai lớp nên xác suất của lớp còn lại bằng `1` trừ đi giá trị đó (ví dụ ở Cây 2 thì $P(\text{Lớp A}) = 0.40$).

- (a) Theo biểu quyết đa số đơn thuần, mẫu mới thuộc lớp nào?
- (b) Theo biểu quyết trung bình xác suất của cả 5 cây, mẫu mới thuộc lớp nào?
- (c) Hai cách biểu quyết có cho cùng kết quả trên ví dụ này không? Giải thích nguyên nhân.
- (d) Nếu tăng số cây từ 5 lên 100 cây, dự đoán của rừng có ổn định hơn không? Vì sao?

## C. Bài thực hành trên máy

Hai bài dưới đây đánh số nối tiếp Thực hành 4.1 và 4.2 đã in trong giáo trình (mã đối chiếu của phần Luyện tập cuối Chương 4 đặt tại [`ma/thuc-hanh-chuong-4.py`](ma/thuc-hanh-chuong-4.py)).

**Thực hành 4.3. Random Forest và mức độ quan trọng của đặc trưng**

Sử dụng tập dữ liệu *Breast Cancer Wisconsin* (`sklearn.datasets.load_breast_cancer`, gồm `569` mẫu, `30` đặc trưng số và `2` lớp lành tính / ác tính):

- (a) Nạp dữ liệu và chia `70%` tập huấn luyện, `30%` tập kiểm tra với `stratify=y` và `random_state=42`.
- (b) Huấn luyện `RandomForestClassifier(n_estimators=100, random_state=42)` trên tập huấn luyện, sau đó in `Accuracy` và ma trận nhầm lẫn trên tập kiểm tra.
- (c) In và vẽ biểu đồ 5 đặc trưng đứng đầu theo `feature_importances_`. Nhận xét mối liên hệ giữa các đặc trưng này (như kích thước, chu vi, độ lõm tế bào) với bài toán chẩn đoán khối u.
- (d) Thử thay đổi tham số `max_features` qua các mức `1`, `5`, `'sqrt'` và `30`. So sánh `Accuracy` và giải thích vai trò của việc chọn ngẫu nhiên tập con đặc trưng tại mỗi nút chia.

**Thực hành 4.4. Ảnh hưởng của tham số `k` trong KNN**

Sử dụng tập dữ liệu *Wine* (`sklearn.datasets.load_wine`, gồm `178` mẫu, `13` đặc trưng số và `3` lớp):

- (a) Nạp dữ liệu và chia `70%` tập huấn luyện, `30%` tập kiểm tra với `stratify=y`, `random_state=42`. Giữ riêng tập kiểm tra. Đặt `StandardScaler` và `KNeighborsClassifier` vào một `Pipeline` để bộ chuẩn hóa chỉ học tham số trên phần huấn luyện của từng vòng.
- (b) Trên tập huấn luyện, dùng `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` thử lần lượt `k` trong dãy `1, 3, 5, 7, 9, 15, 25, 50`. Ghi lại `Accuracy` trung bình và độ lệch chuẩn qua 5 phần kiểm định.
- (c) Vẽ đồ thị `Accuracy` kiểm chứng chéo theo `k` kèm độ lệch chuẩn.
- (d) Chọn `k` tốt nhất theo điểm kiểm chứng chéo, khớp lại `Pipeline` trên toàn bộ tập huấn luyện và đánh giá một lần trên tập kiểm tra. Không dùng tập kiểm tra để chọn `k`.
- (e) Nhận xét hiện tượng xảy ra khi `k` quá nhỏ và khi `k` quá lớn, liên hệ với nội dung ở Mục 4.2.1 của giáo trình.

Sản phẩm nộp cho Mục C gồm một tệp Jupyter Notebook chạy lại được từ đầu đến cuối, có ghi rõ phiên bản Python và các thư viện. Mỗi bài trình bày thành phần riêng theo đúng mục `(a), (b), ...` kèm hình vẽ và ghi chú nhận xét dài `300` đến `500` từ.
