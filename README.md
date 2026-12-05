## 1. Mục tiêu dự án (Objectives)
* **Bài toán:** Xây dựng mô hình học máy/thống kê để dự đoán nguy cơ đột quỵ dựa trên các chỉ số lâm sàng và nhân khẩu học của bệnh nhân.
* **Câu hỏi nghiên cứu:** Các yếu tố nguy cơ nào (như tuổi, tăng huyết áp, bệnh tim, chỉ số BMI, lượng đường trong máu) có ảnh hưởng lớn nhất đến khả năng xảy ra đột quỵ?

## 2. Mô tả dữ liệu (Dataset Description)
* **Nguồn gốc:** Sử dụng tập dữ liệu **Kaggle Stroke Prediction Dataset**.
* **Kích thước mẫu:** Gồm hàng nghìn bản ghi dữ liệu bệnh nhân với các đặc trưng đầu vào.
* **Các biến chính:** 
  * `age`: Tuổi của bệnh nhân.
  * `hypertension`: Tiền sử tăng huyết áp (0: Không, 1: Có).
  * `heart_disease`: Tiền sử bệnh tim (0: Không, 1: Có).
  * `avg_glucose_level`: Mức đường huyết trung bình trong máu.
  * `bmi`: Chỉ số khối cơ thể.
  * `stroke`: Biến mục tiêu (0: Không bị đột quỵ, 1: Có nguy cơ/bị đột quỵ).
* **Bản quyền / Cấp phép:** Dữ liệu công khai phục vụ mục đích nghiên cứu học tập trên Kaggle.

## 3. Quy trình làm việc (Workflow)
1. **Tiền xử lý dữ liệu:** Làm sạch dữ liệu, xử lý giá trị thiếu (missing values), chuẩn hóa các biến số và mã hóa biến phân loại.
2. **Phân tích khám phá (EDA):** Trực quan hóa dữ liệu, khảo sát phân phối của các biến và kiểm tra mối tương quan.
3. **Xây dựng mô hình:** Áp dụng phương pháp Hồi quy logistic nhị phân (Binary Logistic Regression) để dự đoán nguy cơ lâm sàng.
4. **Đánh giá:** Sử dụng các độ đo đánh giá mô hình (như độ chính xác, ma trận nhầm lẫn - confusion matrix, ROC-AUC) để kiểm định hiệu năng.

## 4. Hướng dẫn cài đặt & Thực thi (Setup Instructions)
* **Ngôn ngữ:** Python (hoặc R)
* **Thư viện yêu cầu:** Khai báo trong tệp `requirements.txt`:
  ```text
  pandas
  numpy
  scikit-learn
  matplotlib
  seaborn
