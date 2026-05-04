# AWS Network Interface (ENI) Architecture Examples

Here are the two most common reasons an EC2 instance requires multiple Network Interfaces.

## 1. The Firewall / Router
An EC2 instance acting as a security guard between the dangerous public internet and your safe internal database.
```mermaid
flowchart TD
    %% Define Colors
    classDef untrusted fill:#fceded,stroke:#e74c3c,stroke-width:2px;
    classDef trusted fill:#eafaf1,stroke:#2ecc71,stroke-width:2px;
    classDef ec2 fill:#ebf5fb,stroke:#3498db,stroke-width:2px;
    classDef eni fill:#fef9e7,stroke:#f1c40f,stroke-width:2px,color:#333;

    Int1((Public Internet))
    
    subgraph Pub1 [Public Subnet]
        class Pub1 untrusted
        E1_1["ENI 1 (Public / Untrusted)"]:::eni
    end
    
    subgraph Inst1 [EC2 Instance: Firewall]
        class Inst1 ec2
        Sec[Security Inspection Software]
    end
    
    subgraph Priv1 [Private Subnet]
        class Priv1 trusted
        E1_2["ENI 2 (Private / Trusted)"]:::eni
        DB1[(RDS Database)]
    end
    
    Int1 -->|1. Inbound Attack or Request| Pub1
    Pub1 --> E1_1
    E1_1 -->|2. Packets enter server| Sec
    Sec -.->|3b. Threat Blocked!| Drop((Drop))
    Sec -->|3a. Safe Traffic Forwarded| E1_2
    E1_2 -->|4. Access allowed| DB1
```