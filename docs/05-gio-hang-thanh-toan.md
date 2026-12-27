# 05. Giỏ hàng & Thanh toán

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Điều hướng](#2-dieu-huong)
- [3. Giỏ hàng](#3-gio-hang)
- [4. Thanh toán](#4-thanh-toan)
- [5. Luồng mua hàng](#5-luong-mua-hang)
- [6. Test cases](#6-test-cases)
- [7. Lưu ý](#7-luu-y)

## 1. Giới thiệu
Luồng mua hàng: **Add to cart → Cart → Checkout → Order**.

## 2. Điều hướng
- Giỏ hàng: `https://e-commerce.hoctest.com/cart/`
- Thanh toán: `https://e-commerce.hoctest.com/checkout/`

## 3. Giỏ hàng
- Hiển thị danh sách sản phẩm, số lượng, giá, tổng tiền.
- Cập nhật số lượng sản phẩm.
- Xoá sản phẩm khỏi giỏ.
- Áp mã giảm giá (coupon) nếu có.

## 4. Thanh toán
- Form thông tin thanh toán (tên, địa chỉ, email).
- Phương thức thanh toán.
- Nút **Place order** hoàn tất đơn hàng.

## 5. Luồng mua hàng
1. Từ Shop hoặc trang chi tiết, nhấn **Add to cart**.
2. Mở trang Cart, kiểm tra sản phẩm và tổng tiền.
3. Nhấn **Proceed to checkout**.
4. Điền thông tin và nhấn **Place order**.

## 6. Test cases
1. Thêm 2 sản phẩm vào giỏ, kiểm tra tổng tiền.
2. Cập nhật số lượng, kiểm tra tổng tiền tính lại.
3. Xoá sản phẩm, kiểm tra giỏ rỗng.
4. Hoàn tất thanh toán với dữ liệu ảo, kiểm tra xác nhận đơn hàng.

## 7. Lưu ý
- Không thanh toán bằng thẻ thật trong quá trình test.
- Dùng dữ liệu khách hàng ảo.
