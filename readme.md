# AWS Practical Assessment – VPC, EC2, Database & VPC Peering

---

# Introduction

This project demonstrates the design and deployment of a secure multi-region AWS infrastructure for a portfolio application. The project focuses on core AWS networking and compute services, including Virtual Private Clouds (VPCs), Public and Private Subnets, EC2 Instances, Security Groups, Database Configuration, Route Tables, Internet Gateway, and Cross-Region VPC Peering.

The infrastructure is deployed across two AWS Regions:

US East (N. Virginia)
Asia Pacific (Mumbai)

The primary goal is to establish secure communication between resources located in different regions while following AWS networking best practices.

---

# Architecture Overview
Internet | Internet Gateway | ----------------------------------- | Portfolio-VPC-Virginia | ----------------------------------- | Public Subnet | | └── Public-Server | | | | Private Subnet | | └── DB-Server | ----------------------------------- | VPC Peering | ----------------------------------- | Portfolio-VPC-Mumbai | ----------------------------------- | Private Subnet | | └── Mumbai-Private-Server | -----------------------------------

---
# Steps Performed
---

## 1. VPC Creation

### Portfolio-VPC-Virginia

![alt text](img/VPC-V.png)




Description:

* Created VPC in US East (N. Virginia)
* CIDR Block: 10.0.0.0/16

---

### Portfolio-VPC-Mumbai


![alt text](img/vpc-m.png)
Description:

* Created VPC in Asia Pacific (Mumbai)
* CIDR Block: 192.168.0.0/16

---

## 2. Subnets

### Virginia Public & Private Subnet



![alt text](img/sub-v.png)
Description:

* CIDR: 10.0.1.0/24
* Internet Accessible
*CIDR: 10.0.2.0/24
*No Direct Internet Access



### Mumbai Private Subnet



Description:

* CIDR: 192.168.1.0/24
![alt text](img/sub-m.png)
---

## 3. Route Tables

### Public Route Table


Description:

* Route to Internet Gateway configured.

### Private Route Table

Description:

* Local routing configured.
![alt text](img/rout.png)
---

## 4. EC2 Instances

Description:

### Public-Server

* Running State
* Public IP Assigned
![alt text](img/Public-server.png)

### DB-Server

* Running State
* Private Subnet
![alt text](img/DB-SERVER.png)

### Mumbai-Private-Server

* Running State
* Private Subnet
![alt text](img/mumbai-private-server.png)
---

## 5. Security Groups


Description:

* SSH Access Configured
* HTTP Access Configured
* ICMP Rules Configured
* Internal Communication Allowed
![alt text](img/sq.png)
---

## 6. Portfolio Website


Description:

* Portfolio Website Successfully Hosted
* Accessible using Public IP Address

Example:

```text id="ajic0k"
http://3.239.164.250/
```
![alt text](img/portfolio.png)
---

## 7. Database Creation

Description:

* portfolio_db database created successfully.

---
### Table Creation

* users table created successfully.
![alt text](img/database.png)


---

## 8. VPC Peering Configuration


Description:

* Cross-Region VPC Peering established.
* Status: Active

Peering Connection:

```text id="6rwd4v"
Portfolio-VPC-Virginia
        ↔
Portfolio-VPC-Mumbai
```
![alt text](<img/peerng -conection.png>)
---

## 9. Successful Ping Test

Description:

* Connectivity verified between private EC2 instances.
* Ping successful from Virginia to Mumbai.
* Ping successful from Mumbai to Virginia.

Command Used:

```bash id="aebk1m"
ping < 10.0.3.155>
```
![alt text](<img/ping mumbai.png>)
---

# Summary

All AWS resources were successfully deployed and configured according to the project requirements. The portfolio website was hosted on a public EC2 instance, the database was configured on a private EC2 instance, and secure communication between Virginia and Mumbai VPCs was established using Cross-Region VPC Peering.

The project successfully demonstrated:

* AWS VPC Architecture
* Public & Private Subnets
* EC2 Deployment
* Security Groups
* Apache Web Server
* MariaDB Database
* Route Tables
* Internet Gateway
* Cross-Region VPC Peering
* Network Connectivity Testing
