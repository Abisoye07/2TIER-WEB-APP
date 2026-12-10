# 2TIER-WEB-APP
Highly available 2-tier AWS web application with ALB, private EC2 instances, private RDS MySQL, S3 Gateway Endpoint, and chained security groups.

# Highly Available Two-Tier AWS Web Application
<img width="1344" height="756" alt="Architectural diagram 2TIER-HA-WEBAPP" src="https://github.com/user-attachments/assets/b5086da2-e144-490e-8b4b-27fb1335dbfd" />

## Overview
A fault-tolerant two-tier web application architecture deployed in AWS across two Availability Zones (`us-east-1a` and `us-east-1b`). It separates internet-facing traffic routing from private application servers and an isolated relational database while avoiding hardcoded AWS credentials.

<img width="910" height="345" alt="2TIER-HA WEB APP" src="https://github.com/user-attachments/assets/4aad0656-2b42-49b2-bbff-f382a48c7fd5" />

[Architecture Diagram](architecture/two-tier-ha-architecture.png)

## Architecture Components
- **VPC & Subnets:** Custom VPC (`10.0.0.0/16`) with two public subnets (`10.0.1.0/24`, `10.0.2.0/24`) and two private subnets (`10.0.3.0/24`, `10.0.4.0/24`) across two Availability Zones.
- **Routing & Edge:** Internet Gateway attached to the VPC, a public route table (`0.0.0.0/0` -> IGW) for public subnets, and a private route table for private subnets.
- **Load Balancing & Compute:** Internet-facing Application Load Balancer (`TwoTier-ALB`) forwarding HTTP (`Port 80`) traffic to two private `t3.micro` EC2 instances bootstrapped via User Data (`scripts/user-data.sh`).
- **Database Tier:** Amazon RDS MySQL (`twotier-mysql-db`, `db.t3.micro`) placed in a private DB subnet group with **Public access: No**.

- <img width="1344" height="756" alt="Architectural diagram 2TIER-HA-WEBAPP" src="https://github.com/user-attachments/assets/fc026fde-1981-457e-a5ea-b429a34ae8ec" />
<img width="1099" height="513" alt="MySQL DB" src="https://github.com/user-attachments/assets/59df60e5-8516-478c-a938-09f4a2397b2c" />

- **Storage & Private AWS Access:** Private S3 bucket accessed via an EC2 IAM role (`AmazonS3ReadOnlyAccess` and `AmazonSSMManagedInstanceCore`) and an S3 Gateway Endpoint attached to the private route table.
- **Security Groups (Chained):**
  - ALB-SG: Allows HTTP (Port 80) from `0.0.0.0/0`
  - WebServer-SG: Allows HTTP (Port 80) only from ALB-SG.
  - RDS-SG: Allows MySQL (Port 3306) only from WebServer-SG.
 
  - <img width="1102" height="658" alt="WEBSERVER-EC2" src="https://github.com/user-attachments/assets/7de8c1d0-010f-474d-b904-ae74b90e11c9" />


## Verification & Troubleshooting Notes
- Verified that both private EC2 targets in the target group reported **Healthy**.
- Tested the ALB DNS endpoint in a browser (`http://<alb-dns-name>`) and confirmed responses alternated across Availability Zones on refresh.
- Confirmed consistent AWS Region selection across all resources and verified `http://` (with colon and double slash) when opening the ALB DNS name.
- 
<img width="1108" height="817" alt="Target group health check" src="https://github.com/user-attachments/assets/721d0e85-91ce-4597-9451-0ba077e24e04" />


## Cost Awareness & Cleanup
- Monitored billing and Free Tier/credit status before launching RDS and ALB resources.
- Deleted or terminated active billable resources (ALB, RDS instance, and test EC2 instances) after capturing screenshots and testing to avoid ongoing charges.

## Future Production Enhancements
- Place the web servers inside an **Auto Scaling Group** across both Availability Zones.
- Enable **Multi-AZ** on RDS and store database credentials in **AWS Secrets Manager**.
- Add **HTTPS (TLS)** on the ALB using an **AWS Certificate Manager (ACM)** certificate.
