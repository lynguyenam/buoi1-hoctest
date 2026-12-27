# AGENTS.md — E-Commerce (Khoá học QA & Testing)

## 1. Tổng quan
Website thương mại điện tử bán các **khoá học QA & Testing** (ISTQB, Playwright, API automation, ...).
- Nền tảng: **WordPress + WooCommerce** (theme Botiga).
- Mục đích repo: viết **automation test** bằng **Playwright + TypeScript**.

## 2. Cấu trúc thư mục
```
A-q-agent/
├── AGENTS.md
├── docs/              # 7 tài liệu module (xem mục 4)
├── qa-skills/         # kỹ năng agent: agents/skills/<skill>/SKILL.md
└── test-cases/        # chứa test cases
```

## 3. Môi trường
| Môi trường | URL |
|---|---|
| DEV | https://e-commerce-dev.hoctest.com/ |
| Production | https://e-commerce.hoctest.com/ |

## 4. Mục lục tài liệu
| # | Module | Mô tả | File |
|---|---|---|---|
| 1 | Tổng quan | Kiến trúc, công nghệ, môi trường | [docs/01-tong-quan.md](docs/01-tong-quan.md) |
| 2 | Shop | Danh sách sản phẩm, sắp xếp, tìm kiếm | [docs/02-shop.md](docs/02-shop.md) |
| 3 | Danh mục sản phẩm | Chứng chỉ, Playwright, Công cụ | [docs/03-danh-muc.md](docs/03-danh-muc.md) |
| 4 | Chi tiết sản phẩm | Trang sản phẩm, giá, thêm giỏ hàng | [docs/04-chi-tiet-san-pham.md](docs/04-chi-tiet-san-pham.md) |
| 5 | Giỏ hàng & Thanh toán | Cart, checkout | [docs/05-gio-hang-thanh-toan.md](docs/05-gio-hang-thanh-toan.md) |
| 6 | Tài khoản | Đăng nhập, đăng ký, My Account | [docs/06-tai-khoan.md](docs/06-tai-khoan.md) |
| 7 | Blog | Bài viết, điều hướng blog | [docs/07-blog.md](docs/07-blog.md) |

## 5. Quy ước
- Mỗi file docs có **Mục lục** ở đầu; test case viết theo **Mô tả → Bước → Kỳ vọng**, dùng **DEV** khi chạy test.
