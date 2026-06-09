# Lab Solution — Day 09 Multi-Agent MCP & A2A

**MSSV:** 2A202600887 | **Họ tên:** Nguyễn Mạnh Hiếu  

Tài liệu này gồm:
1. **Đáp án các bài Lab trên lớp** (CODELAB Day09 — Stage 1→5)
2. **Giải thích Assignment** — Improve Day08 RAG với pattern Supervisor–Workers

---

## Phần A — Đáp án Lab trên lớp (Day09 CODELAB)

### Phần 1: Direct LLM (Stage 1)

**Câu hỏi phân tích code:**

| # | Câu hỏi | Đáp án |
|---|---|---|
| 1 | LLM được khởi tạo như thế nào? | `get_llm()` trong `common/llm.py` → `ChatOpenAI` (OpenAI API), model `gpt-4o-mini`, `temperature=0.3`, `max_tokens` từ env |
| 2 | Cấu trúc message? | `SystemMessage` (persona) + `HumanMessage` (câu hỏi) → `llm.ainvoke(messages)` |
| 3 | Tại sao tách System/Human? | System định nghĩa vai trò và ràng buộc; Human chứa input thực — LLM phân vai rõ ràng |

**Bài tập 1.1:** Đổi `QUESTION` sang tiếng Việt về chấm dứt HĐLĐ (`stages/stage_1_direct_llm/main.py`). Chạy OK (~7s).

**Bài tập 1.2:** Thêm `temperature=0.3` trong `common/llm.py` — output ổn định hơn giữa các lần chạy.

---

### Phần 2: LLM + RAG & Tools (Stage 2)

| # | Câu hỏi | Đáp án |
|---|---|---|
| 1 | `@tool` ở đâu? | `search_legal_database`, `calculate_damages`, `check_statute_of_limitations` |
| 2 | `LEGAL_KNOWLEDGE`? | List dict: `id`, `keywords`, `text` — search bằng keyword overlap |
| 3 | Bind tools? | `llm.bind_tools(TOOLS)` — LLM nhận schema và quyết định gọi tool |

**Bài tập 2.1:** Thêm entry `labor_law` (Bộ luật Lao động VN 2019).

**Bài tập 2.2:** Tool `check_statute_of_limitations(case_type)` — `contract` → `"4 năm (UCC § 2-725)"`. Stage 2 chạy ~9.5s.

---

### Phần 3: Single Agent ReAct (Stage 3)

**Quan sát khi chạy:** Agent gọi `search_legal_database` + `search_case_law` → OBSERVE → FINAL ANSWER (~14s).

| # | Câu hỏi | Đáp án |
|---|---|---|
| 1 | `create_react_agent()`? | Tự động vòng Think→Act→Observe, không cần tool loop thủ công |
| 2 | So với Stage 2? | Stage 2: 1 vòng manual; Stage 3: agent tự chọn số tool và thứ tự |
| 3 | `invoke()`? | Chỉ cần `graph.astream(inputs)` một lần |

**Bài tập 3.1:** Thêm `search_case_law`, đổi QUESTION về breach of contract.

**Bài tập 3.2:** `verbose=True` không còn trong LangGraph v1.0+ → dùng `graph.astream(..., stream_mode="updates")` để debug từng bước.

---

### Phần 4: Multi-Agent In-Process (Stage 4)

**Kiến trúc graph:**

```
analyze_law → check_routing ─┬→ call_tax_specialist ──────┐
                              ├→ call_compliance_specialist ┼→ aggregate → END
                              ├→ privacy_agent ─────────────┘
                              └→ aggregate (không match keyword)
```

**Bài tập 4.1:** Thêm `privacy_agent` + field `privacy_analysis` trong state.

**Bài tập 4.2:** Keyword routing trong `check_routing()` — `tax`, `compliance`, `data/privacy/gdpr` → dispatch specialist tương ứng (~26s).

---

### Phần 5: Distributed A2A (Stage 5)

**5.1 — Trace flow:**

```
User → Customer Agent (trace_id)
         → Registry → Law Agent
              → analyze_law → check_routing
              ├→ Tax Agent (depth=2, cùng trace_id)
              └→ Compliance Agent (depth=2)
              → aggregate → User
```

`trace_id` sinh tại Customer Agent, propagate qua metadata A2A (`common/a2a_client.py`).

**5.2 — Tax Agent down:** Law Agent graceful degradation — `[Tax analysis unavailable: ...]`, hệ thống vẫn trả lời (~39s).

**5.3 — Rút gọn prompt Tax Agent:** `tax_agent/graph.py` — trả lời <150 từ, bullet points.

---

### Phần 6 — Ôn tập & cộng điểm

**Câu hỏi ôn tập:**

1. **Single vs multi-agent:** Single khi 1 domain, ít bước; multi khi chuyên môn hóa + parallelism.
2. **A2A vs REST/gRPC:** Agent Card, task lifecycle, trace propagation — chuẩn cho agent-to-agent.
3. **Chống infinite loop:** `MAX_DELEGATION_DEPTH = 3` trong `law_agent/graph.py`.
4. **Registry:** Dynamic discovery; hardcode URL chỉ phù hợp demo nhỏ.

**Latency Stage 5 (đã đo):**

| Cấu hình | Latency |
|---|---|
| Baseline (`max_tokens=1024`) | **71.81s** |
| Tối ưu (`OPENAI_MAX_TOKENS=256`) | **35.36s** (−51%) |

```bash
./start_all.sh
uv run python test_client.py
OPENAI_MAX_TOKENS=256 uv run python test_client.py
```

---

## Phần B — Assignment: Improve Day08 RAG (Supervisor–Workers)

### Yêu cầu bài tập

| # | Yêu cầu | Cách đáp ứng |
|---|---|---|
| 1 | Supervisor + 2–3 workers | 1 Supervisor + 3 Workers |
| 2 | Shared state có trace | `RAGState` + `TraceEvent` |
| 3 | 1 worker dùng MCP external | Source Inspector qua `mcp_source_server.py` |
| 4 | Message contract | `AgentMessage` dataclass |
| 5 | Trace toàn luồng | `state.trace`, `trace_insights` |
| 6 | Demo observable | `Lab_Assignment/demo.py`, `app.py` |

### Vì sao cần Supervisor–Workers?

Day08 ban đầu là **single RAG pipeline** (`task9_retrieval` → `task10_generation`): một luồng monolithic, khó mở rộng và khó quan sát.

**Supervisor–Workers** tách trách nhiệm:

| Vai trò | Trách nhiệm |
|---|---|
| **Supervisor** | Phân loại câu hỏi (`legal` / `news` / `mixed`), lập plan, delegate workers, merge state, ghi trace |
| **Retriever Worker** | Hybrid/BM25 retrieval theo loại nguồn |
| **Source Inspector** | Gọi MCP tool `inspect_source_catalog` — xác minh metadata nguồn local |
| **Answer Writer** | Generation có citation từ chunks đã merge |

### Kiến trúc

```mermaid
flowchart TD
    Q[User Query] --> S[Supervisor]
    S -->|route + delegate| R[Retriever Worker]
    S -->|MCP stdio| I[Source Inspector Worker]
    S -->|chunks merged| W[Answer Writer Worker]
    R --> ST[(RAGState)]
    I --> ST
    W --> ST
    ST --> A[Answer + Trace]
```

### Shared state (`RAGState`)

```python
@dataclass
class RAGState:
    trace_id: str
    query: str
    route: RouteName              # legal | news | mixed
    route_plan: list[str]
    retrieval_batches: dict       # owned by retriever
    chunks: list[dict]            # merged by supervisor
    source_catalog: dict          # owned by source_inspector (MCP)
    answer: str                   # owned by answer_writer
    messages: list[AgentMessage]  # contract giữa agents
    trace: list[TraceEvent]       # observable reasoning
```

Mỗi worker chỉ được patch field thuộc quyền sở hữu (`WORKER_OWNED_FIELDS`) — supervisor validate trước khi merge.

### Message contract (`AgentMessage`)

Mỗi delegation supervisor→worker có:
- `trace_id`, `message_id` — correlate log
- `sender`, `recipient` — ai gửi/nhận
- `task` — mô tả nhiệm vụ
- `payload` — input cụ thể
- `status` — `requested` / `completed` / `failed`

### MCP Worker (Source Inspector)

Server: `Lab_Assignment/mcp_source_server.py` (JSON-RPC qua stdio)

Tool: `inspect_source_catalog(source_name)` — đọc `Day08_RAG_pipeline_cohort2/data/standardized/`, trả metadata (title, type, chunk count, verification).

Worker gọi subprocess MCP, parse JSON response, ghi vào `source_catalog` + `trace`.

### So sánh Day08 cũ vs Assignment

| Tiêu chí | Day08 single agent | Lab_Assignment |
|---|---|---|
| Orchestration | 1 hàm `run_rag()` | Supervisor delegate 3 workers |
| Routing | Không có | `legal` / `news` / `mixed` |
| External tool | Không | MCP Source Inspector |
| Observability | Log tối thiểu | Full trace + message contract |
| Mở rộng | Sửa 1 file lớn | Thêm worker mới + register với supervisor |

### Cấu trúc nộp bài

```
Batch02-Day9_Multi-Agent_MCP-A2A/
├── Lab-Solution.md          ← file này
├── Lab_Assignment/
│   ├── README.md
│   ├── MULTI_AGENT_ARCHITECTURE.md
│   ├── multi_agent_rag.py   # Supervisor + 3 workers
│   ├── mcp_source_server.py
│   ├── demo.py
│   ├── app.py
│   └── test_multi_agent.py
└── Day08_RAG_pipeline_cohort2/   # data + retrieval pipeline gốc
```

### Cách chạy Assignment

```bash
# Cấu hình API key trong Day08 .env
cp Day08_RAG_pipeline_cohort2/.env.example Day08_RAG_pipeline_cohort2/.env

# Demo CLI (fast_mode BM25 — không cần Weaviate)
uv run python Lab_Assignment/demo.py

# Streamlit UI
uv run streamlit run Lab_Assignment/app.py
```

**Output demo mẫu (reasoning flow):**

```
[trace_id] abc-123...
[route]    legal — câu hỏi về hình phạt pháp luật
[plan]     retriever → source_inspector → answer_writer

REASONING FLOW:
   1. [supervisor     ] classify_route              completed
   2. [retriever      ] retrieve_legal              completed (120ms)
   3. [source_inspector] inspect_source_catalog     completed (45ms)
   4. [answer_writer  ] generate_answer             completed (3500ms)
```

---

## Checklist nộp bài

- [x] **Lab-Solution.md** — đáp án Lab Day09 + giải thích Assignment
- [x] **Lab_Assignment/** — code Supervisor + 3 Workers, MCP, demo, tests
- [x] Pattern Supervisor–Workers (≥2 workers): Retriever + Source Inspector + Answer Writer
- [x] Shared state + trace + message contract
- [x] 1 worker MCP external (Source Inspector)

---

## File code đã sửa (Day09 CODELAB)

| Exercise | File |
|---|---|
| 1.1, 1.2 | `stages/stage_1_direct_llm/main.py`, `common/llm.py` |
| 2.1, 2.2 | `stages/stage_2_rag_tools/main.py` |
| 3.1, 3.2 | `stages/stage_3_single_agent/main.py` |
| 4.1, 4.2 | `stages/stage_4_milti_agent/main.py` |
| 5.3 | `tax_agent/graph.py` |
| Bonus latency | `test_client.py` |

Đáp án chi tiết đầy đủ cũng được ghi trong `CODELAB.md` tại các mục `### ✅ Đáp án`.
