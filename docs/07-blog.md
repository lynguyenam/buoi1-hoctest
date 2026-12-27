# 07. Blog

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Điều hướng](#2-dieu-huong)
- [3. Chức năng](#3-chuc-nang)
- [4. Chi tiết bài viết](#4-chi-tiet-bai-viet)
- [5. Test cases](#5-test-cases)
- [6. Lưu ý](#6-luu-y)

## 1. Giới thiệu
Trang **Blog** chứa các bài viết, tin tức liên quan đến QA & Testing.

## 2. Điều hướng
- `https://e-commerce.hoctest.com/blog/`

## 3. Chức năng
- Hiển thị danh sách bài viết mới nhất.
- Phân trang bài viết.
- Tìm kiếm bài viết.
- Sidebar (nếu có): bài viết gần đây, danh mục.

## 4. Chi tiết bài viết
- Mở bài viết để xem nội dung đầy đủ.
- Hiển thị tiêu đề, ngày đăng, nội dung.
- Hiển thị tác giả và danh mục bài viết.

## 5. Test cases
1. Mở trang Blog, kiểm tra danh sách bài viết.
2. Nhấn vào 1 bài viết, kiểm tra nội dung hiển thị.
3. Kiểm tra phân trang hoạt động (nếu có).
4. Kiểm tra tiêu đề bài viết khớp với link.
5. Kiểm tra nút "Read more" (nếu có) mở đúng bài viết.
6. Tìm kiếm từ khoá, kiểm tra kết quả trả về.

## 6. Lưu ý
- Nội dung blog thay đổi thường xuyên.
- Ưu tiên kiểm tra cấu trúc, không phụ thuộc nội dung cụ thể.
- Dùng selector ổn định (class/slug) thay vì vị trí.
- Đảm bảo các link bài viết không bị lỗi 404.
