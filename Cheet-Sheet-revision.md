# AWS and Azure CLI Cheatsheet (Expert Edition)

## Table of Contents
1. [Installation and Configuration](#installation-and-configuration)
2. [Object Storage (S3 & Blob Storage)](#object-storage)
3. [Compute Resources (EC2 & VMs)](#compute-resources)
4. [Kubernetes (EKS & AKS)](#kubernetes)
5. [Containers (ECR & ACR)](#containers)
6. [Serverless (Lambda & Functions)](#serverless)
7. [CI/CD (CodePipeline & Azure DevOps)](#cicd)
8. [Networking & Hybrid Connectivity](#networking-and-hybrid-connectivity)
9. [IAM, Security & Compliance](#iam-security-and-compliance)
10. [Databases & Database Migration](#databases-and-database-migration)
11. [Messaging & Event Streaming](#messaging-and-event-streaming)
12. [Content Delivery & Edge Computing](#content-delivery-and-edge-computing)
13. [Analytics & Big Data](#analytics-and-big-data)
14. [Infrastructure as Code & Automation](#infrastructure-as-code-and-automation)
15. [Cost Management & Billing](#cost-management-and-billing)
16. [Monitoring & Logging](#monitoring-and-logging)
17. [AI & Machine Learning](#ai-and-machine-learning)
18. [Disaster Recovery & Backup](#disaster-recovery-and-backup)
19. [Multi-Cloud Management](#multi-cloud-management)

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

## Networking and Hybrid Connectivity

### AWS VPC

**Create VPC:**
```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16
```

**Create subnet:**
```bash
aws ec2 create-subnet --vpc-id vpc-1a2b3c4d --cidr-block 10.0.1.0/24 --availability-zone us-east-1a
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

**Create NAT Gateway:**
```bash
aws ec2 create-nat-gateway --subnet-id subnet-1a2b3c4d --allocation-id eipalloc-1a2b3c4d
```

**Create VPC Endpoints:**
```bash
aws ec2 create-vpc-endpoint --vpc-id vpc-1a2b3c4d --service-name com.amazonaws.us-east-1.s3 --route-table-ids rtb-1a2b3c4d
```

**Create Transit Gateway:**
```bash
aws ec2 create-transit-gateway
aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id tgw-1a2b3c4d --vpc-id vpc-1a2b3c4d --subnet-ids subnet-1a2b3c4d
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
az network public-ip create --resource-group myResourceGroup --name myPublicIP --sku Standard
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

**Create Application Gateway:**
```bash
az network application-gateway create --name myAppGateway --resource-group myResourceGroup --vnet-name myVNet --subnet mySubnet
```

**Create Virtual Network Peering:**
```bash
az network vnet peering create --name myPeering --resource-group myResourceGroup --vnet-name myVNet1 --remote-vnet myVNet2 --allow-vnet-access
```

### Hybrid Connectivity

**AWS Direct Connect:**
```bash
aws directconnect create-connection --location "EqDC2" --bandwidth "1Gbps" --connection-name "My-Connection"
aws directconnect create-private-virtual-interface --connection-id dxcon-1a2b3c4d --new-private-virtual-interface virtualInterfaceName=myVirtualInterface,vlan=101,asn=65000,authKey=myAuthKey,amazonAddress=169.254.0.1/30,customerAddress=169.254.0.2/30,virtualGatewayId=vgw-1a2b3c4d
```

**AWS Site-to-Site VPN:**
```bash
aws ec2 create-vpn-gateway --type ipsec.1
aws ec2 attach-vpn-gateway --vpn-gateway-id vgw-1a2b3c4d --vpc-id vpc-1a2b3c4d
aws ec2 create-customer-gateway --type ipsec.1 --public-ip 203.0.113.1 --bgp-asn 65000
aws ec2 create-vpn-connection --type ipsec.1 --customer-gateway-id cgw-1a2b3c4d --vpn-gateway-id vgw-1a2b3c4d
```

**Azure ExpressRoute:**
```bash
az network express-route create --name myExpressRoute --resource-group myResourceGroup --location eastus --bandwidth 50 --provider "Equinix" --peering-location "Washington DC" --circuit-name "Washington-CircuitName"
```

**Azure VPN Gateway:**
```bash
az network vnet-gateway create --name myVnetGateway --resource-group myResourceGroup --vnet myVNet --public-ip-address myGatewayIP --sku VpnGw1
az network local-gateway create --name myLocalGateway --resource-group myResourceGroup --gateway-ip-address 203.0.113.1 --local-address-prefixes 10.0.0.0/24
az network vpn-connection create --name myVpnConnection --resource-group myResourceGroup --vnet-gateway1 myVnetGateway --local-gateway2 myLocalGateway --shared-key "mySharedKey"
```

## IAM, Security and Compliance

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

**Manage MFA:**
```bash
aws iam enable-mfa-device --user-name myuser --serial-number arn:aws:iam::123456789012:mfa/myuser --authentication-code1 123456 --authentication-code2 789012
aws iam list-mfa-devices --user-name myuser
aws iam deactivate-mfa-device --user-name myuser --serial-number arn:aws:iam::123456789012:mfa/myuser
```

**Generate credential report:**
```bash
aws iam generate-credential-report
aws iam get-credential-report
```

**Create SAML provider:**
```bash
aws iam create-saml-provider --saml-metadata-document file://saml-metadata.xml --name MySAMLProvider
```

### AWS KMS and Secrets

**Create KMS key:**
```bash
aws kms create-key --description "My KMS key"
```

**Create secret in Secrets Manager:**
```bash
aws secretsmanager create-secret --name MySecret --secret-string '{"username":"admin","password":"password123"}'
```

**Retrieve secret:**
```bash
aws secretsmanager get-secret-value --secret-id MySecret
```

### AWS Shield and WAF

**List AWS Shield protections:**
```bash
aws shield list-protections
```

**Create WAF rule:**
```bash
aws wafv2 create-web-acl --name myWebACL --scope REGIONAL --default-action Block={} --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=myWebACLMetric
```

### AWS Config and Security Hub

**Describe AWS Config rules:**
```bash
aws configservice describe-config-rules
```

**Get Security Hub findings:**
```bash
aws securityhub get-findings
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

### Azure Key Vault and Security

**Create Key Vault:**
```bash
az keyvault create --name myKeyVault --resource-group myResourceGroup --location eastus
```

**Add secret to Key Vault:**
```bash
az keyvault secret set --vault-name myKeyVault --name mySecret --value "secretValue"
```

**Retrieve secret:**
```bash
az keyvault secret show --vault-name myKeyVault --name mySecret
```

**Create managed identity:**
```bash
az identity create --name myManagedIdentity --resource-group myResourceGroup
```

### Azure Policy and Security Center

**Create policy assignment:**
```bash
az policy assignment create --name myPolicyAssignment --policy "policy-definition-id" --scope "/subscriptions/subscription-id"
```

**Get Security Center recommendations:**
```bash
az security assessment list
```

### Compliance

**AWS Artifact (compliance reports):**
```bash
# No direct CLI, access via AWS Management Console
```

**AWS Organizations policy:**
```bash
aws organizations create-policy --content file://service-control-policy.json --name "MyPolicy" --type SERVICE_CONTROL_POLICY
aws organizations attach-policy --policy-id p-12345678 --target-id ou-1a2b-1234567890
```

**Azure Policy Initiatives:**
```bash
az policy set-definition create --name myPolicySet --definitions @policy-set.json
```

**Azure Compliance Management:**
```bash
az policy state summarize --resource-group myResourceGroup
```

## Databases and Database Migration

### AWS RDS

**Create DB instance:**
```bash
aws rds create-db-instance --db-instance-identifier mydb --db-instance-class db.t3.micro --engine mysql --master-username admin --master-user-password password --allocated-storage 20 --backup-retention-period 7 --multi-az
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

**Create read replica:**
```bash
aws rds create-db-instance-read-replica --db-instance-identifier mydb-replica --source-db-instance-identifier mydb
```

**Modify DB instance:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --backup-retention-period 14 --apply-immediately
```

**Create DB parameter group:**
```bash
aws rds create-db-parameter-group --db-parameter-group-name myparamgroup --db-parameter-group-family mysql8.0 --description "My parameter group"
```

**Delete DB instance:**
```bash
aws rds delete-db-instance --db-instance-identifier mydb --skip-final-snapshot
```

### AWS DynamoDB

**Create table:**
```bash
aws dynamodb create-table --table-name MyTable --attribute-definitions AttributeName=ID,AttributeType=S --key-schema AttributeName=ID,KeyType=HASH --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

**Put item:**
```bash
aws dynamodb put-item --table-name MyTable --item '{"ID": {"S": "1"}, "Name": {"S": "Item1"}}'
```

**Get item:**
```bash
aws dynamodb get-item --table-name MyTable --key '{"ID": {"S": "1"}}'
```

**Query:**
```bash
aws dynamodb query --table-name MyTable --key-condition-expression "ID = :id" --expression-attribute-values '{":id": {"S": "1"}}'
```

**Update table:**
```bash
aws dynamodb update-table --table-name MyTable --provisioned-throughput ReadCapacityUnits=10,WriteCapacityUnits=10
```

### AWS ElastiCache

**Create Redis cluster:**
```bash
aws elasticache create-cache-cluster --cache-cluster-id myredis --cache-node-type cache.t3.micro --engine redis --num-cache-nodes 1
```

### AWS DocumentDB (MongoDB Compatible)

**Create cluster:**
```bash
aws docdb create-db-cluster --db-cluster-identifier mydocdb --engine docdb --master-username admin --master-user-password password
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

**Create replica:**
```bash
az mysql server replica create --name myserverreplica --source-server myserver --resource-group myResourceGroup
```

**Delete server:**
```bash
az mysql server delete --resource-group myResourceGroup --name myserver
```

### Azure Cosmos DB

**Create account:**
```bash
az cosmosdb create --name mycosmosdb --resource-group myResourceGroup --kind MongoDB
```

**Create database:**
```bash
az cosmosdb mongodb database create --account-name mycosmosdb --name mydb --resource-group myResourceGroup
```

**Create collection:**
```bash
az cosmosdb mongodb collection create --account-name mycosmosdb --database-name mydb --name mycollection --resource-group myResourceGroup --shard id
```

### Azure Cache for Redis

**Create Redis cache:**
```bash
az redis create --name myredis --resource-group myResourceGroup --location eastus --sku Basic --vm-size C0
```

### Database Migration

**AWS Database Migration Service (DMS):**
```bash
# Create replication instance
aws dms create-replication-instance --replication-instance-identifier my-replication-instance --replication-instance-class dms.t3.medium --allocated-storage 50

# Create source endpoint
aws dms create-endpoint --endpoint-identifier source-endpoint --endpoint-type source --engine-name mysql --username admin --password password --server-name source-db.example.com --port 3306 --database-name mydb

# Create target endpoint
aws dms create-endpoint --endpoint-identifier target-endpoint --endpoint-type target --engine-name mysql --username admin --password password --server-name target-db.example.com --port 3306 --database-name mydb

# Create replication task
aws dms create-replication-task --replication-task-identifier my-task --source-endpoint-arn arn:aws:dms:region:account:endpoint/source-endpoint --target-endpoint-arn arn:aws:dms:region:account:endpoint/target-endpoint --replication-instance-arn arn:aws:dms:region:account:rep:my-replication-instance --migration-type full-load --table-mappings file://table-mappings.json

# Start replication task
aws dms start-replication-task --replication-task-arn arn:aws:dms:region:account:task/my-task --start-replication-task-type start-replication
```

**Azure Database Migration Service:**
```bash
# Create Migration Service
az dms create --name myDMS --resource-group myResourceGroup --location eastus --sku-name Premium_4vCores

# Create Project
az dms project create --name myProject --resource-group myResourceGroup --service-name myDMS --source-platform SQL --target-platform SQLDB

# Start Migration
az dms task create --name myTask --project-name myProject --resource-group myResourceGroup --service-name myDMS --source-connection-json file://source.json --target-connection-json file://target.json --database-options-json file://options.json
```

## Messaging & Event Streaming

Here's the Messaging & Event Streaming section for the cloud CLI cheatsheet:

## Messaging and Event Streaming

### AWS SQS

**Create queue:**
```bash
aws sqs create-queue --queue-name myQueue
aws sqs create-queue --queue-name myFifoQueue.fifo --attributes FifoQueue=true,ContentBasedDeduplication=true
```

**Send message:**
```bash
aws sqs send-message --queue-url https://sqs.region.amazonaws.com/123456789012/myQueue --message-body "Hello World"
```

**Receive message:**
```bash
aws sqs receive-message --queue-url https://sqs.region.amazonaws.com/123456789012/myQueue
```

**Delete message:**
```bash
aws sqs delete-message --queue-url https://sqs.region.amazonaws.com/123456789012/myQueue --receipt-handle AQEB...
```

**Delete queue:**
```bash
aws sqs delete-queue --queue-url https://sqs.region.amazonaws.com/123456789012/myQueue
```

### AWS SNS

**Create topic:**
```bash
aws sns create-topic --name myTopic
```

**Subscribe to topic:**
```bash
aws sns subscribe --topic-arn arn:aws:sns:region:123456789012:myTopic --protocol email --notification-endpoint user@example.com
```

**Publish to topic:**
```bash
aws sns publish --topic-arn arn:aws:sns:region:123456789012:myTopic --message "Hello World"
```

**List subscriptions:**
```bash
aws sns list-subscriptions-by-topic --topic-arn arn:aws:sns:region:123456789012:myTopic
```

**Delete topic:**
```bash
aws sns delete-topic --topic-arn arn:aws:sns:region:123456789012:myTopic
```

### AWS Kinesis

**Create data stream:**
```bash
aws kinesis create-stream --stream-name myStream --shard-count 1
```

**Put record:**
```bash
aws kinesis put-record --stream-name myStream --partition-key 123 --data "Hello World"
```

**Get records:**
```bash
aws kinesis get-shard-iterator --stream-name myStream --shard-id shardId-000000000000 --shard-iterator-type TRIM_HORIZON
aws kinesis get-records --shard-iterator AAA...
```

**Create delivery stream (Kinesis Firehose):**
```bash
aws firehose create-delivery-stream --delivery-stream-name myDeliveryStream --s3-destination-configuration RoleARN=arn:aws:iam::123456789012:role/firehose-role,BucketARN=arn:aws:s3:::my-bucket,Prefix=logs/
```

### AWS EventBridge (CloudWatch Events)

**Create rule:**
```bash
aws events put-rule --name myRule --schedule-expression "rate(5 minutes)"
```

**Add target:**
```bash
aws events put-targets --rule myRule --targets "Id"="1","Arn"="arn:aws:lambda:region:123456789012:function:myFunction"
```

### Azure Service Bus

**Create namespace:**
```bash
az servicebus namespace create --name myNamespace --resource-group myResourceGroup --location eastus --sku Standard
```

**Create queue:**
```bash
az servicebus queue create --name myQueue --namespace-name myNamespace --resource-group myResourceGroup
```

**Create topic:**
```bash
az servicebus topic create --name myTopic --namespace-name myNamespace --resource-group myResourceGroup
```

**Create subscription:**
```bash
az servicebus topic subscription create --name mySubscription --topic-name myTopic --namespace-name myNamespace --resource-group myResourceGroup
```

**Get connection string:**
```bash
az servicebus namespace authorization-rule keys list --name RootManageSharedAccessKey --namespace-name myNamespace --resource-group myResourceGroup
```

### Azure Event Hub

**Create namespace:**
```bash
az eventhubs namespace create --name myNamespace --resource-group myResourceGroup --location eastus --sku Standard
```

**Create event hub:**
```bash
az eventhubs eventhub create --name myEventHub --namespace-name myNamespace --resource-group myResourceGroup --partition-count 2
```

**Create consumer group:**
```bash
az eventhubs eventhub consumer-group create --eventhub-name myEventHub --namespace-name myNamespace --resource-group myResourceGroup --name myConsumerGroup
```

**Get connection string:**
```bash
az eventhubs namespace authorization-rule keys list --name RootManageSharedAccessKey --namespace-name myNamespace --resource-group myResourceGroup
```

### Azure Event Grid

**Create topic:**
```bash
az eventgrid topic create --name myTopic --resource-group myResourceGroup --location eastus
```

**Create subscription:**
```bash
az eventgrid event-subscription create --name mySubscription --source-resource-id /subscriptions/subscription-id/resourceGroups/myResourceGroup/providers/Microsoft.EventGrid/topics/myTopic --endpoint https://webhook.example.com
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

**Create composite alarm:**
```bash
aws cloudwatch put-composite-alarm --alarm-name composite-cpu-memory --alarm-rule "ALARM(cpu-alarm) AND ALARM(memory-alarm)" --alarm-description "Composite alarm for CPU and memory"
```

**Create anomaly detection alarm:**
```bash
aws cloudwatch put-metric-alarm --alarm-name anomaly-detection-alarm --metric-name CPUUtilization --namespace AWS/EC2 --statistic Average --period 300 --threshold 70 --comparison-operator GreaterThanUpperThreshold --threshold-metric-id ad1 --evaluation-periods 2 --metrics '[{"Id":"m1","MetricStat":{"Metric":{"Namespace":"AWS/EC2","MetricName":"CPUUtilization","Dimensions":[{"Name":"InstanceId","Value":"i-1234567890abcdef0"}]},"Period":300,"Stat":"Average"}}]' --alarm-actions arn:aws:sns:region:123456789012:my-topic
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

**Create subscription filter:**
```bash
aws logs put-subscription-filter --log-group-name my-log-group --filter-name my-filter --filter-pattern "ERROR" --destination-arn arn:aws:lambda:region:account-id:function:my-function
```

**Create metric filter:**
```bash
aws logs put-metric-filter --log-group-name my-log-group --filter-name my-filter --filter-pattern "ERROR" --metric-transformations metricName=ErrorCount,metricNamespace=MyApp,metricValue=1
```

### AWS X-Ray

**Create sampling rule:**
```bash
aws xray create-sampling-rule --sampling-rule file://sampling-rule.json
```

**Get traces:**
```bash
aws xray batch-get-traces --trace-ids 1-58406520-a006649127e371903a2de979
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

**Create action group:**
```bash
az monitor action-group create --name myActionGroup --resource-group myResourceGroup --short-name myGroup --email-receiver name=admin email=admin@example.com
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

**Create diagnostic setting:**
```bash
az monitor diagnostic-settings create --name myDiagnosticSetting --resource /subscriptions/sub-id/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myVM --workspace myWorkspace --logs "[{\"category\":\"VMProtectionAlerts\",\"enabled\":true}]" --metrics "[{\"category\":\"AllMetrics\",\"enabled\":true}]"
```

### Azure Application Insights

**Create application insights:**
```bash
az monitor app-insights component create --app myAppInsights --location eastus --resource-group myResourceGroup --application-type web
```

**Get application insights key:**
```bash
az monitor app-insights component show --app myAppInsights --resource-group myResourceGroup --query instrumentationKey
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