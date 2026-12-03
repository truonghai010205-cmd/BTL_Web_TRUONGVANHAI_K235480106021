| | |
| --- | --- |
| **Họ và tên** | Trương Văn Hải |
| **Mã sinh viên** | K235480106021 |
| **Lớp** | K59KTP.K01 |
| **Học phần** | Lập trình Web |
| **Giảng viên** | Đỗ Duy Cốp |

## Bài tập 1: HẠ TẦNG MÁY CHỦ VÀ MULTI-DOMAIN HOSTING
# Bước 1 – Môi trường Linux (WSL2)
```powershell
wsl -l -v
```

```
lsb_release -a
uname -r
```
<img width="1917" height="1011" alt="image" src="https://github.com/user-attachments/assets/fe1d3576-38e2-4390-8548-ad2b80d1bfae" />
# Bước 2 – Cài Docker và Docker Compose
--Cập nhật hệ thống và cài công cụ, nhập mật khẩu khi Ubuntu khi được hỏi

```
sudo apt update && sudo apt install -y ca-certificates curl git
```


--Cài Docker:
```
curl -fsSL https://get.docker.com | sudo sh
```

<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/b33887e9-bde8-45a8-976a-bc4d18cfca2c" />
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/4a9c0be0-9397-404a-8611-2d3514a8f896" />
# BƯỚC 3: Cài Docker và Docker Compose
--Cho phép dùng docker không cần sudo:

```
sudo apt install -y util-linux-extra
newgrp docker
```
<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/0d016f33-171d-49a9-ba74-bcd16565fef0" />

--Kiểm tra Docker hoạt động
Sau khi groups có docker, chạy:

```
docker --version
docker compose version
docker run hello-world
```
<img width="1917" height="632" alt="image" src="https://github.com/user-attachments/assets/af8175ed-68b3-4432-92d1-0e45d53b85db" />
# BƯỚC 4: Tải repo về và tạo cấu trúc thư mục
--Tải repo về và tạo cấu trúc thư mục

```
cd ~
git clone https://github.com/TENGITHUB/BTL_Web_TRUONGVANHAI_K235480106021.git
cd BTL_Web_TRUONGVANHAI_K235480106021
```
<img width="1475" height="512" alt="image" src="https://github.com/user-attachments/assets/59a44eb5-28ba-4714-92ae-62a7a37cb271" />

--Tạo các thư mục:

```
mkdir -p nginx/conf.d sites/site1 sites/site2 nodered mariadb images
echo "# BTL_Web_TRUONGVANHAI_K235480106021" > README.md
```
<img width="1917" height="312" alt="image" src="https://github.com/user-attachments/assets/4d301f23-b4be-405e-ba64-446c5a5b569d" />

--Kiếm tra lại
```
ls
```
<img width="982" height="122" alt="image" src="https://github.com/user-attachments/assets/2696adf9-2b99-404e-81bd-f19f0e3960b5" />
# BƯỚC 5: Tạo file .env và .gitignore
--Tạo file .env (chứa mật khẩu database)

```
echo "MYSQL_ROOT_PASSWORD=haitruong@123" > .env
```

--Tạo file .gitignore (báo Git đừng đưa file nào lên GitHub)

```
printf ".env\nmariadb/\n" > .gitignore
```
--Danh sách phải có .gitignore và README.md, không có .env. Rồi:
```
git commit -m "Them gitignore va cap nhat README"
git push
```
<img width="1671" height="657" alt="image" src="https://github.com/user-attachments/assets/d08f9e3c-c308-4b35-8017-c8915e2a2577" />

# Bước 6: tạo docker-compose.yml.
--Tạo file
```
cat > docker-compose.yml << 'EOF'
services:
  nginx:
    image: nginx:alpine
    container_name: btl_nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites:/usr/share/nginx/sites:ro
    depends_on:
      - nodered
    networks: [btlnet]

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./nodered:/data
    ports:
      - "1880:1880"
    networks: [btlnet]

  mariadb:
    image: mariadb:11
    container_name: btl_mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - ./mariadb:/var/lib/mysql
    networks: [btlnet]

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    networks: [btlnet]

networks:
  btlnet:
EOF
```
<img width="1917" height="945" alt="image" src="https://github.com/user-attachments/assets/9902bcec-b765-4162-81d2-0f28a7e45590" />

--Kiểm tra file
```
cat docker-compose.yml
docker compose config > /dev/null && echo "File hop le"
```
<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/05182f2b-9969-437c-82fc-919b7a463aab" />

# BƯỚC 7: Tạo 2 trang web
--Tạo Website 1
```
cat > sites/site1/index.html << 'EOF'
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Website 1 - BTL Lập trình Web</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f0f4ff; display: flex; justify-content: center; padding: 60px; }
    .card { background: #fff; padding: 32px 48px; border-radius: 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.15); text-align: center; }
    h1 { color: #1a56db; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 1</h1>
    <p><b>Họ tên:</b> TRƯƠNG VĂN HẢI</p>
    <p><b>Mã sinh viên:</b> K235480106021</p>
    <p><b>Lớp:</b> K59.KTP.K01</p>
    <p><b>Môn:</b> LẬP TRÌNH WEB</p>
  </div>
</body>
</html>
EOF
```
<img width="1917" height="452" alt="image" src="https://github.com/user-attachments/assets/ab350798-4e13-4bd2-8a10-169c1c00e3db" />


--Tạo Website 2
```
cat > sites/site2/index.html << 'EOF'
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Website 2 - BTL Lập trình Web</title>
  <style>
    body { font-family: Arial, sans-serif; background: #fff4e6; display: flex; justify-content: center; padding: 60px; }
    .card { background: #fff; padding: 32px 48px; border-radius: 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.15); text-align: center; }
    h1 { color: #d9480f; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 2</h1>
    <p><b>Họ tên:</b> TRƯƠNG VĂN HẢI</p>
    <p><b>Mã sinh viên:</b> K235480106021</p>
    <p><b>Lớp:</b> K59.KTP.K01</p>
    <p><b>Môn:</b> LẬP TRÌNH WEB</p>
  </div>
</body>
</html>
EOF
```
<img width="1917" height="562" alt="image" src="https://github.com/user-attachments/assets/782de8a4-4994-488e-a444-416ae9cc792e" />


--Kiểm tra
```
ls sites/site1 sites/site2
cat sites/site1/index.html
```

# Bước 8: cấu hình Nginx cho 2 virtual host.
--Tạo file cấu hình

```
cat > nginx/conf.d/default.conf << 'EOF'
# Website 1
server {
    listen 80;
    server_name web1.test;
    root /usr/share/nginx/sites/site1;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}

# Website 2
server {
    listen 80;
    server_name web2.test;
    root /usr/share/nginx/sites/site2;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```
-- Kiểm tra
```
cat nginx/conf.d/default.conf
```

<img width="1912" height="517" alt="image" src="https://github.com/user-attachments/assets/11242252-2dec-472f-b164-5b682666b446" />

| Dòng | Ý nghĩa |
| --- | --- |
| `listen 80;` | Nginx lắng nghe cổng 80 (HTTP) |
| `server_name web1.test;` | Khối này chỉ xử lý khi trình duyệt gõ đúng tên miền `web1.test` |
| `root /usr/share/nginx/sites/site1;` | Thư mục chứa website, là đường dẫn **bên trong container** (ánh xạ từ `./sites/site1` nhờ `volumes` ở Bước 6) |
| `index index.html;` | Trang mặc định khi vào tên miền |
| `try_files $uri $uri/ =404;` | Tìm file theo đường dẫn yêu cầu, không có thì trả lỗi 404 |

Hai khối `server` cùng cổng 80 nhưng khác `server_name` và `root`, nên cùng một Nginx phục vụ được **2 website độc lập trên 2 tên miền khác nhau.**

# Bước 9: Sửa file hosts trên Windows
--mở PowerShell bằng quyền Administrator rồi chạy:

```
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "`n127.0.0.1   web1.test`n127.0.0.1   web2.test"
Get-Content C:\Windows\System32\drivers\etc\hosts | Select-Object -Last 5
```
<img width="1917" height="200" alt="image" src="https://github.com/user-attachments/assets/ff7da4dc-a512-4ce4-bec3-fea47582f0f4" />

# Bước 10: Chạy hệ thống (trong Ubuntu)
```
docker compose up -d
docker compose ps
```
<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/8e99b5be-740e-4418-aaaa-5f7a20e31709" />

# Bước 11: Mở 2 website trên trình duyệt
--Mở Chrome/Edge, gõ rõ chữ http://:
```
http://web1.test
http://web2.test
```
Mỗi trang phải hiện thông tin TRƯƠNG VĂN HẢI, K235480106021, K59.KTP.K01, LẬP TRÌNH WEB.
<img width="1910" height="1021" alt="image" src="https://github.com/user-attachments/assets/c12480e8-e6f5-45b7-b810-4bdc4cb8735b" />
<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/f6316361-be24-4f52-a50d-aadb6bb6b0a3" />

# Tổng kết và bài học kinh nghiệm (Bài 1)

| Lỗi / vấn đề | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| `docker: command not found` | Ubuntu mới cài chưa có Docker | Cài `docker.io`, `docker-compose-v2`, thêm user vào nhóm docker |
| Cloudflare báo tên miền *Pending* | Nameserver mới đang lan truyền, Google DNS vẫn trả nameserver cũ của TENTEN | Chờ và kiểm tra bằng `nslookup` qua 1.1.1.1 tới khi Active |
| Nút Continue khi tạo tunnel bị khoá | Cloudflare chờ connector kết nối | Thêm route ở tab Routes của tunnel trước |
| Service trỏ `localhost` sẽ lỗi 502 | localhost là chính container cloudflared | Dùng `http://nginx:80` (tên dịch vụ Docker) |
| Web sập khi đóng Ubuntu (530/1033) | WSL tự tắt khi không còn tiến trình | Script Startup giữ Ubuntu chạy nền |

**Kiến thức rút ra:** Docker Compose dựng toàn bộ hệ thống bằng một lệnh, các dịch vụ gọi nhau bằng tên; Nginx chọn website theo header `Host`; Cloudflare Tunnel đưa dịch vụ lên Internet có HTTPS mà không cần IP tĩnh hay mở cổng router.

## Bài tập 2: REST API với Node-RED
# Bước 1: Mở Node-RED
--Kiểm tra container đang chạy:
```
cd ~/BTL_Web_TRUONGVANHAI_K235480106021
docker compose ps
```
<img width="1917" height="473" alt="image" src="https://github.com/user-attachments/assets/ff851f28-fef2-4699-815e-07d4deeddc39" />
<img width="1917" height="1015" alt="image" src="https://github.com/user-attachments/assets/8596d0a6-ee3d-45a3-981d-5b897c54904d" />

# Bước 2: Tạo flow gồm 3 node
--Kéo từ thanh bên trái vào vùng làm việc, rồi nối theo thứ tự http in → function → http response.
-Node 1: http in 

```
Method: GET
URL: /api/tacke
```
-Node 2: function

```
// Dữ liệu gốc
let ds = [
  { name: "Cốp",   money: 123 },
  { name: "David", money: 456 },
  { name: "Hải",   money: 300 },
  { name: "Lan",   money: 80  }
];

// Thuật toán: lọc theo ?min=, sắp xếp giảm dần theo money
let min = parseInt(msg.req.query.min) || 0;
let kq = ds.filter(s => s.money >= min)
           .sort((a, b) => b.money - a.money);

msg.statusCode = 200;
msg.headers = { "Content-Type": "application/json; charset=utf-8" };
msg.payload = {
  ok: 1,
  msg: "thành công",
  dssv: kq
};
return msg;
```
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/b5f78a00-6706-45ba-aceb-8b668ba81b77" />
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/154ebe03-6a02-4036-b764-db5804b70846" />

-Node 3: http response: để trống mọi thứ.

# Bước 3: Test API trực tiếp
```
curl http://localhost:1880/api/tacke
curl "http://localhost:1880/api/tacke?min=200"
```
<img width="1917" height="565" alt="image" src="https://github.com/user-attachments/assets/e51e72ce-b0ce-4fae-b22c-6f0969a182b0" />

# Bước 4: Cấu hình Nginx reverse proxy
--Mở file cấu hình Nginx 
```
nano nginx/conf.d/default.conf
```

```
# Website 1
server {
    listen 80;
    server_name web1.test;
    root /usr/share/nginx/sites/site1;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/20d47a4f-a0c2-42d4-8b6f-42dc3ebc2eac" />

--Kiểm tra cú pháp và nạp lại
<img width="1917" height="168" alt="image" src="https://github.com/user-attachments/assets/f5a3a260-8be2-4f78-891b-17a0c835fbcc" />

--Test API qua Nginx
```
curl -H "Host: web1.test" http://localhost/api/tacke
```
<img width="1907" height="306" alt="image" src="https://github.com/user-attachments/assets/e7e37407-bd64-41df-ba87-50df3b888cd3" />

# Bước 5: Viết trang web gọi API
--Trong Ubuntu, thư mục dự án:
```
nano sites/site1/index.html
```
-Xóa dòng code cũ và cho dòng mới ở dưới vào thư mục:

```
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Website 1 - TRƯƠNG VĂN HẢI</title>
  <style>
    body{font-family:Arial,sans-serif;background:#f4f6f9;padding:30px}
    .card{background:#fff;padding:25px 35px;border-radius:12px;box-shadow:0 2px 10px #0002;max-width:700px;margin:auto}
    h1{color:#198754}
    table{width:100%;border-collapse:collapse;margin-top:15px}
    th,td{border:1px solid #ccc;padding:8px;text-align:left}
    th{background:#198754;color:#fff}
    input,button{padding:8px;margin-right:6px}
  </style>
</head>
<body>
<div class="card">
  <h1>WEBSITE 1 - BÀI TẬP LỚN</h1>
  <p><b>TRƯƠNG VĂN HẢI</b> | K235480106021 | K59.KTP.K01 | LẬP TRÌNH WEB</p>
  <hr>
  <h3>Danh sách sinh viên (từ API Node-RED)</h3>
  <input type="number" id="min" placeholder="Lọc money tối thiểu">
  <button onclick="loadData()">Tải dữ liệu</button>
  <p id="status"></p>
  <table id="tbl" hidden>
    <thead><tr><th>#</th><th>Tên</th><th>Money</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

<script>
async function loadData() {
  const status = document.getElementById("status");
  const tbl = document.getElementById("tbl");
  const min = document.getElementById("min").value || 0;
  status.textContent = "Đang tải...";
  try {
    const res = await fetch(`/api/tacke?min=${min}`);
    if (!res.ok) throw new Error("HTTP " + res.status);
    const data = await res.json();
    if (data.ok !== 1) throw new Error(data.msg);
    const tbody = tbl.querySelector("tbody");
    tbody.innerHTML = "";
    data.dssv.forEach((sv, i) => {
      tbody.insertAdjacentHTML("beforeend",
        `<tr><td>${i + 1}</td><td>${sv.name}</td><td>${sv.money}</td></tr>`);
    });
    tbl.hidden = false;
    status.textContent = "Trạng thái: " + data.msg;
  } catch (e) {
    status.textContent = "Lỗi: " + e.message;
  }
}
loadData();
</script>
</body>
</html>
```

# Bước 6: Kiểm tra trên trình duyệt
--Gõ rõ http://:
```
http://web1.test/api/tacke thấy JSON. 📸 Chụp.
http://web1.test thấy bảng 5 sinh viên, sắp xếp giảm dần theo money
```
<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/754e136d-0d89-4151-9523-1b00fbc50f8c" />









