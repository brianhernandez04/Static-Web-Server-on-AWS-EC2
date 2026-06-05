# Static Web Server on EC2

AWS project showcasing fundamental EC2 concepts including user data scripts, creating and assigning security groups, EC2 instance connect, and attaching EBS volume.

---

## Architecture overview

<img width="1408" height="768" alt="Gemini_Generated_Image_uml1m8uml1m8uml1" src="https://github.com/user-attachments/assets/4c7b78f7-81f5-4180-8947-4153fdd1fc14" />
*Architecture: EC2 instance in a public subnet, security group with ports 22 and 80 open, Apache serving HTTP traffic*

---

## AWS services used

- **EC2** — Amazon Linux 2023, t3.micro
- **Security Groups** — inbound rules for SSH (22) and HTTP (80)
- **EBS** — 8 GiB gp3 root volume (default)
- **EC2 Instance Connect** — browser-based SSH access

---

## What this demonstrates

- Launching an EC2 instance from the console
- Writing a user data script that runs on first boot to automatically install and configure a web server
- Setting up a security group with least-privilege inbound rules
- Connecting to an instance via EC2 Instance Connect 

---

### Step 1 — Create AWS security group

1. Go to **EC2 → Security Groups → Create security group**
2. Name: `web-server-sg`
3. Add inbound rules:
   - Type: `SSH`, Port: `22`, Source: `My IP`
   - Type: `HTTP`, Port: `80`, Source: `0.0.0.0/0`
4. Click **Create security group**

<img width="1562" height="572" alt="ec21" src="https://github.com/user-attachments/assets/d24c47c2-489a-47d0-9e11-5bd78166e2cd" />

---

### Step 2 — Launch the EC2 instance

1. Go to **EC2 → Instances → Launch instances**
2. Name: `web-server-01`
3. AMI: **Amazon Linux 2023** (free tier)
4. Instance type: `t3.micro`
5. Network settings: attach `web-server-sg`
6. Storage: leave default 8 GiB gp3 volume

<img width="612" height="621" alt="ec22" src="https://github.com/user-attachments/assets/54f0242e-a076-487b-8888-bd91b49837d6" />

---

### Step 3 — Add the user data script

Still on the launch screen, scroll to **Advanced details → User data** and paste:

```bash
#!/bin/bash
# install httpd (Linux 2 version)
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```

This script runs once on first boot. It installs Apache, starts the service, enables it to persist across reboots, and writes a simple HTML page displaying the instance hostname.

<img width="970" height="217" alt="ec23" src="https://github.com/user-attachments/assets/e760915c-55b6-4936-b1a0-2124635989b9" />
*User data script entered in the Advanced details section before launch*

Click **Launch instance**.

---

### Step 4 — Verify the web server

1. Wait ~2 minutes for the instance to initialize
2. Copy the **Public IPv4 address** from the instance summary
3. Open a browser and navigate to `http://<your-public-ip>`

<img width="1122" height="202" alt="ec24" src="https://github.com/user-attachments/assets/7334a27d-90d2-4a16-91d1-bbd0aa080cdc" />
*Live web page served by Apache, showing the EC2 instance hostname from the user data script*

---

### Step 5 — Connect via EC2 Instance Connect

1. Select your instance → click **Connect**
2. Choose the **EC2 Instance Connect** tab → click **Connect**
3. Run these commands to verify the setup:

```bash
systemctl status httpd          # confirm Apache is running
cat /var/www/html/index.html    # view the file created by user data
curl http://localhost            # hit the web server locally
```

<img width="1416" height="552" alt="ec25" src="https://github.com/user-attachments/assets/66dd8160-3f1a-4760-8cde-db7a3f1f0bf8" />

---

## Status

Mini-Project Complete
