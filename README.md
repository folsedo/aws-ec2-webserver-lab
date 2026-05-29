

\# AWS EC2 Web Server Lab



\## Overview



Built and deployed a public Ubuntu EC2 web server on AWS using custom networking, security rules, Elastic IP addressing, SSH access, and Nginx.



\## Architecture



Internet → Elastic IP → Security Group → Public Subnet → EC2 Instance → Nginx Web Server



\## Steps Completed



\### 1. Created a custom VPC



Created a new VPC named:



`aws-cloud-lab-vpc`



CIDR block:



`10.0.0.0/16`



\### 2. Created a public subnet



Created subnet:



`public-subnet-1`



CIDR block:



`10.0.1.0/24`



Availability Zone:



`us-east-2a`



\### 3. Created and attached an Internet Gateway



Created:



`aws-cloud-lab-igw`



Attached it to:



`aws-cloud-lab-vpc`



\### 4. Configured the route table



Added route:



`0.0.0.0/0 → Internet Gateway`



Associated the route table with:



`public-subnet-1`



\### 5. Created a Security Group



Created:



`web-sg`



Inbound rules:



`SSH TCP 22 → My IP`



`HTTP TCP 80 → 0.0.0.0/0`



Outbound rule:



`All traffic → 0.0.0.0/0`



\### 6. Launched EC2 instance



Instance:



`Ubuntu EC2`



Instance type:



`t3.micro`



Storage:



`8 GB gp3`



Subnet:



`public-subnet-1`



Security Group:



`web-sg`



\### 7. Created SSH key pair



Created and downloaded:



`web-key.pem`



Used it to connect from PowerShell:



```powershell

cd Downloads

ssh -i web-key.pem ubuntu@3.21.218.174

8\. Allocated and associated Elastic IP



Allocated Elastic IP:



3.21.218.174



Associated it with the EC2 instance.



9\. Troubleshot connection issue



EC2 Instance Connect failed with:



Error establishing SSH connection



Resolution:



Used key-based SSH from PowerShell instead.



10\. Installed and started Nginx



Ran:



sudo apt update

sudo apt install nginx -y

sudo systemctl enable --now nginx

sudo systemctl status nginx

11\. Created web page



Ran:



echo "<h1>AWS Cloud Lab Web Server</h1>" | sudo tee /var/www/html/index.html

12\. Verified website



Opened:



http://3.21.218.174



Confirmed the page displayed:



AWS Cloud Lab Web Server



Skills Demonstrated

AWS EC2 deployment

VPC networking

Public subnet configuration

Internet Gateway setup

Route table configuration

Security Group rules

Elastic IP management

SSH key authentication

Linux package management

Nginx web server deployment

Cloud troubleshooting

Author



Sedo

Linux Systems Administrator | RHCSA Certified



Linux Systems Administrator with hands-on experience supporting Linux infrastructure, virtualization, networking, cloud environments, security, automation, and troubleshooting. Focused on advancing into DevOps, Cloud Engineering, and Platform Engineering through practical implementation of cloud infrastructure, automation, containerization, and scalable system design.



