# 🚀 Deploying the Application Artifact to Elastic Beanstalk

In this step, we **build the application artifact locally**, inject **backend service configuration**, deploy it to **AWS Elastic Beanstalk**, and enable **HTTPS** using **AWS Certificate Manager** with an optional custom domain.

### 📌 Prerequisites

Ensure the following are ready before deployment:

- Elastic Beanstalk environment is **Healthy**
- Backend services are running:

  - **Amazon RDS**
  - **Amazon MQ**
  - **Amazon ElastiCache**

- Local system has:

  - Java **17+**
  - Maven **3.9.x**
  - Git

### 1️⃣ Collect Backend Service Endpoints

Record the following details (store securely):

#### RDS (MySQL)

- Endpoint
- Port: `3306`
- Username
- Password

#### Amazon MQ (RabbitMQ)

- Endpoint (**without** `amqps://`)
- Port: `5671` (important)
- Username
- Password

> ⚠️ Default RabbitMQ port in many apps is `5672`.
> **Amazon MQ uses `5671`**, so this must be updated.

### ElastiCache (Memcached)

- Configuration endpoint
- Port: `11211`

### 3️⃣ Update `application.properties`

Edit:

```text
src/main/resources/application.properties
```

### Database Configuration

```properties
jdbc.url=jdbc:mysql://<RDS-ENDPOINT>:3306/accounts
jdbc.username=admin
jdbc.password=<RDS-PASSWORD>
```

### Memcached Configuration

```properties
memcached.active.host=<ELASTICACHE-ENDPOINT>
memcached.active.port=11211
```

### RabbitMQ Configuration

```properties
rabbitmq.address=<AMAZON-MQ-ENDPOINT>
rabbitmq.port=5671
rabbitmq.username=rabbit
rabbitmq.password=<RABBITMQ-PASSWORD>
```

> ⚠️ Ensure endpoints, ports, and credentials are correct.
> Any mismatch can cause application startup failures.

Save the file.

![configure-application-properties](../resources/Images/configure-application-properties.png)

### 4️⃣ Build the Artifact Locally

Verify tool versions:

```bash
mvn -version
```

Expected:

- Java: **17+**
- Maven: **3.9.x**

Build the artifact:

```bash
mvn install
```

On success, the WAR file is created at:

```text
target/vprofile-v2.war
```

![build-project](../resources/Images/build-project.png)

### 5️⃣ Deploy the Artifact to Elastic Beanstalk

1. Open **Elastic Beanstalk → Environment**
2. Click **Upload and Deploy**
3. Select:

   ```text
   target/vprofile-v2.war
   ```

4. Version label (example):

   ```text
   vprofile-rearch-app-v1.0
   ```

5. Deployment preference:

   - **Rolling**
   - **Batch size**: 50%

6. Click **Deploy**

![upload-to-beanstalk](../resources/Images/upload-to-beanstalk.png)

### 6️⃣ Monitor the Deployment

- Check the **Events** tab in Elastic Beanstalk
- With 2 instances and 50% rolling:

  - One instance updates at a time
  - Status flow:

    - Healthy → Draining → Updating → Healthy

- No downtime during deployment

Deployment completes when you see:

```text
Application update completed successfully
```

![deploy-completed](../resources/Images/deploy-completed.png)

### 7️⃣ Verify the Application (HTTP)

Open the environment URL:

```text
http://<beanstalk-endpoint>
```

You should see the **vProfile login page**.

![application-live](../resources/Images/application-live.png)

### 🔐 8️⃣ Enable HTTPS (SSL)

#### Add HTTPS Listener

1. Elastic Beanstalk → **Configuration**
2. Edit **Instance traffic and scaling**
3. Under **Load balancer listeners**, add:

   - **Protocol**: HTTPS
   - **Port**: 443
   - **SSL certificate**: Select ACM certificate

4. Save and **Apply changes**

![update-listner](../resources/Images/update-listner.png)

### 🌍 9️⃣ Configure a Custom Domain (Optional)

If you own a domain (e.g., via **GoDaddy**):

1. Open DNS management
2. Create a **CNAME** record:

   - **Name**: `vprofile`
   - **Value**: `<beanstalk-endpoint>`

3. Save and wait for DNS propagation

Access the application securely:

```text
https://vprofile.yourdomain.com
```

Verify:

- Browser shows a secure connection
- Valid SSL certificate from ACM

![bind to godaddy](<../resources/Images/bind to godaddy.png>)

![certificate](../resources/Images/certificate.png)
