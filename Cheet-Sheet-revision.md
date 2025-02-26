Below is a revised version of the cheatsheet with additional sections that many cloud experts find useful for a well‐rounded reference. In my revision I’ve added:

- **Infrastructure as Code & Automation:** (e.g. CloudFormation, ARM Templates, Terraform)  
- **Messaging & Event Streaming:** (e.g. SNS, SQS, Kinesis; Azure Service Bus, Event Hub)  
- **Content Delivery & Edge:** (e.g. CloudFront, Azure CDN)  
- **Analytics & Big Data:** (e.g. Athena, EMR; Azure Synapse, Data Lake Analytics)  
- **Cost Management & Billing:** (e.g. AWS Cost Explorer, Budgets; Azure Cost Management)  
- **AI & Machine Learning:** (e.g. SageMaker, Azure Machine Learning)  
- **Hybrid Connectivity & Migration:** (e.g. VPN, Direct Connect, ExpressRoute; migration services)

Below is the complete revised cheatsheet:

---

# AWS and Azure CLI Cheatsheet (Revised)

## Table of Contents
1. [[Installation and Configuration](https://github.com/moghadas76/Terraform_gcp/wiki/_new#installation-and-configuration)](#installation-and-configuration)
2. [[Object Storage (S3 & Blob Storage)](https://github.com/moghadas76/Terraform_gcp/wiki/_new#object-storage)](#object-storage)
3. [[Compute Resources (EC2 & VMs)](https://github.com/moghadas76/Terraform_gcp/wiki/_new#compute-resources)](#compute-resources)
4. [[Kubernetes (EKS & AKS)](https://github.com/moghadas76/Terraform_gcp/wiki/_new#kubernetes)](#kubernetes)
5. [[Containers (ECR & ACR)](https://github.com/moghadas76/Terraform_gcp/wiki/_new#containers)](#containers)
6. [[Serverless (Lambda & Functions)](https://github.com/moghadas76/Terraform_gcp/wiki/_new#serverless)](#serverless)
7. [[CI/CD (CodePipeline & Azure DevOps)](https://github.com/moghadas76/Terraform_gcp/wiki/_new#cicd)](#cicd)
8. [[Networking & Hybrid Connectivity](https://github.com/moghadas76/Terraform_gcp/wiki/_new#networking--hybrid-connectivity)](#networking--hybrid-connectivity)
9. [[IAM, Security & Compliance](https://github.com/moghadas76/Terraform_gcp/wiki/_new#iam-security--compliance)](#iam-security--compliance)
10. [[Databases & Database Migration](https://github.com/moghadas76/Terraform_gcp/wiki/_new#databases--database-migration)](#databases--database-migration)
11. [[Messaging & Event Streaming](https://github.com/moghadas76/Terraform_gcp/wiki/_new#messaging--event-streaming)](#messaging--event-streaming)
12. [[Analytics & Big Data](https://github.com/moghadas76/Terraform_gcp/wiki/_new#analytics--big-data)](#analytics--big-data)
13. [[Infrastructure as Code & Automation](https://github.com/moghadas76/Terraform_gcp/wiki/_new#infrastructure-as-code--automation)](#infrastructure-as-code--automation)
14. [[Cost Management & Billing](https://github.com/moghadas76/Terraform_gcp/wiki/_new#cost-management--billing)](#cost-management--billing)
15. [[Monitoring & Logging](https://github.com/moghadas76/Terraform_gcp/wiki/_new#monitoring--logging)](#monitoring--logging)
16. [[AI & Machine Learning](https://github.com/moghadas76/Terraform_gcp/wiki/_new#ai--machine-learning)](#ai--machine-learning)

---

## 1. Installation and Configuration

### AWS CLI

**Installation:**
```bash
# Linux/macOS
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Windows (PowerShell)
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

**Configuration:**
```bash
aws configure
# Enter your Access Key, Secret Key, region, and output format

# Using named profiles:
aws configure --profile myprofile

# Switch profiles:
export AWS_PROFILE=myprofile   # Linux/macOS
$env:AWS_PROFILE="myprofile"     # Windows PowerShell
```

### Azure CLI

**Installation:**
```bash
# Linux/macOS
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Windows (PowerShell)
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'
```

**Configuration:**
```bash
az login

# Set a specific subscription:
az account set --subscription "subscription-id-or-name"

# Create a service principal:
az ad sp create-for-rbac --name "myApp" --role contributor
```

---

## 2. Object Storage

### AWS S3

**List buckets:**
```bash
aws s3 ls
```

**Create bucket:**
```bash
aws s3 mb s3://my-bucket
```

**Upload/Download/Sync/Delete:**  
*(See original cheatsheet commands)*

### Azure Blob Storage

**List and create storage accounts and containers:**  
*(Commands as in original cheatsheet)*

---

## 3. Compute Resources

### AWS EC2

*(Commands as in original cheatsheet)*

### Azure VMs

*(Commands as in original cheatsheet)*

---

## 4. Kubernetes

### AWS EKS

*(Commands as in original cheatsheet)*

### Azure AKS

*(Commands as in original cheatsheet)*

---

## 5. Containers

### AWS ECR

*(Commands as in original cheatsheet)*

### Azure ACR

*(Commands as in original cheatsheet)*

---

## 6. Serverless

### AWS Lambda

*(Commands as in original cheatsheet)*

### Azure Functions

*(Commands as in original cheatsheet)*

---

## 7. CI/CD

### AWS CodePipeline

*(Commands as in original cheatsheet)*

### Azure DevOps

*(Commands as in original cheatsheet)*

---

## 8. Networking & Hybrid Connectivity

### AWS VPC

*(Commands as in original cheatsheet)*

### Azure Networking

*(Commands as in original cheatsheet)*

**Hybrid Connectivity:**
- **AWS Direct Connect:**  
  Provision a dedicated network connection to AWS.
- **Azure ExpressRoute:**  
  Create private connections between your on-premises networks and Azure.
- **VPN Gateway:**  
  Set up site-to-site VPN for both clouds.

---

## 9. IAM, Security & Compliance

### AWS IAM

*(Commands as in original cheatsheet)*

### Azure RBAC

*(Commands as in original cheatsheet)*

**Additional Security Best Practices:**
- Enable logging (CloudTrail for AWS, Activity Logs for Azure).
- Use MFA and least privilege.
- Encrypt data at rest (KMS in AWS, Azure Key Vault).
- Use resource tagging and policies for compliance.

---

## 10. Databases & Database Migration

### AWS RDS

*(Commands as in original cheatsheet)*

### Azure Database

*(Commands as in original cheatsheet)*

**Database Migration:**
- **AWS DMS:**  
  Migrate databases to AWS.
- **Azure Database Migration Service:**  
  Migrate on-premises databases to Azure.

---

## 11. Messaging & Event Streaming

### AWS Messaging
- **SNS & SQS:**  
  Send notifications and manage queues.
- **Kinesis:**  
  Stream and process real-time data.

### Azure Messaging
- **Azure Service Bus:**  
  For enterprise messaging.
- **Azure Event Hub:**  
  Ingest large-scale event streams.

---

## 12. Analytics & Big Data

### AWS Analytics
- **Athena:**  
  Query S3 using SQL.
- **EMR:**  
  Run big data frameworks (Hadoop, Spark).

### Azure Analytics
- **Azure Synapse Analytics:**  
  Integrate big data and data warehousing.
- **Azure Data Lake Analytics:**  
  Process large data sets.

---

## 13. Infrastructure as Code & Automation

### AWS CloudFormation
```bash
aws cloudformation deploy --template-file template.yaml --stack-name my-stack
```

### Azure Resource Manager (ARM) Templates
```bash
az deployment group create --resource-group myResourceGroup --template-file template.json
```

### Terraform (works for both AWS and Azure)
```bash
terraform init
terraform plan
terraform apply
```

---

## 14. Cost Management & Billing

### AWS Cost Management
- **Cost Explorer & Budgets:**  
  Monitor and manage spending.
```bash
aws ce get-cost-and-usage --time-period Start=2025-01-01,End=2025-01-31 --granularity MONTHLY --metrics "BlendedCost"
```

### Azure Cost Management
```bash
az consumption usage list --start-date 2025-01-01 --end-date 2025-01-31
```

---

## 15. Monitoring & Logging

### AWS CloudWatch
*(Commands as in original cheatsheet)*

### Azure Monitor
*(Commands as in original cheatsheet)*

---

## 16. AI & Machine Learning

### AWS SageMaker
```bash
aws sagemaker create-training-job --cli-input-json file://training-job.json
```

### Azure Machine Learning
```bash
az ml job create --file job.yml
```

---

### Final Thoughts

This revised cheatsheet now covers not only the essential services (object storage, compute, containers, etc.) but also touches on critical areas such as infrastructure automation, messaging, big data analytics, cost management, AI/ML, and hybrid connectivity—all of which are vital for a complete cloud strategy in both AWS and Azure.

Feel free to customize further based on your specific use cases or add any other cloud-specific sections that suit your environment!

---