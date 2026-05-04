```mermaid
flowchart TD
    %% Colors
    classDef vpc fill:#f8f9f9,stroke:#34495e,stroke-width:2px;
    classDef pub fill:#d5f5e3,stroke:#27ae60,stroke-width:2px;
    classDef privApp fill:#fdebd0,stroke:#f39c12,stroke-width:2px;
    classDef privData fill:#fadbd8,stroke:#c0392b,stroke-width:2px;
    classDef gateway fill:#ebdef0,stroke:#8e44ad,stroke-width:2px;
    classDef resource fill:#ebf5fb,stroke:#2980b9,stroke-width:1px;
    
    %% New Red IP Text styling
    classDef ipNode fill:transparent,stroke:none,color:red,font-weight:bold,font-size:14px;

    Users((Web Users)) --> IGW[Internet Gateway]:::gateway

    subgraph VPC ["Production VPC"]
        class VPC vpc
        IP_VPC["10.0.0.0/16"]:::ipNode
        
        IGW
        IP_VPC ~~~ IGW

        subgraph AZ1 ["Availability Zone A"]
            subgraph Pub1 ["Public Subnet 1"]
                class Pub1 pub
                IP_Pub1["10.0.1.0/24"]:::ipNode
                ALB1[ALB Node A]:::resource
                NAT1[NAT Gateway A]:::gateway
                
                %% Force IP to top
                IP_Pub1 ~~~ ALB1
            end
            
            subgraph App1 ["Private App Subnet 1"]
                class App1 privApp
                IP_App1["10.0.2.0/24"]:::ipNode
                EC2_1[Web/App Server A]:::resource
                
                IP_App1 ~~~ EC2_1
            end

            subgraph Data1 ["Isolated Data Subnet 1"]
                class Data1 privData
                IP_Data1["10.0.3.0/24"]:::ipNode
                DB_Primary[(RDS Primary DB)]:::resource
                
                IP_Data1 ~~~ DB_Primary
            end
        end

        subgraph AZ2 ["Availability Zone B"]
            subgraph Pub2 ["Public Subnet 2"]
                class Pub2 pub
                IP_Pub2["10.0.4.0/24"]:::ipNode
                ALB2[ALB Node B]:::resource
                NAT2[NAT Gateway B]:::gateway
                
                IP_Pub2 ~~~ ALB2
            end
            
            subgraph App2 ["Private App Subnet 2"]
                class App2 privApp
                IP_App2["10.0.5.0/24"]:::ipNode
                EC2_2[Web/App Server B]:::resource
                
                IP_App2 ~~~ EC2_2
            end

            subgraph Data2 ["Isolated Data Subnet 2"]
                class Data2 privData
                IP_Data2["10.0.6.0/24"]:::ipNode
                DB_Standby[(RDS Standby DB)]:::resource
                
                IP_Data2 ~~~ DB_Standby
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
A Real-Life Production Example: Black Friday E-Commerce
Imagine you are running the infrastructure for a popular retail website.

You create your outer boundary: VPC 10.0.0.0/16 (65,536 IPs). You divide it into the exact subnets shown in your diagram:

The Public Subnets (The Front Door)
10.0.1.0/24 (Zone A) & 10.0.4.0/24 (Zone B)
Real usage: You place an Application Load Balancer (ALB) and a NAT Gateway here.
Why /24? Load balancers scale up slightly when traffic increases, but an ALB rarely needs more than 10-20 IPs at a time. A /24 subnet giving 251 IPs provides way more than enough breathing room for the front door of your network.
The Private App Subnets (The Factory Floor)
10.0.2.0/24 (Zone A) & 10.0.5.0/24 (Zone B)
Real usage: This is where the magic happens. On a normal Tuesday, you might only run 5 EC2 instances running your Node.js or Java backend. They are assigned IPs like 10.0.2.10, 10.0.2.11, etc.
The "Black Friday" Event: Suddenly, a massive sale starts. Your Auto-Scaling Group detects a huge CPU spike and automatically spins up 100 brand-new EC2 instances to handle the customer traffic. Each new server automatically grabs a free IP from this /24 subnet (e.g., 10.0.2.155). Because your /24 subnet holds 251 usable IPs, you can scale massively without running out of IP addresses. (If you were a mega-corporation like Netflix, you might use a /20 here to allow for 4,000+ servers at once).
The Isolated Data Subnets (The Secure Vault)
10.0.3.0/24 (Zone A) & 10.0.6.0/24 (Zone B)
Real usage: You place your RDS MySQL Primary Database in Zone A (e.g., 10.0.3.50) and a Standby Replica in Zone B (e.g., 10.0.6.50).
Why split them? If lightning strikes Data Center A and takes the power out, the App servers in Zone B instantly switch to talking to your Standby Database. Because this subnet has absolutely no route to the Internet Gateway, it is impossible for a hacker scanning random internet IPs to ever reach 10.0.3.50.
Summary
By carving your /16 (65,000+ IPs) into smaller /24 chunks, you create distinct, secure rooms (subnets). It ensures an internet-facing Load Balancer doesn't accidentally sit on the exact same network segment as your highly sensitive customer database, while ensuring your app tier has enough available IPs to automatically scale up when user demand.

 -->