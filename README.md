# BÀI TẬP LỚN – LẬP TRÌNH WEB

**BTL_Web_TuVanHai**

---

## THÔNG TIN SINH VIÊN

| Hạng mục | Nội dung |
|---|---|
| Họ và tên | **Từ Văn Hải** |
| Mã sinh viên | `K235480106022` |
| Lớp | `K59.KTP` |
| Học phần | Lập trình Web |
| Tên miền | `kura.id.vn` |
| Môi trường ảo hóa | VMware Workstation + Ubuntu Server 24.04 LTS |
| Tên dự án / thư mục gốc | `BTL_Web_TuVanHai` |


## 1. TỔNG QUAN KIẾN TRÚC HỆ THỐNG

### 1.1. Sơ đồ luồng truy cập

```text
Người dùng (Internet)
        │  HTTPS
        ▼
   Cloudflare (DNS + Tunnel)
        │
        ▼
 [cloudflared container]  ── http://nginx:80 ──►  [nginx container]
                                                      │
                  ┌───────────────┬───────────────────┼──────────────────────┐
                  ▼               ▼                   ▼                      ▼
        bt1.kura.id.vn     bt2.kura.id.vn      nodered.kura.id.vn      pma.kura.id.vn
        (Website 1 tĩnh)   (Website 2 + /api)  (Node-RED editor)       (phpMyAdmin)
                                  │ location /api/
                                  ▼
                          [nodered container :1880]  ◄──►  [mariadb container :3306]
```

### 1.2. Bảng tên miền sử dụng

| Tên miền phụ | Chức năng | Đích của Tunnel |
|---|---|---|
| `bt1.kura.id.vn` | Website 1 (Bài tập 1) | `http://nginx:80` |
| `bt2.kura.id.vn` | Website 2 + gọi API (Bài tập 2) | `http://nginx:80` |
| `nodered.kura.id.vn` | Giao diện lập trình Node-RED | `http://nginx:80` |
| `pma.kura.id.vn` | Quản trị CSDL phpMyAdmin | `http://nginx:80` |

### 1.3. Cấu trúc thư mục dự án

```text
BTL_Web_TuVanHai/
├── docker-compose.yml
├── README.md
├── images/               (toàn bộ ảnh minh chứng)
├── nginx/
│   ├── conf.d/
│   │   ├── bt1.conf
│   │   ├── bt2.conf
│   │   ├── nodered.conf
│   │   └── pma.conf
│   └── html/
│       ├── bt1/
│       │   └── index.html
│       └── bt2/
│           └── index.html
├── nodered/
│   ├── data/             (dữ liệu Node-RED)
│   └── flows_tacke.json  (flow xuất ra để nộp)
└── mariadb/
    └── data/             (KHÔNG đẩy lên GitHub)
```


# BÀI TẬP 1: HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

## Bước 1: Chuẩn bị môi trường ảo hóa Linux bằng VMware

### 1.1. Tải phần mềm và file cài đặt

Tải **VMware Workstation Pro** (bản miễn phí cho cá nhân) từ trang chủ của Broadcom/VMware.

Tải file ISO **Ubuntu Server 24.04 LTS** từ trang `https://ubuntu.com/download/server`.

Cài đặt VMware Workstation trên máy Windows bằng cách chạy file cài đặt, chọn `Next` đến khi hoàn tất rồi khởi động lại máy nếu được yêu cầu.

<img width="1917" height="1078" alt="image" src="images/image_001.png" />

*VMware Workstation đã cài đặt*

### 1.2. Tạo máy ảo mới

Mở VMware, chọn `File` → `New Virtual Machine` → chọn `Custom (advanced)` → `Next`.

Chọn `Installer disc image file (iso)` và trỏ tới file `ubuntu-24.04-live-server-amd64.iso`.

Đặt tên máy ảo là `BTL_Web_TuVanHai_VM` và chọn thư mục lưu.

<img width="1917" height="1072" alt="image" src="images/image_002.png" />


Cấu hình tài nguyên khuyến nghị:

- CPU: 2 core

- RAM: 4 GB (4096 MB)

- Ổ đĩa: 40 GB (chọn `Store virtual disk as a single file`)

- Network: `NAT`

<img width="1917" height="1078" alt="image" src="images/image_003.png" />

*Cấu hình máy ảo VMware*

### 1.3. Cài đặt Ubuntu Server

Bấm `Power on this virtual machine`, chọn `Try or Install Ubuntu Server`.

Chọn ngôn ngữ `English`, bàn phím `English (US)`.

Ở bước `Network`, giữ mặc định (DHCP).

Ở bước `Storage`, chọn `Use an entire disk` rồi `Done`.

Ở bước `Profile setup`, điền:

- Your name: `Tu Van Hai`

- Server name: `tuvanhai-vm`

- Username: `haitv`

- Password: đặt mật khẩu mạnh và ghi nhớ.

Ở bước `SSH Setup`, tích chọn **Install OpenSSH server**.

Bỏ qua phần `Featured Server Snaps` (không chọn gì) rồi chờ cài đặt hoàn tất, chọn `Reboot Now`.

<img width="1917" height="1078" alt="image" src="images/image_004.png" />

<img width="1917" height="1078" alt="image" src="images/image_005.png" />

*Thiết lập profile Ubuntu*

<img width="1917" height="1078" alt="image" src="images/image_006.png" />

*Đăng nhập Ubuntu thành công*

### 1.4. Cập nhật hệ thống và cài công cụ cần thiết

Đăng nhập vào máy ảo và chạy:

```bash
sudo apt update && sudo apt upgrade -y
```

<img width="1917" height="1078" alt="image" src="images/image_007.png" />

```bash
sudo apt install -y open-vm-tools curl git nano ca-certificates gnupg
```

Kiểm tra địa chỉ IP:

```bash
ip a
```

<img width="1917" height="1078" alt="image" src="images/image_008.png" />

*Thông tin hệ điều hành và IP*

### 1.5. Kết nối SSH từ Windows (khuyến nghị để thao tác thuận tiện)

Mở PowerShell trên Windows, chạy (thay `192.168.x.x` bằng IP vừa xem ở bước trên):

```powershell
ssh haitv@192.168.48.132
```

Gõ `yes` để xác nhận fingerprint, nhập mật khẩu.

<img width="1917" height="1078" alt="image" src="images/image_009.png" />

*SSH vào máy ảo*

### 1.6. Đặt múi giờ Việt Nam (để log và ảnh khớp thời gian)

```bash
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
```

```bash
timedatectl
```

<img width="1917" height="1078" alt="image" src="images/image_010.png" />

*Cấu hình múi giờ*

---

## Bước 2: Cài đặt Docker và Docker Compose

### 2.1. Thêm kho lưu trữ chính thức của Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
```

<img width="1917" height="1078" alt="image" src="images/image_011.png" />


### 2.2. Cài đặt Docker Engine và Docker Compose plugin

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

<img width="1917" height="1078" alt="image" src="images/image_012.png" />

### 2.3. Cho phép user hiện tại dùng Docker không cần `sudo`

```bash
sudo usermod -aG docker $USER
newgrp docker
```

<img width="1917" height="1078" alt="image" src="images/image_013.png" />

### 2.4. Kiểm tra cài đặt

```bash
docker --version

docker compose version

docker run --rm hello-world
```

<img width="1917" height="1078" alt="image" src="images/image_014.png" />

*Docker và Docker Compose cài đặt thành công*

---

## Bước 3: Tạo cấu trúc thư mục dự án

Dự án :

```bash
mkdir -p ~/BTL_Web_TuVanHai

cd ~/BTL_Web_TuVanHai

mkdir -p nginx/conf.d nginx/html/bt1 nginx/html/bt2 nodered/data mariadb/data images
```

<img width="1917" height="1078" alt="image" src="images/image_015.png" />

Cấp quyền cho thư mục dữ liệu Node-RED (container Node-RED chạy bằng user `1000`):

```bash
sudo chown -R 1000:1000 nodered/data
```

Kiểm tra cấu trúc:

```bash
sudo apt install -y tree && tree -a -L 3
```

<img width="1917" height="1078" alt="image" src="images/image_016.png" />

*Cấu trúc thư mục dự án*

---

## Bước 4: Chuẩn bị tên miền `kura.id.vn` trên Cloudflare

### 4.1. Thêm tên miền vào Cloudflare

Đăng nhập `https://dash.cloudflare.com` (đăng ký tài khoản miễn phí nếu chưa có).

Chọn `Add a domain` (hoặc `Onboard a domain`), nhập `kura.id.vn`, chọn gói **Free**.

Cloudflare cung cấp 2 name server (dạng `xxx.ns.cloudflare.com`). Ghi lại 2 giá trị này.

<img width="1916" height="1078" alt="image" src="images/image_017.png" />

*Name server Cloudflare cấp*

### 4.2. Đổi Name Server tại nhà đăng ký tên miền

Đăng nhập trang quản trị của nhà cung cấp tên miền `.id.vn` (nơi đã mua `kura.id.vn`).

Tìm mục `Quản lý DNS / Name Server` → chọn `Sử dụng name server tùy chỉnh` → dán 2 name server của Cloudflare → lưu.

<img width="1917" height="1078" alt="image" src="images/image_018.png" />

*Đổi name server tại nhà đăng ký*

### 4.3. Chờ kích hoạt

Quay lại Cloudflare, bấm `Check nameservers now`. Quá trình có thể mất từ vài phút đến vài giờ.

Khi trạng thái chuyển sang **Active** là hoàn tất.

<img width="1917" height="1078" alt="image" src="images/image_019.png" />

*Tên miền Active trên Cloudflare*

---

## Bước 5: Tạo Cloudflare Tunnel và lấy Token

Vào Cloudflare Dashboard → **Zero Trust** (hoặc `Networks`) → `Tunnels` → `Create a tunnel`.

Chọn loại **Cloudflared** → `Next`.

Đặt tên tunnel: `tunnel-tuvanhai` → `Save tunnel`.

Ở bước chọn môi trường, chọn **Docker**, sao chép **Token** trong câu lệnh hiển thị (đoạn chuỗi dài sau `--token`).

<img width="1917" height="1078" alt="image" src="images/image_020.png" />

*Tạo Cloudflare Tunnel*

Chưa thêm Public Hostname ở bước này. Sẽ thêm sau khi các container đã chạy (Bước 8).

---

## Bước 6: Viết file `docker-compose.yml`

### 6.1. Tạo file `docker-compose.yml`

```bash
nano docker-compose.yml
```

```yaml
name: btl_web_tuvanhai

services:
  nginx:
    image: nginx:alpine
    container_name: nginx
    restart: unless-stopped
    ports:
      - "80:80"
    environment:
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    depends_on:
      - nodered
      - phpmyadmin
    networks:
      - webnet

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./nodered/data:/data
    networks:
      - webnet

  mariadb:
    image: mariadb:11
    container_name: mariadb
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
      - MARIADB_ROOT_PASSWORD=DoiMatKhauRootManh@2026
      - MARIADB_DATABASE=btl_web
      - MARIADB_USER=haitv
      - MARIADB_PASSWORD=DoiMatKhauUserManh@2026
    volumes:
      - ./mariadb/data:/var/lib/mysql
    networks:
      - webnet

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
      - PMA_HOST=mariadb
      - PMA_ABSOLUTE_URI=https://pma.kura.id.vn/
    depends_on:
      - mariadb
    networks:
      - webnet

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=eyJhIjoiNDUxNThjZWMzMjdlZGRlMWE5ZTE5MDliZWFiZTllYmQiLCJ0IjoiYzg0MGVkNGMtMmZmYy00ZjMyLTliNGEtNGU2Y2RmYTIxZDg3IiwicyI6Ik9EWTBOamd4WTJFdE0yTXlNeTAwWVRRMkxXSXdOREF0TURkak4yUTNabVJoWkdGbSJ9
    depends_on:
      - nginx
    networks:
      - webnet

networks:
  webnet:
    driver: bridge
```


<img width="1917" height="1078" alt="image" src="images/image_021.png" />

*File docker-compose.yml*

---

## Bước 7: Viết cấu hình Nginx (Virtual Host cho nhiều tên miền)

### 7.1. Website 1 – `bt1.kura.id.vn`

```bash
nano nginx/conf.d/bt1.conf
```

```nginx
server {
    listen 80;
    server_name bt1.kura.id.vn;

    root /usr/share/nginx/html/bt1;
    index index.html;

    access_log /var/log/nginx/bt1.access.log;
    error_log  /var/log/nginx/bt1.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

<img width="1917" height="1078" alt="image" src="images/image_022.png" />

Cấu hình web1
### 7.2. Website 2 – `bt2.kura.id.vn` 

```bash
nano nginx/conf.d/bt2.conf
```

```nginx
server {
    listen 80;
    server_name bt2.kura.id.vn;

    root /usr/share/nginx/html/bt2;
    index index.html;

    access_log /var/log/nginx/bt2.access.log;
    error_log  /var/log/nginx/bt2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    # Reverse proxy: /api/xxx  ->  http://nodered:1880/xxx
    location /api/ {
        proxy_pass http://nodered:1880/;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }
}
```

<img width="1917" height="1078" alt="image" src="images/image_023.png" />

Cấu hình web 2


### 7.3. Giao diện Node-RED – `nodered.kura.id.vn`

```bash
nano nginx/conf.d/nodered.conf
```

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name nodered.kura.id.vn;

    location / {
        proxy_pass http://nodered:1880;
        proxy_http_version 1.1;

        # Cần cho WebSocket của trình soạn thảo Node-RED
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }
}
```

<img width="1917" height="1078" alt="image" src="images/image_024.png" />
Cấu hình nodered

### 7.4. phpMyAdmin – `pma.kura.id.vn`

```bash
nano nginx/conf.d/pma.conf
```

```nginx
server {
    listen 80;
    server_name pma.kura.id.vn;

    location / {
        proxy_pass http://phpmyadmin:80;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }
}
```
<img width="1917" height="1078" alt="image" src="images/image_025.png" />

*Các file cấu hình Nginx*

---

## Bước 8: Viết mã nguồn 02 website


### 8.1. Website 1 (`nginx/html/bt1/index.html`)

```bash
nano nginx/html/bt1/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 1 - Từ Văn Hải</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
    }
    .card {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.25);
      border-radius: 16px;
      padding: 40px 48px;
      max-width: 560px;
      width: 92%;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    }
    h1 { font-size: 26px; margin-bottom: 6px; }
    h2 { font-size: 16px; font-weight: 400; margin-bottom: 24px; opacity: .85; }
    table { width: 100%; border-collapse: collapse; }
    td { padding: 10px 6px; border-bottom: 1px solid rgba(255,255,255,.2); }
    td:first-child { width: 40%; opacity: .8; }
    td:last-child { font-weight: 600; }
    footer { margin-top: 20px; font-size: 13px; opacity: .7; text-align: center; }
  </style>
</head>
<body>
  <div class="card">
    <h1>BÀI TẬP LỚN – BÀI TẬP 1</h1>
    <h2>Website 1 · bt1.kura.id.vn</h2>

    <table>
      <tr><td>Họ và tên</td><td>Từ Văn Hải</td></tr>
      <tr><td>Mã sinh viên</td><td>K235480106022</td></tr>
      <tr><td>Lớp</td><td>K59.KTP</td></tr>
      <tr><td>Học phần</td><td>Lập trình Web</td></tr>
    </table>

    <footer>Docker · Nginx · Cloudflare Tunnel · VMware Ubuntu</footer>
  </div>
</body>
</html>
```
<img width="1917" height="1078" alt="image" src="images/image_026.png" />

Code web 1

### 8.2. Website 2 – bản khởi đầu (`nginx/html/bt2/index.html`)


```bash
nano nginx/html/bt2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 2 - Từ Văn Hải</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(135deg, #134e5e, #71b280);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
    }
    .card {
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.3);
      border-radius: 16px;
      padding: 40px 48px;
      max-width: 560px;
      width: 92%;
    }
    h1 { font-size: 26px; margin-bottom: 6px; }
    h2 { font-size: 16px; font-weight: 400; margin-bottom: 24px; opacity: .85; }
    table { width: 100%; border-collapse: collapse; }
    td { padding: 10px 6px; border-bottom: 1px solid rgba(255,255,255,.25); }
    td:first-child { width: 40%; opacity: .8; }
    td:last-child { font-weight: 600; }
  </style>
</head>
<body>
  <div class="card">
    <h1>BÀI TẬP LỚN – BÀI TẬP 1</h1>
    <h2>Website 2 · bt2.kura.id.vn</h2>

    <table>
      <tr><td>Họ và tên</td><td>Từ Văn Hải</td></tr>
      <tr><td>Mã sinh viên</td><td>K235480106022</td></tr>
      <tr><td>Lớp</td><td>K59.KTP</td></tr>
      <tr><td>Học phần</td><td>Lập trình Web</td></tr>
    </table>
  </div>
</body>
</html>
```

<img width="1911" height="1078" alt="image" src="images/image_027.png" />

*Mã nguồn  website 2*

---

## Bước 9: Khởi chạy toàn bộ hệ thống

### 9.1. Kiểm tra cú pháp file compose

```bash
cd ~/BTL_Web_TuVanHai
```

```bash
docker compose config --quiet && echo "OK: docker-compose.yml hop le"
```

### 9.2. Kéo image và chạy nền

```bash
docker compose pull
docker compose up -d
```

<img width="1906" height="1078" alt="image" src="images/image_028.png" />

Chạy nền các image

### 9.3. Kiểm tra trạng thái các container

```bash
docker compose ps
```


Cả 5 container `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared` phải ở trạng thái `running` / `Up`.

<img width="1896" height="1078" alt="image" src="images/image_029.png" />

*5 container đang chạy*

### 9.4. Kiểm tra Nginx hợp lệ và log của cloudflared

```bash
docker exec nginx nginx -t

docker logs cloudflared --tail 20
```

Trong log của `cloudflared` cần thấy các dòng dạng `Registered tunnel connection` (đã kết nối tới Cloudflare).

<img width="1915" height="1078" alt="image" src="images/image_030.png" />

*Nginx hợp lệ và tunnel đã kết nối*

### 9.5. Kiểm tra nội bộ trước khi công khai

```bash
curl -s -H "Host: bt1.kura.id.vn" http://localhost | head -n 15

curl -s -H "Host: bt2.kura.id.vn" http://localhost | head -n 15
```

<img width="1917" height="1078" alt="image" src="images/image_031.png" />

*Kiểm tra nội bộ bằng curl*

---

## Bước 10: Cấu hình Public Hostname cho Tunnel (công khai ra Internet)

Vào Cloudflare Zero Trust → `Networks` → `Tunnels` → chọn `tunnel-tuvanhai` → `Edit` → tab **Public Hostname** → `Add a public hostname`.

Tạo lần lượt **4 hostname** sau (Domain chọn `kura.id.vn`):

| Subdomain | Domain | Type | URL |
|---|---|---|---|
| `bt1` | `kura.id.vn` | HTTP | `nginx:80` |
| `bt2` | `kura.id.vn` | HTTP | `nginx:80` |
| `nodered` | `kura.id.vn` | HTTP | `nginx:80` |
| `pma` | `kura.id.vn` | HTTP | `nginx:80` |

Cloudflare sẽ tự tạo các bản ghi DNS dạng `CNAME` trỏ về `<tunnel-id>.cfargotunnel.com`.

<img width="1917" height="1078" alt="image" src="images/image_032.png" />

<img width="1916" height="1078" alt="image" src="images/image_033.png" />

*Public Hostname của Tunnel*


---

## Bước 11: Kiểm chứng kết quả trên trình duyệt qua tên miền thật
ư

<img width="1917" height="1078" alt="image" src="images/image_034.png" />

*Website 1 qua tên miền thật*

<img width="1917" height="1078" alt="image" src="images/image_035.png" />

*Website 2 qua tên miền thật*

<img width="1917" height="1078" alt="image" src="images/image_036.png" />

*Giao diện Node-RED qua tên miền thật*

<img width="1912" height="1078" alt="image" src="images/image_037.png" />

*phpMyAdmin qua tên miền thật*



## TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM – BÀI TẬP 1

### 1. Kết quả đạt được

Đã dựng được máy chủ Ubuntu Server trên VMware Workstation.

Đã cài đặt Docker và Docker Compose, chạy đồng thời 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.

Đã cấu hình Nginx Virtual Host vận hành độc lập 02 website tương ứng `bt1.kura.id.vn` và `bt2.kura.id.vn`.

Đã công khai hệ thống ra Internet thông qua Cloudflare Tunnel bằng tên miền thật `kura.id.vn` mà không cần mở cổng (port forwarding) trên router.

### 2. Các lỗi kỹ thuật đã gặp và cách khắc phục

> Phần này sinh viên **ghi lại lỗi thật mình gặp**. Dưới đây là các lỗi hay gặp để tham khảo và điền theo thực tế.

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | `permission denied` khi chạy Docker | User chưa thuộc nhóm `docker` | Chạy `sudo usermod -aG docker $USER` rồi `newgrp docker` hoặc đăng nhập lại |
| 2 | Node-RED container liên tục restart, log báo `EACCES` | Thư mục `nodered/data` thuộc `root`, container chạy user `1000` | `sudo chown -R 1000:1000 nodered/data` rồi `docker compose restart nodered` |
| 3 | Truy cập tên miền báo `Error 1033` hoặc `502 Bad Gateway` | Tunnel chưa kết nối hoặc hostname trỏ sai dịch vụ | Xem `docker logs cloudflared`, kiểm tra `TUNNEL_TOKEN` trong `docker-compose.yml`, kiểm tra URL là `nginx:80` |
| 4 | Vào tên miền ra trang mặc định của Nginx / 404 | `server_name` sai chính tả hoặc chưa nạp lại cấu hình | Sửa `server_name`, chạy `docker exec nginx nginx -t` rồi `docker exec nginx nginx -s reload` |
| 5 | Tên miền không phân giải (`DNS_PROBE_FINISHED_NXDOMAIN`) | Name server chưa đổi xong hoặc chưa lan truyền | Chờ DNS cập nhật, kiểm tra trạng thái `Active` trên Cloudflare |
| 6 | MariaDB không khởi động lại sau khi đổi mật khẩu trong `docker-compose.yml` | Dữ liệu cũ trong `mariadb/data` đã khởi tạo với mật khẩu cũ | Xóa thư mục `mariadb/data` (khi chưa có dữ liệu quan trọng) rồi `docker compose up -d` lại |

### 3. Kiến thức rút ra

Hiểu vai trò của ảo hóa (VMware) trong việc tạo môi trường Linux độc lập, an toàn để thử nghiệm.

Hiểu cách Docker Compose quản lý nhiều dịch vụ trong cùng một mạng nội bộ; các container gọi nhau bằng **tên dịch vụ** (ví dụ `nodered`, `mariadb`) thay vì địa chỉ IP.

Hiểu cơ chế **Virtual Host** của Nginx: phân biệt website dựa vào header `Host` (`server_name`).

Hiểu Cloudflare Tunnel hoạt động theo chiều **kết nối đi ra (outbound)** từ máy chủ tới Cloudflare nên không cần IP công cộng, không cần mở cổng, đồng thời được hưởng HTTPS miễn phí.

Hiểu rủi ro khi để thông tin bí mật (mật khẩu, token) ngay trong `docker-compose.yml` và đưa lên GitHub công khai, từ đó biết cần đổi mật khẩu/xoay token sau khi nộp bài.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

> Bài tập 2 **kế thừa** toàn bộ hạ tầng của Bài tập 1. Website 2 (`bt2.kura.id.vn`) sẽ gọi API do Node-RED cung cấp qua đường dẫn `/api/...`.

## Bước 1: Mở giao diện Node-RED

Truy cập `https://nodered.kura.id.vn`.

Giao diện soạn thảo flow xuất hiện với một tab `Flow 1` trống.


<img width="1917" height="1078" alt="image" src="images/image_038.png" />

*Giao diện Node-RED ban đầu*

---

## Bước 2: Thiết kế thuật toán xử lý dữ liệu

### 2.1. Mô tả bài toán

API `GET /api/tacke` trả về danh sách sinh viên cùng số tiền (`money`) theo đúng định dạng đề bài.

**Thuật toán do sinh viên tự thiết kế** gồm các bước:

1. Có sẵn một mảng dữ liệu gốc gồm các sinh viên (`name`, `money`).

2. Nhận tham số tùy chọn trên URL: `min` (lọc những người có `money` lớn hơn hoặc bằng `min`), `sort` (`asc` hoặc `desc`, mặc định `desc`).

3. **Lọc** danh sách theo `min`.

4. **Sắp xếp** theo `money` tăng dần hoặc giảm dần.

5. **Thống kê**: tổng tiền, tiền cao nhất, tiền trung bình, số lượng.

6. Trả về JSON có cấu trúc `ok`, `msg`, `dssv` đúng đề bài, kèm các trường thống kê bổ sung.

### 2.2. Định dạng JSON phản hồi

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    { "name": "Cốp", "money": 123 },
    { "name": "David", "money": 456 }
  ]
}
```

Phản hồi của API trong bài này (vẫn giữ nguyên 3 trường bắt buộc):

```json
{
  "ok": 1,
  "msg": "thành công",
  "tacgia": "Từ Văn Hải",
  "thongke": {
    "soluong": 5,
    "tongtien": 2300,
    "caonhat": 800,
    "trungbinh": 460
  },
  "dssv": [
    { "name": "David", "money": 800 }
  ]
}
```

---

## Bước 3: Xây dựng API bằng Node-RED (http in → function → http response)

### 3.1. Kéo thả 3 node

Từ bảng `Palette` bên trái, kéo vào vùng làm việc:

- node **http in**

- node **function**

- node **http response**

Nối dây theo thứ tự: `http in` → `function` → `http response`.

<img width="1917" height="1078" alt="image" src="images/image_039.png" />

*Flow 3 node*

### 3.2. Cấu hình node `http in`

Nhấp đúp vào node `http in` và cấu hình:

- Method: `GET`

- URL: `/tacke`

- Name: `GET /tacke`

> Lưu ý: URL trong Node-RED là `/tacke` (không có `/api`). Nginx sẽ lược bỏ tiền tố `/api/` khi chuyển tiếp (xem Bước 4).

Bấm `Done`.

<img width="1917" height="1078" alt="image" src="images/image_040.png" />


*Cấu hình node http in*

### 3.3. Cấu hình node `function`

Nhấp đúp node `function`, đặt Name: `Xu ly danh sach sinh vien`, dán đoạn mã sau vào tab `On Message`:

```javascript
// ===== THUẬT TOÁN: lọc -> sắp xếp -> thống kê =====

// 1. Dữ liệu gốc
const dulieu = [
    { name: "Cốp",    money: 123 },
    { name: "David",  money: 456 },
    { name: "Từ Văn Hải", money: 800 },
    { name: "Linh",   money: 340 },
    { name: "Minh",   money: 581 }
];

// 2. Đọc tham số trên URL (?min=...&sort=asc|desc)
const q    = (msg.req && msg.req.query) ? msg.req.query : {};
const min  = parseInt(q.min, 10);
const kieu = (q.sort === "asc") ? "asc" : "desc";

// 3. Lọc theo mức tiền tối thiểu
let ds = dulieu.filter(sv => isNaN(min) ? true : sv.money >= min);

// 4. Sắp xếp theo money
ds.sort((a, b) => kieu === "asc" ? a.money - b.money : b.money - a.money);

// 5. Thống kê
const soluong  = ds.length;
const tongtien = ds.reduce((s, sv) => s + sv.money, 0);
const caonhat  = soluong ? Math.max(...ds.map(sv => sv.money)) : 0;
const trungbinh = soluong ? Math.round(tongtien / soluong) : 0;

// 6. Đóng gói phản hồi JSON
msg.payload = {
    ok: 1,
    msg: "thành công",
    tacgia: "Từ Văn Hải",
    thongke: {
        soluong: soluong,
        tongtien: tongtien,
        caonhat: caonhat,
        trungbinh: trungbinh
    },
    dssv: ds
};

msg.statusCode = 200;
msg.headers = { "Content-Type": "application/json; charset=utf-8" };

return msg;
```

Bấm `Done`.

<img width="1917" height="1078" alt="image" src="images/image_041.png" />

*Cấu hình node function*

### 3.4. Cấu hình node `http response`

Nhấp đúp node `http response`:

- Status code: để trống (lấy từ `msg.statusCode`)

- Name: `Tra JSON`

Bấm `Done`.

<img width="1917" height="1078" alt="image" src="images/image_042.png" />

*Cấu hình node http response*

### 3.5. Triển khai (Deploy)

Bấm nút đỏ **Deploy** ở góc trên bên phải. Thông báo `Successfully deployed` xuất hiện.

<img width="1916" height="1078" alt="image" src="images/image_043.png" />

*Flow sau khi Deploy*

---

## Bước 4: Kiểm thử API trực tiếp trong mạng nội bộ

Trước khi gắn Nginx, kiểm thử từ trong máy ảo (Node-RED chạy trong mạng Docker nên gọi qua container `nginx`):

```bash
docker exec nginx wget -qO- http://nodered:1880/tacke
```

Hoặc kiểm thử qua cổng Nginx với tiền tố `/api/`:

```bash
curl -s -H "Host: bt2.kura.id.vn" http://localhost/api/tacke
```

Kiểm thử các tham số:

```bash
curl -s -H "Host: bt2.kura.id.vn" "http://localhost/api/tacke?min=400&sort=asc"
```

<img width="1917" height="1078" alt="image" src="images/image_044.png" />

*Kiểm thử API bằng curl*

---

## Bước 5: Cấu hình Nginx Reverse Proxy cho API

 Kiểm tra lại:

```bash
cat nginx/conf.d/bt2.conf
```

Đoạn quan trọng:

```nginx
location /api/ {
    proxy_pass http://nodered:1880/;
    proxy_http_version 1.1;

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
}
```

### Giải thích

`location /api/` bắt mọi yêu cầu có đường dẫn bắt đầu bằng `/api/`.

`proxy_pass http://nodered:1880/;` – **dấu `/` ở cuối rất quan trọng**: Nginx sẽ cắt bỏ tiền tố `/api/` rồi chuyển tiếp. Ví dụ: `/api/tacke` → `http://nodered:1880/tacke`.

Vì trình duyệt gọi API **cùng tên miền** (`bt2.kura.id.vn/api/...`) nên **không phát sinh lỗi CORS**.

Vì trang web chạy HTTPS và JavaScript gọi bằng **đường dẫn tương đối** (`/api/tacke`) nên trình duyệt tự dùng HTTPS, **không phát sinh lỗi Mixed Content**.

Nạp lại cấu hình Nginx sau khi chỉnh sửa:

```bash
docker exec nginx nginx -t

docker exec nginx nginx -s reload
```

<img width="1917" height="1078" alt="image" src="images/image_045.png" />

*Cấu hình proxy_pass cho API*

---

## Bước 6: Kiểm thử API công khai trên trình duyệt

Mở trình duyệt, truy cập:

```text
https://bt2.kura.id.vn/api/tacke
```

Trình duyệt hiển thị JSON đúng cấu trúc `ok`, `msg`, `dssv`.

<img width="1831" height="675" alt="image" src="images/image_046.png" />

*API trả JSON qua tên miền thật*

Kiểm thử thêm có tham số:

```text
https://bt2.kura.id.vn/api/tacke?min=400&sort=asc
```

<img width="1917" height="1078" alt="image" src="images/image_047.png" />


*API với tham số lọc và sắp xếp*

---

## Bước 7: Tích hợp Frontend (HTML + JavaScript `fetch`)

Ghi đè file `nginx/html/bt2/index.html` bằng phiên bản có gọi API:

```bash
nano nginx/html/bt2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 2 + API - Từ Văn Hải</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(135deg, #134e5e, #71b280);
      min-height: 100vh;
      padding: 32px 16px;
      color: #1b2a2f;
    }
    .wrap { max-width: 820px; margin: 0 auto; }
    .card {
      background: #fff;
      border-radius: 14px;
      padding: 28px 32px;
      margin-bottom: 20px;
      box-shadow: 0 8px 24px rgba(0,0,0,.18);
    }
    h1 { font-size: 24px; margin-bottom: 4px; }
    .sub { color: #5b6b70; margin-bottom: 18px; }
    table.info { width: 100%; border-collapse: collapse; }
    table.info td { padding: 8px 4px; border-bottom: 1px solid #e6ecee; }
    table.info td:first-child { width: 35%; color: #5b6b70; }
    table.info td:last-child { font-weight: 600; }

    .toolbar { display: flex; gap: 10px; flex-wrap: wrap; align-items: end; margin-bottom: 16px; }
    .toolbar label { font-size: 13px; color: #5b6b70; display: block; margin-bottom: 4px; }
    .toolbar input, .toolbar select {
      padding: 9px 10px; border: 1px solid #c8d3d6; border-radius: 8px; font-size: 14px;
    }
    button {
      padding: 10px 18px; border: 0; border-radius: 8px; cursor: pointer;
      background: #134e5e; color: #fff; font-size: 14px; font-weight: 600;
    }
    button:hover { background: #0e3b47; }

    #status { margin-bottom: 12px; font-size: 14px; }
    .ok  { color: #1a7f37; }
    .err { color: #c62828; }

    .stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 16px; }
    .stat { background: #f1f7f4; border-radius: 10px; padding: 12px; text-align: center; }
    .stat b { display: block; font-size: 20px; color: #134e5e; }
    .stat span { font-size: 12px; color: #5b6b70; }

    table.data { width: 100%; border-collapse: collapse; }
    table.data th, table.data td { padding: 10px; text-align: left; border-bottom: 1px solid #e6ecee; }
    table.data th { background: #134e5e; color: #fff; }
    table.data tr:nth-child(even) td { background: #f7fafa; }
    td.money { text-align: right; font-variant-numeric: tabular-nums; }

    @media (max-width: 560px) { .stats { grid-template-columns: repeat(2, 1fr); } }
  </style>
</head>
<body>
  <div class="wrap">

    <div class="card">
      <h1>BÀI TẬP LỚN – BÀI TẬP 2</h1>
      <div class="sub">Website 2 · bt2.kura.id.vn · Gọi API Node-RED qua Nginx Reverse Proxy</div>
      <table class="info">
        <tr><td>Họ và tên</td><td>Từ Văn Hải</td></tr>
        <tr><td>Mã sinh viên</td><td>K235480106022</td></tr>
        <tr><td>Lớp</td><td>K59.KTP</td></tr>
        <tr><td>Học phần</td><td>Lập trình Web</td></tr>
      </table>
    </div>

    <div class="card">
      <h1>Danh sách sinh viên (từ API /api/tacke)</h1>
      <div class="sub">Dữ liệu được tải bằng JavaScript fetch, không tải lại trang.</div>

      <div class="toolbar">
        <div>
          <label for="min">Tiền tối thiểu (min)</label>
          <input type="number" id="min" placeholder="vd: 400">
        </div>
        <div>
          <label for="sort">Sắp xếp</label>
          <select id="sort">
            <option value="desc">Giảm dần</option>
            <option value="asc">Tăng dần</option>
          </select>
        </div>
        <button id="btnLoad">Tải dữ liệu</button>
      </div>

      <div id="status"></div>

      <div class="stats" id="stats" hidden>
        <div class="stat"><b id="sSoluong">0</b><span>Số lượng</span></div>
        <div class="stat"><b id="sTong">0</b><span>Tổng tiền</span></div>
        <div class="stat"><b id="sCao">0</b><span>Cao nhất</span></div>
        <div class="stat"><b id="sTB">0</b><span>Trung bình</span></div>
      </div>

      <table class="data">
        <thead>
          <tr><th>#</th><th>Họ tên</th><th style="text-align:right">Money</th></tr>
        </thead>
        <tbody id="tbody">
          <tr><td colspan="3">Chưa có dữ liệu. Bấm "Tải dữ liệu".</td></tr>
        </tbody>
      </table>
    </div>

  </div>

  <script>
    const $ = (id) => document.getElementById(id);

    async function taiDuLieu() {
      const min  = $("min").value.trim();
      const sort = $("sort").value;

      // Dùng đường dẫn TƯƠNG ĐỐI => cùng origin, cùng https => không lỗi CORS / Mixed Content
      let url = "/api/tacke?sort=" + encodeURIComponent(sort);
      if (min !== "") url += "&min=" + encodeURIComponent(min);

      $("status").className = "";
      $("status").textContent = "Đang tải dữ liệu...";

      try {
        const res = await fetch(url);
        if (!res.ok) throw new Error("HTTP " + res.status);

        const data = await res.json();
        if (data.ok !== 1) throw new Error(data.msg || "API báo lỗi");

        $("status").className = "ok";
        $("status").textContent = "✔ " + data.msg + " (" + url + ")";

        // Thống kê
        if (data.thongke) {
          $("sSoluong").textContent = data.thongke.soluong;
          $("sTong").textContent    = data.thongke.tongtien.toLocaleString("vi-VN");
          $("sCao").textContent     = data.thongke.caonhat.toLocaleString("vi-VN");
          $("sTB").textContent      = data.thongke.trungbinh.toLocaleString("vi-VN");
          $("stats").hidden = false;
        }

        // Bảng dữ liệu
        const tbody = $("tbody");
        tbody.innerHTML = "";
        if (!data.dssv.length) {
          tbody.innerHTML = '<tr><td colspan="3">Không có bản ghi phù hợp.</td></tr>';
          return;
        }
        data.dssv.forEach((sv, i) => {
          const tr = document.createElement("tr");
          tr.innerHTML =
            "<td>" + (i + 1) + "</td>" +
            "<td></td>" +
            '<td class="money">' + sv.money.toLocaleString("vi-VN") + "</td>";
          tr.children[1].textContent = sv.name; // dùng textContent để tránh chèn HTML
          tbody.appendChild(tr);
        });

      } catch (err) {
        $("status").className = "err";
        $("status").textContent = "✘ Lỗi gọi API: " + err.message;
      }
    }

    $("btnLoad").addEventListener("click", taiDuLieu);
    window.addEventListener("DOMContentLoaded", taiDuLieu); // tự tải khi mở trang
  </script>
</body>
</html>
```

Vì thư mục HTML được mount trực tiếp vào Nginx nên **không cần khởi động lại** container, chỉ cần tải lại trang (nhấn `Ctrl + F5`).

<img width="1917" height="1078" alt="image" src="images/image_048.png" />

*Mã nguồn JavaScript fetch*

---

## Bước 8: Kiểm chứng Frontend gọi API trên tên miền thật

Truy cập `https://bt2.kura.id.vn`.

Trang hiển thị thông tin sinh viên và tự tải danh sách từ API.

<img width="1915" height="1078" alt="image" src="images/image_049.png" />

*Frontend hiển thị dữ liệu từ API*

Nhập `min = 400`, chọn `Tăng dần`, bấm **Tải dữ liệu**.

<img width="1917" height="1078" alt="image" src="images/image_050.png" />

*Frontend lọc và sắp xếp*

### Chứng minh không có lỗi CORS / Mixed Content

Nhấn `F12` → tab **Console** (không có lỗi đỏ) và tab **Network** (thấy request `tacke` trạng thái `200`).

<img width="1917" height="1078" alt="image" src="images/image_051.png" />

*DevTools Network và Console*

---

## TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM – BÀI TẬP 2

### 1. Kết quả đạt được

Xây dựng được RESTful API `GET /api/tacke` bằng Node-RED với 3 node `http in`, `function`, `http response`.

Thuật toán tự thiết kế gồm lọc, sắp xếp và thống kê, hỗ trợ tham số `min` và `sort`.

Cấu hình Nginx Reverse Proxy (`location /api/` + `proxy_pass`) để định tuyến yêu cầu từ Client tới Node-RED.

Lập trình Frontend dùng `fetch` để gửi yêu cầu, nhận JSON và hiển thị trực quan dưới dạng bảng và thẻ thống kê trên tên miền thật.

### 2. Các lỗi kỹ thuật đã gặp và cách khắc phục

> Sinh viên ghi lại lỗi thật của mình. Các lỗi thường gặp:

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | API trả `404 Cannot GET /api/tacke` | `proxy_pass` thiếu dấu `/` cuối nên giữ nguyên tiền tố `/api` | Sửa thành `proxy_pass http://nodered:1880/;` rồi reload Nginx |
| 2 | Trình duyệt báo lỗi **CORS** | Frontend gọi API sang tên miền/cổng khác | Gọi bằng đường dẫn tương đối `/api/tacke` để cùng origin, đi qua Nginx |
| 3 | Trình duyệt báo **Mixed Content** | Trang HTTPS nhưng gọi API bằng `http://...` | Dùng đường dẫn tương đối (hoặc `https://`), không hard-code `http://` |
| 4 | Tiếng Việt trong JSON bị lỗi font | Thiếu charset trong header | Đặt `Content-Type: application/json; charset=utf-8` trong node `function` |
| 5 | Sửa Flow nhưng API vẫn trả kết quả cũ | Chưa bấm `Deploy` | Bấm `Deploy` sau mỗi lần chỉnh sửa |
| 6 | Sửa `index.html` nhưng giao diện không đổi | Trình duyệt hoặc Cloudflare cache | Nhấn `Ctrl + F5`, hoặc Cloudflare → Caching → Purge Cache |
| 7 | Giao diện Node-RED không tải/đứng kết nối | Thiếu cấu hình WebSocket (`Upgrade`) trong Nginx | Thêm `Upgrade` và `Connection` ở `nodered.conf` |

### 3. Kiến thức rút ra

Hiểu mô hình Client – Reverse Proxy – Backend: trình duyệt chỉ làm việc với một origin duy nhất, Nginx lo việc chuyển tiếp tới dịch vụ phía sau.

Hiểu bản chất lỗi **CORS** (khác origin) và **Mixed Content** (HTTPS gọi HTTP), cách tránh bằng đường dẫn tương đối và reverse proxy.

Hiểu cơ chế `proxy_pass` có và không có dấu `/` cuối sẽ cho kết quả định tuyến khác nhau.

Hiểu cách thiết kế một API REST đơn giản: định nghĩa endpoint, nhận tham số truy vấn (`query string`), xử lý dữ liệu và trả JSON chuẩn.

Hiểu cách dùng `fetch` bất đồng bộ (`async/await`), xử lý lỗi bằng `try/catch` và cập nhật DOM an toàn.

---
"# btwebchot" 
