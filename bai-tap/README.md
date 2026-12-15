# Sách bài tập: Nhập môn Khai phá dữ liệu và Máy học

Thư mục này là Sách bài tập đi kèm giáo trình *Nhập môn Khai phá dữ liệu và Máy học* (Khoa Công nghệ thông tin, Trường Đại học Mở Hà Nội, mã học phần `7E1015.22`).

## Quan hệ với giáo trình

Cuối mỗi chương trong giáo trình có mục **Luyện tập** gồm ba phần:

| Phần trong sách | Nội dung |
|---|---|
| A. Câu hỏi ôn tập lý thuyết | Các câu hỏi củng cố kiến thức, in đầy đủ trong sách |
| B. Thực hành | Một bài làm trên máy tính, kèm bảng kết quả đối chiếu |
| C. Dự án | Một chặng của dự án xuyên suốt sáu chương |

Thư mục `bai-tap/` tập hợp các bài rèn luyện thêm cho từng chương, gồm bài tập tính toán thủ công và bài thực hành mở rộng trên máy. Mỗi bài đều giữ đủ gợi ý và phần kết quả đối chiếu tương ứng. Người học nên đọc lý thuyết, hoàn thành phần A và phần B trong giáo trình trước, sau đó mở tệp chương tương ứng tại đây để luyện thêm.

## Mục lục

| Tệp | Chương | Bài tính toán thủ công | Bài trên máy |
|---|---|---|---|
| [chuong-1.md](chuong-1.md) | 1. Tổng quan về khai phá dữ liệu và máy học | B.1 – B.4 | – |
| [chuong-2.md](chuong-2.md) | 2. Tiền xử lý dữ liệu | B.1 – B.4 | Thực hành 2.1 |
| [chuong-3.md](chuong-3.md) | 3. Khai phá luật kết hợp | B.1 – B.4 | Thực hành 3.2 |
| [chuong-4.md](chuong-4.md) | 4. Phân lớp dữ liệu | B.1 – B.5 | Thực hành 4.3, 4.4 |
| [chuong-5.md](chuong-5.md) | 5. Phân cụm dữ liệu | B.1 – B.10 | – |
| [chuong-6.md](chuong-6.md) | 6. Đánh giá và xây dựng mô hình | B.1 – B.3 | Thực hành 6.2, 6.3, 6.4 |

Toàn bộ sách bài tập có 37 bài, gồm 30 bài tự luận tính toán thủ công và 7 bài lập trình trên máy.

## Quy ước đánh số

Các bài tập được đánh số theo hai dãy riêng:

- Bài tính toán thủ công đánh số `B.1`, `B.2`, … trong từng chương. Giáo trình gọi trực tiếp theo số hiệu này, ví dụ *"Bài B.4 trong Sách bài tập"* ở Chương 2.
- Bài thực hành trên máy đánh số nối tiếp chuỗi `Thực hành x.y` đã in trong giáo trình. Chẳng hạn, Chương 4 đã có Thực hành 4.1 và 4.2 trong sách nên ở đây tiếp tục từ 4.3 đến 4.4. Chương 6 đã có Thực hành 6.1 trong sách nên ở đây đánh số từ 6.2 đến 6.4. Chương 1 và Chương 5 không có thêm bài trên máy ngoài bài đã in trong sách.

Bảng dữ liệu 14 ngày của Bài B.1 và Bài B.2 ở Chương 4 được gọi là *Bảng B.1* ngay trong tệp `chuong-4.md`.

## Phân biệt thư mục `ma/` và `bai-tap/ma/`

Kho học phần có hai thư mục mã nguồn phục vụ hai việc khác nhau:

- Thư mục `ma/` ở gốc kho chứa 5 tệp Jupyter Notebook của năm mục thực hành trong thân chương (Mục 2.7, 3.4, 4.4, 5.4 và 6.4).
- Thư mục `bai-tap/ma/` chứa 6 tệp Python tái lập các con số trong bảng kết quả đối chiếu thuộc phần *B. Thực hành* cuối mỗi chương.

| Tệp | Chương | Nguồn dữ liệu | Thư viện cần thêm |
|---|---|---|---|
| [ma/thuc-hanh-chuong-1.py](ma/thuc-hanh-chuong-1.py) | Chương 1 | `datasets/raw/dmml_hoatdong_sinhvien.csv` | – |
| [ma/thuc-hanh-chuong-2.py](ma/thuc-hanh-chuong-2.py) | Chương 2 | `datasets/raw/dmml_hoatdong_sinhvien.csv` | `imbalanced-learn` |
| [ma/thuc-hanh-chuong-3.py](ma/thuc-hanh-chuong-3.py) | Chương 3 | dữ liệu tự sinh với hạt giống `2026` | `mlxtend` |
| [ma/thuc-hanh-chuong-4.py](ma/thuc-hanh-chuong-4.py) | Chương 4 | `datasets/raw/dmml_sinhvien.csv` | – |
| [ma/thuc-hanh-chuong-5.py](ma/thuc-hanh-chuong-5.py) | Chương 5 | `sklearn.datasets.load_wine` | – |
| [ma/thuc-hanh-chuong-6.py](ma/thuc-hanh-chuong-6.py) | Chương 6 | `sklearn.datasets.load_digits` | `imbalanced-learn` |

Chạy từng tệp từ thư mục gốc của kho bằng lệnh:

```bash
python bai-tap/ma/thuc-hanh-chuong-1.py
```

Các con số đối chiếu được tính trên `scikit-learn 1.9.0`, `pandas` từ `2.2.3` trở lên, `NumPy` từ `2.3.5` trở lên, `mlxtend 0.25.0` và `imbalanced-learn 0.14.2`. Nếu dùng phiên bản thư viện khác, kết quả có thể lệch nhẹ ở chữ số thập phân cuối. Cả hai thư mục `ma/` và `bai-tap/ma/` đều không chứa lời giải cho các bài tập tự làm.
