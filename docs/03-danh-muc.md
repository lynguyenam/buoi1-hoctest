# 03. Danh mục sản phẩm

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Các danh mục](#2-cac-danh-muc)
- [3. Chức năng](#3-chuc-nang)
- [4. Sản phẩm theo danh mục](#4-san-pham-theo-danh-muc)
- [5. Test cases](#5-test-cases)
- [6. Lưu ý](#6-luu-y)

## 1. Giới thiệu
Sản phẩm được nhóm theo **danh mục**, tương ứng với menu chính:
**Chứng chỉ**, **Playwright**, **Công cụ**.

## 2. Các danh mục
| Danh mục | Slug | URL |
|---|---|---|
| Chứng chỉ | chung-chi | /product-category/chung-chi/ |
| Playwright | playwright | /product-category/playwright/ |
| Công cụ | cong-cu | /product-category/cong-cu/ |

## 3. Chức năng
- Lọc sản phẩm theo danh mục.
- Hiển thị tiêu đề danh mục và danh sách sản phẩm.
- Breadcrumb điều hướng: Home > Danh mục.

## 4. Sản phẩm theo danh mục
- **Chứng chỉ**: các khoá ISTQB (Foundation, Test Manager, CTAL-TAE, AI Testing,
  CT-FT, CT-GenAI).
- **Playwright**: API automation, FullStack Automation QA, Playwright BDD.
- **Công cụ**: Regular Expression cho Tester.

## 5. Test cases
1. Mở danh mục "Chứng chỉ", kiểm tra chỉ chứa khoá ISTQB.
2. Mở danh mục "Playwright", kiểm tra chứa khoá Playwright/API.
3. Kiểm tra breadcrumb hiển thị đúng tên danh mục.

## 6. Lưu ý
- Slug không dấu: `chung-chi`, `cong-cu`.
- Một sản phẩm có thể thuộc nhiều danh mục (nếu được gán).
