# 02. Shop (Danh sách sản phẩm)

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Điều hướng](#2-dieu-huong)
- [3. Chức năng](#3-chuc-nang)
- [4. Sắp xếp](#4-sap-xep)
- [5. Tìm kiếm](#5-tim-kiem)
- [6. Test cases](#6-test-cases)
- [7. Lưu ý](#7-luu-y)

## 1. Giới thiệu
Trang **Shop** hiển thị toàn bộ khoá học dạng lưới. Mỗi sản phẩm gồm: ảnh, tên,
giá, nhãn khuyến mãi và nút **Add to cart**.

## 2. Điều hướng
- DEV: `https://e-commerce-dev.hoctest.com/shop/`
- Production: `https://e-commerce.hoctest.com/shop/`

## 3. Chức năng
- Hiển thị danh sách sản phẩm (DEV: 11, Production: 10).
- Nút **Add to cart**: thêm sản phẩm vào giỏ hàng.
- Nhãn **Sale!**: sản phẩm đang giảm giá.
- Giá khuyến mãi đi kèm giá gốc (gạch ngang).
- Phân trang nếu sản phẩm vượt quá số lượng 1 trang.

## 4. Sắp xếp
Dropdown sắp xếp gồm các lựa chọn:
1. Default sorting
2. Sort by popularity
3. Sort by average rating
4. Sort by latest
5. Sort by price: low to high
6. Sort by price: high to low

## 5. Tìm kiếm
- Ô tìm kiếm `Search for:` nằm ở header.
- Tìm theo tên sản phẩm hoặc từ khoá liên quan.

## 6. Test cases
1. Mở trang Shop, kiểm tra số lượng sản phẩm hiển thị.
2. Sắp xếp theo giá tăng dần, kiểm tra thứ tự giá đúng.
3. Thêm 1 sản phẩm vào giỏ, kiểm tra biểu tượng giỏ tăng số lượng.
4. Tìm kiếm "Playwright", kiểm tra kết quả liên quan.

## 7. Lưu ý
- Số lượng sản phẩm khác nhau giữa DEV và Production.
- Giá sản phẩm hiển thị theo đơn vị USD ($).
