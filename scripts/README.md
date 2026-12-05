# Scripts

Script cài đặt LEMP + WordPress trên RHEL/Rocky 9 (`dnf`/`yum`, firewalld) và vài tiện ích nhỏ.

| Script | Việc làm |
|---|---|
| [nginx.sh](nginx.sh) | Cài Nginx, mở firewall, tạo self-signed SSL + vhost `test.com` |
| [php.sh](php.sh) | Cài PHP-FPM 8.2 (repo Remi), cấu hình listen `127.0.0.1:9000` |
| [mariadb.sh](mariadb.sh) | Cài MariaDB, `mysql_secure_installation`, tạo database + user (hỏi mật khẩu khi chạy) |
| [wordpress.sh](wordpress.sh) | Tải WordPress vào `/home/www/test.com`, phân quyền, sửa `wp-config.php` |
| [all.sh](all.sh) | Gộp 4 bước trên thành một lần chạy |
| [established.sh](established.sh) | Nhập port → kiểm tra kết nối `ESTABLISHED` tới port đó |

Thứ tự chạy lẻ: `nginx.sh` → `php.sh` → `mariadb.sh` → `wordpress.sh` (hoặc chỉ `all.sh`).

> Không ghi cứng mật khẩu vào script — dùng `read -sp` hoặc biến môi trường.
