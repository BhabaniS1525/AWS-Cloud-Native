# VProfile Application (Cloud Native Deployment)

### 📋 Project Overview

The **VProfile** project is a modern Java web application that demonstrates **cloud-native architecture** (re-architect) pattern for AWS deployment. This application is built with the latest Java 17 runtime, Spring Framework 6, and integrates with cloud-managed services (RDS, ElastiCache, Amazon MQ) for scalability, resilience, and performance at cloud scale.

## 🏗️ Architecture

![diagram](deployment/resources/Images/AWS_cloud_native.png)

### Components

The application consists of four main tiers:

1. **Web Tier (Load Balancer)**

   - AWS Application Load Balancer (ALB)
   - Handles HTTPS traffic with AWS Certificate Manager (ACM) certificates
   - Distributes requests across application instances
   - Route53 DNS for domain management

2. **Application Tier**

   - Java 17 runtime with Spring Framework 6 & Spring Security 6
   - Deployed on containerized environments (ECS, App Service) or EC2 with Tomcat/Jetty
   - Auto-scales based on demand and CPU metrics
   - Stateless design for horizontal scalability
   - Communicates with backend services via Route53 private DNS

3. **Backend Services Tier**

   - **Amazon RDS MySQL** (`accounts` database)
   - **AWS ElastiCache** for Memcached (distributed caching)
   - **AWS MQ for RabbitMQ** (asynchronous messaging)
   - Optional: **Amazon OpenSearch/Elasticsearch** for search capabilities

4. **DNS & Service Discovery**
   - Route53 Private Hosted Zone (`vprofile.in` or custom domain)
   - Internal DNS resolution for backend service discovery
   - Enables service-to-service communication without hardcoded IPs

## 📁 Project Structure

```
vprofile_app/
├── pom.xml                              # Maven build configuration (Java 17, WAR)
├── src/
│   ├── main/
│   │   ├── java/com/visualpathit/account/
│   │   │   ├── controller/              # Spring MVC REST/HTTP controllers
│   │   │   ├── service/                 # Business logic layer
│   │   │   ├── repository/              # Spring Data JPA repositories
│   │   │   ├── model/                   # JPA entity classes
│   │   │   ├── beans/                   # Spring bean configurations
│   │   │   ├── validator/               # Custom input validators
│   │   │   ├── utils/                   # Utility classes
│   │   │   ├── AuthenticationFailureHandler.java    # Security handler
│   │   │   ├── GlobalExceptionHandler.java          # Exception handling
│   │   │   └── UserNotFoundException.java
│   │   ├── resources/
│   │   │   ├── application.properties               # Spring/app configuration
│   │   │   ├── accountsdb.sql                       # Database schema & seed
│   │   │   ├── db_backup.sql                        # Database backup
│   │   │   ├── logback.xml                          # Logging configuration
│   │   │   └── validation.properties                # Validation messages
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       │   ├── appconfig-root.xml               # Root Spring context
│   │       │   ├── appconfig-mvc.xml                # Spring MVC config
│   │       │   ├── appconfig-data.xml               # Data source & JPA
│   │       │   ├── appconfig-security.xml           # Spring Security config
│   │       │   ├── appconfig-rabbitmq.xml           # RabbitMQ listeners
│   │       │   ├── web.xml                          # Servlet configuration
│   │       │   └── views/                           # JSP templates
│   │       └── resources/
│   │           ├── css/                             # Bootstrap & custom styles
│   │           ├── js/                              # jQuery & app scripts
│   │           ├── fonts/                           # Font assets
│   │           ├── Images/                          # UI images & icons
│   │           └── vendor/                          # Third-party libraries
│   └── test/
│       └── java/com/visualpathit/account/          # Unit & integration tests
├── target/                              # Build output (vprofile-v2.war)
└── userdata/                            # Optional EC2 user data scripts
    ├── mysql.sh                         # Database initialization
    ├── memcache.sh                      # Memcached setup
    ├── rabbitmq.sh                      # RabbitMQ setup
    └── tomcat_ubuntu.sh                 # Tomcat app server setup

deployment/
├── cloud/                               # Cloud deployment guides
│   ├── 00_introduction.md
│   ├── 01_sg_and_kp.md                 # Security & networking setup
│   ├── 02_rds_setup.md                 # Database configuration
│   ├── 03_elastic_cache_setup.md       # Caching layer setup
│   ├── 04_amazon_mq_setup.md           # Message queue setup
│   ├── 05_db_initialization.md         # Schema initialization
│   ├── 06_ebs_setup.md                 # (Optional) EBS storage
│   ├── 07_buid_and_deploy.md           # Build & deployment
│   └── 08_cdn_setup.md                 # CDN/CloudFront setup
└── resources/
    ├── credentials/                     # AWS credentials (SECURE - do not commit)
    └── Images/                          # Architecture diagrams

```

## 🎯 Benefits of Cloud-Native Approach

✅ **Automatic Scaling** — Handle traffic spikes without manual intervention  
✅ **High Availability** — Multi-AZ deployment across AWS regions  
✅ **Managed Services** — AWS RDS, ElastiCache, MQ reduce operational overhead  
✅ **Modern Stack** — Java 17 + Spring 6 with latest security patches  
✅ **Zero-Downtime Deployment** — Blue-green or rolling updates via ALB  
✅ **Security** — AWS managed services, encryption, IAM, security groups  
✅ **Monitoring & Logging** — CloudWatch, X-Ray, Application Insights  
✅ **Cost Efficiency** — Pay-as-you-go, auto-scaling, spot instances (optional)

## 📖 Documentation

Comprehensive deployment guides are available in [`deployment/cloud`](deployment/cloud):

- Architecture overview: `00_introduction.md`
- Security & networking: `01_sg_and_kp.md`
- Database setup: `02_rds_setup.md`
- Caching layer: `03_elastic_cache_setup.md`
- Message queue: `04_amazon_mq_setup.md`
- DB initialization: `05_db_initialization.md`
- Build & deploy: `07_buid_and_deploy.md`
- CDN setup: `08_cdn_setup.md`
