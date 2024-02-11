# 🗄️ Creating Amazon RDS Database for the Re-Architected Application

The **vProfile application** requires a relational database.
As part of this re-architecture project, we replace MySQL running on EC2 with **Amazon RDS**, a fully managed database service that significantly reduces operational overhead while improving reliability and security.

### ❓ Why Use Amazon RDS Instead of EC2-Based MySQL?

Running MySQL on EC2 requires teams to manage:

- OS patching and upgrades
- Manual backup strategies
- Replication and failover
- Database installation and tuning
- Monitoring and recovery

Amazon RDS offloads these responsibilities to AWS, allowing teams to focus on **application development rather than database administration**.

### 1️⃣ Create an RDS Parameter Group

#### Why a Parameter Group Is Required

RDS instances do **not allow SSH access**.
Any database-level configuration must be controlled using **parameter groups**.

A parameter group:

- Acts as a configuration template for the database engine
- Can be modified independently of the database instance
- Applies configuration changes without OS-level access

#### Parameter Group Creation

1. Open **RDS → Parameter groups**
2. Click **Create parameter group**
3. Configure:

   - **Name**: `vprofile-pg`
   - **Engine type**: MySQL Community
   - **Parameter group family**: MySQL 8.0
   - **Type**: DB parameter group

4. Create the parameter group

> ⚠️ No parameters are modified in this project.

> The group is created to reflect **real-world production standards**, where parameter groups are always explicitly defined.

![parameter-group](../resources/Images/parameter-group.png)

### 2️⃣ Create an RDS Subnet Group

#### Why a Subnet Group Is Needed

An RDS subnet group defines:

- Which subnets the database can be deployed into
- Network-level isolation for the database
- Future high-availability options across Availability Zones

#### Subnet Group Creation

1. Open **RDS → Subnet groups**
2. Click **Create DB subnet group**
3. Configure:

   - **Name**: `vprofile-sbng`
   - **VPC**: Default VPC
   - **Subnets**: Select all available subnets

4. Create the subnet group

> In production environments, databases are placed in **dedicated private subnets**.

> For this project, default subnets are sufficient to demonstrate the architecture.

![subnet-group](../resources/Images/subnet-group.png)

### 3️⃣ Create the RDS MySQL Instance

#### Basic Database Configuration

1. Open **RDS → Databases**
2. Click **Create database**
3. Select:

   - **Standard create**
   - **Engine**: MySQL
   - **Version**: Any MySQL **8.0.x**
   - **Template**: Free tier

![rds-engine-type](../resources/Images/rds-engine-type.png)

![rds-tire](../resources/Images/rds-tire.png)

#### Database Settings

- **DB instance identifier**: `vprofile-rds`
- **Master username**: `admin`
- **Password**: Auto-generate

> ⚠️ The generated password **must be saved immediately**.
> It cannot be retrieved later—only reset.

![rds-settings](../resources/Images/rds-settings.png)

#### Instance and Storage Configuration

- **Instance class**: `db.t3.micro` or `db.t4g.micro`
- **Allocated storage**: 20 GB
- **Storage type**: GP3
- **Storage auto-scaling**: Disabled

These selections balance **cost efficiency** and **functional requirements**.

![rds-instance-config](../resources/Images/rds-instance-config.png)

![rds-storage](../resources/Images/rds-storage.png)

#### Connectivity Settings

- **VPC**: Default
- **Subnet group**: `vprofile-sbgn`
- **Public access**: ❌ Disabled
- **Security group**: Backend security group created earlier
- **Availability zone**: No preference

This configuration ensures:

- The database is **not publicly accessible**
- Only backend and application services can connect

![rds-connectivity-1](../resources/Images/rds-connectivity-1.png)

![rds-connectivity-2](../resources/Images/rds-connectivity-2.png)

#### Additional Configuration

- **Database port**: `3306`
- **Authentication**: Password-based
- **Initial database name**:

  ```text
  accounts
  ```

  > Required by the vProfile application

- **Automated backups**: Enabled
- **Encryption**: Default
- **Log exports**: Disabled for this project

![rds-db-auth](../resources/Images/rds-db-auth.png)

![rds-monitoring](../resources/Images/rds-monitoring.png)

![rds-additional-cofig](../resources/Images/rds-additional-cofig.png)

### 4️⃣ Save Database Credentials

After clicking **Create database**:

1. Select **View credential details**
2. Save the following securely:

   - Database username
   - Database password

3. Once the database becomes available, copy the **RDS endpoint**

These values will later be **injected dynamically** into the application during the build and deployment process.

![connection-details](../resources/Images/rds-connection-details.png)
