# AI CLI Tools Community Digest 2026-12-17

> Generated: 2026-12-17 02:45 UTC | Tools covered: 7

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

### **AI CLI Tools Ecosystem: Cross-Community Analysis (2026-12-17)**  

---

#### **1. Ecosystem Overview**  
The AI CLI tools ecosystem remains highly dynamic, with Anthropic, OpenAI, Google, and GitHub maintaining dominant positions while niche players like Pi and Qwen Code carve out specialized use cases. Key themes include **multi-agent orchestration** (MCP/server events), **desktop integration** (Windows/Linux sandboxing, TUI optimization), and **cost transparency** (usage tracking, model-switch alerts). Open-source alternatives (OpenCode, Pi) emphasize configurability, while commercial tools (Copilot CLI, Claude Code) prioritize enterprise workflows and security hardening.  

---

#### **2. Activity Comparison**  

| Tool           | Issues Count | PR Count | Discussions | Release Status               |  
|----------------|--------------|----------|-------------|-------------------------------|  
| Claude Code    | 10+ Hot      | 1        | N/A         | v2.1.349 (MCP beta)           |  
| OpenAI Codex   | 10+ Hot      | 10       | 4           | rust-v0.180.0-alpha.2         |  
| Gemini CLI     | 10 Hot       | 10       | N/A         | v0.76.0-nightly (security)    |  
| GitHub Copilot | 10 Hot       | 0        | N/A         | v1.0.129-2 (sandboxing)       |  
| OpenCode       | 10 Hot       | 10       | N/A         | No releases (UI refactor)     |  
| Pi             | 10 Hot       | 10       | 1           | No releases (canvas tools)    |  
| Qwen Code      | 10 Hot       | 10       | N/A         | v0.30.5 (PR review tools)     |  

*Notes: Discussions are minimal except for OpenAI Codex. Pi uniquely blends collaborative features (e.g., canvas tools).*  

---

#### **3. Shared Feature Directions**  
- **Multi-Agent Control** (MCP events): Claude Code (beta), Gemini CLI (scoped timeouts), Copilot CLI (sandboxing).  
- **Windows Stability**: All tools except Qwen Code report critical Windows-specific bugs (e.g., credential floods in Copilot, IDE failures in Claude).  
- **Cost/Quota Transparency**: OpenAI Codex (rate-limit regressions), Claude Code (silent model switches), Gemini CLI (quota visibility).  
- **Safety vs. Flexibility**: Tension between safeguards (Claude’s bio filters) and workflow needs (Pi’s auth races, OpenCode’s free-tier bugs).  

---

#### **4. Differentiation Analysis**  
- **Enterprise Focus**:  
  - *Claude Code*: MCP/server events for large-scale automation.  
  - *Copilot CLI*: Tight GitHub integration, strict sandboxing.  
- **Specialized Use Cases**:  
  - *Pi*: Collaborative tools (canvas, real-time cursors) for creative workflows.  
  - *Qwen Code*: CI/CD optimization (PR review, Agent Teams).  
- **Open-Source Flexibility**:  
  - *OpenCode*: Multi-server isolation, mobile readiness.  
  - *Gemini CLI*: POSIX-native sandboxing, AST-aware tooling.  

---

#### **5. Community Momentum & Maturity**  
- **Most Active**: OpenAI Codex (high PR velocity, diverse discussions) and Claude Code (emotional engagement on "Buddy" removal).  
- **Rapid Iteration**: Gemini CLI (security hardening) and Pi (canvas tools merged daily).  
- **Emerging**: Qwen Code (CI focus) and OpenCode (mobile/desktop refactors).  

---

#### **6. Trend Signals**  
- **Shift to Agentic Workflows**: MCP/server events (Claude, Gemini) and subagent polish (OpenCode, Qwen).  
- **Desktop Dominance**: Windows support is a universal pain point; Linux sandboxing (Pi, Gemini) gains traction.  
- **Developer Trust Issues**: Silent failures (model switches, tool drops) plague all tools, demanding better diagnostics.  

**Recommendations**: Prioritize tools based on use case—enterprise automation (Claude/Codex), creative collaboration (Pi), or CI/CD (Qwen). Monitor Gemini CLI for security-first workflows and OpenCode for open-source flexibility.  

*Data source: GitHub community digests as of 2026-12-17.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### Claude Code Skills Community Highlights Report (2026-12-17)  

---

#### 1. **Top Skills Ranking** (by discussion activity)  

- **[#1742: MCP Builder Fix](https://github.com/anthropics/skills/pull/1742)**  
  **Functionality**: Updates the MCP client to support `streamable_http_client` imports and custom headers in v2+.  
  **Discussion**: Critical for compatibility with newer MCP versions; awaiting review.  
  **Status**: Open  

- **[#1298: Skill Creator Trigger Fix](https://github.com/anthropics/skills/pull/1298)**  
  **Functionality**: Isolates trigger evaluations to prevent false negatives on Windows/runtime failures.  
  **Discussion**: Addresses cross-platform reliability; active debug feedback.  
  **Status**: Open  

- **[#1245: Notion + Resume Skills](https://github.com/anthropics/skills/pull/1245)**  
  **Functionality**: Converts Notion specs into actionable tasks and audits resumes quantitatively.  
  **Discussion**: High demand for productivity integrations; stalled on spec refinements.  
  **Status**: Open  

- **[#525: Pyxel Game Dev](https://github.com/anthropics/skills/pull/525)**  
  **Functionality**: Adds retro game development support (pixel art, sound, input) via Pyxel.  
  **Discussion**: Long-standing PR with consistent updates; likely to merge.  
  **Status**: Open  

- **[#1975/#1792: DOCX/PPTX Fixes](https://github.com/anthropics/skills/pull/1975 / #1792)**  
  **Functionality**: Validates LibreOffice outputs (timeouts, orphaned comments) and enforces PPTX column rules.  
  **Discussion**: Critical for enterprise document workflows.  
  **Status**: Open  

---

#### 2. **Community Demand Trends**  

- **Organizational Sharing** ([#228](https://github.com/anthropics/skills/issues/228)): Native team skill-sharing (vs. manual file transfers).  
- **Security Governance** ([#492](https://github.com/anthropics/skills/issues/492)): Namespace trust boundaries for community skills.  
- **Quality Control** ([#1385](https://github.com/anthropics/skills/issues/1385)): Multi-stage reasoning pipelines for output validation.  
- **Token Efficiency** ([#1487](https://github.com/anthropics/skills/issues/1487)): Context window optimization in core skills.  

---

#### 3. **High-Potential Pending Skills**  

- **[#1771: ProofCore Contract Auditor](https://github.com/anthropics/skills/pull/1771)**  
  Blockchain smart contract analysis with Merkle-proof anchoring.  
- **[#1703: MD-to-Video/Audio](https://github.com/anthropics/skills/pull/1703)**  
  Zero-cost Markdown-to-video pipelines with voiceovers.  
- **[#1615: HPC Cluster Mgmt](https://github.com/anthropics/skills/pull/1615)**  
  SSH/Slurm workflow automation for high-performance computing.  

---

#### 4. **Skills Ecosystem Insight**  

The community’s sharpest demand is **enterprise-ready reliability**—cross-platform fixes ([#1298](https://github.com/anthropics/skills/pull/1298)), security audits ([#492](https://github.com/anthropics/skills/issues/492)), and scalable collaboration ([#228](https://github.com/anthropics/skills/issues/228)) dominate discussions.

---

# Claude Code Community Digest - 2026-12-17  

## 1. Today's Highlights  
The community remains engaged with the new MCP server events beta (v2.1.349) and the controversial removal of the Buddy feature, now a top-voted issue. Authentication and model selection issues are emerging as critical pain points, while Windows-specific bugs dominate recent reports.  

## 2. Releases  
### v2.1.349  
- Added **MCP server events subscription** (beta for Pro/Max/Ultra users) with [feedback requested](https://github.com/anthropics/claude-code/issues)  
- Introduced Claude Platform plugin for API doc search  
- *Later patches (v2.1.350-351) delivered reliability fixes*  

## 3. Hot Issues  

| Issue | Summary | Community Impact |  
|-------|---------|------------------|  
| [#45596](https://github.com/anthropics/claude-code/issues/45596) | **"Bring Back Buddy" movement** gains traction with 1,210+ 👍 and 268 comments. Removed feature was a beloved coding companion. | Emotional开发者反应, highest engagement this month |  
| [#27302](https://github.com/anthropics/claude-code/issues/27302) | **Multi-account Connector support** requested for web | 349 comments show demand for enterprise-scale workflows |  
| [#118035](https://github.com/anthropics/claude-code/issues/118035) | **Silent model switch** from Opus→Fable for Max plan users | Raises billing/transparency concerns |  
| [#97369](https://github.com/anthropics/claude-code/issues/97369) | **MCP tool updates don't propagate** to active sessions | Blocks connector development |  
| [#108742](https://github.com/anthropics/claude-code/issues/108742) | **Overzealous [bio] safeguards** halt molecular research | Scientific users report workflow interruptions |  
| [#116922](https://github.com/anthropics/claude-code/issues/116922) | **Windows IDE silently fails** to named previews | Devs risk unintended config execution |  
| [#114964](https://github.com/anthropics/claude-code/issues/114964) | **Forced window minimization** disrupts multitasking | 30+ developers corroborate |  
| [#118022](https://github.com/anthropics/claude-code/issues/118022) | **Genealogy research blocked** by safety filters | Highlights overclassification |  
| [#116736](https://github.com/anthropics/claude-code/issues/116736) | **MCP event-driven turns** proposal | Could enable new automation patterns |  
| [#95372](https://github.com/anthropics/claude-code/issues/95372) | **Plugin identity mismatch** locks configs | Critical for extension developers |  

## 4. Key PR Progress  
1. [#40572](https://github.com/anthropics/claude-code/pull/40572) **Global Hookify rules** - Enables org-wide automation standards (Closed after 9 months)  

*Note: Only 1 PR updated today - suggests holiday slowdown*  

## 6. Feature Request Trends  
1. **Configurability**: Multi-account auth, model retention, permission prompts  
2. **MCP扩展**: Event subscriptions (15+ related issues)  
3. **Desktop UX**: Window management (6 Windows-specific requests)  
4. **Scientific Workflows**: Bio/chem safeguard adjustments  

## 7. Developer Pain Points  
- **Silent failures**: Model switches, tool updates, and commands like `preview_start` failing without warning  
- **Windows quirks**: Permissions (3 issues), background tasks (2), and WSL integration  
- **Plugin system**: Identity resolution problems block essential maintenance  

*For real-time updates, watch the [claude-code](https://github.com/anthropics/claude-code) repo. Digest produced by Claude AI Developer Relations.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest (2026-12-17)

## 1. Today's Highlights  
The community is focused on **rate limit regressions** after ChatGPT/Codex quota merges, with multiple reports of erratic consumption (#68137, #68537). **Windows connectivity issues** dominate bug reports (#64618, #68614), while **persistent Guardian v3 shadow reviews** emerge as a major backend PR focus (#68695). GPT-6.3 Astra capability concerns spike after 0.178.0-alpha.5 updates (#68454).

## 2. Releases  
- **rust-v0.180.0-alpha.2**: Adds incremental tool declaration support for GCP Vertex (PR #68714)  
- **rust-v0.179.0-alpha.5.1**: Fixes TUI transcript alignment and timer display issues (PR #68698)  

## 3. Hot Issues  
| Issue | Impact | Reaction |
|-------|--------|----------|
| [#58530](https://github.com/openai/codex/issues/58530) | Plus subscribers request preservation of ChatGPT High/Codex access | 192 comments show strong support |
| [#68137](https://github.com/openai/codex/issues/68137) | 51% token reduction despite effort share changes | "Makes agentic workflows unsustainable" |
| [#64618](https://github.com/openai/codex/issues/64618) | Windows Desktop capacity errors despite quota | 99 comments confirm widespread repro |
| [#68454](https://github.com/openai/codex/issues/68454) | GPT-6.3 Astra capability regression | Early reports of reasoning quality drop |
| [#68580](https://github.com/openai/codex/issues/68580) | Windows projects stuck on GPT-6.2 Sol | Blocks high-effort coding sessions |
| [#68377](https://github.com/openai/codex/issues/68377) | Overnight quota depletion | Plus users report unexplained usage |
| [#62732](https://github.com/openai/codex/issues/62732) | CLI file links ignore OS defaults | 65👍 for TUI workflow disruption |
| [#66659](https://github.com/openai/codex/issues/66659) | macOS Dots fail with MCP -32000 | Impacts local project management |
| [#68518](https://github.com/openai/codex/issues/68518) | Skydive connectivity fails on macOS | Blocks Computer Use plugin |
| [#67692](https://github.com/openai/codex/issues/67692) | Request for automatic thread branching | Growing demand for long-context solutions |

## 4. Key PR Progress  
- **#68719**: Distinguishes delegated prompts from tool results  
- **#68695**: Implements persistent Guardian v3 shadow reviews  
- **#68690**: Standardizes `--effort` flag in TypeScript SDK  
- **#68687**: Fixes native filename handling in `PathUri` joins  
- **#68685**: Adds content-hashed image storage for rollouts  
- **#68677**: Improves credential save failure diagnostics  
- **#68676**: Fixes macOS TUI "Show in Finder"  
- **#68696**: Adds `--forced-login-method` to app-server  
- **#68701**: Aligns TUI transcripts above composer  
- **#68704**: Opt-in image blob storage for rollouts  

## 5. Hot Discussions  
### Ideas  
- [#66591](https://github.com/openai/codex/discussions/66591): Building autonomous engineering teams with Claude+Codex  
- [#37611](https://github.com/openai/codex/discussions/37611): Signed work orders for enterprise model access  

### Show and Tell  
- [#68627](https://github.com/openai/codex/discussions/68627): AgentGraph for tracking stale commits  
- [#68589](https://github.com/openai/codex/discussions/68589): Cloudhil firmware testing for STM32/NXP  
- [#68435](https://github.com/openai/codex/discussions/68435): 3D face sculpting with Codex  

## 6. Feature Request Trends  
1. **Context Management**: Auto-branching (#67692) and hierarchical projects (#66171)  
2. **Governance Tools**: Repository-owned agent policies (#67061)  
3. **Quota Transparency**: Fixed reset schedules (#68046) and accurate model costing (#67942)  

## 7. Developer Pain Points  
- **Rate Limit Volatility**: 40% weekly quota loss (#68537), early resets (#68137)  
- **Windows Stability**: Recurring connectivity (#64618) and plugin failures (#25220)  
- **Tool Integration**: MCP handoff errors (#66659) and Skydive setup (#68316)  

*Digest generated from GitHub activity as of 2026-12-17 UTC*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest - 2026-12-17  

## **Today's Highlights**  
The team released v0.76.0-nightly with fixes for idempotent tool response collapsing and CI linter caching. A critical subagent bug (#22323)—where agents falsely report success after hitting max turns—sparked debate, while AST-aware tooling (#22745) gained traction as a potential efficiency booster. Security hardening dominated PRs, including sandbox policy safety and session file containment.  

## **Releases**  
**v0.76.0-nightly.20261217.g34a994f4e** ([PR #30876](https://github.com/google-gemini/gemini-cli/pull/30876))  
- Fixed idempotency in older tool response collapsing ([#30597](https://github.com/google-gemini/gemini-cli/pull/30597))  
- Scoped CI linter cache by runtime and ignored `.gemini-linters` ([#30597](https://github.com/google-gemini/gemini-cli/pull/30597))  

---  

## **Hot Issues**  
1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** (P1)  
   - **Problem**: Subagents incorrectly report `GOAL success` after hitting `MAX_TURNS`, masking failures.  
   - **Impact**: Misleads users; critical for debugging agent workflows.  
   - **Reaction**: 14 comments debate idempotency vs. transparency tradeoffs.  

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** (P2)  
   - **Proposal**: Bash-native sandboxing to leverage Gemini 3’s POSIX affinity.  
   - **Why It Matters**: Could reduce token overhead and improve script accuracy.  

3. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** (P2)  
   - **Idea**: AST-aware file reads/search to reduce noise in turns.  
   - **Potential**: Early prototyping with `ast-grep` (#22747).  

4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** (P2)  
   - **Frustration**: Agents underutilize custom skills (e.g., `gradle`, `git`).  
   - **Request**: Better skill invocation heuristics.  

5. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** (P2)  
   - **Bug**: Models scatter temp scripts randomly.  
   - **Dev Pain**: Cleanup overhead; requests centralized `/tmp` defaults.  

6. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** (P2)  
   - **Limitation**: 400 errors with >128 tools.  
   - **Need**: Dynamic tool scoping.  

7. **[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)** (P3)  
   - **Feature**: Background local subagents (e.g., Ctrl+B).  
   - **Use Case**: Non-blocking tasks like linting.  

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** (P2)  
   - **Safety**: Discourage destructive commands (e.g., `git reset --hard`).  
   - **Request**: Model-level guardrails for risky ops.  

9. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** (P1)  
   - **Bug**: Browser agent fails on Wayland.  
   - **Blocking**: Linux users.  

10. **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** (P3)  
    - **UX**: Make subagent trajectories visible in `/chat share`.  
    - **Why**: Better debugging for shared sessions.  

---  

## **Key PR Progress**  
1. **[#30579](https://github.com/google-gemini/gemini-cli/pull/30579)**  
   - **Fix**: Prevents corrupt sandbox policies from dropping `readonly` restrictions.  

2. **[#30875](https://github.com/google-gemini/gemini-cli/pull/30875)**  
   - **Fix**: Preserves injected audio/video data during truncation.  

3. **[#30710](https://github.com/google-gemini/gemini-cli/pull/30710)**  
   - **Fix**: Updates VS Code open-file tracking on folder renames/deletions.  

4. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)** (P1)  
   - **Hardening**: Separate timeouts for MCP discovery vs. execution.  

5. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)**  
   - **Security**: Clears API keys on `/auth signout`.  

6. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851)** (P2)  
   - **Robustness**: Hardens subagent error handling and feedback.  

7. **[#30699](https://github.com/google-gemini/gemini-cli/pull/30699)**  
   - **Fix**: Propagates session-deletion errors (e.g., permission denied).  

8. **[#30592](https://github.com/google-gemini/gemini-cli/pull/30592)**  
   - **Auth**: Prevents OAuth fallback on revoked tokens.  

9. **[#30707](https://github.com/google-gemini/gemini-cli/pull/30707)**  
   - **UX**: Accurate unsafe-paste detection using wall-clock time.  

10. **[#30584](https://github.com/google-gemini/gemini-cli/pull/30584)**  
    - **Feature**: Exposes account quotas to clients via `_meta`.  

---  

## **Feature Request Trends**  
- **AST-native tooling**: Requests for syntax-aware file ops (#22745, #22747).  
- **Subagent polish**: Parallelism (#18287), backgrounding (#22741), and eval frameworks (#22601).  
- **Safety**: Destructive-command guardrails (#22672) and sandboxing (#19873).  

## **Developer Pain Points**  
- **Hidden failures**: Subagents masking errors (#22323) and tool limits (#24246).  
- **Workspace pollution**: Temp files (#23571) and stale sessions (#30699).  
- **Skill underuse**: Agents ignore custom tools (#21968).  

---  
*Digest generated from [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) data.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest (2026-12-17)  

---

#### **Today's Highlights**  
- **MCP sandboxing** tightens security with default-disable for built-in Computer Use and new `sandbox.computerUseBypass` opt-in (v1.0.129-0).  
- **Windows credential flooding** issues dominate discussions, with multiple reports of `copilot-keychain-chunk` entries exhausting Credential Manager ([#5591](https://github.com/github/copilot-cli/issues/5591), [#5473](https://github.com/github/copilot-cli/issues/5473)).  
- **Agent Plugins 1.1** support debuts in v1.0.128, but strict skill validation breaks plugins using VS Code-documented frontmatter ([#5774](https://github.com/github/copilot-cli/issues/5774)).  

---

#### **Releases** (Last 24h)  
- **v1.0.129-2**:  
  - **Fixed**: macOS sandbox filesystem rule conflicts; Windows Deno remote module caching without `DENO_DIR`.  
- **v1.0.129-1**:  
  - **Added**: Load project skills/MCP configs from `.copilot/` in trusted workspaces.  
  - **Fixed**: Windows AppContainer "Access is denied" errors for PowerShell/Git.  
- **v1.0.129-0**:  
  - **Added**: Disable built-in Computer Use by default in MCP sandboxing; added `sandbox.computerUseBypass` toggle.  
  - **Improved**: Clearer SSO failure messages for blocked connectors.  

---

#### **Hot Issues**  
1. [#5591](https://github.com/github/copilot-cli/issues/5591) – **Windows Credential Manager flooding**  
   - Copilot CLI accumulates stale OAuth entries, breaking other apps (e.g., `az devops login`). *Reaction*: High urgency (5 comments, 2 👍).  

2. [#5774](https://github.com/github/copilot-cli/issues/5774) – **Plugin skill validation regresses**  
   - v1.0.128 rejects VS Code-documented `SKILL.md` fields like `user-invocable`. *Reaction*: 3 👍, flagged as critical for plugin developers.  

3. [#5611](https://github.com/github/copilot-cli/issues/5611) – **MacOS Entra ID sign-in ignores keyboard input**  
   - Blocks org sign-ins; unresolved since November (17 comments, 4 👍).  

4. [#4735](https://github.com/github/copilot-cli/issues/4735) – **Assistant text lost before tool calls**  
   - User-facing text is folded into "Thought for Ns" summaries. *Reaction*: Long-standing UX pain (5 👍).  

5. [#5788](https://github.com/github/copilot-cli/issues/5788) – **Request for native video input with GPT-6.3 Astra**  
   - Follows audio attachment support; seeks synchronized AV understanding.  

6. [#5777](https://github.com/github/copilot-cli/issues/5777) – **Sandbox transparency for `!` commands**  
   - Users want clarity on whether `!` runs in/out of sandbox.  

7. [#5787](https://github.com/github/copilot-cli/issues/5787) – **Orphaned `tgrep.exe` blocks new sessions**  
   - Windows bug leaves shared namespace deadlocked after VS Code updates.  

8. [#5776](https://github.com/github/copilot-cli/issues/5776) – **BYOK `reasoning.effort` stale in API calls**  
   - UI updates don’t propagate to OpenAI requests.  

9. [#5775](https://github.com/github/copilot-cli/issues/5775) – **Costly summarization demands tiered models**  
   - Users request cheaper compaction options ($10/summary flagged as unsustainable).  

10. [#5780](https://github.com/github/copilot-cli/issues/5780) – **Raw transcript view resets per session**  
    - No persistence for lossless transcript preference.  

---

#### **Key PR Progress**  
*No PRs updated in the last 24h.*  

---

#### **Feature Request Trends**  
1. **Extended media support**: Video input ([#5788](https://github.com/github/copilot-cli/issues/5788)) and cheaper summarization ([#5775](https://github.com/github/copilot-cli/issues/5775)).  
2. **Sandbox UX**: Transparency for `!` commands ([#5777](https://github.com/github/copilot-cli/issues/5777)) and persistent raw transcripts ([#5780](https://github.com/github/copilot-cli/issues/5780)).  
3. **BYOK flexibility**: Dynamic reasoning effort ([#5776](https://github.com/github/copilot-cli/issues/5776)).  

---

#### **Developer Pain Points**  
- **Authentication issues**: macOS keyboard input bugs ([#5611](https://github.com/github/copilot-cli/issues/5611)), Windows credential floods ([#5591](https://github.com/github/copilot-cli/issues/5591)).  
- **Sandbox stability**: AppContainer access denials ([#5623](https://github.com/github/copilot-cli/issues/5623)), NFSv4 lock failures ([#5781](https://github.com/github/copilot-cli/issues/5781)).  
- **Tooling reliability**: `tgrep.exe` process storms ([#5734](https://github.com/github/copilot-cli/issues/5734)), orphaned daemons ([#5787](https://github.com/github/copilot-cli/issues/5787)).  

---  
**Digest end** | [Full repo activity](https://github.com/github/copilot-cli)

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest (2026-12-17)  

## Today's Highlights  
The community is actively discussing widespread free-tier issues (#59387) with 478+ comments, while major desktop UI refactors (#71934) and multi-server scoping fixes dominate PR activity. High-severity bugs like tool-call parameter loss (#71837) and Android RTL text rendering (#71892) emerged as urgent concerns.  

## Releases  
*No new releases in the last 24 hours.*  

## Hot Issues  
1. **[Free-tier systemic issues](https://github.com/anomalyco/opencode/issues/59387)** (478+ comments)  
   Reports of usage counters failing to reset and subscription errors persist, with workarounds inconsistently effective. Community reaction: frustrated but cooperative in troubleshooting.  

2. **[Foreground subagent execution](https://github.com/anomalyco/opencode/issues/64073)** (50+ comments)  
   Highly voted feature to restore synchronous agent workflows, critical for deterministic debugging flows.  

3. **[Tool-call parameter loss](https://github.com/anomalyco/opencode/issues/71837)**  
   Silent dropping of tool fields during transmission affects multi-server setups. Marked as high-severity.  

4. **[Android RTL text corruption](https://github.com/anomalyco/opencode/issues/71892)**  
   Arabic/Persian text with Latin embeds becomes unreadable – major i18n regression in v2.  

5. **[Stale file previews](https://github.com/anomalyco/opencode/issues/52941)**  
   Desktop fails to reflect agent file edits until manual refresh, undermining workflow trust.  

6. **[Background shell respawn](https://github.com/anomalyco/opencode/issues/70853)**  
   Timeout-moved processes relaunch every 15s, creating resource exhaustion risks.  

7. **[Default model override](https://github.com/anomalyco/opencode/issues/66110)**  
   Sessions intermittently ignore configured models, potentially incurring unexpected costs.  

8. **[Undo breaks goal queuing](https://github.com/anomalyco/opencode/issues/62138)**  
   `/goal` becomes non-functional post-undo, requiring session restarts.  

9. **[Compaction misses overflow](https://github.com/anomalyco/opencode/issues/66602)**  
   Context-overflow errors as HTTP 200 bypass compression, leaving sessions unusable.  

10. **[TUI sleep/wake reset](https://github.com/anomalyco/opencode/issues/60839)**  
    Terminal sessions vanish after sleep cycles, masking continued background execution.  

## Key PR Progress  
1. **[Navigation-only layout](https://github.com/anomalyco/opencode/pull/71934)**  
   Unified sidebar/tabs interface removes legacy layouts, streamlining UI code.  

2. **[Multi-server scoping](https://github.com/anomalyco/opencode/pull/71931)**  
   Isolates mentions, searches, and session refs per-server to prevent cross-contamination.  

3. **[Shell exit fixes](https://github.com/anomalyco/opencode/pull/71528)**  
   Ensures `opencode run` terminates background processes cleanly.  

4. **[UTF-8 safety guards](https://github.com/anomalyco/opencode/pull/71906)**  
   Prevents crashes on non-ASCII file links and multibyte text operations.  

5. **[Model-switch compaction](https://github.com/anomalyco/opencode/pull/71912)**  
   Experimental auto-compression when changing models mid-session.  

6. **[Notification scoping](https://github.com/anomalyco/opencode/pull/71905)**  
   Prevents action toasts from crossing server boundaries.  

7. **[Perplexity search](https://github.com/anomalyco/opencode/pull/71435)**  
   Adds new web search provider with `max_results` control.  

8. **[Draft persistence](https://github.com/anomalyco/opencode/pull/71930)**  
   Optimizes composer autosave by eliminating keystroke polling.  

9. **[Subagent containment](https://github.com/anomalyco/opencode/pull/71915)**  
   Scopes background shells and activity tracking to owner servers.  

10. **[TTS plugin support](https://github.com/anomalyco/opencode/pull/71882)**  
    Merges text-to-speech prototype for assistant replies.  

## Feature Request Trends  
- **Session management**:  
  - Queueable goals (#67642)  
  - Project-grouped sessions (#55446)  
- **Performance**:  
  - Regex optimization (#63099)  
  - Snapshot redesign (#44511)  
- **Mobile**:  
  - Push notification sync (#68221)  
  - Text editing fixes (#71893)  

## Developer Pain Points  
1. **Context consistency**: Stale UIs (files, goals, tool calls) require manual refresh steps  
2. **Cross-server edge cases**: Shared IDs cause state leakage despite logical isolation  
3. **Unpredictable billing**: Free-tier counter bugs and model overrides create cost uncertainty  
4. **Tool reliability**: Silent parameter drops and background process duplication break workflows  
5. **Mobile readiness**: Android-specific rendering and input issues hinder mobile adoption  

*Digest compiled from GitHub activity as of 2026-12-17 00:00 UTC*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

### Pi Community Digest · 2026-12-17  

---

#### **Today's Highlights**  
Windows terminal support (`#13225`) and canvas tools (`#13239`–`#13254`) dominated recent activity, with multiple PRs merging for Pi's new collaborative drawing feature. Meanwhile, authentication race conditions (`#8810`, `#13263`) and Windows usability (`#7547`) remain high-priority issues.  

---

#### **Releases**  
*No new releases in the last 24 hours.*  

---

#### **Hot Issues**  
1. **Windows usability struggles** ([#7547](https://github.com/earendil-works/pi/issues/7547))  
   - Long-running discussion (104 comments) on fragmentation of Windows workflows. Community seeks standardized docs and fixes for terminal/shell integration. *(👍2)*  

2. **Provider selection races** ([#8810](https://github.com/earendil-works/pi/issues/8810))  
   - Extension-registered providers intermittently ignore defaults, causing silent fallbacks. Critical for multi-provider setups. *(👍9, 18 comments)*  

3. **Fireworks API schema validation** ([#13256](https://github.com/earendil-works/pi/issues/13256))  
   - `additionalProperties: {}` erroneously rejects all keys for Anthropic Messages. Blocks tool use with Fireworks. *(👍0, 1 comment)*  

4. **Durable auth clarity** ([#12779](https://github.com/earendil-works/pi/issues/12779))  
   - Misleading "provider not configured" error hides missing API keys. Frustrates onboarding. *(👍0, 3 comments)*  

5. **Linux sandbox failures** ([#13262](https://github.com/earendil-works/pi/issues/13262))  
   - Bubblewrap environments crash due to strict `/etc` ownership checks. *(👍0, 1 comment)*  

6. **TUI latency under load** ([#13230](https://github.com/earendil-works/pi/issues/13230))  
   - Keystroke lag correlates with retained context size, even with `-ne`. Impacts long sessions. *(👍0, 2 comments)*  

7. **MCP schema validation gaps** ([#13235](https://github.com/earendil-works/pi/issues/13235))  
   - Non-object root schemas pass validation but break requests. Affects `tool-search` extension. *(👍0, 2 comments)*  

8. **Environment variables in `baseUrl`** ([#12924](https://github.com/earendil-works/pi/issues/12924))  
   - Requested for consistent endpoint/key configuration across environments. *(👍0, 1 comment)*  

9. **Image `detail` support for OpenAI** ([#13231](https://github.com/earendil-works/pi/issues/13231))  
   - Missing `low`/`high`/`auto` granularity control for vision models. *(👍0, 1 comment)*  

10. **Fullscreen scroll loss** ([#13255](https://github.com/earendil-works/pi/issues/13255))  
    - Terminal resets scroll position unpredictably in fullscreen mode. *(👍0, 1 comment)*  

---

#### **Key PR Progress**  
1. **Windows ConPTY terminals** ([#13225](https://github.com/earendil-works/pi/pull/13225))  
   - Adds bundled console host support for native Windows terminals.  

2. **Canvas undo/redo fixes** ([#13254](https://github.com/earendil-works/pi/pull/13254))  
   - Restores erased items with original authorship/layer state.  

3. **Durable empty-message handling** ([#13260](https://github.com/earendil-works/pi/pull/13260))  
   - Fixes silent turn termination when models yield no text/tools.  

4. **Agent canvas tools** ([#13242](https://github.com/earendil-works/pi/pull/13242))  
   - Adds `make`/`view`/`draw`/`erase` tools for collaborative boards.  

5. **Live canvas cursors** ([#13251](https://github.com/earendil-works/pi/pull/13251))  
   - Shows real-time drawing and view-following for participants.  

6. **Model-aware system prompts** ([#12969](https://github.com/earendil-works/pi/pull/12969))  
   - Injects active model details (e.g., `Qwen4 35B A3B`) into prompts.  

7. **Copilot model visibility** ([#12325](https://github.com/earendil-works/pi/pull/12325))  
   - Fixes hidden models after `pi update --models`.  

8. **Auth continuation flow** ([#10663](https://github.com/earendil-works/pi/pull/10663))  
   - Adds `pi auth --continue` for external OAuth handoff.  

9. **Markdown notes migration** ([#13237](https://github.com/earendil-works/pi/pull/13237))  
   - Replaces `notes` plugin with Markdown documents.  

10. **Virtual model support** ([#13234](https://github.com/earendil-works/pi/pull/13234))  
    - Enables ACPv2 agents as selectable models with streaming.  

---

#### **Hot Discussions**  
1. **Show and Tell:** [`pi-stack` for local models](https://github.com/earendil-works/pi/discussions/13241)  
   - A runtime layer to sustain long sessions with small-context models. *(👍1)*  

---

#### **Feature Request Trends**  
- **Environment configuration**: Variables in `baseUrl` (#12924), `PI_STATE_DIR` (#13244)  
- **Toolchain robustness**: Schema validation (#13235), MCP tool visibility (#13232)  
- **Cross-platform UX**: Windows terminal polish (#7547), Linux sandboxing (#13262)  

---

#### **Developer Pain Points**  
- **Silent failures**: Undocumented provider fallbacks (#8810), cryptic auth errors (#12779)  
- **Performance**: TUI latency (#13230), image resize efficiency (#13174)  
- **Documentation gaps**: Windows workflows (#7547), extension auth flows (#13263)  

*(End of digest)*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

Here’s the structured Qwen Code Community Digest for **2026-12-17**:  

---

### **1. Today's Highlights**  
Web Shell’s PR review experience improved with in-app file diffs and merge controls ([#20625](https://github.com/QwenLM/qwen-code/pull/20625)), while CI stability concerns dominate discussions. The TypeScript SDK v0.1.56 aligned with CLI v0.30.5 ([release notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.5)), and Agent Team deadlocks were urgently patched ([#20993](https://github.com/QwenLM/qwen-code/pull/20993)).  

---

### **2. Releases**  
- **v0.30.5**: Bundles CLI fixes and TypeScript SDK compatibility. Key updates:  
  - Web Shell now supports **Draft PRs** and **Auto-merge** in PR detail views ([#20625](https://github.com/QwenLM/qwen-code/pull/20625)).  
  - SDK TypeScript v0.1.56 bundles CLI v0.30.5 for unified toolchain reliability.  

---

### **3. Hot Issues**  
| Issue | Impact | Community Reaction |  
|-------|--------|---------------------|  
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **Main CI fails repeatedly** with ambiguous test detection. Blocking merges since October. | High frustration; 793+ comments demand root-cause analysis. |  
| [#20991](https://github.com/QwenLM/qwen-code/issues/20991) | **Agent Teams spin indefinitely** on empty task lists. | Urgent fix merged ([#20993](https://github.com/QwenLM/qwen-code/pull/20993)). |  
| [#18603](https://github.com/QwenLM/qwen-code/issues/18603) | **CI runners leak containers**, filling disk space. | Manual cleanup ongoing; deemed critical for reliability. |  
| [#14215](https://github.com/QwenLM/qwen-code/issues/14215) | **Self-hosted context immutability** requested for low-resource hosts. | +1 upvotes; tagged for roadmap discussion. |  
| [#19444](https://github.com/QwenLM/qwen-code/issues/19444) | **4–6s latency** in session creation due to double ACP init. | Performance-focused PRs expected soon. |  
| [#20962](https://github.com/QwenLM/qwen-code/issues/20962) | Proposal to **narrow Managed Agent locks** for high concurrency. | Seen as key for scalability. |  
| [#15140](https://github.com/QwenLM/qwen-code/issues/15140) | Workflow subagents show **"Parent call not located"** in UI. | Confirmed bug; fixes pending. |  
| [#18302](https://github.com/QwenLM/qwen-code/issues/18302) | **Archived conversations lack search/sort**. | Community-backed UI overhaul planned. |  
| [#12405](https://github.com/QwenLM/qwen-code/issues/12405) | **Headless CLI latency/memory overhead**. | Optimization PRs in progress ([#21007](https://github.com/QwenLM/qwen-code/pull/21007)). |  
| [#19587](https://github.com/QwenLM/qwen-code/issues/19587) | **LSP servers miss startup discovery**. | Disrupts dev workflows; fix prioritized. |  

---

### **4. Key PR Progress**  
| PR | Description | Impact |  
|----|-------------|--------|  
| [#21008](https://github.com/QwenLM/qwen-code/pull/21008) | Reports **ACP tree memory pressure** + sweeps idle channels. | Reduces daemon crashes. |  
| [#21007](https://github.com/QwenLM/qwen-code/pull/21007) | **Rust fast path** for posted-comment scans. | Cuts latency by 90%. |  
| [#21005](https://github.com/QwenLM/qwen-code/pull/21005) | Lets **hooks set initial messages** for headless runs. | Automation boost. |  
| [#20993](https://github.com/QwenLM/qwen-code/pull/20993) | Fixes **Agent Team deadlocks**. | Critical stability patch. |  
| [#20999](https://github.com/QwenLM/qwen-code/pull/20999) | **Web Shell UI tweaks**: Narrow-view gutters, softer code blocks. | Mobile UX improved. |  
| [#20994](https://github.com/QwenLM/qwen-code/pull/20994) | Adds **model vendor icons** to composer. | Easier model selection. |  
| [#20987](https://github.com/QwenLM/qwen-code/pull/20987) | **Hourly usage charts** in Daemon Status. | Granular cost tracking. |  
| [#20553](https://github.com/QwenLM/qwen-code/pull/20553) | Shows **context compression progress** in composer. | User feedback clarity. |  
| [#20280](https://github.com/QwenLM/qwen-code/pull/20280) | Surfaces **PR comment excerpts** in Web Shell. | Faster triage. |  
| [#18904](https://github.com/QwenLM/qwen-code/pull/18904) | Exposes **auto-compaction threshold** in Settings. | User-configurable context mgmt. |  

---

### **6. Feature Request Trends**  
- **Performance Optimization**: Context immutability ([#14215](https://github.com/QwenLM/qwen-code/issues/14215)), async Phase 1 discovery ([#19402](https://github.com/QwenLM/qwen-code/issues/19402)).  
- **UI/UX Enhancements**: Archived session search ([#18302](https://github.com/QwenLM/qwen-code/issues/18302)), PR review tools ([#20280](https://github.com/QwenLM/qwen-code/pull/20280)).  
- **Scalability**: Managed Agent lock tuning ([#20962](https://github.com/QwenLM/qwen-code/issues/20962)).  

---

### **7. Developer Pain Points**  
- **CI Failures**: Flaky tests and container leaks ([#18603](https://github.com/QwenLM/qwen-code/issues/18603)) disrupt workflows.  
- **Latency**: Session creation delays ([#19444](https://github.com/QwenLM/qwen-code/issues/19444)) and CLI startup overhead ([#12405](https://github.com/QwenLM/qwen-code/issues/12405)) frustrate users.  
- **Toolchain Gaps**: LSP/server discovery ([#19587](https://github.com/QwenLM/qwen-code/issues/19587)) and OAuth edge cases ([#21003](https://github.com/QwenLM/qwen-code/pull/21003)) need polish.  

--- 

For real-time updates, watch the [Qwen Code GitHub repo](https://github.com/QwenLM/qwen-code).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*