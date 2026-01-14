# Django loyihasini serverga yuklash (Deployment Guide)

Ushbu hujjat **Django loyihasini Ubuntu 22.04+ serverga joylash** uchun mo‘ljallangan.  
Serverda **Gunicorn + Nginx** orqali loyihani ishga tushirish bosqichlari keltirilgan.

---

## Talablar (Requirements)

- Ubuntu 22.04 yoki undan yuqori
- Python 3
- Git
- Nginx

---

## 1-qadam: Serverni tayyorlash

Avval serverni yangilaymiz va kerakli paketlarni o‘rnatamiz:

```bash
sudo apt update
sudo apt install python3-pip python3-venv nginx curl git
```

---

## 2-qadam: Loyihani sozlash va virtual muhit

### Loyihani yuklash

```bash
git clone <repository_url>
cd loyiha_nomi
```

### Virtual muhit yaratish va faollashtirish

```bash
python3 -m venv venv
source venv/bin/activate
```

### Kerakli kutubxonalarni o‘rnatish

```bash
pip install django gunicorn psycopg2-binary
```

> **Eslatma:** Agar PostgreSQL ishlatilmasa, `psycopg2-binary` majburiy emas.

---

### `settings.py` sozlamalari

```python
DEBUG = False

ALLOWED_HOSTS = [
    'sizning_domeningiz.uz',
    'server_ip_manzili'
]

STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
```

Statik fayllarni yig‘ish:

```bash
python manage.py collectstatic
```

---

## 3-qadam: Gunicorn sozlash (Systemd)

Gunicorn servis faylini yarating:

```bash
sudo nano /etc/systemd/system/gunicorn.service
```

Fayl ichiga quyidagilarni yozing:

```ini
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/loyiha_nomi
ExecStart=/home/ubuntu/loyiha_nomi/venv/bin/gunicorn \
    --workers 3 \
    --bind unix:/home/ubuntu/loyiha_nomi/app.sock \
    core.wsgi:application

[Install]
WantedBy=multi-user.target
```

Gunicornni ishga tushiring:

```bash
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```

Holatini tekshirish:

```bash
sudo systemctl status gunicorn
```

---

## 4-qadam: Nginx sozlash

Nginx konfiguratsiya faylini yarating:

```bash
sudo nano /etc/nginx/sites-available/loyiha_nomi
```

Ichiga quyidagilarni yozing:

```nginx
server {
    listen 80;
    server_name sizning_domeningiz.uz;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/loyiha_nomi/app.sock;
    }

    location /static/ {
        alias /home/ubuntu/loyiha_nomi/static/;
    }
}
```

Konfiguratsiyani yoqing va Nginxni qayta ishga tushiring:

```bash
sudo ln -s /etc/nginx/sites-available/loyiha_nomi /etc/nginx/sites-enabled
sudo nginx -t
sudo systemctl restart nginx
```

---

## Yakuniy tekshiruv

- Domen yoki IP orqali sayt ochilishini tekshiring
- Agar xatolik bo‘lsa:

```bash
sudo journalctl -u gunicorn
sudo tail -f /var/log/nginx/error.log
```

---

## Muallif

Deployment qo‘llanma — **Django loyihalar uchun**  
Ubuntu + Gunicorn + Nginx asosida 🚀

