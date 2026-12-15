# Chương 2: Tiền xử lý dữ liệu

> Tệp này thuộc Sách bài tập của học phần *Nhập môn Khai phá dữ liệu và Máy học*. Các dẫn chiếu dạng "Mục x.y" đều trỏ về mục tương ứng trong giáo trình.

## B. Bài tập tự luận và tính toán thủ công

Trình bày rõ từng bước lập luận và tính toán. Người học có thể dùng máy tính cầm tay hoặc Python để kiểm tra lại đáp số cuối.

**Bài B.1. Phân tích chất lượng dữ liệu y tế**

Một khoa tim mạch cung cấp bảng hồ sơ của 8 bệnh nhân như sau:

| Mã | Họ tên | Tuổi | Giới tính | Huyết áp | Cholesterol | Bệnh tim |
|---|---|---|---|---|---|---|
| BN001 | Nguyễn A | 65 | Nam | 145 | 220 | có |
| BN002 | Trần B | 58 | Nữ | 135 | 195 | có |
| BN003 | Lê C | 42 | Nam | 120 | 180 | không |
| BN004 | Phạm D | 55 | Nam | *(thiếu)* | 210 | có |
| BN005 | Hoàng E | 350 | Nữ | 130 | 200 | không |
| BN006 | Đỗ F | 50 | Nam | 140 | *(thiếu)* | có |
| BN007 | Bùi G | 60 | Nữ | 138 | 205 | có |
| BN008 | Nguyễn A | 65 | Nam | 145 | 220 | có |

- (a) Xác định các lỗi và vấn đề về dữ liệu trong bảng trên theo các nhóm đã học ở Chương 2.
- (b) Với mỗi vấn đề, hãy đề xuất cách xử lý cụ thể (xóa dòng, điền khuyết, xử lý ngoại lai, mã hóa, bỏ cột định danh) và giải thích ngắn gọn.
- (c) Sau khi làm sạch, bảng còn bao nhiêu bản ghi? Tỷ lệ hai nhãn của cột `Bệnh tim` sau khi xử lý có cân bằng không?

**Bài B.2. Chọn kỹ thuật tiền xử lý phù hợp**

Xét năm tình huống dữ liệu dưới đây:

- (a) Cột *"loại sản phẩm"* trên sàn thương mại điện tử có `5,000` giá trị phân biệt, dùng làm đầu vào cho mô hình dự đoán doanh số.
- (b) Cột *"mức độ hài lòng"* trong phiếu khảo sát nhận năm mức: *Rất kém*, *Kém*, *Bình thường*, *Tốt*, *Rất tốt*.
- (c) Cột *"thu nhập tháng"* của khách hàng (triệu đồng) bị thiếu một số ô, phân phối lệch phải và có vài ngoại lai rất lớn.
- (d) Chuỗi *"nhịp tim"* đo liên tục từ đồng hồ thông minh có khoảng `0.5%` giá trị thiếu rải rác do mất kết nối ngắn hạn.
- (e) Tập ảnh X-quang phổi gồm `4,000` ảnh, mỗi ảnh có khoảng `100,000` điểm ảnh.

Với mỗi tình huống từ (a) đến (e), hãy chọn kỹ thuật tiền xử lý phù hợp nhất trong Chương 2 và giải thích lý do.

**Bài B.3. Phát hiện lỗi trong quy trình tiền xử lý**

Một nhóm sinh viên báo cáo quy trình chuẩn bị dữ liệu cho bài toán chấm điểm tín dụng theo 7 bước sau:

- Bước 1. Đọc toàn bộ `10,000` bản ghi từ tệp CSV.
- Bước 2. Xóa mọi bản ghi có ít nhất một ô thiếu, còn lại `8,500` bản ghi.
- Bước 3. Tính trung bình và độ lệch chuẩn của các cột số trên `8,500` bản ghi này.
- Bước 4. Chuẩn hóa Z-score toàn bộ dữ liệu bằng các tham số vừa tính ở Bước 3.
- Bước 5. Chạy `SMOTE` để nâng tỷ lệ nhãn nợ xấu từ `5%` lên `50%`.
- Bước 6. Chia dữ liệu thành `70%` tập huấn luyện và `30%` tập kiểm tra.
- Bước 7. Huấn luyện mô hình trên tập huấn luyện và đánh giá trên tập kiểm tra.

Hãy trả lời hai câu hỏi sau:

- (a) Quy trình trên mắc ít nhất ba lỗi nghiêm trọng. Hãy chỉ ra từng lỗi và giải thích vì sao lỗi đó làm sai lệch kết quả đánh giá.
- (b) Sắp xếp và viết lại quy trình đúng theo từng bước.

**Bài B.4. Tính chuẩn hóa và phát hiện ngoại lai**

Cho doanh thu tháng (triệu đồng) của 10 cửa hàng: `45, 50, 55, 60, 48, 52, 58, 65, 70, 500`.

- (a) Tính trung bình, độ lệch chuẩn và điểm Z-score cho từng cửa hàng. Theo ngưỡng $|z| > 3$, giá trị nào được xem là ngoại lai?
- (b) Sắp xếp dãy số, tìm $Q_1$, $Q_3$, $IQR$, cận dưới và cận trên để xác định ngoại lai theo phương pháp IQR. So sánh kết quả với câu (a).
- (c) Chuẩn hóa Min-Max về đoạn `[0, 1]` trên 10 giá trị gốc. Trình bày phép tính cho ba giá trị đầu tiên (`45, 50, 55`).
- (d) Chuẩn hóa Z-score cho ba giá trị đầu tiên và cho biết chúng nằm ở phía âm hay phía dương so với trung bình.
- (e) Áp dụng chặn ngưỡng (*capping*): thay giá trị `500` bằng cận trên tìm được ở câu (b). Sau đó tính lại chuẩn hóa Min-Max cho ba giá trị đầu tiên và nhận xét sự thay đổi so với câu (c).

*Gợi ý câu (a):* Theo quy ước độ lệch chuẩn tổng thể dùng thống nhất ở Mục 2.3.2 của giáo trình, với cỡ mẫu $n = 10$ thì $|z|$ không bao giờ vượt quá $\sqrt{n - 1} = 3.00$. Trên dãy số này, giá trị `500` làm độ lệch chuẩn tăng mạnh nên điểm $z$ của nó chỉ đạt khoảng `2.996`, chưa vượt ngưỡng `3`. Hãy đối chiếu với câu (b) để thấy hiện tượng tự che lấp của Z-score trên mẫu nhỏ.

## C. Bài thực hành trên máy

Bài dưới đây đánh số nối tiếp phần thực hành của Chương 2 trong sách (mã đối chiếu của bài cuối Chương 2 đặt tại [`ma/thuc-hanh-chuong-2.py`](ma/thuc-hanh-chuong-2.py)).

**Thực hành 2.1. Tiền xử lý tập dữ liệu Wine** · *90 phút*

Tải tập dữ liệu *Wine* từ `scikit-learn` (`sklearn.datasets.load_wine`). Tập dữ liệu có `178` mẫu rượu vang với `13` đặc trưng số và nhãn phân loại `3` giống nho. Thực hiện lần lượt các bước sau bằng Python:

- (a) Nạp dữ liệu và in thông tin tổng quan: số mẫu, số đặc trưng, phân bố số mẫu của ba lớp.
- (b) Kiểm tra số giá trị thiếu trên tất cả các cột.
- (c) Lập bảng trung bình, độ lệch chuẩn, giá trị nhỏ nhất và lớn nhất của 13 đặc trưng. Chỉ ra những đặc trưng có thang đo chênh lệch rõ nhất.
- (d) Dùng quy tắc IQR trên cột `proline` (đặc trưng thứ 13, chỉ số `12`) để đếm số lượng ngoại lai.
- (e) Chuẩn hóa ma trận đặc trưng bằng `StandardScaler`. Kiểm tra lại xem các cột sau chuẩn hóa đã có trung bình xấp xỉ `0` và độ lệch chuẩn xấp xỉ `1` hay chưa.
- (f) Dùng `PCA` rút gọn dữ liệu đã chuẩn hóa từ `13` chiều xuống `2` thành phần chính. Cho biết hai thành phần này giữ lại bao nhiêu phần trăm phương sai.

Sản phẩm nộp: một tệp Jupyter Notebook chạy lại được từ đầu đến cuối, tách mục rõ ràng từ `(a)` đến `(f)` và ghi rõ phiên bản Python cùng các thư viện đã dùng. Đính kèm bảng thống kê 13 đặc trưng và phần nhận xét dài `300` đến `500` từ về độ lệch thang đo cũng như tỷ lệ phương sai mà hai thành phần chính giữ lại.
