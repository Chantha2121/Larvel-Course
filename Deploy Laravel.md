Here’s a **clean Markdown document** for deploying a Laravel app on Heroku using **MySQL (ClearDB)** 👇

---

# 📄 Laravel Deployment on Heroku with MySQL

## 🧰 Requirements

* PHP >= 8.x
* Composer
* Git
* Heroku CLI
* Laravel project ready

---

## 🔐 1. Login to Heroku

```bash
heroku login
```

---

## 📁 2. Prepare Laravel Project

### Create Procfile

```bash
touch Procfile
```

Add:

```bash
web: vendor/bin/heroku-php-apache2 public/
```

---

### Remove `.env` from Git

```bash
git rm --cached .env
```

---

### Generate App Key

```bash
php artisan key:generate
```

---

## 🗄️ 3. Add MySQL Database (ClearDB)

Heroku doesn’t support MySQL by default, so use **ClearDB**:

```bash
heroku addons:create cleardb:ignite
```

---

### Get Database URL

```bash
heroku config | grep CLEARDB_DATABASE_URL
```

Example output:

```
mysql://user:password@host/dbname?reconnect=true
```

---

## ⚙️ 4. Configure Environment Variables

Extract values and set manually:

```bash
heroku config:set DB_CONNECTION=mysql
heroku config:set DB_HOST=host
heroku config:set DB_DATABASE=dbname
heroku config:set DB_USERNAME=user
heroku config:set DB_PASSWORD=password
```

---

### Set Laravel Config

```bash
heroku config:set APP_KEY=your_app_key
heroku config:set APP_ENV=production
heroku config:set APP_DEBUG=false
heroku config:set LOG_CHANNEL=errorlog
```

---

## 📦 5. Install Dependencies

```bash
composer install --optimize-autoloader --no-dev
```

---

## 🚀 6. Deploy to Heroku

```bash
git init
git add .
git commit -m "deploy laravel"
```

Create app:

```bash
heroku create your-app-name
```

Push code:

```bash
git push heroku main
```

---

## 🗄️ 7. Run Migration

```bash
heroku run php artisan migrate
```

---

## 🔗 8. Open App

```bash
heroku open
```

---

## 🎨 Fix Common Issues

### ❌ CSS/JS not loading

If using Vite:

```bash
npm install
npm run build
```

Then:

```bash
git add .
git commit -m "build assets"
git push heroku main
```

---

### ❌ Storage not working

```bash
heroku run php artisan storage:link
```

---

### ❌ Database connection error

Check config:

```bash
heroku config
```

---

## ⚠️ Important Notes

* ClearDB free plan is limited
* Heroku filesystem is temporary
* Use cloud storage (S3) for uploads
* Always set `APP_DEBUG=false`

---

## ✅ Optional Optimization

```bash
heroku run php artisan config:cache
heroku run php artisan route:cache
heroku run php artisan view:cache
```

---

## 🎯 Summary

* Use ClearDB for MySQL
* Configure env variables manually
* Build assets before deploy
* Run migrations after deploy

---

If you want next step, I can help you:

* 🔥 Fix your **Filament admin CSS not loading**
* ⚡ Setup **custom domain**
* 📦 Deploy Laravel with **Docker instead of Heroku**
