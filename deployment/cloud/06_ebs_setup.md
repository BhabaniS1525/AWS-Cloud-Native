# 🚀 Setting Up AWS Elastic Beanstalk Environment (Refactoring Project)

In this step, we set up an **AWS Elastic Beanstalk environment** to host the vProfile application as part of the **refactoring (re-architecture) project**.

**AWS Elastic Beanstalk** abstracts infrastructure complexity and provides a **scalable, managed, and production-ready** deployment platform.

### ❓ Why Elastic Beanstalk?

In earlier approaches, deploying Tomcat on EC2 required manual work such as:

- Creating and managing security groups
- Managing key pairs
- Installing and configuring Tomcat
- Setting up load balancers
- Creating AMIs and launch templates
- Managing Auto Scaling Groups
- Uploading artifacts manually

With **Elastic Beanstalk**, AWS automatically manages:

- EC2 instances
- Application Load Balancer
- Auto Scaling Group
- S3 bucket for application versions
- CloudWatch logs and monitoring
- Rolling and zero-downtime deployments

> 💡 There is **no additional charge** for Elastic Beanstalk itself—you only pay for the underlying AWS resources.

### 1️⃣ Create the IAM Role for Elastic Beanstalk

Elastic Beanstalk requires an EC2 instance profile with predefined permissions.

#### Create IAM Role

1. Go to **IAM → Roles → Create role**
2. Select:

   - **Trusted entity**: AWS service
   - **Use case**: EC2

3. Attach the following policies:

   - `AWSElasticBeanstalkWebTier`
   - `AWSElasticBeanstalkWorkerTier`
   - `AWSElasticBeanstalkMulticontainerDocker`
   - `AWSElasticBeanstalkRole`
   - `AWSElasticBeanstalkCustomPlatformforEC2Role`
   - `AmazonSNSFullAccess`

4. Role name:

   ```text
   vprofile-beanstalk-role
   ```

5. Create the role and **note the name** (used during environment creation)

![iam-role](../resources/Images/iam-role.png)

### 2️⃣ Create the Elastic Beanstalk Application

1. Open **Elastic Beanstalk**
2. Click **Create application**
3. Select **Web server environment**

### Application Details

- **Application name**: `vprofile`
- **Environment name**: `vprofile-prod`
- **Domain name**:

  - Must be globally unique
  - Check availability before proceeding

### 3️⃣ Platform Configuration

- **Platform**: Tomcat
- **Platform branch**: Tomcat 10
- **Java runtime**: Corretto 21
- **Platform version**: Recommended
- **Application code**: Sample application (temporary)
- **Configuration preset**: Custom configuration

![ebs-environment-config](../resources/Images/ebs-environment-config.png)

### 4️⃣ Service Access Configuration

- **Service role**:

  - Use the existing Elastic Beanstalk service role
  - If not present, create it using the console prompt

- **EC2 instance profile**:

  - Select `vprofile-beanstalk-role`

- **Key pair**:

  - Select the previously created key pair (for troubleshooting access)

![ebs-service-access](../resources/Images/ebs-service-access.png)

### 5️⃣ Networking Configuration

- **VPC**: Default VPC
- **Public IP**: Enabled
- **Subnets**: Select all available subnets
- **Database**: Not configured here
  (RDS is already created and decoupled)

![ebs-traffic-scaling](../resources/Images/ebs-traffic-scaling.png)

### 7️⃣ Instance & Volume Settings

- **Root volume type**: **GP3**

  - Prevents the use of deprecated launch configurations

- **Monitoring interval**: 5 minutes

![ebs-traffic-scaling-2](../resources/Images/ebs-traffic-scaling-2.png)

### 8️⃣ Capacity & Auto Scaling

- **Environment type**: Load balanced
- **Minimum instances**: 2
- **Maximum instances**: 4
- **Instance type**: `t2.micro` or `t3.micro`

#### Scaling Triggers

- **CPU Utilization**
- **Network Out**

> Network Out is well-suited for web applications where traffic volume drives load.

### 9️⃣ Load Balancer Configuration

- **Visibility**: Public
- **Load balancer type**: Application Load Balancer
- **Listener port**: 80
- **Instance port**: 80

> ℹ️ In Elastic Beanstalk, Tomcat listens on **port 80** by default (not 8080).

### 🔁 10️⃣ Enable Session Stickiness

Required for vProfile authentication behavior.

1. Go to **Processes → Edit**
2. Enable **Session stickiness**
3. Save changes

This ensures users remain on the same instance after login.

### 11️⃣ Health Monitoring

- **Health reporting**: Enhanced

This enables safer deployments and detailed instance-level health checks.

### 🚦 12️⃣ Deployment Policy (Critical)

Select **Rolling deployment** with:

- **Batch size**: 50%

### 13️⃣ Environment Properties

- Not required for this project
- Can be used for:

  - Database variables
  - Feature flags
  - Runtime configuration

![ebs-monitoring](../resources/Images/ebs-monitoring.png)

### 14️⃣ Review and Create the Environment

Before clicking **Submit**, verify:

- Correct IAM role and instance profile
- Instance type is micro
- GP3 volume selected
- Session stickiness enabled
- Rolling deployment configured

Click **Submit** to create the environment.

![beanstalk-created](../resources/Images/beanstalk-created.png)
