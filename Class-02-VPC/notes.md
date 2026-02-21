# VPC Basics – Notes (Exam Focused)

## 🧱 What is a VPC?
A Virtual Private Cloud (VPC) is your private network in AWS where you launch resources.

Example: Create a VPC like 10.0.0.0/16 for your project.

---

## 🌐 Subnet
A subnet is a smaller network inside a VPC.

### Types
- **Public Subnet** → Has route to Internet Gateway
- **Private Subnet** → No direct internet access (next class)

⚠ Exam Trap:  
Subnet is NOT public by default.  
It becomes public only if:
1) Route table has IGW route  
2) EC2 has public IP

---

## 🧭 Route Table
Defines how traffic flows in your VPC.

### Example Routes
- 10.0.0.0/16 → local  
- 0.0.0.0/0 → Internet Gateway

⚠ Exam Trap:
If your EC2 cannot access internet:
- Check subnet route table
- Check public IP
- Check security group & NACL

---

## 🌍 Internet Gateway (IGW)
Internet Gateway allows internet access for public subnets.

Rules:
- One IGW per VPC
- IGW must be attached to VPC
- Route table must point 0.0.0.0/0 to IGW

---

## 🖥 Launching EC2 inside VPC
When launching EC2:
- Choose correct VPC
- Choose correct subnet
- Enable auto-assign public IP (for public subnet)

⚠ Exam Trap:
EC2 in public subnet without public IP = NO INTERNET

---

## 🧠 Exam Keywords
- CIDR block
- Public vs Private Subnet
- IGW vs NAT Gateway (NAT = private subnet outbound only)
- Route Table association