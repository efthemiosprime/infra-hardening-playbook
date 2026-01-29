# Ubuntu 22.04 Hardening (DigitalOcean)

Practical, copy-paste checklist for hardening an Ubuntu 22.04 server on DigitalOcean.

## 1. SSH hardening

Edit SSH config:

```bash
sudo nano /etc/ssh/sshd_config
```

Recommended settings:

```conf
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 2222
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

Restart SSH:

```bash
sudo systemctl restart sshd
```

## 2. Firewall (UFW)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp   # SSH (custom port)
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 443/tcp    # HTTPS
sudo ufw enable
```

## 3. Automatic security updates

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

## 4. Fail2Ban (brute-force protection)

```bash
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

Add/modify:

```ini
[sshd]
enabled = true
port = 2222
maxretry = 3
bantime = 3600
```

## 5. Create a non-root user

```bash
adduser deployer
usermod -aG sudo deployer
```

Copy SSH keys:

```bash
rsync --archive --chown=deployer:deployer ~/.ssh /home/deployer
```

## 6. Disable unused services

List enabled services:

```bash
sudo systemctl list-unit-files --type=service --state=enabled
```

Disable anything unnecessary:

```bash
sudo systemctl disable <service-name>
```

## 7. Kernel hardening

Edit sysctl config:

```bash
sudo nano /etc/sysctl.conf
```

Add:

```conf
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
```

Apply:

```bash
sudo sysctl -p
```

## 8. PHP/Laravel specifics

If running a Laravel API, ensure proper file permissions:

```bash
sudo chown -R www-data:www-data /var/www/pasabayan-api
sudo find /var/www/pasabayan-api -type f -exec chmod 644 {} \;
sudo find /var/www/pasabayan-api -type d -exec chmod 755 {} \;
sudo chmod -R 775 storage bootstrap/cache
```

Nginx config should include:

```nginx
server_tokens off;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

## 9. DigitalOcean-specific

- Enable Cloud Firewalls in the control panel for an extra layer.
- Enable Droplet backups.
- Consider VPCs for database isolation.
- Use a managed database instead of local PostgreSQL if budget allows.

## 10. Monitoring

Install basic monitoring tools:

```bash
sudo apt install htop iotop
```

Consider adding:

- DigitalOcean Monitoring (free)
- Fail2Ban email alerts
- Logwatch for daily summaries
