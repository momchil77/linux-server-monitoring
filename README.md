# Linux Server Infrastructure & Automated Monitoring

A practical Linux system administration project demonstrating server deployment, security hardening, service self-healing, and automated database backups.

## Architecture & Stack
- **OS:** Ubuntu Server (Virtualized via VirtualBox with NAT & Port Forwarding)
- **Web Server:** Nginx hosting a corporate login portal (`index.html`)
- **Database:** MariaDB with a dedicated least-privilege service account
- **Automation:** Bash scripting (`systemctl`, `mysqldump`)

## Key Features
- **Service Health Monitoring & Self-Healing:** Automatically checks if `nginx` and `mariadb` are active and restarts any failed service immediately.
- **Event Logging:** Records all health checks, service crashes, and recovery actions with timestamps in `health.log`.
- **Automated SQL Backups:** Generates timestamped database dumps using `mysqldump`.
- **Security Hardening:** Applied the Principle of Least Privilege for database access and restricted sensitive configuration file permissions (`chmod 600`).

## Screenshots
![Web Portal](screenshots/portal.png)
![Server Logs](screenshots/logs.png)
![Automated SQL Backups](screenshots/backups.png)
