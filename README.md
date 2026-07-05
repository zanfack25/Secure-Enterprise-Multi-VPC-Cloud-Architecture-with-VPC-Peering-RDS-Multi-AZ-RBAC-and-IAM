# Secure-Enterprise-Multi-VPC-Cloud-Architecture-with-VPC-Peering-RDS-Multi-AZ-RBAC-and-IAM
Secure Multi-VPC Cloud Architecture with VPC Peering, RDS Multi-AZ and Enterprise IAM

# Secure Multi-VPC Cloud Architecture with VPC Peering, RDS Multi-AZ and Enterprise IAM


## Project Overview

This project demonstrates the design and implementation of a **secure multi-tier cloud architecture** that separates application services from database services using **Virtual Private Cloud (VPC) segmentation** and **VPC Peering**. The solution applies enterprise cloud security principles by isolating workloads into dedicated network boundaries, enforcing **least privilege access** through IAM and RBAC, and deploying a highly available PostgreSQL database across multiple Availability Zones.

The project also implements role-based access models for **Frontend Developers, Backend Developers, and Cloud Architects** across both **AWS IAM** and **Microsoft Azure RBAC**, demonstrating cross-cloud identity and access management practices.

---

# Objectives

The objectives of this project were to:

* Design a secure multi-VPC cloud architecture
* Implement network segregation between application and database workloads
* Deploy a highly available PostgreSQL database in private subnets
* Configure secure communication using VPC Peering
* Implement Role-Based Access Control (RBAC) following the Principle of Least Privilege
* Secure application access to backend databases
* Demonstrate enterprise IAM design across AWS and Azure
* Implement resilient networking and high availability best practices

---

# Solution Architecture

```text
                    Internet
                        │
                 Internet Gateway
                        │
                 Public Subnet
                        │
                EC2 Web Application
                        │
               Web Security Group
                        │
──────────────────────────────────────────────
              App-VPC (10.0.0.0/16)
──────────────────────────────────────────────
             │
             │ VPC Peering Connection
             ▼
──────────────────────────────────────────────
            Data-VPC (10.1.0.0/16)
──────────────────────────────────────────────
      Private Database Subnets
            │             │
            │             │
     Amazon RDS PostgreSQL
         Multi-AZ Deployment
```

---

# Cloud Services Used

| AWS Service              | Purpose                           |
| ------------------------ | --------------------------------- |
| Amazon VPC               | Network segmentation              |
| Public & Private Subnets | Workload isolation                |
| VPC Peering              | Secure communication between VPCs |
| Route Tables             | Inter-VPC routing                 |
| Internet Gateway         | Public connectivity               |
| NAT Gateway              | Secure outbound internet access   |
| Amazon EC2               | PHP web application hosting       |
| Amazon RDS PostgreSQL    | Managed relational database       |
| Multi-AZ Deployment      | High availability                 |
| IAM                      | Identity management               |
| IAM Policies             | Least privilege permissions       |
| IAM Groups               | Team-based access management      |
| IAM Roles                | Separation of duties              |
| Security Groups          | Network firewall                  |
| CloudWatch               | Monitoring and logs               |

---

# Azure Services Used

* Azure Role-Based Access Control (RBAC)
* Custom Roles
* User Groups
* Monitoring permissions
* Database permissions
* Virtual Network permissions

---

# Key Cloud Features Implemented

## Virtual Network Segregation

The infrastructure separates application services from database services using two independent Virtual Private Clouds.

### App-VPC

* Public subnet for web application
* Private subnet for internal resources
* Internet Gateway
* NAT Gateway
* Web server deployment

<img width="1404" height="703" alt="image" src="https://github.com/user-attachments/assets/083b1782-3ebb-439e-9d74-ca79baf8fa0f" />




### Data-VPC

* Dedicated private database network
* No public internet exposure
* PostgreSQL database deployment
* Isolated routing

  

<img width="1404" height="703" alt="image" src="https://github.com/user-attachments/assets/b8072eb6-a269-47d4-b1e6-b91b308c4161" />




### Benefits

* Reduced attack surface
* Better security boundaries
* Easier operational management
* Independent scaling of application and data layers

---

# Secure VPC Peering

A secure VPC Peering connection was established between the App-VPC and Data-VPC.

Implemented:

* Peering Request
* Peering Acceptance
* Route Table Updates
* Private communication between VPCs

Application servers communicate with the database entirely through private IP addresses without exposing the database to the public internet.

Peering Connection
-Requester CIDRs: App-VPC -10.0.0.0/16
-Requester VPC: vpc-0361c9916ae73eb4f / App-VPC
-Accepter VPC: vpc-08fbe91734162e5dd / Data-VPC
-Accepter CIDRs: 10.1.0.0/16


<img width="1176" height="703" alt="image" src="https://github.com/user-attachments/assets/d88a6f37-fa31-4975-88f6-a89026640cc7" />



---

# Network Security and Segregation

Network security follows defense-in-depth principles.

Implemented:

* Dedicated Public and Private Subnets
* Route Table Segregation
* Internet Gateway
* NAT Gateway
* Security Groups
* Private Database Network
* Controlled traffic between VPCs

## a) App-VPC Route Tables
App-VPC -Public Route table
- Destination: App-VPC CIDR: 10.0.0.0/16 --> Target: local
- Destination: 0.0.0.0/0--> Target: IGW: App-IGW
- Destination: Data-VPC CIDR 10.1.0.0/16 --> Target: Peer Connection

<img width="1081" height="599" alt="image" src="https://github.com/user-attachments/assets/644106a1-8f49-426f-ae57-bf8c5ac2e708" />

## -subnet association

<img width="1081" height="432" alt="image" src="https://github.com/user-attachments/assets/a3515b11-7737-401c-9e8d-2a191b5aa5db" />

## App-VPC - Private Route Table

- Destination: App-VPC CIDR: 10.0.0.0/16 --> Target: local
- Destination: 0.0.0.0/0--> Target: NGW: roland-VPC-NatGW
- Destination: Data-VPC CIDR 10.1.0.0/16 --> Target: Peer Connection

<img width="1081" height="599" alt="image" src="https://github.com/user-attachments/assets/c010678c-22fc-4f66-b41a-0187c31c4a83" />

- subnet association
  
<img width="1081" height="622" alt="image" src="https://github.com/user-attachments/assets/fc32d30a-2efa-446a-9c8c-64b7266d1ce5" />

## b) Data-VPC - Private Route Table
- Destination: Data-VPC CIDR: 10.1.0.0/16 --> Target: local
- Destination: App-VPC CIDR 10.0.0.0/16 --> Target: Peer Connection

  <img width="1081" height="495" alt="image" src="https://github.com/user-attachments/assets/806c2a95-7cf9-4cc3-b4ec-85f127273291" />

subnet association

<img width="1081" height="622" alt="image" src="https://github.com/user-attachments/assets/b0f39301-d40d-4df6-b9e8-c83a84a9858b" />


---

# Amazon RDS Implementation

A managed PostgreSQL database was deployed inside the Data-VPC.

## Features

* PostgreSQL
* Amazon RDS
* Private subnet deployment
* Dedicated Database Subnet Group
* Database Endpoint
* Application connectivity through private networking

The application securely accesses the database using the RDS endpoint across the VPC Peering connection.

## Proof that the database is deployed and only accessible from private subnets
 
-RDS Instance: roland-datavpc-postgresdb
-Multi-AZ
-Endpoint: roland-datavpc-postgresdb.cz26646eog7k.ca-central-1.rds.amazonaws.com
-VPC :Data-VPC (vpc-08fbe91734162e5dd)
-Subnets
  Data-Private-Subnet- (subnet-0d843a2650dd64e88) (10.1.1.0/24)
  Data-Private-Subnet-2- (subnet-01614a17f23ce53cf) (10.1.2.0/24)

<img width="1081" height="760" alt="image" src="https://github.com/user-attachments/assets/46013c9e-9a9f-4d68-81b6-97372b200766" />

### Database Subnets Details

<img width="1081" height="760" alt="image" src="https://github.com/user-attachments/assets/0cb59bc0-484f-4def-b0f4-c9b94411813f" />

---

# High Availability

The database layer was designed for continuous availability.

Implemented:

* Amazon RDS Multi-AZ Deployment
* Database Subnet Group
* Multi-Availability Zone architecture
* Automatic failover
* Redundant storage

Benefits

* Improved reliability
* Reduced downtime
* Automatic recovery during failures


<img width="1431" height="1018" alt="image" src="https://github.com/user-attachments/assets/6a8b91de-dc18-40d0-a677-064c6747edf9" />



---

# Fault Tolerance

The architecture improves resilience through:

* Multi-AZ database deployment
* Redundant database storage
* Managed RDS failover
* Network isolation
* Independent VPC architecture

---

# Secure Database Architecture

The PostgreSQL database is protected by multiple security layers.

Implemented:

* Private subnets only
* Dedicated Data-VPC
* No public IP assignment
* Security Group restrictions
* Private endpoint communication
* Controlled application access

This architecture prevents direct Internet access to the database while allowing secure communication from the application tier.

## Data-VPC - Private Route Table
- Destination: Data-VPC CIDR: 10.1.0.0/16 --> Target: local
- Destination: App-VPC CIDR 10.0.0.0/16 --> Target: Peer Connection


<img width="1081" height="495" alt="image" src="https://github.com/user-attachments/assets/3c192422-8314-4c46-9081-ca9b2935e00b" />

<img width="1081" height="760" alt="image" src="https://github.com/user-attachments/assets/26ad33c8-96aa-48cc-9bdc-2e63f4b69fbb" />



---

# Web Application Integration

A PHP application was deployed on an EC2 instance inside the App-VPC.

The application:

* Connects to Amazon RDS using the database endpoint
* Reads employee records
* Dynamically populates the front-end interface
* Demonstrates secure application-to-database communication across VPCs

## Proof that the Web application is successfully able to read information from the database in the Data-VPC.

### a) Web Server configuration: EC2 instance

<img width="1211" height="1022" alt="image" src="https://github.com/user-attachments/assets/ac0c10f5-41ea-42de-b025-e7d5f38dc72c" />



---

# NAT Gateway Implementation

Private resources require outbound Internet connectivity for updates and package installations.

Implemented:

* NAT Gateway
* Private Route Tables
* Secure outbound traffic
* No inbound Internet exposure


WebServer Instance Networking: 

### Instance Networking 

<img width="1361" height="1018" alt="image" src="https://github.com/user-attachments/assets/824ca9b5-e8d4-4af6-8bbf-7a4e8f167ee5" />

### testing the Web Server welcome page : Welcome page : http://15.223.192.218/

<img width="743" height="1053" alt="image" src="https://github.com/user-attachments/assets/71915391-415f-4ce0-96ac-f25a9d683297" />

### Testing that the App Data are pulled from the RDS Database to populate the front-end 

Employee data readed from the Database in the Data-VPC private subnet :http://15.223.192.218/roland.php? 

<img width="782" height="1040" alt="image" src="https://github.com/user-attachments/assets/4e40a2ef-6dc4-4f43-a8ec-b01c2cbbc45c" />


---

# IAM Security Model

The project implements enterprise Identity and Access Management using the Principle of Least Privilege.

### IAM Components

* IAM Roles
* IAM Policies
* IAM Groups
* Role Assumption
* Permission Separation


## Configure Web Security Group for EC2 instance


---

# Separation of Duties

The project enforces separation of responsibilities by assigning different permissions to each operational team.

## Frontend Developer Role

Responsibilities

* Read-only Amazon S3 access
* View EC2 instance information
* Access CloudWatch logs
* Deploy frontend code

No database or infrastructure administration permissions.

### IAM access is setup for Frontend Developers.

Role Name: FrontendDeveloperRole
  Permissions (Policy):FrontendDeveloperPolicy
       AmazonS3ReadOnlyAccess: To upload their code and deploy
       Limited EC2 describe permissions : read instance information when needed.
       AmazonCloudWatch: To view application logs and metrics
  Description:
  This role enable frontend developers to interact with S3 bucket to
  deploy their code and to get minimal ccess to AWS EC2 instance if
  needed.
Group: FrontendDevelopersGroup

### Create FrontendDeveloperPolicy Policy

<img width="854" height="793" alt="image" src="https://github.com/user-attachments/assets/fe7bbf8b-1233-4001-97ba-e152aa0cf781" />

### Create FrontendDeveloperRole and attach the FrontendDeveloperPolicy

<img width="1353" height="793" alt="image" src="https://github.com/user-attachments/assets/9bfb1e73-e28d-41f1-88c5-93d9757e0583" />

### Create a user Group FrontendDevelopersGroup and attach the FrontendDeveloperPolicy


<img width="1101" height="874" alt="image" src="https://github.com/user-attachments/assets/8f507c50-7f5e-4d38-a2fe-d8410af87da4" />

### Now Each FrontEnd developer could be added to the group and assume the role
-- Create FrontEndUser and add the user to FrontendDevelopersGroup

<img width="1133" height="799" alt="image" src="https://github.com/user-attachments/assets/e1d71833-a13d-4345-b620-e9d3b9857766" />



---

### Backend Developer Role

Responsibilities

* Manage backend application deployment
* Read and write access to Amazon RDS
* Read-only S3 access
* View CloudWatch logs
* Limited EC2 access

### IAM access is setup for Backend Developers

  Role Name: BackEndDeveloperRole
  Permissions (Policy):BackEndDeveloperPolicy
       EC2 Intance: for deploy or maintaining the backend application,
       RDS (read/write): to interact with the application database via API
       S3 ReadOnlyAccess: To upload their code and deploy
      "logs:GetLogEvents"
       Limited EC2 describe permissions : read instance information when needed.
       CloudWatch : To access application logs and metrics
  Description:
    This role enable backend developers to interact with S3 bucket to
    deploy Application backend code, interact with RDS database via the
    Application logic, and to get minimal ccess to AWS EC2 instance if
    needed.
  Group: BackEndDevelopersGroup
---
### Create BackEndDeveloperPolicy Policy

<img width="828" height="754" alt="image" src="https://github.com/user-attachments/assets/cd610a8f-0496-40df-baf8-f9d4ffd838c6" />

### Create BackEndDeveloperRole and attach the BackEndDeveloperPolicy 

<img width="1031" height="880" alt="image" src="https://github.com/user-attachments/assets/03505a6e-f004-4873-bba9-6ec79d3a7d15" />

### Create a user Group BackEndDevelopersGroup and attach the BackEndDeveloperPolicy

<img width="1062" height="880" alt="image" src="https://github.com/user-attachments/assets/e32cc4a2-6275-41d9-a9c7-1e69d393bb96" />

### Now Each BackEnd developper could be added to the group and assume the role : Create BackEndUser and add the user to BackEndDevelopersGroup

<img width="1183" height="880" alt="image" src="https://github.com/user-attachments/assets/c4dc3587-52cd-4ae8-906b-e1482de28c6f" />




## Cloud Architect Role

Responsibilities

* Design infrastructure
* Manage EC2
* Manage RDS
* Configure VPC networking
* Manage Security Groups
* Configure IAM
* Design CI/CD
* Configure CloudWatch
* Systems Manager administration

This role provides administrative infrastructure capabilities while maintaining separation from application development teams.

### IAM access setup for Cloud Architects

Role Name: CloudArchitectRole
Permissions (Policy):CloudArchitectPolicy
   EC2 and RDS: to manage infrastructure compute and data resources
   IAM : to assign, manage roles and policies related to infrastructure and
deployments
   CloudWatch: for monitoring resources and logs
   CodeDeploy and CodeBuild: for designing the CI/CD pipeline
   S3 : to create and remove bucket as need
   VPC and Security Groups: to grant and revoke access to resources
   Logs access
   Systems Manager : to manage and access SSM Session
Description:
  This role enable Cloud Architect to manage infrastructure, database,
  compute resources, manage IAM roles and security groups, CI/CD
  pipeline and monitoring.
Group: CloudArchitectsGroup

### Create CloudArchitectPolicy Policy

<img width="443" height="754" alt="image" src="https://github.com/user-attachments/assets/8219fb66-28de-46b4-8154-e6c48af12f99" />

<img width="443" height="812" alt="image" src="https://github.com/user-attachments/assets/d57d608f-c3b8-4653-8d63-a1646faebe14" />

### Create CloudArchitectRole and attach the CloudArchitectPolicy

<img width="1269" height="884" alt="image" src="https://github.com/user-attachments/assets/13ee508c-ae3c-4909-91ad-d068830b6e7a" />


### Create a user Group CloudArchitectsGroup and attach the CloudArchitectPolicy


<img width="1188" height="884" alt="image" src="https://github.com/user-attachments/assets/339afd0d-d42e-4964-a130-f31be7a967fc" />

### Now Each Cloud Architect could be added to the group and assume the role : Create CloudArchitectUser and add the user to CloudArchitectsGroup

<img width="1152" height="884" alt="image" src="https://github.com/user-attachments/assets/95dccad1-f1b6-4957-bdc6-7a7ec9fdc40a" />


---

# Azure RBAC Implementation

The same security model was implemented using Azure Role-Based Access Control.

Custom roles were created for:

* Frontend Developers
* Backend Developers
* Cloud Architects

Each role was assigned to dedicated Azure AD Groups following the Principle of Least Privilege.

This demonstrates consistent identity governance across multiple cloud providers.

---

# Security Best Practices Demonstrated

* Network Segmentation
* Defense in Depth
* Private Database Deployment
* Least Privilege IAM
* Role-Based Access Control
* Dedicated Security Groups
* Private Routing
* Secure Database Connectivity
* Multi-VPC Architecture
* Separation of Duties

---

# Results

Successfully implemented an enterprise-style cloud architecture featuring:

* Secure multi-VPC design
* Private database infrastructure
* VPC Peering connectivity
* Amazon RDS Multi-AZ deployment
* Highly available database architecture
* Network segregation between application and data layers
* Secure web application integration
* NAT Gateway for protected outbound connectivity
* Enterprise IAM design using roles, groups, and policies
* Cross-cloud RBAC implementation on AWS and Azure

The application successfully connected to the PostgreSQL database hosted inside the isolated Data-VPC through the VPC Peering connection, demonstrating secure private communication between application and database tiers.

---

# Skills Demonstrated

* AWS VPC Design
* Multi-VPC Architecture
* VPC Peering
* Route Table Configuration
* Network Segmentation
* Public & Private Subnets
* Amazon EC2
* Amazon RDS PostgreSQL
* Multi-AZ Database Deployment
* Database Security
* Security Groups
* Internet Gateway
* NAT Gateway
* IAM Policies
* IAM Roles
* IAM Groups
* Role-Based Access Control (RBAC)
* Least Privilege Security
* Separation of Duties
* Cloud Security Architecture
* Microsoft Azure RBAC
* Cross-Cloud Identity and Access Management
* Enterprise Cloud Networking
