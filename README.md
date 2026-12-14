# AWS WordPress Hosting Automation using Ansible

An automated WordPress hosting solution deployed on AWS EC2 using Ansible. This project demonstrates infrastructure configuration, Linux server administration, web server setup, database configuration and application deployment automation.

## Project Overview

This project automates the installation and configuration of a WordPress website on an Amazon Linux 2023 EC2 instance using Ansible.

The automation reduces manual server configuration and provides a repeatable deployment process.

**Project status:** Completed practical implementation. The original EC2 instance has been deleted, so the website is not currently live.

## Architecture

Developer / Ansible Control Node (Ubuntu)
↓ SSH
AWS EC2 — Amazon Linux 2023
├── Nginx Web Server
├── PHP 8.2 / PHP-FPM
├── WordPress Application
├── MariaDB Database (local)
├── SFTP Access
├── phpMyAdmin
└── HTTPS (self-signed certificate)

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud hosting |
| Amazon Linux 2023 | Operating system |
| Ansible | Configuration management and automation |
| Nginx | Web server |
| PHP 8.2 | WordPress application runtime |
| MariaDB 10.6 | Database |
| WordPress | Content management system |
| WP-CLI | WordPress command-line management |
| SFTP | Secure file transfer |
| HTTPS / SSL | Encrypted website access |

## Key Features

- Automated installation and configuration using Ansible.
- Nginx web server configuration.
- PHP-FPM setup and custom configuration.
- MariaDB installation and WordPress database configuration.
- Automated WordPress installation using WP-CLI.
- SFTP-only user configuration.
- phpMyAdmin setup.
- HTTPS configuration using a self-signed SSL certificate.
- Reusable Ansible templates and variables.
- Idempotent configuration management.

## Project Structure

```text
wordpress-ansible/
├── docs/
│   └── REPORT.md
├── files/
│   └── blog-post.html
├── group_vars/
│   └── all.yml.example
├── inventory/
│   └── hosts.ini.example
├── templates/
│   ├── credentials.txt.j2
│   ├── mariadb-custom.cnf.j2
│   ├── mariadb.repo.j2
│   ├── nginx.conf.j2
│   ├── php-custom.ini.j2
│   ├── php-fpm-pool.conf.j2
│   ├── phpmyadmin-config.inc.php.j2
│   ├── site.conf.j2
│   └── wp-config.php.j2
├── ansible.cfg
├── site.yml
├── .gitignore
└── README.md
```

## Deployment Workflow

1. Launch an Amazon Linux 2023 EC2 instance.
2. Configure the required security group rules.
3. Prepare the Ansible control node.
4. Configure the inventory and project variables.
5. Run the Ansible syntax check.
6. Execute the Ansible playbook.
7. Verify Nginx, PHP-FPM, MariaDB and WordPress.
8. Access the website over HTTPS.

## Security Considerations

- Keep passwords and private configuration outside version control.
- Use the example configuration files as templates.
- Restrict SSH access to trusted IP addresses.
- Keep MariaDB accessible only locally unless explicitly required otherwise.
- Use HTTPS for website access.
- The included self-signed certificate is intended for testing, not production use.
- Never commit AWS access keys, SSH private keys or actual passwords.

## Validation

The Ansible playbook was validated using:

```bash
ansible-playbook --syntax-check -i inventory/local.ini site.yml
```

The syntax check completed successfully.

## Future Improvements

- Integrate GitHub Actions for CI/CD.
- Configure a domain name and trusted SSL certificate.
- Separate the database into Amazon RDS.
- Implement automated backups.
- Improve deployment monitoring and logging.

## Author

Rahul R Nair

Cloud and DevOps Enthusiast
