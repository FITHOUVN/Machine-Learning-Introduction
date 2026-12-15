# Dữ liệu và mã nguồn: Nhập môn Khai phá dữ liệu và Máy học

Kho này lưu bộ dữ liệu, mã nguồn thực hành, hướng dẫn WEKA và sách bài tập đi kèm giáo trình *Nhập môn Khai phá dữ liệu và Máy học*. Học phần mang mã `7E1015.22`, giảng dạy tại Khoa Công nghệ thông tin, Trường Đại học Mở Hà Nội.

## Cách tải và mở thư mục làm việc

Nhấn **Code → Download ZIP** trên trang GitHub, hoặc tải bằng lệnh Git:

```bash
git clone https://github.com/FITHOUVN/Machine-Learning-Introduction.git
```

Sau khi tải về, giải nén tệp (nếu tải bản ZIP) và mở cửa sổ dòng lệnh ngay tại thư mục gốc của kho. Cần giữ nguyên cấu trúc các thư mục con vì mọi đường dẫn trong sách đều tính từ thư mục gốc, chẳng hạn `pd.read_csv('datasets/raw/dmml_sinhvien.csv')`.

Khi nộp bài thực hành hoặc báo cáo dự án, người học nên ghi kèm mã commit của kho tại thời điểm chạy mã. Thông tin này giúp đối chiếu và tái lập đúng các con số đã nộp nếu kho dữ liệu có cập nhật về sau.

## Cấu trúc thư mục

```text
datasets/
  raw/     dữ liệu cho các bài thực hành lớn và dự án sáu chặng
  micro/   dữ liệu cỡ nhỏ của các ví dụ giải từng bước trong sách
  weka/    bản sao dự phòng tám tệp .arff đi kèm WEKA
ma/        Jupyter Notebook của năm mục thực hành (xem ma/README.md)
weka/      hướng dẫn thực hành trên giao diện WEKA (xem weka/README.md)
bai-tap/   Sách bài tập cuối chương và mã đối chiếu (xem bai-tap/README.md)
```

## Thư mục `datasets/raw/`: dữ liệu thực hành và dự án

| Tệp | Chỗ dùng trong sách | Kích thước |
|---|---|---|
| `dmml_sinhvien.csv` | Mục 2.4, Mục 2.7 (Phần A–E), Mục 3.4.4, bài thực hành Chương 4, Phụ lục B | 200 × 8 |
| `dmml_hoatdong_sinhvien.csv` | Dự án sáu chặng (Chương 1 đến Chương 6), bài thực hành Chương 1 và Chương 2 | 800 × 8 |
| `ung_thu_vu_wdbc.csv` | Bản dự phòng của tập Breast Cancer Wisconsin khi không có mạng | 569 × 31 |

### `dmml_sinhvien.csv`: thông tin đăng ký môn học

Tệp này mô phỏng hồ sơ đăng ký môn học của 200 sinh viên. Bộ số liệu được xây dựng để minh họa ba vấn đề tiền xử lý ở Chương 2: giá trị thiếu, ngoại lai do nhập sai và nhãn mất cân bằng.

| Cột | Kiểu | Miền giá trị | Ghi chú |
|---|---|---|---|
| `MaSV` | định danh | SV001–SV200 | không đưa vào ma trận đặc trưng |
| `Tuoi` | số thực | 5–150 | 12 giá trị thiếu; ba ngoại lai 5, 99, 150 |
| `DiemTB_HK1` | số thực | 1.52–4.00 | thang điểm 4 |
| `SoTinChi` | số nguyên | 12, 15, 18, 21, 24 | số tín chỉ đăng ký |
| `SoBuoiVangMat` | số nguyên | 0–7 | số buổi vắng mặt |
| `NganhHoc` | phân loại | CNTT, HTTT, ATTT | ngành học |
| `HinhThucDangKy` | phân loại | Truc tiep, Truc tuyen | hình thức đăng ký |
| `KetQua` | nhãn | Dat (170), Khong dat (30) | mất cân bằng tỷ lệ 85/15 |

Ba giá trị tuổi `5`, `99` và `150` là lỗi nhập liệu cố ý dùng để minh họa phương pháp IQR ở Mục 2.3.2. Sau khi loại ba dòng này, tập dữ liệu còn 197 bản ghi.

### `dmml_hoatdong_sinhvien.csv`: hoạt động học tập (dự án)

Tệp này ghi nhận hoạt động học tập của 800 sinh viên, dùng xuyên suốt dự án sáu chặng *"Hệ thống cảnh báo sớm và hỗ trợ sinh viên"*. Đây là dữ liệu tổng hợp chứ không phải hồ sơ thật, được thiết kế theo đặc điểm người học vừa làm vừa học của trường đại học mở.

| Cột | Kiểu | Miền giá trị | Ý nghĩa |
|---|---|---|---|
| `MaSV` | định danh | SV0001–SV0800 | không đưa vào ma trận đặc trưng |
| `Tuoi` | số nguyên | 3–118 | tuổi; 36 giá trị thiếu, có ngoại lai |
| `SoGioLamThem` | số nguyên | 0–480 | số giờ làm thêm mỗi tháng; 24 giá trị thiếu, có ngoại lai |
| `DiemChuyenCan` | số thực | 14–100 | điểm chuyên cần |
| `SoLanNopBai` | số nguyên | 2–95 | số lần nộp bài mỗi tháng; có ngoại lai |
| `TyLeHocTrucTuyen` | số thực | 0.264–1.000 | tỷ lệ hoạt động trực tuyến; 20 giá trị thiếu |
| `TyLeNopMuon` | số thực | 0.000–0.540 | tỷ lệ bài nộp muộn |
| `MienCuTru` | phân loại | Bac, Trung, Nam | miền cư trú |

Các giá trị tuổi `3` và `118`, số giờ làm thêm `390–480` và số lần nộp bài `95` là lỗi nhập liệu cố ý dùng cho Chặng 2. Ở chặng này, Z-score và IQR phát hiện số lượng ngoại lai khác nhau do khác cách tính ngưỡng. Người học cần giải thích sự khác nhau đó trong báo cáo.

Cột nhãn `NguyCo` của Chặng 4 chưa có sẵn trong tệp gốc. Người học tự tạo cột này theo điều kiện `DiemChuyenCan < 50` như đề bài hướng dẫn. Khi đó nhóm nguy cơ cao chiếm khoảng `27.6%`.

### `ung_thu_vu_wdbc.csv`: Breast Cancer Wisconsin

Các đoạn mã trong sách không đọc tệp CSV này mà nạp dữ liệu qua hàm `sklearn.datasets.load_breast_cancer()`. Tệp chỉ được lưu lại làm bản dự phòng cho máy thực hành không có kết nối mạng.

Tập dữ liệu có 569 mẫu và 30 đặc trưng số. Trong tệp CSV này, cột `ac_tinh` đã gán `1` là ác tính (212 ác tính, 357 lành tính), khớp với phép đổi `(target == 0).astype(int)` trong sách. Ngược lại, thuộc tính `target` gốc của `scikit-learn` gán `0` là ác tính. Nếu đối chiếu kết quả giữa hai cách nạp, cần thống nhất nhãn của lớp dương trước khi tính chỉ số.

## Thư mục `datasets/micro/`: dữ liệu các ví dụ giải từng bước

Mỗi tệp ứng với một ví dụ nhỏ được giải chi tiết trong sách. Sau khi tính toán thủ công, người học có thể đọc tệp bằng Python để kiểm tra lại đáp số.

| Tệp | Mục trong sách | Nội dung |
|---|---|---|
| `ch3_giohang_5giaodich.csv` | Mục 3.1 | 5 giao dịch siêu thị, dạng ma trận nhị phân |
| `ch3_giohang_6giaodich.csv` | Mục 3.2 | 6 giao dịch cửa hàng tạp hóa (Apriori, FP-Growth) |
| `ch4_knn_10khachhang.csv` | Mục 4.2.1 | 10 khách hàng, nhãn trả nợ đúng hạn hoặc trễ hạn |
| `ch4_nb_6email.csv` | Mục 4.2.2 | 6 email, nhãn thư rác hoặc hợp lệ |
| `ch4_dtree_10benhnhan.csv` | Mục 4.2.3 | 10 bệnh nhân, nhãn bệnh tim |
| `ch5_kmeans_6khachhang.csv` | Mục 5.2.1 | 6 khách hàng quán cà phê |
| `ch5_fcm_6nguoidung.csv` | Mục 5.2.2 | 6 người dùng ứng dụng nghe nhạc |
| `ch5_dbscan_10tram.csv` | Mục 5.2.3 | 10 trạm thu hồi xe đạp |
| `ch5_hac_5cuonsach.csv` | Mục 5.2.5 | 5 cuốn sách trong thư viện |

Hai tệp giỏ hàng của Chương 3 được biểu diễn sẵn thành ma trận nhị phân (`1` là có mua, `0` là không mua). Dạng bảng này truyền trực tiếp được vào `mlxtend`:

```python
import pandas as pd
from mlxtend.frequent_patterns import apriori

df = pd.read_csv('datasets/micro/ch3_giohang_6giaodich.csv', index_col='GiaoDich')
frequent = apriori(df.astype(bool), min_support=0.5, use_colnames=True)
```

## Thư mục `datasets/weka/`: tám tập dữ liệu đi kèm WEKA

Thư mục này lưu nguyên văn tám tệp `.arff` lấy từ kho chính thức của nhóm phát triển WEKA tại Đại học Waikato:

```text
https://git.cms.waikato.ac.nz/weka/weka/-/raw/main/trunk/wekadocs/data/<tên tệp>
```

Các tệp này vốn nằm trong thư mục `data/` sau khi cài WEKA. Bản sao tại đây giúp người học đọc tệp trực tiếp bằng Python mà không cần cài WEKA, đồng thời giữ ổn định đường dẫn của bài thực hành.

| Tệp | Chỗ dùng | Bản ghi | Thuộc tính | Số lớp |
|---|---|---|---|---|
| `iris.arff` | Chương 4, Chương 5, `weka/` | 150 | 4 | 3 |
| `weather.nominal.arff` | `weka/` | 14 | 4 | 2 |
| `supermarket.arff` | Mục 3.4, `weka/` | 4,627 | 217 | – |
| `breast-cancer.arff` | Mục 6.4, `weka/` | 286 | 9 | 2 |
| `diabetes.arff` | `weka/`, bài tập | 768 | 8 | 2 |
| `vote.arff` | `weka/` | 435 | 16 | 2 |
| `glass.arff` | `weka/`, bài tập | 214 | 9 | 7 |
| `soybean.arff` | `weka/` | 683 | 35 | 19 |

### Yêu cầu ghi nguồn dữ liệu

Các dòng chú thích ở đầu mỗi tệp `.arff` ghi rõ xuất xứ dữ liệu theo yêu cầu của người tạo. Cần giữ nguyên phần chú thích này khi sao chép hoặc trích dẫn. Riêng tệp `breast-cancer.arff` ghi rõ nguồn từ Viện Ung bướu, Trung tâm Y khoa Đại học Ljubljana (M. Zwitter và M. Soklic). Tệp `supermarket.arff` không có phần xuất xứ riêng và được chép nguyên trạng từ bộ cài WEKA.

### Hai lưu ý khi đọc tệp ARFF bằng Python

Lưu ý thứ nhất liên quan đến cách làm tròn ngưỡng `Support`. Trên tập `supermarket.arff`, WEKA in `Minimum support: 0.15 (694 instances)`. Phần mềm này lấy `0.15 × 4,627 = 694.05`, làm tròn xuống `694` rồi lọc theo số giao dịch nguyên. Ngược lại, hàm `apriori` của `mlxtend` lọc trực tiếp theo tỷ lệ nên `min_support=0.15` đòi hỏi từ `695` giao dịch trở lên. Muốn thu được kết quả khớp hẳn với WEKA, cần truyền ngưỡng dạng phân số:

```python
nguong = 694 / 4627        # KHÔNG truyền 0.15
fi = apriori(X, min_support=nguong, use_colnames=True, max_len=6)
```

Với ngưỡng `694 / 4627`, `mlxtend` cho ra đúng số tập mục phổ biến như WEKA: `L(1)=44`, `L(2)=380`, `L(3)=910`, `L(4)=633`, `L(5)=105` và `L(6)=1`. Luật đứng đầu là `biscuits + frozen foods + fruit + total=high` ⇒ `bread and cake` (`788 ⇒ 723`, Confidence `0.9175`, Lift `1.27`).

Lưu ý thứ hai nằm ở tệp `soybean.arff`. Dòng khai báo thuộc tính `crop-hist` trong tệp gốc có dư một dấu cách trước nhãn cuối (`, same-lst-sev-yrs`), nên hàm `scipy.io.arff.loadarff` báo lỗi lệch nhãn. WEKA tự bỏ qua dấu cách này nên vẫn mở bình thường. Nếu cần đọc tệp bằng Python, chỉ cần xóa dấu cách thừa đó trên bản sao cá nhân.

## Ba thư mục mã nguồn, bài tập và hướng dẫn WEKA

Thư mục [`ma/`](ma) chứa 5 tệp Jupyter Notebook chạy trọn vẹn cho năm mục thực hành trong sách (Mục 2.7, 3.4, 4.4, 5.4 và 6.4). Xem chi tiết tại [`ma/README.md`](ma/README.md).

Thư mục [`bai-tap/`](bai-tap) lưu Sách bài tập của sáu chương, gồm các bài tính toán thủ công và bài thực hành mở rộng trên máy. Thư mục con [`bai-tap/ma/`](bai-tap/ma) chứa 6 tệp Python tái lập các con số trong bảng kết quả đối chiếu ở phần Luyện tập của sách. Hai thư mục `ma/` và `bai-tap/ma/` không chứa lời giải bài tập tự làm. Xem chi tiết tại [`bai-tap/README.md`](bai-tap/README.md).

Thư mục [`weka/`](weka) hướng dẫn cách thao tác trên giao diện WEKA Explorer, cách đọc kết quả và ba bài thực hành tương ứng với Mục 3.4, Mục 4.4 và Mục 6.4. Xem chi tiết tại [`weka/README.md`](weka/README.md).

Các bộ dữ liệu chuẩn như Iris, Wine, Breast Cancer Wisconsin và Diabetes bản `scikit-learn` được nạp trực tiếp qua `sklearn.datasets.load_*`, không cần tệp ngoài.

## Môi trường phần mềm

Các con số đối chiếu trong sách được kiểm tra trên Python 3.11 cùng `scikit-learn 1.9.0`, `imbalanced-learn 0.14.2`, `pandas` từ `2.2.3` trở lên, `NumPy` từ `2.3.5` trở lên, `mlxtend 0.25.0` và `Optuna 4.9.0`. Người học nên cài thư viện trong môi trường ảo và lưu lại phiên bản bằng lệnh `python -m pip freeze > requirements-lock.txt`.

Cần dùng đúng `scikit-learn 1.9.0` khi chạy các ví dụ phạt L1 ở Chương 6 với cú pháp `LogisticRegression(l1_ratio=1.0, solver='saga')`. Ở một số bản cũ hơn, tham số `l1_ratio` bị bỏ qua khiến mô hình quay về phạt L2 và cho số liệu khác.

## Ghi chú

Tệp `dataset_dangky_monhoc.csv` ở thư mục gốc có nội dung giống hệt `datasets/raw/dmml_sinhvien.csv` và chỉ giữ lại để tương thích với các bản cũ. Khi viết mã, hãy dùng đường dẫn `datasets/raw/dmml_sinhvien.csv` như trong giáo trình.

## Giấy phép

Xem tệp [`LICENSE`](LICENSE).
