# BÀI 3

## 1. Lý do prompt cũ thất bại

- Prompt không cung cấp **Business Rule** của hệ thống.
- AI không biết điều kiện đúng là **>= 500.000 VNĐ**.
- AI chỉ tối ưu cú pháp (refactor) mà không phát hiện lỗi logic nghiệp vụ.

## 2. Prompt nâng cao

```text
Đóng vai Senior Java Developer.

Mục tiêu: Tìm lỗi logic và Refactor mã nguồn.

Ngữ cảnh: Hệ thống TechShop có Business Rule: Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) được miễn phí vận chuyển.

Yêu cầu:
- Đối chiếu code với Business Rule.
- Chỉ ra lỗi nếu toán tử không đúng.
- Refactor theo chuẩn Clean Code.
- Loại bỏ if-else không cần thiết.
- Chỉ trả về mã nguồn Java và giải thích ngắn gọn lỗi logic.
```

## 3. Kết quả Refactor

```java
public boolean isFreeShip(Order order) {
    return order.getTotalAmount() >= 500000;
}
```