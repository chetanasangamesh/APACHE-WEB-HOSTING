# Apache Web Hosting Project (Ubuntu)

## Overview
This project demonstrates how to install, configure, and host websites using Apache HTTP Server on Ubuntu. It includes setup, virtual hosts, security, and troubleshooting.

## Prerequisites
- Ubuntu 20.04 or later
- Git installed
- Apache HTTP Server package

## Installation

sudo apt update && sudo apt upgrade -y sudo apt install apache2 -y sudo systemctl enable apache2 sudo systemctl start apache2
Test in browser: `http://localhost`

## Hosting a Website
sudo mkdir -p /var/www/mywebsite sudo chown -R $USER:$USER /var/www/mywebsite
Create `index.html`:


<html><head><title>My Apache Website</title></head><body><h1>Hello from Apache!</h1></body></html>```Configure virtual host:```sudo nano /etc/apache2/sites-available/mywebsite.conf```Add:```<VirtualHost *:80>ServerName mywebsite.localDocumentRoot /var/www/mywebsite</VirtualHost>```Enable site:```sudo a2ensite mywebsite.confsudo systemctl reload apache2```
Security
- Allow HTTP/HTTPS in firewall:
sudo ufw allow 'Apache Full'


- Enable SSL/TLS with Let’s Encrypt:
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache


Common Errors
- 403 Forbidden → Fix permissions
sudo chown -R www-data:www-data /var/www/mywebsite
- 404 Not Found → Check DocumentRoot and index file
- 500 Internal Server Error → Review .htaccess or config syntax
Troubleshooting
sudo systemctl status apache2
tail -f /var/log/apache2/error.log
apache2ctl configtest


Author
chetanasangamesh

---

This README is **Ubuntu‑specific, nano‑friendly, and interview‑ready**. It shows you know installation, hosting, security, and troubleshooting in one place.  

Would you like me to also prepare a **multi‑site hosting section** (for handling multiple domains with Apache virtual hosts) so your README looks even more advanced?

reate `index.html`:

<html><head><title>My Apache Website</title></head><body><h1>Hello from Apache!</h1></body></html>```Configure virtual host:```sudo nano /etc/apache2/sites-available/mywebsite.conf```Add:```<VirtualHost *:80>ServerName mywebsite.localDocumentRoot /var/www/mywebsite</VirtualHost>```Enable site:```sudo a2ensite mywebsite.confsudo systemctl reload apache2```
Security
- Allow HTTP/HTTPS in firewall:
sudo ufw allow 'Apache Full'
 - Enable SSL/TLS with Let’s Encrypt:
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache


Common Errors
- 403 Forbidden → Fix permissions
sudo chown -R www-data:www-data /var/www/mywebsite
- 404 Not Found → Check DocumentRoot and index file
- 500 Internal Server Error → Review .htaccess or config syntax
Troubleshooting
sudo systemctl status apache2
tail -f /var/log/apache2/error.log
apache2ctl configtest

Author
chetanasangamesh

---

This README is **Ubuntu‑specific, nano‑friendly, and interview‑ready**. It shows you know installation, hosting, security, and troubleshooting in one place.  

Would you like me to also prepare a **multi‑site hosting section** (for handling multiple domains with Apache virtual hosts) so your README looks even more advanced?




