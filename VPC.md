```mermaid
flowchart TD
    %% Colors
    classDef vpc fill:#f8f9f9,stroke:#34495e,stroke-width:2px;
    classDef pub fill:#d5f5e3,stroke:#27ae60,stroke-width:2px;
    classDef privApp fill:#fdebd0,stroke:#f39c12,stroke-width:2px;
    classDef privData fill:#fadbd8,stroke:#c0392b,stroke-width:2px;
    classDef gateway fill:#ebdef0,stroke:#8e44ad,stroke-width:2px;
    classDef resource fill:#ebf5fb,stroke:#2980b9,stroke-width:1px;

    Users((Web Users)) --> IGW[Internet Gateway]:::gateway

    subgraph VPC ["Production VPC 10.0.0.0/16"]
        class VPC vpc
        IGW

        subgraph AZ1 ["Availability Zone A"]
            subgraph Pub1 ["Public Subnet 1 (10.0.1.0/24)"]
                class Pub1 pub
                ALB1[ALB Node A]:::resource
                NAT1[NAT Gateway A]:::gateway
            end
            
            subgraph App1 ["Private App Subnet 1 (10.0.2.0/24)"]
                class App1 privApp
                EC2_1[Web/App Server A]:::resource
            end

            subgraph Data1 ["Isolated Data Subnet 1 (10.0.3.0/24)"]
                class Data1 privData
                DB_Primary[(RDS Primary DB)]:::resource
            end
        end

        subgraph AZ2 ["Availability Zone B"]
            subgraph Pub2 ["Public Subnet 2 (10.0.4.0/24)"]
                class Pub2 pub
                ALB2[ALB Node B]:::resource
                NAT2[NAT Gateway B]:::gateway
            end
            
            subgraph App2 ["Private App Subnet 2 (10.0.5.0/24)"]
                class App2 privApp
                EC2_2[Web/App Server B]:::resource
            end

            subgraph Data2 ["Isolated Data Subnet 2 (10.0.6.0/24)"]
                class Data2 privData
                DB_Standby[(RDS Standby DB)]:::resource
            end
        end

        %% Traffic Rules
        IGW --> |Inbound Internet| ALB1 & ALB2
        
        ALB1 --> |Forwards to App| EC2_1 & EC2_2
        ALB2 --> |Forwards to App| EC2_1 & EC2_2
        
        EC2_1 --> |Reads/Writes| DB_Primary
        EC2_2 --> |Reads/Writes| DB_Primary
        
        DB_Primary -.-> |Synchronous Replication| DB_Standby

        %% Outbound Internet for updates
        EC2_1 -.-> |Outbound Request| NAT1
        NAT1 -.-> |To Internet| IGW
        EC2_2 -.-> |Outbound Request| NAT2
        NAT2 -.-> |To Internet| IGW
    end
```



<!-- 
The Core Concepts
1. VPC (Virtual Private Cloud) = The Building Perimeter
The VPC is the outer boundary of your entire network in AWS. You assign it a large block of IP addresses (like 10.0.0.0/16, giving you over 65,000 IPs). By default, everything inside is private and cannot talk to the internet unless you explicitly allow it using an Internet Gateway.

2. Subnets = The Departments / Floors
You don't want the reception area, the engineering lab, and the company vault all in the same giant room. So, you divide the VPC's large IP block into smaller chunks called subnets (e.g., 10.0.1.0/24). You place each subnet into a specific physical data center (Availability Zone).

3. Grouping Subnets (Tiers) = Access Levels
In production, we group subnets into "Tiers" based on what they are allowed to do:

Public Subnet Group (The Reception Area): Connected to the Internet Gateway. Anyone from the outside can walk in. We put Load Balancers and Bastion Hosts here.
Private App Subnet Group (The Workspaces): No direct internet access. Visitors cannot walk in directly; they must interact with the receptionist (Load Balancer) who passes the message along. We put our application servers (EC2, Tomcat, Node.js) here.
Isolated Data Subnet Group (The Vault): Completely locked down. No internet access whatsoever—not even outbound. Only the workers in the Private App layer are allowed to talk to the vault. We put our Databases (RDS, MySQL) here.
Real-Life Production Example: A 3-Tier E-Commerce Site
Imagine a web application like Amazon.com. You need high availability (if one data center burns down, the site stays up) and strict security (hackers shouldn't be able to touch the database).

We deploy the infrastructure across Two Availability Zones (AZs), using Six Subnets divided into Three Groups.

How the Flow Works:
Public Group (Green): When a user visits your site, their request comes through the Internet Gateway and hits the ALB Node in the Public Subnet.
App Group (Orange): The ALB forwards the traffic securely to an EC2 Web/App Server running in one of the App Subnets. Hackers on the internet cannot reach these EC2 instances directly. Note the NAT Gateway—this sits in the public subnet to allow the private EC2 instances to reach out to the internet (e.g., to download Linux security updates) without letting the internet initiate connections inward.
Data Group (Red): The application server processes the user's login or cart request and stores the data in the RDS Primary DB. No load balancers or internet traffic can route here. RDS automatically replicates data to the Standby DB in Zone B, so if Zone A loses power, your data is completely safe and automatically fails over.

 -->