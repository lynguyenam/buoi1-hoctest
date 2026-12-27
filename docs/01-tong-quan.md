# 01. Tổng quan dự án

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Công nghệ](#2-cong-nghe)
- [3. Môi trường](#3-moi-truong)
- [4. Cấu trúc dữ liệu](#4-cau-truc-du-lieu)
- [5. Sơ đồ điều hướng](#5-so-do-dieu-huong)
- [6. Test cases](#6-test-cases)
- [7. Lưu ý](#7-luu-y)

## 1. Giới thiệu
Website thương mại điện tử bán các **khoá học QA & Testing**, bao gồm các chứng chỉ
ISTQB (Foundation, Test Manager, CTAL-TAE, AI Testing, ...), khoá Playwright,
API automation, Regular Expression cho Tester, ...

- Có 2 môi trường: **DEV** và **Production**.
- Repo dùng để viết automation test (Playwright + TypeScript).

## 2. Công nghệ
- **WordPress + WooCommerce**: nền tảng & giỏ hàng.
- **Theme Botiga** (aThemes): giao diện.
- Sản phẩm là **khoá học** (dạng sản phẩm đơn giản).

## 3. Môi trường
| Môi trường | URL | Mục đích |
|---|---|---|
| DEV | https://e-commerce-dev.hoctest.com/ | Chạy test |
| Production | https://e-commerce.hoctest.com/ | Đối chiếu |

## 4. Cấu trúc dữ liệu
- **Sản phẩm (product)**: tên, slug, giá, giá khuyến mãi, danh mục.
- **Danh mục (product-category)**: `chung-chi`, `playwright`, `cong-cu`.
- **Trang**: Shop, Blog, My Account, Cart, Checkout.

## 5. Sơ đồ điều hướng
- Menu chính: Shop | Blog | Chứng chỉ | Playwright | Công cụ | My Account.
- "Chứng chỉ", "Playwright", "Công cụ" trỏ tới các danh mục sản phẩm.

## 6. Test cases
1. Kiểm tra tiêu đề trang và logo hiển thị đúng.
2. Kiểm tra menu điều hướng đầy đủ 6 mục.
3. Kiểm tra footer hiển thị "Proudly powered by Botiga".

## 7. Lưu ý
- DEV có 11 sản phẩm, Production có 10 sản phẩm.
- Không thanh toán thật; dùng dữ liệu ảo khi test.
