# Deploying Estimator to a Linux Server

This guide covers deploying the Estimator application (Django + React) on a standard Linux server (Ubuntu/Debian) with Nginx, Gunicorn, and PostgreSQL.

---

## 1. Server Requirements

- Ubuntu 20.04+ or Debian 11+ (any modern Linux works)
- Python 3.10+
- Node.js 18+ (only needed during build)
- PostgreSQL 14+
- Nginx
- A domain name pointed to the server IP (optional but recommended)

---

## 2. Install System Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-venv python3-pip \
  postgresql postgresql-contrib nginx git curl
```

Install Node.js (needed to build the frontend):

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

---

## 3. Set Up PostgreSQL

```bash
sudo -u postgres psql
```

Inside the PostgreSQL shell:

```sql
CREATE DATABASE estimator;
CREATE USER estimator_user WITH PASSWORD 'your-strong-password';
ALTER ROLE estimator_user SET client_encoding TO 'utf8';
ALTER ROLE estimator_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE estimator_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE estimator TO estimator_user;
\q
```

---

## 4. Clone the Repository

```bash
cd /opt
sudo mkdir estimator && sudo chown $USER:$USER estimator
git clone https://github.com/your-org/estimator.git /opt/estimator
cd /opt/estimator
```

---

## 5. Set Up the Backend

```bash
python3 -m venv venv
source venv/bin/activate

pip install -r backend/requirements.txt
```

Create an environment file at `/opt/estimator/.env`:

```
SECRET_KEY=your-random-secret-key-here
DEBUG=false
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
DATABASE_URL=postgres://estimator_user:your-strong-password@localhost:5432/estimator
MEDIA_ROOT=/opt/estimator/media
```

Export these variables before running Django commands:

```bash
export $(grep -v '^#' .env | xargs)
```

Run migrations and collect static files:

```bash
python backend/manage.py migrate --noinput
python backend/manage.py collectstatic --noinput
python backend/manage.py createsuperuser
```

---

## 6. Build the Frontend

```bash
cd /opt/estimator/frontend
npm ci
VITE_API_BASE=/api VITE_MEDIA_BASE=/media npm run build
cd ..

# Copy built files into Django static directory
mkdir -p backend/staticfiles
cp -r frontend/dist/* backend/staticfiles/

# Re-run collectstatic to pick up frontend files
export $(grep -v '^#' .env | xargs)
python backend/manage.py collectstatic --noinput
```

---

## 7. Configure Gunicorn

Create a systemd service file at `/etc/systemd/system/estimator.service`:

```ini
[Unit]
Description=Estimator Gunicorn Service
After=network.target postgresql.service

[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/estimator
EnvironmentFile=/opt/estimator/.env
ExecStart=/opt/estimator/venv/bin/gunicorn wsgi:application \
  --bind 127.0.0.1:8000 \
  --workers 3 \
  --timeout 120
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Set file permissions and start the service:

```bash
sudo chown -R www-data:www-data /opt/estimator/media
sudo systemctl daemon-reload
sudo systemctl enable estimator
sudo systemctl start estimator
sudo systemctl status estimator
```

---

## 8. Configure Nginx

Create `/etc/nginx/sites-available/estimator`:

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    client_max_body_size 100M;

    location /static/ {
        alias /opt/estimator/backend/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location /media/ {
        alias /opt/estimator/media/;
        expires 7d;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
}
```

Enable the site and restart Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/estimator /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
```

---

## 9. HTTPS with Let's Encrypt (recommended)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Certbot will automatically configure Nginx for SSL and set up auto-renewal.

---

## 10. Updating the Application

```bash
cd /opt/estimator
git pull origin master

source venv/bin/activate
export $(grep -v '^#' .env | xargs)

pip install -r backend/requirements.txt
python backend/manage.py migrate --noinput

cd frontend && npm ci && VITE_API_BASE=/api VITE_MEDIA_BASE=/media npm run build && cd ..
cp -r frontend/dist/* backend/staticfiles/
python backend/manage.py collectstatic --noinput

sudo systemctl restart estimator
```

---

## Quick Reference

| Component   | Location / Command                          |
|-------------|---------------------------------------------|
| App code    | `/opt/estimator`                            |
| Env file    | `/opt/estimator/.env`                       |
| Media files | `/opt/estimator/media`                      |
| Logs        | `sudo journalctl -u estimator -f`           |
| Restart     | `sudo systemctl restart estimator`          |
| Nginx conf  | `/etc/nginx/sites-available/estimator`      |
| DB shell    | `sudo -u postgres psql -d estimator`        |
