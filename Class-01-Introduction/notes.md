# AWS Introduction – Notes

## ☁️ What is Cloud Computing?
Cloud computing means using IT resources (servers, storage, databases, networking) over the internet instead of owning physical servers.

### Benefits
- Pay as you go (Measured)
- Scalable (increase or decrease resources - on demand)
- High availability
- No hardware maintenance

## Characteristics
- On Deman and self serbive (resource available when you need)
- Elasticity (resource capacity can grow and shrink when you need)
- Measured service (pay for what you use)

---

## 🌍 What is AWS?
(AWS) is a cloud platform that provides on-demand computing services like EC2, S3, RDS, networking, security, and more.

### Why AWS?
- Large global network
- Wide range of services
- Reliable and secure
- Used by startups and enterprises

---

## 🧱 Cloud Service Models
- **IaaS** – You manage OS and apps (EC2)
- **PaaS** – AWS manages OS, runtime (Elastic Beanstalk)
- **SaaS** – Fully managed apps (Gmail, Office 365)

---

## 🌎 AWS Global Infrastructure
AWS is available worldwide.

### Key Terms
- **Region** – A geographic area (example: Singapore)
- **Availability Zone (AZ)** – One or more data centers in a region
- **Edge Location** – Used for content delivery (CloudFront)

### Example
You can deploy your app in Singapore region with 2 AZs for high availability.

---

## 🔐 Shared Responsibility Model
AWS is responsible for:
- Security *of* the cloud (physical data centers, hardware)

You are responsible for:
- Security *in* the cloud (IAM, OS patching, app security)

---

## 💸 AWS Free Tier
AWS offers limited free usage for new accounts (6 months for many services).

### Free Tier Types
- 6 Months Free
- Always Free
- Trials

⚠ Always check pricing before creating resources.