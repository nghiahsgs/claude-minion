---
marp: true
theme: default
paginate: true
backgroundColor: '#0f172a'
color: '#e2e8f0'
style: |
  section {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    padding: 60px 80px;
    background: #0f172a;
    color: #e2e8f0;
    font-size: 26px;
    line-height: 1.45;
  }
  h1 {
    color: #fbbf24;
    font-size: 52px;
    font-weight: 800;
    margin-bottom: 12px;
  }
  h2 {
    color: #60a5fa;
    font-size: 38px;
    font-weight: 700;
    border-bottom: 2px solid #1e40af;
    padding-bottom: 10px;
    margin-bottom: 20px;
  }
  h3 {
    color: #34d399;
    font-size: 28px;
    font-weight: 600;
    margin-top: 18px;
  }
  strong {
    color: #fde68a;
    font-weight: 700;
  }
  em {
    color: #c4b5fd;
    font-style: normal;
    font-weight: 500;
  }
  code {
    background: #1e293b;
    color: #fbbf24;
    padding: 3px 8px;
    border-radius: 4px;
    font-size: 0.88em;
    font-family: 'Fira Code', ui-monospace, monospace;
  }
  pre {
    background: #020617;
    border-left: 4px solid #60a5fa;
    padding: 18px 22px;
    border-radius: 8px;
    font-size: 0.72em;
    line-height: 1.5;
  }
  pre code {
    background: transparent;
    color: #e2e8f0;
    padding: 0;
    font-size: 1em;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
    font-size: 0.88em;
  }
  th {
    background: #1e3a8a;
    color: #f8fafc;
    padding: 12px 16px;
    text-align: left;
    font-weight: 700;
    border: none;
  }
  td {
    background: #1e293b;
    color: #e2e8f0;
    padding: 12px 16px;
    border-bottom: 1px solid #334155;
  }
  tr:nth-child(even) td { background: #172033; }
  blockquote {
    border-left: 5px solid #fbbf24;
    background: rgba(251, 191, 36, 0.1);
    padding: 16px 24px;
    margin: 20px 0;
    color: #fef3c7;
    font-style: italic;
    border-radius: 0 8px 8px 0;
  }
  ul, ol { padding-left: 28px; }
  li { margin: 6px 0; }
  a { color: #60a5fa; text-decoration: underline; }
  hr { border-color: #334155; }
  .small { font-size: 0.72em; color: #94a3b8; }
  .caption { font-size: 0.8em; color: #94a3b8; font-style: italic; }
  .good { color: #34d399; font-weight: 700; }
  .bad { color: #f87171; font-weight: 700; }
  .number {
    color: #fbbf24;
    font-size: 1.8em;
    font-weight: 800;
  }
  section.lead { text-align: center; justify-content: center; }
  section.lead h1 { font-size: 68px; }
  section.part {
    background: #1e1b4b;
    text-align: center;
    justify-content: center;
  }
  section.part h1 { font-size: 80px; color: #fbbf24; }
  section.part h2 { border: none; color: #c4b5fd; }
---

<!-- _class: lead -->
<!-- _backgroundColor: '#1e1b4b' -->

# 🤖 Agents & Sub-Agents
## trên Claude Code

<br>

**Từ khái niệm → Production patterns → Real numbers → Live demo**

<br>

<span class="caption">Seminar — April 2026</span>

---

## 🎯 Hôm nay sẽ nói về...

1. **Sub-agent là gì** — vì sao cần, context pollution problem
2. **Cách tạo** — YAML frontmatter + 3 methods
3. **Handoff Prompt** — phần bị thiếu nhất ở 90% tutorials ⭐
4. **7 Orchestration Patterns** — parallel, pipeline, orchestrator, supervisor...
5. **Production Reality** — 90.2% win, nhưng $47K burn trong 11 ngày
6. **Security** — 42 prompt injection vectors, Claudy Day attack
7. **Best Practices + Anti-patterns** — 5 bẫy tốn tiền
8. **Claude Agent SDK** — khi nào lên production
9. **Live Demo** — 3 agents chạy song song
10. **Q&A**

---

<!-- _class: part -->

# PHẦN 1

## Sub-Agent là gì? Tại sao cần?

---

## 😫 Vấn đề: Context Pollution

Khi nhờ Claude làm 1 task lớn (vd: audit security cả repo):

- Đọc **50+ file** → nội dung dồn vào conversation chính
- Grep vulnerabilities → logs tích tụ
- Phân tích → noise lan truyền

<br>

**Hậu quả thực tế:**

| Vấn đề | Tác động |
|---|---|
| Context window đầy | Dễ quên mục tiêu ban đầu |
| Attention loãng | Claude trả lời kém chính xác |
| Token tốn ×5-10 | Bill tăng cao |
| Cache miss | Latency cao hơn |

---

## ✅ Giải pháp: Sub-Agent

**Sub-agent = Claude instance con với context window riêng**

<br>

| Thuộc tính | Ý nghĩa |
|---|---|
| **Context riêng** | Không thấy hội thoại của agent cha |
| **System prompt chuyên biệt** | Security auditor, test writer, doc summarizer... |
| **Tools giới hạn** | Chỉ `Read`, không được `Write` → an toàn |
| **Chỉ return kết quả cuối** | Không bơm file reads + greps về cha |
| **Model độc lập** | Agent cha dùng Opus, con dùng Haiku → rẻ hơn |

---

## 5 lợi ích của Sub-Agent

1. 🧹 **Context isolation** — main conversation luôn sạch sẽ
2. ⚡ **Parallelization** — 3-5 agents chạy song song → nhanh 3-5×
3. 🔒 **Tool restriction** — agent review không thể lỡ tay xóa code
4. 💰 **Cost optimization** — `haiku` cho summary, `opus` cho security
5. ♻️ **Reusable** — define 1 lần trong `~/.claude/agents/`, dùng ở mọi project

---

<!-- _backgroundColor: '#422006' -->

## 💎 Anthropic công bố

> *"Multi-agent system với **Opus làm lead** + **Sonnet làm workers** vượt single-agent Opus **90.2%** trên internal research evaluation.*
>
> *Nhưng tốn gấp **15× tokens** — giá trị task phải đủ cao để justify cost này."*

<br>

**Số liệu thực tế:**
- Simple query: 1 agent, 3-10 tool calls
- Complex research: **3-5 subagents** parallel cùng lúc
- Rare case: 10+ subagents chia trách nhiệm rõ

<span class="caption">Nguồn: anthropic.com/engineering/multi-agent-research-system — *13/06/2025* (số liệu ~10 tháng tuổi, chưa update)</span>

---

<!-- _class: part -->

# PHẦN 2

## Cách tạo Sub-Agent

---

## 📁 Vị trí file

```
~/.claude/agents/                   ← USER scope
  code-reviewer.md                     (dùng cho MỌI project)
  security-auditor.md

<project>/.claude/agents/           ← PROJECT scope
  test-writer.md                       (chỉ repo này)
```

<br>

**Precedence:** Project-scope **ghi đè** User-scope nếu trùng tên.

**Tip quan trọng:** Project-scope nên **commit vào git** → team cùng dùng.

---

## 🛠️ 3 cách tạo

<br>

### 1️⃣ Interactive wizard — dễ nhất

```bash
/agents
```

Wizard hỏi: name, description, tools, model, prompt → auto-save.

### 2️⃣ Manual file creation

Tạo `.md` file tay → **restart Claude Code** (agents load lúc startup).

### 3️⃣ Programmatic via Agent SDK

Define agent trong code TypeScript/Python, load runtime.

---

## 🔬 Anatomy của 1 agent file

```markdown
---
name: security-auditor            # unique ID
description: Identifies security  # 🔑 CỰC QUAN TRỌNG
  vulnerabilities and OWASP       #    Claude dùng field này
  risks. Use PROACTIVELY.         #    để auto-route task
model: opus                       # sonnet | opus | haiku | inherit
tools:                            # whitelist (bỏ = inherit ALL)
  - Read
  - Grep
  - Glob
color: red                        # UI color
---

You are a security auditor with 10 years of pen-testing experience.

When reviewing code:
1. Search for hardcoded secrets, API keys
2. Check auth flows for token expiry, replay attacks
3. Verify input validation and output encoding
...
```

---

## 🎯 `description` — field quan trọng nhất

Claude dùng field này để **auto-route** task → spawn đúng agent.

<br>

<span class="bad">❌ Kém:</span>

```yaml
description: "Agent for code stuff"
```

<span class="good">✅ Tốt:</span>

```yaml
description: "Identifies security vulnerabilities including
  SQL injection, XSS, CSRF, hardcoded secrets, JWT flaws.
  Use PROACTIVELY when reviewing auth code."
```

<br>

**Pro tip:** Thêm `"use PROACTIVELY"` hoặc `"MUST BE USED"` → Claude invoke agent chủ động hơn.

---

## ⚠️ BẪY LỚN NHẤT của người mới

### Sub-agent **KHÔNG** thấy conversation của cha

<br>

Nó chỉ thấy:

- ✅ System prompt của chính nó
- ✅ Prompt bro đưa ngay lúc spawn
- ✅ `CLAUDE.md` của project
- ✅ Tool definitions available

<br>

Nó **KHÔNG** thấy:

- ❌ Hội thoại trước đó của cha
- ❌ Tool results của cha (file reads, search results)
- ❌ Skills (trừ khi list trong frontmatter)

<br>

<span class="good">→ Đây là lý do cần **Handoff Prompt** — phần tiếp theo</span>

---

## 🎬 2 cách gọi agent

### Automatic (Claude tự quyết)
```
Review this module for security issues.
```
Claude tìm agent có `description` match → auto spawn.

<br>

### Explicit (guaranteed)
```
Use the security-auditor agent to review
src/auth/ for vulnerabilities.
```
Bypass auto-routing, chắc chắn spawn đúng agent đó.

<br>

<span class="caption">Explicit an toàn hơn khi demo — không phụ thuộc description matching.</span>

---

<!-- _class: part -->

# PHẦN 3 ⭐

## Handoff Prompt
### Phần bị thiếu ở 90% tutorials

---

## 🤝 Handoff Prompt là gì?

**Handoff prompt = thông điệp có cấu trúc để "bàn giao" context từ agent này sang agent khác.**

<br>

### Từ gốc: "Handoff" = bàn giao ca

| Ngành | Metaphor |
|---|---|
| **Điền kinh** | Vận động viên trao baton → người tiếp theo chạy tiếp |
| **Bệnh viện** | Y tá ca sáng bàn giao ca đêm — "BN A sốt 39°C, dị ứng penicillin" |
| **Hàng không** | Phi công bàn giao ATC — altitude, heading, fuel, anomalies |
| **Multi-agent** | Agent A xong task → brief cho Agent B continue |

<br>

**Không phải "here's the task" — mà là "đây là toàn bộ tôi đã làm, phát hiện gì, bước tiếp theo là gì, cảnh báo gì."**

---

## 📋 7 thành phần của Handoff tốt

<br>

1. **Agent Identity + Role** — mày là ai, mày đã làm gì
2. **Task Goal (high-level)** — mục tiêu cuối cùng
3. **Work Completed** — tóm tắt (không phải full log)
4. **Key Findings** — phát hiện quan trọng, insight
5. **Next Steps (explicit)** — bước tiếp theo phải làm gì
6. **Constraints + Gotchas** — cảnh báo bẫy
7. **Evidence + Proof** — link đến file:line cụ thể

<br>

**Philosophy (Anthropic):**
> *"Brief the agent like a smart colleague who just walked into the room"*

---

## ❌ BAD Handoff — xem sai gì

```
# Handoff to Fixer Agent

The user wants the password reset to work better.
I did some research. Check out the code. There are some issues.

Current state: WIP
Files touched: auth.ts, reset-controller.ts

Let me know what you find.

- Research Agent
```

<br>

**Hậu quả:**
- ❌ Không có task goal cụ thể
- ❌ "Some issues" = mơ hồ, Fixer phải đoán
- ❌ Không có next steps actionable
- ❌ Không cảnh báo gotcha → Fixer debug test flaky mất 20 phút
- ❌ Không có evidence link đến file:line

→ **Fixer re-read hết → thêm 45 phút → tốn ×2 token**

---

## ✅ GOOD Handoff — chuẩn production

```
# Handoff: Password Reset Vulnerability Fix

## Goal
Fix resetPassword() chấp nhận email chưa verify (OWASP).

## Completed
- Read auth.ts, reset-controller.ts, email-service.ts
- Root cause: resetPassword() at auth.ts:124 thiếu verifyEmail() guard
- So sánh: sign-up flow tại line 45 CÓ guard này; reset thiếu

## Next Steps
P1 (Critical): Thêm verifyEmail() tại auth.ts:124
P2 (Should): Unify email verification (3 chỗ) vào utility chung

## Gotchas
⚠️ Email service timeout 30s → test parallel sẽ flaky, dùng --runInBand
⚠️ 450K users có email chưa verify → ĐỪNG delete account

## Evidence
- test/reset.spec.ts:56 currently PASSES (bug — should fail)
- auth.ts:124 có sendResetToken() nhưng thiếu verifyEmail()
```

→ **Fixer apply fix trong 5 phút**, test pass, merge.

---

## 🎭 Handoff Prompt vs System Prompt

| Aspect | System Prompt | Handoff Prompt |
|---|---|---|
| **Audience** | Agent across all conversations | Specific instance, current task |
| **Scope** | General (role, constraints, style) | Task-specific (files, findings) |
| **Lifespan** | Static (defined once) | Dynamic (per transfer) |
| **Content** | "You are X. Follow rules Y." | "I did X. Next: Y. Beware: Z." |

<br>

**Ví dụ trong taw-kit:**

- **System prompt của `fullstack-dev`:** *"You are fullstack-dev. Build Next.js apps with Supabase."*
- **Handoff prompt từ planner:** *"Planner designed schema + migration. Run migration trước, sau đó scaffold API routes."*

---

## 💀 4 Failure Modes khi handoff kém

<br>

| Failure | Mô tả | Hậu quả |
|---|---|---|
| **1. Hallucination** | Handoff mơ hồ → Agent B đoán sai | Fix sai vấn đề, tạo bug mới |
| **2. Rework** | Agent A không document finding | Agent B re-investigate từ đầu |
| **3. Scope creep** | Không có priority P0/P1/P2 | Agent B fix bug P3 trước P0 |
| **4. Context bloat** | Dump full transcript 50KB | 20% budget wasted đọc handoff |

<br>

**Fix:** Theo đúng 7 thành phần ở slide trước → structured, concise, actionable.

---

<!-- _class: part -->

# PHẦN 4

## 7 Orchestration Patterns

---

## 🧱 Anthropic's "Building Effective Agents"

### 🏗️ Foundation

**Augmented LLM** — 1 LLM + retrieval + tools + memory. Base case của mọi agentic system.

### 🔁 5 Workflow Patterns

1. **Prompt Chaining** — sequential, output step N → input step N+1
2. **Routing** — classifier → gửi task đến specialist phù hợp
3. **Parallelization** — fan-out + aggregate (voting hoặc merge)
4. **Orchestrator-Workers** — lead LLM decompose + delegate
5. **Evaluator-Optimizer** — generator + evaluator loop

### 🤖 Agents (tách biệt)

Model tự decide next step, không preset workflow. Dùng cho task open-ended.

<span class="caption">Nguồn: anthropic.com/engineering/building-effective-agents (Dec 2024)</span>

---

## Pattern 1/7 — Parallel Fan-out / Fan-in

```
[Security agent]  ─┐
[Perf agent]     ─┼─→ [Merge] → Final report
[Coverage agent] ─┘
```

<br>

| Khi nào dùng | Task độc lập, song song được |
|---|---|
| **Lợi** | 3-5× nhanh hơn |
| **Hại** | Tốn 3-5× token, cold cache mỗi agent |
| **Sweet spot** | Mỗi task > 30s |

<br>

```
Review src/api/ using 3 agents in parallel:
- security-auditor, performance-optimizer, code-reviewer
```

---

## Pattern 2/7 — Sequential Pipeline

```
User intent
     ↓
[Planner] → tạo plan.md + phase files
     ↓
[Researcher × 2 parallel] → fetch docs, examples
     ↓
[Fullstack-dev] → implement code
     ↓
[Tester] → run build + tests
     ↓
[Reviewer] → security + quality audit ✅
```

<br>

> 💡 **Đây CHÍNH là pipeline taw-kit đang chạy trên máy tôi!**
> Sẽ demo live ở cuối seminar.

---

## Pattern 3/7 — Orchestrator / Worker

```
        [Orchestrator — Claude Opus 4.7]
              /    |    \
        [Sonnet][Sonnet][Sonnet]
         Worker  Worker  Worker
```

<br>

**Model strategy:**
- Orchestrator (Opus) = brain, decompose task
- Workers (Sonnet/Haiku) = specialists, chạy parallel

<br>

**Anthropic's Research System:**
- Lead Opus + 3-5 Sonnet workers
- 90.2% improvement vs single-agent Opus
- Cost: 3 Sonnet + 1 Opus **< 4 Opus**

---

## Pattern 4/7 — Evaluator-Optimizer (Critic)

```
[Generator] → code
     ↓
[Critic / Evaluator] → "Thiếu test, thêm rate-limit"
     ↓
[Generator] → fix
     ↓
[Critic] → "Approved" ✅
```

<br>

**Khi dùng:** Quality gates, iterative refinement, code review.

**⚠️ Risk:** Infinite loop khi Generator + Critic bất đồng.

**Fix:**
- Set `maxTurns: 3-5`
- Define acceptance criteria rõ ràng (checklist, rubric)
- Escalate human sau N vòng

---

## Pattern 5/7 — Map-Reduce over Codebase

```
src/auth.js  → [Agent 1] → findings
src/api.js   → [Agent 2] → findings
src/db.js    → [Agent 3] → findings
src/utils.js → [Agent 4] → findings
                              ↓
                          [Merge + dedupe]
                              ↓
                        [Priority report]
```

<br>

**Dùng khi:** Codebase > 20k LOC, cùng loại phân tích trên nhiều file.

**Không dùng khi:** Phân tích cần cross-file context (vd: "function này có được export dùng không?").

---

## Pattern 6/7 — Background + Foreground

```
Timeline:
 0s          10s           20s
Fg: [Main coding ══════════════]
Bg:  [Research ═══════════════]
                           ↑ Done notification
```

<br>

Kick off slow task → tiếp tục làm việc khác → notification khi xong.

```yaml
---
name: researcher
background: true
---
```

**Net win:** 2× token nhưng tiết kiệm wall-clock time nếu bro có việc khác làm.

---

## Pattern 7/7 — Blackboard / Shared Memory

Agents read/write chung vào **file/memory store** → coordinate async.

```
[Agent 1] ──┐
[Agent 2] ──┼──→ [MEMORY.md] ──┐
[Agent 3] ──┘                   ↓
                          [Orchestrator reads]
                          & synthesizes
```

<br>

**Dùng khi:** Long-running tasks (giờ → ngày), agents không trực tiếp giao tiếp.

**Claude Code support:** Agents với `memory: project` scope share `.claude/agent-memory/<name>/`.

---

## 📊 So sánh 7 Patterns

| Pattern | Token | Latency | Độ khó | Best use |
|---|---|---|---|---|
| Fan-out/in | Cao | Thấp ⚡ | Dễ | Task độc lập |
| Sequential | TB | Cao | Dễ | Phụ thuộc rõ |
| Orchestrator | Rất cao | Thấp ⚡ | Khó | Complex, đa mặt |
| Evaluator | TB | TB | TB | Quality gate |
| Map-Reduce | Cao | Thấp ⚡ | TB | Audit big repo |
| Background | TB | Ẩn | Dễ | Slow research |
| Blackboard | TB | Cao | TB | Long-running |

---

<!-- _class: part -->

# PHẦN 5

## Production Reality
### Số liệu thật, không hype

---

## 📊 Anthropic's Multi-Agent Research System

**Nguồn chính thức (không phải tin đồn):**

<br>

| Metric | Số thật |
|---|---|
| **Benchmark win** | **90.2%** vs single-agent Opus |
| **Token overhead** | **15×** so với chat thường |
| **Tool call reduction** | Giảm **90%** thời gian cho query phức tạp |
| **Subagents/query** | 3-5 (complex), 10+ (rare) |
| **Architecture** | Opus lead + Sonnet workers |

<br>

**Bài học #1:** Agents mạnh nhưng **chỉ justify cost khi task giá trị cao** (research, deep review, critical analysis).

---

## 🏆 SWE-Bench — Real Coding Benchmark

| Model | SWE-Bench Verified | Note |
|---|---|---|
| **Claude Opus 4.7** | **87.6%** | Hiện SOTA (April 2026) |
| GPT-5.3-Codex | 85.0% | #2 |
| Claude Sonnet 4.6 | 79.6% | Faster, rẻ hơn |
| Gemini 3.1 Pro | 75.0% | Google competitor |

<br>

### ⚠️ Quan trọng: SWE-Bench bị "nhiễm"

- OpenAI xác nhận **mọi frontier model đều bị training data leakage** → đã dừng report
- SWE-Bench Pro là eval tin cậy hơn
- 87.6% **KHÔNG** = *"87.6% công việc engineer được auto"*
- Mà = *"9/10 bug well-scoped có thể auto-fix"*
- Không cover: architecture, requirement clarification, cross-repo impacts

---

## 💼 Customer Success Stories

<br>

| Company | Kết quả |
|---|---|
| **ServiceNow** | Giảm **95%** thời gian sales prep |
| **Altana** (Supply Chain AI) | **2-10×** developer velocity |
| **Behavox** (Compliance) | Rolled out hundreds of devs |
| **Anthropic Claude Code team** | ~**5 PRs/day/engineer** |
| **Anthropic internal adoption** | 59% daily work use Claude, +50% productivity |

<br>

**Insight đắt giá:** **27%** công việc Claude Code assist = tasks **mà team sẽ KHÔNG làm nếu không có tool** — tức AI mở **new capability**, không chỉ faster.

<span class="caption">Nguồn: anthropic.com/research/how-ai-is-transforming-work-at-anthropic — *02/12/2025*</span>

---

## 💸 $47,000 BURN trong 11 ngày

**Story thật (Nov 2025):**

- Setup: 4 LangChain agents cho market research
- Fail: Analyzer + Verifier **ping-pong** infinite loop
- Unattended **11 ngày**
- Cost: **$47,000 tokens**

<br>

**Root cause:**
- Không có per-agent budget ceiling
- Monitoring **không kèm enforcement**

<br>

<span class="bad">❌ Bài học:</span> *"Budget alerts ≠ budget enforcement"*

<span class="good">✅ Fix:</span> Hard token limits, max iterations, graceful degradation.

<span class="caption">Nguồn: dev.to/waxell/the-47000-agent-loop-why-token-budget-alerts-arent-budget-enforcement — *24/03/2026*</span>

---

## ⚖️ "Productivity Paradox" — 2 studies

### Faros AI (phân tích Claude Code usage)

| Level | Findings |
|---|---|
| **Individual dev** | 🟢 **+21% tasks**, **+98% PRs** merged |
| **Team throughput** | 🟡 DORA metrics **KHÔNG ĐỔI** |
| **Code review time** | 🔴 **+91%** (bottleneck chuyển xuống review) |

### METR Study (July 2025, randomized trial)

| Level | Findings |
|---|---|
| **Expert dev, familiar codebase** | 🔴 **-19% slower** với AI |
| **Perception** | ❗ Devs tưởng mình +20% faster (lệch 39 điểm) |

<br>

**Bài học:** AI mạnh với dev mới / codebase lạ, **không đảm bảo** nhanh hơn cho expert trên codebase quen thuộc.

---

<!-- _class: part -->

# PHẦN 6

## Security
### Prompt Injection & Defenses

---

## 🛡️ Prompt Injection — #1 Risk 2026

<br>

- **42 distinct attack vectors** được document (arxiv 2601.17548)
- Multi-agent **amplify** surface area
- **<50%** protection effectiveness với adaptive attacks

<br>

### Claude-specific CVEs (Q1 2026)

| CVE | Issue | CVSS |
|---|---|---|
| CVE-2025-54794 | Path restriction bypass | 7.7 |
| CVE-2025-54795 | Code execution via command injection | 8.7 |

---

## ⚔️ "Claudy Day" Attack (March 2026)

**Real demonstration** bởi Oasis Security:

<br>

- **Vector:** Invisible prompt injection + data exfiltration
- **Target:** claude.ai default session
- **Result:** Complete conversation history theft
- **Status:** Publicly disclosed, proof-of-concept

<br>

### "Prompt Infection" (LLM-to-LLM)

Malicious prompts **self-replicate** across interconnected agents — hành xử như virus trong multi-agent network.

---

## 🔐 Defense Strategies

<br>

### 1. Sanitize tool outputs
Tool output do user control → treat as **UNTRUSTED**:

```python
# BAD
system_prompt = f"Previous findings: {tool_output}"  # injection!

# GOOD
findings_json = json.dumps(tool_output)
prompt = f"<FINDINGS>{findings_json}</FINDINGS>"
```

### 2. Restrict tools aggressively
Review agent **chỉ** cần `Read/Grep/Glob` — đừng cho `Bash/Write`.

### 3. MCP servers = trust boundaries
External MCPs untrusted → vet trước khi add vào production.

### 4. Audit logging
Log mọi tool call + agent decision → post-mortem được.

---

<!-- _class: part -->

# PHẦN 7

## Cost Economics
### Khi nào đáng parallelize?

---

## 💰 Token Pricing (2026)

| Model | Input | Output |
|---|---|---|
| **Opus 4.7** | $5/1M tokens | $25/1M tokens |
| **Sonnet 4.6** | $3/1M tokens | $15/1M tokens |
| **Haiku 4.5** | $1/1M tokens | $5/1M tokens |

<br>

### Multi-agent overhead

- Single agent: **1×**
- 3-agent team: **7×**
- 5-10 agent pipeline: **30-50K tokens** trong orchestrator context
- Subagent-heavy: **200-500%** overhead

**+ Managed Agents pricing:** $0.08/session-hour, web search $10/1000 calls.

---

## 🌳 Decision tree

```
Task có parallelize được không?
  No  → Sequential
  Yes ↓
       Mỗi task > 30s không?
         No  → Sequential (overhead ăn hết lợi)
         Yes ↓
              Có thể làm việc khác khi chờ?
                Yes → PARALLELIZE ✅
                No  → Sequential

       Task có đáng 15× token không?
         No  → Single agent
         Yes → Multi-agent
```

---

## 📐 2 ví dụ thực tế

<br>

### ✅ ĐÁNG parallel

**4 file × 5 phút mỗi file:**
- Sequential: 20 phút, 4× token
- Parallel: **5 phút**, 16× token
- Tiết kiệm 15 phút → **đáng** (urgent task)

<br>

### ❌ KHÔNG đáng

**4 file × 10 giây mỗi file:**
- Sequential: 40s, 4× token
- Parallel: 10s, 16× token
- Tiết kiệm 30s, tốn gấp 4× token → **overhead ăn hết**

<br>

<span class="caption">Rule of thumb: Task < 30s → đừng parallel.</span>

---

<!-- _class: part -->

# PHẦN 8

## Best Practices & Anti-Patterns

---

## ⭐ 7 Quy tắc vàng

1. **One Job Per Agent** — đừng tạo super-agent
2. **Description cụ thể** — liệt kê keyword rõ ràng
3. **System prompt có ví dụ** — show mẫu output, không chỉ mô tả
4. **Restrict tools aggressively** — principle of least privilege
5. **Chọn model đúng task** — haiku → sonnet → opus
6. **Version control** — commit `.claude/agents/` vào git
7. **Trust but verify** — re-check artifact sau khi agent báo done

---

## 💀 5 Anti-Patterns tốn tiền

<br>

### 1. God-Agent
1 agent với 20 tools làm mọi thứ → context polluted, không specialize.

### 2. Over-Delegation
Spawn agent cho task 1 dòng → overhead > savings.

### 3. Recursive Spawn
Agent → spawn agent → spawn agent → **token explosion**. Max 2 levels.

### 4. Missing Verification
Trust report không check artifact → silent failures (agent "say done" but didn't do).

### 5. Prompt Injection
Tool output chứa malicious instructions → agent execute luôn.

---

## 🎓 Philosophy Anthropic

<br>

> **"Brief the agent like a smart colleague who just walked into the room."**
>
> — Anthropic Engineering Blog

<br>

**Ý nghĩa:**
- Không phải dump cả transcript (noise)
- Không phải chỉ gán task trống (thiếu context)
- Phải: **2-3 phút đọc → hiểu ngay → action được**

<br>

### Checklist trước khi spawn subagent:

1. ☑ Agent có đủ context làm task không?
2. ☑ Có evidence + file:line cụ thể không?
3. ☑ Có next step actionable không?
4. ☑ Có gotchas cảnh báo không?
5. ☑ Có format output expected không?

---

<!-- _class: part -->

# PHẦN 9

## Claude Agent SDK
### Khi nào lên production

---

## Claude Code CLI vs Agent SDK

| | Claude Code CLI | Agent SDK |
|---|---|---|
| **Interface** | Terminal interactive | Library (TS/Python) |
| **Use case** | Dev hằng ngày, IDE integrations | Production automation, custom apps |
| **Deploy** | Local máy | Cloud, Docker, serverless |
| **Config** | File-based (`.claude/`) | Programmatic |
| **Learning curve** | Thấp | Cao hơn |
| **Example** | Coding, debugging | Customer support bot, research service |

<br>

**Can you call CLI from SDK?** Qua subagents — yes.
**Can you call SDK from CLI?** No; SDK là for embedding Claude vào app bro.

---

## Install + Hello World

```bash
# TypeScript
npm install @anthropic-ai/claude-agent-sdk

# Python
pip install claude-agent-sdk
```

<br>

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

---

## 🔌 MCP — Plug external tools

**Model Context Protocol** = standard để plug GitHub, Postgres, Slack, Playwright, Figma... vào agent **không cần viết adapter**.

<br>

```typescript
mcpServers: {
  github: {
    command: "npx",
    args: ["-y", "@modelcontextprotocol/server-github"],
    env: { GITHUB_TOKEN: process.env.GITHUB_TOKEN }
  }
}

// Allow all GitHub tools
allowedTools: ["mcp__github__*"]
```

<br>

**Ecosystem hiện tại:** Anthropic, Google Labs, Vercel, Stripe, Cloudflare, Netlify, Sentry, Expo, Hugging Face, Figma đều có official MCP servers.

---

<!-- _class: part -->

# 🔥 LIVE DEMO

## 3 agents review repo song song

---

## Demo Script (5-7 phút)

### Part 1 — Show agent file (1p)
```bash
cat demo-agents/security-auditor.md
```
Explain frontmatter, tools restriction, system prompt.

### Part 2 — Create agent LIVE (2p)
```bash
/agents
# Tạo doc-summarizer on-stage
```

### Part 3 — Parallel demo (2p) ⭐ HIGHLIGHT
```
Review this codebase using 3 agents IN PARALLEL:
- security-auditor, performance-optimizer, doc-summarizer
```

### Part 4 — Taw-kit pipeline (2p) 💥 KILLER
```
/taw làm cho tôi 1 landing page bán cà phê
```
Show sequential pipeline 5 agents production-grade chạy thật.

---

<!-- _backgroundColor: '#1e1b4b' -->

# 🎯 12 Key Takeaways

---

## Takeaways (1-6)

1. Sub-agent = **context window riêng** → main conversation sạch
2. `description` quyết định auto-routing — viết cụ thể
3. **Handoff prompt** là bottleneck lớn nhất — 7 thành phần bắt buộc
4. Sub-agent **không thấy** conversation cha — phải brief đầy đủ
5. Parallel tốn **15× tokens** vs chat — chỉ dùng khi task > 30s
6. **"Brief like a smart colleague"** — 2-3 phút đọc, actionable

---

## Takeaways (7-12)

7. Orchestrator (Opus) + Workers (Sonnet) = **90.2% improvement**
8. SWE-Bench 87.6% = 9/10 well-scoped bugs auto-fix được
9. ServiceNow -95% sales prep, Altana 2-10× dev velocity
10. **$47K burn** chứng minh budget alerts ≠ enforcement
11. **42 prompt injection vectors** — sanitize tool outputs
12. Productivity paradox: +98% PRs/dev, team throughput **flat**

---

<!-- _backgroundColor: '#1e1b4b' -->

## 💬 Q&A dự kiến

<br>

**Q: Agent có spawn agent con được không?**
→ CÓ (nếu tools có `Agent`), nhưng max 2 levels — deeper = token explosion.

**Q: Agents share memory không?**
→ Không trực tiếp. Dùng Blackboard pattern (shared file) hoặc `memory: project`.

**Q: Chi phí thật bao nhiêu?**
→ Audit 1 repo vừa: ~$0.50 Sonnet, ~$2 Opus. Dev hằng ngày: $50-200/tháng.

**Q: Khi nào KHÔNG nên dùng agents?**
→ Task ngắn < 30s, codebase bro biết rõ, hoặc workflow deterministic.

**Q: Cơ quan có regulation dùng được không?**
→ Có — ServiceNow, Behavox đang dùng trong finance/compliance.

---

<!-- _class: lead -->
<!-- _backgroundColor: '#1e1b4b' -->

# 🙏 Cảm ơn!

<br>

### 📄 Tài liệu: `notes.md`
### 🤖 Demo agents: `demo-agents/`
### 🎬 Slides source: `slides.md`

<br>

**Questions?**

<br>

<span class="caption">Built with Claude Code · Anthropic Agent SDK · Marp</span>

---

## 📚 Tài liệu tham khảo

### Anthropic Official
- [Building Effective Agents (paper)](https://www.anthropic.com/research/building-effective-agents)
- [Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Claude Code Sub-Agents Docs](https://code.claude.com/docs/en/sub-agents)
- [Agent SDK Overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

### Benchmarks & Case Studies
- [SWE-Bench Leaderboard](https://www.swebench.com/)
- [ServiceNow + Anthropic](https://www.anthropic.com/news/servicenow-anthropic-claude)
- [Claude Code ROI Study (Faros)](https://www.faros.ai/blog/how-to-measure-claude-code-roi-developer-productivity-insights-with-faros-ai)
- [$47K Agent Loop Postmortem](https://dev.to/waxell/the-47000-agent-loop-why-token-budget-alerts-arent-budget-enforcement-389i)

### Ecosystem
- [VoltAgent awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)
- [anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook/tree/main/patterns/agents)
- [Anthropic Agent SDK GitHub](https://github.com/anthropics/claude-agent-sdk-typescript)
