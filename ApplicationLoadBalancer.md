```mermaid
flowchart TD
    %% Define Colors
    classDef vpc fill:#f4f6f7,stroke:#34495e,stroke-width:2px,stroke-dasharray: 5 5;
    classDef az fill:#eaeded,stroke:#7f8c8d,stroke-width:2px;
    classDef pubSub fill:#d4efdf,stroke:#27ae60,stroke-width:2px;
    classDef privSub fill:#fadbd8,stroke:#c0392b,stroke-width:2px;
    classDef alb fill:#ebdef0,stroke:#8e44ad,stroke-width:2px;
    classDef ec2 fill:#ebf5fb,stroke:#3498db,stroke-width:2px;

    Internet((Internet / Users)) --> IGW[Internet Gateway]

    subgraph VPC ["Your VPC Boundary"]
        class VPC vpc
        IGW

        subgraph AZ_A ["Availability Zone 1 (Instances Here)"]
            class AZ_A az
            subgraph PubA [Subnet A]
                class PubA pubSub
                ALB_NodeA["ALB Node (Zone 1)"]:::alb
            end
            subgraph SubA ["Subnet A (Target Group)"]
                class SubA privSub
                EC2_1["EC2 Instance 1"]:::ec2
                EC2_2["EC2 Instance 2"]:::ec2
            end
        end

        subgraph AZ_B ["Availability Zone 2 (Empty)"]
            class AZ_B az
            subgraph PubB [Subnet B]
                class PubB pubSub
                ALB_NodeB["ALB Node (Zone 2)"]:::alb
            end
        end

        subgraph AZ_C ["Availability Zone 3 (Empty)"]
            class AZ_C az
            subgraph PubC [Subnet C]
                class PubC pubSub
                ALB_NodeC["ALB Node (Zone 3)"]:::alb
            end
        end

        %% Traffic entering the ALB
        IGW -->|Traffic distributed| ALB_NodeA
        IGW -->|Traffic distributed| ALB_NodeB
        IGW -->|Traffic distributed| ALB_NodeC

        %% ALB routing to EC2 instances in AZ 1
        ALB_NodeA -->|Local Routing| EC2_1
        ALB_NodeA -->|Local Routing| EC2_2
        
        ALB_NodeB -->|Cross-Zone Routing| EC2_1
        ALB_NodeB -->|Cross-Zone Routing| EC2_2

        ALB_NodeC -->|Cross-Zone Routing| EC2_1
        ALB_NodeC -->|Cross-Zone Routing| EC2_2
    end
```