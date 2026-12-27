# 04. Chi tiết sản phẩm

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Điều hướng](#2-dieu-huong)
- [3. Cấu trúc trang](#3-cau-truc-trang)
- [4. Chức năng](#4-chuc-nang)
- [5. Danh sách sản phẩm](#5-danh-sach-san-pham)
- [6. Test cases](#6-test-cases)
- [7. Lưu ý](#7-luu-y)

## 1. Giới thiệu
Trang chi tiết hiển thị đầy đủ thông tin một khoá học: ảnh, tên, giá,
mô tả và nút thêm vào giỏ hàng.

## 2. Điều hướng
Cấu trúc URL: `https://e-commerce.hoctest.com/product/{slug}/`

## 3. Cấu trúc trang
- Tiêu đề sản phẩm.
- Giá hiện tại + giá gốc (nếu có khuyến mãi).
- Nút **Add to cart**.
- Mô tả chi tiết khoá học.

## 4. Chức năng
- Thêm sản phẩm vào giỏ hàng.
- Cập nhật số lượng (nếu có ô quantity).
- Hiển thị trạng thái **Sale!** khi giảm giá.

## 5. Danh sách sản phẩm
- `product/api-automation-testing-voi-playwright-typescript/`
- `product/fullstack-automation-qa-voi-playwright-typescript/`
- `product/istqb-foundation-tieng-viet/`
- `product/istqb-test-manager/`
- `product/playwright-typescript-bdd-tieng-viet/`
- `product/regular-expression-cho-tester-tieng-viet/`

## 6. Test cases
1. Mở sản phẩm, kiểm tra tiêu đề và giá hiển thị.
2. Nhấn "Add to cart", kiểm tra thông báo thành công.
3. Kiểm tra giá khuyến mãi nhỏ hơn giá gốc.

## 7. Lưu ý
- Giá hiển thị theo đơn vị USD ($).
- Giá có thể khác nhau giữa DEV và Production.
