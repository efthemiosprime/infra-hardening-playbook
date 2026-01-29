# Nginx Security Hardening

Practical checklist for hardening Nginx in production.

## 1. Keep Nginx updated

Use your distro packages or the official Nginx repo for security updates.

```bash
sudo apt update
sudo apt install nginx
```

## 2. Run as a non-root user

Ensure the worker processes run as `www-data` (or a dedicated user):

```nginx
user www-data;
```

## 3. Hide version information

```nginx
server_tokens off;
```

## 4. Security headers

Add to your `server` block:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

For HTTPS only, also add:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

## 5. TLS configuration

Prefer modern TLS and strong ciphers:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers HIGH:!aNULL:!MD5;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off;
```

## 6. OCSP stapling

```nginx
ssl_stapling on;
ssl_stapling_verify on;
resolver 1.1.1.1 1.0.0.1 valid=300s;
resolver_timeout 5s;
```

## 7. Limit client body size

```nginx
client_max_body_size 10m;
```

## 8. Timeouts

Reduce slow client abuse:

```nginx
client_body_timeout 10s;
client_header_timeout 10s;
keepalive_timeout 10s;
send_timeout 10s;
```

## 9. Disable risky HTTP methods

```nginx
if ($request_method !~ ^(GET|HEAD|POST)$) {
    return 405;
}
```

## 10. Protect sensitive files

Block access to dotfiles and common secrets:

```nginx
location ~ /\. {
    deny all;
}

location ~* (?:^|/)\.env {
    deny all;
}
```

## 11. Rate limiting (basic)

```nginx
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;

server {
    location / {
        limit_req zone=one burst=20 nodelay;
    }
}
```

## 12. Access and error logs

Keep logs enabled and rotate them:

```nginx
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log warn;
```

## 13. Verify config and reload

```bash
sudo nginx -t
sudo systemctl reload nginx
```
