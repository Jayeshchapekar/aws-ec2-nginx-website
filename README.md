# AWS EC2 Nginx Website

A static website hosted on an Ubuntu EC2 instance using Nginx.

## Architecture
Browser -> EC2 Security Group (HTTP port 80) -> Ubuntu EC2 -> Nginx -> /var/www/html/index.html

## Technologies
- Amazon EC2
- Ubuntu Linux
- Nginx
- Git and GitHub

## Deployment
1. Launch an Ubuntu EC2 instance.
2. Install and start Nginx.
3. Copy website files into /var/www/html/.
4. Allow inbound HTTP traffic on TCP port 80.
5. Open the EC2 public IP in a browser.
