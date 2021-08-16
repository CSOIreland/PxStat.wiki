# Creating the AWS stack for PxStat

This document outlines the creation of the AWS stack for the PxStat application. The steps are outlined on the assumption that the AWS web console will be used, however it can also form the basis of Cloud Formation scripts or PowerShell scripts.

![CSO stack](https://user-images.githubusercontent.com/46999344/129358428-a89c693c-083d-4b86-875b-720a88c37d0a.jpg)

## Create the VPC (Virtual Private Cloug)

- On the VPCs page, select the Create VPC button
- Enter a name for the VPC, e.g. `vpc-awspoc`
- Create an IPv4 CIDR block, suggested value `10.0.0.0/16`

## Create the Public Subnets

- Open the VPC page
- Select &quot;Subnets&quot; from the left hand Navigation pane
- Select the &quot;Create Subnet&quot; button
- Select the VPC you have just created
- Enter a name for the subnet (e.g. `awspoc-public-a`)
- Select the availability zone as eu-west-1a
- Enter an IPv4 CIDR block e.g. `10.0.0.0/24`
- Press Save

Repeat for the other public subnet with the following differences:

- Name: awspoc-public-a
- Availability zone: eu-west-1b
- IPv4: e.g. `10.0.134.0/24`

## Create an Internet Gateway

- Open the VPC page

- Select Internet Gateways from the left hand Navigation pane
- Give the Internet Gateway a name, e.g. `ig-vpc-awspoc`

## Attach the Internet Gateway to the VPC

- Click &quot;Actions&quot; on the Internet Gateway page
- Click &quot;Attach to VPC&quot;
- Select the VPC you just created and click Attach

## Create the Private Subnet

- Open the VPC page
- Select &quot;Subnets&quot; from the left hand Navigation pane
- Select the &quot;Create Subnet&quot; button
- Select the VPC you have just created
- Enter a name for the subnet (e.g. `awspoc-private-a`)
- Select the availability zone as `eu-west-1a`
- Enter an IPv4 CIDR block e.g. `10.0.2.0/23`
- Press Save

## Configure Route tables for subnets

- Click on Route Tables in the left hand Navigation pane
- Select the Route table shown against the VPC you have just created
- Click on the Tags tab and Manage Tags
- Rename the Route table by adding a Tag called &quot;Name&quot; and giving a value like &quot;route- awspoc-private&quot;
- Click on the Subnet Associations tab and click &quot;Edit Subnet Associations&quot;
- Select the private subnet
- You now need to create Route Tables for the public subnets
- Click on &quot;Create Route Table&quot; and select the VPC
- Give the Route table a name and select &quot;Subnet Associations&quot;
- Associate the Route table with the first public subnet
- On the Routes Tab select Edit Routes
- Click &quot;Add Route&quot; with Destination `0.0.0.0/0 `(public internet) and for Target, select &quot;Internet Gateway&quot; and the Internet Gateway you created recently. Give the Route a suitable name by creating a Name tag and value in the Tags tab.
- Repeat the above steps for the other public subnet

## Create the EC2 instances

The EC2 instances are the Windows virtual servers. You will create 2 API servers and 2 Web servers. You will also need to configure Security Groups for these servers.

For reliability, there will be one API server and one Web Server in each of two availability zones.

## Create the SERVER TIER A server

- Select EC2 in the AWS panel
- Click on Instances and &quot;Launch Instances&quot;
- Select Microsoft `Windows Server 2019 Base`
- The exact specification depends on requirements, but I suggest selecting `t2.2xlarge`
- Press Next
- For &quot;Network&quot; select the VPC you just created
- For &quot;Subnet&quot; select the &quot;A&quot; public subnet you created previously
- For &quot;Auto-assign Public IP&quot; select Enable
- Press Next
- Select the type of storage you need and press Next
- Select &quot;Add Tag&quot;, create a tag called Name and give the server a name, e.g. awspoc-api-a
- For &quot;Assign a Security Group&quot; select &quot;Create a new Security Group&quot;
- Give the Security Group a name, e.g. awspoc-api-sg. You will do some further configuration on this Security Group later on in the process.
- Press Next.
- Review the instance and if you are happy with it, press Launch. The instance will take a few minutes to set itself up.

## Create the SERVER TIER B server

- Select EC2 in the AWS panel
- Click on Instances and &quot;Launch Instances&quot;
- Select Microsoft Windows Server 2019 Base
- The exact specification depends on requirements, but I suggest selecting `t2.2xlarge`
- Press Next
- For &quot;Network&quot; select the VPC you just created
- For &quot;Subnet&quot; select the &quot;B&quot; public subnet you created previously
- For &quot;Auto-assign Public IP&quot; select Enable
- Press Next
- Select the type of storage you need and press Next
- Select &quot;Add Tag&quot;, create a tag called Name and give the server a name, e.g. `awspoc-api-b`
- For &quot;Assign a Security Group&quot; select the security group you created when creating the API A server
- Press Next.
- Review the instance and if you are happy with it, press Launch. The instance will take a few minutes to set itself up.

## Create the CLIENT TIER A server

- Select EC2 in the AWS panel
- Click on Instances and &quot;Launch Instances&quot;
- Select `Microsoft Windows Server 2019 Base`
- The exact specification depends on requirements, but I suggest selecting t2.2xlarge
- Press Next
- For &quot;Network&quot; select the VPC you just created
- For &quot;Subnet&quot; select the &quot;A&quot; public subnet you created previously
- For &quot;Auto-assign Public IP&quot; select Enable
- Press Next
- Select the type of storage you need and press Next
- Select &quot;Add Tag&quot;, create a tag called Name and give the server a name, e.g. awspoc-web-a
- For &quot;Assign a Security Group&quot; select &quot;Create a new Security Group&quot;
- Give the Security Group a name, e.g. `awspoc-web-sg`. You will do some further configuration on this Security Group later on in the process.
- Press Next.
- Review the instance and if you are happy with it, press Launch. The instance will take a few minutes to set itself up.

## Create the CLIENT TIER B server

- Select EC2 in the AWS panel
- Click on Instances and &quot;Launch Instances&quot;
- Select `Microsoft Windows Server 2019 Base`
- The exact specification depends on requirements, but I suggest selecting `t2.2xlarge`
- Press Next
- For &quot;Network&quot; select the VPC you just created
- For &quot;Subnet&quot; select the &quot;B&quot; public subnet you created previously
- For &quot;Auto-assign Public IP&quot; select Enable
- Press Next
- Select the type of storage you need and press Next
- Select &quot;Add Tag&quot;, create a tag called Name and give the server a name, e.g. `awspoc-web-b`
- For &quot;Assign a Security Group&quot; select the security group you created when creating the WEB A server
- Press Next.
- Review the instance and if you are happy with it, press Launch. The instance will take a few minutes to set itself up.

##

## Connecting to the EC2 instances

- You will connect to your EC2 instances using RDP (Remote Desktop). The security groups you used when creating the instances are by default configured to accept RDP traffic from the public internet.
- An Administrator account and password are created automatically. The password is encrypted using a public/private key pair. To get your key pair, you will need to set it up in AWS.
- Go to the EC2 page and select &quot;Key Pairs&quot; under &quot;Network and Security&quot;
- Select &quot;Create Key Pair&quot;
- Select the &quot;.pem&quot; (OpenSSH) option
- Give the key pair a name
- Select &quot;Create Key Pair&quot;
- The key pair you created will be automatically downloaded by your browser. Save it to a safe place.
- You may use this key for all your EC2 instances, so you do not have to repeat this for each instance.
- To connect, select the EC2 instance and press the Connect button
- Select the RDP Client tab
- Select Download RDP file. This will download to your browser. Save the file to a safe place.
- Select &quot;Get Password&quot;.
- Browse to where you have stored the key pair on your PC
- Select &quot;Decrypt Password&quot;. Your Administrator password will be displayed on the screen.

## Windows Setup

Once you have access to the EC2 instance, login via RDP. You will need to change some settings and features as follows:

- Change the location and culture to your own
- Under &quot;Server Manager&quot; and &quot;Local Server&quot;, switch off &quot;IE enhanced security configuration&quot;
- Import Chrome and set it as the default browser
- Under &quot;Control Panel&quot;, &quot;Programs&quot; select &quot;Turn Windows Features On and Off&quot;
- Select &quot;Next&quot; until you see &quot;Web Server&quot; as an option on a list. Use this to enable IIS on the server.

You may wish to investigate scripting these changes in Powershell. A Powershell script may be included in a Cloud Formation Json Script.

## Create the Database

We are creating a SQL Server database. This will not run directly on a server, rather it will exist as a stand-alone database. In AWS, this service is called RDS.

- Select RDS in the AWS control panel
- Select &quot;Create Database&quot;
- Select Microsoft SQL Server
- Select the required edition
- Give the database a name
- Select a username and password for the admin account
- If you have selected the Standard Edition or the Enterprise Edition, you may also select whether this is a DEV or Production environment
- Select your Multi-AZ, storage and auto-scaling requirements
- Under VPC, select the VPC you created earlier
- For Public Access, select &quot;No&quot;
- For Security Group, select to create a new Security Group. You will configure this further later. Give the security group a name.
- Open the &quot;Additional Configuration&quot; and select your preferred options. I would suggest that you check &quot;Enable Deletion Protection&quot;.
- Select &quot;Create Database&quot;. This will take a few minutes to complete.

## Create the Load Balancers

There will be no direct http or https access to the EC2 instances from the internet. There will instead be https access to two Load Balancers (one for API, the other for WEB). Traffic will be routed as http from the Load Balancers to the servers on a round robin basis.

You will need a certificate to enable https on the load balancers.

## Request a Certificate

- Select Certificate Manager in the AWS Services panel
- Select Request a Certificate
- Select &quot;Request a Public Certificate&quot;
- Press &quot;Request a Certificate&quot;
- Add the domain and press &quot;Next&quot;
- Select DNS validation and press &quot;Next&quot;
- Add a name tag and press &quot;Next&quot;
- Press &quot;Confirm and Request&quot;
- When the Certificate is ready, the status will change to &quot;Issued&quot; on the Certificates page

## Create the SERVER TIER Load Balancer

- Open the EC2 page
- Select &quot;Load Balancers&quot; in the Navigation page on the left
- Select &quot;Application Load Balancer&quot;
- Select a name for the load balancer, e.g. `lb-awspoc-api`
- Select &quot;internet facing&quot; for the Scheme
- Select address type IPv4
- Change the listener to HTTPS
- Select the VPC your created earlier
- Check the availability zones where you created the public subnets, i.e. eu-west-1a and eu-west-1b and select &quot;Next&quot;
- Select &quot;Choose a certificate from ACM&quot;
- Select the certificate from the drop down list
- Select Security Policy ELBSecurityPolicy-2016-08 and press &quot;Next&quot;
- Select to create a new Security Group for the load balancer
- Add an inbound rule to accept traffic from `0.0.0.0/0 `(pubic internet) using https
- Give a name to the security group and press &quot;Next&quot;
- Select &quot;New Target Group&quot;
- Select Target Type &quot;Instance&quot;, Protocol Type HTTP1 and press &quot;Next&quot;
- Select the two API instances and add them to the target group
- Press Review and Create

## Create the CLIENT TIER Load Balancer

- Open the EC2 page
- Select &quot;Load Balancers&quot; in the Navigation page on the left
- Select &quot;Application Load Balancer&quot;
- Select a name for the load balancer, e.g. `lb-awspoc-web`
- Select &quot;internet facing&quot; for the Scheme
- Select address type IPv4
- Change the listener to HTTPS
- Select the VPC your created earlier
- Check the availability zones where you created the public subnets, i.e. `eu-west-1a` and `eu-west-1b `and select &quot;Next&quot;
- Select &quot;Choose a certificate from ACM&quot;
- Select the certificate from the drop down list
- Select Security Policy `ELBSecurityPolicy-2016-08 `and press &quot;Next&quot;
- Select to create a new Security Group for the load balancer
- Add an inbound rule to accept traffic from `0.0.0.0/0` (pubic internet) using https
- Give a name to the security group and press &quot;Next&quot;
- Select &quot;New Target Group&quot;
- Select Target Type &quot;Instance&quot;, Protocol Type HTTP1 and press &quot;Next&quot;
- Select the two WEB instances and add them to the target group
- Press Review and Create

## Configure the Security Groups

The Security Groups are the rules that allow traffic to pass between the various entities.

### Database Security Group

The database should allow access only to the API servers. This is done by adding MSSQL access from the API server security group as an inbound rule

- Open the EC2 page
- Select Security Groups from the Navigation page on the left
- Select the Database security group
- Add an inbound rule: port 443, MSSQL, source [api security group]

### API Security Group

The API security group should only allow access on RDS from the public internet and http from the API load balancer.

- Open the EC2 page
- Select Security Groups from the Navigation page on the left
- Select the API load balancer security group
- Add an inbound rule: port 80, TCP, source [api load balancer security group]
- Add an inbound rule (if it doesn&#39;t exist already) : port 3389, RDP, source public internet (0.0.0.0/0)

### WEB Security Group

The WEB security group should only allow access on RDS from the public internet and http from the WEB load balancer.

- Open the EC2 page
- Select Security Groups from the Navigation page on the left
- Select the API load balancer security group
- Add an inbound rule: port 80, TCP, source [web load balancer security group]
- Add an inbound rule (if it doesn&#39;t exist already) : port 3389, RDP, source public internet (0.0.0.0/0)

## AWS Directory Service

An Active Directory Service can be used to:

- Control access to EC2 instances
- Enable file shares
- Connect the AWS Active Directory to a corporate AD on a federated basis

## Creating an AWS AD service

- On the Services panel choose &quot;Directory Service&quot;
- Select &quot;Set up Directory&quot;
- Select &quot;AWS Managed Microsoft AD&quot; and press Next
- Select whether you need the Standard or Enterprise Edition
- Enter a domain name for the Directory, see note – it doesn&#39;t have to be publicly resolvable
- Enter matching passwords and press Next
- Select the VPC that you create earlier
- Select the two public subnets that you created earlier
- Press &quot;Next&quot; and &quot;Create Directory&quot;
- AWS can take some time to fully set up a Directory – up to 40 minutes

## FSx Shared Drive

A shared drive can be useful in a load-balanced network, ensuring that applications need only be deployed in one place. For an FSx you also need:

- A Directory Service
- A Security group to allow access from the EC2 instances to the share

## Create the Security Group for FXs

- Open the EC2 panel
- On the left hand navigation page, select Security Groups
- Select Create Security Group and press Next
- Select the VPC you added earlier
- Give a name and a description to the Security Group
- AWS recommend giving access according to the following rules:

![FsxPorts](https://user-images.githubusercontent.com/46999344/129358624-8a505a5d-5f25-43b8-8977-14e520701999.jpg)

| Protocol | Ports | Role |
| --- | --- | --- |
| TCP/UDP | 53 | Domain Name System (DNS) |
| --- | --- | --- |
| TCP/UDP | 88 | Kerberos authentication |
| TCP/UDP | 464 | Change/Set password |
| TCP/UDP | 389 | Lightweight Directory Access Protocol (LDAP) |
| UDP | 123 | Network Time Protocol (NTP) |
| TCP | 135 | Distributed Computing Environment / End Point Mapper (DCE / EPMAP) |
| TCP | 445 | Directory Services SMB file sharing |
| TCP | 636 | Lightweight Directory Access Protocol over TLS/SSL (LDAPS) |
| TCP | 3268 | Microsoft Global Catalog |
| TCP | 3269 | Microsoft Global Catalog over SSL |
| TCP | 5985 | WinRM 2.0 (Microsoft Windows Remote Management) |
| TCP | 9389 | Microsoft AD DS Web Services, PowerShell |
| TCP | 49152 - 65535 | Ephemeral ports for RPC |

- Also, ensure that you give inbound access to the API and WEB security groups that you created earlier
- Select &quot;Create Security Group&quot;

##

## Creating an FSx Shared Drive

- Select FSx from the AWS panel
- Select &quot;Create File System&quot;
- Select &quot;Amazon FSx for Windows File Server&quot; and press Next
- Select the VPC you created earlier
- Select the Security Group for FSx that you just created
- Select &quot;AWS Managed Microsoft Active Directory&quot;
- Select the AD that you just created
- Enter the required storage capacity
- Select &quot;Create File System&quot;. This might take some time – up to 40 minutes.

## Attach the FSx shared drive to an EC2 instance

- On the FSx page, select the drive
- Press the Attach button
- AWS will list a set of instructions to be followed using the command window of each instance.

You may wish to investigate scripting the details of attachment in Windows via Powershell. A Powershell script may be included in a Cloud Formation Json Script.

## Deployment of PxStat

Deployment of the PxStat client, APIs and database will be mostly similar to where a conventional stack is used but with the following differences:

- Different PowerShell scripts are required for creating and updating the database. These don&#39;t work directly on the database, rather they create SQL scripts that achieve the same objective. Please see the installation wiki for details
- A different version of the database.sql file is needed. Again, see the installation wiki for details.