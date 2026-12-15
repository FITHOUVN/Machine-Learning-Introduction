# Mã nguồn các mục thực hành

Thư mục này chứa 5 tệp Jupyter Notebook đi kèm năm mục thực hành của giáo trình *Nhập môn Khai phá dữ liệu và Máy học*. Học phần mang mã `7E1015.22`, giảng dạy tại Khoa Công nghệ thông tin, Trường Đại học Mở Hà Nội.

Trong sách, các đoạn mã được trình bày ngắn gọn để làm rõ ý chính của thuật toán. Năm notebook dưới đây chứa bản mã đầy đủ từ khâu nạp thư viện, xử lý dữ liệu đến vẽ biểu đồ và in kết quả. Mỗi chỗ rút gọn mã trong sách đều ghi rõ tên tệp notebook tương ứng tại đây.

| Tệp | Mục | Nội dung chính |
|---|---|---|
| [muc-2-7-tien-xu-ly.ipynb](muc-2-7-tien-xu-ly.ipynb) | 2.7 | Làm sạch, tích hợp, biến đổi, rút gọn chiều, chia tập và cân bằng nhãn |
| [muc-3-4-luat-ket-hop.ipynb](muc-3-4-luat-ket-hop.ipynb) | 3.4 | Apriori và FP-Growth trên `supermarket.arff`, rời rạc hóa dữ liệu số |
| [muc-4-4-phan-lop.ipynb](muc-4-4-phan-lop.ipynb) | 4.4 | Sáu thuật toán phân lớp trên tập Iris, kiểm chứng chéo 10 phần |
| [muc-5-4-phan-cum.ipynb](muc-5-4-phan-cum.ipynb) | 5.4 | K-means, Agglomerative, GMM, DBSCAN; chọn số cụm bằng Silhouette và DBI |
| [muc-6-4-danh-gia.ipynb](muc-6-4-danh-gia.ipynb) | 6.4 | Đánh giá mô hình, phát hiện quá khớp, cắt tỉa, chính quy hóa, tối ưu tham số và đóng gói API |

## Cách chạy

Các ô mã trong mỗi notebook cần chạy lần lượt từ trên xuống dưới vì ô sau dùng lại biến của ô trước. Nếu chạy lẻ một ô ở giữa, chương trình sẽ báo lỗi thiếu biến.

Mọi đường dẫn dữ liệu trong notebook đều tính từ thư mục gốc của kho. Vì vậy, cần mở cửa sổ dòng lệnh tại thư mục gốc rồi mới khởi động Jupyter:

```bash
git clone https://github.com/FITHOUVN/Machine-Learning-Introduction.git
cd Machine-Learning-Introduction
python -m pip install "scikit-learn==1.9.0" "imbalanced-learn==0.14.2" "mlxtend==0.25.0" "pandas>=2.2.3" "numpy>=2.3.5"   # xem thêm Phụ lục B
jupyter notebook ma/
```

Riêng hai ô mã cuối của `muc-6-4-danh-gia.ipynb` dùng để mở máy chủ Flask và gửi yêu cầu gọi thử. Hai đoạn mã này cần chạy trên hai cửa sổ dòng lệnh riêng. Nếu chạy trực tiếp ô máy chủ ngay trong notebook, phiên làm việc sẽ đứng chờ và không chạy tiếp sang ô sau.

## Đối chiếu kết quả

Ngay dưới mỗi ô mã trong notebook đều có phần **Đối chiếu kết quả** khớp với giáo trình. Nếu máy cá nhân cho số hơi khác ở chữ số thập phân cuối, nguyên nhân thường do khác phiên bản thư viện (xem mục *Môi trường phần mềm* tại [`README.md`](../README.md)).

## Lưu ý về bài tập

Thư mục này chỉ chứa mã của năm mục thực hành trong thân chương. Lời giải cho phần *Luyện tập* cuối chương và trong Sách bài tập không đặt tại đây để người học tự thực hiện.
