# ⚡ Creating Amazon ElastiCache (Memcached) for the Re-Architected Stack

The **vProfile application** uses **Memcached** to cache frequently accessed data and reduce database load.
As part of the re-architecture, we replace Memcached running on EC2 with **Amazon ElastiCache**, a fully managed, in-memory caching service.

This eliminates the need to:

- Install and manage Memcached manually
- Patch operating systems
- Handle scaling or node failures
- Monitor cache infrastructure manually

### ❓ Why ElastiCache (Memcached)?

Amazon ElastiCache provides:

- Low-latency, in-memory data access
- Fully managed cache nodes
- Native VPC and security group integration
- Simplified operations compared to EC2-based caching

For this project:

- **Memcached** is selected (to match application design)
- A **single-node cluster** is used (cost-effective and sufficient for learning)

### 1️⃣ Create a Memcached Parameter Group

A parameter group:

- Acts as a configuration template for Memcached
- Can be reused across cache clusters
- Reflects real-world production practices

### Parameter Group Creation

1. Open **ElastiCache → Parameter groups**
2. Click **Create parameter group**
3. Configure:

   - **Name**: `vprofile-cache-pg`
   - **Engine**: Memcached
   - **Engine version**: 1.6
   - **Description**: vProfile cache parameter group

4. Click **Create**

> ⚠️ Parameter tuning is intentionally **out of scope** for this project.
> The group is created to align with standard enterprise design patterns.

![cache-pg](../resources/Images/cache-pg.png)

### 2️⃣ Create an ElastiCache Subnet Group

A subnet group defines:

- Which subnets cache nodes can run in
- Network isolation and placement within the VPC

#### Subnet Group Creation

1. Open **ElastiCache → Subnet groups**
2. Click **Create subnet group**
3. Configure:

   - **Name**: `vprofile-cache-sbgn`
   - **VPC**: Default VPC
   - **Subnets**: Select all available subnets

4. Create the subnet group

> In production architectures, cache clusters typically reside in **private subnets**.

![cache-sbgn](../resources/Images/cache-sbgn.png)

### 3️⃣ Create the ElastiCache Memcached Cluster

#### Launching the Cache Cluster

1. Open the **ElastiCache Dashboard**
2. Click **Create cache**
3. Select **Memcached**
4. Choose **Design your own cache**
5. Select **Standard create**

#### Cache Configuration

- **Cluster name**: `vprofile-ec`
- **Engine**: Memcached
- **Version**: 1.6.x
  (Any 1.6 minor version is acceptable)

![cache-configuration](../resources/Images/cache-configuration.png)

#### Node Configuration (Critical)

- **Node type**: `cache.t2.micro` or `cache.t3.micro`
- **Memory**: ~0.5 GB
- **Number of nodes**: 1

> ⚠️ Larger node types incur additional cost.
> Always double-check node size when working on lab or learning projects.

![cache-settings](../resources/Images/cache-settings.png)

#### Networking and Security

- **Subnet group**: `vprofile-rearch-cache-subnet-group`
- **Availability zone**: No preference
- **Security group**: Backend security group

Using the same backend security group ensures:

- Controlled access from application services
- No public exposure of the cache layer
- Consistent backend security boundaries

![cache-connectivity](../resources/Images/cache-connectivity.png)

![cache-sg](../resources/Images/cache-sg.png)

#### Port Configuration

- **Port**:

  ```text
  11211
  ```

> ⚠️ This port **must match** the value configured in `application.properties`.
