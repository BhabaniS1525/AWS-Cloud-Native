# Using AWS CloudFront (Content Delivery Network)

This section explains **what AWS CloudFront is**, **why it is needed**, and **how to configure it** in front of an existing **AWS Elastic Beanstalk** application to improve **global performance and latency**.

### What Problem Does CloudFront Solve?

Your application is currently hosted in **North Virginia (us-east-1)**.

This provides good performance for users in North America, but users in:

- Asia
- Europe
- Africa
- Australia

experience **higher latency**, because every request must travel long distances to reach the origin server.

Running application servers in every region would be:

- Expensive
- Operationally complex
- Difficult to manage

A **Content Delivery Network (CDN)** solves this problem efficiently.

### What Is a Content Delivery Network (CDN)?

A **CDN** caches application content at **edge locations** that are geographically close to users.

#### How a CDN Works

1. A user requests the application
2. The request is routed to the **nearest edge location**
3. Cached content is served locally
4. If content is not cached, the CDN fetches it from the **origin server**
5. The content is cached for subsequent requests

This dramatically reduces latency and improves user experience.

### AWS CloudFront Overview

**Amazon CloudFront** is AWS’s global CDN service.

Key characteristics:

- Operates globally
- Hundreds of edge locations worldwide
- Integrates natively with AWS services
- Supports HTTPS, custom domains, and WAF
- Requires no application code changes

CloudFront delivers:

- Low latency
- High transfer speeds
- Secure content delivery
- Automatic global scaling

### Architecture Change with CloudFront

#### Before CloudFront

```
User → DNS → Elastic Beanstalk Load Balancer
```

#### After CloudFront

```
User → DNS → CloudFront → Elastic Beanstalk Load Balancer
```

Your domain will **no longer point directly to Elastic Beanstalk**, but instead to **CloudFront**.

### Step 1: Prepare DNS (Domain Registrar)

If you previously created a DNS record pointing directly to Elastic Beanstalk:

- Remove that record from your domain registrar
  (for example, **GoDaddy**)

This avoids DNS conflicts once CloudFront is introduced.

### Step 2: Create a CloudFront Distribution

Navigate to:

```
AWS Console → CloudFront → Create Distribution
```

### Distribution Type

- **Web distribution**

This is used for websites and web applications.

![cloudfront-config](../resources/Images/cloudfront-config.png)

### Step 3: Configure the Origin

#### Origin Type

- **Elastic Load Balancer**

Select:

- The Application Load Balancer created by Elastic Beanstalk
- The correct AWS region

#### Origin Settings

- Origin path: _(leave empty)_
- Origin protocol policy: **Match Viewer**
- HTTP port: `80`
- HTTPS port: `443`

This ensures CloudFront forwards requests using the same protocol the user uses.

### Step 4: Cache and Viewer Settings

#### Allowed Protocols

- HTTP and HTTPS
  _(or HTTPS only if enforcing strict security)_

#### Allowed HTTP Methods

- GET
- HEAD
- OPTIONS
- PUT
- POST
- PATCH
- DELETE

This supports full application functionality, including logins and form submissions.

> Default cache behavior is sufficient for this project.

### Step 5: Web Application Firewall (Optional)

CloudFront integrates with **AWS WAF**.

WAF helps protect against:

- SQL injection
- Cross-site scripting (XSS)
- Common web exploits
- Malicious traffic patterns

⚠️ WAF is **not free**.
It is optional for this project but **recommended for production systems**.

### Step 6: Create the Distribution

Review the configuration and click **Create Distribution**.

Initial status:

```
Deploying
```

Deployment usually takes **5–10 minutes**.

![cloudfront-done](../resources/Images/cloudfront-done.png)

### Step 7: Add a Custom Domain (Alternate Domain Name)

After the distribution is created:

1. Open the CloudFront distribution
2. Go to **General → Alternate domain names**
3. Add:

```
your-subdomain.yourdomain.com
```

![domain added](<../resources/Images/domain added.png>)

### Step 8: Attach an SSL Certificate

CloudFront requires an SSL certificate from **AWS Certificate Manager**.

Requirements:

- Certificate must be in **us-east-1**
- Domain name must match exactly

Select the certificate and save.

## Step 9: Update DNS to Point to CloudFront

Copy the CloudFront distribution domain name, for example:

```
d123abcd.cloudfront.net
```

In your domain registrar (e.g., GoDaddy), create a **CNAME** record:

- **Name**: subdomain (same as alternate domain)
- **Value**: CloudFront distribution domain
- **TTL**: default

⚠️ Do **not** include `https://`.

### Step 10: Wait for Propagation

- CloudFront deployment: ~10 minutes
- DNS propagation: a few minutes to up to an hour

After propagation, access the application at:

```
https://your-subdomain.yourdomain.com
```

![alternate-domain](../resources/Images/alternate-domain.png)
