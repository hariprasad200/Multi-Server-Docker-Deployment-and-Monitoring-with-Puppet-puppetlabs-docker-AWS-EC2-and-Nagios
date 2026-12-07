

\# Multi-Server Docker Deployment and Monitoring using Puppet and Nagios on AWS EC2



\## Project Overview



This project demonstrates a multi-server DevOps environment using AWS EC2, Puppet, Docker, and Nagios.



It uses three Ubuntu EC2 instances to implement configuration management, web server deployment, and monitoring infrastructure.



\## Architecture



| EC2 Instance | Role | Technologies |

|---|---|---|

| EC2-1 | Control Server | Puppet Server |

| EC2-2 | Application Server | Puppet Agent, Nginx |

| EC2-3 | Monitoring Server | Docker, Nagios |



\## Technologies Used



\- Amazon Web Services (AWS EC2)

\- Ubuntu 24.04 LTS

\- Puppet Server and Puppet Agent 8.4.0

\- Docker 29.1.3

\- Nagios Core

\- Nginx

\- Git and GitHub



\## Project Structure



```text

Multi-Server-Docker-Deployment-and-Monitoring/

│

├── architecture/

│   └── architecture.md

│

├── docker/

│   └── docker-deployment.md

│

├── nagios/

│   └── nagios-setup.md

│

└── puppet/

&#x20;   └── manifests/

&#x20;       └── site.pp

```



\## Implementation



\### 1. Puppet Configuration Management

\- Configured Puppet Server on EC2-1.

\- Installed and configured Puppet Agents.

\- Signed agent certificates.

\- Created Puppet manifests.

\- Automated Nginx installation and service management on EC2-2.



\### 2. Nginx Deployment

\- Installed Nginx through Puppet.

\- Verified that the Nginx service was running.

\- Tested the local web server using curl.



\### 3. Docker and Nagios Deployment

\- Installed Docker on EC2-3.

\- Pulled the Nagios Docker image.

\- Created and started the Nagios container.

\- Configured port mapping from EC2 port 8080 to container port 80.

\- Configured automatic container restart using unless-stopped.



\## Verification



Puppet Agent:

```bash

sudo puppet agent --test

```



Nginx:

```bash

sudo systemctl status nginx

curl http://localhost

```



Docker:

```bash

docker --version

sudo docker ps

```



Nagios:

```bash

sudo docker logs nagios

```



\## Network Configuration



| Port | Purpose |

|---|---|

| 22 | SSH access |

| 8140 | Puppet communication |

| 8080 | Nagios web interface |



\## Project Learning Outcomes



\- Understanding AWS EC2 infrastructure.

\- Configuring multi-server environments.

\- Implementing automated configuration management with Puppet.

\- Deploying web servers using Puppet.

\- Containerizing applications using Docker.

\- Deploying Nagios using Docker.

\- Understanding cloud networking and security groups.



\## Future Improvements



\- Configure Nagios to monitor the application server.

\- Add CPU, memory, disk, and service monitoring checks.

\- Automate Docker deployment.

\- Improve security and access control.

\- Implement CI/CD automation.



\## Author



Hari Prasad Reddy



\## Disclaimer



This project is developed for educational and learning purposes.



