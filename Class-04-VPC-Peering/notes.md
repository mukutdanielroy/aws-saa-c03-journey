# VPC Peering – Notes (Exam Focused)

## 🔗 What is VPC Peering?
VPC Peering allows you to privately connect two VPCs so they can communicate using private IPs.

You can peer:
- Same account
- Different accounts
- Same region
- Different regions

---

## 🧭 How Traffic Flows
VPC A ↔ VPC B (private IP communication)

⚠ Exam Trap:
- **No transitive peering**
  - A ↔ B and B ↔ C does NOT allow A ↔ C

---

## 🚫 CIDR Overlap Limitation
VPC CIDR ranges must NOT overlap.

Example:
✔ VPC-A: 10.0.0.0/16  
✔ VPC-B: 10.1.0.0/16  
❌ VPC-B: 10.0.1.0/24 (overlap)

---

## 🧭 Route Tables
You must manually add routes:

In VPC-A route table:
- Destination: VPC-B CIDR  
- Target: VPC Peering Connection  

In VPC-B route table:
- Destination: VPC-A CIDR  
- Target: VPC Peering Connection  

⚠ Exam Trap:
Peering without route tables = NO connectivity

---

## 🔐 Security Groups
Allow inbound from other VPC CIDR or security group.

Example:
- Allow SSH (22) from 10.1.0.0/16

---

## 🚫 What VPC Peering Does NOT Support
- ❌ No transitive routing  
- ❌ No overlapping CIDR  
- ❌ No edge-to-edge routing (VPN ↔ peering ↔ VPC)

---

## 🧠 Exam Keywords
- One-to-one connection
- Private IP connectivity
- Manual route configuration
- No NAT, no IGW required