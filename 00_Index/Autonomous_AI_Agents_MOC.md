---
tags: [moc, architecture, folder-structure, autonomous-agents, ai, engineering]
type: index
status: draft
last_updated: 2026-04-24
dependencies: ["[[00_Index/Global_MOC]]"]
---

# Autonomous AI Agents Map of Content

> [!info] Mục đích (Purpose)
> Đây là trung tâm điều hướng (*navigation hub*) cho toàn bộ tri thức liên quan đến *Autonomous AI Agents* (Tác nhân AI Tự trị) — các hệ thống có khả năng tự lập kế hoạch (*planning*), tự thực thi công cụ (*tool execution*), và tự phản tư (*self-reflection*) trong môi trường động. MOC này đóng vai trò là **điểm vào chuẩn** (*canonical entry point*) cho cả con người và các AI Agent khác truy vấn (*RAG-ready*).

> [!warning] Ràng buộc cho AI Agent (Constraints for AI Agents)
> - Mọi ghi chú con (*atomic notes*) phải tuân thủ nguyên tắc **một trách nhiệm đơn** (*single responsibility*).
> - Khi bổ sung tài liệu mới, bắt buộc cập nhật mục **Core Knowledge Assets** bên dưới để duy trì tính liên kết (*graph connectivity*).
> - Các liên kết (*wiki-links*) chỉ tới tệp chưa tồn tại sẽ hoạt động như **placeholder** (Trình giữ chỗ) — điều này được cho phép và khuyến khích.

---

## Suggested Folder Hierarchy

```text
SecondBrain/
├── 00_Index/
│   ├── Global_MOC.md
│   └── Autonomous_AI_Agents_MOC.md          ← (tệp này / this file)
│
├── 10_Technical_Specs/
│   └── Autonomous_AI_Agents/
│       ├── ReAct_Framework.md
│       ├── Reflexion_Pattern.md
│       ├── Tree_of_Thoughts.md
│       ├── Tool_Use_Protocol.md
│       ├── Memory_Systems.md
│       └── Planning_Algorithms.md
│
├── 20_Comparisons/
│   └── Autonomous_AI_Agents/
│       ├── LangGraph_vs_CrewAI_vs_AutoGen.md
│       ├── ReAct_vs_Plan_and_Execute.md
│       ├── Single_vs_Multi_Agent_Systems.md
│       └── Vector_DB_for_Agent_Memory.md
│
├── 30_Architecture/
│   └── Autonomous_AI_Agents/
│       ├── Agent_Core_Loop_Architecture.md
│       ├── Multi_Agent_Orchestration.md
│       ├── Human_in_the_Loop_Pattern.md
│       ├── ADR_001_Agent_Framework_Selection.md
│       └── Observability_and_Tracing.md
│
└── 40_Development/
    └── Autonomous_AI_Agents/
        ├── Agent_Implementation_Guide.md
        ├── Tool_Integration_API_Spec.md
        ├── Evaluation_Harness.md
        ├── Prompt_Engineering_for_Agents.md
        └── Deployment_and_Scaling.md
```

---

## Core Knowledge Assets

Danh sách các tệp **bắt buộc** (*mandatory*) cần được khởi tạo để hoàn thiện nền tảng tri thức của domain này. Mỗi liên kết (*wiki-link*) dưới đây sẽ tạo ra một tệp placeholder nếu chưa tồn tại.

### I. Nền tảng Lý thuyết (*Theoretical Foundations*)

- [[10_Technical_Specs/Autonomous_AI_Agents/ReAct_Framework]] — Cơ chế *Reasoning + Acting* (Suy luận kết hợp Hành động).
- [[10_Technical_Specs/Autonomous_AI_Agents/Reflexion_Pattern]] — Mẫu *Self-Reflection* (Tự phản tư) qua bộ nhớ lời nói (*verbal memory*).
- [[10_Technical_Specs/Autonomous_AI_Agents/Tree_of_Thoughts]] — Thuật toán *Tree Search* (Tìm kiếm cây) cho lập luận đa bước.
- [[10_Technical_Specs/Autonomous_AI_Agents/Tool_Use_Protocol]] — Giao thức *Function Calling* (Gọi hàm) chuẩn hóa.
- [[10_Technical_Specs/Autonomous_AI_Agents/Memory_Systems]] — Bộ nhớ *Short-term / Long-term / Episodic* (Ngắn hạn / Dài hạn / Tình tiết).
- [[10_Technical_Specs/Autonomous_AI_Agents/Planning_Algorithms]] — Các thuật toán *Hierarchical Planning* (Lập kế hoạch phân cấp).

### II. Đánh giá So sánh (*Comparative Evaluation*)

- [[20_Comparisons/Autonomous_AI_Agents/LangGraph_vs_CrewAI_vs_AutoGen]] — So sánh ba *Framework* (Khung công tác) Agent phổ biến nhất.
- [[20_Comparisons/Autonomous_AI_Agents/ReAct_vs_Plan_and_Execute]] — Đối chiếu hai mẫu kiến trúc (*architectural patterns*) cốt lõi.
- [[20_Comparisons/Autonomous_AI_Agents/Single_vs_Multi_Agent_Systems]] — Đánh đổi (*trade-off*) giữa hệ một Agent và đa Agent.
- [[20_Comparisons/Autonomous_AI_Agents/Vector_DB_for_Agent_Memory]] — Benchmark *Vector Database* (CSDL Vector) cho tầng bộ nhớ.

### III. Thiết kế Hệ thống (*System Architecture*)

- [[30_Architecture/Autonomous_AI_Agents/Agent_Core_Loop_Architecture]] — Vòng lặp *Perceive–Plan–Act–Reflect* (Cảm nhận–Lập kế hoạch–Hành động–Phản tư).
- [[30_Architecture/Autonomous_AI_Agents/Multi_Agent_Orchestration]] — Điều phối (*orchestration*) đa tác nhân theo mẫu *Supervisor / Swarm*.
- [[30_Architecture/Autonomous_AI_Agents/Human_in_the_Loop_Pattern]] — Mẫu tích hợp xác nhận từ con người (*HITL*).
- [[30_Architecture/Autonomous_AI_Agents/ADR_001_Agent_Framework_Selection]] — *Architectural Decision Record* (Bản ghi Quyết định Kiến trúc) về lựa chọn khung.
- [[30_Architecture/Autonomous_AI_Agents/Observability_and_Tracing]] — Quan sát (*observability*) qua *OpenTelemetry* và *LangSmith*.

### IV. Triển khai & Vận hành (*Implementation & Operations*)

- [[40_Development/Autonomous_AI_Agents/Agent_Implementation_Guide]] — Hướng dẫn triển khai (*implementation guide*) từ A–Z.
- [[40_Development/Autonomous_AI_Agents/Tool_Integration_API_Spec]] — Đặc tả *API* (Giao diện Lập trình) cho việc tích hợp công cụ.
- [[40_Development/Autonomous_AI_Agents/Evaluation_Harness]] — Bộ khung đánh giá (*evaluation harness*) chuẩn hóa (AgentBench, GAIA, SWE-bench).
- [[40_Development/Autonomous_AI_Agents/Prompt_Engineering_for_Agents]] — Kỹ thuật *Prompt Engineering* (Kỹ nghệ Lời nhắc) chuyên cho Agent.
- [[40_Development/Autonomous_AI_Agents/Deployment_and_Scaling]] — Triển khai (*deployment*) và mở rộng (*scaling*) trong môi trường sản xuất.

---

## Navigation Links

### Foundations (Nền tảng)

Các khái niệm cốt lõi cần nắm vững trước khi thiết kế hệ thống Agent.

- [[10_Technical_Specs/Autonomous_AI_Agents/ReAct_Framework]]
- [[10_Technical_Specs/Autonomous_AI_Agents/Reflexion_Pattern]]
- [[10_Technical_Specs/Autonomous_AI_Agents/Tool_Use_Protocol]]
- [[10_Technical_Specs/Autonomous_AI_Agents/Memory_Systems]]
- [[30_Architecture/Autonomous_AI_Agents/Agent_Core_Loop_Architecture]]

### Advanced Reasoning & Planning (Suy luận & Lập kế hoạch Nâng cao)

Các kỹ thuật suy luận bậc cao cho tác nhân xử lý tác vụ phức tạp, nhiều bước.

- [[10_Technical_Specs/Autonomous_AI_Agents/Tree_of_Thoughts]]
- [[10_Technical_Specs/Autonomous_AI_Agents/Planning_Algorithms]]
- [[20_Comparisons/Autonomous_AI_Agents/ReAct_vs_Plan_and_Execute]]

### Multi-Agent Systems (Hệ thống Đa Tác nhân)

Kiến trúc cộng tác (*collaboration*) giữa nhiều Agent chuyên biệt hóa vai trò.

- [[30_Architecture/Autonomous_AI_Agents/Multi_Agent_Orchestration]]
- [[20_Comparisons/Autonomous_AI_Agents/Single_vs_Multi_Agent_Systems]]
- [[20_Comparisons/Autonomous_AI_Agents/LangGraph_vs_CrewAI_vs_AutoGen]]

### Production Engineering (Kỹ nghệ Sản xuất)

Chuyển từ *Proof-of-Concept* (Minh chứng) sang *Production-Grade* (Cấp sản xuất).

- [[40_Development/Autonomous_AI_Agents/Agent_Implementation_Guide]]
- [[40_Development/Autonomous_AI_Agents/Tool_Integration_API_Spec]]
- [[40_Development/Autonomous_AI_Agents/Deployment_and_Scaling]]
- [[30_Architecture/Autonomous_AI_Agents/Observability_and_Tracing]]
- [[30_Architecture/Autonomous_AI_Agents/Human_in_the_Loop_Pattern]]

### Evaluation & Benchmarking (Đánh giá & Đo điểm chuẩn)

Đo lường khách quan hiệu năng Agent trên các *benchmark* công nghiệp.

- [[40_Development/Autonomous_AI_Agents/Evaluation_Harness]]
- [[20_Comparisons/Autonomous_AI_Agents/Vector_DB_for_Agent_Memory]]

### Decision Records (Hồ sơ Quyết định)

Lịch sử các quyết định kiến trúc cùng *rationale* (căn cứ).

- [[30_Architecture/Autonomous_AI_Agents/ADR_001_Agent_Framework_Selection]]

---

## Knowledge Graph Overview

```mermaid
graph TD
    A[Autonomous AI Agents MOC] --> B[10_Technical_Specs]
    A --> C[20_Comparisons]
    A --> D[30_Architecture]
    A --> E[40_Development]

    B --> B1[ReAct Framework]
    B --> B2[Reflexion Pattern]
    B --> B3[Tree of Thoughts]
    B --> B4[Tool Use Protocol]
    B --> B5[Memory Systems]
    B --> B6[Planning Algorithms]

    C --> C1[LangGraph vs CrewAI vs AutoGen]
    C --> C2[ReAct vs Plan-and-Execute]
    C --> C3[Single vs Multi-Agent]
    C --> C4[Vector DB Benchmark]

    D --> D1[Agent Core Loop]
    D --> D2[Multi-Agent Orchestration]
    D --> D3[Human-in-the-Loop]
    D --> D4[ADR-001]
    D --> D5[Observability]

    E --> E1[Implementation Guide]
    E --> E2[Tool API Spec]
    E --> E3[Evaluation Harness]
    E --> E4[Prompt Engineering]
    E --> E5[Deployment]

    A -.parent.-> G[Global MOC]

    classDef moc fill:#6366f1,stroke:#4338ca,color:#fff
    classDef parent fill:#1f2937,stroke:#111827,color:#fff
    class A moc
    class G parent
```

---

## Parent Navigation

⬅ Quay lại trung tâm toàn cục: [[00_Index/Global_MOC]]

> [!note] Bước tiếp theo được đề xuất (Recommended Next Step)
> Sử dụng skill `deep-dive` để khởi tạo nội dung cho từng *Core Knowledge Asset* (Tài sản Tri thức Cốt lõi), bắt đầu từ [[10_Technical_Specs/Autonomous_AI_Agents/ReAct_Framework]] — nền móng lý thuyết của hầu hết các Agent hiện đại.
