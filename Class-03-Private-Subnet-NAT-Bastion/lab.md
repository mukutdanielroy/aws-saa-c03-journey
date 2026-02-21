# Lab – Private Subnet + NAT Gateway + Bastion SSH

## 🎯 Goal
Access a private EC2 via Bastion Host and allow private EC2 to access the internet.

---

## 🛠 Steps

### 1️⃣ VPC Setup
- VPC: 10.0.0.0/16  
- Public Subnet: 10.0.1.0/24  
- Private Subnet: 10.0.2.0/24  

---

### 2️⃣ Internet Gateway
- Attach IGW to VPC  
- Public Route Table:
  - 0.0.0.0/0 → IGW  
  - Associate with Public Subnet  

---

### 3️⃣ NAT Gateway (PAID RESOURCE ⚠)
- Allocate Elastic IP  
- Create NAT Gateway in **Public Subnet**  
- Private Route Table:
  - 0.0.0.0/0 → NAT Gateway  
  - Associate with Private Subnet  

---

### 4️⃣ Launch EC2 Instances

#### Bastion Host (Public Subnet)
- Subnet: Public  
- Auto-assign public IP: Enabled  
- Security Group:
  - SSH (22) from **your IP only**

#### Private EC2 (Private Subnet)
- Subnet: Private  
- No public IP  
- Security Group:
  - SSH (22) allowed from Bastion Security Group only

---

### 5️⃣ SSH into Bastion
```bash
ssh -i key.pem ec2-user@<bastion-public-ip>

### SSH key copy to public server
scp -i key.pem key.pem ec2-user@<bastion-public-ip>:/home/ec2-user/
chmod 400 key.pem
ssh -i key.pem ec2-user@<private-ec2-private-ip>
ping google.com