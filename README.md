
# E-Commerce-Website-CI-CD-Pipeline-using-Jenkins-Terraform-Automation


# 🌟 Project Highlights

* **Fully automated Jenkins CI/CD pipeline**

* **Infrastructure as Code** using Terraform

* **AWS Cloud Deployment** (EC2 + RDS)
* **Secure, scalable, and maintainable architecture**

* **Latest Tech Stack**→ Spring Boot, MySQL, AWS, Jenkins, Terraform, Maven

# 🏗 Architecture Overview
![](./img/commm.png)
## Architecture Flow

**1** Code pushed to GitHub triggers Jenkins pipeline (webhook).

**2** Jenkins builds & tests the Spring Boot app using Maven.

**3** Terraform provisions EC2, RDS, IAM, VPC, and Security Groups.

**4** Jenkins deploys the application to EC2.

**5** App communicates with MySQL RDS for persistent data storage.

## 📌 Add your architecture diagram image here.

## 💻 Tech Stack

| layer               | technology                    |
| ------------------- | --------------------------- |
| **backeend**       | Java Spring Boot  |
| **Database**          | MySQL RDS   |
| **cloud infra**         | AWS EC2,AWS RDS            |
| **CL/CD**         | Jenkins, GitHub Webhooks  |    Jenkins and EC2
| **laC**           | terraform            |
| **build tool**          | maven                |
| **version control**         | git and github            |
| **os** | ubuntu/linux      |

## ⚡  Features

* End-to-end automated CI/CD pipeline

* Terraform-based cloud infrastructure

* EC2-hosted Spring Boot application

* Secure RDS database with SG rules

* GitHub webhook triggers automatic deployments

* Production-ready environment

## 🖼 Screenshots

Replace these placeholders with actual screenshots:
 
 ![](./img/mansi%20kadam.png)
  

* Jenkins Pipeline
![](./img/jenkins%20pipeline.jpg)

* Terraform Deployment
![](./img/mansi%20kadam%202.png)


* Application UI

## 🚀 Setup Instructions
### 1️⃣ Clone the Repository
```
git clone https://github.com/mansikadam1100/E-Commerce-Website-CI-CD-Pipeline-using-Jenkins-Terraform-Automation.git
 cd ecommerce-terraform-jenkins
```
### 2️⃣ Deploy Infrastructure with Terraform
```
cd terraform
terraform init
terraform plan
terraform apply
```

### This provisions:

* EC2 instance

* MySQL RDS

* IAM roles

* VPC + Security Groups

## 3️⃣ Jenkins CI/CD Setup

* Install required plugins: **Git, Maven, Pipeline, SSH Agent**

* Create a Pipeline Job using the `Jenkinsfile`

* Add GitHub webhook for automatic triggers

## 4️⃣ Deploy Spring Boot Application

* Jenkins builds the JAR using Maven

* Copies and deploys to EC2

* Access app via EC2 Public IP

## 🔄 CI/CD Workflow

**1** Code Commit → GitHub

**2**GitHub Webhook → Jenkins

**3**Jenkins → Build + Test + Package

**4**Terraform Infra Provisioning

**5**Jenkins Deploys App on EC2

**6**Application Live + connected to RDS

## 📌 Notes & Best Practices

* Update `terraform/variables.tf` with AWS credentials & DB password

* Allow inbound **HTTP (80) and SSH (22)** in EC2 SG

* Allow EC2 access to RDS SG (3306)

* Store sensitive credentials safely using Jenkins Credentials Plugin

* Replace placeholder screenshots with actual project images

## 📈 Project Status

✅ Completed & Fully Functional

* Automated Terraform provisioning

* Jenkins CI/CD integrated

* Application deployed & tested on AWS

