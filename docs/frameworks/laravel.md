# Laravel Hardening

Practical checklist for securing Laravel in production.

## 1. Keep dependencies updated

- Update Laravel core, PHP, and Composer packages regularly.
- Remove unused packages.

## 2. Environment and secrets

- Never commit `.env` files.
- Store secrets in a secure vault or platform secrets.
- Use strong, unique `APP_KEY` and rotate if leaked.

## 3. Production config

In `.env`:

```env
APP_ENV=production
APP_DEBUG=false
LOG_LEVEL=warning
```

## 4. File permissions

```bash
sudo chown -R www-data:www-data /var/www/app
sudo find /var/www/app -type f -exec chmod 644 {} \;
sudo find /var/www/app -type d -exec chmod 755 {} \;
sudo chmod -R 775 storage bootstrap/cache
```

## 5. Web server settings (Nginx)

- Serve only `public/`.
- Deny access to `.env` and other sensitive files.

Example:

```nginx
server {
    root /var/www/app/public;

    location ~ /\. {
        deny all;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
}
```

## 6. HTTPS and headers

Add strict headers:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

## 7. Queue and scheduler hardening

- Run `php artisan queue:work` under a dedicated user.
- Avoid running queues as root.
- Restrict access to Horizon dashboard.

## 8. Database security

- Use a dedicated DB user with least privilege.
- Restrict DB access to localhost/private network.
- Enforce TLS for remote DB connections.

## 9. Session and cookie security

In `.env`:

```env
SESSION_SECURE_COOKIE=true
SESSION_SAMESITE=lax
```

## 10. Logging and monitoring

- Centralize logs (ELK, Datadog, etc.).
- Alert on auth failures and 5xx spikes.
- Monitor storage usage for logs and cache.

## 11. Maintenance tasks

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

## 12. Quick verification

- `APP_DEBUG` is `false`.
- `.env` is not accessible via the web.
- `storage/` and `bootstrap/cache/` are writable.
