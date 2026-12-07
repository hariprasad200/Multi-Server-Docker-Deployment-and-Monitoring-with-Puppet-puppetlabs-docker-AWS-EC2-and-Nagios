

\# AWS Multi-Server DevOps Architecture



\## Project Overview

This project uses three Ubuntu EC2 instances to demonstrate centralized configuration management, application deployment, and server monitoring.



\## Infrastructure



| Server | Private IP | Role |

|---|---|---|

| EC2-1 | 172.31.45.181 | Puppet Control Server |

| EC2-2 | 172.31.39.112 | Application Server |

| EC2-3 | 172.31.46.82 | Monitoring Server |



\## Architecture Components



\### EC2-1: Puppet Control Server

\- Runs Puppet Server 8.4.0.

\- Stores Puppet manifests.

\- Manages configuration of the application server.



\### EC2-2: Application Server

\- Runs Ubuntu 24.04 LTS.

\- Uses Puppet Agent 8.4.0.

\- Nginx is installed and managed by Puppet.

\- Nginx service is running.



\### EC2-3: Monitoring Server

\- Runs Ubuntu 24.04 LTS.

\- Docker 29.1.3 is installed.

\- Nagios Core runs inside a Docker container.

\- Host port 8080 maps to container port 80.



\## Network Ports



| Port | Purpose |

|---|---|

| 22 | SSH |

| 8140 | Puppet Server communication |

| 8080 | Nagios web access |



\## Deployment Workflow



1\. Puppet Server stores the configuration manifest.

2\. Puppet Agent on EC2-2 requests its configuration.

3\. Puppet installs and manages Nginx.

4\. Docker runs Nagios on EC2-3.

5\. Nagios provides the monitoring interface.



\## AWS Environment

\- Cloud Provider: AWS

\- Compute: Amazon EC2

\- Operating System: Ubuntu 24.04 LTS

\- Network: AWS VPC



Note: Nagios container deployment is confirmed. Monitoring checks for EC2-2 still need to be configured and verified.



