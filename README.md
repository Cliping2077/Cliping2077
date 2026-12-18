# Cliping2077

**AI Agent Infrastructure · Context & Long-Term Memory · Deterministic Multimodal Evaluation**

---

### Open-Source Projects

#### 1. [Somnia](https://github.com/Cliping2077/somnia) — Cross-Session Long-Term Memory Infrastructure for AI Coding Agents
`Node.js 22+` · `TypeScript` · `MCP` · `Hooks` · [`npm @cliping2077/somnia`](https://www.npmjs.com/package/@cliping2077/somnia) · [`Interactive Docs`](https://cliping2077.github.io/somnia/#zh)
- **Multi-Client Isolation**: Supports Claude Code, Codex, Gemini CLI, Cursor, Windsurf, and DeepSeek harnesses with `--workspace` compartmentalization and snapshot rollback (30 isolation tests).
- **Sleep-Time Consolidation Gating**: Asymmetric stem surprise gating (`surpriseOf`) + Pre/Post-Dream probe rehearsal and verbatim citation verification reduce consolidation input tokens by **30.7%** on a 1,967-turn LoCoMo holdout.
- **Benchmarks**: **76.2%** single-evidence recall on **LoCoMo** (1,527 questions under strict 10-chunk / 2KB budget, vs. 70.7% standalone BM25); **81.5% fewer** implicit convention violations (27 → 5) across 72 controlled cross-session coding runs.

#### 2. [FrameGuard QC](https://github.com/Cliping2077/frameguard-qc) — Deterministic Multimodal Video & Keyframe Physics Audit Harness
`Python` · `OpenCV (Sobel)` · `FFmpeg (vsync 0)` · `Zero-Context Blind Critic`
- Converts subjective video QA into deterministic assertions: Sobel horizon skew detection (`<= 4.0°`), 180° spatial continuity mirror sheets, native frame-rate micro-jumpcut (`< 0.50s`), intra-shot horizontal flip (`hflip_mse`), and AV drift (`> 0.08s`) interception, paired with a 9-grid zero-context blind critic protocol.

#### 3. [Noscari](https://github.com/Cliping2077/noscari) — Continual Learning Research Prototype with External Verification Feedback
`Python` · `SQLite` · `GitHub Actions (89 CI Tests)`
- Decouples behavioral observation, external verification feedback, and policy parameter rollback; evaluated across 5 fixed seeds × 1,920 unseen tasks (**83.80%** rule-memory baseline).

---

### Upstream Contributions
- **[`agentscope-ai/ReMe` PR #882](https://github.com/agentscope-ai/ReMe/pull/882)** — Fix `HealthCheckStep` cache count and memory reporting for `LocalEmbeddingStore._cache` with regression unit tests.
- **`awesome-mcp-servers` PR #797** — Listed `Somnia` MCP memory server.
