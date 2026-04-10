# 🧪 Class 6 Labs: Solutions

---

## 🔐 Lab 1 Solution

- HTTP works because port 80 is allowed
- SSH fails because port 22 is denied
- NACL rules are evaluated in order

---

## 🔄 Lab 2 Solution

- SSH fails because:
  - NACL denies traffic
  - NACL overrides SG at subnet level

- Missing outbound rule:
  - Response traffic blocked (stateless nature)

---

## 💾 Lab 3 Solution

### Commands:
lsblk
sudo mkfs -t ext4 /dev/xvdf
sudo mkdir /data
sudo mount /dev/xvdf /data
echo "Hello EBS" > /data/file.txt

---

## 📸 Lab 4 Solution

- Snapshot created successfully
- Snapshot stored in S3 (managed by AWS)

---

## 🔁 Lab 5 Solution

### Steps:
- New volume created from snapshot
- After mounting:
cat /data/file.txt

### Result:
- File restored successfully

---

## 🖥️ Lab 6 Solution

- AMI created from instance
- New EC2 launched from AMI
- Same OS + configuration replicated

---

## 🧠 Bonus Solution

### NACL Rules:
- Allow 80 (HTTP)
- Allow 443 (HTTPS)
- Deny ALL

### AMI:
- Used to launch identical instances quickly

---

## ✅ Key Learning

- NACL = subnet-level security
- SG = instance-level security
- Snapshot = backup
- AMI = full machine template