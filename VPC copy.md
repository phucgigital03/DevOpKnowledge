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

    subgraph VPC [Production VPC 10.0.0.0/16]
        class VPC vpc
        IGW

        subgraph AZ1 [Availability Zone A]
            subgraph Pub1 [Public Subnet 1 (10.0.1.0/24)]
                class Pub1 pub
                ALB1[ALB Node A]:::resource
                NAT1[NAT Gateway A]:::gateway
            end
            
            subgraph App1 [Private App Subnet 1 (10.0.2.0/24)]
                class App1 privApp
                EC2_1[Web/App Server A]:::resource
            end

            subgraph Data1 [Isolated Data Subnet 1 (10.0.3.0/24)]
                class Data1 privData
                DB_Primary[(RDS Primary DB)]:::resource
            end
        end

        subgraph AZ2 [Availability Zone B]
            subgraph Pub2 [Public Subnet 2 (10.0.4.0/24)]
                class Pub2 pub
                ALB2[ALB Node B]:::resource
                NAT2[NAT Gateway B]:::gateway
            end
            
            subgraph App2 [Private App Subnet 2 (10.0.5.0/24)]
                class App2 privApp
                EC2_2[Web/App Server B]:::resource
            end

            subgraph Data2 [Isolated Data Subnet 2 (10.0.6.0/24)]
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