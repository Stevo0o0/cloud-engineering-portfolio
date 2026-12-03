# Cloud Engineering Portfolio

A collection of hands-on projects demonstrating cloud infrastructure, Infrastructure as Code, configuration management, Linux administration, automation, and monitoring.

I'm a **Software Engineering Technology student at Centennial College in Ontario, Canada**, completing an **Ontario College Advanced Diploma** and expecting to graduate in **December 2026**. My career focus is Cloud Engineering, DevOps, and infrastructure operations.

I use practical projects to develop and demonstrate skills in provisioning, configuring, securing, and monitoring cloud environments. My current hands-on cloud experience is primarily with AWS.

## Technical Skills

| Area | Tools and Technologies |
|---|---|
| Cloud | AWS (EC2, VPC, IAM, S3, Application Load Balancer, CloudWatch) |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Operating Systems | Linux, Ubuntu, CentOS |
| Scripting | Bash, Python |
| CI/CD and Version Control | GitHub Actions, Jenkins, Git, GitHub |
| Containers | Docker; foundational Kubernetes knowledge |
| Monitoring | Amazon CloudWatch |
| Data | SQL, MySQL, Oracle |

## Featured Projects

### 1. AWS EC2 Infrastructure Deployment and Monitoring with Terraform

**Repository:** [terraform-aws-ec2-monitoring](https://github.com/Stevo0o0/terraform-aws-ec2-monitoring)

Provisioned and configured an Ubuntu-based EC2 web server using Terraform. The project includes an S3 remote state backend, security group rules, Bash-based Apache web server setup, and a CloudWatch CPU utilization alarm.

**What this demonstrates**
- Infrastructure provisioning with Terraform
- AWS compute, networking, and storage fundamentals
- Remote Terraform state management using S3
- Server configuration with Bash
- Basic infrastructure monitoring with CloudWatch

**Technologies:** AWS EC2, S3, CloudWatch, Terraform, Bash, Ubuntu, Apache

### 2. Ansible Multi-Server Provisioning

**Repository:** [ansible-multi-server-provisioning](https://github.com/Stevo0o0/ansible-multi-server-provisioning)

Used an Ubuntu control node to automate configuration across four managed Linux servers running Ubuntu and CentOS. The playbooks install and configure Chrony, account for operating-system differences, and manage the relevant services.

**What this demonstrates**
- Ansible inventories, playbooks, variables, and facts
- Cross-platform configuration using conditional tasks
- Linux package and service management
- Repeatable configuration across multiple servers

**Technologies:** Ansible, AWS EC2, Linux, Ubuntu, CentOS, YAML, SSH

### 3. Dockerized Full-Stack Application Deployment

**Repository:** [dockerized-todo-app](https://github.com/Stevo0o0/dockerized-todo-app)

Containerized and deployed a full-stack Todo application using Docker and Docker Compose. Implemented separate containers for a React frontend, Node.js/Express backend, and MySQL database. Configured Nginx as a reverse proxy and used Docker named volumes for persistent database storage. Deployed the application on AWS EC2.

**What this demonstrates**
- Writing Dockerfiles for frontend and backend applications
- Building optimized frontend images using multi-stage builds
- Orchestrating multi-container applications with Docker Compose
- Configuring container networking and service discovery
- Using Nginx as a reverse proxy
- Managing persistent database storage with Docker volumes
- Deploying containerized applications on AWS EC2

**Technologies:** Docker, Docker Compose, Nginx, Node.js, React, MySQL, AWS EC2, Linux

## Additional Areas of Practice

- CI/CD pipeline development with GitHub Actions and Jenkins
- Containerizing applications with Docker
- Artifact repository management with Nexus Repository Manager
- Cloud deployment and Linux server administration

## Current Learning Goals

- Deepen AWS architecture, networking, and security knowledge
- Improve Terraform design and reusable infrastructure patterns
- Build more automation with Python and Bash
- Develop container orchestration and monitoring skills
- Expand practical experience with cloud operations and reliability

## Contact

- **GitHub:** [Stevo0o0](https://github.com/Stevo0o0)
- **LinkedIn:** [Steven Ikharo](https://www.linkedin.com/in/steven-ikharo/)
- **GitHub Profile README:** [View profile](https://github.com/Stevo0o0)

---

*This portfolio is a work in progress. Each project repository contains its own implementation details and supporting documentation.*
