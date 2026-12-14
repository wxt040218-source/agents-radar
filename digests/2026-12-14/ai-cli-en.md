# AI CLI Tools Community Digest 2026-12-14

> Generated: 2026-12-14 10:12 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report: AI CLI Ecosystem (2026-12-14)  

## 1. Ecosystem Overview  
The AI CLI tools landscape shows maturation around subagent orchestration, session management, and platform reliability, with increasing focus on enterprise-grade features (OAuth, sandboxing) and local/offline capabilities. Community discussions reveal tensions between model flexibility and safety controls, while performance optimization (parallel tool calls, context trimming) remains a universal priority. Windows support gaps persist across tools despite being a top user pain point.

## 2. Activity Comparison  

| Tool             | Open Issues | PRs (24h) | Discussions | Release Status            |  
|------------------|------------|----------|-------------|---------------------------|  
| Claude Code      | 10+        | 0        | N/A         | No recent releases        |  
| OpenAI Codex     | 10+        | 10       | 3+          | No recent releases        |  
| Gemini CLI       | 10+        | 10       | N/A         | Nightly (v0.75.0)         |  
| GitHub Copilot   | 10         | 0        | N/A         | Patch (v1.0.126-4)        |  
| OpenCode         | 10+        | 10       | N/A         | No recent releases        |  
| Pi               | 10+        | 10       | 1           | No recent releases        |  
| Qwen Code        | 10+        | 10       | N/A         | Major (v0.30.0)           |  

*Note: "10+" indicates visibility into 10+ active issues/PRs in digests; exact counts may be higher.*

## 3. Shared Feature Directions  
- **Session Persistence**: Cold restore (Qwen #20068), compaction undo (OpenCode #54294), and cross-platform sync (Copilot #5468)  
- **Validation Workflows**: Self-testing agents (Gemini #17110) and budgeted deep validation (Gemini #21418)  
- **Platform Reliability**: Windows process management (Claude #111009, Pi #13100) and macOS auth (Codex #51667)  
- **Multi-Agent Tools**: Orchestration (Codex #67642, Gemini #17760) and async execution (Gemini #17754)  

## 4. Differentiation Analysis  

| Tool          | Focus Area                  | Target Users              | Technical Approach              |  
|---------------|----------------------------|--------------------------|--------------------------------|  
| Claude Code   | Desktop UX                  | Solo developers          | Tight IDE integration          |  
| OpenAI Codex  | TUI/Cloud hybrid            | Power users              | Model multiplexing             |  
| Gemini CLI    | Subagent architectures      | DevOps teams            | Native Bash affinity           |  
| GitHub Copilot| Enterprise CI/CD            | Organizations            | MCP-centric workflows          |  
| OpenCode      | Plugin ecosystems           | Extension developers     | TS-first toolchain            |  
| Pi            | Offline/local models        | Privacy-conscious users  | Multi-provider federation      |  
| Qwen Code     | Web Shell collaboration     | Remote teams            | Session checkpointing         |  

## 5. Community Momentum & Maturity  
**Highest Velocity**: Gemini CLI (parallel tool calls, sandboxing PRs) and Qwen Code (CI optimizations, v0.30.0 release)  
**Enterprise Focus**: GitHub Copilot (AWS WAF fixes) and OpenCode (payment/billing issues)  
**Emerging Niches**: Pi (local model showcases) and Claude Code (hierarchical UX refinements)  

## 6. Trend Signals  
- **Shift to Agentic Workflows**: Subagent configurability (Gemini #17760) and handoff protocols (Codex #67642) reflect demand for composable AI  
- **Offline Capabilities**: Pi’s Qwen4-35B-A3B demo (#13076) and Gemini’s zero-dependency sandboxing (#19873) signal local execution growth  
- **Toolchain Bloat Awareness**: Claude’s SVG rebuild (#100797) and Qwen’s CI time cuts (#18998) reveal optimization pressures  
- **Safety/UX Tension**: Codex’s false positives (#67402) vs. Copilot’s unresponsive prompts (#5723) highlight permission design challenges  

**Recommendation**: Teams prioritizing stability should evaluate Qwen Code or Gemini CLI, while those needing extensibility may favor OpenCode. Pi offers unique value for offline use cases.  

*Data source: Community digests as of 2026-12-14 UTC*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### **Claude Code Skills Community Highlights Report (2026-12-14)**  

---

#### **1. Top Skills Ranking (Most Discussed PRs)**  
- **[#1742: Fix `mcp-builder` for `mcp>=2`](anthropics/skills PR #1742)**  
  - **Functionality**: Updates the MCP Builder skill to support renamed `streamable_http_client` imports and custom HTTP header configuration.  
  - **Discussion**: Critical for backward compatibility with MCP v2+; fixes #1668.  
  - **Status**: OPEN (last updated 2026-10-08).  

- **[#1298: Fix `skill-creator` trigger evals](anthropics/skills PR #1298)**  
  - **Functionality**: Isolates trigger evaluations to prevent false misses, improves Windows/runtime failure handling.  
  - **Discussion**: Addresses race conditions and false negatives in skill testing.  
  - **Status**: OPEN (last updated 2026-09-16).  

- **[#1245: Add Notion & Resume Auditor Skills](anthropics/skills PR #1245)**  
  - **Functionality**:  
    - `notion-spec-to-implementation`: Breaks down specs into Notion tasks.  
    - `quantitative-resume-auditor`: Analyzes resumes for optimization.  
  - **Discussion**: High demand for productivity integrations.  
  - **Status**: OPEN (last updated 2026-10-15).  

- **[#525: Pyxel Retro Game Dev Skill](anthropics/skills PR #525)**  
  - **Functionality**: Adds Pyxel support for 2D game development (pixel art, sound, input).  
  - **Discussion**: Long-running interest in creative coding tools.  
  - **Status**: OPEN (last updated 2026-12-13).  

- **[#1975: Fix `pptx` Thumbnail Validation](anthropics/skills PR #1975)**  
  - **Functionality**: Rejects invalid `--cols` values in PowerPoint thumbnail generation.  
  - **Discussion**: Prevents silent failures (fixes #1809).  
  - **Status**: OPEN (last updated 2026-12-12).  

---

#### **2. Community Demand Trends (Top Issues)**  
- **Security & Trust**: [#492](anthropics/skills Issue #492) calls for namespace separation to prevent impersonation of official skills.  
- **Org-Wide Sharing**: [#228](anthropics/skills Issue #228) requests built-in team skill sharing (17 comments, 8 👍).  
- **Skill Trigger Reliability**: [#556](anthropics/skills Issue #556) highlights `run_eval.py` failing to trigger skills (13 comments).  
- **AI Governance**: [#412](anthropics/skills Issue #412) proposed a safety-focused `agent-governance` skill (closed but notable interest).  

---

#### **3. High-Potential Pending Skills**  
- **[#1771: ProofCore Contract Auditor](anthropics/skills PR #1771)**  
  - Smart contract audit + blockchain notarization (Web3 focus).  
- **[#1703: `md2video-audio`](anthropics/skills PR #1703)**  
  - Markdown-to-video with voiceovers (zero-cost pipeline).  
- **[#1615: `scnet-hpc`](anthropics/skills PR #1615)**  
  - HPC cluster management via SSH/Slurm.  

---

#### **4. Skills Ecosystem Insight**  
**The community’s top demand centers on *trust* (security, reliable triggers) and *productivity* (Notion, HPC, document automation), with growing interest in Web3 and multimedia workflows.**  

---  
*Data sourced from [anthropics/skills](https://github.com/anthropics/skills) as of 2026-12-14.*

---

# Claude Code Community Digest: 2026-12-14  

## 1. Today's Highlights  
Activity focused on cross-platform reliability issues (Windows performance, macOS auth flows) and Projects beta feedback. The top bug (#97226) reveals web/desktop session access inconsistencies, while multiple stale issues suggest recurring platform-specific reliability concerns.  

## 2. Releases  
No new releases in the last 24 hours.  

## 3. Hot Issues  

| Issue | Impact | Status |  
|-------|--------|--------|  
| [#97226](https://github.com/anthropics/claude-code/issues/97226) | Web users can't access Remote Control sessions without direct URLs, breaking workflow continuity (7 👍) | Open |  
| [#112150](https://github.com/anthropics/claude-code/issues/112150) | macOS desktop wastes compute diffing against stale origin/HEAD instead of local branch fork point | Open |  
| [#100797](https://github.com/anthropics/claude-code/issues/100797) | Desktop Code tab inefficiently rebuilds static SVGs, causing UI flicker and animation resets | Open |  
| [#109393](https://github.com/anthropics/claude-code/issues/109393) | `--json-schema` silently fails under agent tool restrictions, violating expected behavior | Open |  
| [#111009](https://github.com/anthropics/claude-code/issues/111009) | Windows/Git Bash shell snapshots timeout due to slow process creation (23s delays) | Open |  
| [#112220](https://github.com/anthropics/claude-code/issues/112220) | Critical DNS failures block API access on macOS | Open |  
| [#112203](https://github.com/anthropics/claude-code/issues/112203) | Windows GPU crashes under memory pressure lead to permanent UI freezes | Open |  
| [#112213](https://github.com/anthropics/claude-code/issues/112213) | Desktop lacks CLI-style push-to-talk keyboard dictation (1 👍) | Open |  
| [#112216](https://github.com/anthropics/claude-code/issues/112216) | Desktop sidebar lacks visual hierarchy between projects/sessions | Open |  
| [#112221](https://github.com/anthropics/claude-code/issues/112221) | Gmail connector needs "Send as" alias support | Open |  

## 4. Key PR Progress  
No pull requests updated in the last 24 hours.  

## 6. Feature Request Trends  
- **LSP Enhancements**: Project-scoped configs (#89472) and `/lsp` status command (#89473)  
- **Agent/Skill Expansion**: Slash command support in SendMessage (#100193)  
- **Desktop UX**: Hierarchical window management (#112206), project/session differentiation (#112216)  
- **MCP Improvements**: Gmail alias support (#112221), HTTP error handling (#112072)  

## 7. Developer Pain Points  
- **Platform Reliability**: Windows process creation delays (#111009), macOS DNS (#112220), GPU crashes (#112203)  
- **Session Management**: Web/desktop session access discrepancies (#97226), stale branch diffs (#112150)  
- **Auth Flows**: GitHub auth breaks requiring OAuth reconnection (#112218), MCP header formatting issues (#107604)  
- **Toolchain Confusion**: Silent tool restrictions (#109393), PowerShell/WSL conflicts (#111688)  

**Digest powered by Claude Developer Tools Analysis**  
*Data as of 2026-12-14 UTC*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# **OpenAI Codex Community Digest — 2026-12-14**  

## **Today's Highlights**  
The community is grappling with **persistent model capacity errors** on Windows (#64618, #67455) and **regressions in session controls** (#62943, #67800). Meanwhile, PRs focus on **TUI usability enhancements** (#67780, #67878) and **cross-platform reliability fixes** (#67745, #67732). Developers are increasingly sharing **multi-agent orchestration tools** (#67771, #67742).  

---

## **Releases**  
*No new releases in the last 24 hours.*  

---

## **Hot Issues**  
1. **🔴 [Windows Capacity Errors](#64618)**  
   Users report repeated "model at capacity" errors despite available quota, with 300s+ retries. Likely backend throttling. *(77 comments, 0 reactions)*  
2. **🔄 [Session Control Regression](#62943)**  
   Post-update loss of permission selectors and "Max reasoning effort" toggle in Work chats. *(64 comments, 29 👍)*  
3. **🐧 [Linux Audio Ducking Bug](#60537)**  
   Dictation permanently lowers playback gain if the stream ends prematurely. *(35 comments, 10 👍)*  
4. **🖥️ [macOS VM Auth Block](#51667)**  
   Codex messages blocked after update, possibly due to VM safety checks. *(21 comments, 7 👍)*  
5. **📉 [Astra 6.3 Rate Limit Drain](#67551)**  
   Excessive cached context consumption depletes quotas rapidly despite recent 3x increase. *(2 comments, 0 👍)*  
6. **🔒 [Safety False Positives](#67402)**  
   GPT-6.3 Astra terminates immediately for security when reproducing issues, blocking debugging. *(3 comments, 0 👍)*  
7. **📂 [Project Sync Failures](#66453)**  
   Mobile apps fail to show paired Windows PC project lists despite searchability. *(2 comments, 0 👍)*  
8. **🔄 [Model Picker Glitches](#67357)**  
   GPT-6.3 Astra disappears from Windows Desktop picker, restored via CLI workaround. *(4 comments, 5 👍)*  
9. **🧩 [Cross-Session Coordination](#67642)**  
   Feature request for inter-session agent communication (e.g., task handoffs). *(4 comments, 0 👍)*  
10. **🗑️ [Delete vs. Archive](#25753)**  
    Longstanding request to separate thread deletion from archiving. *(2 comments, 1 👍)*  

---

## **Key PR Progress**  
1. **🎛️ [TUI Model Visibility](#67878)**  
   Displays selected model next to `/model` in slash menu. *(Merged)*  
2. **⚡ [Workspace Cache Optimization](#67809)**  
   Skips redundant project file reloads on cached routes. *(Merged)*  
3. **🗣️ [Voice Call Stability](#67747)**  
   Binds Cloud calls to their originating backend to prevent disconnects. *(Merged)*  
4. **💤 [Sleep Detection](#67745)**  
   macOS now detects system sleep during TUI calls to avoid hangs. *(Merged)*  
5. **📜 [Partial Reply Cleanup](#67796)**  
   Discards incomplete fragments after reconnecting to Cloud. *(Merged)*  
6. **🔍 [Metadata Propagation](#31911)**  
   Forwards turn metadata to standalone web searches. *(Open)*  
7. **🧹 [SQLite Auto-Vacuum](#67795)**  
   Enables incremental vacuuming by default on Windows. *(Merged)*  
8. **📋 [Vim-Style Yanking](#67780)**  
   Adds `yy`/`yw` motions to TUI select mode. *(Merged)*  
9. **🛡️ [Guardian Catalog Sync](#67735)**  
   Uses live model catalog for policy reviews. *(Merged)*  
10. **📎 [WSL Clipboard Fix](#67665)**  
    Supports PNG-only clipboard images in WSL. *(Merged)*  

---

## **Hot Discussions** *(Show and Tell / Ideas)*  
### **Multi-Agent Tools**  
- **[AgentForge](#67771)**: Harness for Worker+Evaluator agents with Rust CLI.  
- **[AI Orchestrator](#67742)**: macOS tool for quota-failing agent handoffs.  
- **[Clean Code v3.1](#67861)**: Linter guardrails to block debug slop.  

### **Workflow Challenges**  
- **[Long-Horizon Drift](#64264)**: Keeping Codex on track during extended sessions.  
- **[Hierarchical Projects](#66171)**: Proposal for instruction inheritance.  
- **[Lost Edit Detection](#67778)**: Reproducible case of silent failures.  

### **Security**  
- **[FinShield](#67629)**: Blocks mortgage doc prompt injections.  

---

## **Feature Request Trends**  
1. **Cross-Session Coordination** (#67642, #67771)  
2. **Enhanced Model Visibility** (#67878, #67357)  
3. **Hierarchical Project Management** (#66171)  
4. **Safety/Flexibility Balance** (#67402, #67102)  
5. **Multi-Agent Tooling** (#67742, #66021)  

---

## **Developer Pain Points**  
- **Capacity Throttling**: Frequent "model at capacity" errors (#64618, #67455).  
- **UI Regressions**: Missing controls post-update (#62943, #67800).  
- **Rate Limit Leaks**: Context caching drains quotas (#67551).  
- **VM/Cross-Platform Issues**: macOS VMs blocked (#51667), WSL quirks (#67665).  
- **Safety False Positives**: Overly aggressive blocks (#67402, #67102).  

---  
*Digest generated from [openai/codex](https://github.com/openai/codex) data.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest - 2026-12-14  

## **Today's Highlights**  
The nightly release (v0.75.0) fixes shell parsing alignment with Bash standards, while ongoing work focuses on subagent architecture improvements and security enhancements. Top discussions revolve around agent resumability, async execution, and validation workflows.  

---

## **Releases**  
**[v0.75.0-nightly.20261214](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261214.g1ae374fd5)**  
- Fixes shell comment/line-continuation parsing to align with Bash word boundaries ([#30748](https://github.com/google-gemini/gemini-cli/pull/30748)).  

---

## **Hot Issues**  
1. **[#19873: Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)**  
   *Proposes leveraging Gemini 3’s native Bash affinity via secure sandboxing for tool chaining (e.g., `grep`/`sed`).*  
   **Reaction**: +1, community highlights UX/security trade-offs.  

2. **[#21409: Generalist Agent Hangs](https://github.com/google-gemini/gemini-cli/issues/21409)**  
   *Critical bug where agent hangs indefinitely when deferring to subagents (P1, 8 comments).*  
   **Workaround**: Disabling subagents resolves it temporarily.  

3. **[#17110: Self-Validating Agents](https://github.com/google-gemini/gemini-cli/issues/17110)**  
   *Requests agents auto-validate changes to counter LLM non-determinism (6 comments).*  

4. **[#17602: Machine-to-Machine Auth](https://github.com/google-gemini/gemini-cli/issues/17602)**  
   *Tracks OAuth 2.0 for service-to-service auth (low-priority but foundational for CI/CD).*  

5. **[#17760: Subagent Configurability](https://github.com/google-gemini/gemini-cli/issues/17760)**  
   *Epic for tool/policy/hooks configurability in subagents (3 comments, +2).*  

6. **[#21418: Opt-In Deep Validation](https://github.com/google-gemini/gemini-cli/issues/21418)**  
   *Requests budgeted time/resources for thorough validation (e.g., build/test cycles).*  

7. **[#17120: Parallel Tool Calling](https://github.com/google-gemini/gemini-cli/issues/17120)**  
   *Performance optimization epic for concurrent tool execution.*  

8. **[#18062: Cloud Shell API Error](https://github.com/google-gemini/gemini-cli/issues/18062)**  
   *Fatal "Entity Not Found" errors in Google Cloud Lab environments (2 comments).*  

9. **[#17754: Async Subagents](https://github.com/google-gemini/gemini-cli/issues/17754)**  
   *Feature request for non-blocking subagent execution (2 comments).*  

10. **[#19561: Tactful Extraction](https://github.com/google-gemini/gemini-cli/issues/19561)**  
    *Proposes surgical code reads via `grep_search` → `file_read` hierarchy to reduce token bloat.*  

---

## **Key PR Progress**  
1. **[#30817](https://github.com/google-gemini/gemini-cli/pull/30817): Fix ACP Workspace Settings**  
   Loads workspace `.gemini/settings.json` correctly on session load.  

2. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819): Persist ACP Approval Mode**  
   Prevents silent reverts to `yolo` mode after adapter restarts.  

3. **[#29822](https://github.com/google-gemini/gemini-cli/pull/29822): Context Overflow Guard**  
   Caps `SearchText` matches to avoid window overflows (fixes #17448).  

4. **[#30768](https://github.com/google-gemini/gemini-cli/pull/30768): Graceful Compression Failures**  
   Prevents auxiliary LLM errors from aborting user turns.  

5. **[#30524](https://github.com/google-gemini/gemini-cli/pull/30524): Tier 1 MCP Instructions**  
   Ensures MCP server instructions persist in system prompts.  

6. **[#30661](https://github.com/google-gemini/gemini-cli/pull/30661): Session Deletion Fix**  
   Supports short/hyphenated session IDs (e.g., `--session-id demo`).  

7. **[#30772](https://github.com/google-gemini/gemini-cli/pull/30772): Suppress ENOENT Warnings**  
   Reduces noise from transient dir scans (e.g., `.gemini/projects.json.lock`).  

8. **[#30521](https://github.com/google-gemini/gemini-cli/pull/30521): Shell Command Error Reporting**  
   Adds exit codes/status to `stream-json` outputs for failed commands.  

9. **[#30813](https://github.com/google-gemini/gemini-cli/pull/30813): Session Resume Robustness**  
   Fixes prefix-match false negatives in session resumes.  

10. **[#30818](https://github.com/google-gemini/gemini-cli/pull/30818): ACP EOF Handling**  
    Ensures clean exits when ACP clients disconnect without `session/close`.  

---

## **Feature Request Trends**  
- **Subagent Maturity**: Async execution (#17754), resumability (#17758), and configurability (#17760) dominate.  
- **Validation**: Deep validation (#21418) and self-testing agents (#17110) are recurring themes.  
- **Performance**: Parallel tool calls (#17120) and "tactful" context trimming (#19561) aim to reduce latency/token waste.  

---

## **Developer Pain Points**  
- **Agent Reliability**: Hangs (#21409) and Cloud Shell errors (#18062) disrupt workflows.  
- **Context Management**: Overflow risks (#29822) and session persistence (#30819) need加固.  
- **Tool UX**: Confirmation blocking for async agents (#17756) and unclear MCP instructions (#30524) cause friction.  

---  
*Digest generated from [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) data.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest (2026-12-14)  

---

#### **Today's Highlights**  
- **Browser Use v0.4.0** launched with faster script execution and improved navigation reliability ([Release Notes](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4)).  
- Critical **MCP OAuth reuse** fix for headless servers and Windows sandbox failures under build 26300 dominate issue reports.  
- Community debates **permission prompt bugs** and **BYOK OTel export regressions** in recent versions.  

---

#### **Releases**  
- **v1.0.126-4** ([Link](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4))  
  - **Improved**: Browser Use upgraded to 0.4.0 (20% faster script execution, preserved auth states).  
  - **Fixed**: OAuth token reuse for `COPILOT_HOME`-sharing processes in headless mode.  

---

#### **Hot Issues**  
1. **[#997](https://github.com/github/copilot-cli/issues/997)** (Linux) - Syntax error breaks CLI post-upgrade. **Why it matters**: Blocks all functionality for Linux users; no workaround confirmed.  
2. **[#5568](https://github.com/github/copilot-cli/issues/5568)** (Enterprise) - AWS WAF blocks MCP requests lacking `User-Agent`. **Impact**: Enterprise deployments fail silently.  
3. **[#5755](https://github.com/github/copilot-cli/issues/5755)** (Windows) - Sandboxed commands crash on Windows 26H2 (`HRESULT 0x80070005`). **Urgency**: 100% failure rate for sandbox users.  
4. **[#5723](https://github.com/github/copilot-cli/issues/5723)** (Permissions) - "Yes" approval prompts unresponsive. **Community reaction**: Frustration over security workflow blockers.  
5. **[#5583](https://github.com/github/copilot-cli/issues/5583)** (BYOK) - OTel file not exported for unauthenticated `-p` runs. **Regression**: Broke observability for CI pipelines.  
6. **[#5468](https://github.com/github/copilot-cli/issues/5468)** (Sessions) - Remote control fails with relay errors. **Users affected**: GitHub Mobile/android clients.  
7. **[#5756](https://github.com/github/copilot-cli/issues/5756)** (Security) - Repository configs override user restrictions. **Risk**: Undermines safety controls in trusted folders.  
8. **[#5219](https://github.com/github/copilot-cli/issues/5219)** (Models) - Subagent falls back to 128k model, exceeding caps. **Root cause**: Orphaned model IDs in long sessions.  
9. **[#5715](https://github.com/github/copilot-cli/issues/5715)** (Tools) - Feature request for agent-driven desktop notifications. **Votes**: Early +2 from power users.  
10. **[#5758](https://github.com/github/copilot-cli/issues/5758)** (Remote) - Windows AHP catalog contention breaks multi-process workflows. **Workaround**: Manual `ahpEnvironment.computeId` override.  

---

#### **Key PR Progress**  
*No PRs updated in the last 24h.*  

---

#### **Feature Request Trends**  
- **Enhanced notifications** (#5715): Agents demand direct desktop alert capabilities.  
- **Stricter security controls** (#5756): Prevent repository files from overriding user denials.  
- **BYOK improvements** (#5583): Restore OTel exports for CI workflows.  

---

#### **Developer Pain Points**  
1. **Silent failures**: AWS WAF blocks (#5568) and OTel regressions (#5583) lack clear errors.  
2. **Platform-specific instability**: Windows sandbox (#5755) and Linux syntax errors (#997) disrupt workflows.  
3. **Permission UX bugs** (#5723): Approval prompts intermittently broken.  
4. **Session management**: Remote control (#5468) and AHP contention (#5758) hinder collaboration.  

---  
*Digest generated from [github.com/github/copilot-cli](https://github.com/github/copilot-cli) data.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest · 2026-12-14  

---

#### **Today's Highlights**  
Critical fixes dominated activity, with notable progress on session management (#62523, #51144) and Unicode handling (#62247). Desktop performance optimizations (e.g., #70905) and plugin error handling (#61235) saw rapid PR merges, while payment (#45278) and model output issues (#50206) sparked heated debate.  

---

#### **Releases**  
No new releases in the last 24 hours.  

---

#### **Hot Issues**  
1. **[Payment Declined After 3 Months](https://github.com/anomalyco/opencode/issues/45278)**  
   Users report sudden subscription payment failures despite valid cards (53 comments). Suspected gateway bug; team investigating.  

2. **[Malformed XML/DSML Output](https://github.com/anomalyco/opencode/issues/50206)**  
   High-severity bug causes Go models to emit invalid tool-call XML, breaking workflows (22 comments).  

3. **[Zen Model Billing Leak](https://github.com/anomalyco/opencode/issues/41697)**  
   Disabled Zen models still incur charges via GPT-5.6-Luna auto-fallback (6 comments).  

4. **[Undo Compaction Demand](https://github.com/anomalyco/opencode/issues/54294)**  
   Users demand reversible session compaction after losing critical context (5 comments, +2 👍).  

5. **[NFC/NFD Patch Failures](https://github.com/anomalyco/opencode/issues/62247)**  
   Closed issue #31651 resurfaced: Unicode normalization breaks patching (2 comments). *Fixed in #70876.*  

6. **[Global Config Overrides](https://github.com/anomalyco/opencode/issues/60410)**  
   Project `experimental` blocks silently disable global settings (3 comments).  

7. **[Negative Token Counters](https://github.com/anomalyco/opencode/issues/70884)**  
   Stats emit negative model tokens after DB migrations (3 comments).  

8. **[GLM Privacy Claims](https://github.com/anomalyco/opencode/issues/50357)**  
   Docs’ "0-day retention" for GLM models lacks auditability (3 comments).  

9. **[V2 Docs Regression](https://github.com/anomalyco/opencode/issues/50683)**  
   V2 documentation criticized as outdated vs. V1 (3 comments, +1 👍).  

10. **[Plugin Session ID Loss](https://github.com/anomalyco/opencode/issues/70860)**  
    Native TS plugins receive empty `sessionID` in panels (4 comments).  

---

#### **Key PR Progress**  
1. **[#70876](https://github.com/anomalyco/opencode/pull/70876)**  
   Fixes Unicode NFC/NFD patch matching (closes #62247).  

2. **[#70879](https://github.com/anomalyco/opencode/pull/70879)**  
   Prevents session message sequence collisions (closes #62523).  

3. **[#70890](https://github.com/anomalyco/opencode/pull/70890)**  
   Isolates tabs/selections by server (closes #47998).  

4. **[#70905](https://github.com/anomalyco/opencode/pull/70905)**  
   Optimizes desktop tab-strip performance for 100+ tabs.  

5. **[#70874](https://github.com/anomalyco/opencode/pull/70874)**  
   Standardizes session-not-found errors for plugins (closes #61235).  

6. **[#70877](https://github.com/anomalyco/opencode/pull/70877)**  
   Stabilizes websearch tool descriptions across years (closes #62548).  

7. **[#70891](https://github.com/anomalyco/opencode/pull/70891)**  
   Restores migrated V1 sessions with `NULL` paths (closes #51144).  

8. **[#70906](https://github.com/anomalyco/opencode/pull/70906)**  
   Fixes CSV preview for CR-only line endings (closes #66510).  

9. **[#70910](https://github.com/anomalyco/opencode/pull/70910)**  
   Displays permission-hook reasons in ACP requests (closes #70904).  

10. **[#70898](https://github.com/anomalyco/opencode/pull/70898)**  
    Renders session shortcut tooltips as keycaps.  

---

#### **Feature Request Trends**  
- **Undo/Revert Operations**: High demand for session compaction reversal (#54294) and finer undo granularity.  
- **Model Transparency**: Requests for verifiable privacy controls (#50357) and billing opt-outs (#41697).  
- **Local/Remote Isolation**: Tabs (#47998) and configs (#60410) need stricter separation.  
- **Unicode Resilience**: NFC/NFD handling (#62247) and text encoding fixes.  

---

#### **Developer Pain Points**  
- **Silent Failures**: Config overrides (#60410), negative counters (#70884), and dropped plugin messages (#70904).  
- **Documentation Gaps**: V2 docs lag behind V1 (#50683).  
- **Tool Interop**: XML/DSML output breaks pipelines (#50206).  
- **Performance**: Desktop freezes (#66562) and scroll delays (#70902).  

---  
*Digest generated from [anomalyco/opencode](https://github.com/anomalyco/opencode) data.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

### Pi Community Digest · 2026-12-14  

---

#### **Today’s Highlights**  
The community actively debated reliability fixes for AI providers (`openai-codex`, `google-ai-ultra`) and OAuth token handling, while several PRs focused on Windows compatibility and performance optimizations. A notable user showcase demonstrated Pi’s offline capability with a local **Qwen4-35B-A3B** model ([#13076](https://github.com/earendil-works/pi/discussions/13076)).  

---

#### **Releases**  
No new releases in the last 24 hours.  

---

#### **Hot Issues**  
1. **`openai-codex` Connection Reliability** ([#4945](https://github.com/earendil-works/pi/issues/4945))  
   Persistent TUI freezes during `gpt-5.5` interactions, requiring manual abort. Community proposals include retry logic and better stream timeouts (88 comments, 35 👍).  

2. **Google AI Ultra Cache Misses** ([#12965](https://github.com/earendil-works/pi/issues/12965))  
   Frequent 0% prompt cache hits in single-account sessions, impacting `gemini-4-neon` efficiency (9 comments).  

3. **OAuth Token Loss on RPC Exit** ([#11692](https://github.com/earendil-works/pi/issues/11692))  
   Critical `invalid_grant` errors when RPC processes stop mid-refresh (6 comments).  

4. **Image-Only Message Failures** ([#12964](https://github.com/earendil-works/pi/issues/12964))  
   `google-interactions` returns `400` for image-only inputs; workaround proposed (2 comments).  

5. **MCP Server Misrouting** ([#13108](https://github.com/earendil-works/pi/issues/13108))  
   Regression: Codemode silently invokes wrong MCP servers due to naming collisions (2 comments).  

6. **Windows Terminal Input Bugs** ([#13115](https://github.com/earendil-works/pi/issues/13115))  
   Inherited Win32 input mode breaks Backspace/Enter in `pi -ne` (2 comments).  

7. **Codemode Sandbox Limitations** ([#13099](https://github.com/earendil-works/pi/issues/13099))  
   Missing `setTimeout` primitive fails GLM model scripts (2 comments).  

8. **Durable Batching Proposal** ([#12471](https://github.com/earendil-works/pi/issues/12471))  
   Request to optimize independent tool calls (e.g., file reads) into batch requests (5 comments).  

9. **Nix Build Missing GPT-6.3** ([#13048](https://github.com/earendil-works/pi/issues/13048))  
   Nix package omits `gpt-6.3-astra` despite npm inclusion (2 comments, 2 👍).  

10. **Local Settings Overrides** ([#13104](https://github.com/earendil-works/pi/issues/13104))  
    Request for machine-local `settings.local.json` to manage model overrides (2 comments).  

---

#### **Key PR Progress**  
1. **Windows Command Fixes** ([#13110](https://github.com/earendil-works/pi/pull/13110))  
   Ensures Windows `exec` commands terminate cleanly via job objects.  

2. **PowerShell Telemetry Opt-Out** ([#13102](https://github.com/earendil-works/pi/pull/13102))  
   Disables telemetry for `powershell` tool calls, saving ~300 ms/command.  

3. **OAuth Refresh Rate Limit Fix** ([#13106](https://github.com/earendil-works/pi/pull/13106))  
   Prevents duplicate refresh attempts on 429 errors.  

4. **TUI Streaming Optimizations** ([#12978](https://github.com/earendil-works/pi/pull/12978))  
   Reuses markdown tokens during streaming (8 ms → 0.7 ms per append).  

5. **Windows Path Handling** ([#13100](https://github.com/earendil-works/pi/pull/13100))  
   Normalizes Windows path comparisons for vaults and plugins.  

6. **Key Vault Windows Support** ([#13086](https://github.com/earendil-works/pi/pull/13086))  
   Enables secrets storage on Windows via profile-based ACLs.  

7. **SSH Batch Mode for Plugins** ([#13082](https://github.com/earendil-works/pi/pull/13082))  
   Prevents credential prompts during plugin installs.  

8. **Live Chat Visibility Fix** ([#13123](https://github.com/earendil-works/pi/pull/13123))  
   Preserves streaming output during settings changes.  

9. **Pi Roam Intro for New Users** ([#13075](https://github.com/earendil-works/pi/pull/13075))  
   Adds onboarding animation for first-time launches.  

10. **Argument Shimming Fix** ([#13118](https://github.com/earendil-works/pi/pull/13118))  
    Prevents `edit` tool from corrupting transcript arguments.  

---

#### **Hot Discussions**  
- **Show & Tell**: Terminal-Bench 2.1 results with **Qwen4-35B-A3B** highlight Pi’s offline potential ([#13076](https://github.com/earendil-works/pi/discussions/13076)).  

---

#### **Feature Request Trends**  
- **Batch Tool Calls**: Demand for parallel execution of independent operations (e.g., file reads).  
- **Local Configuration**: Machine-specific settings (models, device IDs) without global overrides.  
- **Windows Parity**: Key vaults, path handling, and terminal input fixes.  

---

#### **Developer Pain Points**  
- **OAuth Reliability**: Token loss during RPC exits and rate-limited refreshes.  
- **Provider Stability**: `openai-codex` freezes and Google AI cache inefficiencies.  
- **Windows Sandboxing**: Missing primitives (e.g., `setTimeout`) and input quirks.  

---  
*Digest generated from [github.com/earendil-works/pi](https://github.com/earendil-works/pi) data.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here's the structured Qwen Code community digest for **2026-12-14**:

---

### 1. **Today's Highlights**  
- **v0.30.0 release** introduces Web Shell sidebar improvements, including AI-assisted draft title generation ([#19845](https://github.com/QwenLM/qwen-code/pull/19845)).  
- Persistent hook disabling and **session-scoped model settings** emerge as hot topics after a regression ([#20439](https://github.com/QwenLM/qwen-code/issues/20439)).  
- CI/CD optimizations gain traction with proposals to cut PR validation time from **50+ minutes** ([#18998](https://github.com/QwenLM/qwen-code/issues/18998)).  

---

### 2. **Releases**  
- **[v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.0)**:  
  - Desktop/CLI/SDK versions aligned.  
  - Web Shell adds AI draft title generation (opt-in).  
  - Smoke test stabilizations for session retries.  
- **TypeScript SDK v0.1.52**: Bundles CLI v0.30.0 for compatibility.  

---

### 3. **Hot Issues**  
| Issue | Impact | Status |  
|-------|--------|--------|  
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **Main CI blocking merges** for 2 months (729 comments). | Open |  
| [#20439](https://github.com/QwenLM/qwen-code/issues/20439) | `session/set_model` pollutes global config by default. | Open (P2) |  
| [#18998](https://github.com/QwenLM/qwen-code/issues/18998) | Push to halve CI pipeline time (45→25 mins). | Open (P2) |  
| [#20068](https://github.com/QwenLM/qwen-code/issues/20068) | Proposal: Hosted Session restore from checkpoints. | Open (P2) |  
| [#20115](https://github.com/QwenLM/qwen-code/issues/20115) | **One oversized image drops all images** in batch requests. | Closed (P2) |  
| [#20504](https://github.com/QwenLM/qwen-code/issues/20504) | Web Shell workspace sessions fail with non-default models. | Open (P1) |  
| [#19192](https://github.com/QwenLM/qwen-code/issues/19192) | Web Shell marks tools as failed if approved early. | Open (P1) |  
| [#17682](https://github.com/QwenLM/qwen-code/issues/17682) | Ripgrep UTF-8 edge cases and perf anomalies. | Open (P2) |  
| [#20442](https://github.com/QwenLM/qwen-code/issues/20442) | TS file-size ratchet broken on `main`. | Closed (P2) |  
| [#14250](https://github.com/QwenLM/qwen-code/issues/14250) | Managed Agent drops envelopes during broker outages. | Closed (P2) |  

---

### 4. **Key PR Progress**  
| PR | Change | Impact |  
|----|--------|--------|  
| [#20508](https://github.com/QwenLM/qwen-code/pull/20508) | Fixes image-proxy DNS rebinding risks. | Security |  
| [#20484](https://github.com/QwenLM/qwen-code/pull/20484) | Makes `session/set_model` session-scoped by default. | UX |  
| [#20483](https://github.com/QwenLM/qwen-code/pull/20483) | Web Shell triage now tracks active turns accurately. | Stability |  
| [#20365](https://github.com/QwenLM/qwen-code/pull/20365) | Caches voice status reads to cut latency. | Performance |  
| [#20463](https://github.com/QwenLM/qwen-code/pull/20463) | Lossless transcript compaction with self-heal. | Scalability |  
| [#20456](https://github.com/QwenLM/qwen-code/pull/20456) | Enforces **diff-scoped** TS file-size checks. | DevEx |  
| [#20482](https://github.com/QwenLM/qwen-code/pull/20482) | Fixes Web Shell tool status after approval. | UX |  
| [#19964](https://github.com/QwenLM/qwen-code/pull/19964) | Adds hooks management API and UI. | Features |  
| [#20451](https://github.com/QwenLM/qwen-code/pull/20451) | Preserves 503 contention errors in Managed Agent. | Stability |  
| [#20398](https://github.com/QwenLM/qwen-code/pull/20398) | Stabilizes MCP OAuth callbacks and refresh. | Security |  

---

### 6. **Feature Request Trends**  
- **CI/CD Optimization**: Split/prioritize tests, cache builds ([#18998](https://github.com/QwenLM/qwen-code/issues/18998)).  
- **Cold Session Restore**: Checkpoint-based recovery ([#20068](https://github.com/QwenLM/qwen-code/issues/20068)).  
- **Performance**: Reduced main-thread CPU for streaming ([#20229](https://github.com/QwenLM/qwen-code/issues/20229)).  
- **Web Shell UX**: Better tool status tracking ([#19192](https://github.com/QwenLM/qwen-code/issues/19192)).  

---

### 7. **Developer Pain Points**  
- **CI Flakiness**: Main CI fails with opaque errors ([#14724](https://github.com/QwenLM/qwen-code/issues/14724)).  
- **Config Leaks**: Session-scoped changes pollute global state ([#20439](https://github.com/QwenLM/qwen-code/issues/20439)).  
- **Toolchain Fragility**: File-size ratchet blocks PRs ([#20442](https://github.com/QwenLM/qwen-code/issues/20442)).  
- **Managed Agent Reliability**: Journal drops during outages ([#14250](https://github.com/QwenLM/qwen-code/issues/14250)).  

--- 

*Digest generated from GitHub activity as of 2026-12-14.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*