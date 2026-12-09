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
