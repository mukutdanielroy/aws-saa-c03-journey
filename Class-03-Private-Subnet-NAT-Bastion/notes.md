# Private Subnet + NAT Gateway + Bastion – Notes

## 🏠 Private Subnet
Private subnet = no direct route to Internet Gateway (IGW).

Use case:
- Databases
- Backend servers
- Internal services

---

## 🌍 NAT Gateway (Outbound Internet Only)
NAT Gateway allows instances in private subnet to:
✔ Access internet  
❌ Internet cannot access private EC2

Rules:
- NAT Gateway must be in **public subnet**
- NAT Gateway requires **Elastic IP**
- Private subnet route table → 0.0.0.0/0 → NAT Gateway

⚠ Exam Trap:
NAT Gateway does NOT allow inbound connections.

---

## 🚪 Bastion Host (Jump Box)
Public EC2 used to SSH into private EC2.

Flow:
Your Laptop → Bastion (Public Subnet) → Private EC2

Best Practices:
- Lock SSH to your IP
- Use key-based auth
- Delete Bastion after use

---

## 🧭 Route Tables (Very Important)
Public Subnet Route Table:
- 0.0.0.0/0 → IGW

Private Subnet Route Table:
- 0.0.0.0/0 → NAT Gateway

⚠ Exam Trap:
Wrong route table association = No connectivity

---

## 🧠 Exam Keywords
- Bastion Host
- NAT Gateway vs NAT Instance
- Private subnet outbound only
- One NAT Gateway per AZ (best practice)