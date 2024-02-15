# 🗄️ Initializing the RDS Database for vProfile

At this stage, the **Amazon RDS** instance is created and available, but it **does not yet contain the database schema** required by the vProfile application.

Because the RDS instance is deployed in a **private subnet**, it is **not accessible from the internet**.
To initialize the schema securely, we must connect to the database **from within the same VPC**.

### ❓ Why a Temporary EC2 Instance Is Required

- RDS provides **no SSH access**
- The database is private and isolated from public networks
- Schema initialization requires a MySQL client

To solve this securely, we:

1. Launch a **temporary EC2 instance** in the same VPC
2. Install MySQL client and Git
3. Connect to RDS and apply the schema
4. Terminate the EC2 instance after use

This is a **standard and recommended approach** in real-world AWS environments.

### 1️⃣ Verify RDS Status and Endpoint

1. Open **Amazon RDS**
2. Navigate to **DB instances**
3. Confirm the database status is **Available**
4. Note the following details:

   - **Endpoint**
   - **Port**: `3306`
   - **Database name**: `accounts`

The database is reachable **only from inside the VPC**.

### 2️⃣ Launch a Temporary EC2 Instance

1. Open **Amazon EC2**
2. Launch a new instance with:

   - **AMI**: Ubuntu Server 24.x
   - **Instance type**: `t2.micro`
   - **Key pair**: Use an existing key pair (or create one)

3. Create a new security group:

   - **Name**: `mysql-client-sg`
   - **Inbound rule**:

     - SSH (22) → **My IP**

This instance is used **only for database initialization**.

![mysql-client](../resources/Images/mysql-client.png)

### 3️⃣ Allow EC2 Access to RDS

By default, the EC2 instance cannot connect to RDS.

#### Update Backend Security Group

1. Copy the **security group ID** of the EC2 instance
2. Open the **backend security group** attached to RDS
3. Edit **Inbound rules**
4. Add the following rule:

   - **Type**: MySQL / Aurora
   - **Port**: `3306`
   - **Source**: EC2 client security group ID

This allows **secure, VPC-internal access** to the database.

![update-sg](../resources/Images/update-sg.png)

### 4️⃣ Connect to the EC2 Instance

From your local terminal:

```bash
ssh -i <key.pem> ubuntu@<EC2_PUBLIC_IP>
```

(Optional) Switch to root:

```bash
sudo -i
```

### 5️⃣ Install Required Tools

Update packages and install MySQL client and Git:

```bash
apt update && apt install mysql-client git -y
```

![install-dependencies](../resources/Images/install-dependencies.png)

### 6️⃣ Test RDS Connectivity

Connect to the database using saved credentials:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p accounts
```

> ⚠️ Do **not** pass passwords directly in commands.
> Always use `-p` and enter the password interactively.

If login succeeds, connectivity is confirmed.

Exit MySQL:

```sql
exit;
```

![db-connect](../resources/Images/db-connect.png)

### 7️⃣ Clone Source Code and Locate Schema

Clone the repository:

```bash
git clone https://github.com/coder/vprofile-project.git
cd vprofile-project
```

Switch to the refactoring branch:

```bash
git checkout aws-refactor
```

Schema file location:

```text
src/main/resources/db_backup.sql
```

![clone-repo](../resources/Images/clone-repo.png)

### 8️⃣ Initialize the Database Schema

Apply the schema to the `accounts` database:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p accounts < src/main/resources/db_backup.sql
```

![restore-db-backup](../resources/Images/restore-db-backup.png)

Verify schema creation:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p accounts
```

```sql
SHOW TABLES;
```

![db-successful](../resources/Images/db_successful.png)

All required tables should now be present.

### 9️⃣ Clean Up Temporary EC2 Instance

The EC2 instance is **no longer needed**.

1. Open **EC2 → Instances**
2. Select the instance
3. Click **Terminate**

This ensures the environment remains:

- Secure
- Cost-effective
- Clean and minimal

![terminate-instance](../resources/Images/terminate-instance.png)
