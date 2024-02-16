# 📨 Creating Amazon MQ (RabbitMQ) for the Re-Architected Stack

The **vProfile application** uses **RabbitMQ** as a message broker for asynchronous communication.
As part of the re-architecture, RabbitMQ running on EC2 is replaced with **Amazon MQ**, which provides a **fully managed RabbitMQ service** within AWS.

This eliminates the need to:

- Install and configure RabbitMQ manually
- Manage OS-level patching and upgrades
- Handle broker restarts and failure recovery
- Monitor infrastructure-level health

### ❓ Why Amazon MQ?

Amazon MQ is a managed message broker service that supports:

- **RabbitMQ**
- Apache ActiveMQ

For this project:

- **RabbitMQ** is selected to match application design
- A **single-instance broker** is used (cost-effective and sufficient for learning)
- The broker is deployed with **private VPC access only**

### 1️⃣ Open the Amazon MQ Service

1. Open the AWS Management Console
2. Search for **Amazon MQ**
3. Open the service and click **Create broker**

Amazon MQ abstracts away infrastructure concerns:

- No EC2 provisioning
- No manual RabbitMQ installation
- Broker endpoints are created automatically

### 2️⃣ Choose the Broker Engine

- **Broker engine**: RabbitMQ
- Click **Next**

![mq-broker-engine](../resources/Images/mq-broker-engine.png)

### 3️⃣ Select Deployment Mode

- **Deployment mode**: Single-instance broker

> ⚠️ In production, clustered brokers are recommended for high availability.
> For this project, a single-instance broker keeps the setup simple and cost-efficient.

![mq-deployment-mode](../resources/Images/mq-deployment-mode.png)

### 4️⃣ Configure the Broker

#### Basic Settings

- **Broker name**: `vprofile-rmq`
- **Instance type**: `mq.t3.micro`

  - Always select the **smallest instance** for lab projects

- **Username**:
- **Password**:

  - Use a strong password
  - **Save it securely**

> ⚠️ The password cannot be retrieved later—only reset.

These credentials will be referenced later in `application.properties`.

![mq-access](../resources/Images/mq-access.png)

### 5️⃣ Network and Security Configuration

#### Engine Configuration

- **RabbitMQ version**: Default (3.13.x is acceptable)
- **Broker configuration**: Default

#### Access Type

- **Access type**: Private

This ensures:

- The broker is accessible **only inside the VPC**
- No public internet exposure

#### Networking

- **VPC**: Default VPC
- **Subnets**: Default
- **Security group**:

  - Select the **backend security group** created earlier
  - Same group used by:

    - Amazon RDS
    - Amazon ElastiCache

This design enables secure internal communication between backend services and controlled access from the application layer (Elastic Beanstalk).

### 6️⃣ Encryption, Logging, and Maintenance

- **Encryption**: Default
- **CloudWatch logs**: Disabled (for this project)
- **Maintenance window**: Default

![mq-additional-settings](../resources/Images/mq-additional-settings.png)

### 7️⃣ Review and Create the Broker

Before clicking **Create broker**, verify:

- Broker engine is **RabbitMQ**
- Instance type is **mq.t3.micro**
- Access type is **Private**
- Correct **backend security group** is selected
- Username and password are saved securely

Click **Create broker**.

> Broker creation typically takes several minutes.

![mq-done](../resources/Images/mq-done.png)
