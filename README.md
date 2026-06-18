## **Project 2: Highly Available Web Application with Auto Scaling and Load Balancer**

## Project Title

**Design and Implement a Highly Available Web Application using Auto Scaling and Application Load Balancer**

---

## Project Overview

This project demonstrates how to design and deploy a highly available and scalable web application architecture on AWS.

In a real-world e-commerce platform, applications often face traffic spikes during sales or promotional events. Without proper scaling mechanisms, servers may become overloaded and cause application downtime.

To solve this problem, this project implements an Auto Scaling architecture that automatically adjusts compute capacity based on demand while maintaining high availability and fault tolerance.

The architecture ensures:

- No single point of failure
- Automatic scaling during high traffic
- High availability across multiple Availability Zones
- Load balancing across EC2 instances

---

## Project Objective

The objective of this project is to build a fault-tolerant and scalable architecture using AWS services such as:

- EC2
- Auto Scaling Group
- Application Load Balancer
- CloudWatch
- VPC Networking

This architecture automatically adds or removes EC2 instances based on CPU utilization, ensuring optimal performance and cost efficiency.

---

## Architecture Diagram

Below is the architecture used in this project.
![jenkins](pro2/pro2.png)

*(Replace with your architecture image)*

---

## Technologies and Services Used

| Service                    | Purpose                                |
| -------------------------- | -------------------------------------- |
| Amazon VPC                 | Custom network setup                   |
| EC2                        | Compute instances running the web app  |
| Launch Template            | Instance configuration                 |
| Auto Scaling Group         | Automatic scaling of EC2 instances     |
| Application Load Balancer  | Distributes incoming traffic           |
| CloudWatch                 | Monitoring and scaling triggers        |

---

## Networking Setup

A custom VPC was created to isolate and control network resources.

### VPC Configuration

**CIDR Block**

```
10.0.0.0/16
```

**Subnets**

| Subnet          | Availability Zone | CIDR Block   |
| --------------- | ----------------- | ------------ |
| Public Subnet 1 | AZ-A              | 10.0.1.0/24  |
| Public Subnet 2 | AZ-B              | 10.0.2.0/24  |

### Components Created

- Internet Gateway
- Route Tables
- Public Subnets across two Availability Zones

Deploying across two Availability Zones ensures high availability in case one zone becomes unavailable.

---

## Step-by-Step Implementation Guide

### Step 1: Create the VPC

1. Navigate to the AWS Console and open the **VPC** service.
2. Click **Create VPC** and select **VPC only**.
3. Enter the following details:
   - Name: `project-vpc`
   - IPv4 CIDR Block: `10.0.0.0/16`
4. Click **Create VPC**.

---

### Step 2: Create Public Subnets

**Subnet 1 (AZ-A)**

1. In the VPC Dashboard, navigate to **Subnets** and click **Create Subnet**.
2. Select the VPC created in Step 1.
3. Enter the following details:
   - Subnet Name: `Public-Subnet-1`
   - Availability Zone: Select AZ-A (e.g., `us-east-1a`)
   - IPv4 CIDR Block: `10.0.1.0/24`
4. Click **Create Subnet**.
![jenkins](pro2/subnet2.png)
![jenkins](pro2/subnet3.png)
![jenkins](pro2/sub4.png)
**Subnet 2 (AZ-B)**

1. Repeat the above process with the following details:
   - Subnet Name: `Public-Subnet-2`
   - Availability Zone: Select AZ-B (e.g., `us-east-1b`)
   - IPv4 CIDR Block: `10.0.2.0/24`
2. Click **Create Subnet**.

For both subnets, enable **Auto-assign Public IPv4 Address**:

1. Select the subnet, click **Actions**, then **Edit Subnet Settings**.
2. Check **Enable auto-assign public IPv4 address** and save.

---

### Step 3: Create and Attach Internet Gateway

An Internet Gateway allows resources inside the VPC to communicate with the public internet.

**Create the Internet Gateway**

1. In the VPC Dashboard, navigate to **Internet Gateways**.
2. Click **Create Internet Gateway**.
![jenkins](pro2/ig.png)
3. Enter a name: `project-igw`
4. Click **Create Internet Gateway**.
![jenkins](pro2/igw2.png)
![jenkins](pro2/igw3.png)
![jenkins](pro2/igw4.png)
**Attach to VPC**

1. Select the newly created Internet Gateway.
2. Click **Actions** and then **Attach to VPC**.
3. Select `project-vpc` from the dropdown.
4. Click **Attach Internet Gateway**.

The Internet Gateway is now attached and ready to route traffic between the VPC and the internet.

---

### Step 4: Create and Configure Route Table

A Route Table defines how traffic is directed within the VPC. A public route table must include a route to the Internet Gateway.

**Create the Route Table**

1. In the VPC Dashboard, navigate to **Route Tables**.
2. Click **Create Route Table**.
3. Enter the following details:
   - Name: `public-route-table`
   - VPC: Select `project-vpc`
4. Click **Create Route Table**.
![jenkins](pro2/rt.png)
![jenkins](pro2/rt2.png)
**Add a Route to the Internet Gateway**

1. Select `public-route-table` and click the **Routes** tab.
2. Click **Edit Routes**, then **Add Route**.
3. Enter the following:
   - Destination: `0.0.0.0/0`
   - Target: Select **Internet Gateway**, then select `project-igw`
4. Click **Save Changes**.
![jenkins](pro2/igw4.png)
**Associate Subnets with the Route Table**

1. Click the **Subnet Associations** tab.
2. Click **Edit Subnet Associations**.
3. Select both `Public-Subnet-1` and `Public-Subnet-2`.
4. Click **Save Associations**.

Both public subnets are now associated with the route table and can route internet traffic through the Internet Gateway.

---

### Step 5: Create Security Group

1. Navigate to **EC2 > Security Groups** and click **Create Security Group**.
2. Enter the following details:
   - Name: `web-sg`
   - Description: Allow HTTP and SSH access
   - VPC: Select `project-vpc`
3. Under **Inbound Rules**, add:

| Type  | Protocol | Port | Source    |
| ----- | -------- | ---- | --------- |
| HTTP  | TCP      | 80   | 0.0.0.0/0 |
| SSH   | TCP      | 22   | 0.0.0.0/0 |

4. Click **Create Security Group**.
![jenkins](pro2/sub4.png)
---

### Step 6: Create Launch Template

The Launch Template defines the configuration that the Auto Scaling Group uses when launching new EC2 instances.

1. Navigate to **EC2 > Launch Templates** and click **Create Launch Template**.
2. Enter the following details:
   - Launch Template Name: `web-app-launch-template`
   - Description: `Template for web application instances`
3. Under **Application and OS Images**, select **Amazon Linux 2 AMI (HVM)**.
4. Under **Instance Type**, select `t2.micro`.
5. Under **Network Settings**, select the security group `web-sg`.
6. Expand **Advanced Details** and paste the following in the **User Data** field:

```bash
#!/bin/bash
yum update -y
yum install httpd -y
systemctl start httpd
systemctl enable httpd

echo "<h1>Welcome to Highly Available Web App - Version 1</h1>" > /var/www/html/index.html
```

7. Click **Create Launch Template**.

Each instance launched by the Auto Scaling Group will automatically execute this script and serve the web application on port 80.

---
![jenkins](pro2/lt.png)
![jenkins](pro2/lt2.png)
### Step 7: Create Target Group

A Target Group defines the set of instances that the Load Balancer routes traffic to. Health checks are configured at this level.

1. Navigate to **EC2 > Target Groups** and click **Create Target Group**.
2. Select **Instances** as the target type.
3. Enter the following details:
   - Target Group Name: `web-app-tg`
   - Protocol: `HTTP`
   - Port: `80`
   - VPC: Select `project-vpc`
4. Under **Health Check Settings**, configure the following:

| Parameter          | Value      |
| ------------------ | ---------- |
| Protocol           | HTTP       |
| Path               | /          |
| Interval           | 30 seconds |
| Healthy Threshold  | 5          |
| Unhealthy Threshold| 2          |
![jenkins](pro2/tg.png)
5. Click **Next**, then click **Create Target Group** (do not manually register targets; the Auto Scaling Group will handle this automatically).

---

### Step 8: Create Application Load Balancer

1. Navigate to **EC2 > Load Balancers** and click **Create Load Balancer**.
2. Select **Application Load Balancer**.
   ![jenkins](pro2/auto.png)
4. Enter the following details:
   - Name: `web-app-alb`
   - Scheme: `Internet-facing`
   - IP Address Type: `IPv4`
5. Under **Network Mapping**, select `project-vpc` and check both `Public-Subnet-1` and `Public-Subnet-2`.
![jenkins](pro2/auto2.png)
   
7. Under **Security Groups**, select `web-sg`.
![jenkins](pro2/auto3.png)
9. Under **Listeners and Routing**:
   - Protocol: `HTTP`
   - Port: `80`
   - Default Action: Forward to `web-app-tg`
10. Click **Create Load Balancer**.
![jenkins](pro2/auto5.png)
![jenkins](pro2/auto6.png)
Once created, copy the **DNS Name** of the ALB. This will be used to access the application from a browser.

---

### Step 9: Create Auto Scaling Group

The Auto Scaling Group uses the Launch Template to provision instances and automatically registers them with the Target Group.

1. Navigate to **EC2 > Auto Scaling Groups** and click **Create Auto Scaling Group**.
2. Enter the following details:
   - Name: `web-app-asg`
   - Launch Template: Select `web-app-launch-template`
3. Click **Next**.
4. Under **Network**, select `project-vpc` and choose both `Public-Subnet-1` and `Public-Subnet-2`.
5. Click **Next**.
6. Under **Load Balancing**, select **Attach to an existing Load Balancer**.
7. Choose **web-app-tg** as the target group.
8. Enable **ELB Health Checks** and click **Next**.
9. Under **Group Size**, enter the following:

| Setting            | Value |
| ------------------ | ----- |
| Minimum Instances  | 2     |
| Desired Capacity   | 2     |
| Maximum Instances  | 5     |

10. Under **Scaling Policies**, select **Target Tracking Scaling Policy** and configure:
    - Metric: Average CPU Utilization
    - Target Value: `70`
11. Click **Next** through the remaining steps and click **Create Auto Scaling Group**.

The Auto Scaling Group will immediately begin launching the desired number of instances and registering them with the Target Group.

---
![jenkins](pro2/sns.png)
![jenkins](pro2/sns3.png)
![jenkins](pro2/sns6.png)
![jenkins](pro2/sns7.png)
### Step 10: Verify the Deployment

1. Navigate to **EC2 > Target Groups** and select `web-app-tg`.
2. Click the **Targets** tab and confirm that instances show a **Healthy** status.
3. Navigate to **EC2 > Load Balancers** and copy the DNS name of `web-app-alb`.
4. Open a browser and paste the DNS name in the address bar.
5. Confirm the web application loads successfully with the message:

```
Welcome to Highly Available Web App - Version 1
```

---

## Launch Template Configuration

A Launch Template was created to define how EC2 instances should be launched.

### Instance Details

| Parameter      | Value          |
| -------------- | -------------- |
| AMI            | Amazon Linux   |
| Instance Type  | t2.micro       |
| Security Group | HTTP (80), SSH (22) |

### User Data Script

The following script installs and starts a simple web server on each instance at launch:

```bash
#!/bin/bash
yum update -y
yum install httpd -y
systemctl start httpd
systemctl enable httpd

echo "<h1>Welcome to Highly Available Web App - Version 1</h1>" > /var/www/html/index.html
```

Each instance launched by the Auto Scaling Group will automatically execute this script during initialization.

---
![jenkins](pro2/auto9.png)
## Auto Scaling Group Configuration

An Auto Scaling Group (ASG) ensures that the application automatically scales based on real-time demand.

### Capacity Settings

| Setting            | Value |
| ------------------ | ----- |
| Minimum Instances  | 2     |
| Desired Capacity   | 2     |
| Maximum Instances  | 5     |

### Scaling Policy

Scaling is triggered based on CPU utilization.

**Scale Out (Add Instances)**

```
If CPU Utilization > 70%
Then launch an additional EC2 instance
```

**Scale In (Remove Instances)**

```
If CPU Utilization < 30%
Then terminate extra instances
```

This approach ensures both cost optimization and performance stability under varying load conditions.

---

## Application Load Balancer Setup

An Application Load Balancer (ALB) was configured to distribute incoming traffic evenly across all healthy instances.

### ALB Configuration

| Setting   | Value                      |
| --------- | -------------------------- |
| Type      | Application Load Balancer  |
| Scheme    | Internet Facing            |
| Listener  | HTTP (Port 80)             |

### Target Group

The Auto Scaling Group instances were registered with the ALB Target Group. The Load Balancer automatically routes traffic to healthy instances.

### Health Check Configuration

| Parameter          | Value      |
| ------------------ | ---------- |
| Path               | /          |
| Protocol           | HTTP       |
| Interval           | 30 seconds |
| Healthy Threshold  | 5          |

If an instance fails health checks, the Load Balancer automatically stops routing traffic to it until it recovers or is replaced.

---

## Failover Testing

To verify high availability, the following failover test was conducted:

1. Manually terminate one EC2 instance
2. Observe Auto Scaling automatically launching a replacement instance
3. Confirm the Load Balancer continues routing traffic to remaining healthy instances

**Results:**

- No application downtime was observed
- Application remained fully accessible throughout the failover event
- Replacement instance was provisioned and healthy within expected time

---

## Scaling Validation

To simulate high traffic and trigger the scaling policy, load was generated on the application using the following methods:

- Browser refresh testing
- Stress testing tools
- Concurrent request generation

### Results

| Condition              | Observed Behavior                           |
| ---------------------- | ------------------------------------------- |
| High CPU Utilization   | Auto Scaling launched additional instances  |
| Low CPU Utilization    | Extra instances were terminated             |

The Auto Scaling Group responded correctly under both scale-out and scale-in conditions.
![jenkins](pro2/test.png)

---
![jenkins](pro2/auto9.png)
## CloudWatch Monitoring

CloudWatch was configured to monitor the following metrics:

- CPU Utilization
- Instance Count
- Scaling activity events

### Example Scaling Event Log

```
Scaling Activity:
Launching new EC2 instance due to high CPU utilization
```

CloudWatch alarms were linked directly to the Auto Scaling policies to enable automated, threshold-based scaling actions.

---


## High Availability Strategy

This architecture ensures high availability using multiple complementary techniques.

### Multi-AZ Deployment

Instances are distributed across two Availability Zones, ensuring the application remains available even if one zone experiences an outage.

### Load Balancing

The Application Load Balancer continuously distributes incoming requests across all healthy instances, preventing any single instance from becoming a bottleneck.

### Auto Scaling

The Auto Scaling Group automatically increases or decreases server capacity in response to real-time demand, ensuring performance is maintained without over-provisioning resources.

### Health Checks

The Load Balancer performs continuous health checks. Unhealthy instances are automatically removed from the target group and replaced by the Auto Scaling Group.

---

## Final Result

The deployed architecture successfully delivers:

- High availability with no single point of failure
- Automatic scaling based on demand
- Fault tolerance across multiple Availability Zones
- Improved application performance during traffic spikes
- Cost efficiency through dynamic resource management

---

---
👩‍🏫 **Guided and Supported by [Trupti Mane Ma’am](https://github.com/iamtruptimane)**  
---

👨‍💻 **Developed By:**  
**Krinjal Matekar**  
🧠 *DevOps & Cloud Engineer*  
💼 *DevOps Engineer | CI/CD | Docker | Kubernetes | Terraform | Ansible | AWS | Linux | Cloud Automation | Infrastructure as Code!*  
🌐 [GitHub Profile](https://github.com/iamkrinjal)
🌐 [linkedin](https://www.linkedin.com/in/krinjal-matekar-1bb9b4320/)

