# Summer Internship Project (Technical guftgu)
## AWS Cloud Computing

## Project Title
**Create an EC2 Instance in Mumbai Region, Generate Logs on the Server, and Export Them to an S3 Bucket**

---

## University
**GLA University, Mathura**

---

## Submitted By
- Aastha Jaiswal (2215000008)  
- Farkansh Gupta (2215000653)  
- Harsh Pathak (2215000747)  
- Habiba Subhani (2215000713)  
- Khushi Sahu (2215000910)

---

## Under Supervision
- Raushan Kumar Singh  
- Ruby Panwar  

---

## Problem Statement
Managing logs on EC2 instances can become challenging due to storage limitations, security requirements, performance impact, and difficulty in analyzing large volumes of log data. This project focuses on solving the following problems:

- Log Storage and Management  
- Log Analysis and Insights  
- Log Security and Compliance  
- Log Retention and Archiving  
- Instance Performance and Resource Utilization  
- Log Centralization and Aggregation  

---

## Objective
The main objective of this project is to:
- Create an EC2 instance in the Mumbai region
- Generate logs on the EC2 server
- Export and store these logs securely in an Amazon S3 bucket
- Reduce storage and performance overhead on the EC2 instance
- Enable centralized and scalable log management

---

## Technologies Used
- Amazon EC2  
- Amazon S3  
- AWS CLI  
- AWS IAM  
- Amazon CloudWatch Logs  

---

## Project Architecture
1. EC2 instance generates logs  
2. CloudWatch Logs collects and manages logs  
3. Logs are exported from CloudWatch to Amazon S3  
4. S3 stores logs securely for analysis and long-term retention  

---

## Steps to Execute the Project

### 1. Create an EC2 Instance
- Login to AWS Management Console  
- Navigate to EC2 service  
- Launch a new EC2 instance  
- Select Amazon Linux AMI  
- Choose instance type  
- Create or select a key pair  
- Configure security group (allow HTTP & HTTPS)  
- Launch the instance  

---

### 2. Create and Attach IAM Role
- Create an IAM role with CloudWatch Logs permissions  
- Attach the IAM role to the EC2 instance  

---

### 3. Connect to EC2 Instance
- Connect to the EC2 instance using SSH  

---

### 4. Install and Configure CloudWatch Logs
Run the following commands on the EC2 instance:

```bash
sudo yum update -y
sudo yum install -y awslogs
sudo service awslogs start
sudo systemctl start awslogsd
