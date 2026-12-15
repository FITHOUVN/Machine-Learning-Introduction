# Chương 5: Phân cụm dữ liệu

> Tệp này thuộc Sách bài tập của học phần *Nhập môn Khai phá dữ liệu và Máy học*. Các dẫn chiếu dạng "Mục x.y" đều trỏ về mục tương ứng trong giáo trình.

## B. Bài tập tự luận và tính toán thủ công

Trình bày rõ từng bước lập luận và tính toán. Người học có thể dùng máy tính cầm tay hoặc Python để kiểm tra lại đáp số cuối.

### Nhóm 1: Phân tích tình huống

**Bài B.1. Phân nhóm khách hàng trên sàn thương mại điện tử**

Một sàn thương mại điện tử có `1,000,000` khách hàng và cần chia nhóm để xây dựng chính sách tiếp thị riêng cho từng nhóm. Hãy trình bày phương án theo các câu hỏi sau:

- (a) Nên chọn những đặc trưng hành vi nào của khách hàng?
- (b) Cần tiền xử lý và chuẩn hóa dữ liệu ra sao trước khi phân cụm?
- (c) Thuật toán nào trong Chương 5 chạy được ở quy mô 1 triệu bản ghi, và thuật toán nào không phù hợp? Giải thích lý do.
- (d) Đánh giá chất lượng các cụm thu được bằng những chỉ số nào?

**Bài B.2. Chọn thuật toán cho dữ liệu bệnh nhân tiểu đường**

Một bệnh viện có hồ sơ của `5,000` bệnh nhân tiểu đường với `12` chỉ số xét nghiệm sinh hóa. Bác sĩ muốn chia nhóm bệnh nhân để điều chỉnh phác đồ, đồng thời cần biết xác suất mỗi người thuộc nhóm *"nguy cơ biến chứng cao"* để quyết định mức can thiệp.

- (a) Thuật toán phân cụm nào trong Chương 5 phù hợp nhất với yêu cầu này? Vì sao?
- (b) Khi dùng thuật toán đó, cần lưu ý những hạn chế hoặc giả định nào?

**Bài B.3. Phát hiện giao dịch bất thường không có nhãn**

Một hệ thống ngân hàng cần sàng lọc các giao dịch đáng ngờ từ dữ liệu lịch sử chưa có nhãn *"gian lận"* hay *"hợp lệ"*. Các giao dịch hợp lệ chiếm trên `99%`, còn giao dịch gian lận rất ít và nằm rải rác, không tạo thành cụm riêng. Hãy chọn thuật toán phân cụm phù hợp và nêu cách xác định các giao dịch nghi vấn từ kết quả đầu ra.

**Bài B.4. Phân cụm văn bản biểu diễn bằng vectơ TF-IDF**

Một thư viện số có `50,000` cuốn sách cần gom nhóm tự động theo chủ đề. Mỗi cuốn sách được biểu diễn bằng một vectơ TF-IDF `5,000` chiều rất thưa (phần lớn phần tử bằng `0`).

- (a) Nên chọn độ đo khoảng cách nào cho dạng vectơ nhiều chiều và thưa này? Vì sao?
- (b) Thuật toán phân cụm nào phù hợp với quy mô `50,000` văn bản trên? Giải thích lý do.

**Bài B.5. Diễn giải chỉ số Silhouette của hai thuật toán**

Trên cùng một tập dữ liệu, chạy K-means với `k = 3` thu được `Silhouette = 0.15`. Một người khác chạy DBSCAN trên tập dữ liệu đó thu được `5` cụm cùng `30` điểm nhiễu, với `Silhouette = 0.75` (chỉ tính trên các điểm thuộc cụm). Hãy diễn giải hai con số này và giải thích vì sao chưa thể kết luận ngay rằng DBSCAN tốt hơn K-means.

### Nhóm 2: Tính toán trên tập dữ liệu nhỏ

**Bài B.6. Thực hiện từng bước thuật toán K-means**

Cho 6 điểm dữ liệu trên mặt phẳng: `A(1, 2)`, `B(2, 1)`, `C(2, 3)`, `D(8, 7)`, `E(9, 8)` và `F(7, 9)`. Áp dụng K-means với `k = 2` và hai tâm khởi tạo tại `(1, 1)` và `(8, 8)`. Thực hiện đầy đủ các vòng lặp cho đến khi hội tụ và ghi rõ tọa độ tâm cụm sau mỗi vòng.

**Bài B.7. Thực hiện từng bước thuật toán K-medoids**

Trên cùng 6 điểm của Bài B.6, áp dụng K-medoids với hai điểm đại diện (*medoid*) ban đầu là `A` và `D`. Thực hiện trọn một vòng lặp gồm bước gán cụm và bước thử thay điểm đại diện, sau đó cho biết cặp *medoid* thu được sau vòng này.

**Bài B.8. Phân cụm phân cấp với Single linkage**

Cho 5 điểm: `P1(0, 0)`, `P2(0, 1)`, `P3(1, 0)`, `P4(3, 3)` và `P5(3, 4)`. Lập ma trận khoảng cách Euclidean ban đầu và thực hiện từng bước gộp cụm với liên kết đơn (*Single linkage*). Phác họa cây phân cấp (*dendrogram*) và cho biết các cụm thu được khi cắt cây ở độ cao bằng `2`.

**Bài B.9. So sánh Complete linkage và Average linkage**

Làm lại Bài B.8 lần lượt với liên kết đầy đủ (*Complete linkage*) và liên kết trung bình (*Average linkage*). So sánh ba cây *dendrogram* thu được và cho biết phương pháp nào tạo ra cụm chặt hơn.

**Bài B.10. Tính chỉ số Silhouette và Davies-Bouldin**

Cho kết quả chia 5 điểm thành hai cụm: `Cụm 1 = {(1, 1), (2, 1), (1, 2)}` và `Cụm 2 = {(8, 8), (9, 9)}` theo khoảng cách Euclidean:

- (a) Tính $a(x)$, $b(x)$ và hệ số Silhouette $s(x)$ cho điểm $x = (1, 1)$.
- (b) Tính Silhouette trung bình toàn cục cho cả 5 điểm.
- (c) Tính chỉ số Davies-Bouldin (DBI) của kết quả phân cụm này.
- (d) Dựa vào hai chỉ số vừa tính, nhận xét chất lượng của kết quả phân cụm trên.

## C. Bài thực hành trên máy

Bài thực hành trên máy của Chương 5 đã được in đầy đủ trong mục **Luyện tập (phần B. Thực hành)** của giáo trình (mã đối chiếu tại [`ma/thuc-hanh-chuong-5.py`](ma/thuc-hanh-chuong-5.py)). Sách bài tập không có thêm bài trên máy cho chương này.
