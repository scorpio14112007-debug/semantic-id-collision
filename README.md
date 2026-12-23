# Lựa chọn chiến lược xử lý va chạm Semantic ID bằng học máy dựa trên các đặc trưng nội dung và hành vi: Liệu có thể vượt trội hơn chiến lược cố định tốt nhất?

Tên tiếng Anh: Machine Learning-Based Selection of Collision Resolution Strategies for Semantic IDs Using Content and Behavioral Features: Can It Outperform the Best Fixed Strategy?

Tác giả: Đoàn Ngọc Huyền Trân, Đại học Kinh tế TP. Hồ Chí Minh (UEH)

## Bài toán
Mỗi sản phẩm được biểu diễn bằng một chuỗi mã rời rạc (Semantic ID). Nhiều sản phẩm có thể trùng mã (va chạm). Đề tài giữ nguyên bộ tạo mã, chỉ nghiên cứu cách gán hậu tố để phân biệt các sản phẩm trùng.

Năm chiến lược: ngẫu nhiên, theo độ phổ biến, theo nội dung, theo hành vi, kết hợp. Đối chứng: không xử lý, ZCR.

## Cấu trúc thư mục
- `notebooks/`: toàn bộ mã nguồn, kèm kết quả đã chạy
- `results/`: bảng kết quả chính
- `data/`: nguồn dữ liệu (không lưu tệp dữ liệu trong kho)
- `requirements.txt`: các thư viện cần dùng

## Cách chạy
1. Mở tệp trong `notebooks/` bằng Google Colab.
2. Chọn Runtime → Change runtime type → T4 GPU (bật bộ xử lý đồ họa).
3. Cho phép kết nối Google Drive (nơi lưu dữ liệu và mô hình).
4. Chạy lần lượt từ trên xuống, từ bước 0 đến bước G.

Dữ liệu được tải tự động. Bước H là phân tích bổ sung sau khi đã mở tập kiểm tra; một số ô ở đây cần các mô hình đã lưu trên Drive.

## Cấu hình thực chạy
- Dữ liệu: Amazon Beauty 2014 (5-core): 22.363 người dùng, 12.101 sản phẩm, 198.502 tương tác
- Chia theo thời gian 70/15/15
- Bộ tạo mã: RQ-KMeans, 4 tầng, 256 mã mỗi tầng
- Mô hình gợi ý: T5 kiểu TIGER, 5 hạt giống ngẫu nhiên, tối đa 20.000 bước, kiểm tra mỗi 500 bước, dừng sớm sau 4 lần không cải thiện

## Kết quả chính
- 390 nhóm va chạm, chiếm 7,11% sản phẩm.
- Tương đồng nội dung và hành vi tương quan yếu (Spearman 0,226; khoảng tin cậy 95%: 0,130 đến 0,319).
- Bộ chọn thích ứng không tốt hơn chiến lược cố định tốt nhất (theo nội dung): chênh ItemNDCG@10 là -0,00007 (khoảng tin cậy 95%: -0,00064 đến 0,00058).
- Chỉ có 32 nhóm đủ nhãn (yêu cầu 100), nên RQ2 và RQ3 chỉ mang tính thăm dò.

Bảng đầy đủ: `results/post_hoc/table9.csv`.

## Thư mục kết quả
- `results/main/`: kết quả của các bước chính (RQ1, RQ2, RQ3). `rq2_cv_table.csv` là khả năng dự đoán; `test_results_table.csv` là kết quả trên tập kiểm tra.
- `results/post_hoc/`: phân tích bổ sung, làm sau khi đã mở tập kiểm tra.
- `results/frozen/`: cấu hình, lựa chọn chiến lược và phép gán hậu tố đã chốt.

Lưu ý: `results/main/test_results_table.csv`, `test_exploratory.csv` và ô G.6 của notebook được tạo trước khi sửa một mô hình lưu lỗi (chiến lược theo hành vi, hạt giống 4), nên còn số cũ 0,00922. Số đúng là 0,01145, trong `results/post_hoc/table9.csv`.
