# Project 1: Scalable Web Application with ALB and Auto Scaling  

## 📌 Project Overview  
This project demonstrates how to deploy a **scalable, secure, and highly available web application** on AWS using **EC2 instances, Application Load Balancer (ALB), and Auto Scaling Group (ASG)**.  

By implementing this architecture, you ensure that the application automatically scales based on demand, remains resilient to failures, and follows AWS best practices for performance, monitoring, and cost optimization.  

---

## 🏗️ Solution Architecture  
![Architecture Diagram](Architecture.png)  

### Architecture Workflow:  
1. **Users** access the application via the internet.  
2. Requests enter the **AWS Cloud** through an **Internet Gateway**.  
3. The **Application Load Balancer (ALB)** distributes traffic across multiple EC2 instances hosted in **private subnets** within different Availability Zones (AZ-A and AZ-B).  
4. **Auto Scaling Group (ASG)** ensures EC2 instances scale in or out depending on demand.  
5. **Amazon CloudWatch** monitors metrics like CPU usage, memory, and traffic.  
6. **Amazon SNS** sends alerts to administrators when thresholds are crossed.  
7. Optionally, an **Amazon RDS database** can be added for persistent storage.  

---

## ⚙️ AWS Services Used  

- **Amazon EC2** → Compute instances to host the web app.  
- **Application Load Balancer (ALB)** → Distributes traffic across healthy EC2s.  
- **Auto Scaling Group (ASG)** → Adjusts the number of EC2s based on demand.  
- **Amazon VPC** → Provides secure and isolated networking.  
- **Subnets** → Private subnets host application servers.  
- **Internet Gateway** → Enables internet traffic to reach the ALB.  
- **CloudWatch** → Collects and monitors metrics.  
- **SNS** → Sends notifications and alerts.  
- **IAM** → Provides role-based security to services.  
- **Amazon RDS (Optional)** → Backend database for dynamic applications.  

---

## 🚀 Deployment Guide  

Follow these steps to build the infrastructure:  

### Step 1: Create a VPC  
1. Navigate to **VPC** in AWS console.  
2. Create a **VPC with CIDR block** `10.0.0.0/16`.  
3. Create **two private subnets** (one in **AZ-A**, one in **AZ-B**).  
   - Example:  
     - Private Subnet 1 → `10.0.1.0/24` (AZ-A)  
     - Private Subnet 2 → `10.0.2.0/24` (AZ-B)  
4. Attach an **Internet Gateway (IGW)** to the VPC.  
5. Create a **Route Table** for public access and associate it with the ALB subnet(s).  

---

### Step 2: Launch EC2 Instances  
1. Create a **Launch Template** (Amazon Linux 2 or Ubuntu).  
2. Configure **User Data script** to install and run a web server:  

\`\`\`bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "Hello from $(hostname)" > /var/www/html/index.html
\`\`\`

3. Ensure EC2 security group allows **HTTP (80)** and **SSH (22)** (restricted to admin IP).  
4. Instances should be placed inside **private subnets**.  

---

### Step 3: Configure Application Load Balancer (ALB)  
1. Navigate to **EC2 → Load Balancers → Create Load Balancer → Application Load Balancer**.  
2. Choose **internet-facing** ALB.  
3. Select **public subnets** to host the ALB.  
4. Create a **Target Group** (HTTP, port 80) and register your EC2 instances.  
5. Update ALB **Listener Rules** to forward traffic to the Target Group.  

---

### Step 4: Configure Auto Scaling Group (ASG)  
1. Navigate to **EC2 → Auto Scaling Groups → Create ASG**.  
2. Attach the **Launch Template** created earlier.  
3. Select the **private subnets** across multiple AZs.  
4. Attach the ASG to the **ALB Target Group**.  
5. Configure **Scaling Policies**:  
   - Scale Out: Add 1 instance when **CPU > 70% for 5 minutes**.  
   - Scale In: Remove 1 instance when **CPU < 30% for 5 minutes**.  
6. Define **min = 2, max = 5 instances** for high availability.  

---

### Step 5: Enable Monitoring and Alerts  
1. Go to **CloudWatch** and set up alarms:  
   - CPU Utilization > 70% → Trigger alarm.  
   - CPU Utilization < 30% → Trigger alarm.  
2. Connect alarms to **Amazon SNS Topic**.  
3. Subscribe your email/SMS to the SNS Topic for notifications.  

---

### Step 6: (Optional) Add Amazon RDS Database  
1. Go to **RDS → Create Database** (MySQL/PostgreSQL).  
2. Choose **Multi-AZ Deployment** for high availability.  
3. Place RDS in **private subnets**.  
4. Ensure security group allows access only from EC2 instances.  

---

## 🔒 Security Best Practices  
- Place EC2 and RDS in **private subnets**.  
- Restrict **SSH access** to specific IPs only.  
- Use **IAM Roles** for EC2 to securely access AWS services (instead of hardcoding credentials).  
- Enable **CloudWatch Logs** for troubleshooting.  
- Enable **Data encryption at rest** (EBS, RDS) and in transit (HTTPS).  

---

## 🎯 Learning Outcomes  
By completing this project, you will learn how to:  

- Build a **scalable, fault-tolerant EC2-based web application**.  
- Implement **high availability** with ALB and ASG.  
- Configure **CloudWatch & SNS monitoring** for proactive alerting.  
- Deploy applications in a **secure, cost-optimized environment**.  
- Optionally, integrate a **database layer** with Amazon RDS.  

---

## 📂 Project Deliverables  
- ✅ **Solution Architecture Diagram** (`Architecture.png`)  
- ✅ **Documentation** (`README.md`)  
- ✅ **GitHub Repository** with project details and code/scripts  
