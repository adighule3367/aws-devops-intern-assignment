# AWS DevOps Engineer Intern Assignment

**Name:** Aditya Ghule
**Branch:** Computer Engineering
**Objective:** Deploy a simple static website on an AWS EC2 Ubuntu instance using Nginx and document the process.

---

## AWS Services Used

- Amazon EC2
- Security Groups

## Steps Performed

### 1. Launch EC2 Instance
- Launched a `t2.micro` Ubuntu instance (Free Tier) from the AWS EC2 console.
- Created/selected a key pair (`.pem`) for SSH access.
- Configured a Security Group to allow:
  - **SSH (port 22)** — from my IP
  - **HTTP (port 80)** — from anywhere (0.0.0.0/0)

### 2. Connect via SSH
```bash
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@<EC2_PUBLIC_IP>
```

### 3. Update System & Install Nginx
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install nginx -y
sudo systemctl status nginx
sudo systemctl restart nginx
```

### 4. Basic System Checks
```bash
df -h      # disk usage
free -h    # memory usage
ps -ef     # running processes
```

### 5. Deploy Custom Website
- Replaced the default Nginx page at `/var/www/html/index.html` with a custom HTML page containing personal details.
```bash
sudo rm /var/www/html/index.html
sudo nano /var/www/html/index.html   # pasted custom content
sudo systemctl restart nginx
```
- Verified the site by visiting `http://<EC2_PUBLIC_IP>` in a browser.

### 6. Version Control (Git & GitHub)
```bash
git init
git add index.html README.md
git commit -m "Deploy static site on EC2 with Nginx"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## Bonus Task: Docker
- Installed Docker on the instance and verified the installation:
```bash
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo docker run hello-world
```

## Problems Faced
- Initial SSH connectivity troubleshooting (had to double check key permissions and Security Group inbound rules).
- Configuring Security Group rules to correctly allow HTTP traffic.
- File permission issues while replacing the default web page (resolved using `sudo`).

## Learnings
- Launching and connecting to an EC2 instance.
- Basic Linux server administration.
- Installing and managing Nginx.
- Hosting a static website on a cloud VM.
- Version control using Git and GitHub.
- Basic Docker usage.

## Time Taken
Approximately 1.5 hours.
