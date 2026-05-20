```mermaid
flowchart TD
    %% Styling High Contrast for Dark Mode
    classDef default fill:#2d2d2d,stroke:#888,stroke-width:2px,color:#ffffff;
    classDef user fill:#64b5f6,stroke:#1565c0,stroke-width:2px,color:#000000;
    classDef aws fill:#ffb300,stroke:#e65100,stroke-width:2px,color:#000000;
    classDef k8s fill:#e1f5fe,stroke:#0277bd,stroke-width:2px,color:#000000;
    classDef master fill:#b39ddb,stroke:#4a148c,stroke-width:2px,color:#000000;
    classDef worker fill:#80cbc4,stroke:#1b5e20,stroke-width:2px,color:#000000;
    classDef svc fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px,color:#000000;
    classDef db fill:#f8bbd0,stroke:#c2185b,stroke-width:2px,color:#000000;

    User(("👤 User Browser<br/>(vprofile.hkhinfoteck.xyz)")):::user
    Route53["🌐 AWS Route53<br/>(DNS Mapping)"]:::aws
    
    subgraph AWS ["☁️ AWS Cloud Infrastructure"]
        direction TB
        NLB["🌩️ AWS Network Load Balancer<br/>(Public IP)"]:::aws
        EBS[("💾 AWS EBS Volume<br/>(3Gi Persistent Storage)")]:::aws
    end

    subgraph Cluster ["☸️ Kubernetes Cluster"]
        direction TB

        subgraph Master ["🧠 Master Node (Control Plane - t3.medium)"]
            direction LR
            APIServer["Kube API Server"]:::master
            Scheduler["Kube Scheduler"]:::master
            Controller["Controller Manager"]:::master
            Etcd[("etcd<br>(Cluster State)")]:::master
        end

        subgraph Abstractions ["☁️ Cluster Logical Resources (Services & Secrets)"]
            direction LR
            IngressRule["🗺️ appingress.yaml"]:::k8s
            AppSVC["🌐 vproapp-service"]:::svc
            DBSVC["🌐 vprodb service"]:::svc
            MCSVC["🌐 vprocache01 service"]:::svc
            RMQSVC["🌐 RabbitMQ service"]:::svc
            Secret["🔑 secret.yaml"]:::k8s
        end

        subgraph Workers ["👷 Worker Nodes (Data Plane - t3.small)"]
            direction TB
            
            subgraph Node1 ["🖥️ Worker Node 1 (us-east-1a)"]
                direction TB
                IngressCtrl["🚦 NGINX Ingress Pod"]:::k8s
                
                subgraph DBPod ["🗄️ Database Pod"]
                    DBInit("🔨 Init: rm lost+found")
                    MySQL("🐬 MySQL Container")
                    DBInit --> MySQL
                end
                
                MemC["🧠 Memcached Pod"]:::default
            end
            
            subgraph Node2 ["🖥️ Worker Node 2 (us-east-1b)"]
                direction TB
                Rabbit["🐇 RabbitMQ Pod"]:::default
                
                subgraph AppPod ["📦 Java App Pod"]
                    direction TB
                    AppInit1("⏳ Init 1: ping DB")
                    AppInit2("⏳ Init 2: ping Cache")
                    AppJava("☕ Main Java App")
                    AppInit1 --> AppInit2 --> AppJava
                end
            end
        end
        
        Master -.->|"Assigns Pods & Monitors Health"| Workers
        DBPVC["💽 PVC: dbpvc.yaml"]:::db
    end

    %% Flow Connections
    User -->|Visits URL| Route53
    Route53 -->|Resolves to| NLB
    NLB ===>|Forwards internet traffic| IngressCtrl
    IngressCtrl ===>|Matches Rule & Routes via| AppSVC
    AppSVC -.->|"Load Balances to"| AppJava
    
    %% Internal Logic & Init Wait Checks
    AppInit1 -.->|"Pings until active"| DBSVC
    AppInit2 -.->|"Pings until active"| MCSVC
    
    %% App Connections
    AppJava ===>|"Reads/Writes via"| DBSVC
    DBSVC -.->|"Routes to"| MySQL

    AppJava ===>|"Fetches/Stores via"| MCSVC
    MCSVC -.->|"Routes to"| MemC

    AppJava ===>|"Publishes/Consumes via"| RMQSVC
    RMQSVC -.->|"Routes to"| Rabbit
    
    %% Storage & Security Linking
    DBPVC -.->|"Claims 3Gi Disk"| EBS
    MySQL <===>|"Mounts Drive"| DBPVC
    Secret -.->|"Injects DB Pass"| MySQL
    Secret -.->|"Injects RMQ Pass"| Rabbit
```