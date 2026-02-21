# Lab – Create VPC + Public Subnet + Launch EC2

## 🎯 Goal
Create a custom VPC and launch an EC2 instance that is accessible from the internet.

---

## 🛠 Steps

### 1️⃣ Create VPC
- VPC CIDR: 10.0.0.0/16  
- Name: class02-vpc  (any)

---

### 2️⃣ Create Public Subnet
- CIDR: 10.0.1.0/24  
- Name: class02-public-subnet  (any)

---

### 3️⃣ Create Internet Gateway
- Name: class02-igw  
- Attach to class02-vpc  

---

### 4️⃣ Create Route Table
- Add route:
  - 0.0.0.0/0 → Internet Gateway  
- Associate route table with public subnet  

---

### 5️⃣ Launch EC2
- AMI: Amazon Linux  
- Instance type: t2.micro / t3.micro  
- VPC: class02-vpc  
- Subnet: public subnet  
- Enable Public IP  
- Security Group:
  - Allow SSH (22) from your IP only  
  - Allow HTTP (80) from 0.0.0.0/0  

---

## ✅ Validation
- Copy EC2 public IP  
- Access: http://<public-ip>  
- SSH into EC2  

---

## ❌ Common Mistakes
- Forgot to attach IGW
- Route table not associated
- Public IP disabled
- Wrong subnet selected

---

## 🧹 Cleanup (VERY IMPORTANT)
Delete in this order:
1) EC2 instance  
2) Route table  
3) Internet Gateway  
4) Subnet  
5) VPC  