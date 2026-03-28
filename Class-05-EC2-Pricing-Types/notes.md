💰 EC2 Pricing (How AWS Charges You)

When you launch an EC2 instance, AWS doesn’t just charge one flat rate. There are different pricing models depending on how you plan to use the instance.

🔹 On-Demand (default choice)

This is the simplest one. You start an instance and pay only for the time you use it.

No commitment
Pay per second (Linux)
Good for testing or short-term work

👉 Downside: It’s the most expensive option if you run things long-term.

🔹 Reserved Instances (RI)

Here you commit for 1 or 3 years in exchange for a big discount.

Up to ~70% cheaper than On-Demand
Best for predictable workloads

There are two types:

Standard RI → cheaper, but less flexible
Convertible RI → slightly flexible (can change instance type)
🔹 Savings Plans

This is kind of like a modern version of Reserved Instances.

Instead of locking into an instance, you commit to spending a certain amount per hour.

More flexible than RI
Works across instance types, regions, etc.

👉 Usually better than RI for most real-world use cases.

🔹 Spot Instances

These are super cheap because AWS sells unused capacity.

Up to 90% cheaper
BUT AWS can terminate them anytime

👉 Use this only when your application can handle interruptions (like batch jobs, data processing, etc.)

🔹 Dedicated Hosts / Instances

You get a physical server just for yourself.

Used for compliance or special licensing
Very expensive
📊 AWS Quotas (Limits You Should Know)

AWS doesn’t let you create unlimited resources by default. Every service has limits.

🔹 Two Types
Soft limits → can be increased
Hard limits → cannot be changed
🔹 Common EC2 Limits
~20 EC2 instances per region (default)
5 Elastic IPs
5 VPCs

👉 These are just starting limits. You can request increases easily.

🔹 Where to Check?
AWS Console → Service Quotas
Or create a support request
🛠️ AWS Support Plans

AWS has different support levels depending on how serious your project is.

🔹 Basic (Free)
Documentation access
No technical support

👉 Good for learning phase

🔹 Developer
Email support
Response time ~24 hours

👉 Good for small projects

🔹 Business
24/7 support (chat, call, email)
Faster response (around 1 hour for urgent issues)

👉 Recommended for production apps

🔹 Enterprise
Very fast response (<15 min)
Dedicated AWS expert (TAM)

👉 Used by big companies

🚀 EC2 Launch Templates

This is something you’ll use a lot in real-world AWS setups.

🔹 What is it?

A Launch Template is basically a saved configuration for launching EC2 instances.

Instead of manually configuring everything every time, you define it once and reuse it.

It can include:

AMI
Instance type
Security group
Key pair
Storage
User data scripts
🔹 Why it matters
Saves time
Reduces mistakes
Required for Auto Scaling Groups
🔹 Launch Template vs Launch Configuration

Older AWS setups used Launch Configurations, but those are now outdated.

Feature	Launch Template	Launch Configuration
Versioning	Yes	No
Flexibility	High	Low
Future support	Yes	No

👉 Always use Launch Templates.

🔹 Real Example

If you create an Auto Scaling Group, it will use a Launch Template to automatically spin up instances when traffic increases.

🎯 Quick Recap (Exam Focus)
On-Demand → flexible but expensive
Reserved / Savings Plan → cheaper for long-term
Spot → cheapest but can stop anytime
Quotas → limits per region
Business Support → recommended for production
Launch Template → modern way to launch EC2