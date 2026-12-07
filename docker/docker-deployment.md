
# Docker Deployment on AWS EC2

## Overview
Docker is installed on EC2-3 (Monitoring Server), running Ubuntu 24.04 LTS.

## Docker Version
29.1.3

## Nagios Container
- Image: jasonrivers/nagios:latest
- Container name: nagios
- Container port: 80
- EC2 host port: 8080
- Restart policy: unless-stopped

## Deployment Command
sudo docker run -d --name nagios -p 8080:80 -e NAGIOSADMIN_USER=nagiosadmin -e NAGIOSADMIN_PASS=YOUR_NAGIOS_PASSWORD --restart unless-stopped jasonrivers/nagios:latest

## Verification Commands
Run these commands on EC2-3:

docker --version
sudo docker ps
sudo docker logs nagios

## Access
http://YOUR_EC2_PUBLIC_IP:8080/nagios

## Security
Never upload real passwords, AWS keys, or private keys to GitHub.
