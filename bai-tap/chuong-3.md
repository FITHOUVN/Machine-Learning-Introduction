# Chương 3: Khai phá luật kết hợp

> Tệp này thuộc Sách bài tập của học phần *Nhập môn Khai phá dữ liệu và Máy học*. Các dẫn chiếu dạng "Mục x.y" đều trỏ về mục tương ứng trong giáo trình.

## B. Bài tập tự luận và tính toán thủ công

Trình bày rõ từng bước lập luận và tính toán. Người học có thể dùng máy tính cầm tay hoặc Python để kiểm tra lại đáp số cuối.

**Bài B.1. Tính Support và Confidence**

Cho 8 giao dịch của một cửa hàng bánh ngọt:

- `T1`: `{bánh kem, trà sữa}`
- `T2`: `{bánh kem, cà phê, kem}`
- `T3`: `{trà sữa, cà phê}`
- `T4`: `{bánh kem, trà sữa, kem}`
- `T5`: `{cà phê}`
- `T6`: `{bánh kem, trà sữa, cà phê, kem}`
- `T7`: `{bánh kem, kem}`
- `T8`: `{trà sữa, kem}`

Thực hiện các yêu cầu sau:

- (a) Tính `Support` cho từng mục đơn lẻ: `bánh kem`, `trà sữa`, `cà phê`, `kem`.
- (b) Tính `Support` cho bốn cặp: `{bánh kem, trà sữa}`, `{bánh kem, kem}`, `{trà sữa, kem}`, `{cà phê, kem}`.
- (c) Tính `Confidence` cho bốn luật: `bánh kem → kem`, `kem → bánh kem`, `trà sữa → bánh kem`, `cà phê → kem`.
- (d) Với `min_support = 0.4` và `min_confidence = 0.6`, luật nào ở câu (c) là luật mạnh?

**Bài B.2. Thực hiện từng bước thuật toán Apriori**

Cho 6 giao dịch sau:

- `T1`: `{A, B, D}`
- `T2`: `{A, C, D}`
- `T3`: `{A, B, C, D}`
- `T4`: `{B, C}`
- `T5`: `{A, B, D, E}`
- `T6`: `{A, C, D, E}`

Với ngưỡng `min_support = 0.5` (tối thiểu `3` giao dịch):

- (a) Đếm `Support` để tìm tập mục phổ biến cỡ 1 ($L_1$).
- (b) Sinh tập ứng viên $C_2$ từ $L_1$, tính `Support` và xác định $L_2$.
- (c) Sinh $C_3$ từ $L_2$, dùng tính chất Apriori để loại sớm ứng viên trước khi đếm và xác định $L_3$.
- (d) Sinh các luật kết hợp từ $L_2$ và $L_3$. Với `min_confidence = 0.7`, hãy liệt kê các luật mạnh.

**Bài B.3. Xây dựng cây FP-Tree**

Dùng lại 6 giao dịch và ngưỡng `min_support = 0.5` của Bài B.2:

- (a) Lọc các mục phổ biến và sắp xếp theo thứ tự `Support` giảm dần.
- (b) Viết lại từng giao dịch sau khi đã bỏ mục không phổ biến và sắp thứ tự theo câu (a).
- (c) Phác họa cây FP-Tree qua từng bước chèn giao dịch, ghi rõ bộ đếm tại mỗi nút.
- (d) Lập bảng tiêu đề (*header table*) gồm tên mục, tổng `Support` và vị trí các nút tương ứng trên cây.
- (e) Đối chiếu tập mục phổ biến thu được với Bài B.2 xem hai thuật toán có cho cùng kết quả hay không.

**Bài B.4. Luật kết hợp định lượng**

Cho dữ liệu 7 khách hàng của một cửa hàng xe máy điện:

- `KH1`: tuổi `22`, thu nhập `10` triệu đồng, vùng `nông thôn`, mua mẫu `A`
- `KH2`: tuổi `30`, thu nhập `25` triệu đồng, vùng `thành thị`, mua mẫu `B`
- `KH3`: tuổi `45`, thu nhập `60` triệu đồng, vùng `thành thị`, mua mẫu `C`
- `KH4`: tuổi `26`, thu nhập `12` triệu đồng, vùng `nông thôn`, mua mẫu `A`
- `KH5`: tuổi `32`, thu nhập `28` triệu đồng, vùng `thành thị`, mua mẫu `B`
- `KH6`: tuổi `50`, thu nhập `70` triệu đồng, vùng `thành thị`, mua mẫu `C`
- `KH7`: tuổi `24`, thu nhập `11` triệu đồng, vùng `nông thôn`, mua mẫu `A`

Thực hiện các yêu cầu sau:

- (a) Đề xuất cách chia khoảng cho hai cột số (`tuổi`, `thu nhập`) và nêu lý do.
- (b) Biểu diễn lại mỗi khách hàng thành một giao dịch gồm các mục rời rạc.
- (c) Với `min_support = 0.3`, tìm tất cả các tập mục phổ biến.
- (d) Nêu ít nhất 3 luật định lượng có `Confidence` cao và có ý nghĩa tư vấn bán hàng cho cửa hàng.

## C. Bài thực hành trên máy

Bài dưới đây mở rộng trực tiếp Mục 3.4.2 của giáo trình (mã đối chiếu của bài cuối Chương 3 trong sách đặt tại [`ma/thuc-hanh-chuong-3.py`](ma/thuc-hanh-chuong-3.py)).

**Thực hành 3.2. Khảo sát ngưỡng và độ đo trên tập dữ liệu Supermarket** · *120 phút*

Dùng lại ma trận nhị phân `X` cỡ `(4627, 218)` đã tạo ở Bước 3 của Mục 3.4.1 trong giáo trình, giữ nguyên `max_len=6`. Ghi rõ phiên bản `mlxtend` và cấu hình máy tính để phục vụ câu (c).

- (a) Chạy `apriori` ở bốn mức `min_support`: `0.20`, `694/4627`, `0.10` và `0.05`. Ở mỗi ngưỡng, lập bảng số tập mục phổ biến theo từng cỡ, tổng số tập mục phổ biến và số luật do `association_rules` sinh ra khi lọc `metric='confidence'`, `min_threshold=0.9`. Giải thích vì sao tổng số tập mục phổ biến tăng rất nhanh khi hạ ngưỡng, và vì sao một trong bốn ngưỡng cho bảng luật rỗng (đối chiếu Lỗi 4 ở Mục 3.4.5).
- (b) Giữ ngưỡng `694/4627` và sinh luật theo hai cách: lần đầu dùng `metric='confidence'` với `min_threshold=0.9`, lần hai dùng `metric='lift'` với `min_threshold=1.2`. Lấy 10 luật dẫn đầu mỗi bảng theo đúng chỉ số đã lọc rồi so sánh xem có bao nhiêu luật trùng nhau. Nhận xét đặc điểm chung ở vế phải của 10 luật dẫn đầu theo `Confidence`. Kết hợp công thức `Lift` ở Mục 3.3.1 với `Support` nền của mặt hàng `bread and cake` (Bước 4, Mục 3.4.2) để giải thích hiện tượng này.
- (c) Đo thời gian chạy của `apriori` và `fpgrowth` tại ba ngưỡng `0.20`, `0.10` và `0.05`. Mỗi ngưỡng chạy 3 lần và lấy thời gian nhỏ nhất như ở Mục 3.4.3. Lập bảng bốn cột gồm: ngưỡng, thời gian `apriori`, thời gian `fpgrowth` và tỷ số thời gian `fpgrowth / apriori`. Nhận xét xu hướng thay đổi của tỷ số này khi hạ ngưỡng.
- (d) Viết báo cáo 2 đến 3 trang trình bày ba bảng số liệu của các câu (a) đến (c). Trong báo cáo, chọn 5 luật rõ ý nghĩa thực tế nhất kèm lý do và nêu 3 đề xuất kinh doanh dựa trên các luật đó.

### Kết quả đối chiếu

Các số liệu dưới đây được kiểm tra với `mlxtend 0.25.0` trên ma trận `(4627, 218)`, `max_len=6`:

- Câu (a), số tập mục phổ biến: ngưỡng `0.20` cho `640` tập (cỡ 1: `38`; cỡ 2: `225`; cỡ 3: `297`; cỡ 4: `78`; cỡ 5: `2`). Ngưỡng `694/4627` cho `2,073` tập (`44; 380; 910; 633; 105; 1`). Ngưỡng `0.10` cho `10,262` tập (`52; 634; 2,598; 3,950; 2,470; 558`). Ngưỡng `0.05` cho `116,707` tập (`71; 1,121; 7,573; 25,119; 42,786; 40,037`).
- Câu (a), số luật với `Confidence >= 0.9`: ngưỡng `0.20` cho `0` luật, ngưỡng `694/4627` cho `16` luật, ngưỡng `0.10` cho `438` luật và ngưỡng `0.05` cho `10,959` luật. Ở ngưỡng `0.20`, bảng luật rỗng vì không có tập mục phổ biến nào sinh được luật đạt `Confidence = 0.9`.
- Câu (b): tại ngưỡng `694/4627`, lọc `Confidence >= 0.9` cho `16` luật, còn lọc `Lift >= 1.2` cho `12,442` luật. Hai danh sách 10 luật đầu không có luật nào trùng nhau. Cả 10 luật đầu theo `Confidence` đều có vế phải là `bread and cake`, đạt `Confidence` từ `0.9051` đến `0.9175` nhưng `Lift` chỉ từ `1.2576` đến `1.2749`. Trong khi đó, 10 luật đầu theo `Lift` có `Lift` từ `1.8827` đến `1.9075` và `Confidence` từ `0.4258` đến `0.6922`. Luật đứng đầu theo `Lift` là `total=high ⇒ biscuits, frozen foods, tissues-paper prd` với `Support = 0.1604`, `Confidence = 0.4419` và `Lift = 1.9075`.
- Câu (c): thời gian cụ thể phụ thuộc từng máy nhưng xu hướng tỷ số không đổi. Trên máy tham chiếu, tỷ số thời gian `fpgrowth / apriori` giảm từ `13.6` (ngưỡng `0.20`) xuống `4.3` (ngưỡng `0.10`) và còn khoảng `1.0` (ngưỡng `0.05`). Xu hướng này khớp với nhận xét ở Mục 3.4.3 rằng lợi thế nghiêng dần về FP-Growth khi hạ ngưỡng.

Sản phẩm nộp: một tệp Jupyter Notebook chạy lại được từ đầu đến cuối và báo cáo 2 đến 3 trang theo yêu cầu câu (d).
