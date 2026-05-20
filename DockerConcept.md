```mermaid
graph TD
    %% Định nghĩa các lớp từ trên xuống dưới
    
    subgraph Layer6 [Lớp 6: Containers]
        AppA[App A - Java/Spring]
        AppB[App B - Python]
        DB[(Database - MySQL)]
    end

    subgraph Layer5 [Lớp 5: Docker Engine]
        Docker[Docker Daemon / Runtime]
    end

    subgraph Layer4 [Lớp 4: Lightweight Linux VM]
        Kernel[Nhân Linux thực thụ - Linux Kernel]
    end

    subgraph Layer3 [Lớp 3: Virtualization Layer]
        WSL[WSL 2 / Hyper-V Architecture]
    end

    subgraph Layer2 [Lớp 2: Host Operating System]
        Windows[Windows 10 / Windows 11]
    end

    subgraph Layer1 [Lớp 1: Infrastructure]
        Hardware[Phần cứng: CPU M1 / RAM / SSD]
    end

    %% Mối quan hệ giữa các lớp
    Layer6 --- Layer5
    Layer5 --- Layer4
    Layer4 --- Layer3
    Layer3 --- Layer2
    Layer2 --- Layer1

    %% Ghi chú giải thích
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef highlight fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    class Kernel,WSL,Windows highlight;
```