# Deployment-of-Dockerized-Web-Application-on-AWS-EC2
dockerized-web-app-aws-ec2

# Deployment of Dockerized Web Application on AWS EC2

## Objective
To deploy a static web application using Docker on an AWS EC2 instance.

## Tools Used
- AWS EC2
- Amazon Linux 2
- Docker
- Nginx
- HTML

## Steps

### Step 1: Launch EC2 Instance
- AMI: Amazon Linux 2
- Instance Type: t2.micro
- Allow HTTP and SSH

### Step 2: Connect to EC2
ssh -i key.pem ec2-user@public-ip

### Step 3: Install Docker
sudo yum update -y  
sudo yum install docker -y  
sudo systemctl start docker  
sudo systemctl enable docker  

### Step 4: Create Web App
Create index.html file and add website code

### Step 5: Build Docker Image
docker build -t raj-nginx:v1 .

### Step 6: Run Container
docker run -d -p 80:80 raj-nginx:v1

### Step 7: Output
Access website using EC2 Public IP in browser

## Author
Raj Gaund
