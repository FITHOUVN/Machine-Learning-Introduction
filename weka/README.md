# Hướng dẫn thực hành bằng WEKA

Thư mục này lưu bộ tài liệu hướng dẫn WEKA của học phần *Nhập môn Khai phá dữ liệu và Máy học* (Khoa Công nghệ thông tin, Trường Đại học Mở Hà Nội, mã học phần `7E1015.22`).

Phụ lục A trong giáo trình chỉ giới thiệu tổng quan và cách cài đặt WEKA. Phần thao tác chi tiết trên giao diện, cách đọc kết quả và ba bài thực hành theo chương được tách ra thư mục này. Cách bố trí này giúp cập nhật thuận tiện khi giao diện phần mềm thay đổi qua các phiên bản.

Trong thân giáo trình, các mục thực hành được viết bằng Python với `scikit-learn` và `mlxtend`. Ba bài thực hành WEKA dưới đây giải lại chính các bài toán đó bằng giao diện đồ họa, giúp người học làm việc độc lập trên WEKA và so sánh kết quả giữa hai công cụ.

## Danh mục tài liệu

| Tệp | Nội dung | Tương ứng với |
|---|---|---|
| [01-su-dung-weka.md](01-su-dung-weka.md) | Định dạng ARFF, giao diện Explorer, quy trình 5 bước, cách đọc kết quả, bộ lọc, dòng lệnh và lỗi thường gặp | Phụ lục A |
| [02-thuc-hanh-chuong-3.md](02-thuc-hanh-chuong-3.md) | Khai phá luật kết hợp trên tập `supermarket.arff` | Mục 3.4 |
| [03-thuc-hanh-chuong-4.md](03-thuc-hanh-chuong-4.md) | Phân lớp tập dữ liệu `iris.arff` với sáu thuật toán | Mục 4.4 |
| [04-thuc-hanh-chuong-6.md](04-thuc-hanh-chuong-6.md) | Đánh giá mô hình, phát hiện quá khớp, cắt tỉa và dò tham số | Mục 6.4 |
| `hinh/` | Ảnh chụp màn hình các thẻ và hộp thoại trong WEKA | – |

## Dữ liệu và chuẩn bị

Các tệp `.arff` dùng trong ba bài thực hành đều có sẵn trong thư mục `data/` sau khi cài WEKA, đồng thời có bản sao dự phòng tại [`../datasets/weka/`](../datasets/weka).

Trước khi bắt đầu, người học cài đặt WEKA theo hướng dẫn ở **Mục A.2 của giáo trình** và mở sẵn cửa sổ *WEKA GUI Chooser*.

## Quy ước đánh số

Số hiệu bảng và hình trong mỗi tệp Markdown được đánh riêng trong phạm vi tệp đó. Các dẫn chiếu có dạng *"Mục 4.4 của giáo trình"* hoặc *"Bảng B.3 của giáo trình"* đều trỏ về mục và bảng tương ứng trong sách.

## Tài liệu tham khảo

[1] Witten, I. H., Frank, E., Hall, M. A., & Pal, C. J. (2016). *Data Mining: Practical Machine Learning Tools and Techniques* (4th ed.). Morgan Kaufmann.

[2] Bouckaert, R. R., Frank, E., Hall, M., Kirkby, R., Reutemann, P., Seewald, A., & Scuse, D. (2018). *WEKA Manual for Version 3-8-3*. University of Waikato.

[3] WEKA Wiki. https://waikato.github.io/weka-wiki/

[4] Hall, M., Frank, E., Holmes, G., Pfahringer, B., Reutemann, P., & Witten, I. H. (2009). The WEKA Data Mining Software: An Update. *ACM SIGKDD Explorations*, 11(1), 10–18.

[5] Witten, I. H. *Data Mining with Weka* MOOC. https://www.futurelearn.com/courses/data-mining-with-weka
