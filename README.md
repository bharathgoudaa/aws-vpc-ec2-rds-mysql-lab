# Secure AWS VPC, EC2 & Private Amazon RDS (MySQL) Deployment

## Overview
This project demonstrates a production-aligned, multi-tier AWS network and database architecture built in `ap-south-1` (Mumbai). An Ubuntu EC2 application instance (`t3.micro`) deployed in a public subnet securely connects over private VPC routing to an isolated Amazon RDS MySQL 8.4 instance (`db.t4g.micro`) placed in a private DB Subnet Group.

## Architecture Diagram
```mermaid
graph LR
    User[Admin / SSH] -->|TCP 22| IGW[Internet Gateway]
    subgraph VPC [Custom VPC: rds-project-vpc]
        subgraph PublicSubnet [Public Subnet - ap-south-1a]
            EC2[EC2 Ubuntu t3.micro<br/>EC2-App-SG]
        end
        subgraph PrivateSubnets [Private DB Subnet Group - ap-south-1a & 1b]
            RDS[(Amazon RDS MySQL 8.4<br/>db.t4g.micro<br/>RDS-DB-SG)]
        end
        IGW --> EC2
        EC2 -->|TCP 3306| RDS
    end


```

## Key Architectural & Security Decisions
* **Multi-AZ Network Isolation:** Built a custom VPC (`rds-project-vpc`) segmented into public and private subnets across two Availability Zones (`ap-south-1a` and `ap-south-1b`) to satisfy Amazon RDS DB Subnet Group high-availability requirements.
* **Zero Public Database Exposure:** Configured `rds-project-db` with `Publicly accessible: No`, ensuring no public IP is assigned and all database traffic stays strictly within internal VPC routing.
* **Security Group Chaining (Least Privilege):** Configured `RDS-DB-SG` to accept inbound MySQL traffic (`TCP 3306`) exclusively from the application tier Security Group ID (`EC2-App-SG`), avoiding broad CIDR rules.
* **Resource Lifecycle & Cost Hygiene:** Verified end-to-end read/write persistence and executed a clean dependency-ordered teardown (RDS -> EC2 -> VPC) to maintain zero ongoing infrastructure spend.

## Implementation & Verification

### 1. Custom VPC & Multi-AZ Subnet Topology
Created `rds-project-vpc` with dedicated public and private subnets across `ap-south-1a` and `ap-south-1b`, custom route tables, and an Internet Gateway attached to the public tier.
![VPC Resource Map](vpc-resource-map.png)

### 2. Application Tier (EC2)
Provisioned an Ubuntu `t3.micro` instance (`rds-project-ubuntu`) inside the public subnet (`ap-south-1a`) with SSH access restricted via `EC2-App-SG`.
![EC2 Application Instance](ec2-app-instance.png)

### 3. Private Database Tier (Amazon RDS MySQL)
Deployed `rds-project-db` (MySQL Community 8.4, `db.t4g.micro`) inside `rds-project-subnet-group` with public accessibility disabled.
![RDS Private Configuration](rds-private-configuration.png)

### 4. Security Group Chaining
Configured `RDS-DB-SG` inbound rules to allow port `3306` strictly from `EC2-App-SG`.
![RDS Security Group Chaining](rds-security-group-chaining.png)

### 5. End-to-End Connectivity & SQL Verification
Installed `mysql-client` on the EC2 instance, connected via the private RDS DNS endpoint, created the `rds_lab` schema, and verified data persistence.
![MySQL RDS Connection](mysql-rds-connection.png)
