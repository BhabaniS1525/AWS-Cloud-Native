# 🔐 Backend Security Design for Re-Architected AWS Stack

In the re-architected AWS stack, **frontend and backend responsibilities are strictly separated** using **security groups**.
This approach enforces **least-privilege access**, **clear trust boundaries**, and **secure service-to-service communication**, which is critical for scalable and production-grade architectures.

### 🧩 Backend Services in the Architecture

The backend layer consists entirely of **AWS-managed services**:

- **Amazon RDS**
- **Amazon MQ**
- **Amazon ElastiCache**

All backend services:

- Run inside **private subnets**
- Are **not exposed to the internet**
- Share a **single backend security group**

#### Backend Security Group Rules

##### 1️⃣ Internal Communication Rule (Self-Referencing)

A **self-referencing inbound rule** is added to allow:

- **All traffic within the same security group**

This enables internal backend communication such as:

- RDS ↔ Amazon MQ
- Application ↔ ElastiCache
- Inter-service dependencies within the backend tier

This rule must exist **before backend services are provisioned**.

### 🧱 Creating the Backend Security Group

#### Steps Performed

1. Navigate to **EC2 → Security Groups**
2. Create a new security group:

   - **Name**: `vprofile-rearch-backend-sg`
   - **Description**: Backend services for re-architecture project

3. Leave inbound rules empty during creation
4. After creation:

   - Edit inbound rules
   - Add:

     - **Type**: All traffic
     - **Source**: This security group itself (self-reference)

This completes backend isolation while allowing internal communication.

![backend-sg](../resources/Images/backend-sg.png)

### 🔑 Key Pair Creation for Beanstalk Instances

Although **Elastic Beanstalk manages EC2 instances automatically**, creating a key pair is useful for:

- Debugging
- Log inspection
- Emergency troubleshooting

#### Steps Performed

1. Navigate to **EC2 → Key Pairs**
2. Create a key pair:

   - **Name**: `vprofile-rearch-key`

3. Download and store the key securely

![keypair](../resources/Images/keypair.png)
