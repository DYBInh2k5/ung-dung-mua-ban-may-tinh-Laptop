# 🚀 Hướng Dẫn Cài Đặt

## 📋 Yêu Cầu Hệ Thống

### Backend (PHP API)
- **PHP**: >= 7.4
- **MySQL**: >= 5.7
- **Apache/Nginx**: Web server
- **Composer**: Quản lý dependencies

### Frontend (Android)
- **Android Studio**: >= 4.0
- **Android SDK**: API Level 21+ (Android 5.0+)
- **Java**: JDK 8+

## ⚙️ Cài Đặt Backend

### 1. Clone Repository
```bash
git clone https://github.com/DYBInh2k5/ung-dung-mua-ban-may-tinh-Laptop.git
cd ung-dung-mua-ban-may-tinh-Laptop
```

### 2. Cấu Hình Database
1. Tạo database MySQL mới:
```sql
CREATE DATABASE ecommerce;
```

2. Import database schema:
```bash
mysql -u username -p ecommerce < MySQL-script-database.sql
```

### 3. Cấu Hình PHP
1. Copy file cấu hình:
```bash
cp app/config/db.config.php.example app/config/db.config.php
```

2. Chỉnh sửa thông tin database trong `app/config/db.config.php`:
```php
<?php
define("DB_HOST", "localhost");
define("DB_NAME", "ecommerce");
define("DB_USER", "your_username");
define("DB_PASS", "your_password");
?>
```

### 4. Cài Đặt Dependencies
```bash
cd app
composer install
```

### 5. Cấu Hình Web Server

#### Apache (.htaccess đã có sẵn)
- Đảm bảo mod_rewrite được bật
- DocumentRoot trỏ đến thư mục gốc của project

#### Nginx
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/project;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

## 📱 Cài Đặt Android App

### 1. Mở Project
1. Mở Android Studio
2. Chọn "Open an existing Android Studio project"
3. Chọn thư mục Android project (nếu có)

### 2. Cấu Hình API Endpoint
Chỉnh sửa file `app/src/main/java/config/ApiConfig.java`:
```java
public class ApiConfig {
    public static final String BASE_URL = "http://your-domain.com/";
}
```

### 3. Build & Run
1. Sync project với Gradle
2. Chạy trên emulator hoặc thiết bị thật

## 🔧 Cấu Hình Bổ Sung

### Google OAuth 2.0 (Tùy chọn)
1. Tạo project trên Google Cloud Console
2. Tạo OAuth 2.0 credentials
3. Cập nhật `app/config/google-service.config.php`

### Email SMTP (Tùy chọn)
Cập nhật cấu hình SMTP trong database table `ec_configuration`:
```json
{
  "host": "smtp.gmail.com",
  "port": "465",
  "encryption": "ssl",
  "auth": true,
  "username": "your-email@gmail.com",
  "password": "your-app-password",
  "from": "your-email@gmail.com"
}
```

## 🧪 Test API

### Sử dụng Postman
1. Import file `Intership Project.postman_collection.json`
2. Cập nhật biến `ENDPOINT_URL` trong Postman environment
3. Test các endpoints

### Tài Khoản Mặc Định
- **Email**: phongkaster@gmail.com
- **Password**: 123456
- **Role**: admin

## 🐛 Troubleshooting

### Lỗi Database Connection
- Kiểm tra thông tin database trong config
- Đảm bảo MySQL service đang chạy
- Kiểm tra firewall/port 3306

### Lỗi Permission
```bash
chmod -R 755 app/sessions/
chmod -R 755 assets/uploads/
```

### Lỗi Composer
```bash
composer clear-cache
composer install --no-dev --optimize-autoloader
```

## 📞 Hỗ Trợ

Nếu gặp vấn đề, vui lòng tạo issue trên GitHub hoặc liên hệ:
- **Email**: binh.vd01500@sinhvien.hoasen.edu.vn
- **GitHub**: [@DYBInh2k5](https://github.com/DYBInh2k5)