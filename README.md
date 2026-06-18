# Cloudflare Tunnel + DNS cho doanhao.click trên Linux

## Ví dụ

| Tên miền | Cổng |
|-----------|--------|
| doanhao.click | 7860 |
| api.doanhao.click | 3000 |
| music.doanhao.click | 8080 |
| ai.doanhao.click | 7861 |

## 1. Cài cloudflared

```bash
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb
cloudflared --version
```

## 2. Đăng nhập Cloudflare

```bash
cloudflared tunnel login
mkdir -p ~/.cloudflared
mv ~/Downloads/cert.pem ~/.cloudflared/
ls ~/.cloudflared
```

## 3. Tạo Tunnel

```bash
cloudflared tunnel create doanhao-click
cloudflared tunnel list
```

## 4. Tạo DNS

```bash
cloudflared tunnel route dns doanhao-click doanhao.click
cloudflared tunnel route dns doanhao-click api.doanhao.click
cloudflared tunnel route dns doanhao-click music.doanhao.click
cloudflared tunnel route dns doanhao-click ai.doanhao.click
```

## 5. Tạo config.yml

```yaml
tunnel: YOUR_TUNNEL_ID
credentials-file: /home/USER/.cloudflared/YOUR_TUNNEL_ID.json

ingress:
  - hostname: doanhao.click
    service: http://localhost:7860

  - hostname: api.doanhao.click
    service: http://localhost:3000

  - hostname: music.doanhao.click
    service: http://localhost:8080

  - hostname: ai.doanhao.click
    service: http://localhost:7861

  - service: http_status:404
```

## 6. Chạy Tunnel

```bash
cloudflared tunnel run doanhao-click
```

## 7. Cài service

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
sudo systemctl status cloudflared
```

## 8. Thêm subdomain mới

```bash
cloudflared tunnel route dns doanhao-click chat.doanhao.click
```

```yaml
- hostname: chat.doanhao.click
  service: http://localhost:5000
```

```bash
sudo systemctl restart cloudflared
```

## 9. Xóa một subdomain

Xóa cấu hình trong `config.yml`, xóa DNS record trên Cloudflare rồi:

```bash
sudo systemctl restart cloudflared
```

## 10. Xóa Tunnel hoàn toàn

```bash
cloudflared tunnel list
cloudflared tunnel delete doanhao-click
```

Dọn file:

```bash
rm ~/.cloudflared/*.json
rm ~/.cloudflared/config.yml
```

Tắt service:

```bash
sudo systemctl stop cloudflared
sudo systemctl disable cloudflared
```

## Lệnh hữu ích

```bash
cloudflared tunnel list
cloudflared tunnel info doanhao-click
journalctl -u cloudflared -f
dig doanhao.click
curl -I https://doanhao.click
```
