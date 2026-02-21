# Class-03: Private Subnet, NAT Gateway & Bastion Host

## 📚 Topics Covered
- Private Subnet
- NAT Gateway (Outbound internet from private subnet)
- Bastion Host (Jump server)
- SSH into private EC2 via public EC2
- Internet access from private EC2 (ping google.com)

## 🎯 Learning Objectives
- Design a secure VPC with public + private subnets
- Allow private EC2 to access the internet using NAT Gateway
- Securely SSH into private EC2 using Bastion Host
- Validate outbound internet connectivity from private EC2

## 🧠 Key Exam Keywords
- NAT Gateway (outbound only)
- Bastion Host
- Public vs Private subnet
- Route tables per subnet
- Security Group chaining

## 🧪 Lab
- Create VPC with public + private subnet
- Launch Bastion EC2 in public subnet
- Launch Private EC2 in private subnet
- Setup NAT Gateway
- SSH from Bastion → Private EC2
- Ping google.com from Private EC2

## ⚠ Cost Safety
- NAT Gateway is **paid** (delete after lab)
- Use t2.micro / t3.micro EC2
- Delete Elastic IP used by NAT Gateway

---