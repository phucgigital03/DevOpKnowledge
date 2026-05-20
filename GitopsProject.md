```mermaid
flowchart TD
    %% Styling High Contrast for Dark Mode
    classDef default fill:#2d2d2d,stroke:#888,stroke-width:2px,color:#ffffff;
    classDef github fill:#eaf2f8,stroke:#0366d6,stroke-width:2px,color:#000000;
    classDef aws fill:#fff3e0,stroke:#ff9900,stroke-width:2px,color:#000000;
    classDef k8s fill:#e1f5fe,stroke:#0277bd,stroke-width:2px,color:#000000;
    classDef blueBox fill:#2196f3,stroke:#1565c0,stroke-width:2px,color:#ffffff;
    classDef greenBox fill:#81c784,stroke:#2e7d32,stroke-width:2px,color:#000000;
    classDef purpleBox fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px,color:#000000;

    subgraph GitHub ["<div style='padding-bottom: 6px;'>🐙 GitHub (Version Control & CI/CD Pipelines)</div>"]
        direction TB

        %% Pipeline 1
        subgraph InfraRepo ["<div style='padding-bottom: 6px;'>📁 vprofile-infra (Terraform Repository)</div>"]
            direction LR
            TFVal("Validate") --> TFPlan("Plan") --> TFApply("APPLY") --> TFDrift("Drift") --> TFNotify("Notify Slack")
        end

        %% Pipeline 2
        subgraph HelmRepo ["<div style='padding-bottom: 6px;'>📁 vprofile-helm (Helm Chart & Argo Repository)</div>"]
            direction LR
            HelmManifests("Helm Charts")
            PR("Pull Request") --> HelmManifests
        end

        %% Pipeline 3
        subgraph AppRepo ["<div style='padding-bottom: 6px;'>📁 vprofile-app (Application Source Code)</div>"]
            direction LR
            Dev("👨‍💻 Developer Push") --> MvnTest("1️⃣ Maven Build & Test")
            MvnTest --> MvnCheck("2️⃣ Maven Checkstyle")
            MvnCheck --> SonarCheck("3️⃣ SonarQube Analysis")
            SonarCheck --> DkrBuild("4️⃣ Docker Build")
            DkrBuild --> DkrPush("5️⃣ Docker Push")
            DkrPush --> UpdTag("6️⃣ Update Image Tag")
        end
    end

    subgraph AWSCloud ["☁️ Amazon Cloud (AWS)"]
        direction TB

        EC2["🖥️ EC2 Server<br>(Running SonarQube)"]:::aws
        ECR[("📦 Amazon ECR<br>(Container Registry)")]:::aws

        subgraph EKS ["☸️ Amazon EKS (Kubernetes Cluster)"]
            direction TB
            ArgoCD("🐙 ArgoCD (Continuous Delivery)"):::blueBox

            subgraph VProfileApp ["vProfile APP Resources"]
                direction LR
                Ingress("🚦 Ingress"):::k8s
                SVC("🌐 Service"):::k8s
                Deploy("👑 Deployment"):::k8s
                PVC("💽 PVC"):::k8s
                Secret("🔑 Secret"):::k8s
            end

            ArgoCD -->|"8️⃣ Applies YAML State"| VProfileApp
        end
    end

    %% --- WORKFLOW CONNECTIONS & ORDER ---

    %% Infrastructure Creation
    TFApply ===>|"🚀 Setup: Provisions Cluster"| EKS

    %% App CI/CD Connections
    SonarCheck <==>|"Checks Code Quality"| EC2
    DkrPush ===>|"Pushes Container Image"| ECR
    UpdTag ===>|"Commits new tag"| PR

    %% GitOps Continuous Deployment
    ArgoCD <===>|"7️⃣ Watches Git Repo constantly"| HelmManifests
    Deploy -.->|"9️⃣ Pulls New App Image"| ECR

    %% Box Stylings
    style InfraRepo fill:#2196f3,stroke:#1565c0,stroke-width:2px,color:#ffffff,margin-top:20px
    style HelmRepo fill:#81c784,stroke:#2e7d32,stroke-width:2px,color:#000000
    style AppRepo fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px,color:#000000
    style GitHub fill:#eaf2f8,stroke:#0366d6,stroke-width:2px,color:#000000
    style AWSCloud fill:#f2f3f4,stroke:#ff9900,stroke-width:2px,color:#000000

    %% Link/Arrow Styling
    linkStyle default stroke:red,stroke-width:2px,color:red;
```