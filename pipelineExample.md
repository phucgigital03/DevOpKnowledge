```mermaid
flowchart TD
    %% Define Styles
    classDef dev fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef git fill:#eceff1,stroke:#455a64,stroke-width:2px;
    classDef jenkins fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef sec fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    classDef vault fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    classDef deploy fill:#e8eaf6,stroke:#283593,stroke-width:2px;
    classDef prod fill:#ffebee,stroke:#b71c1c,stroke-width:3px;

    %% Source Code Phase
    Dev((Developer)):::dev -->|git push code| Repo[(GitHub: elearning-microservices)]:::git
    
    %% Trigger
    Repo -->|Webhook| Jenkins([Jenkins Server]):::jenkins

    %% The CI/CD Pipeline
    subgraph Pipeline [Automated CI/CD Pipeline]
        direction TB
        S1[Fetch Source Code]:::jenkins --> S2[Maven: Compile Java Code]:::jenkins
        S2 --> S3[Maven: Execute Unit Tests]:::jenkins
        S3 --> S4[SonarQube: Security & Bug Scan]:::sec
        
        S4 --> Gate{Quality Gate Passed?}:::sec
        Gate -- No --> Fail((Pipeline Halts)):::prod
        
        Gate -- Yes --> S5[(Nexus: Archive .jar Artifact)]:::vault
        S5 --> S6[Docker: Build Container Image]:::jenkins
        S6 --> S7[(AWS ECR: Store Docker Image)]:::vault
    end

    Jenkins --> Pipeline

    %% Deployment Phase
    S7 --> CD1[Terraform: Provision AWS Infrastructure]:::deploy
    CD1 --> CD2[Ansible: Configure Servers & Pull Image]:::deploy

    %% Final Output
    CD2 --> Prod(((Live Production Environment))):::prod
```