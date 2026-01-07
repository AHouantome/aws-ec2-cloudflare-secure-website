# Secure Web Server Deployment on AWS EC2 with Cloudflare

## Overview
This project demonstrates the deployment of a secure, production-style web server on AWS EC2 using Apache on Amazon Linux 2023, protected with Cloudflare DNS, CDN, and HTTPS.

The goal was to gain hands-on experience in cloud infrastructure, networking, and security best practices.

---

## Technologies Used
- AWS EC2 (t3.micro)
- Amazon Linux 2023
- Apache HTTP Server
- AWS Security Groups
- Elastic IP
- Cloudflare DNS & CDN
- Cloudflare Universal SSL (HTTPS)

---

## Architecture
User → Cloudflare (DNS, CDN, SSL) → AWS EC2 (Apache Web Server)

---

## Implementation Summary
- Provisioned an EC2 instance and configured inbound security rules
- Installed and managed Apache using systemd
- Deployed a custom HTML landing page
- Allocated and attached an Elastic IP for consistent public access
- Configured Cloudflare DNS (A record + CNAME)
- Enabled HTTPS and CDN-based protection via Cloudflare
- Applied basic cloud security best practices

---

## Security Considerations
- Limited exposed ports to SSH (22) and HTTP (80)
- Used Cloudflare as a reverse proxy to hide the origin IP
- Enabled HTTPS encryption
- Leveraged CDN and DDoS protection

---

## Outcome
- Live, publicly accessible website
- Secure HTTPS connection
- Cloudflare-protected infrastructure
- Portfolio-ready cloud project

---
# Key Commands Used

## System Update
sudo dnf update -y

## Apache Installation
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

## Web Directory
cd /var/www/html
sudo nano index.html

## Permissions
sudo chown apache:apache index.html
sudo chmod 644 index.html

## Author
Alain Houantome  
Cloud & Cybersecurity Enthusiast


