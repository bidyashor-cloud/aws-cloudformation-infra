# AWS CloudFormation Infrastructure Deployment

## Overview
This project demonstrates deploying and managing AWS infrastructure using **CloudFormation** in the **Mumbai (ap-south-1)** region.  
It provisions a complete environment including networking, compute, and database resources while staying **Free Tier–safe**.

## Architecture
- VPC with CIDR `10.0.0.0/16`
- Two public subnets across multiple AZs
- Internet Gateway and routing
- EC2 instance (t3.micro, Amazon Linux 2023)
- RDS MySQL instance (db.t3.micro)
- Security groups with least-privilege access

## Services Used
- AWS CloudFormation
- Amazon EC2
- Amazon RDS (MySQL)
- Amazon VPC
- AWS CLI

## Deployment Steps
```bash
aws cloudformation create-stack \
  --stack-name MyCloudFormationStack \
  --template-body file://cloudformation-template.yaml \
  --parameters \
    ParameterKey=KeyPairName,ParameterValue=awscli \
    ParameterKey=DBUsername,ParameterValue=adminuser \
    ParameterKey=DBPassword,ParameterValue=StrongPass123 \
  --region ap-south-1
