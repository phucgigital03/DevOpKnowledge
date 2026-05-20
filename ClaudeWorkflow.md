```mermaid
graph TD
    User([Người dùng yêu cầu tác vụ]) --> L1

    subgraph L1 [Layer 1: The Memory Layer]
        C[Nạp CLAUDE.md<br/>áp dụng các quy tắc kiến trúc chung]
    end

    L1 --> L2

    subgraph L2 [Layer 2: The Knowledge Layer]
        S{Phân tích tác vụ}
        S -->|Matching| K[Tải SKILL.md tương ứng<br/>vào Context]
    end

    L2 --> L3_Pre

    subgraph L3_Pre [Layer 3: The Guardrail Layer - Pre-Execution]
        H1[Pre-Hooks:<br/>Kiểm tra an toàn lệnh, Setup Session]
    end

    L3_Pre --> L4
    L3_Pre -.-> MCP

    subgraph L4 [Layer 4: The Subagent Layer - Execution]
        Main[Main Agent Orchestrator]
        Sub1(Subagent: Code Reviewer)
        Sub2(Subagent: Test Runner)
        Sub3(Subagent: Explorer)

        Main -- Ủy quyền (Delegate) --> Sub1 & Sub2 & Sub3
        Sub1 & Sub2 & Sub3 -- Trả kết quả (Results) --> Main
    end

    subgraph External [Hệ thống ngoại vi]
        MCP[(MCP Servers:<br/>GitHub, APIs, DBs, Custom Tools)]
    end

    L4 <-->|Gọi Tools & Lấy Data| MCP

    L4 --> L3_Post

    subgraph L3_Post [Layer 3: The Guardrail Layer - Post-Execution]
        H2[Post-Hooks:<br/>Auto-lint, Trigger Event, Gửi thông báo Slack]
    end

    L3_Post --> Out([Trả kết quả cuối cùng cho người dùng])

    subgraph L5 [Layer 5: The Distribution Layer]
        P[Marketplace / Package Manager<br/>Đóng gói toàn bộ luồng trên thành Plugin]
    end
    
    Out -.->|Có thể đóng gói lại| L5
```