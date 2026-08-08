# Secure 2-Tier AWS Network Architecture - VPC, NAT Gateway, RDS & VPC Peering

Deployed a Java web application (Apache Tomcat) with an Amazon RDS database backend using a **private-subnet architecture**, so that neither the application server nor the database is directly reachable from the public internet.

![Architecture](architecture-diagram.png)

---

## 📌 Project Overview

|                |                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------- |
| **Goal**       | Design and deploy a production-style, secure network layout for a Java web app + database |
| **Cloud**      | AWS (ap-south-1 / Mumbai)                                                                 |
| **App**        | Student/Employee Management System (Java, deployed on Tomcat 9)                           |
| **Database**   | Amazon RDS (MariaDB), private, not publicly accessible                                    |
| **Networking** | Custom VPC, public + private subnets, NAT Gateway, Route Tables, VPC Peering              |

---

## 🏗️ Architecture

**Single-VPC design (Phase A):**

| Component            | CIDR / Detail                     | Purpose                                    |
| -------------------- | --------------------------------- | ------------------------------------------ |
| VPC (`my-vpc-a`)     | `10.0.0.0/16`                     | Main project VPC                           |
| Public Subnet        | `10.0.0.0/20`                     | Bastion/jump host + NAT Gateway            |
| Private Subnet - App | `10.0.16.0/20`                    | Tomcat app server (no public IP)           |
| Private Subnet - DB  | `10.0.32.0/20`                    | RDS instance                               |
| Internet Gateway     | `my-igw`                          | Internet access for the public subnet      |
| NAT Gateway          | in public subnet, with Elastic IP | Outbound-only internet for private subnets |
| Public Route Table   | `0.0.0.0/0 → IGW`                 | Attached to public subnet                  |
| Private Route Table  | `0.0.0.0/0 → NAT Gateway`         | Attached to both private subnets           |

**Multi-VPC extension (Phase B) - VPC Peering:**

| Component           | Detail                                                            |
| ------------------- | ----------------------------------------------------------------- |
| VPC (`my-vpc-b`)    | `10.1.0.0/16` - simulates a shared services / monitoring VPC      |
| Peering Connection  | `my-vpc-a ⇄ my-vpc-b`, private routing, no internet involved      |
| Route table updates | Added on **both** sides, pointing to the peer CIDR via `pcx-xxxx` |

---

## 🔒 Security Design

Traffic is restricted using **least-privilege Security Groups**, layered on top of the subnet isolation:

| Security Group | Attached to         | Inbound Rules                                       |
| -------------- | ------------------- | --------------------------------------------------- |
| `jump-sg`      | Bastion host        | SSH (22) from my IP only                            |
| `app-sg`       | Tomcat EC2 instance | SSH (22) from `jump-sg`, HTTP 8080 from app clients |
| `db-sg`        | RDS instance        | MySQL/MariaDB (3306) from `app-sg` **only**         |

RDS is deployed with **"Publicly accessible" = No**, inside a DB subnet group made of private subnets only.

---

## ⚙️ What I Built - Step by Step

1. Created a custom VPC and manually planned CIDR ranges for public/private subnets
2. Set up an Internet Gateway and public route table for the bastion/NAT subnet
3. Deployed a NAT Gateway (in the **public** subnet) to give private subnets outbound-only internet access
4. Built a private route table pointing `0.0.0.0/0` to the NAT Gateway, associated it with both private subnets
5. Configured Security Groups so only the app tier can reach the database tier
6. Launched RDS (MariaDB) inside the private DB subnet, publicly inaccessible
7. Deployed the Java application on Tomcat 9 on a private EC2 instance, reachable only via a bastion host
8. Connected the app to RDS using the private endpoint
9. Extended the setup with a second VPC and configured VPC Peering for private cross-VPC connectivity

---

## 🐛 Key Issue Diagnosed & Fixed

**Problem:** Private subnet instances (app server, jump server) had no internet access despite a NAT Gateway being present.

**Root cause:** The NAT Gateway was mistakenly created inside the **private** subnet instead of the **public** subnet.

**Why that breaks things:** A NAT Gateway needs its own route to the Internet Gateway to function. If it sits in a subnet whose route table has no IGW route, the NAT Gateway itself can't reach the internet - so nothing behind it can either.

**Fix:** Deleted and recreated the NAT Gateway inside the public subnet (with an Elastic IP), then re-pointed the private route table's `0.0.0.0/0` route to the new NAT Gateway ID.

More scenarios documented in [`docs/troubleshooting.md`](docs/troubleshooting.md).

---

## 🧰 Tech Stack

- **AWS:** VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables, Security Groups, RDS, VPC Peering, EC2
- **Application:** Java, Apache Tomcat 9
- **Database:** MariaDB (Amazon RDS)

---

## 📂 Repo Structure

```
aws-vpc-rds-deployment/
├── README.md
├── architecture-diagram.png
├── docs/
│   ├── troubleshooting.md      # real issues hit + how they were debugged
│   └── interview-notes.md      # Q&A tied to this project
├── screenshots/
│   ├── vpc-subnets.png
│   ├── nat-gateway.png
│   ├── route-tables.png
│   ├── rds-config.png
│   └── app-running.png
└── scripts/
    └── setup-commands.sh       # AWS CLI commands used, in order
```

---

## 📖 Notes

This project was built as a self-directed, interview-preparation exercise to practice the exact kind of networking task a junior Cloud/DevOps engineer is assigned in a real company - starting from a one-paragraph brief, designing the architecture, deploying it, and debugging real connectivity issues along the way.
