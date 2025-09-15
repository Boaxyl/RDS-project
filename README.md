# RDS-project


# Deploying and Using a Relational Database on AWS and Accessing it on EC2

This guide provides step-by-step instructions to deploy a relational database (RDS) on AWS and connect to it from an EC2 instance.

---

## Step 1: Create a VPC (Optional if using default VPC)
- Go to **VPC Service** in the AWS Management Console.
- Create a new VPC with an IP range (e.g., `172.31.0.0/16`).
- Create **subnets**:
  - Public Subnet (for EC2).
  - Private Subnet (for RDS).
- Attach an **Internet Gateway** to the VPC and update the Route Table for the public subnet.

---

## Step 2: Create an RDS Database
1. Navigate to **RDS** in the AWS console.
2. Click **Create Database**.
3. Select **Standard Create**.
4. Choose a database engine (e.g., MySQL, PostgreSQL).
5. Configure settings:
   - DB Instance identifier: `mydb-instance`
   - Master username: `admin`
   - Master password: `yourpassword`
6. Choose instance size (e.g., `db.t3.micro` for testing).
7. Select the **VPC** and private subnet group.
8. Ensure **Public access** is set to **No** for security.
9. Configure security group to allow inbound traffic from your EC2 instance.

---

## Step 3: Launch an EC2 Instance
1. Navigate to **EC2** in the AWS console.
2. Launch a new instance:
   - Choose Amazon Linux 2 AMI.
   - Instance type: `t2.micro` (free tier eligible).
   - Place it in the same VPC and public subnet.
   - Attach a security group that allows **SSH (port 22)** and **MySQL/Aurora (port 3306)** to the RDS security group.
3. Download the key pair (`.pem`) file for SSH access.

---

## Step 4: Connect to the EC2 Instance
```bash
ssh -i mykey.pem ec2-user@<EC2-Public-IP>
```

Update and install MySQL client on the EC2 instance:
```bash
sudo yum update -y
sudo yum install mysql -y
```

---

## Step 5: Connect from EC2 to RDS
- In the AWS console, copy the **endpoint** of your RDS instance (e.g., `mydb-instance.123456789012.us-east-1.rds.amazonaws.com`).
- Use the MySQL client to connect:
```bash
mysql -h mydb-instance.123456789012.us-east-1.rds.amazonaws.com -u admin -p
```

Enter the password you configured during RDS setup.

---

## Step 6: Use the Database
Once connected, you can create and manage databases:
```sql
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100));
INSERT INTO users (name) VALUES ('Alice'), ('Bob');
SELECT * FROM users;
```

---

## Step 7: Secure the Setup
- Ensure your EC2 security group only allows trusted IPs for SSH.
- Restrict RDS access to the EC2 security group only.
- Enable backups and Multi-AZ for production workloads.

---

## Summary
You have successfully:
1. Created an RDS relational database.
2. Launched an EC2 instance in the same VPC.
3. Installed a MySQL client and connected to the RDS instance.
4. Performed basic database operations.

This setup allows you to build applications on EC2 that interact with the RDS backend.
