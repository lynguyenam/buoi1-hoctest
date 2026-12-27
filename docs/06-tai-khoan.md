# 06. Tài khoản (My Account)

## Mục lục
- [1. Giới thiệu](#1-gioi-thieu)
- [2. Điều hướng](#2-dieu-huong)
- [3. Chức năng](#3-chuc-nang)
- [4. Đăng nhập và đăng ký](#4-dang-nhap-va-dang-ky)
- [5. Test cases](#5-test-cases)
- [6. Lưu ý](#6-luu-y)

## 1. Giới thiệu
Trang **My Account** quản lý đăng nhập, đăng ký và thông tin khách hàng.

## 2. Điều hướng
- `https://e-commerce.hoctest.com/my-account/`

## 3. Chức năng
- Đăng nhập bằng email + mật khẩu.
- Đăng ký tài khoản mới.
- Quên mật khẩu (lost password).
- Xem đơn hàng và địa chỉ sau khi đăng nhập.

## 4. Đăng nhập và đăng ký
- Form đăng nhập: username/email, password, nút **Login**.
- Form đăng ký: email, nút **Register**.
- Link **Lost your password?** để khôi phục mật khẩu.

## 5. Test cases
1. Đăng nhập với tài khoản hợp lệ, kiểm tra redirect.
2. Đăng nhập sai mật khẩu, kiểm tra thông báo lỗi.
3. Đăng ký email mới, kiểm tra tài khoản được tạo.
4. Đăng ký email đã tồn tại, kiểm tra thông báo lỗi.
5. Bấm "Lost your password?", kiểm tra gửi email khôi phục.
6. Đăng xuất, kiểm tra quay về trang đăng nhập.
7. Đăng nhập sai nhiều lần, kiểm tra thông báo bảo mật.

## 6. Lưu ý
- Cần tài khoản test được tạo sẵn (lưu trong biến môi trường).
- Không dùng mật khẩu thật.
- Sau khi đăng ký, email xác nhận có thể cần kiểm tra hộp thư test.
