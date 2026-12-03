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

--Tải repo về và tạo cấu trúc thư mục

```
cd ~
git clone https://github.com/TENGITHUB/BTL_Web_TRUONGVANHAI.git
cd BTL_Web_TRUONGVANHAI
```

