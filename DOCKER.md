# اجرای پروژه با Docker

این پروژه با Docker Compose روی سه سرویس اصلی اجرا می‌شود:

| سرویس | کار |
|---|---|
| `web` | Nginx (ورودی HTTP، فایل‌های `public` و `/storage`) |
| `app` | PHP 8.4-FPM (اپلیکیشن Laravel) |
| `queue` | worker صف (`queue:work redis`) |
| `postgres` | دیتابیس PostgreSQL 17 |
| `redis` | Redis 7 برای cache، session و queue |
| `migrate` | یک‌بار اجرا می‌شود و migrationها را اعمال می‌کند |

## راه‌اندازی

```bash
cp .env.example .env
# مقدارهای DB_PASSWORD و (در صورت نیاز) APP_KEY را در .env تغییر دهید
docker compose up -d --build
```

بعد از بالا آمدن، برنامه روی `http://localhost:8080` در دسترس است (با متغیر `APP_PORT` قابل تغییر است).

## دستورات مفید

```bash
docker compose logs -f app           # لاگ اپلیکیشن
docker compose exec app php artisan db:seed --force   # سید اولیه (اختیاری)
docker compose exec app php artisan tinker
docker compose run --rm migrate php artisan migrate:status
docker compose down                  # توقف (داده‌ها حفظ می‌شوند)
docker compose down -v               # توقف و حذف کامل داده‌های Postgres/Redis/storage
```

## نکات

- PostgreSQL و Redis فقط روی `127.0.0.1` پورت باز می‌کنند (`FORWARD_DB_PORT`، `FORWARD_REDIS_PORT`)، و از بیرون قابل دسترس نیستند.
- تنظیمات `DB_HOST`، `REDIS_HOST`، `CACHE_STORE`، `SESSION_DRIVER` و `QUEUE_CONNECTION` داخل `docker-compose.yml` تعیین می‌شوند و بر `.env` اولویت دارند.
- فایل‌های آپلودشده در volume به نام `appstorage` نگهداری می‌شوند و با ری‌استارت کانتینرها از بین نمی‌روند.
- برای تغییر کد، پس از هر تغییر دوباره `docker compose up -d --build` را اجرا کنید (OPcache در این ایمیج روی حالت production است).
- `.env` هرگز داخل ایمیج کپی نمی‌شود؛ تنظیمات محرمانه فقط از فایل `.env` روی هاست خوانده می‌شوند.
