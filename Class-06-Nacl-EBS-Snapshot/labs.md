# 🧪 Class 6 Labs: NACL & EBS

## 🔐 Lab 1: Create and Test NACL

### Objective:
Understand how NACL works with allow & deny rules.

### Steps:
1. Go to VPC → Network ACLs
2. Create a new NACL
3. Associate it with a subnet
4. Add inbound rules:
   - Allow HTTP (port 80)
   - Deny SSH (port 22)
5. Add outbound rule:
   - Allow all traffic

### Task:
- Try accessing EC2 via browser (HTTP)
- Try connecting via SSH

### Expected Result:
- HTTP should work
- SSH should fail

---

## 🔄 Lab 2: Compare NACL vs Security Group

### Objective:
Understand stateless vs stateful behavior

### Steps:
1. Create EC2 instance
2. Attach Security Group:
   - Allow SSH
3. Modify NACL:
   - Deny SSH inbound

### Task:
- Try SSH into instance

### Questions:
- Why is SSH failing even if SG allows it?
- What happens if outbound rule is missing?

---

## 💾 Lab 3: EBS Volume Attachment

### Objective:
Attach and use EBS volume

### Steps:
1. Create EBS Volume (same AZ as EC2)
2. Attach to EC2
3. Connect to EC2
4. Run: lsblk
5. Format and mount volume

### Task:
- Write a file into the mounted volume

---

## 📸 Lab 4: EBS Snapshot

### Objective:
Create backup of EBS

### Steps:
1. Go to Volumes
2. Select volume
3. Click "Create Snapshot"

### Task:
- Delete file from volume
- Restore using snapshot (next lab)

---

## 🔁 Lab 5: Snapshot to Volume

### Objective:
Restore data from snapshot

### Steps:
1. Create new volume from snapshot
2. Attach to EC2
3. Mount it

### Task:
- Check if deleted file is restored

---

## 🖥️ Lab 6: Snapshot to AMI

### Objective:
Create AMI and launch EC2

### Steps:
1. Go to EC2 → Instances
2. Select instance
3. Click "Create Image (AMI)"

### Task:
- Launch new EC2 from AMI
- Verify same configuration

---

## 🧠 Bonus Challenge

- Create NACL that:
- Allows HTTP
- Allows HTTPS
- Denies all other traffic

- Create AMI and:
- Launch 2 identical EC2 instances