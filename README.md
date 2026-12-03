# BÀI TẬP LỚN – LẬP TRÌNH WEB

| | |
|---|---|
| **Họ và tên** | Bùi Hoàng Long |
| **Mã sinh viên** | K235480106044 |
| **Lớp** | K59KTP.K01 |
| **Học phần** | Lập trình Web |
| **Trường** | Đại học Kỹ thuật Công nghiệp – Thái Nguyên |
| **Website 1** | https://web1.troll.id.vn |
| **Website 2 (API)** | https://web.troll.id.vn |
| **API** | https://web.troll.id.vn/api/tacke |

---

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

## Sơ đồ kiến trúc

```
Internet ──► Cloudflare ──(Tunnel)──► cloudflared ──► nginx ──┬─► web1 (static)  [web1.troll.id.vn]
                                                              ├─► web2 (static)  [web.troll.id.vn]
                                                              └─► /api/ ─► nodered:1880
                                   mariadb ◄── phpmyadmin (nội bộ 127.0.0.1:8081)
```

## Bước 1: Thiết lập môi trường Linux ảo hóa (WSL2 – Ubuntu)

```powershell
wsl --install -d Ubuntu
```

```bash
lsb_release -a
uname -a
```

![Bước 1 - Linux OS](images/01-linux-os.png)

## Bước 2: Cài đặt Docker và Docker Compose

```bash
sudo apt update && sudo apt install -y curl git nano
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
sudo service docker start
docker --version
docker compose version
docker run hello-world
```

![Bước 2 - Docker](images/02-docker-version.png)

## Bước 3: Tạo thư mục dự án (chứa họ tên và mã sinh viên)

```bash
mkdir -p ~/BTL_Web_BuiHoangLong_K235480106044
cd ~/BTL_Web_BuiHoangLong_K235480106044
mkdir -p nginx/conf.d web1 web2 nodered/data images
```

![Bước 3 - Thư mục dự án](images/03-folder.png)

## Bước 4: Cấu hình Cloudflare Tunnel với tên miền thật

1. Tên miền `troll.id.vn` được quản lý trên Cloudflare.
2. Zero Trust → Networks → Tunnels → Create a tunnel (Cloudflared) → lấy **token**, lưu vào tệp `.env`.
3. Thêm 2 Published application (Public Hostname):

| Hostname | Service |
|---|---|
| `web1.troll.id.vn` | `http://nginx:80` |
| `web.troll.id.vn` | `http://nginx:80` |

Cả hai hostname cùng trỏ về Nginx; Nginx phân biệt website bằng header `Host` (Virtual Host).

![Bước 4 - Cloudflare Tunnel](images/04-cloudflare-tunnel.png)

Tệp `.env` (không đưa lên GitHub, có trong `.gitignore`):

```env
TUNNEL_TOKEN=<token_tunnel>
MYSQL_ROOT_PASSWORD=<mat_khau>
```

## Bước 5: Tệp `docker-compose.yml`

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: btl_nginx
    restart: unless-stopped
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./web1:/usr/share/nginx/web1:ro
      - ./web2:/usr/share/nginx/web2:ro
    depends_on:
      - nodered

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
    ports:
      - "127.0.0.1:1880:1880"
    volumes:
      - ./nodered/data:/data

  mariadb:
    image: mariadb:11
    container_name: btl_mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
    ports:
      - "127.0.0.1:8081:80"
    depends_on:
      - mariadb

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    depends_on:
      - nginx

volumes:
  mariadb_data:
```

- `nginx`: web server / reverse proxy phục vụ 2 website.
- `nodered`: backend API (Bài tập 2).
- `mariadb` + `phpmyadmin`: cơ sở dữ liệu và công cụ quản trị (chỉ mở ở `127.0.0.1`).
- `cloudflared`: công khai dịch vụ ra Internet qua tên miền thật, không cần mở port.

![Bước 5 - docker-compose.yml](images/05-compose-file.png)

## Bước 6: Cấu hình Nginx Virtual Host – `nginx/conf.d/default.conf`

```nginx
# Website 1 - Bài tập 1 (trang tĩnh)
server {
    listen 80;
    server_name web1.troll.id.vn;
    root /usr/share/nginx/web1;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}

# Website 2 - Bài tập 2 (giao diện gọi API)
server {
    listen 80;
    server_name web.troll.id.vn;
    root /usr/share/nginx/web2;
    index index.html;
    location / { try_files $uri $uri/ =404; }

    # Reverse proxy: /api/ -> Node-RED (cùng origin => không lỗi CORS / Mixed Content)
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

![Bước 6 - Nginx](images/06-nginx-conf.png)

## Bước 7: Mã nguồn Website 1 – `web1/index.html`

Trang tĩnh hiển thị họ tên, MSSV, lớp, học phần (xem tệp `web1/index.html` trong repo).

```html
<table>
  <tr><td>Họ và tên:</td><td>Bùi Hoàng Long</td></tr>
  <tr><td>Mã sinh viên:</td><td>K235480106044</td></tr>
  <tr><td>Lớp:</td><td>K59KTP.K01</td></tr>
  <tr><td>Học phần:</td><td>Lập trình Web</td></tr>
</table>
```

## Bước 8: Khởi chạy hệ thống

```bash
sudo chown -R 1000:1000 nodered/data
docker compose up -d
docker compose ps
docker exec btl_nginx nginx -t
docker compose logs cloudflared | tail -n 10
```

![Bước 8 - docker compose ps](images/07-compose-ps.png)
![Bước 8 - Tunnel Healthy](images/08-tunnel-healthy.png)

## Bước 9: Kết quả vận hành Website 1 trên tên miền thật

Truy cập `https://web1.troll.id.vn`:

![Kết quả Website 1](images/09-web1-result.png)

## Tổng kết và bài học kinh nghiệm – Bài tập 1
<!-- Giữ lại các lỗi thực tế đã gặp, xóa dòng không gặp -->

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Docker không chạy sau khi mở lại WSL | Dịch vụ docker chưa được khởi động | `sudo service docker start` |
| Tunnel đã Healthy nhưng web báo lỗi 502 | Connector cũ chạy trực tiếp trên Windows không hiểu địa chỉ `nginx:80` | Gỡ `cloudflared` trên Windows (`cloudflared service uninstall`), dùng container `cloudflared` trong Docker |
| Vào tên miền ra 404 hoặc trang mặc định Nginx | `server_name` không khớp hostname | Sửa `server_name`, chạy `docker compose restart nginx` |
| Tunnel DOWN | Sai hoặc thiếu `TUNNEL_TOKEN` | Sửa `.env`, chạy `docker compose up -d --force-recreate cloudflared` |

**Kiến thức rút ra:**
- Docker Compose tạo mạng nội bộ nên các container gọi nhau bằng tên service (`nginx`, `nodered`).
- Virtual Host của Nginx phân biệt nhiều website cùng một cổng nhờ header `Host`.
- Cloudflare Tunnel công khai dịch vụ ra Internet bằng tên miền thật mà không cần mở port hay IP tĩnh.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

## Bước 1: Tạo API trong Node-RED

Mở Node-RED tại `http://localhost:1880`. Flow gồm 3 node nối nhau: **http in** (`GET /api/tacke`) → **function** → **http response** (status `200`). Flow được lưu tại `nodered/data/flows.json`.

![Flow Node-RED](images/10-nodered-flow.png)

## Bước 2: Thuật toán xử lý (node function)

```javascript
// Thuật toán: lọc money >= min, sắp xếp giảm dần, tính tổng & trung bình
const ds = [
  {name: 'Cốp', money: 123},
  {name: 'David', money: 456},
  {name: 'Lan', money: 300},
  {name: 'Minh', money: 780},
  {name: 'Hà', money: 50}
];
const min = Number(msg.req.query.min) || 0;
const kq = ds.filter(s => s.money >= min).sort((a, b) => b.money - a.money);
const tong = kq.reduce((t, s) => t + s.money, 0);
msg.payload = {
  ok: 1,
  msg: 'thành công',
  dssv: kq,
  tong: tong,
  trungbinh: kq.length ? Math.round(tong / kq.length) : 0
};
return msg;
```

- Nhận tham số `min` từ query string (`/api/tacke?min=200`).
- Lọc sinh viên có `money >= min`, sắp xếp giảm dần theo `money`.
- Trả về JSON đúng định dạng đề bài (`ok`, `msg`, `dssv`) và bổ sung `tong`, `trungbinh`.

![Node function](images/11-nodered-function.png)

## Bước 3: Định tuyến API qua Nginx (location + proxy_pass)

```nginx
location /api/ {
    proxy_pass http://nodered:1880/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

- Giao diện và API cùng một origin (`web.troll.id.vn`) nên **không có lỗi CORS**.
- Trang HTTPS gọi API bằng đường dẫn tương đối `/api/...` nên **không có lỗi Mixed Content**.

```bash
docker compose restart nginx
docker exec btl_nginx wget -qO- --header="Host: web.troll.id.vn" http://localhost/api/tacke
```

![Test API bằng lệnh](images/12-curl-api.png)

## Bước 4: Kết quả API trên tên miền thật

Truy cập `https://web.troll.id.vn/api/tacke`:

![API JSON](images/13-api-json.png)

Ví dụ phản hồi:

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {"name": "Minh", "money": 780},
    {"name": "David", "money": 456},
    {"name": "Lan", "money": 300},
    {"name": "Cốp", "money": 123},
    {"name": "Hà", "money": 50}
  ],
  "tong": 1709,
  "trungbinh": 342
}
```

## Bước 5: Tích hợp Frontend bằng `fetch` – `web2/index.html`

```javascript
async function loadData() {
  const min = document.getElementById('min').value || 0;
  try {
    const res = await fetch('/api/tacke?min=' + encodeURIComponent(min));
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const data = await res.json();
    if (data.ok !== 1) throw new Error(data.msg);
    // render bảng dssv, tổng và trung bình lên giao diện
  } catch (e) {
    // hiển thị lỗi
  }
}
```

![Mã nguồn JS](images/14-frontend-code.png)

## Bước 6: Kết quả vận hành Website 2 trên tên miền thật

Truy cập `https://web.troll.id.vn`:

![Website 2](images/15-web2-result.png)

Lọc với `min = 200`:

![Website 2 lọc](images/16-web2-filter.png)

## Tổng kết và bài học kinh nghiệm – Bài tập 2
<!-- Giữ lại các lỗi thực tế đã gặp, xóa dòng không gặp -->

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `502 Bad Gateway` ở `/api/` | Nginx không gọi được Node-RED (sai tên container/cổng hoặc chưa chạy) | Dùng `http://nodered:1880`, kiểm tra `docker compose ps` |
| Node-RED không lưu được flow (`EACCES`) | Thư mục `nodered/data` sai quyền | `sudo chown -R 1000:1000 nodered/data` |
| API trả 404 | Sai `url` ở node http in hoặc chưa Deploy | Đặt URL `/api/tacke`, bấm Deploy |
| Lỗi CORS khi gọi API khác origin | Trình duyệt chặn truy cập khác origin | Dùng reverse proxy để cùng origin (`location /api/`) |
| Lỗi Mixed Content | Trang HTTPS gọi API HTTP | Gọi bằng đường dẫn tương đối `/api/...` |

**Kiến thức rút ra:**
- Node-RED xây dựng REST API nhanh với `http in` → `function` → `http response`.
- Reverse proxy giúp ẩn backend và tránh lỗi CORS/Mixed Content.
- `fetch` + `async/await` lấy JSON và render động lên giao diện.

---

# CẤU TRÚC DỰ ÁN

```
BTL_Web_BuiHoangLong_K235480106044/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── chay.sh
├── README.md
├── images/
├── nginx/conf.d/default.conf
├── nodered/data/flows.json
├── web1/index.html
└── web2/index.html
```
