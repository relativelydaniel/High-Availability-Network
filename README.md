# High-Availability-Network Setup

> This documentation outlines the process of creating a high-availability network infrastructure in AWS with monitoring via DataDog and Slack integration.
>
> PENDING: Using Cloudflare, Terrafor, and Bash to create a reusable template and blueprint for multi project deployment; replicating and revamping the original Highly Available architecture and setup below
> 

# PART 1 - ORIGINAL AWS ARCHITECTURE AND TECHNICAL DOCUMENTATION

(refer to the Architecture folder for more details)

## STEP 1 - CREATE NETWORK IN AWS

### VPC Setup

Logged into AWS console and navigated to the VPC section, selecting the "VPC and more" option to create the network infrastructure. The setup included:

* **4 Subnets**: 2 private and 2 public subnets (split across availability zones)
* Most settings were left at defaults to optimize setup time

### Elastic IP & NAT Gateway

1. Allocated an Elastic IP (EIP)
2. Created a NAT Gateway in one of the public subnets using the "Zonal" option
3. Selected the allocated EIP (manual configuration)

### Route Tables

Configured routing for private subnets to enable outbound internet access through the NAT Gateway:

* For each private subnet: **Actions > Edit Routes**
* Added routes to the NAT Gateway with destination `0.0.0.0/0`

### Security Groups

Created three security groups with the following inbound rules:

| Security Group | Ports | Source |
| --- | --- | --- |
| loadbalancer-sg | 80, 443 | 0.0.0.0/0 (Anywhere) |
| public-sg | 22 | 0.0.0.0/0 |
| private-sg | 80, 22 | Other Security Groups |

### VPC Flow Logs

Enabled flow logs to capture IP traffic information:

* Selected all subnets from network creation
* Enabled metadata and EC2 tags for detailed monitoring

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

## STEP 4-6 - DATADOG + SLACK INTEGRATION

### Slack Setup

1. Logged into Slack and created a new channel
2. Set channel to Public

### DataDog Integration

1. Connected DataDog workspace to Slack:
* Navigate to **DataDog > Integrations > Slack**
* Connected workspace "DW-DD" to the created channel


2. DataDog bot was automatically invited to the channel

---

**Note**: This setup provides a robust foundation for high-availability deployments with comprehensive monitoring and alerting capabilities through DataDog and Slack integration.

### Notification Rule & Monitor Setup

1. Created a new CPU Utilization Monitor in DataDog to track instance health.


2. Configured thresholds for high CPU usage (`y > 90%` for critical alert, `70 < y <= 90%` for warning).
3. Created a Notification Rule that attaches to the CPU monitor, routing all alerts and warnings to the designated Slack channel (`@slack-alerts-channel`).


4. Configured renotification intervals with a specific escalation template to handle unresolved high-load events.



### Alert Verification

1. Triggered a stress test on an EC2 instance to simulate high CPU utilization.


2. Verified that the notification rule successfully triggered and posted the alert payload to the Slack channel.



## STEP 7 - LAUNCH TEMPLATE & AUTO SCALING GROUP SETUP

### Launch Template Creation

1. Navigated to **EC2 > Launch Templates** and created a new launch template.


2. **Instance Type**: Selected `t2.small`.


3. **Key Pair**: Selected the key pair generated during the Bastion Host creation.


4. **Network Settings**: Assigned `private-sg` to the network configuration.


5. **IAM Role**: Attached the IAM role containing EFS and DataDog permissions.


6. **User Data**: Expanded **Advanced Details** and pasted the initialization script from the GitHub repository, updated with the valid DataDog API key.



### Auto Scaling Group (ASG) Deployment

1. Navigated to **EC2 > Auto Scaling Groups** and initiated the creation of a new ASG.


2. **Template Selection**: Linked the group directly to the newly created Launch Template.


3. **VPC Subnets**: Provisioned the group exclusively across the two Private Subnets (`Private Subnet A` and `Private Subnet B`) to maintain internal security isolation.


4. **Group Size & Capacity**: Configured initial capacity parameters (Desired: 2, Min: 1, Max: 4) to ensure elastic scale and redundancy.

## STEP 8 - ROUTE 53 HOSTED ZONE SETUP

### Hosted Zone Configuration

1. Navigated to **Route 53 > Hosted zones** and created a new Public Hosted Zone
2. Copied the four assigned AWS Name Servers
3. Logged into domain registrar (Namecheap) and replaced default Name Servers with the AWS Name Servers to delegate DNS managemenr

### Alias Record Setup

1. Created a new **A Record** in the hosted zone, keeping the record name blank for root domain routing
2. Toggled **Alias** to ON
3. Routed traffic to the Application Load Balancer (ALB) endpoint
4. Verified that the domain successfully resolved to the application

## STEP 9 - HTTPS & SSL CERTIFICATE SETUP

### ACM Certificate Provisioning

1. Navigated to **AWS Certificate Manager (ACM)** and requested a public SSL certificate for the custom domain
2. Created the required CNAME DNS records directly in Route 53 to validate domain ownership
3. Monitored verification status until the certificate status updated to **Issued**

### HTTPS Listener & ALB Configuration

1. Navigated to **EC2 > Load Balancers** and selected the Application Load Balancer
2. Added a new **HTTPS (Port 443)** listener and attached the newly issued ACM SSL certificate
3. Configured rule actions to route incoming HTTPS traffic directly to the Target Group
4. Reconfigured/edited the original HTTP (Port 80) listener to redirect traffic to the HTTPS URL path
5. Tested and verified secure access via `https://probsacloud.online`
