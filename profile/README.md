# SynthCue — Programmable Audio Infrastructure for Developers & AI Video Agents

[![Website](https://img.shields.io/badge/synthcue.com-Live-2563eb)](https://synthcue.com)
[![Studio](https://img.shields.io/badge/Studio-$0.10_Free_Trial-10b981)](https://app.synthcue.com)
[![Remote MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-7c3aed)](https://synthcue.com/guides/mcp-text-to-speech-server)
[![License](https://img.shields.io/badge/OSS_Repos-MIT-64748b)](https://github.com/synthcue)

**SynthCue** is a programmable Text-to-Speech API and hosted Remote MCP server built for automated video pipelines, Remotion, n8n, and AI coding agents.

- **$3.50 / 1M characters** Pay-As-You-Go (`$5` min) · **$2.50 / 1M** Team · **12-month rolling validity** (extended on any top-up)
- **$0.00 Partial Scene Cache:** edit 1 line in a 12-scene timeline and pay `$0.00` for the 11 unchanged scenes
- **Zero-Whisper Captions:** native `@remotion/captions` JSON, `.srt`, and `.ass` karaoke + `-14 LUFS` loudness in one call
- **46 commercial-safe studio voices + 6 Studio Blends across 10 languages** (`en-us`, `en-gb`, `de`, `es`, `fr`, `hi`, `it`, `ja`, `pt-br`, `zh`) — zero voice cloning

---

### Open-Source Repositories

| Repository | Description | Stack |
|---|---|---|
| [`synthcue/remotion-synthcue-starter`](https://github.com/synthcue/remotion-synthcue-starter) | Production Remotion 4 starter kit: `script.json` → `-14 LUFS` audio, `total_frames`, `@remotion/captions`, and `$0` Partial Scene Cache | Remotion 4 · TypeScript |
| [`synthcue/n8n-nodes-synthcue`](https://github.com/synthcue/n8n-nodes-synthcue) | Official n8n community node (`usableAsTool: true` for AI Agents) with zero runtime deps & 3 workflow templates | n8n · TypeScript |
| [`synthcue/synthcue-mcp`](https://github.com/synthcue/synthcue-mcp) | Official Remote Streamable HTTP MCP manifest (`server.json`) & `SKILL.md` for Claude Code, Codex CLI, Antigravity & Cursor | MCP `2025-06-18` |

---

### 1-Command Remote MCP Quickstart

```bash
# Claude Code
claude mcp add --transport http synthcue https://api.synthcue.com/mcp \
  --header "Authorization: Bearer $SYNTHCUE_API_KEY"

# OpenAI Codex CLI
codex mcp add synthcue --url https://api.synthcue.com/mcp \
  --bearer-token-env-var SYNTHCUE_API_KEY
```

### Free Zero-Signup Developer Tools
- [TTS API Cost Calculator (8 Providers)](https://synthcue.com/tools/tts-cost-calculator)
- [Client-Side SRT Timing & CPS Analyzer](https://synthcue.com/tools/srt-timing-analyzer)
- [Interactive Voice Blend Studio (36 Live Samples)](https://synthcue.com/tools/voice-blend-studio)

Start with **$0.10 free trial credit (~28,500 chars, no card required)** at [app.synthcue.com](https://app.synthcue.com).
