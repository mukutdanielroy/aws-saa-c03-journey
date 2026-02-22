# Lab – VPC Peering with EC2 Connectivity

## 🎯 Goal
Create two VPCs and allow EC2 instances in each VPC to communicate using private IPs.

---

## 🛠 Steps

### 1️⃣ Create Two VPCs
VPC-A: 10.0.0.0/16  
VPC-B: 10.1.0.0/16  

Create one public subnet in each:
- VPC-A Subnet: 10.0.1.0/24  
- VPC-B Subnet: 10.1.1.0/24  

Attach IGW to both (for SSH access to instances)

---

### 2️⃣ Launch EC2 in Both VPCs
- EC2-A in VPC-A subnet  
- EC2-B in VPC-B subnet  
- Enable public IP (for SSH)
- SG:
  - Allow SSH from your IP
  - Allow ICMP (ping) from other VPC CIDR

---

### 3️⃣ Create VPC Peering Connection
- Requester: VPC-A  
- Accepter: VPC-B  
- Accept the peering request

---

### 4️⃣ Update Route Tables

In VPC-A route table:
- Destination: 10.1.0.0/16  
- Target: Peering connection  

In VPC-B route table:
- Destination: 10.0.0.0/16  
- Target: Peering connection  

---

### 5️⃣ Test Connectivity
SSH into EC2-A and ping EC2-B private IP:

```bash
ping <EC2-B-private-ip>