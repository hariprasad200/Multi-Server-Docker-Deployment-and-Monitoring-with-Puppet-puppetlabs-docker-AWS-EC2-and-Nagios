

\# Nagios Monitoring Setup



\## Overview

Nagios Core is deployed on EC2-3 (Monitoring Server) using Docker.



\## Environment

\- Operating System: Ubuntu 24.04 LTS

\- Docker Version: 29.1.3

\- Docker Image: jasonrivers/nagios:latest

\- Container Name: nagios



\## Deployment Configuration

\- Host Port: 8080

\- Container Port: 80

\- Restart Policy: unless-stopped



\## Start Nagios

sudo docker start nagios



\## Stop Nagios

sudo docker stop nagios



\## Check Container Status

sudo docker ps



\## View Logs

sudo docker logs nagios



\## Access Nagios

http://YOUR\_EC2\_PUBLIC\_IP:8080/nagios



\## Authentication

Username: nagiosadmin

Password: Use the password configured during container deployment.



\## Security

Allow inbound TCP port 8080 in the EC2 security group only from trusted IP addresses.

Never publish passwords or AWS credentials in this repository.



