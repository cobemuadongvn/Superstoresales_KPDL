# Superstore Sales Data Mining & Analysis

Dự án này thực hiện khai phá dữ liệu (Data Mining) và phân tích sâu về hoạt động kinh doanh của một chuỗi cửa hàng bán lẻ (Superstore). Sử dụng các kỹ thuật học máy (Machine Learning) và phân tích thống kê để đưa ra các dự báo và đề xuất kinh doanh tối ưu.

## Tính năng chính

Dự án bao gồm 7 giai đoạn phân tích chính:

1.  **Tiền xử lý dữ liệu (Data Preprocessing):** Làm sạch dữ liệu, xử lý giá trị thiếu, phát hiện ngoại lai (Outliers) và kỹ thuật đặc trưng (Feature Engineering).
2.  **Phân tích mô tả (Descriptive Analysis):** Trực quan hóa doanh thu, lợi nhuận theo thời gian, khu vực và danh mục sản phẩm.
3.  **Phân lớp (Classification):** Dự đoán đơn hàng có lợi nhuận hay không bằng các mô hình Logistic Regression, Decision Tree, Random Forest và XGBoost.
4.  **Hồi quy (Regression):** Dự đoán giá trị lợi nhuận cụ thể cho từng đơn hàng.
5.  **Phân cụm (Clustering):** Phân khúc khách hàng dựa trên hành vi mua sắm bằng thuật toán K-Means.
6.  **Khai phá luật kết hợp (Association Rule Mining):** Phân tích giỏ hàng (Market Basket Analysis) để tìm các sản phẩm thường được mua cùng nhau.
7.  **Phát hiện bất thường (Anomaly Detection):** Sử dụng Isolation Forest và LOF để tìm các đơn hàng có dấu hiệu bất thường (lỗ lớn, chiết khấu quá cao).
8.  **Dự báo chuỗi thời gian (Time Series Forecasting):** Dự báo doanh thu tương lai bằng mô hình ARIMA và mạng nơ-ron LSTM.

## Công nghệ sử dụng

- **Ngôn ngữ:** Python
- **Thư viện chính:**
    - Phân tích dữ liệu: `pandas`, `numpy`
    - Trực quan hóa: `matplotlib`, `seaborn`
    - Học máy: `scikit-learn`, `xgboost`
    - Học sâu: `tensorflow`, `keras`
    - Thống kê & Chuỗi thời gian: `statsmodels`
    - Khai phá luật kết hợp: `mlxtend`

## Kết quả nổi bật

- **Mô hình tốt nhất:** XGBoost đạt độ chính xác (Accuracy) lên đến **94.7%** trong việc phân loại đơn hàng có lợi nhuận.
- **Dự báo:** Mô hình LSTM cho kết quả dự báo doanh thu tốt hơn ARIMA, nắm bắt tốt xu hướng mùa vụ.
- **Insights:**
    - Nhóm khách hàng giá trị cao (Cluster 1) mang lại lợi nhuận ổn định.
    - Các đơn hàng bất thường chủ yếu do chính sách chiết khấu (Discount) vượt quá 50%.
    - Danh mục **Technology** mang lại biên lợi nhuận cao nhất.

## Hướng dẫn sử dụng

### 1. Cài đặt môi trường
Đảm bảo bạn đã cài đặt Python. Cài đặt các thư viện cần thiết bằng lệnh:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost tensorflow statsmodels mlxtend
```

### 2. Chuẩn bị dữ liệu
Đặt file dữ liệu `Superstore.csv` vào cùng thư mục với file script hoặc cập nhật đường dẫn `url` trong file `.py`.

### 3. Chạy chương trình
```bash
python "superstoresales_diễm.py"
```

## Đề xuất kinh doanh

- Tập trung mở rộng các danh mục sản phẩm có biên lợi nhuận cao như Technology.
- Tối ưu hóa chính sách chiết khấu, tránh các mức giảm giá >50% gây lỗ lớn.
- Phát triển chương trình khách hàng thân thiết tập trung vào cụm khách hàng giá trị cao.
- Sử dụng dự báo chuỗi thời gian để lập kế hoạch tồn kho cho các tháng cao điểm cuối năm.

---
**Tác giả:** Diễm
**Dự án:** Khai phá dữ liệu Superstore Sales
