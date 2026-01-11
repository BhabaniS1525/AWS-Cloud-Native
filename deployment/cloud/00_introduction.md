# 🚀 Project Overview: Re-architect with AWS

This project focuses on **refactoring (re-architecting) an application using AWS managed services**.
Instead of running workloads on self-managed servers or EC2 instances, the application is migrated to **AWS PaaS and SaaS services** to achieve:

- Higher agility
- Better scalability
- Improved performance
- Increased availability
- Reduced operational overhead

This approach goes beyond _lift-and-shift_ and represents a **modern cloud-native architecture**.

### 🔄 What Is Refactoring (Re-Architecture)?

Refactoring means **redesigning the application architecture** to fully leverage cloud capabilities.

Unlike lift-and-shift strategies:

- Self-managed services are **replaced with managed services**
- Server maintenance is **eliminated**
- AWS-native services are used wherever possible

This strategy is commonly adopted to:

- Improve business continuity
- Enable elastic scaling
- Reduce operational complexity
- Accelerate feature delivery

### ⚠️ Problems with Traditional Architecture

In traditional environments (on-premises, virtual machines, or EC2-based setups):

- Multiple specialized teams are required:

  - System administrators
  - Cloud engineers
  - Database administrators
  - Monitoring and operations teams

- High **capital expenditure** and **ongoing operational costs**
- Manual scaling and deployments
- Limited automation
- Poor fault tolerance and slow recovery

Managing databases, messaging systems, caching layers, networking, and web servers manually quickly becomes **complex, expensive, and error-prone**.

### ✅ Why Use AWS PaaS and SaaS Services?

By adopting AWS-managed services:

- No server provisioning or patching
- Built-in high availability and scaling
- Pay-as-you-go pricing model
- Easier automation and integration
- Strong Infrastructure as Code (IaC) support
- Minimal dependency on large operations teams

This significantly reduces **Mean Time to Recovery (MTTR)** and improves overall system reliability.

### 🧰 AWS Services Used in This Project

#### Frontend / Application Layer

- **AWS Elastic Beanstalk**

  - Replaces Tomcat running on EC2
  - Automatically manages EC2, Load Balancers, and Auto Scaling

- **Amazon S3**

  - Stores application artifacts

#### Backend Services

- **Amazon RDS**

  - Replaces MySQL running on VM or EC2

- **Amazon ElastiCache**

  - Replaces Memcached on EC2

- **Amazon MQ**

  - Replaces RabbitMQ on EC2

#### Networking, Monitoring, and Delivery

- **Amazon Route 53**

  - DNS management

- **Amazon CloudFront**

  - Global content delivery and caching

- **Amazon CloudWatch**

  - Monitoring, logging, alarms, and scaling metrics

### 🏗️ High-Level Request Flow

![diagram](../resources/Images/AWS_cloud_native.png)

1. User accesses the application URL
2. DNS resolution via **Route 53**
3. Request is served through **CloudFront**
4. Traffic reaches the **Elastic Beanstalk Load Balancer**
5. Load Balancer routes traffic to EC2 instances in an Auto Scaling Group
6. Application communicates with:

   - Amazon RDS
   - Amazon ElastiCache
   - Amazon MQ

7. Application artifacts are stored in Amazon S3
8. Health, scaling, and metrics are monitored by CloudWatch
