| | |
| --- | --- |
| **Họ và tên** | Trương Văn Hải |
| **Mã sinh viên** | K235480106021 |
| **Lớp** | K59KMT.K01 |
| **Học phần** | Lập trình Web |
| **Giảng viên** | Đỗ Duy Cốp |
## BÀI TẬP 1: Hạ tầng + đa tên miền
# Bước 1. Dựng môi trường Linux (chọn WSL cho nhanh nhất)
Máy dùng Windows 11 với WSL2, bản phân phối Ubuntu 26.04.1 LTS (nhân 6.18.33.2-microsoft-standard-WSL2).
```
wsl -l -v
lsb_release -a
```
<img width="1917" height="1011" alt="Screenshot 2026-12-03 222624" src="https://github.com/user-attachments/assets/437fb7d6-8560-4083-9688-eed8dbe9abad" />

# Bước 2 – Cài Docker và Docker Compose
--Cập nhật hệ thống và cài công cụ:

```
sudo apt update && sudo apt install -y ca-certificates curl git
```
<img width="1917" height="1018" alt="Screenshot 2026-12-03 223510" src="https://github.com/user-attachments/assets/f3036ecb-7a9a-4c4b-a48f-c26034e62195" />
<img width="1917" height="1021" alt="Screenshot 2026-12-03 223741" src="https://github.com/user-attachments/assets/390f53c1-de8a-47b0-93ce-67dce07aed5e" />

--Cài Docker:

```
curl -fsSL https://get.docker.com | sudo sh
```
<img width="1917" height="1018" alt="Screenshot 2026-12-03 223510" src="https://github.com/user-attachments/assets/765009e2-3e33-41be-999a-790c6c4fcebe" />

# BƯỚC 3: Tải repo về và tạo cấu trúc thư mục
```
cd ~
git clone https://github.com/truonghai010205/BTL_Web_TRUONGVANHAI_-K235480106021.git
cd BTL_Web_TRUONGVANHAI_K235480106021
```
<img width="1917" height="312" alt="Screenshot 2026-12-03 231415" src="https://github.com/user-attachments/assets/7ba0d6d2-7f07-4f12-a99e-f19431475a92" />

--Tạo các thư mục:
```
mkdir -p nginx/conf.d sites/site1 sites/site2 nodered mariadb images
```
<img width="982" height="122" alt="Screenshot 2026-12-03 231443" src="https://github.com/user-attachments/assets/5bbdf19e-5f54-4f0d-9818-71b324903c1b" />

# BƯỚC 4: Tạo file mật khẩu và file bỏ qua khi push

```
echo "MYSQL_ROOT_PASSWORD=truonghai@123" > .env
printf ".env\nmariadb/\n" > .gitignore
```

<img width="1671" height="657" alt="Screenshot 2026-12-03 232549" src="https://github.com/user-attachments/assets/a9bde569-1ad0-4c42-8fda-c178a139c589" />

# BƯỚC 5: Tạo file docker-compose.yml

```
nano docker-compose.yml
```

```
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
```

--Giải thích :

nginx: web server, phục vụ 2 website và chuyển tiếp API.
nodered: nơi viết API ở Bài 2.
mariadb: cơ sở dữ liệu.
phpmyadmin: giao diện web quản lý MariaDB.
networks: cho các container nhìn thấy nhau bằng tên (ví dụ nginx gọi nodered).

<img width="1920" height="1080" alt="Screenshot 2026-12-03 232952" src="https://github.com/user-attachments/assets/7c85902e-97e0-4a25-890e-dbb05eb67a69" />

# BƯỚC 6: Tạo 2 trang web
--Website 1
```
nano sites/site1/index.html
```

```
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Website 1 - BTL Lập trình Web</title>
  <style>
    body{font-family:Arial,sans-serif;background:#f0f4ff;display:flex;justify-content:center;padding:60px}
    .card{background:#fff;padding:32px 48px;border-radius:12px;box-shadow:0 4px 16px #0002;text-align:center}
    h1{color:#1a56db}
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
```
<img width="1917" height="452" alt="Screenshot 2026-12-03 233521" src="https://github.com/user-attachments/assets/1ac5389b-6a5c-402e-bbb2-23b088ebd7a3" />

--Website 2
```
sed 's/WEBSITE 1/WEBSITE 2/; s/Website 1/Website 2/' sites/site1/index.html > sites/site2/index.html
ls sites/site1 sites/site2
```

<img width="1917" height="562" alt="Screenshot 2026-12-03 233627" src="https://github.com/user-attachments/assets/8b7f9099-3a4a-4c95-b42c-53ad5364ba54" />

# BƯỚC 7: Cấu hình Nginx cho 2 website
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
    location / { try_files $uri $uri/ =404; }
}

# Website 2
server {
    listen 80;
    server_name web2.test;
    root /usr/share/nginx/sites/site2;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
```

<img width="1917" height="562" alt="Screenshot 2026-12-03 233627" src="https://github.com/user-attachments/assets/2d4055bb-b4a7-4923-a94c-5b9158ea0377" />

| Dòng | Ý nghĩa |
| --- | --- |
| `listen 80;` | Nginx lắng nghe cổng 80 (HTTP) |
| `server_name web1.test;` | Khối này chỉ xử lý khi trình duyệt gõ đúng tên miền `web1.test` |
| `root /usr/share/nginx/sites/site1;` | Thư mục chứa website, là đường dẫn **bên trong container** (ánh xạ từ `./sites/site1` nhờ `volumes` ở Bước 6) |
| `index index.html;` | Trang mặc định khi vào tên miền |
| `try_files $uri $uri/ =404;` | Tìm file theo đường dẫn yêu cầu, không có thì trả lỗi 404 |

Hai khối `server` cùng cổng 80 nhưng khác `server_name` và `root`, nên cùng một Nginx phục vụ được **2 website độc lập trên 2 tên miền khác nhau.**

# BƯỚC 7: Sửa file hosts trên Windows
Sử dụng Notepad(ở chế đội Admin) để thêm dòng:
```
127.0.0.1   web1.test
127.0.0.1   web2.test
```
<img width="681" height="598" alt="image" src="https://github.com/user-attachments/assets/44217090-8966-4ab1-8431-55395a7265ef" />

# BƯỚC 8: Chạy hệ thống
```
docker compose up -d
docker compose ps
```
<img width="1917" height="1018" alt="Screenshot 2026-12-04 000202" src="https://github.com/user-attachments/assets/5607b186-34cb-495b-b130-52161c726747" />

# Bước 9: Mở 2 website trên trình duyệt (Windows)
--Mở Chrome/Edge, gõ rõ chữ http://:
```
http://web1.test
http://web2.test
```
Mỗi trang phải hiện thông tin TRƯƠNG VĂN HẢI, K235480106021, K59.KTP.K01, LẬP TRÌNH WEB.
<img width="1910" height="1021" alt="Screenshot 2026-12-04 000405" src="https://github.com/user-attachments/assets/2cad41fb-ac13-4b8a-b671-944aa7941561" />
<img width="1917" height="1016" alt="Screenshot 2026-12-04 000415" src="https://github.com/user-attachments/assets/86d7bac6-9532-4491-965e-b60c54ecdf80" />

## Tổng kết và bài học kinh nghiệm (Bài 1)

| Lỗi / vấn đề | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| `docker: command not found` | Ubuntu mới cài chưa có Docker | Cài `docker.io`, `docker-compose-v2`, thêm user vào nhóm docker |
| Cloudflare báo tên miền *Pending* | Nameserver mới đang lan truyền, Google DNS vẫn trả nameserver cũ của TENTEN | Chờ và kiểm tra bằng `nslookup` qua 1.1.1.1 tới khi Active |
| Nút Continue khi tạo tunnel bị khoá | Cloudflare chờ connector kết nối | Thêm route ở tab Routes của tunnel trước |
| Service trỏ `localhost` sẽ lỗi 502 | localhost là chính container cloudflared | Dùng `http://nginx:80` (tên dịch vụ Docker) |
| Web sập khi đóng Ubuntu (530/1033) | WSL tự tắt khi không còn tiến trình | Script Startup giữ Ubuntu chạy nền |

**Kiến thức rút ra:** Docker Compose dựng toàn bộ hệ thống bằng một lệnh, các dịch vụ gọi nhau bằng tên; Nginx chọn website theo header `Host`; Cloudflare Tunnel đưa dịch vụ lên Internet có HTTPS mà không cần IP tĩnh hay mở cổng router.


## Bài 2: REST API với Node-RED
# Bước 1: Mở Node-RED
--Kiểm tra container đang chạy:
```
cd ~/BTL_Web_TRUONGVANHAI_K235480106021
docker compose ps
```
<img width="1917" height="473" alt="Screenshot 2026-12-04 001127" src="https://github.com/user-attachments/assets/153a9cca-3523-423f-98fb-838c62fb06aa" />

<img width="1913" height="1012" alt="image" src="https://github.com/user-attachments/assets/fef742ba-9133-41c5-ae64-3a2bac487c3c" />

# Bước 2: Tạo flow gồm 3 node
--Nối theo thứ tự http in → function → http response.
<img width="1917" height="1017" alt="Screenshot 2026-12-04 003606" src="https://github.com/user-attachments/assets/0d3e764e-22cc-4142-b232-1f9c61273706" />

-Node 1: http in (bấm đúp để cấu hình)
```
Method: GET
URL: /api/tacke
```
-Node 2: function(đặt tên "Xu ly du lieu")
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
<img width="1917" height="1020" alt="Screenshot 2026-12-04 001959" src="https://github.com/user-attachments/assets/b711d1ed-5244-4749-8de9-a6cec5eb3989" />

-Node 3: http response: để trống mọi thứ.

# Bước 3: Cấu hình Nginx reverse proxy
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

<img width="1917" height="1020" alt="Screenshot 2026-12-04 003119" src="https://github.com/user-attachments/assets/db42e6d8-4002-4c99-bfed-e6873d41d617" />

--Test lại
```
curl http://localhost:1880/api/tacke
curl "http://localhost:1880/api/tacke?min=200"
curl -H "Host: web1.test" http://localhost/api/tacke
```
<img width="1907" height="306" alt="Screenshot 2026-12-04 003345" src="https://github.com/user-attachments/assets/79d736d0-2ca2-4950-9666-4483522d01ff" />
<img width="1917" height="1025" alt="Screenshot 2026-12-04 003448" src="https://github.com/user-attachments/assets/325c33ec-c5c1-42bd-942d-92c8a56e1663" />

# Bước 4: Viết trang web gọi API
--thư mục dự án:
```
nano sites/site1/index.html
```
Bỏ hết nội dung cũ cho nội dung ở dưới vào:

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
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4b144871-77ae-4db1-9c46-859c6250ce34" />

# Bước 5: Kiểm tra trên trình duyệt (Windows)

--Gõ rõ http://:
```
http://web1.test/api/tacke thấy JSON. 📸 Chụp.
http://web1.test thấy bảng 5 sinh viên, sắp xếp giảm dần theo money.
```
<img width="1917" height="1007" alt="Screenshot 2026-12-04 010051" src="https://github.com/user-attachments/assets/d2129d19-f8ee-4a93-9843-e93d2af742da" />

## Tổng kết và bài học kinh nghiệm (Bài 2)

| Vấn đề | Cách giải quyết |
| --- | --- |
| Trình soạn Node-RED công khai qua nodered.*, ai cũng sửa được flow | Bật `adminAuth` với mật khẩu băm bcrypt qua biến môi trường; chưa đăng nhập trả 401 |
| Xếp loại theo ngưỡng cố định không phản ánh mặt bằng nhóm | Xếp loại tương đối theo trung bình cả nhóm |
| Tham số sai dễ cho kết quả khó hiểu (NaN, top âm...) | Kiểm tra từng tham số, trả `ok: 0` + HTTP 400 kèm thông báo rõ |
| Sắp xếp tên tiếng Việt sai thứ tự khi so sánh thường | Dùng `localeCompare(..., 'vi')` |
| Gọi API từ trang khác nguồn sẽ gặp CORS / Mixed Content | Đặt API sau cùng reverse proxy với trang, gọi bằng đường dẫn tương đối |

**Kiến thức rút ra:** Node-RED dựng API nhanh nhưng phải bảo vệ trình soạn trước khi công khai; reverse proxy cùng nguồn là cách đơn giản nhất tránh CORS; dữ liệu đầu vào luôn phải được kiểm tra.








