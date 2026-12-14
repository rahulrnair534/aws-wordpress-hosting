# Task #52450 - Main project: WordPress using Ansible

**Environment:** AWS EC2, Amazon Linux 2023, no domain (public IP used), Ansible (ansible-core)

## Approach
All steps are automated by one Ansible playbook (`site.yml`) with variables in `group_vars/all.yml`
and configuration templates in `templates/`. The playbook is idempotent.

## Steps performed
1. **Packages** - `dnf` installs Nginx, PHP 8.2 (cli, fpm, mysqlnd, gd, mbstring, xml, intl, opcache)
   and MariaDB 10.6 (official MariaDB repo; "MySQL 10.6" = MariaDB 10.6).
2. **Database** - MariaDB bound to 127.0.0.1, anonymous users and test DB removed,
   database `wordpress` and user `wpuser` created with privileges only on that database.
3. **User and home directory** - Linux user created under `/home` with `/sbin/nologin` shell.
   Web root: `/home/<user>/<site>/public`. Nginx `root` points to this directory.
4. **PHP-FPM** - dedicated pool running as the website user, socket `/run/php-fpm/<user>.sock`.
5. **SFTP** - `Match User` block in `/etc/ssh/sshd_config`: `ChrootDirectory /home/<user>`,
   `ForceCommand internal-sftp`, password login allowed only for this user; home owned by root.
6. **phpMyAdmin** - installed in `/usr/share/phpmyadmin`, served at `/phpmyadmin/`, root login
   disabled, cookie authentication, extra nginx basic-auth, HTTPS only.
7. **SSL** - self-signed certificate generated with `openssl` (Let's Encrypt cannot issue
   certificates without a domain name); Nginx redirects HTTP to HTTPS, TLS 1.2/1.3 only.
8. **WordPress** - latest release downloaded, `wp-config.php` generated with unique salts,
   installed via WP-CLI.
9. **Customisation** - site title, tagline, timezone, pretty permalinks, sample content and
   default plugins removed, file editing disabled in the dashboard.
10. **Blog post** - personal post about myself published through WP-CLI.

## Commands used
```
ansible-playbook --syntax-check site.yml
ansible-playbook site.yml
```

## Credentials
See `/root/task52450-credentials.txt` (SFTP, phpMyAdmin, WordPress).

## Screenshots to attach
- `ansible-playbook` PLAY RECAP (failed=0)
- Website home page / blog post, WordPress dashboard, phpMyAdmin, SFTP client connected,
  browser padlock/certificate details.
