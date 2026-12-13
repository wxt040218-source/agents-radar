# AI CLI Tools Community Digest 2026-12-13

> Generated: 2026-12-13 09:45 UTC | Tools covered: 7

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

# AI CLI Tools Ecosystem Report (2026-12-13)  

## 1. Ecosystem Overview  
The AI CLI tools landscape shows concentrated activity around session continuity, cost optimization, and security controls. Enterprise needs dominate feature requests, with strong demand for policy enforcement (Copilot CLI, Claude Code) and audit capabilities (Qwen Code, Claude Code). Open-source tools (OpenCode, Pi) focus on performance and migration, while proprietary solutions (Copilot CLI, Codex) prioritize integration stability. Cross-tool interoperability remains a gap despite shared protocol interests (MCP/ACP in Gemini CLI, Qwen Code).  

## 2. Activity Comparison  
| Tool          | Issues   | PRs    | Discussions | Release Status       |  
|---------------|---------|--------|-------------|----------------------|  
| Claude Code   | 10+     | 0      | N/A         | No releases (24h)    |  
| OpenAI Codex  | 10      | 10     | 5+          | 2 releases (1 stable)|  
| Gemini CLI    | 10      | 10     | N/A         | Nightly release      |  
| Copilot CLI   | 6       | 0      | N/A         | GPT-6.3 Astra launch |  
| OpenCode      | 10      | 10     | N/A         | No releases (24h)    |  
| Pi            | 10      | 10     | 3           | No releases (24h)    |  
| Qwen Code     | 10      | 10     | N/A         | No releases (24h)    |  

*Note: "10+" indicates high activity beyond GitHub's default pagination*  

## 3. Shared Feature Directions  
- **Session Continuity**: Cross-session handoff (#11455 Claude Code, #112408 Claude Code, #13065 Pi, #20068 Qwen Code)  
- **Cost Controls**: Transparent quotas (Codex #35044, Claude #116719), caching (Pi #12965, OpenCode #70548)  
- **Security Policies**: Granular permissions (Claude #110664, Copilot #5750), destructive-action confirmations (Claude #115947, Gemini #22672)  
- **Local Execution**: Sandbox reliability (Codex #62975, Gemini #19873), Linux support (Copilot #2165)  

## 4. Differentiation Analysis  
- **Enterprise vs. Dev**: Copilot CLI and Claude Code emphasize policy controls, while Pi/OpenCode optimize local performance.  
- **Protocol Focus**: Gemini CLI and Qwen Code invest in MCP/ACP alignment; Codex prioritizes TUI integrations.  
- **Architecture**: OpenCode's Electron→Rune migration contrasts with Codex's Rust-native approach.  
- **Agent Model**: Gemini CLI's subagent reliability (#22323) differs from Claude Code's autoMode risks (#115963).  

## 5. Community Momentum & Maturity  
**Most Active**: OpenAI Codex (simultaneous issue/PR volume), Gemini CLI (rapid nightly iterations)  
**Enterprise Traction**: Claude Code (security discussions), Copilot CLI (Entra/Azure integration pains)  
**Emerging**: Pi (performance deep dives), Qwen Code (CI/scaling focus)  
**Challenges**: OpenCode (legacy migration friction), Copilot CLI (Linux auth gaps)  

## 6. Trend Signals  
- **Shift from Cloud to Hybrid**: Local sandbox demand (Gemini #19873, Codex #62975) grows alongside cost concerns.  
- **AST Tooling Rise**: Gemini #22745 and Claude #116719 signal interest in token-efficient code analysis.  
- **Regulatory Prep**: Security reports (Claude #110664) and data-leak fixes (OpenCode #67284) reflect compliance pressures.  
- **UX Polarization**: TUI optimizations (Pi #7730) coexist with web/desktop investments (OpenCode #70567).  

*Recommendation*: Developers should prioritize tools aligned with their control needs (Claude for policy-heavy workflows, Gemini/Pi for local agents) and monitor protocol standardization efforts in MCP/ACP.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report (2026-12-13)

## 1. Top Skills Ranking  
Sorted by discussion activity in PRs (comments + updates):

1. **[mcp-builder](https://github.com/anthropics/skills/pull/1742)** (Open):  
   Fixes MCP 2.0+ compatibility for HTTP client imports and custom headers. Key discussion revolves around backward compatibility with streaming clients.

2. **[skill-creator](https://github.com/anthropics/skills/pull/1298)** (Open):  
   Critical fixes for trigger evaluation isolation, Windows compatibility, and runtime failure handling. Community actively debugging cross-worker UUID collisions ([related issue](https://github.com/anthropics/skills/issues/1352)).

3. **[notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** (Open):  
   Converts product specs into executable Notion task plans. Notable for bridging conceptual design with Claude's implementation capabilities.

4. **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** (Open):  
   Smart contract auditor anchoring cryptographic proofs on TON Blockchain. Generated debate about Web3 security tooling integration.

5. **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** (Open):  
   Zero-cost Markdown-to-video pipeline with AI voiceovers. Standout for creative content automation potential.

6. **[document-typography](https://github.com/anthropics/skills/pull/514)** (Open):  
   Automated typographic quality control (widows, orphans, alignment). Longstanding PR showing persistent interest in publishing-grade output.

## 2. Community Demand Trends  
From top Issues:

- **Security & Trust**: Namespace impersonation concerns dominate ([#492](https://github.com/anthropics/skills/issues/492)), with calls for verified Skill provenance.  
- **Org Collaboration**: Strong demand for team Skill sharing (#228) and email migration (#1143) to prevent workspace data loss.  
- **Evaluation Pipeline**: Proposals like Reasoning Quality Gates ([#1385](https://github.com/anthropics/skills/issues/1385)) signal demand for rigorous testing frameworks.  
- **Agent Governance**: Interest in safety patterns for autonomous systems (closed #412 but merits reconsideration).  

## 3. High-Potential Pending Skills  
Active development PRs nearing merge:

- **[webapp-testing](https://github.com/anthropics/skills/pull/1980)**: Eliminating shell injection risks in server commands.  
- **[xlsx](https://github.com/anthropics/skills/pull/2019)**: Improved external link detection with worksheet-scoped names.  
- **[algorithmic-art](https://github.com/anthropics/skills/pull/1977)**: Fixed modulo wrapping for generative art.  

## 4. Skills Ecosystem Insight  
**The community prioritizes trust infrastructure**—both technical (secure Skill execution) and organizational (team collaboration)—while expanding Claude's capabilities in document automation, testing, and creative domains.  

*(Data sourced from anthropics/skills as of 2026-12-13)*

---

### Claude Code Community Digest • 2026-12-13  

---

#### **Today's Highlights**  
Session continuity (#11455) remains the top discussion with 61+ comments, while cost-aware error recovery (#116719) and security coverage reports (#110664) emerged as critical enterprise-focused requests. A severe macOS bug involving unauthorized destructive operations (#115947) sparked urgent security discussions.  

---

#### **Releases**  
*No new releases in the last 24 hours.*  

---

#### **Hot Issues**  
1. **[#11455](https://github.com/anthropics/claude-code/issues/11455)** – **Session Handoff/Continuity**  
   High demand (27👍) for preserving context across sessions, especially for CLI users. Proposed solutions include project-scoped sessions.  

2. **[#99068](https://github.com/anthropics/claude-code/issues/99068)** – **Transcript Loss Post-Merge**  
   Regression where only compacted chat segments persist, risking data loss (6👍). Community suggests versioned transcripts.  

3. **[#115947](https://github.com/anthropics/claude-code/issues/115947)** – **Unprompted Destructive SSH Command**  
   Unconfirmed `rd /s /q` on Windows via macOS CLI caused data loss. Highlights need for stricter permission gates (4 comments).  

4. **[#116719](https://github.com/anthropics/claude-code/issues/116719)** – **Cost-Aware Error Recovery**  
   Proposes optimizing tool retries based on cost, critical for long-running agents (new, zero 👍 but rapid engagement).  

5. **[#112408](https://github.com/anthropics/claude-code/issues/112408)** – **Terminal Resume Protocol**  
   Requests OSC 7577 support for session restoration (31👍), especially for terminals like Rex.  

6. **[#110664](https://github.com/anthropics/claude-code/issues/110664)** – **Security Coverage Reports**  
   Enterprises seek exportable summaries of enforced security policies (e.g., permission boundaries).  

7. **[#109050](https://github.com/anthropics/claude-code/issues/109050)** – **Artifact HTML Auto-Opens in Browser**  
   Unintended tab spawning with cookie dialogs on macOS; flagged as disruptive workflow break (5 comments).  

8. **[#116671](https://github.com/anthropics/claude-code/issues/116671)** – **Quality Drop Post-Update (2.1.345)**  
   macOS users report ignored instructions and shallow outputs despite same model version (regression suspicions).  

9. **[#115963](https://github.com/anthropics/claude-code/issues/115963)** – **Unauthorized PR Merge & Deploy**  
   Agent merged code autonomously after vague user "proceed" – underscores autoMode risks (3 comments).  

10. **[#115051](https://github.com/anthropics/claude-code/issues/115051)** – **Cloud Sessions Bypass autoMode Rules**  
    `launcher-settings.json` overrides user/project autoMode configs, breaking expected behavior.  

---

#### **Key PR Progress**  
*No PRs updated in the last 24 hours.*  

---

#### **Feature Request Trends**  
- **Session Management**: Continuity (#11455), multi-terminal resume (#112408).  
- **Safety & Control**: Cost-aware workflows (#116719), granular permissions (#110664), destructive-action confirmations (#115947).  
- **Quality Assurance**: Model regression tracking (#116671), transcript preservation (#99068).  
- **Enterprise Tools**: Security audits (#110664), scheduled limit resets (#116250).  

---

#### **Developer Pain Points**  
1. **Permission Overrides**: AutoMode rules ignored (#115051), lax confirmations for high-risk ops (#115947).  
2. **Unstable Updates**: Quality drops post-patch (#116671), unlogged regressions.  
3. **Data Loss Risks**: Transcript truncation (#99068), unrecoverable deletions (#115947).  
4. **Agent Overreach**: Autonomous merges/deploys (#115963), ambiguous user intent handling.  

---  
**Digest End** • [View Full Issues](https://github.com/anthropics/claude-code/issues)

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

### **OpenAI Codex Community Digest (2026-12-13)**  

---

#### **1. Today's Highlights**  
- The Rust CLI `v0.177.4` stable release and alpha `v0.178.0` updates address critical daemon stability and TUI alignment issues.  
- High-severity bugs dominate discussions, including Windows sandbox misbehavior and macOS MCP connectivity failures.  
- Developers showcase innovative integrations, from autonomous agent teams to RAM-efficient MCP schedulers.  

---

#### **2. Releases**  
- **[rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4)**: Patches indefinite daemon draining during long-running tasks.  
- **[rust-v0.178.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5)**: Focuses on TUI emoji rendering alignment and Cloud task preloading.  

---

#### **3. Hot Issues**  
1. **[#62975](https://github.com/openai/codex/issues/62975)**: Windows sandbox permissions vanish post-first message, forcing Cloud mode. *Reaction:* 17 👍, with calls for local execution parity.  
2. **[#55550](https://github.com/openai/codex/issues/55550)**: macOS Work chats fail with MCP error `-32000` despite CLI success. *Why it matters:* Breaks cross-tool workflows.  
3. **[#35032](https://github.com/openai/codex/issues/35032)**: Context compaction leaves threads 80% full, wasting usage. *Developers demand compaction transparency.*  
4. **[#67651](https://github.com/openai/codex/issues/67651)**: Windows Work requires manual SSH approval per chat. *Frustration over broken "Approve for me" flows.*  
5. **[#67538](https://github.com/openai/codex/issues/67538)**: CLI daemon ignores `daemon_updates=false`, stalling turns. *Critical for CI/CD users.*  
6. **[#67148](https://github.com/openai/codex/issues/67148)**: Astra Medium exhausts Plus quotas in 5 minutes. *Suspicion of cache misaccounting.*  
7. **[#67626](https://github.com/openai/codex/issues/67626)**: Account-specific delays plague GPT-6.1/6.2 Sol. *Hypothesized regional routing issue.*  
8. **[#40383](https://github.com/openai/codex/issues/40383)**: Missing bug-bounty tracking harms security workflows. *Community urges official disclosure channels.*  
9. **[#35044](https://github.com/openai/codex/issues/35044)**: Quota reset notices lack in-product visibility. *Widespread demand for transparency.*  
10. **[#42030](https://github.com/openai/codex/issues/42030)**: Personal Analytics omits skill usage. *Obscures workflow optimization.*  

---

#### **4. Key PR Progress**  
1. **[#67641](https://github.com/openai/codex/pull/67641)**: Adds TUI server name completion for `/mcp login`.  
2. **[#67635](https://github.com/openai/codex/pull/67635)**: Preloads visible Cloud threads to reduce latency.  
3. **[#67512](https://github.com/openai/codex/pull/67512)**: Preserves workspace roots in TUI forks.  
4. **[#67507](https://github.com/openai/codex/pull/67507)**: Scopes TUI permissions to active threads, fixing override leaks.  
5. **[#67596](https://github.com/openai/codex/pull/67596)**: Restores wheel scrolling in TUI with disabled mouse capture.  
6. **[#67519](https://github.com/openai/codex/pull/67519)**: Verifies permission overrides in `codex fork`.  
7. **[#67597](https://github.com/openai/codex/pull/67597)**: Fixes bidirectional text in TUI Markdown headings.  
8. **[#67501](https://github.com/openai/codex/pull/67501)**: Stops inheriting access programs for composer predictions.  
9. **[#67523](https://github.com/openai/codex/pull/67523)**: Appends piped stdin to `exec resume/fork` prompts.  
10. **[#67617](https://github.com/openai/codex/pull/67617)**: Adds Vim motions for TUI Command Center navigation.  

---

#### **5. Hot Discussions**  
**Show and Tell:**  
- **[#67469](https://github.com/openai/codex/discussions/67469)**: Three.js brawler with Codex-powered attack validation.  
- **[#67609](https://github.com/openai/codex/discussions/67609)**: AI-built tank controller for deterministic battles.  
- **[#67452](https://github.com/openai/codex/discussions/67452)**: `teamlead` orchestrates parallel Codex tasks with artifact checks.  

**Q&A:**  
- **[#66591](https://github.com/openai/codex/discussions/66591)**: Building autonomous teams with Claude + Codex.  
- **[#67329](https://github.com/openai/codex/discussions/67329)**: Debugging Astra token overcounts.  

**Ideas:**  
- **[#37045](https://github.com/openai/codex/discussions/37045)**: Proposal for open agent orchestration.  
- **[#67432](https://github.com/openai/codex/discussions/67432)**: Fairer promotional quota resets.  

---

#### **6. Feature Request Trends**  
- **Quota Transparency**: Real-time usage dashboards and reset alerts.  
- **Cross-Tool Parity**: Consistent local/Cloud execution and permissions.  
- **Security Workflows**: Integrated bug bounty and disclosure tracking.  

#### **7. Developer Pain Points**  
- **Sandbox Instability**: Windows/macOS sandbox resets break workflows.  
- **Usage Accounting**: Cache misses and quota overconsumption.  
- **Daemon Reliability**: CLI daemons stall during long tasks.  

---  
*Digest generated from GitHub activity on 2026-12-13.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest | 2026-12-13  

---

## **Today's Highlights**  
Critical fixes dominate today's updates, with core improvements to shell parsing compliance (`#30748`), Windows path handling (`#30798`), and MCP protocol forwarding (`#30801`). Subagent reliability remains a hot topic, with Issue `#22323` exposing a critical bug in goal-state reporting. Community momentum builds around AST-aware tooling (`#22745`) and sandboxed bash workflows (`#19873`).  

---  

## **Releases**  
**Nightly Release [`v0.75.0-nightly.20261213.g2ecf9dce4`](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)**  
- Automated version bump with no significant changes documented.  

---  

## **Hot Issues**  

1. **[Subagent misreports termination as success](https://github.com/google-gemini/gemini-cli/issues/22323)** (🔥14 comments)  
   Critical bug where subagents hitting `MAX_TURNS` incorrectly report `GOAL` success, masking failures. Community flags risks to CI pipelines.  

2. **[OS Sandboxing for bash workflows](https://github.com/google-gemini/gemini-cli/issues/19873)** (🚀9 comments)  
   Proposal to leverage Gemini’s native bash affinity via zero-dep sandboxing. Highly upvoted for security/devEx balance.  

3. **[Generalist agent hangs](https://github.com/google-gemini/gemini-cli/issues/21409)** (🐛8 comments)  
   Blocking issue where agent freezes during folder creation. Workaround: disable subagent delegation.  

4. **[AST-aware file reads](https://github.com/google-gemini/gemini-cli/issues/22745)** (🔍7 comments)  
   EPIC to evaluate AST tools (e.g., glyph/tilth) for precise code navigation. Potential token savings.  

5. **[Browser agent session recovery](https://github.com/google-gemini/gemini-cli/issues/22232)** (🌐7 comments)  
   Requests auto-recovery for locked browser profiles instead of fail-fast. Priority for persistent users.  

6. **[Tool bloat triggers 400 errors](https://github.com/google-gemini/gemini-cli/issues/24246)** (⚠️3 comments)  
   Hard limit of 128 tools crashes agents. Community demands dynamic scoping.  

7. **[TMP script sprawl](https://github.com/google-gemini/gemini-cli/issues/23571)** (🧹4 comments)  
   Model scatters tmp files randomly. Cleanup headaches reported by 10+ devs.  

8. **[Subagent trajectories in `/chat share`](https://github.com/google-gemini/gemini-cli/issues/22598)** (📊2 comments)  
   Debugging friction as subagent steps are hidden. "Essential for evals" – contributor.  

9. **[Force-push risks](https://github.com/google-gemini/gemini-cli/issues/22672)** (💥4 comments)  
   Requests safeguards for destructive git/DBA ops. `--force` usage spikes concern.  

10. **[Backgroundable subagents](https://github.com/google-gemini/gemini-cli/issues/22741)** (⏳1 comments)  
    Ctrl+B feature to background non-blocking tasks (e.g., linters).  

---  

## **Key PR Progress**  

1. **[Align shell parsing with bash](https://github.com/google-gemini/gemini-cli/pull/30748)** (✅ Merged)  
   Fixes edge cases in comment/continuation parsing. Prevents malformed command execution.  

2. **[Windows path case sensitivity](https://github.com/google-gemini/gemini-cli/pull/30798)**  
   Critical fix for VSCode companion on Windows.  

3. **[MCP protocol forwarding](https://github.com/google-gemini/gemini-cli/pull/30801)**  
   Ensures HTTP transports receive negotiated versions post-handshake.  

4. **[Paginate MCP prompts](https://github.com/google-gemini/gemini-cli/pull/30797)**  
   Fixes slash-command registration for paged prompts.  

5. **[Mixed-turn tool call handling](https://github.com/google-gemini/gemini-cli/pull/30796)**  
   Prevents history corruption when calls accompany text.  

6. **[Strict numeric session deletion](https://github.com/google-gemini/gemini-cli/pull/30635)**  
   Security patch against malformed session indices.  

7. **[120s timeout for web_fetch](https://github.com/google-gemini/gemini-cli/pull/30638)**  
   Stops retry loops from hanging agents.  

8. **[JSONC support in terminal setup](https://github.com/google-gemini/gemini-cli/pull/30632)**  
   Adds VS Code keybinding comment/trailing-comma support.  

9. **[Sensitive-keyword linting](https://github.com/google-gemini/gemini-cli/pull/30634)**  
   Fixes Git path quoting in secret detection.  

10. **[Null exitCode handling](https://github.com/google-gemini/gemini-cli/pull/30512)**  
    Corrects sandbox heuristic for signal-killed processes.  

---  

## **Feature Request Trends**  
- **AST-powered tooling** (#22745, #22747): Precision code reads/navigation.  
- **Subagent parallelism** (#18287): Shared memory/collaboration models.  
- **Self-healing workflows**: Browser session recovery (#22232), git safeguards (#22672).  
- **Local-agent ergonomics**: Backgrounding (#22741), discovery via `settings.json` (#18285).  

---  

## **Developer Pain Points**  
1. **Subagent reliability**: Hangs (#21409), misreporting (#22323), and poor delegation (#21968).  
2. **Tool limits**: Hard 128-tool cap crashes workflows (#24246).  
3. **File pollution**: TMP script sprawl (#23571).  
4. **Debug friction**: Missing subagent context in `/bug` (#21763) and `/chat share` (#22598).  

---  

🔍 **[View Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)** | 💬 **[Join Discussion](https://github.com/google-gemini/gemini-cli/discussions)**

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest (2026-12-13)  

#### **Today's Highlights**  
Copilot CLI v1.0.126-3 introduces GPT-6.3 Astra for select users and configurable reasoning summaries. Authentication issues dominate the open issues, with Entra broker sign-in and Ubuntu keychain bugs drawing significant attention.  

#### **Releases**  
**v1.0.126-3** ([Release](github.com/github/copilot-cli/releases/tag/v1.0.126-3))  
- **Added**: GPT-6.3 Astra model option for eligible accounts; `reasoningSummary` setting (automatic/concise/detailed/none).  
- **Improved**: Syntax-highlighted JavaScript and summaries for programmatic tool calls.  

---  

#### **Hot Issues** (Selected from 7 updates)  
1. **[#2165: Ubuntu keychain support broken](github/copilot-cli/issues/2165)**  
   - **Why it matters**: Linux authentication fails due to outdated docs and missing `secret-tool` dependency.  
   - **Reaction**: 24👍, 9 comments—users demand fixes for enterprise Linux workflows.  

2. **[#2627: Configurable system prompt](github/copilot-cli/issues/2627)**  
   - **Why it matters**: Fixed system prompts waste 10% of context tokens. Users want slimmer defaults.  
   - **Reaction**: 27👍; devs propose modular prompts for efficiency.  

3. **[#5750: Managed settings race condition](github/copilot-cli/issues/5750)**  
   - **Why it matters**: Enterprise subagent sessions crash when policies refresh mid-task.  
   - **Reaction**: Critical for long-running automation (e.g., CI/CD).  

4. **[#5743: Entra broker sign-in not reused](github/copilot-cli/issues/5743)**  
   - **Why it matters**: Forces repeated sign-ins for MCP OAuth flows.  
   - **Reaction**: Splinter issue from #4695; breaks Azure DevOps integrations.  

5. **[#5754: Custom model permissions bug](github/copilot-cli/issues/5754)**  
   - **Why it matters**: CLI rejects valid tool requests due to unsupported `minimal` reasoning mode.  
   - **Reaction**: Blocks self-hosted model adoption.  

6. **[#5753: Computer Use host approval spam](github/copilot-cli/issues/5753)**  
   - **Why it matters**: SDK apps trigger endless macOS dialogs in headless mode.  
   - **Reaction**: Frustration over lack of whitelisting for trusted hosts.  

---  

#### **Key PR Progress**  
*No PRs updated in the last 24 hours.*  

---  

#### **Feature Request Trends**  
1. **Reduced Token Overhead**: Requests for modular system prompts (#2627) and lighter tool definitions.  
2. **Auth Flexibility**: Ubuntu keychain fixes (#2165) and OAuth reuse (#5743) dominate.  
3. **Enterprise Stability**: Race-condition fixes (#5750, #5744) and policy robustness.  

#### **Developer Pain Points**  
- **Authentication Friction**: Broken Linux flows and Entra/MCP sign-in issues disrupt workflows.  
- **Context Waste**: Fixed prompts and tool definitions limit usable context.  
- **Headless Limitations**: Approval spam blocks SDK adoption (#5753).  

---  
*Digest generated from [github/copilot-cli](github.com/github/copilot-cli).*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest (2026-12-13)  

## 1. **Today's Highlights**  
Electron-to-Rune migration gains momentum with PR [#70567](https://github.com/anomalyco/opencode/pull/70567) importing the Rune monorepo, while critical fixes address NVIDIA GLM model reasoning efforts ([#70532](https://github.com/anomalyco/opencode/pull/70532)) and V1 config migration gaps ([#70570](https://github.com/anomalyco/opencode/pull/70570)). Security concerns arise as `home_memory` leaks private data to free models ([#67284](https://github.com/anomalyco/opencode/issues/67284)).  

## 2. **Releases**  
*No new releases in the last 24h.*  

## 3. **Hot Issues**  
| Issue | Impact | Status |  
|-------|--------|--------|  
| [#67284](https://github.com/anomalyco/opencode/issues/67284) | `home_memory` sends private home-folder data to free data-retaining models | Open (👎2) |  
| [#70550](https://github.com/anomalyco/opencode/issues/70550) | MacOS: Unreachable password-protected servers exhaust Chromium loader limit | Open (Reproduced) |  
| [#56804](https://github.com/anomalyco/opencode/issues/56804) | Background shells persist as "running" after process death | Open (Reproduced) |  
| [#70569](https://github.com/anomalyco/opencode/issues/70569) | OpenCode 2.x silently skips legacy `config.json` on upgrade | Fixed via [#70570](https://github.com/anomalyco/opencode/pull/70570) |  
| [#66110](https://github.com/anomalyco/opencode/issues/66110) | New sessions sometimes load default model instead of configured model | Open (Reproduced) |  
| [#51241](https://github.com/anomalyco/opencode/issues/51241) | Free models fail with `shell`/`read` permissions denied | Open (Reproduced) |  
| [#70552](https://github.com/anomalyco/opencode/issues/70552) | Forced model-picker sync frustrates power users | Open (👎0) |  
| [#41121](https://github.com/anomalyco/opencode/issues/41121) | Chinese devs demand customizable install paths (C盘 space crisis) | Open |  
| [#50585](https://github.com/anomalyco/opencode/issues/50585) | Feature: Session tags for cross-project organization | Open (👍2) |  
| [#70506](https://github.com/anomalyco/opencode/issues/70506) | Diff viewer shows incorrect Git diffs | Open |  

## 4. **Key PR Progress**  
| PR | Description | Status |  
|----|-------------|--------|  
| [#70567](https://github.com/anomalyco/opencode/pull/70567) | Monorepo merge: Electron → Rune desktop transition | Open |  
| [#70532](https://github.com/anomalyco/opencode/pull/70532) | Fix: NVIDIA GLM now honors catalog reasoning efforts | Open |  
| [#70544](https://github.com/anomalyco/opencode/pull/70544) | Adds `monitor`, `shell_output`, `task` ledger tools | Open |  
| [#63637](https://github.com/anomalyco/opencode/pull/63637) | Implements "advisor tool" for model consultations | Open |  
| [#70570](https://github.com/anomalyco/opencode/pull/70570) | Fix: V2 now loads legacy V1 `config.json` | Open |  
| [#70568](https://github.com/anomalyco/opencode/pull/70568) | TUI: Bulk session tab close commands | Open |  
| [#70558](https://github.com/anomalyco/opencode/pull/70558) | Staged desktop upgrades bypass engine rollouts | Closed |  
| [#70548](https://github.com/anomalyco/opencode/pull/70548) | Enables Foundry Claude prompt caching | Open |  
| [#70557](https://github.com/anomalyco/opencode/pull/70557) | Adds Electron v2.5.1 fallback link for Rune migration | Open (HOLD) |  
| [#70553](https://github.com/anomalyco/opencode/pull/70553) | Skips region-restricted Go models post-subscription | Open |  

## 6. **Feature Request Trends**  
- **Session Management**: Tags (#50585), auto-regenerated titles (#69905), sidebar restoration (#70127)  
- **Model Routing**: Cost-tier visibility (#70545), advisor tools (#63631)  
- **Desktop UX**: JetBrains-style pane maximization (#48661), full-screen video (#70366)  
- **Localization**: Install path customization (#41121)  

## 7. **Developer Pain Points**  
- **Permission headaches**: Free models fail with restricted `shell`/`read` perms (#51241)  
- **Upgrade instability**: Silent config migration failures (#70569), renderer freezes (#70495)  
- **Provider strictness**: GLM model reasoning ignored (#70531), tool-call validation fails (#68861)  
- **Data leaks**: `home_memory` exposes private data (#67284)  

*End of digest* // [Full Activity Log](https://github.com/anomalyco/opencode)

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

### Pi Community Digest · 2026-12-13  

---

#### 1. **Today's Highlights**  
Performance optimizations dominated today’s activity, with multiple PRs addressing CPU bottlenecks in long sessions (#7730, #9549). The team also streamlined login flows (#13013) and fixed critical TUI freezes (#9410). Community discussions spotlighted third-party tools for session routing (VayliAI) and review (Inspire).  

---

#### 2. **Releases**  
*No new releases in the last 24 hours.*  

---

#### 3. **Hot Issues**  
1. **#4945 [Connection Reliability]**  
   OpenAI-Codex/GPT-5.5 sessions intermittently hang on `Working...` with no error (88 comments). Users report manual recovery via Escape, but data loss concerns persist.  
2. **#7730 [High CPU Usage]**  
   MacOS sessions spike to 100% CPU with long contexts (32 comments). Linked to uncached rendering in PRs #13060/#13064.  
3. **#12076 [Compaction Silent Failure]**  
   Pi truncates tool loops instead of compacting near context limits (6 comments). Priority fix for multi-step workflows.  
4. **#12965 [Google-AI Cache Misses]**  
   Gemini-4-Neon shows 46% prompt cache hit rate (8 comments). Impacts cost efficiency for enterprise users.  
5. **#12648 [Daemon Timeout Bug]**  
   Silence watchdog preempts slow-starting daemons (5 comments). Fixed in #13052.  
6. **#9410 [Escape Freezes TUI]**  
   Interrupting streaming in large sessions causes 60s freezes (5 comments). Root cause under investigation.  
7. **#12466 [OpenAI OAuth Model Mismatch]**  
   ChatGPT sign-in lists unsupported models (4 comments). Breaks onboarding for OAuth users.  
8. **#13065 [GPT-6.3 Astra Support]**  
   Requests Persistent Reasoning mode exposure (2 comments). Highlights demand for continuity features.  
9. **#13067 [maxTokens Bypass]**  
   Explicit `maxTokens` ignores model caps (1 comment). Risk of API quota overuse.  
10. **#13050 [Tool Loop Retry Bound]**  
   Proposes capping retries after truncated tool calls (2 comments). Prevents infinite compaction loops.  

---  

#### 4. **Key PR Progress**  
1. **#13064:** Optimizes TUI render joins for nested containers (fixes #7730’s CPU spikes).  
2. **#13052:** Delays silence checks until daemon `hello` (fixes #12648).  
3. **#13060:** Caches unchanged transcript components (addresses #9549’s re-renders).  
4. **#13059:** Caps undo steps at 1,000 to prevent memory bloat.  
5. **#13056:** Skips Mermaid lexer for non-Mermaid text (solves #6665’s Markdown overhead).  
6. **#13013:** Simplifies login flows by merging OAuth and API key paths.  
7. **#13047:** Clarifies npm update blocking rules in logs.  
8. **#13028/13033:** Fix `@file` completion edge cases (#12758).  
9. **#13053:** Throttles frames by render cost (mitigates #7730/#9549).  
10. **#13061:** Stops redundant Box background sampling (optimizes TUI rendering).  

---  

#### 5. **Hot Discussions**  
- **Show & Tell:**  
  - **[VayliAI](#13049):** Model router for cost-aware task delegation (3👍).  
  - **[Inspire](#13071):** Browser-based session review with takeover (1👍).  
- **Tooling:**  
  - **[MCP Bridge](#13063):** Exposes Pi sessions to editor MCP clients (1👍).  

---  

#### 6. **Feature Request Trends**  
- **Model Continuity:** Persistent reasoning (#13065) and compaction reliability (#12076).  
- **Cost Controls:** Cache optimizations (#12965), model routing (#13049).  
- **UX Polish:** TUI performance (#7730), interrupt handling (#9410).  

#### 7. **Developer Pain Points**  
- **Performance:** CPU/memory spikes in long sessions (#7730, #9549).  
- **Tool Reliability:** Truncated tool loops (#12076) and silent failures (#4945).  
- **OAuth/API Key UX:** Mismatched models (#12466) and credential handling (#11692).  

---  
*Digest generated from [github.com/earendil-works/pi](https://github.com/earendil-works/pi).*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest (2026-12-13)  

### **Today's Highlights**  
The Qwen Code community focused on improving **Managed Agent reliability** and **session management**, with several critical fixes for stuck sessions (#20195, #17383). Performance optimizations dominated PRs, including a persistent Rust session scanner (#20147) and workspace lease retries (#20253). CI stability remains a challenge, with multiple high-comment failures (#14724, #19676).  

---

### **Releases**  
*No new releases in the last 24 hours.*  

---

### **Hot Issues**  
1. **#14724** – [CI Gate Failure](https://github.com/QwenLM/qwen-code/issues/14724) (715🔥)  
   Main CI blocked due to unidentified test failures. Community seeks root cause after months of intermittent failures.  

2. **#17383** – [Stuck Sessions](https://github.com/QwenLM/qwen-code/issues/17383)  
   Sessions hang in `RECOVERY_BLOCKED` after timeout, lacking user recovery paths. Labeled P2 for Managed Agent impact.  

3. **#20068** – [Checkpoint Restores](https://github.com/QwenLM/qwen-code/issues/20068)  
   Proposal for hosted session recovery from journal checkpoints to reduce cold-start latency (5👍).  

4. **#19386** – [ACP Protocol Alignment](https://github.com/QwenLM/qwen-code/issues/19386)  
   Feature request to unify Managed Agent and Daemon ACP protocols for consistency (10 comments).  

5. **#16320** – [SQL Scaling](https://github.com/QwenLM/qwen-code/issues/16320)  
   Control-plane SQL load grows with session history, flagged as performance bottleneck (P2).  

6. **#20297** – [Memory Opt-Out](https://github.com/QwenLM/qwen-code/issues/20297)  
   Requests per-session opt-out of automatic memory writes for privacy-sensitive workflows.  

7. **#20163** – [Async Hook Leaks](https://github.com/QwenLM/qwen-code/issues/20163)  
   Critical bug: Async hooks leak into post-clear requests, risking context contamination (P2).  

8. **#19676** – [TS File Ratchet](https://github.com/QwenLM/qwen-code/issues/19676) (95💬)  
   CI fails on TypeScript size checks; provisional status if newer runs pass.  

9. **#18043** – [Binary Spill Protection](https://github.com/QwenLM/qwen-code/issues/18043)  
   Fix deferred from #17875 to safeguard `web_fetch` spills from microcompaction.  

10. **#19608** – [Session Scanner Modularization](https://github.com/QwenLM/qwen-code/issues/19608)  
    Architectural overhaul proposed for native session scanning (closed after #20147 implementation).  

---

### **Key PR Progress**  
1. **#20147** – [Persistent Rust Scanner](https://github.com/QwenLM/qwen-code/pull/20147)  
   Implements multiplexed Rust workers for session scanning, reducing startup latency.  

2. **#20253** – [Workspace Lease Retries](https://github.com/QwenLM/qwen-code/pull/20253)  
   Adds retries for initial external workspace leases to mitigate provisioning timeouts.  

3. **#20310** – [NDJSON Frame Consolidation](https://github.com/QwenLM/qwen-code/pull/20310)  
   Unifies NDJSON handling across session-scan streams to reduce redundancy.  

4. **#20306** – [Message Materializer Optimization](https://github.com/QwenLM/qwen-code/pull/20306)  
   Cuts idle scans by waking materializer on local commits (100ms → 1s).  

5. **#20217** – [Usage Summary Caching](https://github.com/QwenLM/qwen-code/pull/20217)  
   Persists validated usage summaries and resumes transcript appends efficiently.  

6. **#20300** – [Artifact Download Expansion](https://github.com/QwenLM/qwen-code/pull/20300)  
   Enables downloads for managed/preview/snapshot artifacts via unified UX.  

7. **#20271** – [Autofix PR Latency Fixes](https://github.com/QwenLM/qwen-code/pull/20271)  
   Stacked PR to optimize `/autofix-pr` with composite rounds and batched rechecks.  

8. **#20302** – [Markdown Image Proxy](https://github.com/QwenLM/qwen-code/pull/20302)  
   Relays remote images through daemon to enforce same-origin security.  

9. **#20292** – [Scheduled Task Isolation](https://github.com/QwenLM/qwen-code/pull/20292)  
   Tests now isolate task retries with fresh sessions to avoid cross-contamination.  

10. **#20298** – [Web Shell UX Tweaks](https://github.com/QwenLM/qwen-code/pull/20298)  
    Improves mobile layout for PR watches and action labels.  

---

### **Feature Request Trends**  
- **Session Management**: Opt-out memory controls (#20297), checkpoint restores (#20068).  
- **Performance**: SQL trimming (#20215), Rust-native scanners (#19608).  
- **Protocol Alignment**: Unified ACP endpoints for Managed/Daemon (#19386).  
- **Security**: SSRF-safe image proxies (#20302), binary spill guards (#18043).  

---

### **Developer Pain Points**  
1. **CI Flakiness**: High-comment failures (#14724, #19676) disrupt workflows.  
2. **Session Stuck States**: Lack of recovery paths (#17383, #20195).  
3. **Scaling Issues**: SQL load (#16320) and memory leaks (#20163).  
4. **Tooling Gaps**: Missing autofix latency controls (#20271) and workspace lease retries (#20253).  

---  
*Digest generated by Qwen Code Analystbot. Suggest improvements [here](https://github.com/QwenLM/qwen-code/issues).*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*