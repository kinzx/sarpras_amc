# Juknis Deployment SIM-SARPRAS RS AMC

**Versi:** 1.0  
**Tanggal:** 2026-11-12  
**Project:** sarpras_amc (Sistem Informasi Manajemen Sarana & Prasarana RS AMC)  
**Framework:** CodeIgniter 4 + PHP 8.2+  
**Target Server:** Linux (Ubuntu 22.04/24.04 LTS) / Windows Server (Laragon/XAMPP)

---

## 1. Persiapan Infrastruktur Server

### 1.1 Spesifikasi Minimal Server
| Komponen | Minimal | Direkomendasikan |
|----------|---------|------------------|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Disk | 20 GB SSD | 50 GB SSD |
| OS | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS |
| PHP | 8.2+ | 8.3 |
| Web Server | Nginx 1.24+ / Apache 2.4+ | Nginx + PHP-FPM |
| Database | MySQL 8.0 / MariaDB 10.6+ | MySQL 8.0 |

### 1.2 Ekstensi PHP Wajib
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install -y \
  php8.3 php8.3-fpm php8.3-mysql php8.3-intl php8.3-mbstring \
  php8.3-xml php8.3-curl php8.3-gd php8.3-zip php8.3-bcmath \
  php8.3-opcache php8.3-redis

# Verifikasi
php -m | grep -E 'intl|mbstring|mysql|curl|gd|zip|bcmath|opcache|redis'
```

---

## 2. Konfigurasi Database

### 2.1 Buat Database & User
```sql
-- Login MySQL root
CREATE DATABASE db_sarpras_amc CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'sarpras_user'@'%' IDENTIFIED BY 'GantiDenganPasswordKuat123!';
GRANT ALL PRIVILEGES ON db_sarpras_amc.* TO 'sarpras_user'@'%';
FLUSH PRIVILEGES;
```

### 2.2 Timezone Database (Wajib Asia/Jakarta)
```sql
SET GLOBAL time_zone = '+07:00';
-- Atau di my.cnf / mysqld.cnf:
# [mysqld]
# default-time-zone = '+07:00'
```

---

## 3. Deploy Aplikasi

### 3.1 Clone & Setup
```bash
# 1. Clone repo (branch production/stable)
cd /var/www
git clone -b main https://github.com/kinzx/sarpras_amc.git
cd sarpras_amc

# 2. Install dependencies (production)
composer install --no-dev --optimize-autoloader --no-interaction

# 3. Permission writable folders
chown -R www-data:www-data writable/
chmod -R 775 writable/
chmod -R 775 public/uploads/  # untuk upload foto barang
```

### 3.2 Konfigurasi Environment (.env)
```bash
cp env .env
nano .env
```

**Isi `.env` minimal production:**
```ini
# Environment
CI_ENVIRONMENT = production

# App
app.baseURL = 'https://sarpras.rs-amc.go.id/'  # Ganti dengan domain production
app.indexPage = ''
app.forceGlobalSecureRequests = true
app.CSPEnabled = true

# Database
database.default.hostname = localhost
database.default.database = db_sarpras_amc
database.default.username = sarpras_user
database.default.password = GantiDenganPasswordKuat123!
database.default.DBDriver = MySQLi
database.default.port = 3306
database.default.charset = utf8mb4
database.default.DBCollat = utf8mb4_unicode_ci
database.default.swapPre = ''
database.default.DBPrefix = ''
database.default.strictOn = true
database.default.failover = []

# Session & Security
app.sessionDriver = 'CodeIgniter\Session\Handlers\FileHandler'
app.sessionSavePath = '/var/www/sarpras_amc/writable/session'
app.sessionCookieName = 'sarpras_session'
app.sessionExpiration = 7200
app.sessionTimeToUpdate = 300
app.sessionRegenerateDestroy = true
app.sessionCookieSameSite = 'Lax'
app.sessionCookieSecure = true  # Hanya true jika HTTPS
app.sessionCookieHttpOnly = true

# Email (jika pakai fitur reset password / aktivasi)
email.fromEmail = 'noreply@rs-amc.go.id'
email.fromName = 'SIM-SARPRAS RS AMC'
email.SMTPHost = 'smtp.rs-amc.go.id'
email.SMTPPort = 587
email.SMTPUser = 'noreply@rs-amc.go.id'
email.SMTPPass = 'password_email_smtp'
email.SMTPCrypto = 'tls'
email.validateRegExp = true

# Proxy (jika di belakang Cloudflare/Reverse Proxy)
app.proxyIPs = '10.0.0.0/8,172.16.0.0/12,192.168.0.0/16'
# Atau IP Cloudflare: 173.245.48.0/20,103.21.244.0/22,...
```

### 3.3 Migrasi & Seeder Database
```bash
php spark migrate --all
# Cek status
php spark migrate:status

# Jalankan seeder awal (akun & kategori default)
php spark db:seed UserSeeder
php spark db:seed KategoriSeeder
```

### 3.4 Generate Key & Cache
```bash
# Generate encryption key (jika belum ada di .env)
php spark key:generate

# Clear & rebuild cache
php spark optimize
php spark cache:clear
php spark view:clear
```

### 3.5 Deploy Alternatif via Docker
Repo sudah menyediakan `Dockerfile` dan `docker-compose.yml` (service `app` dan `db` MariaDB 10.11):
```bash
# Build dan jalankan container
APP_URL=https://sarpras.rs-amc.go.id APP_PORT=8080 docker compose up -d --build

# Jalankan migrasi & seeder di dalam container
docker exec -it sarpras_app php spark migrate --all
docker exec -it sarpras_app php spark db:seed UserSeeder
docker exec -it sarpras_app php spark db:seed KategoriSeeder
```

### 3.6 Sinkronisasi Mobile APK (Capacitor)
Jika menggunakan aplikasi Android Capacitor (`capacitor.config.json`):
1. Pastikan `server.url` di `capacitor.config.json` mengarah ke domain production HTTPS (bukan URL staging/Tailscale).
2. Sinkronkan ke project Android dan build ulang APK release:
```bash
npx cap sync android
```

---

## 4. Konfigurasi Web Server (Nginx + PHP-FPM)

### 4.1 PHP-FPM Pool (`/etc/php/8.3/fpm/pool.d/sarpras.conf`)
```ini
[sarpras]
user = www-data
group = www-data
listen = /run/php/php8.3-fpm-sarpras.sock
listen.owner = www-data
listen.group = www-data
pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.max_requests = 500
php_admin_value[error_log] = /var/log/php8.3-fpm-sarpras.error.log
php_admin_flag[log_errors] = on
php_value[session.save_handler] = files
php_value[session.save_path] = /var/www/sarpras_amc/writable/session
```

### 4.2 Nginx Site Config (`/etc/nginx/sites-available/sarpras_amc`)
```nginx
server {
    listen 80;
    listen [::]:80;
    server_name sarpras.rs-amc.go.id;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name sarpras.rs-amc.go.id;

    root /var/www/sarpras_amc/public;
    index index.php;

    # SSL (Let's Encrypt / Certbot)
    ssl_certificate /etc/letsencrypt/live/sarpras.rs-amc.go.id/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sarpras.rs-amc.go.id/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net https://fonts.googleapis.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdn.jsdelivr.net; font-src 'self' https://fonts.gstatic.com https://cdn.jsdelivr.net; img-src 'self' data: https:; connect-src 'self';" always;

    # Client upload limit (foto barang max 5MB via FilePond)
    client_max_body_size 10M;

    # Gzip
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/json application/xml application/xml+rss;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.3-fpm-sarpras.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_hide_header X-Powered-By;
        fastcgi_read_timeout 300;
    }

    # Deny access to sensitive files
    location ~ /\.(env|git|gitignore|dockerignore) {
        deny all;
    }
    location ~ ^/(writable|tests|build|resources|android|docker)/ {
        deny all;
    }
    location ~ \.(log|sql|md)$ {
        deny all;
    }

    # Static assets caching
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Error pages
    error_page 404 /index.php;
}
```

### 4.3 Enable Site & Reload
```bash
sudo ln -s /etc/nginx/sites-available/sarpras_amc /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl restart php8.3-fpm
```

---

## 5. SSL Certificate (Let's Encrypt)

```bash
# Install certbot
sudo apt install -y certbot python3-certbot-nginx

# Generate certificate
sudo certbot --nginx -d sarpras.rs-amc.go.id

# Auto-renewal test
sudo certbot renew --dry-run
```

---

## 6. Konfigurasi Cron Jobs (Opsional)

```bash
# Edit crontab www-data
sudo crontab -u www-data -e

# Tambahkan:
# Setiap jam 2 pagi: bersihkan session expired
0 2 * * * cd /var/www/sarpras_amc && php spark session:gc >> /var/log/sarpras_session_gc.log 2>&1

# Setiap hari jam 3 pagi: backup database
0 3 * * * /usr/bin/mysqldump -u sarpras_user -p'GantiDenganPasswordKuat123!' db_sarpras_amc | gzip > /var/backups/sarpras_amc_$(date +\%F).sql.gz
```

---

## 7. Monitoring & Log

### 7.1 Log Location
| Log Type | Path |
|----------|------|
| Application | `/var/www/sarpras_amc/writable/logs/log-YYYY-MM-DD.log` |
| PHP-FPM Error | `/var/log/php8.3-fpm-sarpras.error.log` |
| Nginx Access | `/var/log/nginx/access.log` |
| Nginx Error | `/var/log/nginx/error.log` |

### 7.2 Log Rotation (`/etc/logrotate.d/sarpras_amc`)
```bash
/var/www/sarpras_amc/writable/logs/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 640 www-data www-data
    sharedscripts
    postrotate
        systemctl reload php8.3-fpm > /dev/null 2>&1 || true
    endscript
}
```

---

## 8. Checklist Post-Deploy Verifikasi

| No | Item | Status |
|----|------|--------|
| 1 | Halaman login terbuka di `https://domain/` | ☐ |
| 2 | Login admin berhasil (akun default/seeder) | ☐ |
| 3 | Dashboard menampilkan data statistik | ☐ |
| 4 | Menu **Barang** → Tambah barang + upload foto (FilePond) | ☐ |
| 5 | Generate QR Code & Barcode berfungsi | ☐ |
| 6 | **Scan Publik** (`/scan/{kode_aset}`) accessible tanpa login | ☐ |
| 7 | **Maintenance** → Input jadwal + kalkulasi otomatis | ☐ |
| 8 | **Perbaikan** → Upload foto kerusakan | ☐ |
| 9 | **Kalibrasi** → Upload sertifikat | ☐ |
| 10 | **Pengguna** (Admin only) → CRUD user & role | ☐ |
| 11 | **Log Activity** mencatat aktivitas | ☐ |
| 12 | HTTPS berfungsi (SSL grade A+) | ☐ |
| 13 | Upload file > 5MB ditolak (validasi FilePond) | ☐ |
| 14 | Session timeout & CSRF protection aktif | ☐ |

---

## 9. Rollback Plan (Jika Deploy Gagal)

```bash
# 1. Kembalikan ke commit sebelumnya
cd /var/www/sarpras_amc
git log --oneline -5
git checkout <commit-sebelumnya>

# 2. Re-install dependencies
composer install --no-dev --optimize-autoloader

# 3. Migrasi (jika ada migration baru, rollback manual via SQL)
php spark migrate:rollback

# 4. Clear cache
php spark optimize

# 5. Restart services
sudo systemctl restart php8.3-fpm nginx
```

---

## 10. Kontak Darurat

| Role | Nama | Kontak |
|------|------|--------|
| DevOps / Server Admin | Tim IT RS AMC | it@rs-amc.go.id |
| Developer | Kinar Aurasae | kinzx@github |
| Database Admin | DBA RS AMC | dba@rs-amc.go.id |

---

**Catatan:** Dokumen ini wajib di-review dan di-update setiap ada perubahan infrastruktur, upgrade framework, atau penambahan fitur major.
