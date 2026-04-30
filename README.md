# Seminar: Agents & Sub-Agents trên Claude Code

Tài liệu seminar về agents và sub-agents của Claude Code — cách tạo, phối hợp, và patterns production.

## 📂 Nội dung

```
claude-minion/
├── slides.md           ← Slides chính (Marp format)
├── slides.pdf          ← Bản PDF đã build sẵn
├── notes.md            ← Briefing chi tiết (15 phần, bản VN)
├── demo-agents/        ← 3 agent files để demo live
│   ├── security-auditor.md
│   ├── performance-optimizer.md
│   └── doc-summarizer.md
└── README.md
```

## 🎬 Xem slides

### Cách 0 — Tải PDF (xem ngay, không cần cài gì)

📄 **[slides.pdf](./slides.pdf)** — bản PDF đã build sẵn, click để xem/tải.

### Cách 1 — VSCode (dễ nhất)

1. Cài extension **[Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)**
2. Mở `slides.md`
3. Click icon preview (hoặc `Cmd+K V`)

### Cách 2 — Export ra PDF/PPTX

```bash
# Cài Marp CLI
npm i -g @marp-team/marp-cli

# Export PDF
marp slides.md --pdf

# Export PowerPoint
marp slides.md --pptx

# Export HTML (xem trong browser)
marp slides.md --html
```

### Cách 3 — Present trực tiếp

```bash
marp slides.md --server
# Mở http://localhost:8080 — present mode (phím mũi tên)
```

## 🤖 Dùng demo agents

Trước buổi seminar, copy 3 agents vào Claude Code config:

```bash
# Copy vào user-scope (dùng cho mọi project)
cp demo-agents/*.md ~/.claude/agents/

# Hoặc copy vào project-scope
mkdir -p .claude/agents
cp demo-agents/*.md .claude/agents/
```

Sau khi copy, **restart Claude Code** để agents được load.

## 🎯 Demo flow (5-7 phút)

1. **Show agent file** (1p) — `cat demo-agents/security-auditor.md`
2. **Create agent live** (2p) — `/agents` tạo `doc-summarizer` on-stage
3. **Parallel demo** (2p) — 3 agents review repo song song
4. **Taw-kit pipeline** (2p) — `/taw làm landing page bán cà phê`
5. **Q&A** — còn lại

## 📖 Đọc `notes.md` trước buổi seminar

File `notes.md` có 15 phần cover đầy đủ:
- Khái niệm + lợi ích
- YAML frontmatter breakdown
- 7 orchestration patterns
- Cost economics + decision tree
- Best practices + common pitfalls
- Claude Agent SDK (TypeScript + Python)
- Demo script chi tiết
- Q&A dự kiến (7 câu khó)
- 14 tài liệu reference

## 🔗 Tài liệu chính thức

- [Claude Code Sub-Agents Docs](https://code.claude.com/docs/en/sub-agents)
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)
- [Multi-Agent Research System (Anthropic Blog)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
