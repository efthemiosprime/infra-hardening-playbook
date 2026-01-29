# WordPress Hardening

Practical checklist for securing WordPress in production.

## 1. Keep everything updated

- Update WordPress core promptly.
- Update plugins and themes regularly.
- Remove inactive or unused plugins/themes.

## 2. Secure admin access

- Use strong, unique passwords and 2FA.
- Limit login attempts (plugin or WAF).
- Restrict `/wp-admin` by IP if possible.

## 3. Disable file editing in wp-admin

Add to `wp-config.php`:

```php
define('DISALLOW_FILE_EDIT', true);
```

## 4. Protect `wp-config.php`

Set strict permissions:

```bash
chmod 600 wp-config.php
```

Block access in Nginx:

```nginx
location = /wp-config.php { deny all; }
```

## 5. Database hardening

- Use a dedicated DB user with least privilege.
- Use a strong, unique DB password.
- Restrict DB access to localhost or private network.

## 6. File permissions

Recommended defaults:

```bash
find /var/www/wordpress -type d -exec chmod 755 {} \;
find /var/www/wordpress -type f -exec chmod 644 {} \;
chown -R www-data:www-data /var/www/wordpress
```

## 7. Disable PHP execution in uploads

Add to Nginx:

```nginx
location ~* /wp-content/uploads/.*\.php$ { deny all; }
```

## 8. Hide version leaks

Remove version info:

```php
remove_action('wp_head', 'wp_generator');
```

## 9. Security headers

At minimum:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

## 10. Backups

- Automate daily backups (DB + files).
- Store backups off-host.
- Test restores regularly.

## 11. Monitoring

- Enable log monitoring and alerting.
- Use a WAF (Cloudflare, AWS WAF, etc.).
- Monitor file integrity (Wordfence or similar).

## 12. Quick verification

- Confirm `/wp-admin` access is restricted.
- Validate file permissions.
- Confirm updates are applied.
