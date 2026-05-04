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

    subgraph VPC [Your VPC Boundary]
        class VPC vpc
        IGW

        subgraph AZ_A [Availability Zone A]
            class AZ_A az
            subgraph PubA [Public Subnet A]
                class PubA pubSub
                ALB_NodeA["ALB Node (Zone A)"]:::alb
            end
            subgraph PrivA [Private Subnet A]
                class PrivA privSub
                EC2_1["EC2 Website 1"]:::ec2
            end
        end

        subgraph AZ_B [Availability Zone B]
            class AZ_B az
            subgraph PubB [Public Subnet B]
                class PubB pubSub
                ALB_NodeB["ALB Node (Zone B)"]:::alb
            end
            subgraph PrivB [Private Subnet B]
                class PrivB privSub
                EC2_2["EC2 Website 2"]:::ec2
            end
        end

        %% Traffic entering the ALB
        IGW -->|Traffic enters| ALB_NodeA
        IGW -->|Traffic enters| ALB_NodeB

        %% ALB routing to EC2 instances
        ALB_NodeA -->|Routes to target| EC2_1
        ALB_NodeA -->|Routes to target| EC2_2
        
        ALB_NodeB -->|Routes to target| EC2_1
        ALB_NodeB -->|Routes to target| EC2_2
    end
```