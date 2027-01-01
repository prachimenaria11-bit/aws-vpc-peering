# AWS VPC Peering Project – EWB Cloud Labs

### Secure Private Connectivity Between Isolated AWS Virtual Private Clouds

[![AWS](https://img.shields.io/badge/AWS-Solutions%20Architect-FF9900?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.5+-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![CloudFormation](https://img.shields.io/badge/CloudFormation-Ready-FF4F8B?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/cloudformation/)
[![Networking](https://img.shields.io/badge/Focus-AWS%20Networking-blue)](https://aws.amazon.com/vpc/)
[![Infrastructure as Code](https://img.shields.io/badge/Infrastructure-as%20Code-informational)](https://developer.hashicorp.com/terraform)

A practical AWS cloud infrastructure project demonstrating private communication between two isolated Virtual Private Clouds (VPCs) using VPC Peering, Infrastructure as Code, automated deployment, and secure bastion-based SSH access.

> **Project Workbook:** Project 01 / October 2026  
> **Course Track:** AWS Certified Solutions Architect Associate  
> **Cloud Region:** Asia Pacific (Mumbai) – `ap-south-1`  
> **Mission:** Connect two VPCs, prove private connectivity, and demonstrate asymmetric routing, security group statefulness, and secure SSH administration.

---

## 📌 1. Project Overview

This project focuses on establishing private network connectivity between two independent AWS Virtual Private Clouds using a VPC Peering Connection.

The objective is to enable secure communication between EC2 instances located in different VPCs without exposing private application instances directly to the public internet.

The infrastructure supports three deployment approaches:

- **Terraform:** Infrastructure as Code (IaC).
- **AWS CloudFormation:** Template-based infrastructure provisioning.
- **AWS CLI:** Automated deployment and cleanup using Bash and PowerShell.

The project also implements bastion-based SSH access using OpenSSH ProxyJump, allowing an administrator to connect to private EC2 instances through a controlled entry point.

### 🎯 Project Objectives

- Establish private connectivity between two isolated AWS VPCs.
- Configure VPC Peering and bidirectional route-table entries.
- Deploy infrastructure using multiple automation approaches.
- Implement secure SSH access to private EC2 instances.
- Validate network connectivity and security controls.
- Understand AWS routing, network isolation, and infrastructure automation.

---

## 🏗️ 2. AWS Network Architecture

The architecture consists of two VPCs with non-overlapping CIDR ranges connected through a VPC Peering Connection.

### Architecture Diagram

```mermaid
flowchart TB
    Admin["Administrator Laptop"]

    subgraph AWS["AWS Region: ap-south-1 (Mumbai)"]
        subgraph VPC_A["VPC A: 10.10.0.0/16"]
            IGW["Internet Gateway: ewb-igw-a"]

            subgraph Public_A["Public Subnet: 10.10.1.0/24"]
                Bastion["Bastion Host<br/>10.10.1.10<br/>Public IPv4"]
            end

            subgraph Private_A["Private Subnet: 10.10.2.0/24"]
                AppA["Application EC2 A<br/>10.10.2.10<br/>No Public IP"]
            end

            RouteA["VPC A Route Table"]
        end

        Peering{{"VPC Peering<br/>ewb-a-b-peer"}}

        subgraph VPC_B["VPC B: 10.20.0.0/16"]
            subgraph Private_B["Private Subnet: 10.20.1.0/24"]
                AppB["Application EC2 B<br/>10.20.1.10<br/>No Public IP"]
            end

            RouteB["VPC B Route Table"]
        end
    end

    Admin -->|"SSH over Internet"| IGW
    IGW --> Bastion

    Bastion -.->|"SSH ProxyJump"| AppA
    Bastion -.->|"SSH ProxyJump"| AppB

    AppA <-->|"Private traffic"| Peering
    Peering <-->|"Private traffic"| AppB

    RouteA -.-> Peering
    RouteB -.-> Peering
```

### Network Configuration

| Resource | CIDR / Private IP | Purpose |
|---|---|---|
| `ewb-vpc-a` | `10.10.0.0/16` | Primary workload VPC |
| `ewb-vpc-b` | `10.20.0.0/16` | Secondary isolated VPC |
| `ewb-a-public` | `10.10.1.0/24` | Public subnet for bastion |
| `ewb-a-private` | `10.10.2.0/24` | Private subnet for App-A |
| `ewb-b-private` | `10.20.1.0/24` | Private subnet for App-B |
| `ewb-bastion` | `10.10.1.10` | Bastion host |
| `ewb-app-a` | `10.10.2.10` | Private workload A |
| `ewb-app-b` | `10.20.1.10` | Private workload B |
| `ewb-a-b-peer` | VPC Peering | Private inter-VPC connectivity |

### Key Architecture Features

- Two independent VPCs with non-overlapping CIDR blocks.
- VPC A contains a public subnet and a private subnet.
- VPC B is isolated and has no Internet Gateway.
- Application instances do not have public IPv4 addresses.
- Private communication takes place through VPC Peering.
- Route tables provide the paths required for bidirectional communication.
- A bastion host provides controlled SSH access to private instances.

---

## 🔄 3. VPC Peering Communication Flow

VPC Peering allows resources in two VPCs to communicate using private IP addresses.

However, creating a peering connection alone is not sufficient. Both VPC route tables must contain appropriate routes.

### Communication Sequence

```mermaid
sequenceDiagram
    participant A as EC2 App A
    participant RA as VPC A Route Table
    participant P as VPC Peering
    participant RB as VPC B Route Table
    participant B as EC2 App B

    A->>RA: Packet to 10.20.1.10
    RA->>RA: Match 10.20.0.0/16
    RA->>P: Forward through peering
    P->>RB: Deliver to VPC B
    RB->>B: Forward to App B

    B-->>RB: Response to 10.10.2.10
    RB-->>P: Use return route
    P-->>RA: Forward response
    RA-->>A: Deliver response

    Note over A,B: Security groups and network ACLs must permit traffic.
```

### Routing Configuration

**VPC A Route Table**

| Destination | Target |
|---|---|
| `10.10.0.0/16` | Local |
| `10.20.0.0/16` | VPC Peering Connection |

**VPC B Route Table**

| Destination | Target |
|---|---|
| `10.20.0.0/16` | Local |
| `10.10.0.0/16` | VPC Peering Connection |

Both route tables need the appropriate peering routes to support communication in both directions.

---

## 🛠️ 4. Technologies and Tools

| Technology | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| VPC Peering | Private connectivity between VPCs |
| Amazon EC2 | Compute instances |
| AWS Security Groups | Instance-level traffic control |
| AWS Route Tables | Network routing |
| Terraform | Infrastructure as Code |
| AWS CloudFormation | Template-based provisioning |
| AWS CLI | Cloud resource automation |
| Bash | Shell scripting |
| PowerShell | Windows automation |
| OpenSSH | Secure remote access |
| Mermaid | Architecture and workflow diagrams |

---

## 📂 5. Repository Structure

```text
aws-vpc-peering/
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
│
├── cloudformation/
│   └── vpc-peering-lab.yaml
│
├── aws-cli/
│   ├── deploy.ps1
│   ├── deploy.sh
│   ├── cleanup.ps1
│   └── cleanup.sh
│
├── ssh/
│   ├── config
│   └── setup-ssh.ps1
│
├── verification/
│   ├── run_verification.sh
│   └── test_evidence.md
│
├── report/
│   ├── generate_pdf.js
│   ├── report_template.html
│   ├── Prachi_EWB_VPC_Peering.pdf
│   └── EWB_VPC_Peering_Report.md
│
└── README.md
```

---

## ⚙️ 6. Prerequisites

Before deploying the infrastructure, ensure that you have:

- An AWS account.
- AWS CLI installed and configured.
- Appropriate IAM permissions.
- An existing EC2 key pair.
- Terraform installed for Terraform deployment.
- An SSH client.
- Basic understanding of AWS networking.

**Security Reminder:** Never upload AWS access keys, secret keys, or private SSH keys to GitHub.

---

## 🚀 7. Infrastructure Deployment

This project supports three deployment approaches.

### Method 1: Terraform

Terraform enables infrastructure provisioning through reusable configuration files.

**Step 1: Navigate to the Terraform directory**

```bash
cd terraform
```

**Step 2: Configure variables**

```bash
cp terraform.tfvars.example terraform.tfvars
```

Update the required configuration values, including the administrator IP address and other deployment parameters.

**Step 3: Initialize Terraform**

```bash
terraform init
```

**Step 4: Review the deployment plan**

```bash
terraform plan
```

**Step 5: Deploy the infrastructure**

```bash
terraform apply
```

Review the resources and approve the deployment when prompted.

### Method 2: AWS CloudFormation

CloudFormation provides template-based infrastructure provisioning.

1. Open the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation).
2. Select **Create Stack → With new resources (standard)**.
3. Upload `cloudformation/vpc-peering-lab.yaml`.
4. Enter the required parameters:
   - `KeyPairName`
   - `AdminCIDR`
   - `StudentName`
5. Review the configuration.
6. Submit the stack.
7. Wait for the stack status to become `CREATE_COMPLETE`.

### Method 3: AWS CLI / PowerShell Automation

**Windows PowerShell**

```powershell
.\aws-cli\deploy.ps1 -Region "ap-south-1" -StudentName "Prachi" -AdminCidr "<YOUR_PUBLIC_IP>/32"
```

**Bash / WSL**

```bash
chmod +x aws-cli/deploy.sh
./aws-cli/deploy.sh ap-south-1 "Prachi" "<YOUR_PUBLIC_IP>/32"
```

---

## 🔐 8. Secure SSH Access Using Bastion Host

A bastion host provides a controlled entry point for accessing private EC2 instances.

Instead of exposing application instances to the public internet, SSH traffic is routed through the bastion host using OpenSSH ProxyJump.

### SSH Architecture

```mermaid
flowchart LR
    Admin["Administrator<br/>Local Machine"]
    Bastion["Bastion Host<br/>Public Subnet"]
    AppA["Private EC2 A<br/>10.10.2.10"]
    AppB["Private EC2 B<br/>10.20.1.10"]

    Admin -->|"SSH"| Bastion
    Bastion -->|"ProxyJump"| AppA
    Bastion -->|"ProxyJump"| AppB
```

### Configure SSH

The private key `ewb-lab.pem` must remain on the administrator's local machine. It must never be copied onto an EC2 instance.

To configure SSH automatically on Windows:

```powershell
.\ssh\setup-ssh.ps1 -BastionPublicIp "<BASTION_PUBLIC_IP>"
```

Alternatively, configure `~/.ssh/config` manually:

```sshconfig
Host ewb-bastion
    HostName <BASTION_PUBLIC_IP>
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes

Host ewb-app-a
    HostName 10.10.2.10
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes
    ProxyJump ewb-bastion

Host ewb-app-b
    HostName 10.20.1.10
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes
    ProxyJump ewb-bastion
```

### Connect to the Instances

```bash
ssh ewb-bastion
ssh ewb-app-a
ssh ewb-app-b
```

The SSH configuration allows the administrator to access private instances through the bastion without assigning public IP addresses to the application instances.

---

## 🧪 9. Verification and Acceptance Criteria

The project includes a verification suite to validate connectivity, routing, and security controls.

### Verification Workflow

```mermaid
flowchart TD
    Start([Start Verification])
    T1["Test Baseline Connectivity"]
    T2["Verify Forward Connectivity"]
    T3["Verify Reverse Connectivity"]
    T4["Test Private SSH Access"]
    T5["Check Public IP Isolation"]
    T6["Test Security Group Controls"]
    Result{"Expected Results?"}
    Pass["Verification Complete"]
    Debug["Investigate Routes and Security Rules"]
    End([End])

    Start --> T1 --> T2 --> T3 --> T4 --> T5 --> T6
    T6 --> Result
    Result -->|Yes| Pass --> End
    Result -->|No| Debug --> T1
```

### Test Cases

| Test | Test Name | Command / Action | Expected Result |
|---|---|---|---|
| 01 | Baseline | `ssh ewb-app-a "ping -c 4 10.20.1.10"` before peering | No replies (100% loss) |
| 02 | Forward Path | `ssh ewb-app-a "ping -c 4 10.20.1.10"` after peering | 4 replies; 0% loss |
| 03 | Reverse Path | `ssh ewb-app-b "ping -c 4 10.10.2.10"` | 4 replies; 0% loss |
| 04 | Private SSH | `ssh ewb-app-b` from laptop | Shell on App-B through bastion |
| 05 | Isolation | Check EC2 instance details | No public IPv4 on either application host |
| 06 | Controlled Failure | Remove ICMP rule from App-B security group | Ping stops; after restoration, ping resumes |

### Run the Verification Script

```bash
bash verification/run_verification.sh
```

Detailed terminal execution logs and test evidence are available in:

`verification/test_evidence.md`

---

## 🧠 10. Viva Voce and Technical Concepts

### 1. Why is the return route needed?

**Answer:** IP routing is asymmetric and hop-by-hop. Forward packets from App-A reach App-B through the VPC Peering Connection. When App-B generates its reply, the destination address is `10.10.2.10`.

App-B's route table (`ewb-rt-b-private`) must contain an explicit route for `10.10.0.0/16` pointing to the peering connection. Without this route, VPC B has no route to VPC A and cannot return the packet.

### 2. Why is the App-B SSH source the bastion private IP?

**Answer:** OpenSSH ProxyJump establishes an SSH tunnel through the bastion. The bastion initiates a new TCP connection from its private IP (`10.10.1.10`) to App-B (`10.20.1.10`).

Therefore, App-B receives packets with source IP `10.10.1.10`, not the administrator's laptop public IP.

### 3. Why does Active peering not guarantee a successful ping?

**Answer:** Peering establishes the layer-3 interconnection, but successful communication also requires:

1. Route tables must contain routes targeting the peering connection.
2. Security groups must permit the required ICMP traffic.
3. Network ACLs must permit the traffic.

Without the appropriate routes or security rules, ping can fail even when the peering connection is Active.

### 4. Can VPC B use VPC A's Internet Gateway over peering?

**Answer:** No. AWS VPC Peering is non-transitive and does not support edge-to-edge routing. Traffic cannot enter VPC A through an Internet Gateway and then cross the peering connection to reach VPC B.

### 5. What is the purpose of a bastion host?

**Answer:** A bastion host acts as a controlled entry point for accessing private instances. It allows administrators to connect to private EC2 instances without exposing those instances directly to the public internet.

### 6. Why are non-overlapping CIDR blocks important?

**Answer:** VPC Peering requires the connected VPCs to have non-overlapping IP address ranges. Overlapping CIDRs create ambiguity in routing and prevent the peering connection from being established.

### 7. What is the difference between Terraform and CloudFormation?

**Answer:** Terraform is an Infrastructure as Code tool used to define and provision infrastructure through configuration files. AWS CloudFormation is AWS's native infrastructure provisioning service that uses templates to create and manage AWS resources.

---

## 📄 11. Submission Deliverables

The project submission report is available in two formats:

- **Official Submission PDF:** [`report/Prachi_EWB_VPC_Peering.pdf`](report/Prachi_EWB_VPC_Peering.pdf)
- **Detailed Markdown Report:** [`report/EWB_VPC_Peering_Report.md`](report/EWB_VPC_Peering_Report.md)

To regenerate the PDF report:

```bash
node report/generate_pdf.js
```

The report includes the project documentation and supporting details for the EWB Cloud Labs submission.

---

## 🧹 12. Cleanup and Teardown

AWS resources may incur charges while they remain active. Clean up the infrastructure after completing the lab.

### Terraform

```bash
cd terraform
terraform destroy
```

### AWS CLI – PowerShell

```powershell
.\aws-cli\cleanup.ps1 -Region "ap-south-1"
```

### AWS CLI – Bash

```bash
./aws-cli/cleanup.sh ap-south-1
```

### AWS CloudFormation

Delete the deployed stack from the AWS CloudFormation console.

Always verify that the associated resources have been terminated successfully.

---

## 🎓 13. Learning Outcomes

Through this project, I gained practical experience in:

- Designing AWS cloud network architectures.
- Establishing private connectivity between isolated VPCs.
- Configuring route tables and security groups.
- Understanding bidirectional routing and return paths.
- Automating infrastructure using Terraform and CloudFormation.
- Managing AWS resources through CLI scripts.
- Implementing secure SSH access using bastion hosts and ProxyJump.
- Understanding private network isolation and non-transitive peering.
- Performing connectivity verification and troubleshooting.

---

## 👩‍💻 14. Author

**Prachi Menaria**  
B.Tech – Computer Science Engineering

GitHub: [@prachimenaria11-bit](https://github.com/prachimenaria11-bit)

**Project:** AWS VPC Peering – EWB Cloud Labs  
**Cloud Platform:** Amazon Web Services  
**Region:** Asia Pacific (Mumbai) – `ap-south-1`  
**Focus Areas:** Cloud Computing | AWS Networking | Infrastructure as Code | DevOps

---

*Developed as part of the EWB Cloud Labs learning track.*
