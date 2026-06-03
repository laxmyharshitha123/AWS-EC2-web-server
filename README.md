# AWS EC2 Web Server Project

## Overview
This project demonstrates how to host a web application on an AWS EC2 instance using secure and scalable cloud infrastructure.

## Introduction
Amazon Web Services (AWS) provides cloud computing services. In this project, an EC2 instance is used to host an application with scalability, security, and reliability.

## Problem Statement
- Need a secure and scalable server.
- Traditional servers are costly.
- AWS EC2 provides a cost-effective solution.

## AWS Services Used

### Amazon EC2
Provides virtual servers (instances) to run applications.

### Amazon VPC
Creates a private network within AWS.

### Security Groups
Acts as a virtual firewall for EC2 instances.

### Network ACLs
Acts as firewall protection at the subnet level.

### AWS IAM
Controls user access and permissions securely.

### AWS CloudTrail
Records all actions performed in AWS.

### Amazon CloudWatch
Monitors EC2 performance and resource utilization.

## Architecture
(Add Architecture Diagram Screenshot Here)

## Implementation Steps

1. Created AWS account.
2. Created IAM users and groups.
3. Created VPC.
4. Launched EC2 instance.
5. Configured Security Groups.
6. Connected to EC2 using SSH.
7. Installed and configured web server.

## Security Configuration

- SSH Port 22 enabled.
- HTTP Port 80 enabled.
- IAM users with limited permissions.
- Security Groups configured.

## Monitoring

- CloudTrail for activity logging.
- CloudWatch for performance monitoring.

## Output

- EC2 instance launched successfully.
- Secure access configured.
- Application hosted successfully.

## Conclusion

AWS EC2 provides a flexible, scalable, and secure platform for hosting applications. Security and monitoring are easy to manage using AWS services.

## Author

Harshitha