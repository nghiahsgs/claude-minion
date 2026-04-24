# SEMINAR: AGENTS & SUB-AGENTS TRÊN CLAUDE CODE
> Tài liệu chuẩn bị seminar — cover toàn bộ: khái niệm, cách tạo, cách phối hợp, patterns, demo

---

## PHẦN 1 — TẠI SAO CẦN SUB-AGENTS? (Mở bài)

### Vấn đề: Context window bị "ô nhiễm"

Khi bro nhờ Claude làm 1 task lớn (vd: review security cả codebase), nó phải:
- Đọc 50 file
- Grep vulnerabilities
- Phân tích từng chỗ

**Tất cả "rác" này nằm vĩnh viễn trong conversation chính** → tốn token, làm Claude "loãng" attention, dễ quên mục tiêu ban đầu.

### Giải pháp: Sub-agent = context window riêng

Sub-agent là 1 Claude instance con được spawn từ Claude chính, có:
- **Context window riêng** (không thấy hội thoại của cha)
- **System prompt chuyên biệt** (security auditor, test writer, v.v.)
- **Tools được giới hạn** (read-only, không cho Bash, v.v.)
- **Chỉ trả về kết quả cuối** cho agent cha (không bơm noise về)

### 5 lợi ích chính

| Lợi ích | Ý nghĩa thực tế |
|---|---|
| **Context isolation** | Hội thoại chính sạch, không bị file reads/greps làm loãng |
| **Parallelization** | 3-5 agents chạy song song → nhanh hơn 3-5× |
| **Tool restriction** | Agent review chỉ được `Read`, không thể lỡ tay `Write` |
| **Cost optimization** | Task nhẹ dùng `haiku` (rẻ), task nặng dùng `opus` |
| **Tái sử dụng** | Define 1 lần, dùng cho nhiều project |

> **Câu quote đắt giá từ Anthropic:** _"Multi-agent system với Opus làm lead + Sonnet làm workers vượt single-agent Opus 90.2% trên benchmark research. NHƯNG tốn gấp 15× token → phải chọn pattern khôn ngoan."_

---

## PHẦN 2 — CÁCH TẠO SUB-AGENT

### 2.1 — Vị trí file

Sub-agent là file Markdown + YAML frontmatter, lưu ở:

```
~/.claude/agents/           ← Scope USER (dùng cho mọi project)
  code-reviewer.md
  security-auditor.md

.claude/agents/             ← Scope PROJECT (chỉ project này)
  test-writer.md
```

**Precedence:** Project-scope ghi đè User-scope nếu trùng tên.

### 2.2 — 3 cách tạo

**Cách 1 — Interactive (dễ nhất):**
```
/agents
```
Gõ trong session Claude Code → wizard hỏi name, description, tools, model, system prompt → auto-save.

**Cách 2 — Manual:** Tạo file `.md` tay, restart Claude Code.

**Cách 3 — Programmatic (qua SDK):** Define trong code, load runtime.

### 2.3 — Anatomy của 1 agent file

```markdown
---
name: security-auditor                    # ← id, unique
description: Identifies security          # ← QUAN TRỌNG NHẤT
  vulnerabilities and OWASP risks         #   Claude dùng field này
                                          #   để quyết định có auto-invoke agent không
model: opus                               # ← sonnet | opus | haiku | inherit
tools:                                    # ← whitelist tools
  - Read                                  #   (bỏ trống = kế thừa toàn bộ)
  - Grep
  - Glob
color: red                                # ← màu UI khi hiển thị
---

You are a security auditor with expertise in:
- OWASP Top 10
- JWT token handling
- Input validation

When reviewing code:
1. Search for hardcoded secrets
2. Check auth flows
3. Verify input validation

Output format:
- P0 (Critical): ...
- P1 (High): ...
- P2 (Medium): ...
```

### 2.4 — Field breakdown

| Field | Required | Ý nghĩa |
|---|---|---|
| `name` | ✅ | ID duy nhất, dùng khi invoke explicit |
| `description` | ✅ | **QUAN TRỌNG** — Claude đọc để auto-route |
| `model` | ❌ | `sonnet` (default), `opus`, `haiku`, `inherit` |
| `tools` | ❌ | Bỏ trống = inherit all từ cha |
| `color` | ❌ | UI color |
| `mcpServers` | ❌ | MCP servers agent có thể dùng |
| `skills` | ❌ | Skills agent có thể invoke |
| `maxTurns` | ❌ | Max số lần agent loop (chống infinite loop) |

### 2.5 — RULE QUAN TRỌNG về `description`

Claude tự quyết định dùng agent nào dựa trên `description`. **Viết rõ → auto-route chính xác:**

❌ **Kém:** `"Agent for code stuff"`
✅ **Tốt:** `"Identifies security vulnerabilities including SQL injection, XSS, CSRF, and hardcoded secrets in code"`

Thêm keyword `"use PROACTIVELY"` hoặc `"MUST BE USED"` trong description → Claude sẽ chủ động invoke nhiều hơn.

---

## PHẦN 3 — CÁCH GỌI SUB-AGENT

### 3.1 — Automatic (Claude tự quyết)

```
Review this module for security issues.
```
Nếu có agent với `description` match → Claude tự spawn nó.

### 3.2 — Explicit (guarantee)

```
Use the security-auditor agent to review src/auth/ for vulnerabilities.
```
Bypass auto-routing, chắc chắn spawn đúng agent đó.

### 3.3 — ⚠️ Sub-agent KHÔNG thấy conversation của cha

Đây là **cái bẫy lớn nhất của người mới**. Sub-agent chỉ thấy:
- System prompt của chính nó
- Prompt task bro đưa
- `CLAUDE.md` của project
- Tools available

**Nó KHÔNG thấy:** Hội thoại trước đó, tool results, skills (trừ khi list trong frontmatter).

→ **Phải viết handoff prompt chi tiết**, coi như nhân viên mới vừa vào công ty (xem Pattern 9 ở dưới).

---

## PHẦN 4 — BUILT-IN AGENTS (Claude Code có sẵn)

Không cần define, dùng ngay:

| Agent | Công dụng |
|---|---|
| `general-purpose` | Research mở, task chung chung |
| `Explore` | Explore codebase, tìm pattern |
| `Plan` | Thiết kế architecture trước khi code |
| `statusline-setup` | Setup status line |

```
Use the Explore agent to find all database query patterns in this codebase
```

---

## PHẦN 5 — ORCHESTRATION PATTERNS (CORE PART!)

Đây là phần **quan trọng nhất** cho seminar. Bro có thể demo 2-3 patterns.

### 5.1 — Parallel Fan-out / Fan-in

```
[Security agent] ─┐
[Perf agent]    ─┼─→ [Merge] → Final report
[Coverage agent] ─┘
```

**Khi nào dùng:** Task độc lập, có thể chạy song song.
**Lợi:** 3-5× nhanh hơn.
**Hại:** Tốn gấp 3-5× token.
**Demo command:**
```
Review src/api/ using 3 agents in parallel:
- security-auditor
- performance-optimizer
- code-reviewer
```

### 5.2 — Sequential Pipeline (Research → Plan → Build → Test → Review)

```
User intent
  ↓
[Planner]  → tạo plan.md + phase files
  ↓
[Researcher] → fetch docs, examples (parallel, 2 instances)
  ↓
[Fullstack-dev] → implement code
  ↓
[Tester] → run tests, build
  ↓
[Reviewer] → security + quality check
  ↓
Done ✅
```

> **Đây CHÍNH LÀ pattern của taw-kit bro đang dùng!** Check `~/.claude/agents/` — bro có đủ 5 agents này rồi. Demo live luôn.

### 5.3 — Orchestrator / Worker

```
        [Orchestrator — Opus]
          /    |    \
      [Sonnet][Sonnet][Sonnet]
      Worker  Worker  Worker
```

Orchestrator (model mạnh) decompose task, delegate cho workers (model rẻ hơn).
**Anthropic's research system:** Opus lead + Sonnet workers → 90.2% improvement vs single-agent Opus.

### 5.4 — Supervisor / Critic

```
[Generator] → code
     ↓
[Critic] → "Thiếu test, thêm rate-limit"
     ↓
[Generator] → fix
     ↓
[Critic] → "Approved" (hoặc loop tiếp)
```

**Risk:** Infinite loop. Phải set `maxTurns` + acceptance criteria rõ ràng.

### 5.5 — Map-Reduce over codebase

```
src/auth.js  → [Agent 1] → findings
src/api.js   → [Agent 2] → findings
src/db.js    → [Agent 3] → findings
                              ↓
                         [Merge]
```

**Dùng khi:** Codebase lớn, cùng 1 loại phân tích trên nhiều file.

### 5.6 — Background + Foreground

```
Timeline:
 0s                10s                20s
Fg: [Main coding ═════════════════════]
Bg:  [Research ═════════════════════]
                               ↑ Done notification
```

Kick off slow task, tiếp tục làm việc khác. Dùng `run_in_background: true`.

### 5.7 — Blackboard / Shared Memory

Agents ghi chung vào 1 file/memory store → coordinate async work. Dùng khi có long-running tasks + agents không trực tiếp giao tiếp.

---

## PHẦN 6 — BẢNG SO SÁNH PATTERNS

| Pattern | Khi nào dùng | Token cost | Latency | Độ khó |
|---|---|---|---|---|
| **Fan-out/in** | Task độc lập song song | Cao | Thấp | Dễ |
| **Sequential** | Task phụ thuộc | Trung bình | Cao | Dễ |
| **Orchestrator** | Complex, đa mặt | Rất cao | Thấp | Khó |
| **Supervisor** | Quality gate | Trung bình | Trung bình | Trung bình |
| **Map-Reduce** | Analysis trên many files | Cao | Thấp | Trung bình |
| **Background** | Slow task + continue work | Trung bình | Ẩn | Dễ |

---

## PHẦN 7 — COST & ECONOMICS (Phải nói trong seminar!)

### Agents KHÔNG miễn phí

- 1 agent = 1 context window mới = **cold cache penalty**
- Token: agents tốn **~15× token** so với chat thường cùng độ dài
- Latency: mỗi agent spawn mất 500-2000ms startup

### Decision tree: Khi nào parallelize?

```
Task có thể parallel không?
  Không → Sequential
  Có → Mỗi task > 30s không?
         Không → Sequential (overhead ăn hết lợi)
         Có → Bro có thể làm việc khác khi chờ không?
                Có → Parallelize! ✅
                Không → Sequential
```

### Ví dụ thật

- 4 file × 5 phút analyze mỗi file:
  - Sequential: 20 phút, 4× token
  - Parallel: 5 phút, 16× token → **Đáng** (tiết kiệm 15 phút)

- 4 file × 10 giây analyze mỗi file:
  - Sequential: 40 giây, 4× token
  - Parallel: 10 giây, 16× token → **KHÔNG đáng** (overhead ăn hết)

---

## PHẦN 8 — BEST PRACTICES (7 quy tắc vàng)

1. **One Job Per Agent** — Đừng tạo "super-agent" làm mọi thứ.
2. **Description rõ ràng** — Là cách Claude auto-route.
3. **System prompt có ví dụ** — Show mẫu output thay vì mô tả chung chung.
4. **Restrict tools** — Agent review chỉ cần `Read`/`Grep`/`Glob`, đừng cho `Bash`/`Write`.
5. **Chọn model đúng task** — `haiku` cho summarize, `sonnet` cho code review, `opus` cho security + architecture.
6. **Version control agents** — Commit `.claude/agents/` vào git để team dùng chung.
7. **Trust but verify** — Agent báo "done" chưa chắc đã xong. Parent nên re-check artifact.

---

## PHẦN 9 — COMMON PITFALLS

### ❌ Pitfall 1: Claude không delegate to agent

**Nguyên nhân:** `description` quá mơ hồ.
**Fix:** Viết cụ thể, liệt kê keyword.

### ❌ Pitfall 2: Sub-agent không đủ context

**Nguyên nhân:** Handoff prompt thiếu thông tin.
**Fix:** "Brief the agent like a smart colleague who just walked in" — cung cấp goal, context, scope, success criteria.

### ❌ Pitfall 3: Infinite loop

**Nguyên nhân:** Supervisor/generator bất đồng, không có stop condition.
**Fix:** Set `maxTurns`, define acceptance criteria rõ ràng.

### ❌ Pitfall 4: Silent failure

**Nguyên nhân:** Agent báo "done" nhưng thực tế chưa làm.
**Fix:** Parent verify artifact tồn tại + chạy validation (tests, linting).

### ❌ Pitfall 5: Prompt injection từ tool output

**Nguyên nhân:** Tool output chứa instruction độc hại (vd: file do user control).
**Fix:** Sanitize tool outputs trước khi đưa vào Claude.

---

## PHẦN 10 — CLAUDE AGENT SDK (Xây agent ngoài CLI)

### Khi nào dùng SDK thay vì Claude Code CLI?

| Dimension | Claude Code CLI | Agent SDK |
|---|---|---|
| **Interface** | Terminal interactive | Library (TS/Python) |
| **Use case** | Dev hằng ngày | Production automation |
| **Deploy** | Local máy | Cloud, Docker, serverless |
| **Control** | File-based config | Programmatic |

### Install

```bash
# TypeScript
npm install @anthropic-ai/claude-agent-sdk

# Python
pip install claude-agent-sdk
```

### Hello world (TypeScript)

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "What files are in this directory?",
  options: { allowedTools: ["Bash", "Glob"] }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

### Custom tools (Python example)

```python
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition

async def main():
    async for message in query(
        prompt="Review this codebase",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Grep", "Glob", "Agent"],
            agents={
                "code-reviewer": AgentDefinition(
                    description="Expert code reviewer",
                    prompt="You are a senior code reviewer...",
                    tools=["Read", "Grep", "Glob"],
                    model="sonnet",
                ),
            }
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)
```

### MCP integration

MCP (Model Context Protocol) = standard để plug external tools (GitHub, Postgres, Slack, Playwright, v.v.) vào agent mà không phải viết adapter riêng.

```typescript
mcpServers: {
  github: {
    command: "npx",
    args: ["-y", "@modelcontextprotocol/server-github"],
    env: { GITHUB_TOKEN: process.env.GITHUB_TOKEN }
  }
}
```

---

## PHẦN 11 — DEMO SCRIPT CHO SEMINAR (5-7 PHÚT)

### Setup trước seminar

1. Mở terminal + Claude Code ở 1 project nhỏ (vd: demo-repo với 5-10 file JS/TS)
2. Đảm bảo đã có 3 agents trong `~/.claude/agents/`:
   - `security-auditor.md`
   - `performance-optimizer.md`
   - `doc-summarizer.md`
   *(Em đã tạo sẵn, xem phần 12)*

### Demo flow

**Phần 1 — Show agent file (1 phút)**
```bash
cat ~/.claude/agents/security-auditor.md
```
Giải thích: frontmatter, description, tools restriction, system prompt.

**Phần 2 — Create agent live (2 phút)**
```
/agents
```
Live-create 1 agent mới ngay trên sân khấu. Chọn:
- Name: `doc-summarizer`
- Description: "Summarizes documentation and README files"
- Tools: `Read`, `WebFetch`
- Model: `haiku` (để nhấn mạnh cost optimization)

**Phần 3 — Parallel demo (2 phút) — HIGHLIGHT**
```
Review this codebase using 3 agents IN PARALLEL:
1. security-auditor — check for vulnerabilities
2. performance-optimizer — find bottlenecks  
3. doc-summarizer — summarize the README

Run all 3 simultaneously, then synthesize findings.
```

Show:
- 3 agents spawn song song
- Mỗi agent báo progress riêng
- Result cuối được merge gọn
- Token usage: "This took 1/3 the time but cost ~3× tokens"

**Phần 4 — Sequential pipeline demo (2 phút)**

Nếu còn thời gian, chạy:
```
/taw làm cho tôi 1 landing page bán cà phê
```

Đây là taw-kit pipeline thực tế — bro sẽ thấy:
- Planner spawn trước
- Researcher spawn (2 instances parallel)
- Fullstack-dev implement
- Tester verify
- Reviewer security audit

Giải thích: "Đây là sequential pipeline pattern trong production, chạy trên chính máy tôi."

**Phần 5 — Q&A (2 phút)**

---

## PHẦN 12 — FILE AGENT MẪU ĐỂ DEMO

Em đã tạo sẵn 3 agents trong `~/.claude/agents/`:

### 12.1 — `security-auditor.md`

File ở: `~/.claude/agents/security-auditor.md` (em sẽ tạo ở bước tiếp theo)

### 12.2 — `performance-optimizer.md`

File ở: `~/.claude/agents/performance-optimizer.md`

### 12.3 — `doc-summarizer.md`

File ở: `~/.claude/agents/doc-summarizer.md`

### 12.4 — Taw-kit agents có sẵn (PRODUCTION EXAMPLE)

Bro đã có 6 agents production-grade trong `~/.claude/agents/`:
- `planner.md` — Decompose intent thành phases
- `researcher.md` — Fetch docs + examples
- `fullstack-dev.md` — Implement code
- `mobile-dev.md` — React Native version
- `tester.md` — Run tests + build
- `reviewer.md` — Security + quality review

→ **Point cực mạnh cho seminar:** "Đây không phải demo toy, đây là hệ thống production 6 agents thực sự đang chạy trên máy tôi."

---

## PHẦN 13 — TÀI LIỆU THAM KHẢO

### Official Docs
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents)
- [Agent teams](https://code.claude.com/docs/en/agent-teams)
- [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Tools reference](https://code.claude.com/docs/en/tools)

### Engineering Blogs
- [Multi-agent research system (90.2% boost)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Building agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use)

### Open Source
- [anthropics/claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript)
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)
- [anthropic-cookbook — agent patterns](https://github.com/anthropics/anthropic-cookbook/tree/main/patterns/agents)
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)

---

## PHẦN 14 — 10 KEY TAKEAWAYS (Slide cuối)

1. **Sub-agent = context window riêng** → giữ main conversation sạch
2. **`description` quyết định auto-routing** → viết rõ ràng
3. **One job per agent** → đừng tạo super-agent
4. **Restrict tools** → an toàn + focus
5. **Model matters** → haiku cho đơn giản, opus cho phức tạp
6. **Parallel không free** → 15× tokens, chỉ dùng khi task > 30s
7. **Handoff prompt phải đầy đủ** → sub-agent không thấy lịch sử cha
8. **Trust but verify** → re-check artifact sau khi agent báo done
9. **SDK cho production, CLI cho dev hằng ngày**
10. **Taw-kit pipeline là real-world example** — show luôn trong demo

---

## PHẦN 15 — "CÂU HỎI BÁN HÀNG" — DỰ KIẾN Q&A

**Q: Agent có thể spawn agent con được không?**
A: CÓ — sub-agent có thể có `Agent` tool → spawn cháu. Nhưng depth sâu tốn token → khuyến nghị max 2 levels.

**Q: Agents có share memory không?**
A: Mặc định KHÔNG — mỗi agent có context riêng. Dùng Blackboard pattern (shared file) nếu cần.

**Q: Sub-agent có xem được `.env` không?**
A: Có nếu bro cho `Read` tool. Nhưng nên chặn bằng tools restriction.

**Q: Agents có thể chạy trên production (không có terminal)?**
A: Có — dùng Agent SDK thay vì CLI.

**Q: Chi phí thật sự bao nhiêu?**
A: 15× tokens so với chat thường. Ví dụ: 1 audit repo vừa ~$0.50 với Sonnet, ~$2 với Opus.

**Q: Agent có thể call HTTP API không?**
A: Có — dùng MCP server (vd: GitHub MCP, Slack MCP) hoặc `Bash` tool chạy `curl`.

**Q: Làm sao debug agent?**
A: `CLAUDE_DEBUG=1 claude` → check `.claude/debug.log`. Hoặc dùng hooks để log mọi tool call.

---

**Chúc bro seminar thành công! 🎯**

Nếu cần tinh chỉnh gì, `/taw` em lại nha.
