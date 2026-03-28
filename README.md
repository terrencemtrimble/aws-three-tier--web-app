# Three-Tier Web Application on AWS

A production-grade, highly available three-tier web application built on AWS. Demonstrates enterprise networking, layered security, auto scaling, and managed database services.

---

## Live Architecture

```
Internet
    │
    ▼
Internet Gateway
    │
    ▼
Application Load Balancer (Public Subnets — us-east-1a, us-east-1b)
    │
    ▼
Web Tier — EC2 Auto Scaling Group (Public Subnets)
    │
    ▼
App Tier — EC2 Auto Scaling Group (Private Subnets)
    │
    ▼
Database Tier — RDS MySQL (Isolated DB Subnets)
```

---

## Architecture Overview

| Layer | Service | Subnet Type | Purpose |
|---|---|---|---|
| **Load Balancer** | Application Load Balancer | Public | Routes internet traffic to web tier |
| **Web Tier** | EC2 + Auto Scaling Group | Public | Serves HTTP responses via Apache |
| **App Tier** | EC2 + Auto Scaling Group | Private | Application logic, no public exposure |
| **Database Tier** | RDS MySQL | Private (Isolated) | Persistent data storage |

---

## Network Architecture

### VPC Design
- **CIDR Block:** `10.0.0.0/16`
- **Region:** `us-east-1`
- **Availability Zones:** `us-east-1a` and `us-east-1b`

### Subnets
| Name | CIDR | AZ | Type |
|---|---|---|---|
| public-subnet-1 | 10.0.1.0/24 | us-east-1a | Public |
| public-subnet-2 | 10.0.2.0/24 | us-east-1b | Public |
| private-subnet-1 | 10.0.3.0/24 | us-east-1a | Private |
| private-subnet-2 | 10.0.4.0/24 | us-east-1b | Private |
| db-subnet-1 | 10.0.5.0/24 | us-east-1a | Private (DB) |
| db-subnet-2 | 10.0.6.0/24 | us-east-1b | Private (DB) |

### Routing
- **Public Route Table** — `0.0.0.0/0` → Internet Gateway
- **Private Route Table** — `0.0.0.0/0` → NAT Gateway

---

## Security Architecture

### Security Groups (Least Privilege)

| Security Group | Inbound | Source | Purpose |
|---|---|---|---|
| `alb-sg` | HTTP 80, HTTPS 443 | 0.0.0.0/0 | Internet-facing ALB |
| `web-tier-sg` | HTTP 80 | alb-sg | Web servers — ALB traffic only |
| `app-tier-sg` | TCP 8080 | web-tier-sg | App servers — Web tier only |
| `db-sg` | MySQL 3306 | app-tier-sg | Database — App tier only |

### Security Principles Applied
- **Layered security** — each tier only accepts traffic from the tier directly above it
- **No direct internet access** to app or database tiers
- **Database never publicly accessible** — isolated in private DB subnets
- **AWS Secrets Manager** — database credentials managed and rotated automatically
- **NAT Gateway** — private instances can pull updates without inbound exposure

---

## Auto Scaling Configuration

### Web Tier ASG
- **Launch Template:** Amazon Linux 2023, t3.small
- **Desired:** 2 | **Min:** 1 | **Max:** 4
- **Subnets:** public-subnet-1, public-subnet-2
- **Health Check:** ELB health checks enabled
- **User Data:** Installs and starts Apache httpd automatically

### App Tier ASG
- **Launch Template:** Amazon Linux 2023, t3.small
- **Desired:** 2 | **Min:** 1 | **Max:** 4
- **Subnets:** private-subnet-1, private-subnet-2

---

## Database Configuration

| Setting | Value |
|---|---|
| Engine | MySQL |
| Instance | db.t3.micro |
| Subnets | db-subnet-1, db-subnet-2 |
| Public Access | No |
| Credentials | AWS Secrets Manager |
| Security Group | db-sg (App Tier only) |

---

## Key Troubleshooting Lessons

Building this project required methodical troubleshooting across multiple AWS layers:

1. **Security Group outbound rules** — web tier instances could not reach the internet to install packages because outbound rules were too restrictive. Fixed by allowing all outbound traffic.
2. **IMDSv2 metadata service** — User Data scripts were not executing due to metadata token requirements. Fixed by updating metadata version in launch template.
3. **Package manager** — Amazon Linux 2023 uses `dnf` not `yum`. Updated all scripts accordingly.
4. **Instance type** — `t2.micro` ran out of memory during package installation. Upgraded to `t3.small`.
5. **Public IP assignment** — instances launched without public IPs. Fixed by enabling auto-assign public IPv4 at subnet level.

---

## AWS Services Used

`VPC` `EC2` `Auto Scaling` `Application Load Balancer` `RDS MySQL` `AWS Secrets Manager` `Internet Gateway` `NAT Gateway` `Route Tables` `Security Groups` `Network ACLs` `Launch Templates` `Target Groups`

---

## Skills Demonstrated

- Multi-tier AWS architecture design
- VPC networking with public and private subnets
- Layered security using Security Groups
- Auto Scaling for high availability
- Load balancer configuration and health checks
- Managed database with credential rotation
- Systematic cloud troubleshooting methodology

---

## Cost Considerations

| Service | Estimated Cost |
|---|---|
| EC2 (4x t3.small) | ~$0.08/hr |
| NAT Gateway | ~$0.045/hr + data transfer |
| RDS (db.t3.micro) | ~$0.017/hr |
| ALB | ~$0.008/hr + LCU |

> Warning: Remember to delete NAT Gateway and RDS when not in use to avoid ongoing charges.

---

## Author

**Terrence M. Trimble**
[terrencetrimble.com](https://terrencetrimble.com) · [LinkedIn](https://linkedin.com/in/yourusername) · [GitHub](https://github.com/terrencemtrimble)

