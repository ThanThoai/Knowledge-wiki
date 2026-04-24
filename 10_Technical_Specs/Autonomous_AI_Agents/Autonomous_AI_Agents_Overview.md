---
tags: [deep-dive, technical-spec, autonomous-agents, ai, llm, agentic-ai]
type: concept
status: draft
last_updated: 2026-04-24
dependencies: ["[[00_Index/Autonomous_AI_Agents_MOC]]", "[[10_Technical_Specs/Autonomous_AI_Agents/ReAct_Framework]]", "[[10_Technical_Specs/Autonomous_AI_Agents/Memory_Systems]]", "[[10_Technical_Specs/Autonomous_AI_Agents/Tool_Use_Protocol]]"]
---

# Autonomous AI Agents

**Định nghĩa cao cấp (*High-level Definition*):**
*Autonomous AI Agents* (Tác nhân AI Tự trị) là các hệ thống phần mềm được điều khiển bởi *Large Language Models* (Mô hình Ngôn ngữ Lớn — LLM) có khả năng **nhận thức** (*perceive*) môi trường, **lập kế hoạch** (*plan*) các chuỗi hành động đa bước, **thực thi** (*act*) thông qua công cụ (*tools*), và **tự phản tư** (*self-reflect*) để hiệu chỉnh chiến lược — tất cả diễn ra trong một vòng lặp (*loop*) khép kín với mức độ can thiệp tối thiểu từ con người.

**Giá trị cốt lõi (*Value Proposition*):**

Khác với LLM truyền thống vốn chỉ phản hồi theo từng lượt (*single-turn*), Agent Tự trị chuyển đổi LLM từ một **công cụ sinh văn bản** (*text generator*) thành một **hệ thống ra quyết định có mục tiêu** (*goal-directed decision system*). Ba trụ cột tạo nên sự khác biệt:

1. *Goal Decomposition* (Phân rã Mục tiêu): tự chia nhỏ mục tiêu phức tạp thành các tác vụ con khả thi.
2. *Stateful Reasoning* (Suy luận Có Trạng thái): duy trì bộ nhớ (*memory*) xuyên suốt các lượt tương tác.
3. *Environmental Grounding* (Nền tảng Môi trường): thực sự tác động lên thế giới thực qua API, file system, database, v.v.

> [!warning] Ranh giới Định nghĩa (*Definitional Boundary*)
> Không phải mọi *LLM-powered application* đều là Agent. Một *chatbot* đơn thuần (*stateless*) hoặc một *RAG pipeline* (truy xuất-sinh) tuyến tính **không** phải là Agent. Đặc điểm bắt buộc là **vòng lặp điều khiển tự trị** (*autonomous control loop*) với khả năng quyết định hành động tiếp theo dựa trên quan sát.

---

## Internal Mechanism (Cơ chế nội bộ)

### Vòng lặp Cốt lõi (*Core Agentic Loop*)

Mọi kiến trúc Agent hiện đại — từ *ReAct*, *Reflexion*, đến *LangGraph* — đều là biến thể của vòng lặp **PPAR** bốn pha: *Perceive → Plan → Act → Reflect* (Cảm nhận → Lập kế hoạch → Hành động → Phản tư).

```mermaid
flowchart TB
    Start([User Goal<br/>Mục tiêu người dùng]) --> Perceive

    subgraph Loop[Agentic Control Loop]
        direction TB
        Perceive[Perceive<br/>Cảm nhận môi trường<br/>+ ngữ cảnh hiện tại]
        Plan[Plan<br/>LLM sinh chuỗi hành động<br/>Chain-of-Thought + ToT]
        Act[Act<br/>Gọi Tool / API<br/>Function Calling]
        Observe[Observe<br/>Thu thập kết quả<br/>từ môi trường]
        Reflect[Reflect<br/>Đánh giá tiến độ<br/>Cập nhật Memory]

        Perceive --> Plan
        Plan --> Act
        Act --> Observe
        Observe --> Reflect
        Reflect -->|Chưa đạt mục tiêu| Perceive
    end

    Reflect -->|Goal Achieved| End([Return Answer<br/>Trả lời cuối])

    subgraph Memory[Memory Subsystem]
        direction LR
        STM[(Short-term<br/>Working Memory)]
        LTM[(Long-term<br/>Vector Store)]
        EPI[(Episodic<br/>Trajectory Log)]
    end

    Perceive -.đọc.-> Memory
    Reflect -.ghi.-> Memory

    subgraph Tools[Tool Layer]
        T1[Web Search]
        T2[Code Executor]
        T3[Database Query]
        T4[Custom APIs]
    end

    Act -.invoke.-> Tools

    classDef phase fill:#6366f1,stroke:#4338ca,color:#fff
    classDef memory fill:#059669,stroke:#047857,color:#fff
    classDef tool fill:#dc2626,stroke:#991b1b,color:#fff
    class Perceive,Plan,Act,Observe,Reflect phase
    class STM,LTM,EPI memory
    class T1,T2,T3,T4 tool
```

### Phân rã Thành phần (*Component Breakdown*)

| Thành phần | Vai trò | Công nghệ tiêu biểu |
|---|---|---|
| *LLM Core* (Lõi LLM) | Bộ não ra quyết định — sinh *thought* và *action* | GPT-4o, Claude 4.6 Sonnet, Gemini 2.5 |
| *Planner* (Bộ Lập kế hoạch) | Phân rã mục tiêu, sinh chuỗi bước | *ReAct*, *Plan-and-Execute*, *Tree of Thoughts* |
| *Memory* (Bộ Nhớ) | Lưu trạng thái, ngữ cảnh, kinh nghiệm | Redis, Pinecone, Weaviate, Mem0 |
| *Tool Registry* (Đăng ký Công cụ) | Danh mục các *action* Agent có thể gọi | OpenAI Function Calling, *MCP* (Model Context Protocol) |
| *Executor* (Bộ Thực thi) | Sandbox an toàn để chạy công cụ | Docker, *Firecracker*, E2B |
| *Critic / Evaluator* (Bộ Phê bình) | Đánh giá kết quả, kích hoạt phản tư | *Reflexion*, *Self-Critique*, LLM-as-Judge |
| *Orchestrator* (Bộ Điều phối) | Quản lý luồng, retry, timeout | LangGraph, CrewAI, AutoGen |

### Phân loại theo Kiến trúc (*Architectural Taxonomy*)

```mermaid
graph LR
    A[Autonomous Agents] --> B[Single-Agent]
    A --> C[Multi-Agent Systems]

    B --> B1[ReAct<br/>Reason + Act]
    B --> B2[Reflexion<br/>Verbal RL]
    B --> B3[Plan-and-Execute<br/>Phân tầng]

    C --> C1[Supervisor<br/>Hierarchical]
    C --> C2[Swarm<br/>Peer-to-Peer]
    C --> C3[Debate<br/>Adversarial]

    classDef type fill:#0ea5e9,stroke:#0284c7,color:#fff
    classDef impl fill:#f59e0b,stroke:#d97706,color:#000
    class A,B,C type
    class B1,B2,B3,C1,C2,C3 impl
```

---

## Mathematical Foundation (Cơ sở toán học)

### Mô hình hóa như *Partially Observable Markov Decision Process* (POMDP)

Một Agent Tự trị được mô hình hóa chuẩn mực dưới dạng **POMDP** — *Quá trình Quyết định Markov với Quan sát Từng phần*:

$$
\mathcal{M} = \langle \mathcal{S}, \mathcal{A}, \mathcal{O}, T, Z, R, \gamma \rangle
$$

Trong đó:
- $\mathcal{S}$: không gian **trạng thái** (*state space*) của môi trường.
- $\mathcal{A}$: không gian **hành động** (*action space*) — tương ứng với tập công cụ $\mathcal{T}$.
- $\mathcal{O}$: không gian **quan sát** (*observation space*) — phản hồi từ tool.
- $T(s'|s, a)$: hàm **chuyển trạng thái** (*transition function*).
- $Z(o|s', a)$: hàm **quan sát** (*observation function*).
- $R(s, a)$: hàm **phần thưởng** (*reward function*) — thường ẩn, do LLM-as-Judge ước lượng.
- $\gamma \in [0, 1]$: **hệ số chiết khấu** (*discount factor*).

### Hàm Chính sách (*Policy*) của LLM Agent

Agent học một chính sách $\pi_\theta$ được tham số hóa bởi trọng số LLM $\theta$ và **prompt** $P$:

$$
\pi_\theta(a_t \mid h_t, P) = \text{LLM}_\theta(a_t \mid \tau_{<t}, P)
$$

với $\tau_{<t} = (o_0, a_0, o_1, a_1, \ldots, o_t)$ là **quỹ đạo** (*trajectory*) tới bước $t$ và $h_t$ là trạng thái ẩn tổng hợp từ bộ nhớ.

### Mục tiêu Tối ưu (*Optimization Objective*)

Mục tiêu của Agent là tối đa hóa **phần thưởng tích lũy kỳ vọng** (*expected cumulative reward*):

$$
J(\pi_\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T} \gamma^t R(s_t, a_t) \right]
$$

### *Chain-of-Thought* Reasoning Dưới góc nhìn Xác suất

Kỹ thuật *Chain-of-Thought* (CoT — Chuỗi Suy luận) mở rộng không gian sinh bằng cách chèn các bước trung gian $z_1, \ldots, z_k$:

$$
P(a \mid q) = \sum_{z_1, \ldots, z_k} P(z_1 \mid q) \prod_{i=2}^{k} P(z_i \mid z_{<i}, q) \cdot P(a \mid z_{1:k}, q)
$$

> [!info] Trực giác (*Intuition*)
> CoT chuyển bài toán từ "ánh xạ trực tiếp" $q \to a$ sang "đường đi có cấu trúc" $q \to z_{1:k} \to a$, giảm đáng kể độ khó ước lượng phân phối hậu nghiệm (*posterior*).

### *Self-Consistency* Decoding

Chiến lược *Self-Consistency* (Nhất quán Tự thân) tạo $N$ quỹ đạo suy luận độc lập rồi lấy **majority vote** (bỏ phiếu đa số):

$$
\hat{a} = \arg\max_{a \in \mathcal{A}} \sum_{i=1}^{N} \mathbb{1}\left[ \text{LLM}(q, \tau^{(i)}) = a \right]
$$

### Bellman Equation cho *Tree of Thoughts*

Giá trị của một "nút suy nghĩ" $s$ trong cây tìm kiếm *ToT* được tính đệ quy theo phương trình Bellman:

$$
V(s) = \max_{a \in \mathcal{A}(s)} \left[ r(s, a) + \gamma \cdot \mathbb{E}_{s' \sim T(\cdot \mid s, a)} V(s') \right]
$$

với hàm heuristic $V$ thường được ước lượng bởi chính LLM (*LLM-as-Value-Function*).

---

## Configuration & Optimization

### Các Tham số Quan trọng (*Critical Parameters*)

| Tham số | Phạm vi đề xuất | Ảnh hưởng |
|---|---|---|
| `max_iterations` | 5–25 | Giới hạn vòng lặp — **quan trọng** để tránh *infinite loop*. |
| `temperature` | 0.0–0.3 (plan); 0.7 (creative) | Nhiệt độ thấp cho planning, cao cho sáng tạo. |
| `top_p` | 0.9–0.95 | Nucleus sampling — giữ đa dạng có kiểm soát. |
| `context_window_budget` | ~80% giới hạn model | Để dự phòng cho observation dài. |
| `tool_timeout_sec` | 10–60 | Ngăn tool blocking toàn bộ Agent. |
| `memory_retrieval_top_k` | 3–10 | Số lượng *chunk* lấy ra từ vector store mỗi bước. |
| `reflection_threshold` | 2–3 failures | Số lần thất bại trước khi kích hoạt *Reflexion*. |
| `parallel_tool_calls` | `true` | Bật để gọi nhiều tool độc lập cùng lúc → giảm latency 40–60%. |

### Mẹo Tối ưu Hiệu năng (*Performance Tuning*)

1. **Tối ưu Token Budget** (Ngân sách Token):
   - Sử dụng *sliding window* cho observation history, giữ lại $k$ bước gần nhất.
   - Tóm tắt (*summarize*) các bước cũ khi context vượt 60% giới hạn.

2. **Giảm Latency (*Độ trễ*)**:
   - Bật *streaming* cho LLM response.
   - *Parallelize* tool calls độc lập (*DAG-aware scheduling*).
   - *Cache* kết quả tool deterministic (idempotent) trong Redis.

3. **Kiểm soát Chi phí (*Cost Control*)**:
   - Định tuyến *tiered models*: dùng model nhỏ (Haiku, GPT-4o-mini) cho planning đơn giản, model lớn (Opus, GPT-4o) cho suy luận phức tạp.
   - Cắt *system prompt* bằng *prompt compression* (LLMLingua).

4. **Tăng Tỷ lệ Thành công (*Success Rate*)**:
   - Đưa *few-shot examples* về cách gọi tool chính xác vào system prompt.
   - Cài đặt *tool result schema validation* — bắt buộc tool trả JSON khớp schema.
   - Kích hoạt *Reflexion* sau mỗi 3 bước thất bại liên tiếp.

> [!warning] Bẫy thường gặp (*Common Pitfalls*)
> - **Context poisoning**: observation lỗi được nhồi vào memory làm lệch planning các bước sau → **giải pháp:** validate observation trước khi lưu.
> - **Tool hallucination**: LLM "sáng tác" tool không tồn tại → **giải pháp:** dùng *strict function calling schema* (JSON Schema validation).
> - **Infinite self-loop**: Agent gọi đi gọi lại cùng một tool → **giải pháp:** phát hiện *action repetition* và ép chuyển chiến lược.

---

## Implementation Example

Ví dụ *production-grade* sau minh họa một Agent Tự trị cơ bản theo mẫu *ReAct*, tích hợp *memory*, *tool registry*, *retry logic*, và *observability hooks*.

```python
"""
Autonomous AI Agent — Production-Grade ReAct Implementation
============================================================
Mẫu triển khai Agent Tự trị cấp sản xuất theo kiến trúc ReAct.
Bao gồm: vòng lặp PPAR, bộ nhớ có cấu trúc, tool registry,
cơ chế retry, logging, và giới hạn tài nguyên.
"""

from __future__ import annotations

import json
import logging
import time
from dataclasses import dataclass, field
from typing import Any, Callable, Protocol

from anthropic import Anthropic  # pip install anthropic

# -----------------------------------------------------------------------------
# 1. THIẾT LẬP LOGGING (OBSERVABILITY)
# -----------------------------------------------------------------------------
# Ghi log cấu trúc giúp theo dõi quỹ đạo (trajectory) của Agent trong prod.
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] agent=%(name)s | %(message)s",
)
logger = logging.getLogger("ReActAgent")


# -----------------------------------------------------------------------------
# 2. INTERFACE CHO TOOL — ENFORCE CONTRACT
# -----------------------------------------------------------------------------
class Tool(Protocol):
    """Giao diện chuẩn cho mọi tool mà Agent có thể gọi."""

    name: str               # Tên unique — LLM dùng để định danh
    description: str        # Mô tả cho LLM biết khi nào dùng
    input_schema: dict      # JSON Schema cho input validation

    def __call__(self, **kwargs: Any) -> str:
        """Thực thi tool và trả về observation dạng string."""
        ...


# -----------------------------------------------------------------------------
# 3. MEMORY — SHORT-TERM TRAJECTORY BUFFER
# -----------------------------------------------------------------------------
@dataclass
class AgentMemory:
    """
    Bộ nhớ ngắn hạn lưu quỹ đạo (trajectory) dạng list các bước.
    Trong production, thay bằng Redis hoặc Postgres để persist.
    """

    trajectory: list[dict] = field(default_factory=list)
    max_steps: int = 50     # Hard limit — chống runaway loops

    def append(self, step: dict) -> None:
        """Thêm một bước (thought/action/observation) vào quỹ đạo."""
        if len(self.trajectory) >= self.max_steps:
            # Sliding window: giữ lại nửa gần nhất để không vỡ context
            self.trajectory = self.trajectory[len(self.trajectory) // 2 :]
        self.trajectory.append(step)

    def as_prompt_context(self) -> str:
        """Render trajectory thành chuỗi context cho LLM."""
        return "\n".join(
            f"[{s['type'].upper()}] {s['content']}" for s in self.trajectory
        )


# -----------------------------------------------------------------------------
# 4. TOOL REGISTRY — ĐĂNG KÝ VÀ DISPATCH
# -----------------------------------------------------------------------------
class ToolRegistry:
    """Đăng ký và dispatch an toàn các tool."""

    def __init__(self) -> None:
        self._tools: dict[str, Tool] = {}

    def register(self, tool: Tool) -> None:
        """Đăng ký một tool mới. Raise nếu trùng tên."""
        if tool.name in self._tools:
            raise ValueError(f"Tool '{tool.name}' đã tồn tại")
        self._tools[tool.name] = tool
        logger.info(f"Registered tool: {tool.name}")

    def invoke(self, name: str, args: dict) -> str:
        """
        Dispatch an toàn đến tool theo tên.
        - Validate tool tồn tại (chống hallucination).
        - Bắt exception để không crash vòng lặp Agent.
        """
        if name not in self._tools:
            return f"ERROR: Tool '{name}' không tồn tại. Công cụ khả dụng: {list(self._tools.keys())}"
        try:
            return str(self._tools[name](**args))
        except Exception as exc:  # noqa: BLE001 — cố ý bắt rộng
            logger.exception(f"Tool '{name}' failed")
            return f"ERROR: Tool thất bại: {exc!r}"

    def anthropic_schemas(self) -> list[dict]:
        """Xuất schema theo format Anthropic tool-use API."""
        return [
            {
                "name": t.name,
                "description": t.description,
                "input_schema": t.input_schema,
            }
            for t in self._tools.values()
        ]


# -----------------------------------------------------------------------------
# 5. REACT AGENT — CORE LOOP
# -----------------------------------------------------------------------------
class ReActAgent:
    """
    Agent Tự trị theo mẫu ReAct: Reason → Act → Observe → Reflect.
    Sử dụng Anthropic Claude làm LLM core.
    """

    SYSTEM_PROMPT = """Bạn là một AI Agent tự trị. Quy tắc:
1. Phân tích mục tiêu và đưa ra một 'Thought' (suy luận) rõ ràng.
2. Chọn MỘT tool phù hợp và gọi nó với arguments đúng schema.
3. Sau khi nhận Observation, tự đánh giá tiến độ.
4. Khi đạt đủ thông tin, trả lời cuối bằng text (không gọi tool).
5. Nếu gặp lỗi tool 2 lần liên tiếp, hãy thử chiến lược khác."""

    def __init__(
        self,
        client: Anthropic,
        registry: ToolRegistry,
        model: str = "claude-sonnet-4-6",
        max_iterations: int = 15,
        temperature: float = 0.0,
    ) -> None:
        self.client = client
        self.registry = registry
        self.model = model
        self.max_iterations = max_iterations
        self.temperature = temperature
        self.memory = AgentMemory()

    def run(self, goal: str) -> str:
        """
        Chạy vòng lặp Agent cho đến khi đạt mục tiêu hoặc hết iterations.
        Trả về câu trả lời cuối dạng string.
        """
        logger.info(f"Agent started | goal={goal!r}")
        messages: list[dict] = [{"role": "user", "content": goal}]

        for iteration in range(1, self.max_iterations + 1):
            start = time.monotonic()
            logger.info(f"=== Iteration {iteration}/{self.max_iterations} ===")

            # --- 5a. PHASE: PLAN + ACT (LLM sinh thought + tool call) -------
            response = self.client.messages.create(
                model=self.model,
                max_tokens=4096,
                temperature=self.temperature,
                system=self.SYSTEM_PROMPT,
                tools=self.registry.anthropic_schemas(),
                messages=messages,
            )

            latency_ms = (time.monotonic() - start) * 1000
            logger.info(
                f"LLM response | stop_reason={response.stop_reason} "
                f"| latency={latency_ms:.0f}ms"
            )

            # --- 5b. TERMINATION CHECK ---------------------------------------
            # stop_reason='end_turn' → Agent đã có câu trả lời cuối
            if response.stop_reason == "end_turn":
                final = "".join(
                    blk.text for blk in response.content if blk.type == "text"
                )
                logger.info(f"Agent finished | answer={final[:120]!r}")
                return final

            # --- 5c. PHASE: EXECUTE TOOLS ------------------------------------
            # Agent yêu cầu gọi 1+ tool — thực thi tuần tự (hoặc parallel)
            messages.append({"role": "assistant", "content": response.content})
            tool_results: list[dict] = []

            for block in response.content:
                if block.type != "tool_use":
                    continue
                logger.info(f"Tool call | name={block.name} | args={block.input}")

                # Ghi thought trước action vào memory
                self.memory.append(
                    {"type": "action", "content": f"{block.name}({block.input})"}
                )

                # Thực thi tool
                observation = self.registry.invoke(block.name, block.input)
                logger.info(f"Observation | {observation[:200]}")

                self.memory.append({"type": "observation", "content": observation})
                tool_results.append(
                    {
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": observation,
                    }
                )

            # Gửi kết quả tool ngược lại cho LLM ở iteration tiếp
            messages.append({"role": "user", "content": tool_results})

        # --- 5d. OVERFLOW — HARD LIMIT ---------------------------------------
        logger.warning(f"Agent hit max_iterations={self.max_iterations}")
        return (
            "Agent đã đạt giới hạn iterations mà chưa hoàn thành mục tiêu. "
            "Hãy đơn giản hóa câu hỏi hoặc tăng max_iterations."
        )


# -----------------------------------------------------------------------------
# 6. VÍ DỤ SỬ DỤNG
# -----------------------------------------------------------------------------
if __name__ == "__main__":
    # --- Định nghĩa 2 tool đơn giản minh họa ---
    class WebSearchTool:
        name = "web_search"
        description = "Tìm kiếm web. Dùng khi cần thông tin thời gian thực."
        input_schema = {
            "type": "object",
            "properties": {"query": {"type": "string"}},
            "required": ["query"],
        }

        def __call__(self, query: str) -> str:
            # Trong prod: gọi Tavily, Serper, Brave Search API
            return f"[Mock] Top results for '{query}': ..."

    class CalculatorTool:
        name = "calculator"
        description = "Tính biểu thức số học. An toàn cho số lớn."
        input_schema = {
            "type": "object",
            "properties": {"expression": {"type": "string"}},
            "required": ["expression"],
        }

        def __call__(self, expression: str) -> str:
            # LƯU Ý: trong prod KHÔNG dùng eval — dùng sympy hoặc AST whitelist
            import ast
            import operator as op

            allowed = {
                ast.Add: op.add, ast.Sub: op.sub,
                ast.Mult: op.mul, ast.Div: op.truediv,
                ast.Pow: op.pow, ast.USub: op.neg,
            }

            def _eval(node: ast.AST) -> float:
                if isinstance(node, ast.Constant):
                    return node.value
                if isinstance(node, ast.BinOp):
                    return allowed[type(node.op)](_eval(node.left), _eval(node.right))
                if isinstance(node, ast.UnaryOp):
                    return allowed[type(node.op)](_eval(node.operand))
                raise ValueError(f"Unsupported node: {node}")

            return str(_eval(ast.parse(expression, mode="eval").body))

    # --- Khởi tạo Agent ---
    registry = ToolRegistry()
    registry.register(WebSearchTool())
    registry.register(CalculatorTool())

    agent = ReActAgent(
        client=Anthropic(),           # Đọc ANTHROPIC_API_KEY từ env
        registry=registry,
        model="claude-sonnet-4-6",
        max_iterations=10,
        temperature=0.0,
    )

    answer = agent.run("Tính 2^20 rồi giải thích ý nghĩa con số này trong ngành AI")
    print(f"\n=== FINAL ANSWER ===\n{answer}")
```

### Điểm nhấn Kỹ thuật (*Technical Highlights*)

- **Kiểu Protocol cho Tool**: cho phép *duck typing* + IDE autocomplete mà không bắt buộc kế thừa.
- **Sliding Window Memory**: tự động cắt bớt trajectory khi vượt `max_steps` → chống tràn context.
- **Graceful Error Handling**: mọi lỗi tool được chuyển thành observation dạng text, không crash Agent.
- **Observability Hooks**: mọi iteration đều log với `latency_ms` và `stop_reason` → dễ tích hợp với *OpenTelemetry*, *Datadog*, *LangSmith*.
- **AST-based Calculator**: thay thế `eval()` bằng AST whitelist → an toàn trước *code injection*.

---

## Agent Context

> [!abstract] Agent Context
> **Yêu cầu Triển khai (*Deployment Requirements*):**
> - **Runtime**: Python 3.11+, async event loop (asyncio) cho throughput cao.
> - **LLM Backend**: Claude Sonnet 4.6 / GPT-4o / Gemini 2.5 với *tool use* support.
> - **Infra tối thiểu**: 2 vCPU, 4 GB RAM cho Agent orchestrator; tool executors chạy sandbox riêng (Docker/Firecracker).
> - **Latency ngân sách**: 5–30 giây cho tác vụ đa bước (*multi-step*); target <10s cho 1 vòng lặp.
> - **Cost / Task**: ước lượng $0.05–$0.50 USD/task tùy số iterations và model tier.
>
> **Ràng buộc Tài nguyên (*Resource Constraints*):**
> - *Context window*: dự phòng ≥20% cho observation; với Claude 4.6 Sonnet (200K tokens), giới hạn thực dụng là 160K.
> - *Rate limit*: mặc định 40 req/min với Anthropic tier 1 — cần *exponential backoff* với jitter.
> - *Memory persistence*: bắt buộc Redis (hot) + Postgres/Vector DB (warm) cho production; in-memory chỉ dùng cho dev.
> - *Tool timeout*: hard cap 60s — tool lâu hơn phải async + trả job ID để poll.
> - *Concurrency*: mỗi Agent instance không nên chạy >3 parallel tool calls để tránh *observation race*.
>
> **Tín hiệu Quan sát (*Observability Signals*) cần emit:**
> - `agent.iteration.count`, `agent.tool.latency_ms`, `agent.tokens.input/output`
> - `agent.stop_reason` (end_turn | tool_use | max_tokens | max_iterations)
> - `agent.error_rate` per tool — trigger alert nếu >5%.

---

## Liên kết MOC

⬆ Quay lại bản đồ tri thức: [[00_Index/Autonomous_AI_Agents_MOC]]

### Tài liệu liên quan (*Related Documents*)

- [[10_Technical_Specs/Autonomous_AI_Agents/ReAct_Framework]] — Đặc tả chi tiết framework ReAct.
- [[10_Technical_Specs/Autonomous_AI_Agents/Reflexion_Pattern]] — Mẫu phản tư verbal RL.
- [[10_Technical_Specs/Autonomous_AI_Agents/Memory_Systems]] — Hệ thống bộ nhớ STM/LTM/Episodic.
- [[10_Technical_Specs/Autonomous_AI_Agents/Tool_Use_Protocol]] — Giao thức Function Calling.
- [[30_Architecture/Autonomous_AI_Agents/Agent_Core_Loop_Architecture]] — Kiến trúc vòng lặp PPAR.
- [[20_Comparisons/Autonomous_AI_Agents/LangGraph_vs_CrewAI_vs_AutoGen]] — Benchmark framework.
