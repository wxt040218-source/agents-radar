# AI CLI Tools Community Digest 2026-12-11

> Generated: 2026-12-11 11:47 UTC | Tools covered: 7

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

### **Cross-Tool AI CLI Ecosystem Report (2026-12-11)**  

---

#### **1. Ecosystem Overview**  
The AI CLI tools ecosystem remains highly competitive, with anthropic (Claude Code), OpenAI (Codex), and Google (Gemini CLI) leading in feature depth, while GitHub Copilot CLI and OpenCode focus on developer workflow integration. Emerging tools like Qwen Code and Pi target niche use cases (e.g., low-resource environments, specialized inference). Community demands center on **cross-platform reliability**, **cost transparency**, and **agent collaboration**, with security and usability regressions being top pain points.

---

#### **2. Activity Comparison**  
| Tool          | Issues Count | PR Count | Discussions | Release Status               |  
|---------------|-------------|----------|-------------|-------------------------------|  
| Claude Code   | 10+ (hot)   | 5        | N/A         | v2.1.345 (workflow resumption)|  
| OpenAI Codex  | 10+         | 10       | 4           | v0.177.1 (Linux AVX fix)      |  
| Gemini CLI    | 10+         | 10       | N/A         | v0.75.0-nightly (security)    |  
| Copilot CLI   | 10+         | 0        | N/A         | v1.0.125-5 (auth fixes)       |  
| OpenCode      | 10+         | 10       | N/A         | No new releases               |  
| Pi            | 10+         | 10       | 2           | v1.9.1 (Radius memberships)   |  
| Qwen Code     | 10+         | 10       | N/A         | v0.29.9 (Hosted Hook fixes)   |  

*Note: Discussions are disabled for most tools except OpenAI Codex and Pi.*  

---

#### **3. Shared Feature Directions**  
- **Multi-Account/Profile Support** (Claude Code, Copilot CLI, OpenCode): *Desktop UX for context switching.*  
- **Cost/Quota Transparency** (Claude, Codex, Gemini, Pi): *Per-project token tracking and limit warnings.*  
- **Sandbox/Security Hardening** (Gemini, Codex, OpenCode): *Zero-dependency isolation (Gemini #19873), metadata protections (Codex #67048).*  
- **Session Portability** (Claude, Codex, Qwen): *Cross-device/account resumption.*  
- **Tool Reliability** (Claude, Gemini, Copilot): *Bash/PID handling (Claude #93607), agent hangs (Gemini #21409).*  

---

#### **4. Differentiation Analysis**  
- **Claude Code**: Workflow-centric (e.g., resumption, Shift-click selection). Targets enterprise *multi-account* users.  
- **OpenAI Codex**: IDE/Cloud integration (e.g., Dot relays, ChatGPT plugin search). Focuses on *developer-assist* workflows.  
- **Gemini CLI**: Security-first (e.g., subagent visibility, POSIX hardening). Appeals to *infrastructure teams*.  
- **Copilot CLI**: GitHub ecosystem integration (e.g., MCP OAuth). Prioritizes *enterprise CI/CD*.  
- **OpenCode**: Performance-driven (e.g., Rust backend, ZDR transparency). Targets *high-scale deployments*.  
- **Pi**: Lightweight inference (e.g., Radius memberships, Markdown optimizations). Caters to *edge/low-resource* use cases.  
- **Qwen Code**: Web/CLI hybrid (e.g., Web Shell disk alerts). Optimized for *managed environments*.  

---

#### **5. Community Momentum & Maturity**  
- **High Momentum**: Claude Code (1.2K+ upvotes on multi-account), Codex (IDE diff requests), Gemini (security PRs).  
- **Mature But Slower**: Copilot CLI (auth fixes dominate), OpenCode (focus on Rust port).  
- **Emerging**: Qwen Code (CI/CD focus), Pi (niche optimizations).  

---

#### **6. Trend Signals**  
- **Shift to Agent Collaboration**: Subagent debugging (Gemini #30736), parallel workflows (Claude, OpenCode).  
- **Security as Priority**: Sandboxing (Codex #67048), error report isolation (Gemini #30088).  
- **Desktop UX Demands**: Profile switching (Claude), ad backlash (Pi #13002).  
- **Resource Efficiency**: AST-aware reads (Gemini #22745), Markdown lexing (Pi #12978).  

*Developers should prioritize tools aligned with their stack’s reliability needs (e.g., Codex for cloud IDEs, Gemini for secure infra).*  

---  
**Style**: Data-driven, actionable insights for technical leaders. Sources: GitHub activity, issue/PR trends.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### **Claude Code Skills Community Highlights Report (2026-12-11)**  

---

#### **1. Top Skills Ranking**  
Most-discussed Skills by community engagement:  

- **[#1742: MCP-Builder Update](anthropics/skills PR #1742)**  
  - **Functionality:** Fixes `streamable_http_client` import and custom header handling for MCP (Model Control Protocol) v2+.  
  - **Discussion:** Critical for backward compatibility; open since September 2026.  

- **[#1298: Skill-Creator Trigger Fixes](anthropics/skills PR #1298)**  
  - **Functionality:** Isolates trigger evaluations to prevent false negatives, especially on Windows.  
  - **Discussion:** Addresses runtime failures and cross-worker race conditions; still open.  

- **[#1245: Notion Spec → Implementation](anthropics/skills PR #1245)**  
  - **Functionality:** Converts product specs into actionable Notion task lists with progress tracking.  
  - **Discussion:** High demand for bridging spec-to-execution gaps; updated October 2026 (open).  

- **[#1980: Webapp-Testing Security](anthropics/skills PR #1980)**  
  - **Functionality:** Removes `shell=True` in `with_server.py` to mitigate command injection risks.  
  - **Discussion:** Security-critical fix; merged in November 2026.  

- **[#1771: ProofCore Contract Auditor](anthropics/skills PR #1771)**  
  - **Functionality:** Smart contract auditing with cryptographic proof anchoring on TON Blockchain.  
  - **Discussion:** Web3 integration interest; open since September 2026.  

---

#### **2. Community Demand Trends**  
From Issues, top requested Skill directions:  
- **Org-Wide Skill Sharing** ([#228](anthropics/skills Issue #228)): Streamline team collaboration.  
- **Security & Governance** ([#492](anthropics/skills Issue #492)): Namespace trust boundaries and agent safety.  
- **Email Account Recovery** ([#1143](anthropics/skills Issue #1143)): Match OpenAI’s email-update feature.  
- **Quality Gates** ([#1385](anthropics/skills Issue #1385)): End-to-end output validation pipelines.  

---

#### **3. High-Potential Pending Skills**  
Active PRs nearing merge:  
- **#2019: XLSX Link Resolution** ([PR](anthropics/skills PR #2019)): Fixes external link detection in formulas.  
- **#1423: Delivery Verification** ([PR](anthropics/skills PR #1423)): Session-end quality gate specification.  
- **#1703: Markdown-to-Video** ([PR](anthropics/skills PR #1703)): Zero-cost MP4 generation from Markdown.  

---

#### **4. Skills Ecosystem Insight**  
*"The community’s core demand centers on **security robustness** (e.g., trust boundaries, injection fixes) and **scalable workflow automation** (e.g., Notion/Web3 integrations), with growing emphasis on enterprise-grade collaboration features."*  

---  
**Methodology:** Skills ranked by PR engagement (comments/updates); Issues analyzed for recurring themes.  
**Data Source:** [anthropics/skills](https://github.com/anthropics/skills) as of 2026-12-11.

---

### Claude Code Community Digest (2026-12-11)  

---

#### 1. **Today's Highlights**  
- **Multi-account support** dominates discussions with 3 top-voted issues (🚀 1190+ upvotes) demanding profile switching in the Desktop app.  
- A **critical regression** blocks Amazon.com domains in Chrome (🔥 214 comments), impacting e-commerce workflows.  
- v2.1.345 introduces **workflow resumption** and Shift-click text selection, easing interrupted tasks ([Release notes](#releases)).  

---

#### 2. **Releases**  
- **v2.1.345**:  
  - **Workflow resumption**: Press `p` in `/workflows` to retry failed agents (finished agents skip re-execution).  
  - **Shift-click text selection**: Avoid drag-to-select in fullscreen terminals ([#18435](https://github.com/anthropics/claude-code/issues/18435)).  

---

#### 3. **Hot Issues**  
| Issue | Impact | Community Reaction |  
|-------|--------|--------------------|  
| [#18435](https://github.com/anthropics/claude-code/issues/18435) – Multi-account Desktop profiles | High demand for context switching (personal/work accounts). | 286 comments, 1190+ 👍. "Logout/login is brutal" ([#30031](https://github.com/anthropics/claude-code/issues/30031)). |  
| [#114233](https://github.com/anthropics/claude-code/issues/114233) – Amazon.com blocked in Chrome | Breaks ad tools/KDP reports since Dec 5. | 214 comments; users report workarounds failing. |  
| [#102667](https://github.com/anthropics/claude-code/issues/102667) – Usage quota depletion | Weekly limits drain 3x faster (regression?). | 21 comments; devs suspect token counting bugs. |  
| [#93607](https://github.com/anthropics/claude-code/issues/93607) – Bash `pkill` wrapper PID conflict | Linux agents crash with exit 144. | 12 comments; repro confirmed on Ubuntu 26.04. |  
| [#107606](https://github.com/anthropics/claude-code/issues/107606) – Excessive Bash approval prompts | Auto-mode stalls on quoted braces. | 5 comments; impacts CI/CD pipelines. |  
| [#115747](https://github.com/anthropics/claude-code/issues/115747) – Telemetry config drops | MacOS loses `OTEL_RESOURCE_ATTRIBUTES`. | 12 👍; linked to slow server-settings sync. |  
| [#116374](https://github.com/anthropics/claude-code/issues/116374) – Mobile Remote Control bug | Assistant messages vanish after 1s. | New (Dec 11); blocks collaborative debugging. |  
| [#93333](https://github.com/anthropics/claude-code/issues/93333) – Model capability misreporting | Opus 5 denies reporting—after doing so. | Closed but referenced in new model issues. |  
| [#95249](https://github.com/anthropics/claude-code/issues/95249) – Theme switching artifacts | Dark/light mode leaves stale colors. | 5 👍; affects readability in long sessions. |  
| [#115741](https://github.com/anthropics/claude-code/issues/115741) – Accidental usage reset | Max plan users lose quota without confirmation. | "UX fail" – requests undo button. |  

---

#### 4. **Key PR Progress**  
- **#37159**: Closed – Proposed agent memory system (rejected for complexity).  
- **#116004**: Open – Hardens `gh.sh` flag validation to block malformed inputs.  
- **#76581/76576**: Closed – Security fixes for plugin YAML/symlink exploits.  
- **#76394**: Closed – Windows CLI launcher (14-menu PowerShell app).  
- **#115627**: Closed – Auto-hides malware comments (PowerShell download scans).  

---

#### 6. **Feature Request Trends**  
1. **Account switching** (4+ issues): `gh auth switch`-like UX for Desktop.  
2. **Cost transparency** ([#114899](https://github.com/anthropics/claude-code/issues/114899)): Per-project token usage reports.  
3. **Plugin controls** ([#111585](https://github.com/anthropics/claude-code/issues/111585)): Disable auto-added tools.  
4. **Session portability** ([#74662](https://github.com/anthropics/claude-code/issues/74662)): Resume local sessions across accounts.  

---

#### 7. **Developer Pain Points**  
- **Quota management**: Accidental resets (#115741) and regressions (#102667) frustrate power users.  
- **OAuth/SSO bugs**: Stripe/MCP auth fails silently on MacOS (#104654).  
- **Bash fragility**: Overzealous security checks (#107606) and PID conflicts (#93607).  
- **Model consistency**: Opus 5 contradictions (#93333) and rule violations (#116306).  

---  
**🔗 Full Digest Links**: [Issues](https://github.com/anthropics/claude-code/issues) | [PRs](https://github.com/anthropics/claude-code/pulls)  

*Style: GitHub markdown compatible, with emoji highlights for quick scanning.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest - 2026-12-11  

## **Today's Highlights**  
The Codex team released **rust-v0.177.1** with a fix for Linux AVX CPU compatibility, while alpha testing continues for **0.178.0**. A major community pain point emerged around **persistent macOS/Windows Dot connectivity issues**, while new PRs address **sandbox security** and **model-aware skill catalogs**.  

---

## **Releases**  
### [rust-v0.177.1](https://github.com/openai/codex/releases/tag/rust-v0.177.1)  
- Hotfix for Linux SIGILL crashes on non-AVX CPUs (regression from 0.175.0).  
- Follows **0.177.0**’s features:  
  - `/plugins` search for ChatGPT plugins in Cloud  
  - State-preserving conversation switching  

### Alpha Channel  
- [rust-v0.178.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.3): Latest experimental build.  

---

## **Hot Issues**  
1. **[#66659](https://github.com/openai/codex/issues/66659)** – macOS Dots fail to relay messages to local projects (55 comments). *High urgency due to broken workflows.*  
2. **[#2998](https://github.com/openai/codex/issues/2998)** – IDE-integrated diff/approval flow (72 comments, 247 👍). *Top feature request for 18 months.*  
3. **[#67099](https://github.com/openai/codex/issues/67099)** – ChatGPT chats leak into Codex sidebar on Windows (new regression).  
4. **[#67020](https://github.com/openai/codex/issues/67020)** (CLOSED) – Linux x86_64 crashes fixed in 0.177.1.  
5. **[#61670](https://github.com/openai/codex/issues/61670)** – Windows Dots read chats but fail to relay (29 comments).  
6. **[#32195](https://github.com/openai/codex/issues/32195)** – Demand for visible 5-hour/weekly usage limits (17 comments).  
7. **[#22029](https://github.com/openai/codex/issues/22029)** – Local secret store for credentials (5 comments, revived today).  
8. **[#54564](https://github.com/openai/codex/issues/54564)** – Windows "Send" button disabled in Work threads (45 comments).  
9. **[#49824](https://github.com/openai/codex/issues/49824)** – Request for multi-device Dot authorization (15 comments).  
10. **[#66986](https://github.com/openai/codex/issues/66986)** – False "cyber work" flagging frustrates devs (3 comments).  

---

## **Key PR Progress**  
1. **[#66998](https://github.com/openai/codex/pull/66998)** – Restores Linux musl compatibility for non-AVX CPUs.  
2. **[#67066](https://github.com/openai/codex/pull/67066)** – Syncs model defaults between Local/Cloud conversations.  
3. **[#67076](https://github.com/openai/codex/pull/67076)** – Model-configurable skill catalog layouts (grouped/legacy).  
4. **[#67048](https://github.com/openai/codex/pull/67048)** – Strengthens sandbox metadata protections.  
5. **[#67029](https://github.com/openai/codex/pull/67029)** – Experimental dual ChatGPT account support.  
6. **[#67023](https://github.com/openai/codex/pull/67023)** – WebSocket retry logic after HTTP fallbacks.  
7. **[#67019](https://github.com/openai/codex/pull/67019)** – Budgeted rendering for skill catalogs.  
8. **[#67010](https://github.com/openai/codex/pull/67010)** – Clarifies shell output token limits in Code Mode.  
9. **[#67007](https://github.com/openai/codex/pull/67007)** – Defers command env setup to sandboxed processes.  
10. **[#67030](https://github.com/openai/codex/pull/67030)** – Tells models where to find deferred tools.  

---

## **Hot Discussions**  
### **Show and Tell**  
1. **[Faroles del Andén](https://github.com/openai/codex/discussions/67017)** – Browser puzzle game built with Codex agents.  
2. **[Darkmatter](https://github.com/openai/codex/discussions/67065)** – Agent-era system visualization tool.  
3. **[Float the Duck](https://github.com/openai/codex/discussions/67091)** – Shared Three.js pool demo.  
4. **[ChatPM](https://github.com/openai/codex/discussions/67056)** – macOS task manager for Codex conversations.  

### **Ideas**  
1. **[Agent Governance](https://github.com/openai/codex/discussions/67061)** – Proposal for repository-owned agent primitives.  

### **Q&A**  
1. **[MCP Reload](https://github.com/openai/codex/discussions/41717)** – Request for in-session MCP server updates.  

---

## **Feature Request Trends**  
1. **IDE Integration** – Diff/approval workflows (#2998) and live edit tracking (e.g., [owlr](https://github.com/openai/codex/discussions/66866)).  
2. **Dots Multi-Device Support** – Independent authorization per device (#49824).  
3. **Transparent Limits** – Usage quotas in-app (#32195).  
4. **Local Secret Management** – Secure credential storage (#22029).  

---

## **Developer Pain Points**  
1. **Dot Reliability** – Persistent macOS/Windows connectivity failures (#66659, #61670).  
2. **Sandbox Restrictions** – Overlapping grants (#67048) and Linux compatibility (#67020).  
3. **UI Regressions** – Leaking ChatGPT chats (#67099), disabled buttons (#54564).  
4. **False Positives** – Overzealous safety flags (#66986).  

---  
*Digest generated from [github.com/openai/codex](https://github.com/openai/codex) data.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest: 2026-12-11  

### **Today's Highlights**  
Critical fixes dominated today’s activity, with error report security improvements ([#30088](https://github.com/google-gemini/gemini-cli/pull/30088)) and subagent context visibility in bug reports ([#30736](https://github.com/google-gemini/gemini-cli/pull/30736)) landing in `v0.75.0-nightly`. The community continues to grapple with agent reliability, including persistent hangs (#21409) and misplaced tmp scripts (#23571).  

### **Releases**  
**`v0.75.0-nightly.20261211.g3b93d2ada`**  
- Fixed error reports being written to shared temp directories ([#30088](https://github.com/google-gemini/gemini-cli/pull/30088))  
- Preserved literal backslashes in POSIX path normalization ([#30712](https://github.com/google-gemini/gemini-cli/pull/30712))  

---

### **Hot Issues**  
1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** – Subagents incorrectly report `GOAL` success after hitting `MAX_TURNS`, masking failures. *(14 comments, P1, urgent for eval accuracy)*  
2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** – Generalist agent hangs indefinitely on folder creation. *(8 👍, blocks basic workflows)*  
3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** – Proposal: Zero-dependency OS sandboxing to leverage Gemini’s native bash affinity. *(9 comments, P2, potential efficiency win)*  
4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** – EPIC: Investigate AST-aware file reads for precision and token savings. *(7 comments, P2, trending)*  
5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** – Agents underutilize custom skills (e.g., `git`/`gradle`) unless explicitly prompted. *(Frustration over manual nudging)*  
6. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** – Model scatters tmp scripts randomly, complicating cleanup. *(4 comments, P2, hygiene concern)*  
7. **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)** – Symlinked agent files (`~/.gemini/agents/`) ignored. *(Blocks dotfile workflows)*  
8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** – 400 errors with >128 tools; lacks smart scoping. *(P2, scalability hurdle)*  
9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** – Agent occasionally uses unsafe `git --force` or destructive DB ops. *(Requests guardrails)*  
10. **[#18287](https://github.com/google-gemini/gemini-cli/issues/18287)** – Exploration: Parallel subagent collaboration. *(2 comments, future-looking)*  

---

### **Key PR Progress**  
1. **[#30736](https://github.com/google-gemini/gemini-cli/pull/30736)** – Adds subagent context to `/bug` reports (critical for debugging). *(P1)*  
2. **[#30731](https://github.com/google-gemini/gemini-cli/pull/30731)** – Prevents infinite "Please continue." loops on terminal events. *(P1)*  
3. **[#30722](https://github.com/google-gemini/gemini-cli/pull/30722)** – Fixes symlinked agent file detection. *(Solves #20079)*  
4. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516)** – Enables image paste on WSL2 via WSLg+BMP fallback. *(UX win)*  
5. **[#30535](https://github.com/google-gemini/gemini-cli/pull/30535)** – Supports `/skill-name` in non-interactive mode. *(Enhances automation)*  
6. **[#30738](https://github.com/google-gemini/gemini-cli/pull/30738)** – Hardens `base64`/Vertex AI config validation. *(Security)*  
7. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597)** – Makes tool response collapsing memory-efficient. *(Perf)*  
8. **[#30733](https://github.com/google-gemini/gemini-cli/pull/30733)** – Improves heatmap stats with legacy `.json` session support. *(Data fidelity)*  
9. **[#30088](https://github.com/google-gemini/gemini-cli/pull/30088)** – Moves error reports to user-restricted dirs. *(Security fix, merged)*  
10. **[#30712](https://github.com/google-gemini/gemini-cli/pull/30712)** – Preserves backslashes in POSIX paths. *(Merged, fixes path handling)*  

---

### **Feature Request Trends**  
- **AST-aware tooling** (#22745, #22747): Demand grows for syntactic precision in file ops.  
- **Subagent reliability** (#22323, #21409): Better error reporting and failure modes needed.  
- **Security guardrails** (#22672, #30552): Safer destructive ops and sandboxing.  
- **Skill automation** (#30535): More seamless subagent/skill activation.  

### **Developer Pain Points**  
- **Agent hangs** (#21409, #22465): Blocks basic tasks like Vite app creation.  
- **Context leakage** (#21968, #23571): Subagents underused, tmp files chaotic.  
- **Tool limits** (#24246): 400 errors with large tool sets.  
- **Broken workflows** (#20079, #21983): Symlinks/Wayland compatibility gaps.  

---  
*Digest powered by community data. Suggest improvements [here](https://github.com/google-gemini/gemini-cli/issues).*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# **GitHub Copilot CLI Community Digest (2026-12-11)**  

## **Today's Highlights**  
Authentication improvements dominate today’s updates, with fixes for Microsoft Entra sign-in issues on macOS and OAuth token reuse for MCP servers. The team also addressed session management bugs, including path normalization on Windows and agent response handling.  

## **Releases**  
Four patches were released in the last 24 hours:  
- **v1.0.125-5**: Fixed duplicate policy revocation warnings during GitHub account switches.  
- **v1.0.125-4**: Added support for ACP clients to send follow-up messages during active turns, plus fixes for OAuth session persistence.  
- **v1.0.125-3/-2**: macOS sandboxing enhancements and connector documentation access via `/config mcp`.  

---

## **Hot Issues**  
1. **[#5611](https://github.com/github/copilot-cli/issues/5611)** (14 comments): **Microsoft Entra sign-in ignores keyboard input on macOS**—critical for enterprise users; community reports workarounds failing.  
2. **[#2627](https://github.com/github/copilot-cli/issues/2627)** (7 comments): **Configurable system prompts** to reduce fixed token overhead (~10% of context window). Highly upvoted (👍27).  
3. **[#4695](https://github.com/github/copilot-cli/issues/4695)** (6 comments): **MCP OAuth token cache mismanagement forces repeated re-authentication**—frustrating for HTTP server integrations.  
4. **[#5717](https://github.com/github/copilot-cli/issues/5717)**: **Windows WorkIQ MCP sign-in hangs** due to OneAuth errors ("resource forbidden"), blocking enterprise workflows.  
5. **[#5664](https://github.com/github/copilot-cli/issues/5664)**: **Agent final answers hidden**; Opus 5.5 `narration` blocks fail to render (reported by multiple users).  
6. **[#5734](https://github.com/github/copilot-cli/issues/5734)**: **Windows process spawn storms** with `tgrep` enabled—30+ processes/minute cause 3–5s delays.  
7. **[#5161](https://github.com/github/copilot-cli/issues/5161)**: **Gemini-4 cache bugs**—unexplained misses and incorrect token accounting erode trust in caching.  
8. **[#5736](https://github.com/github/copilot-cli/issues/5736)**: **Schema mismatch in `edit` tool**—models follow docs but calls fail due to undocumented `old_str`/`new_str` requirements.  
9. **[#2378](https://github.com/github/copilot-cli/issues/2378)** (👍8): **Cancel queued messages without stopping active ops**—long-standing UX gap.  
10. **[#5705](https://github.com/github/copilot-cli/issues/5705)**: **Security risk**: Trusted folders auto-run modified hooks/MCP servers without re-prompting.  

---

## **Key PR Progress**  
*No PRs updated in the last 24 hours.*  

---

## **Feature Request Trends**  
1. **Reduced system prompt overhead** (e.g., [#2627](https://github.com/github/copilot-cli/issues/2627)) for larger context efficiency.  
2. **Fine-grained sandbox controls** (macOS/Win) for DevSecOps workflows.  
3. **Better OAuth token management** (reuse, cache keys, headless support).  
4. **Session UX improvements**: Cancel queued messages, auto-resume after shell commands.  

## **Developer Pain Points**  
1. **Authentication fragility**: Microsoft Entra, WorkIQ, and OAuth flows fail unpredictably.  
2. **Windows-specific bugs**: Path normalization, process spawn delays, Unicode path handling.  
3. **Tooling inconsistencies**: Schema mismatches, hidden requirements (e.g., `edit` tool).  
4. **Agent reliability**: Hidden outputs, cache misses, and poor error recovery.  

---  
**Digest end.** For details, follow links or check [github.com/github/copilot-cli](https://github.com/github/copilot-cli).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest - 2026-12-11  

---

#### **Today's Highlights**  
- A critical storage migration bug (#69969) affecting Linux users and a desktop UI regression (#69989) on Windows dominated discussions, both marked as high-priority fixes.  
- The Rust backend saw significant refactoring (e.g., #69973, #69971) as the team finalizes the `opencode-ai` port.  
- Security concerns around provider transparency (#69972) gained traction after the Dragos canary-token report.  

#### **Releases**  
*No new releases in the last 24 hours.*  

#### **Hot Issues**  
1. **[#69969](https://github.com/anomalyco/opencode/issues/69969)** - Linux/Android storage migration fails on `readdir` sync throws, blocking Durable Objects. *High urgency due to breaking v2.4.4+ deployments.*  
2. **[#69989](https://github.com/anomalyco/opencode/issues/69989)** - Windows desktop Review panel toggle broken in 2.5.x (regression). *Community reports widespread impact.*  
3. **[#69972](https://github.com/anomalyco/opencode/issues/69972)** - Proposal for ZDR enforcement in OpenCode Go after upstream provider violations. *Security teams applaud transparency push.*  
4. **[#55446](https://github.com/anomalyco/opencode/issues/55446)** - Top-voted UX request: collapsible project-grouped sidebar sessions (23 👍). *Highly requested since October.*  
5. **[#69976](https://github.com/anomalyco/opencode/issues/69976)** - Desktop UI bug: all subagents show spinners when one is active. *Distracting for power users.*  
6. **[#53914](https://github.com/anomalyco/opencode/issues/53914)** - ACP streaming prematurely ends for long-running commands. *Critical for CLI tooling.*  
7. **[#69416](https://github.com/anomalyco/opencode/issues/69416)** - Silent service exits on macOS (`serve --service`). *Four independent repros.*  
8. **[#69955](https://github.com/anomalyco/opencode/issues/69955)** - Shell scanner rejects valid quoted commands. *Frustrates devs using pipelines/redirections.*  
9. **[#58354](https://github.com/anomalyco/opencode/issues/58354)** - NUL bytes in shell output brick sessions. *Edge case with high severity.*  
10. **[#69982](https://github.com/anomalyco/opencode/issues/69982)** - Subagents stuck "working" after 429 errors. *Resource leakage risk.*  

#### **Key PR Progress**  
1. **[#69990](https://github.com/anomalyco/opencode/pull/69990)** - Fixes plugin restarts on GUI bundle changes (#69988). *Prevents mid-turn crashes.*  
2. **[#69985](https://github.com/anomalyco/opencode/pull/69985)** - Preserves sidebar scroll position during tab closures (#69923). *UX polish.*  
3. **[#69978](https://github.com/anomalyco/opencode/pull/69978)** - Isolates subagent spinners to active rows (#69976). *Visual bugfix.*  
4. **[#69968](https://github.com/anomalyco/opencode/pull/69968)** - Adds TypeScript support for script plugins. *Extensibility win.*  
5. **[#64318](https://github.com/anomalyco/opencode/pull/64318)** - Fixes inflated `tok/s` metrics during bursty output (#64308). *Accuracy improvement.*  
6. **[#69951](https://github.com/anomalyco/opencode/pull/69951)** - Uses catalog readiness for one-shot reads. *Fixes three API issues.*  
7. **[#65818](https://github.com/anomalyco/opencode/pull/65818)** - Allows valid MCP OAuth after replay errors (#64846). *Auth reliability fix.*  
8. **[#64572](https://github.com/anomalyco/opencode/pull/64572)** - Falls back to classical TLS on PQ-unfriendly networks. *Connectivity workaround.*  
9. **[#69977](https://github.com/anomalyco/opencode/pull/69977)** - Completes Rust AI docs/examples. *Finalizes port prep.*  
10. **[#69730](https://github.com/anomalyco/opencode/pull/69730)** - Indexes session media (images/videos). *Discovery enhancement.*  

#### **Feature Request Trends**  
- **Sidebar Customization**: Grouping sessions (#55446) and background task visibility (#69129).  
- **Shell Improvements**: Background command lifecycle events (#67491), syntax handling (#69955).  
- **Security**: Provider transparency (#69972), ZDR enforcement.  
- **Editor UX**: Expandable prompt inputs (#69954), multi-repo Review panels (#69979).  

#### **Developer Pain Points**  
- **Storage Migration Bugs**: #69969 (Linux), #69729 (Windows v1→v2).  
- **Silent Failures**: Service exit (#69416), OAuth replay (#64846).  
- **UI Glitches**: Phantom spinners (#69976), broken toggles (#69989).  
- **Shell Limitations**: NUL byte crashes (#58354), strict scanner (#69955).  

---  
📌 *Digest generated from [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode).*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

### Pi Community Digest (2026-12-11)  

#### **Today's Highlights**  
- Pi v1.9.1 launched **Radius memberships**, extending Pi’s capabilities with Inference services ([#12969](https://github.com/earendil-works/pi/pull/12969)).  
- Critical fixes address **Windows process leaks** ([#12980](https://github.com/earendil-works/pi/pull/12980)) and **compaction failures** ([#13007](https://github.com/earendil-works/pi/pull/13007)), while performance optimizations reduce Markdown re-lexing costs ([#12978](https://github.com/earendil-works/pi/pull/12978)).  
- Backlash emerged over **fullscreen startup ads** in the minimal Pi agent ([#13002](https://github.com/earendil-works/pi/issues/13002), [#12988](https://github.com/earendil-works/pi/discussions/12988)).  

---

#### **Releases**  
**v1.9.1** ([Docs](https://earendil.com/posts/radius/))  
- **New**: Radius membership support (focused on Inference).  
- **Changed**: System prompts now include a `model` section to track model-switching behavior.  

---

#### **Hot Issues**  
1. **[#7547](https://github.com/earendil-works/pi/issues/7547)**: Windows usability fragmentation sparks debate (103 comments). *Community seeks standardized workflows.*  
2. **[#7730](https://github.com/earendil-works/pi/issues/7730)**: MacOS high CPU usage with long sessions (31 comments). *Suspected link to context size.*  
3. **[#9549](https://github.com/earendil-works/pi/issues/9549)**: Windows re-rendering lag with large transcripts (22 comments). *Critical for low-core systems.*  
4. **[#8810](https://github.com/earendil-works/pi/issues/8810)**: Extension-registered providers ignore defaults (14 comments). *Breaks deterministic model selection.*  
5. **[#10287](https://github.com/earendil-works/pi/issues/10287)**: `getContextUsage()` inflates post-network errors (10 comments). *Impacts token accounting.*  
6. **[#12547](https://github.com/earendil-works/pi/issues/12547)**: `/reload` reorders tools, breaking prompt cache (P0). *Anthropic users hit prefix mismatches.*  
7. **[#12965](https://github.com/earendil-works/pi/issues/12965)**: Google AI Ultra cache misses (46% hit rate). *Performance drain for single-account sessions.*  
8. **[#13003](https://github.com/earendil-works/pi/issues/13003)**: Supply chain hack injects intrusive startup ads (flagged as urgent).  
9. **[#12996](https://github.com/earendil-works/pi/issues/12996)**: Qwen token-plan bugs clamp thinking levels (untriaged). *Silent behavior changes.*  
10. **[#13000](https://github.com/earendil-works/pi/issues/13000)**: Slow catalog refresh blocks startup (~6s delay). *Pain point for proxied networks.*  

---

#### **Key PR Progress**  
1. **[#13007](https://github.com/earendil-works/pi/pull/13007)**: Fixes single-user overflow compaction failures.  
2. **[#12969](https://github.com/earendil-works/pi/pull/12969)**: System prompts now name the active model.  
3. **[#12980](https://github.com/earendil-works/pi/pull/12980)**: Kills Windows stdio server trees on force-close.  
4. **[#12978](https://github.com/earendil-works/pi/pull/12978)**: Cuts Markdown re-lexing costs during streaming (8ms → 0.7ms per frame).  
5. **[#12994](https://github.com/earendil-works/pi/pull/12994)**: Fixes llama.cpp thinking-level support.  
6. **[#12982](https://github.com/earendil-works/pi/pull/12982)**: Incremental Markdown lexing for streaming.  
7. **[#12757](https://github.com/earendil-works/pi/pull/12757)**: Aligns MCP auth UI for Radius-like providers.  
8. **[#11957](https://github.com/earendil-works/pi/pull/11957)**: Fixes `tool_search` for already-declared MCP tools.  
9. **[#12325](https://github.com/earendil-works/pi/pull/12325)**: Unhides GitHub Copilot models post-refresh.  
10. **[#12971](https://github.com/earendil-works/pi/pull/12971)**: Standardizes cross-platform file paths.  

---

#### **Hot Discussions**  
1. **Feedback**:  
   - **Startup Ads** ([#12988](https://github.com/earendil-works/pi/discussions/12988)): Users criticize intrusive Radius promotions. *23 👍, calls for opt-out.*  
2. **Integration**:  
   - **Google Gemini Subs** ([#12999](https://github.com/earendil-works/pi/discussions/12999)): OAuth limited to Ultra tier; users request Pro-tier access.  

---

#### **Feature Request Trends**  
- **Model Management**: Default provider stability (#8810), catalog refresh speed (#13000).  
- **Performance**: Reduced CPU/memory overhead (#7730, #9549), faster streaming (#12978).  
- **UX**: Ad-free minimal agent (#13002), explicit CLI file paths (#13005).  

#### **Developer Pain Points**  
+ **Windows**: Process leaks (#12749), fragmented workflows (#7547).  
+ **Extensions**: Provider registration quirks (#8810), MCP tool visibility (#11957).  
+ **Startup Delays**: Blocking catalog refreshes (#13000), ad intrusions (#13003).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest (2026-12-11)  

## 1. Today's Highlights  
Web Shell now proactively warns users about low disk space (checked every 30s) (#19842), while sessions gain server-managed recency ordering. The TypeScript SDK v0.1.50 bundles CLI 0.29.9, aligning with the latest desktop release fixing Hosted Hook input chunking (#19393).  

## 2. Releases  
- **v0.29.9**:  
  - Desktop: Fixes Hosted Hook input chunking for payloads >60KiB to stay under 8MiB budget (#19393)  
  - CLI/SDK: Bundles synchronized versions (TS SDK v0.1.50 ↔ CLI 0.29.9)  
  - Web Shell: Low disk space warnings for critical directories  

## 3. Hot Issues  
| Issue | Summary | Impact |  
|-------|---------|--------|  
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | Main CI fails with "no test identified" | Blocking 658+ comments since Oct 19, P0 for release health |  
| [#19676](https://github.com/QwenLM/qwen-code/issues/19676) | TS/TSX file size ratchet test failures | CI blocker with 58 comments, may delay PR merges |  
| [#19919](https://github.com/QwenLM/qwen-code/issues/19919) | HTTP-bridge quarantine blocks session creation | Breaking daemon functionality (5+ reports in 24h) |  
| [#19734](https://github.com/QwenLM/qwen-code/issues/19734) | Hosted Harness CPU saturation at 4 Turns/s | P2 performance bottleneck for managed deployments |  
| [#19380](https://github.com/QwenLM/qwen-code/issues/19380) | VSCode/Desktop workspace slug mismatch | Sessions invisible across clients (P2, 5+ dupes) |  
| [#17045](https://github.com/QwenLM/qwen-code/issues/17045) | 1.0 Preview kernel rollout tracking | Strategic architecture shift (28+ dev comments) |  
| [#15109](https://github.com/QwenLM/qwen-code/issues/15109) | Desktop WebView blocks notifications | UX limitation on permission model |  
| [#19694](https://github.com/QwenLM/qwen-code/issues/19694) | Web UI image attachments cause 400 loops | Session corruption risk (P1) |  
| [#18603](https://github.com/QwenLM/qwen-code/issues/18603) | CI runners leak containers until disk full | Infrastructure emergency (6 confirmations) |  
| [#13617](https://github.com/QwenLM/qwen-code/issues/13617) | Session ownership handover needed | Critical for team workflows |  

## 4. Key PR Progress  
| PR | Description | Impact |  
|----|-------------|--------|  
| [#19967](https://github.com/QwenLM/qwen-code/pull/19967) | Fixes HTTP-bridge quarantine deadlock (#19919) | Stabilizes session creation |  
| [#19869](https://github.com/QwenLM/qwen-code/pull/19869) | Synchronized daemon metrics crosshair + touch UX | Web Shell observability boost |  
| [#19986](https://github.com/QwenLM/qwen-code/pull/19986) | Prevents model id/baseUrl mismatches | Critical for endpoint reliability |  
| [#19796](https://github.com/QwenLM/qwen-code/pull/19796) | Conversation timeline chapters | Long-session navigation UX |  
| [#19955](https://github.com/QwenLM/qwen-code/pull/19955) | Hook resilience & diagnostics | Prevents hook cascades |  
| [#19984](https://github.com/QwenLM/qwen-code/pull/19984) | Git status caching (64-entry LRU) | Reduces CLI latency by 300-800ms |  
| [#19881](https://github.com/QwenLM/qwen-code/pull/19881) | Web Shell split-view grids | Multi-session workflow upgrade |  
| [#19965](https://github.com/QwenLM/qwen-code/pull/19965) | Interactive hook management | Debuggability win |  
| [#19852](https://github.com/QwenLM/qwen-code/pull/19852) | Parent-child session hierarchy | Navigation clarity |  
| [#19931](https://github.com/QwenLM/qwen-code/pull/19931) | Mobile sidebar fixes (iOS focus) | Touch responsiveness |  

## 6. Feature Request Trends  
1. **Session Management**: Ownership handover (#13617), hierarchy navigation (#19852)  
2. **Performance**: Turn rate scaling (#19734), cold start optimization (#19732)  
3. **Provider Integration**: OCI Generative AI support (#16332)  
4. **IDE UX**: Notification permissions (#15109), cross-client sync (#19380)  
5. **Testing**: CI reliability (#18603), flake detection (#19985)  

## 7. Developer Pain Points  
- **CI Failures**: Ratchet tests (#19676) and container leaks (#18603) waste 10-15% of dev cycles  
- **Cross-Client Bugs**: Slug mismatches (#19380) require manual workaround deployments  
- **Documentation**: Outdated test guides (#18583) increase onboarding friction  
- **Quarantine States**: Silent session blocking (#19919) demands daemon restarts  

*Digest generated from GitHub data as of 2026-12-11 23:59 UTC*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*