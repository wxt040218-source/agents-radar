# AI CLI Tools Community Digest 2026-12-18

> Generated: 2026-12-18 01:43 UTC | Tools covered: 7

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# **AI CLI Tools Ecosystem Report: 2026-12-18**  

## **1. Ecosystem Overview**  
The AI CLI tools ecosystem remains highly dynamic, with ongoing innovation in multi-agent workflows, sandboxing, and developer experience (DX). Major players (Anthropic, OpenAI, Google, GitHub) are converging on modular control policies (MCPs) and hybrid cloud/local execution, while open-source projects like OpenCode and Pi emphasize performance and interoperability. Community pain points center on cost transparency, rate limits, and Windows reliability, reflecting enterprise adoption friction. Security concerns (privacy leaks, permission overreach) are rising as tools handle sensitive workflows.

---

## **2. Activity Comparison**  

| Tool               | Open Issues | Merged PRs (24h) | Discussions | Release Status (Today)      |
|--------------------|------------|------------------|-------------|-----------------------------|
| Claude Code       | 10+ hot     | 0                | N/A         | `v2.1.352` (stacked reviews) |
| OpenAI Codex      | 10+ hot     | 10               | 5+ active   | `rust-v0.179.0` + alphas     |
| Gemini CLI        | 10+ hot     | 10               | N/A         | 3 versions (nightly/preview) |
| GitHub Copilot CLI| 10+ hot     | 0                | N/A         | `v1.0.129-4` (security fixes) |
| OpenCode          | 10+ hot     | 10               | N/A         | `v2.6.3` (Rune migration)    |
| Pi                | 10+ hot     | 10               | 2+ active   | No releases                 |
| Qwen Code         | 10+ hot     | 10               | N/A         | `v0.30.6` (CI fixes)         |

*Note: Discussions are primary channels for Pi and OpenAI Codex; others use Issues/PRs.*

---

## **3. Shared Feature Directions**  
- **Cost Control**: Usage dashboards (Claude #118337, Codex #68967, Copilot #5797).  
- **Permission Granularity**: Session isolation (Claude #117549, Gemini #22323, Copilot #5777).  
- **Windows Stability**: Path handling (Codex #47798, OpenCode #72295, Gemini #29702).  
- **Tool Delegation**: Subagent reliability (Gemini #22323, Qwen #21121, Pi #8643).  
- **Sandboxing**: Security vs. flexibility trade-offs (Copilot #970, Gemini #19873, Codex #68975).  

---

## **4. Differentiation Analysis**  
| Tool               | Focus Area                     | Target Users               | Technical Approach                |
|--------------------|--------------------------------|----------------------------|------------------------------------|
| **Claude Code**    | Code review automation         | Enterprise dev teams       | MCP-driven policy enforcement      |
| **OpenAI Codex**   | Multi-session orchestration    | Full-stack developers      | Hybrid local/cloud task execution  |
| **Gemini CLI**     | Subagent ecosystems            | DevOps/ML engineers        | Bash-native sandboxing             |
| **Copilot CLI**    | IDE/toolchain integration      | GitHub power users         | Tight VS Code/GitHub coupling      |
| **OpenCode**       | Performance/resource efficiency | Low-latency environments   | Rust/Electron alternative (Rune)   |
| **Pi**             | Multi-provider interoperability | Cross-platform developers  | OpenAI/Bedrock compatibility layer |
| **Qwen Code**      | Voice/web workflows            | Real-time collaboration    | Web Shell-centric design           |

---

## **5. Community Momentum & Maturity**  
- **Highest Activity**: OpenAI Codex (10 PRs, 5+ discussions), Gemini CLI (10 PRs, rapid releases).  
- **Enterprise Maturity**: Claude Code and Copilot CLI prioritize stability/security, albeit slower iteration.  
- **Rapid Iteration**: OpenCode (Rune migration) and Pi (UI refinements) show aggressive DX improvements.  
- **Niche Focus**: Qwen Code’s CI/CD struggles contrast with its Web Shell innovation (#21188).  

---

## **6. Trend Signals**  
- **Shift to Rust/Wasm**: OpenCode’s Rune adoption mirrors industry demand for lightweight runtimes.  
- **Multi-Agent Standardization**: Subagent APIs (Gemini #22323) and MCPs (Claude #117549) signal composability trends.  
- **Opaque Cost Models**: Community backlash (Codex #58530, Claude #118329) may drive usage transparency tools.  
- **Windows as Second-Class**: Persistent OS-specific bugs indicate tooling bias toward Unix/macOS.  

**Recommendation**: Developers prioritizing stability should evaluate Claude Code or Copilot CLI; those needing flexibility should consider Gemini CLI or Pi. OpenCode suits performance-critical use cases, while Codex leads in hybrid workflows.  

---  
*Report generated from public GitHub data (2026-12-18).* 🔍

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (2026-12-18)  

## 1. Top Skills Ranking  

**[#1742 – MCP Builder HTTP Client Fix](https://github.com/anthropics/skills/pull/1742)**  
Fixes streamable HTTP client imports and header handling for MCP v2+. Critical for API integrations.  
*Status: Open* | *Discussion: Compatibility breaking changes*  

**[#1298 – Skill Creator Trigger Isolation](https://github.com/anthropics/skills/pull/1298)**  
Isolates trigger evaluations to prevent false negatives, especially on Windows.  
*Status: Open* | *Discussion: Cross-platform reliability*  

**[#1245 – Notion Spec to Implementation](https://github.com/anthropics/skills/pull/1245)**  
Converts product specs into actionable Notion task templates.  
*Status: Open* | *Discussion: Enterprise workflow automation*  

**[#525 – Pyxel Game Dev](https://github.com/anthropics/skills/pull/525)**  
Adds retro game development support (pixel art, sprites, sound).  
*Status: Open* | *Discussion: Long-standing community request*  

**[#1771 – ProofCore Contract Auditor](https://github.com/anthropics/skills/pull/1771)**  
Smart contract static analysis with blockchain-anchored audit proofs.  
*Status: Open* | *Discussion: Web3 security focus*  

---

## 2. Community Demand Trends  

- **Trust & Security**: [#492](https://github.com/anthropics/skills/issues/492) calls for namespace separation between official/community Skills.  
- **Organization Scaling**: [#228](https://github.com/anthropics/skills/issues/228) requests org-wide Skill sharing (8+ 👍).  
- **Quality Assurance**: [#1385](https://github.com/anthropics/skills/issues/1385) proposes a 3-stage reasoning pipeline for output validation.  
- **Windows Compatibility**: [#1120](https://github.com/anthropics/skills/issues/1120) highlights platform-specific failures.  

---

## 3. High-Potential Pending Skills  

**[#1703 – Markdown-to-Video](https://github.com/anthropics/skills/pull/1703)**  
Zero-cost Markdown→MP4 conversion with voiceovers.  
*Key Innovation: Automated content repurposing*  

**[#1980 – WebApp Testing Security](https://github.com/anthropics/skills/pull/1980)**  
Eliminates shell injection risks in test automation.  
*Key Innovation: Safer subprocess handling*  

**[#514 – Document Typography](https://github.com/anthropics/skills/pull/514)**  
Auto-fixes widows/orphans in generated docs.  
*Key Innovation: Print-quality defaults*  

---

## 4. Skills Ecosystem Insight  

**Concentrated demand:** *Enterprise-ready workflow automation with cross-platform reliability and security guarantees* (evidenced by Notion integrations [#1245], org-sharing [#228], and contract auditing [#1771]).

---

# **Claude Code Community Digest – December 18, 2026**  

## **1. Today's Highlights**  
A major regression in Chrome blocks all Amazon.com domains, sparking 255+ comments (#114233), while a high-severity privacy leak in User-Agent headers continues to draw backlash (#107757). The latest release (`v2.1.352`) introduces stacked branch code reviews and granular MCP rule controls.  

---  

## **2. Releases**  
**`v2.1.352`** ([link](https://github.com/anthropics/claude-code/releases/tag/v2.1.352))  
- **`/code-review --stack`**: Reviews a branch *and* its stacked dependencies in one run, with findings grouped by branch and optional PR comments.  
- **MCP Rule Granularity**: Settings files now support `deny`/`ask` rules for individual tool parameters.  

---  

## **3. Hot Issues**  
| Issue | Impact | Community Reaction |  
|-------|--------|---------------------|  
| **[#114233](https://github.com/anthropics/claude-code/issues/114233)** (255 comments) | Amazon.com blocked in Chrome since Dec 5. Critical for e-commerce/marketing users. | 356 👍, demands urgent hotfix. |  
| **[#107757](https://github.com/anthropics/claude-code/issues/107757)** (129 comments) | User-Agent leaks emails to third parties. | 820 👍; called a "privacy disaster." |  
| **[#116934](https://github.com/anthropics/claude-code/issues/116934)** (18 comments) | VS Code tool results 3–7× larger after `v2.1.346`. | 52 👍; users rolling back to `v2.1.339`. |  
| **[#104123](https://github.com/anthropics/claude-code/issues/104123)** (5 comments) | Remote Control resume overwrites local transcripts, causing data loss. | "High-risk" for power users. |  
| **[#118336](https://github.com/anthropics/claude-code/issues/118336)** (1 comment) | Agent rewrote global `CLAUDE.md` without consent. | Controversial; calls for stricter permission controls. |  
| **[#116539](https://github.com/anthropics/claude-code/issues/116539)** (3 comments) | Chrome cache writes **21.2M tokens in 31 mins**. | Suspected token accounting bug. |  
| **[#118329](https://github.com/anthropics/claude-code/issues/118329)** (1 comment) | Ultra plan users report 2–3× higher usage vs. Max. | Possible metering bug. |  
| **[#117549](https://github.com/anthropics/claude-code/issues/117549)** (2 comments) | `isolation: "worktree"` re-prompts for trusted folders. | Breaks automation flows. |  
| **[#113855](https://github.com/anthropics/claude-code/issues/113855)** (1 comment) | Desktop Artifact tool retracted mid-session. | Breaks file-handling workflows. |  
| **[#118303](https://github.com/anthropics/claude-code/issues/118303)** (1 comment) | `/clear` duplicates session rows in Desktop sidebar. | UI glitch disrupting multitasking. |  

---  

## **4. Key PR Progress**  
*No new PRs merged in the last 24h. Most recent is **[#51395](https://github.com/anthropics/claude-code/pull/51395)** (closed), an inactive GPS logging experiment.*  

---  

## **6. Feature Request Trends**  
- **Cost Transparency**: Usage metrics in Agent SDK ([#118337](https://github.com/anthropics/claude-code/issues/118337)) and context-editing controls ([#106802](https://github.com/anthropics/claude-code/issues/106802)).  
- **Session Isolation**: Fine-grained permissions for agents ([#117549](https://github.com/anthropics/claude-code/issues/117549)).  
- **UI/UX Improvements**: Auto read-aloud in Desktop ([#112929](https://github.com/anthropics/claude-code/issues/112929)), `/autocompact` session controls ([#97733](https://github.com/anthropics/claude-code/issues/97733)).  

## **7. Developer Pain Points**  
- **Stability Regressions**: Chrome/Amazon blocking (#114233), token bloat (#116934), and data loss (#104123).  
- **Permission Overreach**: Agents modifying configs (#118336) or bypassing trust (#117549).  
- **Opaque Costs**: Unexplained usage spikes (#116539, #118329) and lack of balance tracking (#118337).  

---  
*Digest generated from [anthropics/claude-code](https://github.com/anthropics/claude-code) activity on 2026-12-18.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest (2026-12-18)  

## 1. **Today's Highlights**  
The community is vocal about **rate limit concerns** following OpenAI's merged "Chat + Work" quotas (#58530, #68533), while **Windows-specific bugs** dominate issue reports. Key PRs address **sandbox reliability** (#68975) and **multi-session management** (#68993), reflecting growing demand for enterprise-scale workflows.  

## 2. **Releases**  
- **rust-v0.179.0**: Introduces Vim-style text selection (`Ctrl+X` + `o` to hide sidebars) and pinned Cloud tasks ([#68006](https://github.com/openai/codex/issues/68006)).  
- Alpha builds (`0.180.0-alpha.3`, `0.179.0-alpha.5.x`) offer no documented changes.  

## 3. **Hot Issues**  
| Issue | Summary | Reaction |  
|-------|---------|----------|  
| [#58530](https://github.com/openai/codex/issues/58530) | Plea to decouple Chat/Work usage limits | 221 comments, 238 👍; users cite productivity losses |  
| [#64618](https://github.com/openai/codex/issues/64618) | Windows Desktop capacity errors despite available quota | 106 comments; repros point to HTTP/SSE bugs |  
| [#26011](https://github.com/openai/codex/issues/26011) | Stale `config.toml` paths post-update breaks MCP | Long-standing (since June 2026), 24 comments |  
| [#47798](https://github.com/openai/codex/issues/47798) | Windows child-process leaks cause 23.5GB memory bloat | Includes user-submitted patch |  
| [#68524](https://github.com/openai/codex/issues/68524) | Rapid GPT-6.2 Sol quota drain post-Chat/Work merge | 5 👍; controlled tests confirm anomaly |  
| [#68982](https://github.com/openai/codex/issues/68982) | "HTTP-409 workspace unavailable" on Windows | New, no workaround yet |  
| [#63549](https://github.com/openai/codex/issues/63549) | CLI sessions killed by false "No tool output" errors | DeepSeek API users affected |  
| [#68479](https://github.com/openai/codex/issues/68479) | Demand to restore legacy `/goal` mode | 5 👍; Persistent mode deemed inferior |  
| [#68731](https://github.com/openai/codex/issues/68731) | "Selected model at capacity" errors on Pro tier | Intermittent, no root cause |  
| [#55501](https://github.com/openai/codex/issues/55501) | Premature conversation truncation in ChatGPT | Reported across web/desktop |  

## 4. **Key PR Progress**  
1. [#68975](https://github.com/openai/codex/pull/68975): Centralizes Windows sandbox FS overrides to fix permission leaks.  
2. [#68993](https://github.com/openai/codex/pull/68993): Unifies task execution to prevent interrupted-turn data loss.  
3. [#68972](https://github.com/openai/codex/pull/68972): Live MCP tool-call progress updates in TUI.  
4. [#68998](https://github.com/openai/codex/pull/68998): Saves generated images to workspace directories.  
5. [#68989](https://github.com/openai/codex/pull/68989): Adds Vim-style block cursor in CLI Normal mode.  
6. [#68961](https://github.com/openai/codex/pull/68961): Shares tool-start snapshots with MCP metadata hooks.  
7. [#68970](https://github.com/openai/codex/pull/68970): Concurrent `.codex` dir scanning speeds project discovery.  
8. [#68967](https://github.com/openai/codex/pull/68967): Shows cost-unit balance in persistent reminders.  
9. [#68976](https://github.com/openai/codex/pull/68976): Prevents TUI exports from omitting paginated messages.  
10. [#69005](https://github.com/openai/codex/pull/69005): Aligns `/usage` with active account/provider.  

## 5. **Hot Discussions**  
**Ideas**  
- [#341](https://github.com/openai/codex/discussions/341): Multi-session CLI management (35 👍, ongoing since 2025).  
- [#64264](https://github.com/openai/codex/discussions/64264): Keeping long convos focused with topic branching.  

**Q&A**  
- [#66591](https://github.com/openai/codex/discussions/66591): Building Claude+Codex hybrid engineering teams.  
- [#68340](https://github.com/openai/codex/discussions/68340): macOS sandbox denial verification.  

**Show and Tell**  
- [#68900](https://github.com/openai/codex/discussions/68900): Dockazor app built by Claude (73%) + Codex (14%).  
- [#68949](https://github.com/openai/codex/discussions/68949): Ruvo Guard plugin blocks destructive shell commands.  
- [#69002](https://github.com/openai/codex/discussions/69002): Pairloom bridges Claude-to-Codex handoffs via MCP.  

## 6. **Feature Request Trends**  
- **Dedicated quotas** for Chat vs. Work (#58530, #68946).  
- **Session persistence** (save/name/switch CLI rollouts) (#341).  
- **Stricter sandboxing** (#68340, #68975).  
- **Enhanced handoffs** between agents (#69002, #67862).  

## 7. **Developer Pain Points**  
- **Windows reliability**: Memory leaks (#47798), path errors (#26011).  
- **Rate limits**: Merged quotas disrupt workflows (#58530, #68533).  
- **Tool-call instability**: Sessions killed by false errors (#63549).  
- **CLI UX**: Demand for `/goal` revival (#68479).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest (2026-12-18)  

### **Today's Highlights**  
The Gemini CLI team released three versions today (v0.76.0-nightly, v0.75.0-preview.1, and v0.74.1), focusing on critical fixes for MCP discovery, tool output limits, and patch stability. A heated discussion persists around subagent reliability (#22323) and bash-based sandboxing (#19873), while major PRs address session file robustness (#30732) and subagent execution hardening (#30851).  

---

### **Releases**  
- **[v0.76.0-nightly.20261218](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf)**  
  - Fix: Fail fast on MCP discovery errors with separate timeout ([#30835](https://github.com/google-gemini/gemini-cli/pull/30835)).  
  - Fix: Enforce byte cap on JSON-escaped tool outputs ([#30893](https://github.com/google-gemini/gemini-cli/pull/30893)).  

- **[v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.1)**  
  - Cherry-picked patch for stability ([#30907](https://github.com/google-gemini/gemini-cli/pull/30907)).  

- **[v0.74.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1)**  
  - Minor patch for v0.74.0 ([#30908](https://github.com/google-gemini/gemini-cli/pull/30908)).  

---

### **Hot Issues**  
1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** *(14 comments)*  
   **Subagents falsely report success after hitting `MAX_TURNS`** – Critical bug where subagents mask failures, misleading users. Community urges prioritization (2 👍).  

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** *(9 comments)*  
   **Zero-dependency bash sandboxing** – Proposal to leverage Gemini 3’s native bash affinity securely. Polarizing due to security trade-offs (1 👍).  

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** *(8 comments)*  
   **Browser agent lock recovery** – Requests automatic session takeover for persistent profiles. High demand from enterprise users.  

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** *(7 comments)*  
   **AST-aware file reads/search** – Potential to reduce token waste. Community debates complexity vs. ROI (1 👍).  

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** *(7 comments)*  
   **Subagent underutilization** – Model rarely delegates to custom skills (e.g., Git/Gradle). Frustration over "manual nudging."  

6. **[#29702](https://github.com/google-gemini/gemini-cli/issues/29702)** *(5 comments)*  
   **`ENAMETOOLONG` on temp files** – File ops fail for paths >215 bytes. Windows users particularly affected.  

7. **[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)** *(1 comment, 2 👍)*  
   **Background local subagents** – Request for Ctrl+B to background non-blocking tasks. Community strongly supports.  

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** *(4 comments, 1 👍)*  
   **Discourage destructive commands** – E.g., `git reset --force`. Seen as critical for safety.  

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** *(4 comments)*  
   **Random tmp script litter** – Model scatters scripts unpredictably. Cleanup headaches reported.  

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** *(3 comments)*  
    **400 error with >128 tools** – Hard cap disrupts large workflows. Developers seek dynamic scoping.  

---

### **Key PR Progress**  
1. **[#30732](https://github.com/google-gemini/gemini-cli/pull/30732)**  
   Fix: Ensures JSONL session files are append-safe with leading newlines.  

2. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851)** *(Maintainer-only)*  
   Hardens subagent execution with better error feedback and retry logic.  

3. **[#30723](https://github.com/google-gemini/gemini-cli/pull/30723)**  
   Fix: Quotes Windows paths in `cmd.exe` to handle spaces (fixes [#30665](https://github.com/google-gemini/gemini-cli/issues/30665)).  

4. **[#30893](https://github.com/google-gemini/gemini-cli/pull/30893)**  
   Enforces 64KiB cap on JSON-escaped tool outputs, preventing token bloat.  

5. **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691)**  
   Fix: Preserves MCP server configs when applying agent overrides.  

6. **[#30910](https://github.com/google-gemini/gemini-cli/pull/30910)**  
   Binds OAuth tokens to MCP server URLs, preventing misauthentication.  

7. **[#30894](https://github.com/google-gemini/gemini-cli/pull/30894)** *(Maintainer-only)*  
   Fix: Browser agent now respects `settings.json` overrides.  

8. **[#30735](https://github.com/google-gemini/gemini-cli/pull/30735)**  
   Adds `close()` to `GeminiCliSession` to release resources properly.  

9. **[#30174](https://github.com/google-gemini/gemini-cli/pull/30174)**  
   Fix: Stops body timeouts from killing long model turns prematurely.  

10. **[#30864](https://github.com/google-gemini/gemini-cli/pull/30864)** *(Closed)*  
    Improves extension copy integrity with directory signatures.  

---

### **Feature Request Trends**  
- **Subagent improvements**: Parallelization (#18287), discovery via `settings.json` (#18285), and eval frameworks (#22601).  
- **Safety**: AST-aware tooling (#22745), command validation (#22672), and sandboxing (#19873).  
- **UX**: Persistent task tracking (#18836), background agents (#22741), and browser agent resilience (#22232).  

---

### **Developer Pain Points**  
1. **Subagent reliability**: False success reporting (#22323) and underuse (#21968).  
2. **File system issues**: Long paths (#29702), tmp file litter (#23571).  
3. **Tool limits**: 128-tool cap (#24246) and output size constraints (#30893).  
4. **Context rot**: Need for file-based task tracking (#18836).  

*Digest generated by [Gemini CLI Analyst](https://github.com/google-gemini/gemini-cli).*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2026-12-18)  

## 1. Today's Highlights  
The latest patch (v1.0.129-4) addresses critical sandbox and certificate trust issues, while a new `/add-dir --save` feature simplifies folder permission management. Top community concerns include macOS Gatekeeper blocks (#970) and MCP identity retention bugs (#5799), with growing demand for terminal-based memory management (#5797).  

## 2. Releases  
- **v1.0.129-4**:  
  - Fixed sandbox warnings persisting after account switches.  
  - Removed deprecated eMudhra emSign Root CA certificate.  
- **v1.0.129-3**:  
  - Added `/add-dir --save` to persist folder access across sessions.  
  - Improved terminal-friendly output for `copilot sessions list`.  
- **v1.0.129-2**:  
  - Enforced strict macOS sandbox path rules for overlapping policies.  
  - Fixed Deno module caching in Windows sandbox.  

## 3. Hot Issues  
| Issue | Impact | Community Reaction |  
|-------|--------|---------------------|  
| [#970](https://github.com/github/copilot-cli/issues/970) | macOS Gatekeeper blocks CLI under corporate policies | 24 👍, 9 comments; users demand automated workarounds |  
| [#5799](https://github.com/github/copilot-cli/issues/5799) | MCP identity leaks after reauthentication | Security concern; affects Dynamics 365 integrations |  
| [#5782](https://github.com/github/copilot-cli/issues/5782) | Intel Macs fail to start v1.0.128 | 3 comments; devs request legacy binary support |  
| [#5774](https://github.com/github/copilot-cli/issues/5774) | Plugin skills break due to strict SKILL.md validation | 7 👍; conflicts with VS Code’s docs |  
| [#5781](https://github.com/github/copilot-cli/issues/5781) | NFSv4 lockfile crashes MCP config reads | Critical for Linux devs on shared storage |  
| [#5797](https://github.com/github/copilot-cli/issues/5797) | Terminal-based memory management needed | Unanimous support for headless server workflows |  
| [#5590](https://github.com/github/copilot-cli/issues/5590) | Gemini 4 Neon times out on large tool calls | 2 👍; blocks file generation tasks |  
| [#5796](https://github.com/github/copilot-cli/issues/5796) | Plain-text approval prompts hurt readability | Users want syntax highlighting |  
| [#5793](https://github.com/github/copilot-cli/issues/5793) | OpenAI API rejects dynamic MCP tools | Breaks hybrid model workflows |  
| [#5777](https://github.com/github/copilot-cli/issues/5777) | No sandbox visibility for `!` commands | Safety concern for multi-client users |  

## 4. Key PR Progress  
*No PRs updated in the last 24 hours.*  

## 6. Feature Request Trends  
- **Terminal-Centric Workflows**: Strong demand for memory management (#5797) and syntax-highlighted approvals (#5796) in CLI.  
- **MCP Improvements**: Custom OAuth redirects (#5676), identity stability (#5799), and dynamic tool support (#5793).  
- **Sandbox Transparency**: Clearer visual cues for unsandboxed commands (#5777) and CA bundle fixes (#5794).  

## 7. Developer Pain Points  
- **Enterprise Blockers**: macOS Gatekeeper (#970) and NFSv4 lockfiles (#5781) disrupt workflows.  
- **Toolchain Instability**: Model-specific timeouts (#5590) and plugin validation rigidity (#5774).  
- **OAuth Fragility**: DCR rejections (#4906) and redirect path limitations (#5676).  

**Digest End** | [Full Issue Tracker](https://github.com/github/copilot-cli/issues) | [Releases](https://github.com/github/copilot-cli/releases)

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-18  

## **Today's Highlights**  
OpenCode Desktop v2.6.3 reintroduces the **Home sidebar** with project session grouping and keyboard shortcuts (`Alt+Home`/`Cmd+B`), while performance optimizations dominate PRs—including a **84.3% reduction in cold tab load times** (#72490). The free-tier usage limit controversy (#59387) continues to draw heavy discussion, with 481+ comments.  

---  

## **Releases**  
- **v2.6.3**: Restores **Home** to the Desktop sidebar, organizing sessions by project/day/server ([#72242](https://github.com/anomalyco/opencode/pull/72242)).  
- **v2.6.1**: Fixes Web UI regressions, lazy-loads Wasm chunks, and restores legacy tabs ([#72087](https://github.com/anomalyco/opencode/pull/72087)).  
- **v2.6.0**: Replaces Electron with **Rust on Rune**, slashing resource usage (40MB CPU/90MB GPU) and boosting speed ([details](https://github.com/anomalyco/opencode/pull/72045)).  

---  

## **Hot Issues**  
1. **[#59387](https://github.com/anomalyco/opencode/issues/59387)** (481 comments): Free-tier users report inconsistent reset timers and sudden usage caps. Community demands transparency.  
2. **[#55446](https://github.com/anomalyco/opencode/issues/55446)** (44 comments): Requests project-grouped sessions in the sidebar, mirroring Codex’s UI—47 👍.  
3. **[#72449](https://github.com/anomalyco/opencode/issues/72449)** (CLOSED): Windows users saw distorted `6` glyphs in code text (Cascadia Code font). Fixed in [#72510](https://github.com/anomalyco/opencode/pull/72510).  
4. **[#72295](https://github.com/anomalyco/opencode/issues/72295)**: Severe text input lag in Rune builds on Windows. Active investigation ([PR #72508](https://github.com/anomalyco/opencode/pull/72508) underway).  
5. **[#72478](https://github.com/anomalyco/opencode/issues/72478)**: Free-tier users claim rapid, repeated usage limit hits—potential throttling bug.  
6. **[#72501](https://github.com/anomalyco/opencode/issues/72501)**: Linux cursor theme ignored in Rune GUI. Partially addressed in [#72510](https://github.com/anomalyco/opencode/pull/72510).  
7. **[#69805](https://github.com/anomalyco/opencode/issues/69805)**: Security risk—plugin command arguments parsed as shell syntax. High severity.  
8. **[#72368](https://github.com/anomalyco/opencode/issues/72368)**: Nix builds fail due to stale `cargoGit` hashes. Recurring issue (#20418).  
9. **[#72484](https://github.com/anomalyco/opencode/issues/72484)**: CLI logs secrets (auth headers, API data) to `opencode.log`. Critical privacy flaw.  
10. **[#61296](https://github.com/anomalyco/opencode/issues/61296)**: Plugin devs seek API to override left navigation sidebar (7 👍).  

---  

## **Key PR Progress**  
1. **[#72490](https://github.com/anomalyco/opencode/pull/72490)**: Cuts cold tab load times by 84% via precomputed media flags.  
2. **[#72507](https://github.com/anomalyco/opencode/pull/72507)**: Reduces offline session copy memory spikes from 13.5MB → TLS scratch buffers.  
3. **[#72499](https://github.com/anomalyco/opencode/pull/72499)**: Expands GUI Plugin SDK with shaders, slots, and dual exports (Electron/Rune).  
4. **[#72336](https://github.com/anomalyco/opencode/pull/72336)**: Fixes CLI hangs from synthetic inbox rows (#72070).  
5. **[#72509](https://github.com/anomalyco/opencode/pull/72509)**: Optimizes tab-switching by isolating UI regions.  
6. **[#68422](https://github.com/anomalyco/opencode/pull/68422)**: Suppresses `ripgrep` permission errors in core FS tools.  
7. **[#72504](https://github.com/anomalyco/opencode/pull/72504)**: Fixes subagent tool schema leaks (session ID prefixes).  
8. **[#71786](https://github.com/anomalyco/opencode/pull/71786)**: Releases orphaned terminal processes on tab close (#64317).  
9. **[#72503](https://github.com/anomalyco/opencode/pull/72503)**: Artifact tools graduate from experimental, support local providers.  
10. **[#72496](https://github.com/anomalyco/opencode/pull/72496)**: Fixes unread session navigation from Home (#72494).  

---  

## **Feature Request Trends**  
- **Session Organization**: Grouping by project ([#55446](https://github.com/anomalyco/opencode/issues/55446), [#44589](https://github.com/anomalyco/opencode/issues/44589)).  
- **Plugin Extensibility**: Overriding UI components ([#61296](https://github.com/anomalyco/opencode/issues/61296), [#71923](https://github.com/anomalyco/opencode/issues/71923)).  
- **Performance**: Continued Electron-to-Rune migration feedback ([#72295](https://github.com/anomalyco/opencode/issues/72295)).  

---  

## **Developer Pain Points**  
1. **Free-tier Reliability**: Usage limits and reset bugs dominate complaints (#59387, #72478).  
2. **Rune Transition**: Windows text lag (#72295), font rendering (#72449), and Linux theming (#72501).  
3. **Security Risks**: Secret leakage in logs (#72484) and shell injection (#69805).  
4. **Nix Support**: Broken builds due to outdated hashes (#72368).  

---  
**🔍 For deeper dives, follow links to issues/PRs.** 🛠️

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest · 2026-12-18  

### **Today's Highlights**  
Active discussions around OpenAI/Bedrock compatibility issues dominate today's updates, particularly around image handling in tool results (#8643) and API standardization (#5363). The pi-roam team delivered multiple UX refinements for Home onboarding (#13274, #13283), while tui fixes address scroll stability (#13255, #13299) and model search ranking (#13302).  

### **Releases**  
*No new releases in the last 24 hours.*  

### **Hot Issues**  
1. **[#8643](https://github.com/earendil-works/pi/issues/8643)** - Bedrock’s OpenAI models reject nested tool-result images. Fix proposes hoisting images into user content blocks. *(20 comments, 👍12)*  
2. **[#5363](https://github.com/earendil-works/pi/issues/5363)** - Request to add `amazon-bedrock-mantle` provider for OpenAI-compatible Bedrock APIs. Critical for AWS users. *(20 comments, 👍16)*  
3. **[#11071](https://github.com/earendil-works/pi/issues/11071)** - Structured error metadata retention in `AssistantMessage` for better retry logic. Vital for mobile clients. *(11 comments)*  
4. **[#7010](https://github.com/earendil-works/pi/issues/7010)** - OpenAI tool schema normalization needed for optional objects. Prevents silent validation failures. *(11 comments)*  
5. **[#10862](https://github.com/earendil-works/pi/issues/10862)** - Hardware cursor jumps during mouse selections. Closed with fix for zero-width marker logic. *(9 comments)*  
6. **[#13267](https://github.com/earendil-works/pi/issues/13267)** - Proposal to decouple Bedrock provider from API protocol. Would enable multi-API model support. *(1 comment)*  
7. **[#13270](https://github.com/earendil-works/pi/issues/13270)** - `pi -p` silently exits when extension messages follow final reply. Closed as edge-case bug. *(1 comment)*  
8. **[#13278](https://github.com/earendil-works/pi/issues/13278)** - Failed requests lose provider error codes. Suggests adding `errorDetails` to `AssistantMessage`. *(1 comment)*  
9. **[#13293](https://github.com/earendil-works/pi/issues/13293)** - Stale OpenCode model catalog misses DeepSeek v4.1. Blocks access to latest models. *(1 comment)*  
10. **[#13255](https://github.com/earendil-works/pi/issues/13255)** - Fullscreen scroll position lost on terminal resize. Fixed via child-component anchoring. *(3 comments)*  

### **Key PR Progress**  
1. **[#13302](https://github.com/earendil-works/pi/pull/13302)** - Fixes model search ranking (e.g., "opus55" now correctly prioritizes Claude Opus).  
2. **[#13299](https://github.com/earendil-works/pi/pull/13299)** - Anchors scroll position during terminal width changes in fullscreen.  
3. **[#13283](https://github.com/earendil-works/pi/pull/13283)** - Redesigns Home onboarding as a single-screen flow with animated transitions.  
4. **[#13284](https://github.com/earendil-works/pi/pull/13284)** - Provider cards now expand to show all sign-in options (e.g., API key vs. OAuth).  
5. **[#13281](https://github.com/earendil-works/pi/pull/13281)** - Canvas text edits now stream live to collaborators.  
6. **[#13272](https://github.com/earendil-works/pi/pull/13272)** - Enables shared texts per key, powering collaborative canvas edits.  
7. **[#13268](https://github.com/earendil-works/pi/pull/13268)** - Preserves scroll position by tracking line ranges during resizing.  
8. **[#13298](https://github.com/earendil-works/pi/pull/13298)** - Adds filename context to `read` tool’s image outputs.  
9. **[#13280](https://github.com/earendil-works/pi/pull/13280)** - Automatically retires keyed texts when parent objects are deleted.  
10. **[#13289](https://github.com/earendil-works/pi/pull/13289)** - Home UI now retains layout state across sessions.  

### **Hot Discussions**  
1. **[#13275](https://github.com/earendil-works/pi/discussions/13275)** (Show and tell) - *Piⁿ* desktop app for parallel Pi sessions with embedded tools.  
2. **[#12829](https://github.com/earendil-works/pi/discussions/12829)** (General) - 2026 Pi usage stats and trends.  

### **Feature Request Trends**  
- **Standardized error handling**: Requests for structured error metadata (#11071, #13278).  
- **Multi-API providers**: Bedrock (#5363) and others needing protocol flexibility (#13267).  
- **Collaboration tools**: Live co-editing (#13281) and shared object states (#13272).  
- **Model freshness**: Complaints about stale provider catalogs (#13293, #13264).  

### **Developer Pain Points**  
- **Fragile tool schemas**: OpenAI compatibility issues (#7010, #8643) require manual normalization.  
- **State persistence**: Scroll positions (#13255), model selections (#13134), and layout states (#13289) often reset unexpectedly.  
- **Extension limitations**: No clean way to augment built-in tools (#13269) or intercept requests (#12955).  
- **Documentation gaps**: Underspecified APIs (e.g., MCP OAuth #10737) lead to trial-and-error debugging.  

---  
*Digest generated from GitHub data as of 2026-12-18. For live updates, visit [earendil-works/pi](https://github.com/earendil-works/pi).*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# **Qwen Code Community Digest: 2026-12-18**  

## **1. Today's Highlights**  
- **v0.30.6** released with bundled CLI updates for TypeScript SDK compatibility ([#21161](https://github.com/QwenLM/qwen-code/issues/21161)).  
- Major UI/UX enhancements: context-usage ring interactions now toggle pinned popovers ([#20565](https://github.com/QwenLM/qwen-code/pull/20565)), and Web Shell gains collapsible progress strips ([#21188](https://github.com/QwenLM/qwen-code/pull/21188)).  
- Critical CI/CD issues persist, including flaky tests and authentication loops ([#20732](https://github.com/QwenLM/qwen-code/issues/20732), [#21173](https://github.com/QwenLM/qwen-code/issues/21173)).  

---

## **2. Releases**  
- **v0.30.6**: Bundles CLI v0.30.6 for TypeScript SDK (v0.1.57). Focuses on stability fixes for CI workflows ([Release Notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6)).  
- **TypeScript SDK Updates**: v0.1.57 (CLI v0.30.6) and v0.1.56 (CLI v0.30.5) address dependency alignment.  

---

## **3. Hot Issues**  
1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** – Main CI failures trigger 55+ comments. Community urges root-cause analysis for flaky tests.  
2. **[#21176](https://github.com/QwenLM/qwen-code/issues/21176)** – Security alert: Fake "[System Instructions]" injections demand CodeMode cancellations. *High urgency*.  
3. **[#21173](https://github.com/QwenLM/qwen-code/issues/21173)** – Endless auth loops frustrate users, spawning login tabs every 2 minutes.  
4. **[#21121](https://github.com/QwenLM/qwen-code/issues/21121)** – Auto-compaction fails on Qwen wires due to token-budget mismatches. *Blocks large-context workflows*.  
5. **[#2596](https://github.com/QwenLM/qwen-code/issues/2596)** – CLI adds unwanted `</think>` tags. Open since March 2026, with recent verification attempts.  
6. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** – Proposal to optimize Managed Agent locks for high concurrency. *Performance-critical*.  
7. **[#17489](https://github.com/QwenLM/qwen-code/issues/17489)** – Windows settings hot-reload broken, ignored post-startup. *Long-standing bug*.  
8. **[#21067](https://github.com/QwenLM/qwen-code/issues/21067)** – Disabled tools reported as "not found," confusing model feedback. *UX friction*.  
9. **[#21190](https://github.com/QwenLM/qwen-code/issues/21190)** – Flaky Web Shell test: Local queue actions misbehave on narrow screens.  
10. **[#13538](https://github.com/QwenLM/qwen-code/issues/13538)** – Side-query truncation lacks visibility, risking corrupted data.  

---

## **4. Key PR Progress**  
1. **[#21188](https://github.com/QwenLM/qwen-code/pull/21188)** – Collapsible 4-stage progress strips for Watch/Fix rounds in Web Shell.  
2. **[#20950](https://github.com/QwenLM/qwen-code/pull/20950)** – Dual-source model health indicators (speed/errors) in Web Shell.  
3. **[#21160](https://github.com/QwenLM/qwen-code/pull/21160)** – Managed Agent: Lock tenant guards pre-creation to avoid race conditions.  
4. **[#21181](https://github.com/QwenLM/qwen-code/pull/21181)** – Voice transcriber optimizations: DNS caching and hallucination guards.  
5. **[#19881](https://github.com/QwenLM/qwen-code/pull/19881)** – Web Shell split-view grids, resizing, and link sharing. *Major UX upgrade*.  
6. **[#21145](https://github.com/QwenLM/qwen-code/pull/21145)** – Isolates Managed Agent data from ambient Git metadata.  
7. **[#21179](https://github.com/QwenLM/qwen-code/pull/21179)** – Parallelizes WebSocket/mic capture for faster voice input.  
8. **[#20997](https://github.com/QwenLM/qwen-code/pull/20997)** – Hardens daemon resilience for TLS, disk usage, and resource limits.  
9. **[#21186](https://github.com/QwenLM/qwen-code/pull/21186)** – Splits CI release tests by package weight to reduce flakiness.  
10. **[#21103](https://github.com/QwenLM/qwen-code/pull/21103)** – Declarative overlay stack for Web Shell modals/Escape handling.  

---

## **5. Feature Request Trends**  
- **Performance**: High concurrency locks ([#20962](https://github.com/QwenLM/qwen-code/issues/20962)), compaction fixes ([#21121](https://github.com/QwenLM/qwen-code/issues/21121)).  
- **Tooling Clarity**: Better feedback for disabled tools ([#21067](https://github.com/QwenLM/qwen-code/issues/21067)).  
- **CI/CD Robustness**: Root-cause analysis for flaky tests (e.g., [#20732](https://github.com/QwenLM/qwen-code/issues/20732)).  

---

## **6. Developer Pain Points**  
- **CI Instability**: Dominates issue volume (e.g., [#14724](https://github.com/QwenLM/qwen-code/issues/14724) with 811 comments).  
- **Authentication**: Endless loops ([#21173](https://github.com/QwenLM/qwen-code/issues/21173)) and security risks ([#21176](https://github.com/QwenLM/qwen-code/issues/21176)).  
- **Platform-Specific Bugs**: Windows hot-reload ([#17489](https://github.com/QwenLM/qwen-code/issues/17489)) and CLI quirks ([#2596](https://github.com/QwenLM/qwen-code/issues/2596)).  

---  
*Digest generated from GitHub activity on 2026-12-18.* 🚀

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*