# High-Availability-Network Setup

This documentation outlines the process of creating a high-availability network infrastructure in AWS with monitoring via DataDog and Slack integration.

## STEP 1 - CREATE NETWORK IN AWS

### VPC Setup
Logged into AWS console and navigated to the VPC section, selecting the "VPC and more" option to create the network infrastructure. The setup included:
- **4 Subnets**: 2 private and 2 public subnets (split across availability zones)
- Most settings were left at defaults to optimize setup time

### Elastic IP & NAT Gateway
1. Allocated an Elastic IP (EIP)
2. Created a NAT Gateway in one of the public subnets using the "Zonal" option
3. Selected the allocated EIP (manual configuration)

### Route Tables
Configured routing for private subnets to enable outbound internet access through the NAT Gateway:
- For each private subnet: **Actions > Edit Routes**
- Added routes to the NAT Gateway with destination `0.0.0.0/0`

### Security Groups
Created three security groups with the following inbound rules:

| Security Group | Ports | Source |
|---|---|---|
| loadbalancer-sg | 80, 443 | 0.0.0.0/0 (Anywhere) |
| public-sg | 22 | 0.0.0.0/0 |
| private-sg | 80, 22 | Other Security Groups |

### VPC Flow Logs
Enabled flow logs to capture IP traffic information:
- Selected all subnets from network creation
- Enabled metadata and EC2 tags for detailed monitoring

### Elastic File System (EFS)
1. Launched EFS instance and configured to the VPC
2. Customized mount targets across availability zones
3. Deselected default security groups and aligned them with subnet IDs
4. Configured File System Policy based on client scenario requirements
5. Set up access points with default required settings
6. Added port 2049 (NFS) traffic rule to private-sg and public-sg

## STEP 2 - DATADOG

1. Created a DataDog account with Gmail credentials
2. Connected AWS to DataDog via native CloudFormation integration
3. Reviewed the deployment timeline and architecture overview
4. Installed the DataDog agent by copying the installation command from the provided prompt

## STEP 3 - EC2 INSTANCES + BASTION

### Instance Launch
1. Navigated to EC2 section and launched a new instance
2. **AMI**: Ubuntu (default Amazon Machine Image)
3. **Instance Type**: t3.small (equivalent to t2)
4. **Security Group**: Selected public security group
5. **Subnet**: Pre-configured
6. **SSH Key Pair**: Created new key pair for separation of concerns
7. **Storage**: 8 GiB (default) + EFS as file system

### Configuration
1. Added initialization script in **Advanced Details**
2. Edited text to replace placeholder values
3. Launched instance
4. Recreated EFS and remounted script multiple times as needed

## STEP 4 - SLACK INTEGRATION

### Slack Setup
1. Logged into Slack and created a new channel
2. Set channel to Public

### DataDog Integration
1. Connected DataDog workspace to Slack:
   - Navigate to **DataDog > Integrations > Slack**
   - Connected workspace "DW-DD" to the created channel
2. DataDog bot was automatically invited to the channel

---

**Note**: This setup provides a robust foundation for high-availability deployments with comprehensive monitoring and alerting capabilities through DataDog and Slack integration.

