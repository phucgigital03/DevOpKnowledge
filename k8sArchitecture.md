```mermaid
flowchart TB
    %% Definitions
    classDef default fill:#2d2d2d,stroke:#888,stroke-width:2px,color:#ffffff;
    classDef control fill:#f9f,stroke:#333,stroke-width:2px,color:#000000;
    classDef dev fill:#e1f5fe,stroke:#0277bd,stroke-width:2px,color:#000000;
    classDef prod fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000000;
    classDef infra fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#000000;

    %% Developer / Client Side
    subgraph DeveloperWorkspace ["👨‍💻 Developer / Admin Workspace"]
        direction TB
        YAML["📄 YAML Objects<br/>(Desired State)"]
        KubeConfig["🔐 Kube Config<br/>(Authentication)"]
        Kubectl["⚙️ kubectl<br/>(Command Line Tool)"]
        
        YAML --> Kubectl
        KubeConfig --> Kubectl
    end

    %% Infrastructure Shell
    subgraph Infra ["☁️ Infrastructure Setup (Minikube for Dev OR Kops for AWS Prod)"]
        
        %% Kubernetes Cluster
        subgraph Cluster ["☸️ Kubernetes Cluster"]
            direction TB
            
            %% Centralized Logging
            subgraph Logging ["📊 Centralized Logging"]
                Logs["Gather logs across all nodes/pods<br/>for real-time debugging"]
            end

            %% Prod Namespace
            subgraph ProdNamespace ["📁 Namespace: Production (Isolated Env)"]
                direction TB
                
                subgraph CourseMicroservice ["🎓 Course Service Architecture"]
                    CourseSVC["🌐 Course Service<br/>(Stable IP & DNS)"]
                    
                    CourseDeploy["👑 Deployment<br/>(Boss: Handles Rolling Updates)"]
                    CourseRS["🔄 Replica Set<br/>(Ensures exact 3 Replicas run)"]
                    
                    CoursePod1["📦 Pod 1<br/>(Course API Container)"]
                    CoursePod2["📦 Pod 2<br/>(Course API Container)"]
                    CoursePod3["📦 Pod 3<br/>(Course API Container)"]
                    
                    CourseSVC -.->|"Routes Traffic"| CoursePod1
                    CourseSVC -.->|"Routes Traffic"| CoursePod2
                    CourseSVC -.->|"Routes Traffic"| CoursePod3
                    
                    CourseDeploy ==>|"Manages"| CourseRS
                    CourseRS ==>|"Monitors & Self-Heals"| CoursePod1
                    CourseRS ==>|"Monitors & Self-Heals"| CoursePod2
                    CourseRS ==>|"Monitors & Self-Heals"| CoursePod3
                end
            end
            
            %% Dev Namespace
            subgraph DevNamespace ["📁 Namespace: Development (Isolated Env)"]
                DevAuthSVC["🌐 Dev Auth Service"]
                DevAuthPod["📦 Dev Auth Pod"]
                DevAuthSVC -.-> DevAuthPod
            end
        end
    end

    %% Connections
    Kubectl ===>|"API Requests"| Cluster
    CoursePod1 ...->|"Pushes Logs"| Logs
    CoursePod2 ...->|"Pushes Logs"| Logs
    CoursePod3 ...->|"Pushes Logs"| Logs
    
    %% Styling Assignment
    class DeveloperWorkspace dev;
    class ProdNamespace prod;
    class DevNamespace dev;
    class Infra infra;
```