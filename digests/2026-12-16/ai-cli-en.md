# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-15 16:13 UTC | Tools covered: 7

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

# **Cross-Tool AI CLI Ecosystem Report – 2026-12-16**  

## **1. Ecosystem Overview**  
The AI CLI tool ecosystem in late 2026 reflects maturity in automation, security hardening, and multi-agent workflows, with tools diverging in specialization. Claude Code and OpenAI Codex lead in extensibility discussions, while Gemini CLI and GitHub Copilot prioritize subagent orchestration and enterprise auth, respectively. OpenCode and Qwen Code focus on niche improvements (mobile stability, session checkpointing), whereas Pi stands out for config unification and document tooling. Community debates highlight growing pains around silent failures, context bloat, and MCP (Model Control Protocol) stability.

---

## **2. Activity Comparison**  

| Tool              | Issues    | PRs     | Discussions | Release Status       |  
|-------------------|----------|---------|-------------|----------------------|  
| **Claude Code**   | 10 Hot   | 1 PR    | N/A         | v2.1.347 (Beta)      |  
| **OpenAI Codex**  | 10 Hot   | 10 PRs  | 4 Active    | Rust v0.179.0-alpha  |  
| **Gemini CLI**    | 10 Hot   | 10 PRs  | N/A         | v0.75.0-nightly.20261215 |  
| **GitHub Copilot**| 10 Hot   | 0 PRs   | N/A         | v1.0.127 (Patch)     |  
| **OpenCode**      | 10 Hot   | 10 PRs  | N/A         | No release (Patches) |  
| **Pi**            | 10 Hot   | 10 PRs  | N/A         | No release           |  
| **Qwen Code**     | 10 Hot   | 10 PRs  | N/A         | v0.30.2 (Stable)     |  

*Note: Tools like Copilot and Claude Code rely on GitHub Issues for feedback, while Codex’s open Discussions channel enables RFC-style collaboration.*  

---

## **3. Shared Feature Directions**  
- **Multi-Device Sync**: Claude Code (#25739), Gemini CLI (#18287), Qwen Code (#20068) *(Session continuity, state portability)*  
- **Granular Permissions**: Claude Code (#103864), Copilot (#5478), Gemini CLI (#18397) *(Auth/agent controls for enterprises)*  
- **Extensibility**: Claude Code (#91870), Codex (#7355), Pi (#13176) *(Plugin ecosystems, tool isolation)*  
- **Context Optimization**: Claude Code (#116934), Gemini CLI (#19561), OpenCode (#70755) *(Token efficiency, surgical file reads)*  
- **Silent Failure Fixes**: Copilot (#5766), OpenCode (#71307), Pi (#13188) *(Agent crashes, hangs, orphaned processes)*  

---

## **4. Differentiation Analysis**  
| **Tool**         | **Focus**                | **Target Users**       | **Technical Approach**              |  
|------------------|--------------------------|------------------------|-------------------------------------|  
| **Claude Code**  | Extensibility, UX polish | Teams needing plugins  | Anthropic’s MCP-first architecture  |  
| **OpenAI Codex** | Undo/Rewind, IDE flows   | Solo devs/CI/CD        | Sandboxed Rust core for safety      |  
| **Gemini CLI**   | Subagent orchestration   | Enterprise automation  | CRLF-aware diffing, strict MCP      |  
| **GitHub Copilot**| Enterprise auth          | Microsoft ecosystem    | Tight GH integration, OAuth proxies |  
| **OpenCode**     | Mobile/TUI fixes         | CLI-first workflows    | UTF-8/CSV handling optimizations    |  
| **Pi**           | Document tooling         | Knowledge workers      | Markdown versioning, config unification |  
| **Qwen Code**    | Managed Agents           | Security-sensitive     | Goal verifiers, checkpointing       |  

---

## **5. Community Momentum & Maturity**  
- **Most Active**: OpenAI Codex (10 PRs, 4 Discussions) and Gemini CLI (10 PRs, rapid subagent patches) lead in iterative velocity.  
- **Enterprise Readiness**: GitHub Copilot (auth fixes) and Qwen Code (CI/CD hardening) focus on stability.  
- **High-Impact Debates**: Claude Code’s extensibility (#91870) and Codex’s `/undo` (#9203) show strong community shaping.  
- **Niche Polish**: OpenCode (mobile SSL fixes) and Pi (Windows cleanup) address edge cases for specialized users.  

---

## **6. Trend Signals**  
1. **Shift to Agentic Workflows**: Multi-agent collaboration (Gemini CLI #17758) and approval modes (Qwen Code #20341) dominate roadmaps.  
2. **Security Overhead**: Entra ID auth (Copilot #5611), PAT isolation (Qwen #19346), and sandbox denial fixes (Codex #68225) reflect compliance pressures.  
3. **Cost Transparency**: Context bloat regressions (Claude #116934) and telemetry (OpenCode #71264) signal demand for efficiency tooling.  
4. **Desktop/Mobile Parity**: Android leaks (Codex #56860) and Termux support (OpenCode #47612) reveal gaps in cross-platform UX.  

**Recommendations**: Teams prioritizing extensibility should track Claude Code’s plugin system, while enterprises eye Gemini CLI’s subagent controls. OpenAI Codex remains the safest bet for solo devs needing IDE integration.  

---  
*Data sourced from GitHub activity on 2026-12-16. Analysis includes all linked issues/PRs.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### **Claude Code Skills Community Highlights (2026-12-16)**  

#### **1. Top Skills Ranking (Most-Discussed PRs)**  
- **[#1742: MCP Builder Fix](https://github.com/anthropics/skills/pull/1742)**  
  **Functionality:** Updates `mcp-builder` to support `mcp>=2.0.0`'s renamed `streamable_http_client` and custom header handling.  
  **Discussion:** Fixes critical backward compatibility (#1668). **Status:** OPEN.  

- **[#1298: Skill-Creator Trigger Eval Fix](https://github.com/anthropics/skills/pull/1298)**  
  **Functionality:** Isolates trigger evaluations to prevent false misses, especially on Windows/runtime failures.  
  **Discussion:** Addresses race conditions in parallel testing. **Status:** OPEN.  

- **[#1245: Notion Spec & Resume Auditor](https://github.com/anthropics/skills/pull/1245)**  
  **Functionality:** Two skills: (1) Converts Notion specs into actionable tasks, (2) Quantitative resume analysis.  
  **Discussion:** Praised for bridging product/implementation gaps. **Status:** OPEN.  

- **[#525: Pyxel Retro Game Dev](https://github.com/anthropics/skills/pull/525)**  
  **Functionality:** Adds Pyxel support for 2D game development (pixel art, sprites, sound).  
  **Discussion:** Longstanding community request (open since March 2026). **Status:** OPEN.  

- **[#1771: ProofCore Contract Auditor](https://github.com/anthropics/skills/pull/1771)**  
  **Functionality:** Solidity/Rust smart contract static analysis with blockchain-anchored audit proofs.  
  **Discussion:** Web3-focused; potential security integration. **Status:** OPEN.  

- **[#1703: MD-to-Video/Audio](https://github.com/anthropics/skills/pull/1703)**  
  **Functionality:** Converts Markdown to MP4 videos with AI voiceovers via Marp.  
  **Discussion:** Zero-cost multimedia workflow. **Status:** OPEN.  

---

#### **2. Community Demand Trends (From Issues)**  
- **Security & Trust:** [#492](https://github.com/anthropics/skills/issues/492) calls for namespace separation to prevent impersonation risks.  
- **Org-Wide Sharing:** [#228](https://github.com/anthropics/skills/issues/228) requests built-in enterprise skill sharing (8 👍).  
- **Quality Assurance:** [#1385](https://github.com/anthropics/skills/issues/1385) proposes a 3-stage "Reasoning Quality Gate" pipeline.  
- **Email Flexibility:** [#1143](https://github.com/anthropics/skills/issues/1143) highlights demand for email updates (22 👍).  

---

#### **3. High-Potential Pending Skills**  
- **[#2019: XLSX External Link Fix](https://github.com/anthropics/skills/pull/2019)** – Resolves false negatives in workbook links (merged soon?).  
- **[#2108: Doc Skill Sync Clarity](https://github.com/anthropics/skills/pull/2108)** – Documents snapshot/sync relationships.  
- **[#1975/1976: Web Testing Fixes](https://github.com/anthropics/skills/pull/1975)** – Security and UI detection patches.  

---

#### **4. Skills Ecosystem Insight**  
**Concentrated Demand:** *Security hardening and workflow automation dominate, with strong interest in Web3 integrations (e.g., smart contracts) and cross-platform usability fixes (Windows/Linux).*

---

# **Claude Code Community Digest – 2026-12-16**  

---

## **1. Today's Highlights**  
Claude Code v2.1.347 introduces `/eval-builder` (beta) for retrospective code review testing and improves action-blocking UX with user-initiated overrides. The community continues debating extensibility (#91870), multi-device workflows (#25739), and AI-assisted GitHub automation (#117545). A regression in VS Code tool efficiency (#116934) sparks immediate attention due to inflated context costs.  

---

## **2. Releases**  
- **[v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)** (2026-12-15):  
  - **Beta**: `/eval-builder` for testing past pull requests with `REVIEW.md` adjustments (paid plans).  
  - **UX**: Added prompts to override auto-mode blocks (e.g., `ctrl+x` for terminal commands).  

---

## **3. Hot Issues**  

### **Extensibility & Core Features**  
1. **[#91870](https://github.com/anthropics/claude-code/issues/91870)** – **Mods: Make Claude 10x more extensible**  
   - *Why it matters*: Aims to transform Claude into a plugin-first platform, with active community feedback shaping development.  
   - *Reaction*: 290+ comments; praised for potential but criticized for slow rollout.  

2. **[#18435](https://github.com/anthropics/claude-code/issues/18435)** – **Multi-account switching in Desktop**  
   - *Why it matters*: Critical for developers managing org/personal projects.  
   - *Reaction*: Top-voted (1.2k 👍); marked "planned" but no ETA.  

### **Performance & Cost**  
3. **[#116934](https://github.com/anthropics/claude-code/issues/116934)** – **VS Code tool results 3–7× larger**  
   - *Why it matters*: Regressive context bloat severely impacts long sessions. Hack: Downgrade to 2.1.339.  

4. **[#114063](https://github.com/anthropics/claude-code/issues/114063)** – **Status line miscalculates context usage**  
   - *Why it matters*: Misleads users about true model capacity vs. auto-compaction limits.  

### **Platform & Workflow**  
5. **[#25739](https://github.com/anthropics/claude-code/issues/25739)** – **Portable project memory across devices**  
   - *Why it matters*: Essential for multi-machine devs (e.g., Home/Office setups).  

6. **[#117546](https://github.com/anthropics/claude-code/issues/117546)** – **Threads die silently on sleep**  
   - *Why it matters*: Breaks trust in agentic workflows; no recovery mechanism.  

### **Security & Permissions**  
7. **[#103864](https://github.com/anthropics/claude-code/issues/103864)** – **"Trusted devices" blocks agents silently**  
   - *Why it matters*: Security feature disrupts automation without override options.  

### **Bugs & Regressions**  
8. **[#85020](https://github.com/anthropics/claude-code/issues/85020)** – **Self-hosted MCP tools blocked**  
   - *Why it matters*: Breaks custom toolchains; regression since August 2026.  

9. **[#116663](https://github.com/anthropics/claude-code/issues/116663)** – **Android Cowork tasks open in browser**  
   - *Why it matters*: UX friction after app redesign; affects team workflows.  

10. **[#117545](https://github.com/anthropics/claude-code/issues/117545)** – **Safety filter blocks Dependabot commands**  
   - *Why it matters*: Hinders CI/CD automation despite user intent.  

---

## **4. Key PR Progress**  
*(Only 1 PR updated today; fewer than 10 exist.)*  

1. **[#27717](https://github.com/anthropics/claude-code/pull/27717)** – **Docs: Add missing frontmatter fields**  
   - Fixes discrepancies in plugin-dev reference vs. official skills docs.  

---

## **6. Feature Request Trends**  
- **Multi-device sync** (#25739, #117546): Demand for seamless project memory/state portability.  
- **Extensibility** (#91870, #95456): Plugin/mod support dominates roadmap discussions.  
- **Granular permissions** (#103864, #117549): Need for agent/workflow-specific controls.  
- **Context management** (#114063, #116934): Transparency and efficiency tools.  

---

## **7. Developer Pain Points**  
- **Silent failures**: Agent crashes (#117546), permission blocks (#103864), and regressions (#85020) lack visibility.  
- **Context inefficiency**: Tools bloating context (#116934) or misreporting usage (#114063).  
- **Mobile/Desktop parity**: Android quirks (#116663) and deep-link bugs (#117544).  

---  

**Digest End** // [Full GitHub Activity](https://github.com/anthropics/claude-code)  
*Style: Concise, technical, and link-focused for developer workflows.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**OpenAI Codex Community Digest – 2026-12-16**  

---

### 1. **Today's Highlights**  
- Rust releases (v0.179.0-alpha series) address sandbox and performance issues, while high-comment issues like [#9203](https://github.com/openai/codex/issues/9203) (undo feature) and [#64618](https://github.com/openai/codex/issues/64618) (Windows capacity errors) dominate developer concerns.  
- Guardian v2 async scoring ([PR #68246](https://github.com/openai/codex/pull/68246)) and sandbox denial fixes ([PR #68225](https://github.com/openai/codex/pull/68225)) highlight backend improvements.  

---

### 2. **Releases**  
- **rust-v0.179.0-alpha.3/2**: Focuses on sandbox stability and Windows token handling (no detailed changelogs).  
- **rust-v0.178.0-alpha.7/6/5.x**: Patch releases address command execution timing and filesystem deny-rule issues ([Issue #33349](https://github.com/openai/codex/issues/33349)).  

---

### 3. **Hot Issues**  
| Issue | Description | Community Reaction |  
|-------|-------------|---------------------|  
| [#9203](https://github.com/openai/codex/issues/9203) | Request for `/undo` to recover untracked file changes. | 511 👍, 107 comments; devs call it "essential for Git workflow safety." |  
| [#64618](https://github.com/openai/codex/issues/64618) | Windows quota errors despite available capacity. | Frustration over unreliability; 92 comments but 0 👍 (flagged as critical). |  
| [#2998](https://github.com/openai/codex/issues/2998) | IDE-integrated diff/approval flow. | 247 👍; seen as a productivity multiplier. |  
| [#11626](https://github.com/openai/codex/issues/11626) | `/rewind` to revert chat + code edits. | 236 👍; "could prevent costly mistakes." |  
| [#68250](https://github.com/openai/codex/issues/68250) | False security blocks on defensive code. | Recent surge in safety-filter complaints. |  
| [#67681](https://github.com/openai/codex/issues/67681) | Server overloads despite usage allowances. | Plus users report unusable CLI delays. |  
| [#68241](https://github.com/openai/codex/issues/68241) | All models show "at capacity" errors. | Suspected backend routing issue. |  
| [#56860](https://github.com/openai/codex/issues/56860) | Linux desktop app leaks 24.6 GB staging dirs. | "Resource hog" complaints. |  
| [#27077](https://github.com/openai/codex/issues/27077) | Pro model access in Codex. | Recurring demand (2+ years open). |  
| [#33349](https://github.com/openai/codex/issues/33349) | Sandbox denies exit after filesystem rules. | 4 👍; blocks workflow escalation.  

---

### 4. **Key PR Progress**  
1. **[PR #68246](https://github.com/openai/codex/pull/68246)**: Guardian v2 async budgeting now inherits sync limits by default.  
2. **[PR #68225](https://github.com/openai/codex/pull/68225)**: Direct sandbox violation logging from denials.  
3. **[PR #68109](https://github.com/openai/codex/pull/68109)**: Queues remote Guardian reviews to reduce latency.  
4. **[PR #68111](https://github.com/openai/codex/pull/68111)**: Fixes subagent media path resolution.  
5. **[PR #68098](https://github.com/openai/codex/pull/68098)**: Reuses MCP tool catalogs across turns.  
6. **[PR #68238](https://github.com/openai/codex/pull/68238)**: Optimizes realtime handoff cleanup (O(n²)→O(n)).  
7. **[PR #68232](https://github.com/openai/codex/pull/68232)**: Enforces Guardian input limits strictly.  
8. **[PR #68119](https://github.com/openai/codex/pull/68119)**: Preserves `--approve-for-me` flag on Esc.  
9. **[PR #68097](https://github.com/openai/codex/pull/68097)**: Ties Linux proxy to policy sessions.  
10. **[PR #30871](https://github.com/openai/codex/pull/30871)**: Collapses plugin requests for efficiency.  

---

### 5. **Hot Discussions**  
**Ideas**  
- [#7355](https://github.com/openai/codex/discussions/7355): "Plan/Spec Mode" design feedback – 42 👍.  
- [#68090](https://github.com/openai/codex/discussions/68090): Backlash against merged ChatGPT/Codex quotas.  

**Q&A**  
- [#66591](https://github.com/openai/codex/discussions/66591): Building hybrid Claude-Codex teams.  

**Show and Tell**  
- [#68209](https://github.com/openai/codex/discussions/68209): SeedTopic MCP server with native Codex config.  
- [#68223](https://github.com/openai/codex/discussions/68223): Codex repo evolution visualized.  

---

### 6. **Feature Request Trends**  
- **Undo/Rewind**: High demand for session recovery (#9203, #11626).  
- **IDE Integration**: Native diff/approval flows (#2998).  
- **Capacity Transparency**: Clearer quota metrics (#64618, #68137).  

---

### 7. **Developer Pain Points**  
- **Unreliable Capacity**: Persistent "at capacity" errors despite available quota.  
- **Sandbox Overblocking**: False positives disrupt workflows (#68250, #33349).  
- **Resource Leaks**: Disk/memory issues on Linux (#56860, #67805).  

---  
**Digest End** – For real-time updates, monitor [openai/codex](https://github.com/openai/codex).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest - 2026-12-16

## 1. Today's Highlights
Security and stability dominate today's updates, with critical fixes for MCP tool discovery timeouts (#30835) and YOLO mode regressions (#30552). Subagent infrastructure sees multiple quality-of-life improvements, including CRLF preservation (#30847) and session artifact recovery (#30840). The community continues to push for smarter subagent collaboration and deeper system integration.

## 2. Releases
- **v0.75.0-nightly.20261215**: 
  - Fixed background process exit code display (#30802)
  - Enhanced base64/command path validation (#30836)
- **v0.74.0-preview.1**: 
  - Patched cherry-pick from v0.74.0-preview.0 (#30836)
  - **[Full Changelog](https://github.com/google-gemini/gemini-cli)**

## 3. Hot Issues

| Issue | Description | Community Impact |
|-------|-------------|------------------|
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | Zero-Dependency OS Sandboxing | High demand for safer bash utilization (9 comments) |
| [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) | Generalist Agent Hanging | Critical UX blocker (8 👍, 8 comments) |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Subagent Underutilization | Core functionality concern (7 comments) |
| [#17602](https://github.com/google-gemini/gemini-cli/issues/17602) | A2A Machine Auth | Enterprise feature gap |
| [#18836](https://github.com/google-gemini/gemini-cli/issues/18836) | File-Based Task Tracking | Replaces fragile in-context tracking |
| [#17760](https://github.com/google-gemini/gemini-cli/issues/17760) | Subagent Configurability | Framework flexibility needs |
| [#17758](https://github.com/google-gemini/gemini-cli/issues/17758) | Subagent Persistence | Session continuity requests |
| [#21432](https://github.com/google-gemini/gemini-cli/issues/21432) | Agent Self-Awareness | UX polish opportunity |
| [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) | Tactful File Extraction | Context optimization need |
| [#18287](https://github.com/google-gemini/gemini-cli/issues/18287) | Subagent Collaboration | Parallel execution blocker |

## 4. Key PR Progress

| PR | Impact Area | Description |
|----|-------------|-------------|
| [#30835](https://github.com/google-gemini/gemini-cli/pull/30835) | MCP Stability | Fixes 10-min discovery hangs |
| [#30841](https://github.com/google-gemini/gemini-cli/pull/30841) | Security | Eliminates false untrusted flags |
| [#30847](https://github.com/google-gemini/gemini-cli/pull/30847) | File Handling | Preserves CRLF in diffs |
| [#30840](https://github.com/google-gemini/gemini-cli/pull/30840) | Session Recovery | Restores resume artifacts |
| [#30597](https://github.com/google-gemini/gemini-cli/pull/30597) | Memory | Optimizes context collapsing |
| [#30844](https://github.com/google-gemini/gemini-cli/pull/30844) | Telemetry | Fixes shared value serialization |
| [#30833](https://github.com/google-gemini/gemini-cli/pull/30833) | Shell | Maintains login environments |
| [#30711](https://github.com/google-gemini/gemini-cli/pull/30711) | Security | Hardens credential provider |
| [#30551](https://github.com/google-gemini/gemini-cli/pull/30551) | JSON | Fixes circular references |
| [#30554](https://github.com/google-gemini/gemini-cli/pull/30554) | MCP | Preserves structured content |

## 5. Feature Request Trends
1. **Subagent Orchestration**: Parallel execution (#17120), shared memory (#18287), discovery (.json)
2. **Security Granularity**: Workspace-specific policies (#18397), deep validation (#21418)
3. **Context Optimization**: Surgical file reads (#19561), smarter trimming (#21420)
4. **System Integration**: Bash sandboxing (#19873), machine auth (#17602)
5. **UX Polish**: Self-execution awareness (#21432), persistent tracking (#18836)

## 6. Developer Pain Points
- **Subagent Reliability**: Hanging (#21409), underutilization (#21968)
- **Context Limits**: Token bloat from files (#19561)
- **Session Continuity**: Lost artifacts (#30840), incomplete persistence (#17758)
- **Enterprise Needs**: Machine auth (#17602), policy management (#18397)
- **Diagnostic Gaps**: Debugging subagent failures (#30736)

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI Community Digest (2026-12-16)  

---

#### **Today's Highlights**  
The latest patch releases (v1.0.127 series) address critical issues like context usage inflation and MCP policy reconciliation. Authentication frustrations dominate open issues, with Microsoft Entra sign-in bugs and OAuth edge cases surfacing across platforms. The first reports of GPT-6.3 Astra integration are emerging for eligible users.  

---

#### **Releases**  
**v1.0.127 (2026-12-15)**  
- Fixed inflated context estimates after GPT-hosted tool searches ([fix](github/copilot-cli)).  
- Preserved project IDs in `--host-environment` restarts.  
- Resolved .NET SourceLink compatibility in sandboxed shells.  

**Hotfixes**:  
- v1.0.127-1: Fixed queued prompts stalling during MCP policy refreshes.  
- v1.0.127-0: Updated time zone rules for quota displays in affected regions.  

---

#### **Hot Issues**  
1. **#5611**: [OSX Microsoft Entra sign-in ignores input](github/copilot-cli Issue #5611)  
   - *Why it matters*: Blocks enterprise auth on macOS; 16+ comments suggest widespread impact.  

2. **#5478**: [Cortex XDR kills shells spawning Git](github/copilot-cli Issue #5478)  
   - *Why it matters*: Security tools falsely flag Copilot as malicious, disrupting workflows.  

3. **#5473**: [Windows Credential Manager exhaustion](github/copilot-cli Issue #5473)  
   - *Why it matters*: Stale credentials break system-wide auth; critical for Windows CI/CD.  

4. **#5766**: [Auto/Fusion sessions fail on retired GPT-5.5 fallback](github/copilot-cli Issue #5766)  
   - *Why it matters*: Free-tier users hit dead ends; suggests model routing bug.  

5. **#5676**: [OAuth redirect paths for dynamic clients](github/copilot-cli Issue #5676)  
   - *Why it matters*: Blocks MCP server integrations with strict auth providers.  

6. **#5069**: [MCP tool false-negatives](github/copilot-cli Issue #5069)  
   - *Why it matters*: Silent failures mislead users about tool availability.  

7. **#5761**: [Remote control drops after token refresh](github/copilot-cli Issue #5761)  
   - *Why it matters*: Breaks persistent remote sessions for enterprise users.  

8. **#5655**: [Inconsistent MCP tool naming across hooks](github/copilot-cli Issue #5655)  
   - *Why it matters*: Plugin developers can’t reliably match tools.  

9. **#5758**: [Windows AHP session conflicts](github/copilot-cli Issue #5758)  
   - *Why it matters*: Prevents multi-process operation on shared envs.  

10. **#5767**: [deepseek-flash-v4.1 API 400 error](github/copilot-cli Issue #5767)  
    - *Why it matters*: New model integration hiccups surface compatibility gaps.  

---  

#### **Key PR Progress**  
*No PRs updated in the last 24h.*  

---  

#### **Feature Request Trends**  
1. **Auth Flexibility**: Custom OAuth paths (#5676), credential cleanup (#5473).  
2. **Tooling Reliability**: MCP false-negative fixes (#5069), WebMCP adoption (#5765).  
3. **Session Management**: Archived chat restoration (#5482), multi-process support (#5758).  

#### **Developer Pain Points**  
- **Enterprise Auth Chaos**: Entra ID (#5611), OAuth gateways (#5674), token refresh (#5761).  
- **MCP Fragility**: Tool naming (#5655), delayed registration (#5069), policy races (#5750).  
- **Cross-Platform Hurdles**: Windows credential leaks (#5473), macOS input bugs (#5611).  

---  
*Digest generated from [github.com/github/copilot-cli](https://github.com/github/copilot-cli).*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

## OpenCode Community Digest – 2026-12-16  

### **Today's Highlights**  
The community saw active debugging around TUI rendering regressions (#71332, #62127) and desktop UX polish (#71354, #71307). DeepSeak cache parity and telemetry improvements (#71264) emerged as a key PR, while UTF-8 handling in HTML/CSV previews (#71365, #70906) drew contributor fixes.  

### **Releases**  
No new releases in the last 24 hours.  

### **Hot Issues**  
1. **TUI Modal Scrim Opacity Regression** ([#54420](https://github.com/anomalyco/opencode/issue/54420)) – Transparent themes broken by opaque black fills. Community seeks theme token fixes.  
2. **Android SSL Handshake Failures** ([#71113](https://github.com/anomalyco/opencode/issue/71113)) – Critical mobile blocker for Android users pairing via OpenTunnel.  
3. **Agent Switching Overwrites Models** ([#71337](https://github.com/anomalyco/opencode/issue/71337)) – Session models overwritten by global state; flagged as a v2 regression.  
4. **Termux/Android NPM Support** ([#47612](https://github.com/anomalyco/opencode/issue/47612)) – Long-standing request for official Android support in v2 CLI.  
5. **Desktop Tab Zombies** ([#71307](https://github.com/anomalyco/opencode/issue/71307)) – Deleted sessions leave "Unknown Session" tabs stuck permanently.  
6. **Free Tier Limit Bugs** ([#71353](https://github.com/anomalyco/opencode/issue/71353)) – Users report erroneous limit exhaustion messages (Russian locale).  
7. **WS Fallback Missing for Rate Limits** ([#69151](https://github.com/anomalyco/opencode/issue/69151)) – Providers rejecting WS connections lack HTTP fallback.  
8. **Skill Mentions Broken in TUI** ([#71327](https://github.com/anomalyco/opencode/issue/71327)) – Manual `@skill-id` typing fails to attach skills.  
9. **Accent-Insensitive Search** ([#71358](https://github.com/anomalyco/opencode/issue/71358)) – PT-BR users can’t search "configuracoes" (no accents).  
10. **HTTP 403 on ChatGPT Auth** ([#69700](https://github.com/anomalyco/opencode/issue/69700)) – Windows users blocked from OpenAI auth.  

### **Key PR Progress**  
1. **DeepSeek Cache Parity** ([#71264](https://github.com/anomalyco/opencode/pull/71264)) – Adds SSE streaming and live cost telemetry.  
2. **UTF-8 HTML Preview Fix** ([#71365](https://github.com/anomalyco/opencode/pull/71365)) – Resolves infinite loading for multi-byte characters.  
3. **Accent-Folded Search** ([#71363](https://github.com/anomalyco/opencode/pull/71363)) – Normalizes query matching for non-ASCII input.  
4. **Narrow Window Dragging** ([#71359](https://github.com/anomalyco/opencode/pull/71359)) – Restores macOS drag on title pill.  
5. **CR-Only CSV Support** ([#70906](https://github.com/anomalyco/opencode/pull/70906)) – Fixes parsing for legacy line endings.  
6. **Worktree Registry Sync** ([#71322](https://github.com/anomalyco/opencode/pull/71322)) – Aligns Git worktree listings with internal state.  
7. **Compaction Token Budgets** ([#70755](https://github.com/anomalyco/opencode/pull/70755)) – Scales trimming by provider token counts.  
8. **Nushell Env Loading** ([#70756](https://github.com/anomalyco/opencode/pull/70756)) – Fixes shell environment inheritance.  
9. **Markdown Session Links** ([#71368](https://github.com/anomalyco/opencode/pull/71368)) – Makes agent-generated links clickable in Rune.  
10. **Galician Localization** ([#66581](https://github.com/anomalyco/opencode/pull/66581)) – Adds `gl-ES` translation support.  

### **Feature Request Trends**  
- **Mobile Stability**: Android-specific fixes (SSL, Termux) dominate asks.  
- **Desktop UX**: Pointer cursors (#70603), confirmation dialogs (#70365), and image-paste tweaks (#70372).  
- **Theming**: Requests for inline code backgrounds (#71366) and TUI transparency fixes.  
- **Self-Hosting**: Docker images (#19474) remain sought-after.  

### **Developer Pain Points**  
- **State Persistence**: Session/model leaks across tabs (#54375, #71337) and zombie UI elements (#71307).  
- **Encoding Handling**: UTF-8 edge cases in HTML/CSV previews (#71357, #70906).  
- **Provider Fallbacks**: Lack of HTTP retries for rate-limited WS connections (#69151).  
- **Auth Flakiness**: Windows OAuth (#69700) and clock-skew lockouts (#71313).  

---  
*Digest generated from [anomalyco/opencode](https://github.com/anomalyco/opencode) data.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest – 2026-12-16  

## 1. Today's Highlights  
- **Config migration** dominates activity with PRs [#13205](https://github.com/earendil-works/pi/pull/13205) and [#13160](https://github.com/earendil-works/pi/pull/13160) moving Pi’s config to `~/.config/pi/server/<name>`.  
- **Markdown document tools** see major development ([#13191](https://github.com/earendil-works/pi/pull/13191), [#13196](https://github.com/earendil-works/pi/pull/13196)), enabling agents to edit and version-controlled documents.  
- Persistent **Windows process cleanup** ([#13170](https://github.com/earendil-works/pi/pull/13170)) and **compaction race conditions** ([#13188](https://github.com/earendil-works/pi/issues/13188)) emerge as critical stability concerns.  

## 2. Releases  
*No releases in the last 24 hours.*  

## 3. Hot Issues  
1. **[#9656](https://github.com/earendil-works/pi/issues/9656)** Mouse scroll misbehavior in Zellij on Windows draws user frustration (16 comments, 👍7).  
2. **[#8810](https://github.com/earendil-works/pi/issues/8810)** Extension-registered providers intermittently ignore defaults, causing model-switching chaos (16 comments).  
3. **[#10162](https://github.com/earendil-works/pi/issues/10162)** Image-heavy agent tasks crash due to unbounded memory usage (13 comments).  
4. **[#10928](https://github.com/earendil-works/pi/issues/10928)** `final-settlement` hooks miss cancellation signals, blocking session aborts (7 comments).  
5. **[#13176](https://github.com/earendil-works/pi/issues/13176)** Late tool registration reactivates deselected tools, breaking isolation (3 comments).  
6. **[#13181](https://github.com/earendil-works/pi/issues/13181)** Ctrl+V pastes multi-line text raw instead of as compact markers (2 comments).  
7. **[#13184](https://github.com/earendil-works/pi/issues/13184)** Orphaned compaction tasks linger after session aborts (2 comments).  
8. **[#13189](https://github.com/earendil-works/pi/issues/13189)** Inline mode fails to relayout widened transcripts (2 comments).  
9. **[#13185](https://github.com/earendil-works/pi/issues/13185)** Anthropic/Bedrock adapters skip `clampThinkingLevel` (1 comment).  
10. **[#13178](https://github.com/earendil-works/pi/issues/13178)** OpenAI error codes dropped, masking billing issues (2 comments).  

## 4. Key PR Progress  
1. **[#13209](https://github.com/earendil-works/pi/pull/13209)** Finalizes markdown docs with review fixes (Opus 5.5/GPT 6.3).  
2. **[#13205](https://github.com/earendil-works/pi/pull/13205)** Unifies Windows/macOS config paths to `~/.config/pi`.  
3. **[#13191](https://github.com/earendil-works/pi/pull/13191)** Introduces versioned markdown document storage.  
4. **[#13196](https://github.com/earendil-works/pi/pull/13196)** Adds agent tools for document editing/mention tracking.  
5. **[#13177](https://github.com/earendil-works/pi/pull/13177)** Caches extensions per-workspace with LRU eviction.  
6. **[#13170](https://github.com/earendil-works/pi/pull/13170)** Forces WinGet child processes into job objects for cleanup.  
7. **[#13136](https://github.com/earendil-works/pi/pull/13136)** Restores vault keys via recovery key during migration.  
8. **[#13155](https://github.com/earendil-works/pi/pull/13155)** Embeds HTML pages in transcripts as interactive cards.  
9. **[#13207](https://github.com/earendil-works/pi/pull/13207)** Adds `glm-5.4` and `deepseek-v4.1-flash-1214` to Qwen allowlist.  
10. **[#13193](https://github.com/earendil-works/pi/pull/13193)** Fixes flaky macOS directory-watcher tests.  

## 5. Hot Discussions  
*No discussions updated in the last 24 hours.*  

## 6. Feature Request Trends  
- **UI Customization**: Requests for message padding ([#6757](https://github.com/earendil-works/pi/issues/6757)) and footer hooks ([#13182](https://github.com/earendil-works/pi/issues/13182)).  
- **Tooling Isolation**: Demand for stricter tool lifecycle control ([#13176](https://github.com/earendil-works/pi/issues/13176)).  
- **Compaction Control**: Granular settings for auto-compaction thresholds ([#13183](https://github.com/earendil-works/pi/issues/13183)).  

## 7. Developer Pain Points  
- **Windows Reliability**: Multiplexer integration bugs ([#9656](https://github.com/earendil-works/pi/issues/9656)) and orphaned processes ([#9129](https://github.com/earendil-works/pi/issues/9129)).  
- **Extension UX**: Factory caching ([#13179](https://github.com/earendil-works/pi/issues/13179)) and late-registration side effects.  
- **Concurrency Risks**: Compaction races ([#7738](https://github.com/earendil-works/pi/issues/7738)) and prompt-cache misses ([#13190](https://github.com/earendil-works/pi/issues/13190)).  

---  
*Digest powered by Pi Agent Core – [Contribute on GitHub](https://github.com/earendil-works/pi).*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# **Qwen Code Community Digest – 2026-12-16**  
*A technical snapshot of the latest developments in AI developer tools.*  

---

## **1. Today's Highlights**  
- **Goal verifier feedback retention** ([#20597](https://github.com/QwenLM/qwen-code/pull/20597)) ensures rejected completions retain their rejection reasons, improving debugging.  
- **Care Mode preset** introduces high-contrast colors for accessibility, while **Managed Agent approval** modes are now consistent across workflows ([#20341](https://github.com/QwenLM/qwen-code/pull/20341)).  
- **Web Shell model-switching** gains prominence with PRs enabling on-the-fly model changes for retries and continuations ([#20713](https://github.com/QwenLM/qwen-code/pull/20713)).  

---

## **2. Releases**  
- **v0.30.2** ([Release Notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2)): Fixes CLI bundling issues and stabilizes Managed Agent session handling.  
- **Desktop v0.30.1** ([Release](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.1)): Aligns approval modes and adds debug logging for session creation failures.  
- **TypeScript SDK v0.1.54**: Bundles CLI v0.30.2, ensuring compatibility with latest agent features.  

---

## **3. Hot Issues**  
| Issue | Description | Impact |  
|-------|-------------|--------|  
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **Main CI fails on Managed Agent gate** – No tests identified after months of debugging. | Blocks critical PR merges; community frustrated by stalemate. |  
| [#20068](https://github.com/QwenLM/qwen-code/issues/20068) | **Design checkpoint-based session restore** – Aims to reduce cold-start latency for hosted sessions. | High interest for scalability; design phase underway. |  
| [#19346](https://github.com/QwenLM/qwen-code/issues/19346) | **CI/CD credential isolation** – Security overhaul for bot workflows. | Critical for enterprise adoption; Batch 3 in progress. |  
| [#17832](https://github.com/QwenLM/qwen-code/issues/17832) | **MCP servers falsely reported as failed** – Tools arriving late are ignored. | Disrupts plugin workflows; labeled "ready-for-human." |  
| [#20541](https://github.com/QwenLM/qwen-code/issues/20541) | **ACP shared loop blocks background tasks** – Goal activation breaks scheduled tasks. | Urgent fix required for automation reliability. |  
| [#20772](https://github.com/QwenLM/qwen-code/issues/20772) | **OpenTUI invisibly renders bold/italic text** – Light theme usability regression. | UI polish needed; community workaround suggested. |  
| [#20646](https://github.com/QwenLM/qwen-code/issues/20646) | **Untyped 500 error when worktree is deleted** – Restore path lacks classification. | Poor UX for Git-heavy workflows; fix merged. |  
| [#20563](https://github.com/QwenLM/qwen-code/issues/20563) | **Bot credential isolation (Batch 3)** – Extends PAT protections. | Key security milestone. |  
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | **Refactor `qwen serve` into standalone package** – Reduces CLI coupling. | Long-term maintainability win; in progress. |  
| [#13967](https://github.com/QwenLM/qwen-code/issues/13967) | **VS Code UI localization** – Leverage CLI locale packs. | Low-priority but popular i18n request. |  

---

## **4. Key PR Progress**  
| PR | Change | Impact |  
|----|--------|--------|  
| [#20713](https://github.com/QwenLM/qwen-code/pull/20713) | **Web Shell model-switching for retries** | Reduces friction in debugging model-specific failures. |  
| [#20809](https://github.com/QwenLM/qwen-code/pull/20809) | **Native JSONL persistence for remote agent turns** | Enables multi-tenant orchestration without hacks. |  
| [#20553](https://github.com/QwenLM/qwen-code/pull/20553) | **Visual feedback for context compression** | Improves UX for long-context workflows. |  
| [#20257](https://github.com/QwenLM/qwen-code/pull/20257) | **Dynamic workspace management in CLI/Web Shell** | Adds runtime workspace removal and clearer disabled-state UI. |  
| [#20805](https://github.com/QwenLM/qwen-code/pull/20805) | **CI signal filtering for PR reviews** | Reduces noise in automated review threads. |  
| [#20798](https://github.com/QwenLM/qwen-code/pull/20798) | **Optimize OSS uploads for releases** | Addresses timeout flakiness in CI/CD. |  
| [#19589](https://github.com/QwenLM/qwen-code/pull/19589) | **Opt-in delta normalization for streaming** | Fixes compatibility with non-OpenAI providers. |  
| [#18199](https://github.com/QwenLM/qwen-code/pull/18199) | **Cross-workspace file link resolution** | Prevents broken references in multi-folder projects. |  
| [#20817](https://github.com/QwenLM/qwen-code/pull/20817) | **On-demand chat recap** | Summarizes session state without model calls. |  
| [#20280](https://github.com/QwenLM/qwen-code/pull/20280) | **PR comment previews in Web Shell** | Accelerates GitHub triage. |  

---

## **6. Feature Request Trends**  
1. **Session checkpointing** (#20068, #20297) – For faster restores and memory control.  
2. **Security hardening** (#19346, #20563) – Credential isolation and PAT replacements.  
3. **Toolchain flexibility** (#19476, #19589) – Decoupling components and provider compatibility.  
4. **Localization** (#13967) – VS Code and CLI parity.  

---

## **7. Developer Pain Points**  
- **CI instability** (#14724, #20613) – Flaky tests block merges.  
- **Managed Agent UX** (#17832, #20541) – False failures and blocked tasks disrupt workflows.  
- **Light theme bugs** (#20772) – Degraded readability in OpenTUI.  
- **Workspace management** (#20257) – Static workspaces frustrate dynamic project needs.  

---  
*Digest generated from GitHub activity on 2026-12-16. For live updates, watch the [Qwen Code repo](https://github.com/QwenLM/qwen-code).*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*