## *Introduction*
## This project shows how to use a Launch Template with Auto Scaling and a Load Balancer to keep an AWS application available, scalable, and efficient.
##
## Prerequisites:

* An AWS account with permissions for EC2, Auto Scaling, and Load Balancer

* A Launch Template with AMI, instance type, key pair, and security group

* Security group allowing HTTP (80) / HTTPS (443)

* Basic understanding of EC2, VPC, and networking


## Step 1: Create Launch Template

<img width="1913" height="856" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/c1289c82-6cea-46cb-9798-971335087bff" />

## Add User Data and Create Launch Template
<img width="1911" height="760" alt="Screenshot (35)" src="https://github.com/user-attachments/assets/7a6d73e3-9188-4234-8698-da3ea0d710f5" />

<img width="1920" height="844" alt="Screenshot (36)" src="https://github.com/user-attachments/assets/e5c446c6-109b-42ef-b299-2f1595bb2329" />

<img width="1906" height="847" alt="Screenshot (37)" src="https://github.com/user-attachments/assets/8e3e8aeb-89dc-48a0-ab6f-fcc657ea6a07" />

## step 2: Managing Multiple Auto Scaling Groups in AWS EC2
<img width="1904" height="847" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/cf715db6-4ddc-4022-ae2f-5e6e93383f93" />

## step 3: Create a Scheduled Scaling Action for the Great Indian Sale
<img width="1918" height="902" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/63880be6-0ce7-4f34-b7d4-0d796e7db4a9" />

## Step 4: Create and Verify Application Load Balancer (ALB)
<img width="1907" height="898" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/d1c62fe3-dc96-427c-8201-6c51a67906f8" />

## Step 5: Create and Configure Target Groups
<img width="1906" height="842" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/aaa32ee0-ce50-4518-94be-5617aba2f213" />

##

## step 6: If you copy the DNS name of your Application Load Balancer (ALB) and paste it into the Chrome browser’s address bar, it will try to open your application through the load balancer.

<img width="1909" height="846" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/440d9363-8808-48f6-9cfa-ebb2cdcf10f6" />

##

## AWS ALB with EC2 Auto Scaling via Launch Template – Instance Homepage
<img width="1920" height="961" alt="Screenshot (43)" src="https://github.com/user-attachments/assets/9ae08588-41fa-45ec-b6e5-fcd6ae75f709" />

##

<img width="1920" height="916" alt="Screenshot (44)" src="https://github.com/user-attachments/assets/6863e8bb-b29c-474d-a2c5-b9607c331ed8" />

## AWS ALB with EC2 Auto Scaling via Launch Template – Instance laptop page

<img width="1920" height="918" alt="Screenshot (48)" src="https://github.com/user-attachments/assets/e92c6833-0ca9-4761-905f-4ecb5c550ef2" />

##

<img width="1919" height="923" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/6f5ff893-e440-44f2-b24a-0ec1c30e4ae2" />

## AWS ALB with EC2 Auto Scaling via Launch Template – Instance mobile page

<img width="1920" height="947" alt="Screenshot (45)" src="https://github.com/user-attachments/assets/3307c9b3-6dc3-4cae-b27f-15c4574f2f16" />

##

<img width="1918" height="962" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/afbca911-a022-49af-8545-989817bdfeda" />

##

## summary

## Auto Scaling with Load Balancer means AWS automatically adds or removes EC2 instances based on demand, while the Load Balancer distributes traffic between them. This keeps the application always available, fast, and scalable.

##











