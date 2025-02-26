# AWS and Azure CLI Cheatsheet

## Table of Contents
1. [Installation and Configuration](#installation-and-configuration)
2. [Object Storage (S3 & Blob Storage)](#object-storage)
3. [Compute Resources (EC2 & VMs)](#compute-resources)
4. [Kubernetes (EKS & AKS)](#kubernetes)
5. [Containers (ECR & ACR)](#containers)
6. [Serverless (Lambda & Functions)](#serverless)
7. [CI/CD (CodePipeline & Azure DevOps)](#cicd)
8. [Networking](#networking)
9. [IAM & Security](#iam-and-security)
10. [Databases](#databases)
11. [Monitoring & Logging](#monitoring-and-logging)

## Installation and Configuration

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
# Enter AWS Access Key ID, Secret Access Key, region, output format

# Using named profiles
aws configure --profile myprofile

# Switch between profiles
export AWS_PROFILE=myprofile  # Linux/macOS
$env:AWS_PROFILE="myprofile"  # Windows PowerShell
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

# Using specific subscription
az account set --subscription "subscription-id-or-name"

# Create a service principal for automation
az ad sp create-for-rbac --name "myApp" --role contributor
```

## Object Storage

### AWS S3

**List buckets:**
```bash
aws s3 ls
```

**Create bucket:**
```bash
aws s3 mb s3://my-bucket
```

**Upload a file:**
```bash
aws s3 cp file.txt s3://my-bucket/
```

**Download a file:**
```bash
aws s3 cp s3://my-bucket/file.txt ./
```

**Sync directories:**
```bash
aws s3 sync local-dir s3://my-bucket/dir/
aws s3 sync s3://my-bucket/dir/ local-dir
```

**Delete objects:**
```bash
aws s3 rm s3://my-bucket/file.txt
aws s3 rm s3://my-bucket --recursive
```

**Configure bucket policy:**
```bash
aws s3api put-bucket-policy --bucket my-bucket --policy file://policy.json
```

**Enable versioning:**
```bash
aws s3api put-bucket-versioning --bucket my-bucket --versioning-configuration Status=Enabled
```

### Azure Blob Storage

**List storage accounts:**
```bash
az storage account list
```

**Create storage account:**
```bash
az storage account create --name mystorageaccount --resource-group myResourceGroup --location eastus --sku Standard_LRS
```

**List containers:**
```bash
az storage container list --account-name mystorageaccount
```

**Create container:**
```bash
az storage container create --name mycontainer --account-name mystorageaccount
```

**Upload a file:**
```bash
az storage blob upload --container-name mycontainer --name file.txt --file file.txt --account-name mystorageaccount
```

**Download a file:**
```bash
az storage blob download --container-name mycontainer --name file.txt --file file.txt --account-name mystorageaccount
```

**Delete a blob:**
```bash
az storage blob delete --container-name mycontainer --name file.txt --account-name mystorageaccount
```

**Enable static website hosting:**
```bash
az storage blob service-properties update --account-name mystorageaccount --static-website --index-document index.html
```

## Compute Resources

### AWS EC2

**List instances:**
```bash
aws ec2 describe-instances
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"
```

**Create instance:**
```bash
aws ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --count 1 --instance-type t2.micro --key-name MyKeyPair --security-group-ids sg-1a2b3c4d
```

**Start/stop instance:**
```bash
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
```

**Terminate instance:**
```bash
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
```

**Create AMI from instance:**
```bash
aws ec2 create-image --instance-id i-1234567890abcdef0 --name "My AMI" --description "My AMI Description"
```

**Describe AMIs:**
```bash
aws ec2 describe-images --owners self
```

**Create security group:**
```bash
aws ec2 create-security-group --group-name MySG --description "My security group" --vpc-id vpc-1a2b3c4d
```

**Add rule to security group:**
```bash
aws ec2 authorize-security-group-ingress --group-id sg-1a2b3c4d --protocol tcp --port 22 --cidr 0.0.0.0/0
```

### Azure VMs

**List VMs:**
```bash
az vm list
az vm list --resource-group myResourceGroup
```

**Create VM:**
```bash
az vm create --resource-group myResourceGroup --name myVM --image UbuntuLTS --admin-username azureuser --generate-ssh-keys
```

**Start/stop VM:**
```bash
az vm start --resource-group myResourceGroup --name myVM
az vm stop --resource-group myResourceGroup --name myVM
```

**Delete VM:**
```bash
az vm delete --resource-group myResourceGroup --name myVM
```

**Resize VM:**
```bash
az vm resize --resource-group myResourceGroup --name myVM --size Standard_DS3_v2
```

**Create VM image:**
```bash
az vm deallocate --resource-group myResourceGroup --name myVM
az vm generalize --resource-group myResourceGroup --name myVM
az image create --resource-group myResourceGroup --name myImage --source myVM
```

**Create VM scale set:**
```bash
az vmss create --resource-group myResourceGroup --name myScaleSet --image UbuntuLTS --upgrade-policy-mode automatic --admin-username azureuser --generate-ssh-keys
```

## Kubernetes

### AWS EKS

**Create EKS cluster:**
```bash
aws eks create-cluster --name my-cluster --role-arn arn:aws:iam::123456789012:role/eks-cluster-role --resources-vpc-config subnetIds=subnet-abcdef,subnet-123456,securityGroupIds=sg-abcdef
```

**List clusters:**
```bash
aws eks list-clusters
```

**Update kubeconfig:**
```bash
aws eks update-kubeconfig --name my-cluster
```

**Describe cluster:**
```bash
aws eks describe-cluster --name my-cluster
```

**Create node group:**
```bash
aws eks create-nodegroup --cluster-name my-cluster --nodegroup-name my-nodes --node-role arn:aws:iam::123456789012:role/eks-node-role --subnets subnet-abcdef subnet-123456 --instance-types t3.medium --scaling-config minSize=2,maxSize=5,desiredSize=3
```

**Delete node group:**
```bash
aws eks delete-nodegroup --cluster-name my-cluster --nodegroup-name my-nodes
```

**Delete cluster:**
```bash
aws eks delete-cluster --name my-cluster
```

### Azure AKS

**Create AKS cluster:**
```bash
az aks create --resource-group myResourceGroup --name myAKSCluster --node-count 2 --enable-addons monitoring --generate-ssh-keys
```

**List clusters:**
```bash
az aks list
```

**Get credentials:**
```bash
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster
```

**Scale cluster:**
```bash
az aks scale --resource-group myResourceGroup --name myAKSCluster --node-count 3
```

**Upgrade cluster:**
```bash
az aks upgrade --resource-group myResourceGroup --name myAKSCluster --kubernetes-version 1.25.2
```

**Delete cluster:**
```bash
az aks delete --resource-group myResourceGroup --name myAKSCluster
```

**Add node pool:**
```bash
az aks nodepool add --resource-group myResourceGroup --cluster-name myAKSCluster --name mynodepool --node-count 3
```

**Scale node pool:**
```bash
az aks nodepool scale --resource-group myResourceGroup --cluster-name myAKSCluster --name mynodepool --node-count 5
```

## Containers

### AWS ECR

**Create repository:**
```bash
aws ecr create-repository --repository-name my-repo
```

**Authenticate Docker client:**
```bash
aws ecr get-login-password | docker login --username AWS --password-stdin account-id.dkr.ecr.region.amazonaws.com
```

**Tag and push image:**
```bash
docker tag my-image:latest account-id.dkr.ecr.region.amazonaws.com/my-repo:latest
docker push account-id.dkr.ecr.region.amazonaws.com/my-repo:latest
```

**List images:**
```bash
aws ecr list-images --repository-name my-repo
```

**Delete image:**
```bash
aws ecr batch-delete-image --repository-name my-repo --image-ids imageTag=latest
```

**Delete repository:**
```bash
aws ecr delete-repository --repository-name my-repo --force
```

### Azure ACR

**Create registry:**
```bash
az acr create --resource-group myResourceGroup --name myRegistry --sku Basic
```

**Authenticate Docker client:**
```bash
az acr login --name myRegistry
```

**Tag and push image:**
```bash
docker tag my-image:latest myregistry.azurecr.io/my-image:latest
docker push myregistry.azurecr.io/my-image:latest
```

**List repositories:**
```bash
az acr repository list --name myRegistry
```

**List tags:**
```bash
az acr repository show-tags --name myRegistry --repository my-image
```

**Delete image:**
```bash
az acr repository delete --name myRegistry --image my-image:latest
```

**Enable admin user:**
```bash
az acr update --name myRegistry --admin-enabled true
```

## Serverless

### AWS Lambda

**Create function:**
```bash
aws lambda create-function --function-name my-function --runtime python3.9 --role arn:aws:iam::123456789012:role/lambda-role --handler lambda_function.handler --zip-file fileb://function.zip
```

**Update function code:**
```bash
aws lambda update-function-code --function-name my-function --zip-file fileb://function.zip
```

**Invoke function:**
```bash
aws lambda invoke --function-name my-function --payload '{"key": "value"}' output.txt
```

**List functions:**
```bash
aws lambda list-functions
```

**Delete function:**
```bash
aws lambda delete-function --function-name my-function
```

**Create event source mapping:**
```bash
aws lambda create-event-source-mapping --function-name my-function --event-source-arn arn:aws:sqs:region:123456789012:my-queue --batch-size 10
```

### Azure Functions

**Create function app:**
```bash
az functionapp create --resource-group myResourceGroup --name myFunctionApp --storage-account mystorageaccount --consumption-plan-location eastus --runtime python
```

**Deploy function app:**
```bash
func azure functionapp publish myFunctionApp
```

**List function apps:**
```bash
az functionapp list
```

**Get function app settings:**
```bash
az functionapp config appsettings list --name myFunctionApp --resource-group myResourceGroup
```

**Add application setting:**
```bash
az functionapp config appsettings set --name myFunctionApp --resource-group myResourceGroup --settings "SETTING_NAME=value"
```

**Delete function app:**
```bash
az functionapp delete --name myFunctionApp --resource-group myResourceGroup
```

## CI/CD

### AWS CodePipeline

**Create pipeline:**
```bash
aws codepipeline create-pipeline --cli-input-json file://pipeline.json
```

**List pipelines:**
```bash
aws codepipeline list-pipelines
```

**Start pipeline execution:**
```bash
aws codepipeline start-pipeline-execution --name my-pipeline
```

**Get pipeline state:**
```bash
aws codepipeline get-pipeline-state --name my-pipeline
```

**Create CodeBuild project:**
```bash
aws codebuild create-project --name my-project --source type=CODECOMMIT,location=https://git-codecommit.region.amazonaws.com/v1/repos/my-repo --artifacts type=NO_ARTIFACTS --environment type=LINUX_CONTAINER,image=aws/codebuild/amazonlinux2-x86_64-standard:3.0,computeType=BUILD_GENERAL1_SMALL --service-role arn:aws:iam::123456789012:role/codebuild-role
```

**Start build:**
```bash
aws codebuild start-build --project-name my-project
```

### Azure DevOps

**Create pipeline (using Azure DevOps CLI):**
```bash
az pipelines create --name my-pipeline --repository-type tfsgit --repository my-repo --branch main --yml-path azure-pipelines.yml --organization https://dev.azure.com/myorg/ --project myproject
```

**List pipelines:**
```bash
az pipelines list --organization https://dev.azure.com/myorg/ --project myproject
```

**Run pipeline:**
```bash
az pipelines run --id 1 --organization https://dev.azure.com/myorg/ --project myproject
```

**Get pipeline runs:**
```bash
az pipelines runs list --organization https://dev.azure.com/myorg/ --project myproject
```

**Create release:**
```bash
az pipelines release create --definition-id 1 --organization https://dev.azure.com/myorg/ --project myproject
```

## Networking

### AWS VPC

**Create VPC:**
```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16
```

**Create subnet:**
```bash
aws ec2 create-subnet --vpc-id vpc-1a2b3c4d --cidr-block 10.0.1.0/24
```

**Create internet gateway:**
```bash
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --vpc-id vpc-1a2b3c4d --internet-gateway-id igw-1a2b3c4d
```

**Create route table:**
```bash
aws ec2 create-route-table --vpc-id vpc-1a2b3c4d
aws ec2 create-route --route-table-id rtb-1a2b3c4d --destination-cidr-block 0.0.0.0/0 --gateway-id igw-1a2b3c4d
```

**Associate subnet with route table:**
```bash
aws ec2 associate-route-table --subnet-id subnet-1a2b3c4d --route-table-id rtb-1a2b3c4d
```

**Create security group:**
```bash
aws ec2 create-security-group --group-name MySG --description "My security group" --vpc-id vpc-1a2b3c4d
```

### Azure Networking

**Create VNET:**
```bash
az network vnet create --resource-group myResourceGroup --name myVNet --address-prefix 10.0.0.0/16 --subnet-name mySubnet --subnet-prefix 10.0.0.0/24
```

**Create subnet:**
```bash
az network vnet subnet create --resource-group myResourceGroup --vnet-name myVNet --name mySubnet2 --address-prefix 10.0.1.0/24
```

**Create public IP:**
```bash
az network public-ip create --resource-group myResourceGroup --name myPublicIP
```

**Create network security group:**
```bash
az network nsg create --resource-group myResourceGroup --name myNSG
```

**Add security rule:**
```bash
az network nsg rule create --resource-group myResourceGroup --nsg-name myNSG --name allow-ssh --protocol tcp --priority 100 --destination-port-range 22 --access allow
```

**Associate NSG with subnet:**
```bash
az network vnet subnet update --resource-group myResourceGroup --vnet-name myVNet --name mySubnet --network-security-group myNSG
```

## IAM and Security

### AWS IAM

**Create user:**
```bash
aws iam create-user --user-name myuser
```

**Create access key:**
```bash
aws iam create-access-key --user-name myuser
```

**Create group:**
```bash
aws iam create-group --group-name mygroup
```

**Add user to group:**
```bash
aws iam add-user-to-group --user-name myuser --group-name mygroup
```

**Attach policy to user:**
```bash
aws iam attach-user-policy --user-name myuser --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

**Create role:**
```bash
aws iam create-role --role-name myrole --assume-role-policy-document file://trust-policy.json
```

**List users:**
```bash
aws iam list-users
```

**List policies:**
```bash
aws iam list-policies
aws iam list-policies --scope AWS  # AWS managed policies
aws iam list-policies --scope Local  # Customer managed policies
```

### Azure RBAC

**Create service principal:**
```bash
az ad sp create-for-rbac --name myApp
```

**Assign role:**
```bash
az role assignment create --assignee "principal-id" --role "Contributor" --resource-group myResourceGroup
```

**List role assignments:**
```bash
az role assignment list --assignee "principal-id"
```

**List custom roles:**
```bash
az role definition list --custom-role-only true
```

**Create custom role:**
```bash
az role definition create --role-definition role-definition.json
```

**List role definitions:**
```bash
az role definition list
```

## Databases

### AWS RDS

**Create DB instance:**
```bash
aws rds create-db-instance --db-instance-identifier mydb --db-instance-class db.t3.micro --engine mysql --master-username admin --master-user-password password --allocated-storage 20
```

**List DB instances:**
```bash
aws rds describe-db-instances
```

**Create snapshot:**
```bash
aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier mydb-snapshot
```

**Restore from snapshot:**
```bash
aws rds restore-db-instance-from-db-snapshot --db-instance-identifier mynewdb --db-snapshot-identifier mydb-snapshot
```

**Delete DB instance:**
```bash
aws rds delete-db-instance --db-instance-identifier mydb --skip-final-snapshot
```

### Azure Database

**Create MySQL server:**
```bash
az mysql server create --resource-group myResourceGroup --name myserver --location eastus --admin-user myadmin --admin-password password --sku-name GP_Gen5_2
```

**Create database:**
```bash
az mysql db create --resource-group myResourceGroup --server-name myserver --name mydb
```

**List databases:**
```bash
az mysql db list --resource-group myResourceGroup --server-name myserver
```

**Configure firewall rule:**
```bash
az mysql server firewall-rule create --resource-group myResourceGroup --server-name myserver --name AllowMyIP --start-ip-address 0.0.0.0 --end-ip-address 255.255.255.255
```

**Delete server:**
```bash
az mysql server delete --resource-group myResourceGroup --name myserver
```

## Monitoring and Logging

### AWS CloudWatch

**Create alarm:**
```bash
aws cloudwatch put-metric-alarm --alarm-name cpu-alarm --alarm-description "CPU usage alarm" --metric-name CPUUtilization --namespace AWS/EC2 --statistic Average --period 300 --threshold 70 --comparison-operator GreaterThanThreshold --dimensions Name=InstanceId,Value=i-1234567890abcdef0 --evaluation-periods 2 --alarm-actions arn:aws:sns:region:123456789012:my-topic
```

**Get metrics:**
```bash
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-1234567890abcdef0 --start-time 2023-01-01T00:00:00Z --end-time 2023-01-02T00:00:00Z --period 3600 --statistics Average
```

**Create dashboard:**
```bash
aws cloudwatch put-dashboard --dashboard-name my-dashboard --dashboard-body file://dashboard.json
```

**Create log group:**
```bash
aws logs create-log-group --log-group-name my-log-group
```

**Create log stream:**
```bash
aws logs create-log-stream --log-group-name my-log-group --log-stream-name my-log-stream
```

**Put log events:**
```bash
aws logs put-log-events --log-group-name my-log-group --log-stream-name my-log-stream --log-events timestamp=1619712000000,message="This is a log message"
```

### Azure Monitor

**Create metric alert:**
```bash
az monitor metrics alert create --name cpu-alert --resource-group myResourceGroup --scopes /subscriptions/sub-id/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myVM --condition "avg Percentage CPU > 70" --window-size 5m --evaluation-frequency 1m
```

**List alerts:**
```bash
az monitor metrics alert list --resource-group myResourceGroup
```

**Create log analytics workspace:**
```bash
az monitor log-analytics workspace create --resource-group myResourceGroup --workspace-name myWorkspace
```

**List log analytics workspaces:**
```bash
az monitor log-analytics workspace list
```

**Run log analytics query:**
```bash
az monitor log-analytics query --workspace myWorkspace --analytics-query "Heartbeat | summarize count() by Computer | sort by count_ desc"
```

## Common Commands and Concerns

### AWS CLI Common Commands

**Help for commands:**
```bash
aws help
aws s3 help
```

**Paging output:**
```bash
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name]' --output table
```

**Using JMESPath queries:**
```bash
aws ec2 describe-instances --query 'Reservations[*].Instances[*].{ID:InstanceId,State:State.Name,Type:InstanceType}'
```

**Working with regions:**
```bash
aws ec2 describe-regions
aws ec2 describe-availability-zones --region us-west-2
```

**Using waiters:**
```bash
aws ec2 wait instance-running --instance-ids i-1234567890abcdef0
```

**Pagination:**
```bash
aws s3api list-objects --bucket my-bucket --max-items 100 --starting-token token
```

### Azure CLI Common Commands

**Help for commands:**
```bash
az --help
az vm --help
```

**Working with JMESPath queries:**
```bash
az vm list --query "[].{Name:name,ResourceGroup:resourceGroup,Status:powerState}"
```

**Working with locations:**
```bash
az account list-locations
```

**Using interactive mode:**
```bash
az interactive
```

**Working with output formats:**
```bash
az vm list --output table
az vm list --output json
az vm list --output yaml
az vm list --output tsv
```

### Common Concerns and Best Practices

**AWS CLI:**
- Use IAM roles for EC2 instead of access keys when possible
- Store credentials securely using AWS Secrets Manager
- Use named profiles for different environments
- Set up MFA for CLI access
- Use least privilege permissions
- Use VPC endpoints for AWS services access
- Encrypt sensitive data at rest using KMS
- Enable CloudTrail for API call logging
- Use parameter store for configuration management
- Use resource tagging for cost allocation and management

**Azure CLI:**
- Use managed identities instead of service principals when possible
- Store credentials securely using Azure Key Vault
- Use role-based access control (RBAC) with least privilege
- Enable Azure Activity Logs for audit
- Use resource locks to prevent accidental deletion
- Set up conditional access policies
- Use resource tagging for cost allocation and management
- Use Azure Policy for compliance
- Use private endpoints for secure Azure service access
- Enable diagnostic settings for resource monitoring
