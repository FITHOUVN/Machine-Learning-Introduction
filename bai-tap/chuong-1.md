# Chương 1: Tổng quan về khai phá dữ liệu và máy học

> Tệp này thuộc Sách bài tập của học phần *Nhập môn Khai phá dữ liệu và Máy học*. Các dẫn chiếu dạng "Mục x.y" đều trỏ về mục tương ứng trong giáo trình.

## B. Bài tập tự luận và tính toán thủ công

Trình bày rõ từng bước lập luận và tính toán. Người học có thể dùng máy tính cầm tay hoặc Python để kiểm tra lại đáp số cuối.

**Bài B.1. Nhận diện loại bài toán**

Cho năm tình huống thực tế sau:

- (a) Dự đoán giá thuê căn hộ tại Hà Nội dựa trên diện tích, vị trí, số phòng ngủ và năm xây dựng.
- (b) Chia khách hàng của một sàn thương mại điện tử thành các nhóm có hành vi mua sắm giống nhau để gửi khuyến mãi phù hợp.
- (c) Tìm các cặp sản phẩm thường được mua cùng nhau trên một trang bán lẻ trực tuyến.
- (d) Phát hiện các giao dịch chuyển khoản bất thường trong hệ thống ngân hàng.
- (e) Dự đoán một sinh viên có hoàn thành học kỳ hay không dựa trên dữ liệu học tập trong sáu tuần đầu.

Với mỗi tình huống trên, hãy trả lời:

- Bài toán thuộc nhóm nào trong năm nhóm đã học (phân lớp, hồi quy, phân cụm, khai phá luật kết hợp, phát hiện bất thường)?
- Đây là bài toán mô tả hay dự đoán? Bài toán dùng học có giám sát hay học không giám sát?
- Đầu vào và đầu ra cụ thể là gì?

**Bài B.2. Phân tích thách thức trong bài toán thực tế**

Một công ty bán lẻ trực tuyến muốn xây dựng hệ thống gợi ý sản phẩm dựa trên lịch sử mua hàng. Hệ thống hiện có khoảng `200,000` khách hàng đăng ký, hơn `50,000` sản phẩm và dữ liệu giao dịch lưu trong ba năm gần đây. Hãy phân tích các vấn đề sau:

- (a) Cần thu thập những nguồn dữ liệu nào? Dữ liệu chính thuộc dạng có cấu trúc, bán cấu trúc hay phi cấu trúc?
- (b) Dữ liệu tương tác mua hàng có bị mất cân bằng không? Nếu có, sự chênh lệch số mẫu nằm ở những nhóm nào?
- (c) Khả năng giải thích kết quả của mô hình có quan trọng trong bài toán gợi ý này không? Vì sao?
- (d) Cần áp dụng những biện pháp nào để bảo vệ quyền riêng tư của khách hàng?
- (e) Mô hình sau khi đưa vào sử dụng có cần cập nhật định kỳ không? Hãy giải thích dựa trên hiện tượng trôi dữ liệu (*data drift*) và trôi khái niệm (*concept drift*).

**Bài B.3. Tính entropy và áp dụng định lý Bayes**

Một lớp của Khoa Công nghệ thông tin có `100` sinh viên, gồm `65` sinh viên hoàn thành môn học và `35` sinh viên không hoàn thành. Khi xét thêm đặc trưng *"đăng nhập hệ thống học trực tuyến dưới 5 lần mỗi tuần trong nửa kỳ đầu"*, người ta đếm được `28` trong số `35` sinh viên không hoàn thành có đặc trưng này. Ở nhóm `65` sinh viên hoàn thành, có `13` người mang đặc trưng này.

- (a) Tính entropy của tập `100` sinh viên theo trạng thái hoàn thành môn học. Trình bày từng bước tính.
- (b) Xét một sinh viên có tần suất đăng nhập dưới 5 lần mỗi tuần như trên. Hãy tính xác suất toàn phần rồi áp dụng định lý Bayes để tìm xác suất sinh viên đó không hoàn thành môn học.
- (c) So sánh xác suất hậu nghiệm vừa tính với xác suất tiên nghiệm (tỷ lệ không hoàn thành chung của cả lớp). Thông tin về tần suất đăng nhập đã làm thay đổi mức ước lượng rủi ro theo hướng nào?

**Bài B.4. Làm việc với ma trận và khoảng cách**

Một siêu thị khảo sát bốn khách hàng thân thiết theo ba cột đặc trưng. Cột 1 là số lần mua hàng trong tháng, cột 2 là tổng chi tiêu trong tháng (triệu đồng) và cột 3 là số mặt hàng khác nhau đã mua:

- `KH-1`: `(8, 5, 12)`
- `KH-2`: `(3, 2, 6)`
- `KH-3`: `(10, 7, 15)`
- `KH-4`: `(2, 1, 4)`

Hãy thực hiện các yêu cầu sau:

- (a) Viết bộ dữ liệu dưới dạng ma trận $X$ và ghi rõ kích thước của ma trận. Nêu ý nghĩa của từng hàng và từng cột.
- (b) Tính khoảng cách Euclidean từ `KH-1` đến từng khách hàng còn lại. Sắp xếp ba khách hàng này theo thứ tự từ gần `KH-1` nhất đến xa nhất.
- (c) Tính khoảng cách Manhattan từ `KH-1` đến từng khách hàng còn lại, rồi so sánh thứ tự sắp xếp với câu (b).
- (d) Tính giá trị trung bình của từng cột trên cả bốn khách hàng. Theo khoảng cách Euclidean, khách hàng nào gần với điểm trung bình này nhất?
- (e) Ba cột trên có đơn vị đo khác nhau (số lần mua, triệu đồng, số mặt hàng). Sự khác nhau về thang đo này ảnh hưởng thế nào đến phép tính khoảng cách? Tham khảo lại Mục 1.4.4 của giáo trình.

## C. Bài thực hành trên máy

Bài thực hành trên máy của Chương 1 đã được in đầy đủ tại **Mục 1.7 (phần B. Thực hành)** của giáo trình (mã đối chiếu tại [`ma/thuc-hanh-chuong-1.py`](ma/thuc-hanh-chuong-1.py)). Sách bài tập không có thêm bài trên máy cho chương này.
