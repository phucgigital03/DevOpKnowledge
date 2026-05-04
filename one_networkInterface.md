```mermaid
flowchart TD
    classDef vpc fill:#f5f5f5,stroke:#333,stroke-width:2px;
    classDef subnet fill:#eafaf1,stroke:#2ecc71,stroke-width:2px;
    classDef ec2 fill:#ebf5fb,stroke:#3498db,stroke-width:2px;
    classDef eni fill:#fef9e7,stroke:#f1c40f,stroke-width:2px,color:#333;
    classDef ip fill:#ffffff,stroke:#95a5a6,stroke-width:1px,stroke-dasharray: 5 5;

    IGW((Internet Gateway))

    subgraph VPC [AWS VPC]
        class VPC vpc
        
        subgraph Sub [Public Subnet]
            class Sub subnet
            
            subgraph Inst [EC2 Instance]
                class Inst ec2
                
                Loopback["Loopback Interface (lo)\nIP: 127.0.0.1"]:::ip
                
                subgraph PrimaryENI [eth0: Primary ENI]
                    class PrimaryENI eni
                    PrivIP["Primary Private IP (e.g., 10.0.1.50)"]:::ip
                    SecPrivIP["Secondary Private IPs (Optional)"]:::ip
                end
            end
        end
    end

    PubIP["AWS Public IP / Elastic IP\n(e.g., 203.0.113.12)"]:::ip
    
    IGW -.->|NAT mapping by AWS| PubIP
    PubIP ==== |1:1 NAT mapping| PrivIP
```