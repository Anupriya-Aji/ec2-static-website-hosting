# EC2 Static Website Hosting on AWS

## 📌 Project Overview
Hosted a static website on an AWS EC2 Linux instance using Apache web server. Configured Security Groups to allow HTTP traffic and accessed the website via public IP.

## 🛠️ Tech Stack
- **AWS EC2** - Ubuntu 22.04 LTS Instance
- **Apache2** - Web Server
- **Security Groups** - Firewall for HTTP 80 & SSH 22
- **Linux** - Command line configuration

## ⚙️ Steps to Reproduce
1. **Launch EC2 Instance**: Ubuntu 22.04, t2.micro Free Tier
2. **Configure Security Group**: Allow inbound HTTP 80 and SSH 22
3. **Connect via SSH**: `ssh -i key.pem ubuntu@<public-ip>`
4. **Install Apache**: `sudo apt update && sudo apt install apache2 -y`
5. **Deploy Website**: `sudo cp -r website/* /var/www/html/`
6. **Access**: `http://<public-ip>`

## 🎯 Key Learnings
- EC2 instance provisioning and key pair management
- Security Group configuration for web traffic
- Linux server setup and Apache deployment
- Troubleshooting instance connectivity issues

## 🌐 Project Files
- `index.html` - Main website page with inline CSS
