\# AWS Cloud Seven Project



\*\*Student:\*\* Jayashree.M  

\*\*Course:\*\* Artificial Intelligence \& Machine Learning  

\*\*College:\*\* Sri Eshwar College of Engineering, Coimbatore  

\*\*Trainer:\*\* Aravindraj.G, Nminds Academy  

\*\*Certification:\*\* AWS Cloud Practitioner Global Certification  



---



\## \*\*Project Overview\*\*

This project demonstrates the deployment of web servers on AWS EC2 instances (Windows and Linux), with public access via Elastic IPs and secure file transfer using SFTP.  



---



\## \*\*1. Windows EC2 + IIS\*\*



\*\*Objective:\*\*  

\- Launch a Windows EC2 instance.  

\- Install IIS Web Server.  

\- Upload HTML files to serve via IIS.  

\- Configure Elastic IP for public access.  



\*\*Steps Performed:\*\*  

1\. Launched Windows EC2 instance.  

2\. Installed IIS via Server Manager → Add Roles \& Features.  

3\. Uploaded `index.html` (and other files) to `C:\\inetpub\\wwwroot`.  

4\. Associated Elastic IP: `http://<Your-Windows-Elastic-IP>/index.html`.  

5\. Tested the website → loaded successfully.  



\*\*Screenshot:\*\*  

!\[Windows IIS Screenshot](./screenshots/windows\_iis.png)  



---



\## \*\*2. Linux EC2 + Apache\*\*



\*\*Objective:\*\*  

\- Launch a Linux EC2 instance.  

\- Install Apache Web Server.  

\- Upload HTML files via SFTP.  

\- Configure Elastic IP for public access.  



\*\*Steps Performed:\*\*  

1\. Launched Linux EC2 instance (Amazon Linux 2).  

2\. Installed Apache:  

&nbsp;  ```bash

&nbsp;  sudo yum update -y

&nbsp;  sudo yum install httpd -y

&nbsp;  sudo systemctl start httpd

&nbsp;  sudo systemctl enable httpd

