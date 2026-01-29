# PostgreSQL Hardening

Practical checklist for securing PostgreSQL on production Linux servers.

## 1. Keep PostgreSQL updated

On Ubuntu/Debian:

```bash
sudo apt update
sudo apt install postgresql
```

## 2. Bind to the right interfaces

Edit `postgresql.conf` and set `listen_addresses` to only what you need:

```conf
listen_addresses = 'localhost'
```

If your app is on another host, use a private IP or VPC subnet:

```conf
listen_addresses = '10.0.0.10'
```

## 3. Enforce TLS for remote connections

In `postgresql.conf`:

```conf
ssl = on
ssl_cert_file = '/etc/ssl/certs/ssl-cert-snakeoil.pem'
ssl_key_file = '/etc/ssl/private/ssl-cert-snakeoil.key'
```

Replace with real certificates for production.

## 4. Lock down `pg_hba.conf`

Allow only the minimum required sources and require encryption:

```conf
# TYPE  DATABASE   USER      ADDRESS         METHOD
hostssl  all        all       10.0.0.0/24     scram-sha-256
hostssl  app_db     app_user  10.0.1.0/24     scram-sha-256
```

Avoid `0.0.0.0/0` and `trust`.

## 5. Use strong auth (SCRAM)

In `postgresql.conf`:

```conf
password_encryption = scram-sha-256
```

Update existing users:

```sql
ALTER ROLE app_user WITH PASSWORD 'strong-unique-password';
```

## 6. Least privilege roles

Create a dedicated app role with minimal permissions:

```sql
CREATE ROLE app_user LOGIN PASSWORD 'strong-unique-password';
GRANT CONNECT ON DATABASE app_db TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;
```

Avoid using `postgres` for application access.

## 7. Disable unused features

If you don’t need them, consider disabling:

- `trust` authentication
- Replication roles
- `plpython`, `plperl`, or other unneeded extensions

## 8. Audit logging (basic)

Enable basic logging in `postgresql.conf`:

```conf
log_connections = on
log_disconnections = on
log_line_prefix = '%m [%p] %u@%d '
```

Tune verbosity based on volume.

## 9. Backups and recovery

Use automated backups and test restores regularly:

```bash
pg_dump -Fc -f /var/backups/app_db.dump app_db
```

Keep backups off-host and encrypted.

## 10. OS-level controls

- Run PostgreSQL as a dedicated system user.
- Restrict filesystem permissions for data directory.
- Ensure firewall only allows DB access from required hosts.

Example UFW rule:

```bash
sudo ufw allow from 10.0.1.0/24 to any port 5432 proto tcp
```

## 11. Monitor and alert

- Track connection counts and slow queries.
- Set alerts for auth failures and disk usage.
- Rotate logs to avoid disk exhaustion.

## 12. Quick verification

```sql
SHOW listen_addresses;
SHOW password_encryption;
```
