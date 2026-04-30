# Sai sót 1: Điều kiện so sánh giá không đúng
- Code hiện tại: PriceLessThan → chỉ lấy sản phẩm có giá NHỎ HƠN (<)
- Yêu cầu nghiệp vụ: Giá bán NHỎ HƠN HOẶC BẰNG (<=) mức giá khách nhập
- Hậu quả: Sản phẩm có giá đúng bằng maxPrice (10.000.000 VNĐ) sẽ KHÔNG xuất hiện
# Sai sót 2: Thiếu điều kiện kiểm tra tồn kho
- Code hiện tại: Không kiểm tra stockQuantity
- Yêu cầu nghiệp vụ: Chỉ lấy sản phẩm CÒN HÀNG (stockQuantity > 0)
- Hậu quả: Hiển thị cả sản phẩm đã hết hàng, gây bực bội cho người dùng
# Test Case cụ thể:
- Dữ liệu trong database:

| Tên sản phẩm | Danh mục  | Giá (VND)  | Tồn kho |
|--------------|-----------|------------|---------|
| iPhone 14    | Điện thoại | 10.000.000 | 5       |
| Samsung A53  | Điện thoại | 9.500.000  | 0       |
| Nokia 1280   | Điện thoại | 8.000.000  | 10      |