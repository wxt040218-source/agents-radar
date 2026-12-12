# AI CLI Tools Community Digest 2026-12-12

> Generated: 2026-12-12 11:58 UTC | Tools covered: 7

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

### **Cross-Platform AI CLI Tools Comparison Report (2026-12-12)**  

---

#### **1. Ecosystem Overview**  
The AI CLI ecosystem is rapidly evolving, with tools prioritizing **agent collaboration**, **cost optimization**, and **session continuity**. Claude Code and OpenAI Codex lead in enterprise-scale features (e.g., team workflows, model routing), while Gemini CLI and Qwen Code focus on **security hardening** and **subagent reliability**. Open-source projects like OpenCode and Pi emphasize **customization** (e.g., local model support, Rust-based CLI), whereas GitHub Copilot CLI targets **IDE parity** for enterprise DevOps.  

---

#### **2. Activity Comparison**  
| Tool               | Issues Count (Hot) | PR Count (Active) | Discussions | Release Status       |  
|--------------------|--------------------|-------------------|-------------|----------------------|  
| Claude Code        | 5+ (#114233, #11455) | N/A               | N/A         | v2.1.346 (macOS fix) |  
| OpenAI Codex       | 10+ (#66603, #25319)| 10+ (#67380)      | 4+          | rust-v0.177.3        |  
| Gemini CLI         | 10+ (#22323, #22672)| 10+ (#30777)      | N/A         | v0.75.0-nightly      |  
| GitHub Copilot CLI | 10+ (#5611, #5750) | 1 (#5684)         | N/A         | v1.0.126-2           |  
| OpenCode           | 10+ (#52266, #36347)| 10+ (#70381)      | N/A         | cli-rs-v0.1.0-preview.6 |  
| Pi                 | 10+ (#13002, #12547)| 10+ (#13040)      | 2+          | v1.10.0 (GPT-6.3)    |  
| Qwen Code          | 10+ (#14724, #20115)| 10+ (#20132)      | N/A         | v0.29.10             |  

*Note: Claude Code, Gemini CLI, and OpenCode use GitHub Issues/PRs exclusively; OpenAI Codex and Pi leverage Discussions for ideation.*  

---

#### **3. Shared Feature Directions**  
- **Session Continuity**: Handoff between devices (#11455 – Claude Code, #13617 – Qwen Code).  
- **Cost Control**: Token optimization (#116620 – Claude Code, #12965 – Pi, #5741 – Copilot CLI).  
- **Safety Defaults**: Destructive operation prevention (#22672 – Gemini CLI, #66057 – Codex).  
- **Sandbox Hardening**: Platform-specific restrictions (#30773 – Gemini CLI, sandbox.allowNewRepositories – Claude Code).  

---

#### **4. Differentiation Analysis**  
| Tool          | Focus Area               | Target Users             | Technical Approach       |  
|---------------|--------------------------|--------------------------|--------------------------|  
| Claude Code   | Team workflows           | Enterprise developers    | Sandbox-first design     |  
| OpenAI Codex  | IDE integration          | Full-stack engineers     | Cloud-first (GPT-6.3 Astra) |  
| Gemini CLI    | Security/routing         | ML engineers             | POSIX-native tooling     |  
| Copilot CLI   | DevOps automation        | GitHub ecosystem users   | MCP policy enforcement   |  
| OpenCode      | Local model support      | Open-source contributors | Rust/TUI optimization    |  
| Pi            | Multimodal RPCs          | Researchers              | Hybrid model catalog     |  
| Qwen Code     | Managed agent stability  | CI/CD teams              | Web Shell-centric        |  

---

#### **5. Community Momentum & Maturity**  
- **High Momentum**: OpenAI Codex (GPT-6.3 rollout, 10+ PRs), Gemini CLI (nightly updates), Qwen Code (Web Shell focus).  
- **Mature**: Claude Code (enterprise workflows), Copilot CLI (Enterprise policy handling).  
- **Emerging**: OpenCode (Rust CLI preview), Pi (multimodal expansion despite ad backlash).  

---

#### **6. Trend Signals**  
- **Security Prioritization**: Sandbox controls (macOS/Windows) and env var hardening (#30773 – Gemini CLI, #70381 – OpenCode).  
- **Cost Transparency**: Real-time token tracking (#70135 – OpenCode), billing fixes (#5741 – Copilot CLI).  
- **Legacy Hardware Challenges**: SSE4.1 CPU requirements (#80443 – Claude Code) vs. optimized local models (Pi).  
- **Mobile Gap**: Wayland issues (#21983 – Gemini CLI), touch UX (#19843 – Qwen Code).  

**Developer Takeaways**:  
- **Enterprises**: Prioritize Claude Code/Codex for team scalability.  
- **Security-focused**: Gemini CLI’s routing/validation rigor.  
- **Local/Open-Source**: OpenCode/Pi for customization.  
- **CI/CD**: Qwen Code’s Managed Agent suite.  

---  
*Data sourced from GitHub activity on 2026-12-12. Summary optimized for technical decision-makers.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# **Claude Code Skills Community Highlights (2026-12-12)**  

## **1. Top Skills Ranking**  
Most-discussed PRs by engagement:  

- **[#1742: mcp-builder fix](https://github.com/anthropics/skills/pull/1742)**  
  **Functionality**: Updates MCP client compatibility for HTTP streaming and custom headers.  
  **Discussion**: Critical for integrations using MCP v2+. **Status**: Open (pending testing).  

- **[#1298: skill-creator trigger isolation](https://github.com/anthropics/skills/pull/1298)**  
  **Functionality**: Fixes race conditions in skill evaluations, especially on Windows.  
  **Discussion**: Addresses false negatives in skill optimization. **Status**: Open.  

- **[#1245: Notion & resume-auditor skills](https://github.com/anthropics/skills/pull/1245)**  
  **Functionality**: Converts product specs to Notion tasks and audits resume metrics.  
  **Discussion**: Popular for productivity workflows. **Status**: Open.  

- **[#1771: proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)**  
  **Functionality**: Smart contract analysis with blockchain-proof audits.  
  **Discussion**: High demand for Web3 security. **Status**: Open.  

- **[#1703: md2video-audio](https://github.com/anthropics/skills/pull/1703)**  
  **Functionality**: Converts Markdown to narrated videos.  
  **Discussion**: Zero-cost media automation. **Status**: Open.  

- **[#514: document-typography](https://github.com/anthropics/skills/pull/514)**  
  **Functionality**: Fixes typographic flaws in AI-generated docs.  
  **Discussion**: Longstanding UX improvement. **Status**: Open.  

---

## **2. Community Demand Trends**  
From top Issues:  

- **Security & Trust**: [#492](https://github.com/anthropics/skills/issues/492) requests namespace separation for community vs. official skills.  
- **Org Collaboration**: [#228](https://github.com/anthropics/skills/issues/228) seeks built-in skill sharing for teams.  
- **Quality Assurance**: [#1385](https://github.com/anthropics/skills/issues/1385) proposes a 3-stage reasoning pipeline for outputs.  
- **Account Management**: [#1143](https://github.com/anthropics/skills/issues/1143) demands email updates to prevent data loss.  

---

## **3. High-Potential Pending Skills**  
Active PRs likely to merge soon:  

- **[#1975: pptx thumbnail validation](https://github.com/anthropics/skills/pull/1975)**  
  Blocks invalid column inputs upfront.  

- **[#1980: webapp-testing security fix](https://github.com/anthropics/skills/pull/1980)**  
  Eliminates shell injection risks.  

- **[#2019: xlsx external link detection](https://github.com/anthropics/skills/pull/2019)**  
  Expands workbook-scoped link auditing.  

---

## **4. Skills Ecosystem Insight**  
The community’s dominant demand is **trustworthy automation**—spanning security fixes (e.g., [#492](https://github.com/anthropics/skills/issues/492)), workflow reliability (e.g., [#1298](https://github.com/anthropics/skills/pull/1298)), and quality gates (e.g., [#1423](https://github.com/anthropics/skills/pull/1423)).

---

# Claude Code Community Digest: 2026-12-12  

## 1. Today's Highlights  
A critical Chrome regression blocking Amazon.com access (300+ reactions) dominates discussions, alongside growing demand for **session handoff** and **agent team workflows**. The macOS sandbox gains git repository controls in v2.1.346, while Windows users report plugin path expansion issues in the MSIX build.  

## 2. Releases  
**v2.1.346** ([details](https://github.com/anthropics/claude-code/releases/tag/v2.1.346))  
- Adds `sandbox.allowNewRepositories` flag for macOS to enable git operations within sandboxed environments  
- Warns about potential orphaned plugin data during uninstalls  

## 3. Hot Issues  

### Critical Bugs  
[#114233](https://github.com/anthropics/claude-code/issues/114233) **Amazon.com blocked in Chrome**  
- Regression since Dec 5 flags all Amazon domains as unsafe despite prior working access  
- *Impact*: Severely disrupts e-commerce workflows (302 👍, 223 comments)  

### Core Experience  
[#11455](https://github.com/anthropics/claude-code/issues/11455) **Session Handoff/Continuity** (58 comments)  
- Top-voted enhancement seeks persistent sessions across CLI reboots  

### Platform-Specific  
[#80443](https://github.com/anthropics/claude-code/issues/80443) **SIGILL on pre-SSE4.1 CPUs**  
- Linux binaries fail on legacy hardware due to unsupported POPCNT instructions  

### UX Pain Points  
[#111239](https://github.com/anthropics/claude-code/issues/111239) **Activity panel unpinning**  
- macOS regression breaks split-pane workflows by unpinning the session rail  

### Agent Behavior  
[#112420](https://github.com/anthropics/claude-code/issues/112420) **CLAUDE.md rule violations**  
- Agents ignore explicit prohibitions against simulations when planning  

## 6. Feature Request Trends  
1. **Session Continuity** (#11455, #98937): Handoff between devices/users  
2. **Agent Teams** (#104568): Git-based collaborative workflows  
3. **Token Optimization** (#116620): Cost-saving plugins for long sessions  
4. **Cross-CLI Integration** (#115524): Unified dashboard for multi-agent workflows  

## 7. Developer Pain Points  
- **Sandbox Restrictions**: macOS git limitations (partially addressed in v2.1.346)  
- **Legacy Hardware Support**: Recurring CPU instruction set issues (#80443, #109184)  
- **Silent Whitespace Stripping** (#100296): Non-Markdown edits remove trailing spaces unexpectedly  
- **Connector Fragility**: Gmail (#101157) and Google Drive (#91463) reliability concerns

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**OpenAI Codex Community Digest – 2026-12-12**  

---

### 1. **Today's Highlights**  
- **GPT-6.3 Astra** is now the default model in Codex's bundled catalog and available on Amazon Bedrock/Google Vertex AI (#67276).  
- Persistent **account-specific access failures** (HTTP 502/403) emerge as a critical issue, affecting multiple users (#66603, #67447).  
- Developers debate **fair quota resets** for paid subscribers after uneven promotional resets (#67432).  

---

### 2. **Releases**  
- **rust-v0.177.3**:  
  - **New**: GPT-6.3 Astra integration with cloud platforms (Bedrock/Vertex AI).  
  - **Fixed**: Hides unsupported reasoning options on cloud platforms (#67276).  

---

### 3. **Hot Issues**  
1. **[#25319](https://github.com/openai/codex/issues/25319)** (153👍): Scope VS Code chats to workspace/project. *Why*: Critical for context-aware workflows. Community requests tighter IDE integration.  
2. **[#66603](https://github.com/openai/codex/issues/66603)**: Account-specific model capacity errors. *Why*: Blocks productivity for 80% of tested accounts; users demand SLA guarantees.  
3. **[#67099](https://github.com/openai/codex/issues/67099)**: ChatGPT chats leak into Codex sidebar (Windows). *Why*: UI confusion; expected strict separation.  
4. **[#60370](https://github.com/openai/codex/issues/60370)**: Web downloads return 404 despite file existence. *Why*: Broken user flows for shared assets.  
5. **[#66057](https://github.com/openai/codex/issues/66057)**: False-positive safety blocks during DBMS work. *Why*: Overzealous moderation hinders legitimate coding.  
6. **[#63803](https://github.com/openai/codex/issues/63803)**: Voice mode missing in projects (Windows). *Why*: Regression for hands-free coding.  
7. **[#67440](https://github.com/openai/codex/issues/67440)**: Safety block obscures CLI output. *Why*: Opaque moderation frustrates debugging.  
8. **[#46847](https://github.com/openai/codex/issues/46847)**: macOS "Computer Use" leaves cursor artifacts. *Why*: Visual bugs erode trust in automation.  
9. **[#59106](https://github.com/openai/codex/issues/59106)**: Mobile TTS for Codex responses. *Why*: Accessibility gap vs. ChatGPT.  
10. **[#32519](https://github.com/openai/codex/issues/32519)**: Bidirectional ChatGPT-Codex task handoff. *Why*: Seamless mobile-to-desktop workflows.  

---

### 4. **Key PR Progress**  
1. **[#67380](https://github.com/openai/codex/pull/67380)**: TUI model defaults now respect plan tiers (e.g., Astra for Pro).  
2. **[#67370](https://github.com/openai/codex/pull/67370)**: Thread-only GPT-6.3 Astra trials in TUI.  
3. **[#65812](https://github.com/openai/codex/pull/65812)**: Omit skill descriptions from model catalogs by default (reduces noise).  
4. **[#67361](https://github.com/openai/codex/pull/67361)**: Preserves TUI draft edits during Cloud reconnects.  
5. **[#67359](https://github.com/openai/codex/pull/67359)**: MCP client compatibility fixes for OAuth.  
6. **[#67347](https://github.com/openai/codex/pull/67347)**: Guardian history no longer stores encrypted reasoning bloat.  
7. **[#67328](https://github.com/openai/codex/pull/67328)**: Apps verification prompts stay open during user steer.  
8. **[#67412](https://github.com/openai/codex/pull/67412)**: Sandboxed V8 builds for Code Mode host.  
9. **[#67324](https://github.com/openai/codex/pull/67324)**: Fixes credential masking for line-oriented files.  
10. **[#67322](https://github.com/openai/codex/pull/67322)**: Plugin bundle receipts now atomic with installs.  

---

### 5. **Hot Discussions**  
**Ideas**  
- [#67432](https://github.com/openai/codex/discussions/67432): Fairer promotional quota resets for subscribers.  
- [#341](https://github.com/openai/codex/discussions/341): CLI multi-session management (35👍).  

**Q&A**  
- [#67310](https://github.com/openai/codex/discussions/67310): Debugging GPT-6.3 Astra’s inconsistent image-gen (quirky pelican bicycles).  

**Show and Tell**  
- [#67419](https://github.com/openai/codex/discussions/67419): AgentCost Local for offline token tracking.  
- [#67265](https://github.com/openai/codex/discussions/67265): Pre-execution plan validator for agents.  

---

### 6. **Feature Request Trends**  
- **Context-awareness**: Workspace-scoped chats (#25319), project handoff (#32519).  
- **Accessibility**: Mobile TTS (#59106), persistent voice input (#58297).  
- **Fairness**: Transparent quotas (#67432), reduced false-positive moderation (#66057).  

---

### 7. **Developer Pain Points**  
- **Unreliable infrastructure**: Account-specific capacity errors (#66603), cloud sync failures (#67361).  
- **Over-engineering**: Agents adding unrequested features (e.g., [#67265](https://github.com/openai/codex/discussions/67265)).  
- **Opaque limits**: Undocumented conversation length caps (#64392), sudden safety blocks (#67440).  

---  
*Digest generated from GitHub activity on 2026-12-12.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest – 2026-12-12  

## 1. **Today's Highlights**  
The nightly release (v0.75.0) addresses critical agent routing and file-handling bugs, while hot issues like **subagent misreporting success** (#22323) and **destructive behavior prevention** (#22672) dominate discussions. A surge in PRs focuses on security hardening (e.g., sandbox env vars, base64 validation) and routing flexibility.  

---

## 2. **Releases**  
**`v0.75.0-nightly.20261212.g2ecf9dce4`** ([#30731](https://github.com/google-gemini/gemini-cli/pull/30731))  
- Fixes `InvalidStream` errors leaking through speaker checks.  
- Adds symlink support for agent Markdown files.  

---

## 3. **Hot Issues**  

| Issue & Link | Impact | Community Reaction |  
|--------------|--------|--------------------|  
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) **Subagents falsely report success after `MAX_TURNS`** | Misleading diagnostics for failed tasks. | 14 comments, tagged `P1`/`bug`. Users demand clearer failure signals. |  
| [#21805](https://github.com/google-gemini/gemini-cli/issues/21805) **Configurable model routing by complexity score** | Optimize cost/performance (e.g., Gemma for trivial tasks). | 16 comments, `help-wanted` tag added. |  
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) **Agent allows destructive Git/DB ops** | Safety risks in force pushes/resets. | 4 comments, debate on "safer defaults" vs flexibility. |  
| [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) **Generalist agent hangs indefinitely** | Blocks simple workflows (e.g., folder creation). | 8 👍, workaround: disable subagents. |  
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) **AST-aware codebase tools** | Potential to reduce noisy file reads. | 7 comments; prototype with `ast-grep` suggested. |  
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) **Bash-native OS sandboxing** | Leverage model’s POSIX affinity securely. | 9 comments, `effort/large` tag. |  
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) **400 error with >128 tools** | Limits scalability for custom toolchains. | 3 comments, repro requested. |  
| [#22741](https://github.com/google-gemini/gemini-cli/issues/22741) **Backgroundable subagents** | Parallelize non-blocking tasks (e.g., linting). | 2 👍, proposed Ctrl+B shortcut. |  
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) **Browser agent fails on Wayland** | Linux compatibility gap. | 4 comments, maintainers investigating. |  
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) **Random tmp script clutter** | Pollutes workspaces; cleanup overhead. | 4 comments, requests dedicated `/tmp` dir. |  

---

## 4. **Key PR Progress**  

| PR & Link | Change | Status |  
|-----------|--------|--------|  
| [#30777](https://github.com/google-gemini/gemini-cli/pull/30777) | Configurable routing by complexity score (`modelConfigs.numericalRouting`). | Open |  
| [#30738](https://github.com/google-gemini/gemini-cli/pull/30738) | Strict `base64` arg/path validation against traversal attacks. | Open |  
| [#30780](https://github.com/google-gemini/gemini-cli/pull/30780) | Forward `GOOGLE_GENAI_API_VERSION` to sandboxes. | Merged |  
| [#30773](https://github.com/google-gemini/gemini-cli/pull/30773) | Block risky `GIT_*` env vars (e.g., `GIT_SSH_COMMAND`). | Merged |  
| [#30768](https://github.com/google-gemini/gemini-cli/pull/30768) | Graceful handling of compression summarizer failures. | Open |  
| [#30748](https://github.com/google-gemini/gemini-cli/pull/30748) | Align shell parsing with Bash word boundaries. | Open |  
| [#30772](https://github.com/google-gemini/gemini-cli/pull/30772) | Suppress `ENOENT` warnings for transient dirs. | Open |  
| [#30766](https://github.com/google-gemini/gemini-cli/pull/30766) | Preserve MCP `structuredContent` in tool responses. | Open |  
| [#30765](https://github.com/google-gemini/gemini-cli/pull/30765) | Clear API keys on `/auth signout`. | Open |  
| [#30764](https://github.com/google-gemini/gemini-cli/pull/30764) | Fix unhandled ACP `sendUpdate` rejections. | Open |  

---

## 5. **Feature Request Trends**  
- **Granular routing**: Dynamic model selection (cost/performance tradeoffs).  
- **AST integration**: Precise code navigation via `ast-grep`/`glyph`.  
- **Subagent UX**: Backgrounding, shared memory, and trajectory visibility.  
- **Safety controls**: Default prevention of destructive ops (Git/DB).  

---

## 6. **Developer Pain Points**  
- **Subagent reliability**: Hangs (#21409), false success reporting (#22323).  
- **Toolchain limits**: 128-tool ceiling (#24246), tmp file sprawl (#23571).  
- **Browser agent instability**: Wayland crashes (#21983), config ignores (#22267).  
- **Documentation gaps**: Custom skills underutilized (#21968), CLI self-awareness (#21432).  

*Data as of 2026-12-12 – [Full GitHub Activity](https://github.com/google-gemini/gemini-cli)*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2026-12-12)  

---

## 1. Today's Highlights  
Today’s updates focus on **sandbox improvements**, **authentication fixes**, and **Enterprise MCP policy handling**. Key fixes address session stability during network interruptions and managed policy race conditions. Meanwhile, **BYOK model billing discrepancies** and **Linux keychain issues** spark continued discussions.  

---

## 2. Releases  
**Latest versions (v1.0.126-2 → v1.0.125)**:  
- **Sandbox hardening**: Isolated `GH_CONFIG_DIR` on all platforms and better error recovery for denied paths ([v1.0.126-0](https://github.com/github/copilot-cli/releases/tag/v1.0.126-0)).  
- **Connection resilience**: Reduced delays after sleep/network drops and improved MCP server failure explanations ([v1.0.126-1](https://github.com/github/copilot-cli/releases/tag/v1.0.126-1)).  
- **Policy fixes**: Fixed automatic tool approval when settings refresh fails ([v1.0.126-2](https://github.com/github/copilot-cli/releases/tag/v1.0.126-2)).  

---

## 3. Hot Issues  
1. **[#5611](https://github.com/github/copilot-cli/issues/5611)** (🔥15 comments): Microsoft Entra sign-in ignores keyboard input on macOS. Blocking enterprise users.  
2. **[#2165](https://github.com/github/copilot-cli/issues/2165)** (👍24): Broken Ubuntu keychain support with outdated docs—highly upvoted but unresolved for 9 months.  
3. **[#5750](https://github.com/github/copilot-cli/issues/5750)** (New): Managed policy refreshes race with subagents, causing permanent `policy_failed` latches. Critical for Enterprise.  
4. **[#5741](https://github.com/github/copilot-cli/issues/5741)**: BYOK model usage incorrectly drains AI credits—billing discrepancy frustrates power users.  
5. **[#5745](https://github.com/github/copilot-cli/issues/5745)** (👍5): Demand for GitHub Org custom instructions in CLI (IDE parity).  
6. **[#3021](https://github.com/github/copilot-cli/issues/3021)**: Session state loss in ephemeral directories (Docker/CI)—devs want `.copilot/` project-level storage.  
7. **[#5734](https://github.com/github/copilot-cli/issues/5734)**: Windows `tgrep` spawns 30 processes/min, causing lock contention. Performance-critical.  
8. **[#5746](https://github.com/github/copilot-cli/issues/5746)**: LSP tool lacks symbol ranges/code actions—limits grep/edit replacement.  
9. **[#5749](https://github.com/github/copilot-cli/issues/5749)**: Fusion mode hides Critique-pattern model notices, confusing users.  
10. **[#4764](https://github.com/github/copilot-cli/issues/4764)**: Auto-approval permissions expire after ~1 hour—disrupts workflows.  

---

## 4. Key PR Progress  
1. **[#5684](https://github.com/github/copilot-cli/pull/5684)**: Prevents corruption during failed installs by staging binaries atomically.  

*(Note: Only one significant PR updated today.)*  

---

## 6. Feature Request Trends  
- **IDE parity**: Org-level custom instructions ([#5745](https://github.com/github/copilot-cli/issues/5745)), session bookmarks ([#5748](https://github.com/github/copilot-cli/issues/5748)).  
- **Tooling depth**: LSP enhancements for symbol navigation ([#5746](https://github.com/github/copilot-cli/issues/5746)).  
- **Enterprise needs**: Policy stability (#5750), ephemeral session storage ([#3021](https://github.com/github/copilot-cli/issues/3021)).  

---

## 7. Developer Pain Points  
- **Authentication**: Linux keychain ([#2165](https://github.com/github/copilot-cli/issues/2165)), Entra input bugs ([#5611](https://github.com/github/copilot-cli/issues/5611)).  
- **BYOK issues**: Billing bugs ([#5741](https://github.com/github/copilot-cli/issues/5741)), ignored providers in non-interactive modes ([#5371](https://github.com/github/copilot-cli/issues/5371)).  
- **Performance**: Windows process spawn overhead ([#5734](https://github.com/github/copilot-cli/issues/5734)), policy refresh races ([#5750](https://github.com/github/copilot-cli/issues/5750)).  

---  
*Digest generated from [github.com/github/copilot-cli](https://github.com/github/copilot-cli) data.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

### OpenCode Community Digest – 2026-12-12  

#### **Today's Highlights**  
The community addressed critical permission handling bugs (#70381) and Windows console window flashing (#52266), while the new Rust-based `opencode-native` CLI hit preview.6. Persistent issues around session durability (#36347) and provider retry logic (#55075) dominated discussions.  

---

#### **Releases**  
1. **`process-daemon-v0.6.1`** ([npm](https://www.npmjs.com/package/@opencode/pty))  
   - Updates `opencode-pty` to protocol 9, improving terminal emulation stability.  
2. **`cli-rs-v0.1.0-preview.6`** ([PR](https://github.com/anomalyco/opencode/pull/70379))  
   - Rust-native TUI client adds Linux x64 support; macOS/Windows/ARM64 builds untested.  

---

#### **Hot Issues**  
1. **#52266**: Windows console windows flash incessantly ([link](https://github.com/anomalyco/opencode/issues/52266))  
   - **Impact**: Degrades UX with rapid window flickering; affects Git operations. Community +15 votes.  
2. **#36347**: Server restarts drop pending permissions ([link](https://github.com/anomalyco/opencode/issues/36347))  
   - **Critical**: Breaks workflows needing approval after crashes. "Needs urgent backport" – @zhiganov.  
3. **#70369**: Websearch splices private context into fake results ([link](https://github.com/anomalyco/opencode/issues/70369))  
   - **Security risk**: Leaks session data via fabricated news pages.  
4. **#55678**: Permission dialogs lock UI after timeout ([link](https://github.com/anomalyco/opencode/issues/55678))  
   - **Workflow blocker**: Requires task kill to recover. Fixed in #70381.  
5. **#55075**: No shared backoff for failing providers ([link](https://github.com/anomalyco/opencode/issues/55075))  
   - **Costly**: Concurrent sessions exhaust rate limits. "Wastes $ on retries" – @xingchenmengguichu.  
6. **#64367**: Transcript navigation lacks message anchors ([link](https://github.com/anomalyco/opencode/issues/64367))  
   - **UX gap**: Long sessions become unscrollable. Highly requested (+29 👍).  
7. **#70307**: Canonical models drop transformed headers ([link](https://github.com/anomalyco/opencode/issues/70307))  
   - **Plugin breakage**: Custom auth headers silently ignored.  
8. **#70071**: Esc deletes prompts instead of interrupting ([link](https://github.com/anomalyco/opencode/issues/70071))  
   - **TUI bug**: Loose timing causes data loss. "Infuriating" – @brunolucatto.  
9. **#69999**: PWA terminal disconnects under load ([link](https://github.com/anomalyco/opencode/issues/69999))  
   - **Reliability**: Fails during `npm run watch`. Closed with workaround.  
10. **#70374**: Service daemon ignores temp configs ([link](https://github.com/anomalyco/opencode/issues/70374))  
    - **DevOps headache**: Forces `--standalone` mode for config testing.  

---

#### **Key PR Progress**  
1. **#70381**: Fixes stuck permission dialogs ([link](https://github.com/anomalyco/opencode/pull/70381))  
   - Forces rejection on interrupt (fixes #55678).  
2. **#70251**: Revives Nix packaging ([link](https://github.com/anomalyco/opencode/pull/70251))  
   - Fixes build issues for Linux/ARM users.  
3. **#70379**: Rust CLI preserves config on reload fail ([link](https://github.com/anomalyco/opencode/pull/70379))  
   - Prevents TUI crashes from malformed `cli.json`.  
4. **#69027**: Adds UTF-8 BOM to PowerShell scripts ([link](https://github.com/anomalyco/opencode/pull/69027))  
   - Fixes ANSI encoding havoc on Windows.  
5. **#70375**: Relaxes browser capture permissions ([link](https://github.com/anomalyco/opencode/pull/70375))  
   - Stops requiring `edit` rights for screenshots.  
6. **#69613**: Fixes bold text near CJK characters ([link](https://github.com/anomalyco/opencode/pull/69613))  
   - Corrects Markdown rendering in multilingual replies.  
7. **#70266**: Optimizes Code Mode JSON handling ([link](https://github.com/anomalyco/opencode/pull/70266))  
   - Skips text round trips for large tool outputs.  
8. **#70135**: Shows session cost in TUI footer ([link](https://github.com/anomalyco/opencode/pull/70135))  
   - Adds real-time token/cost tracking.  
9. **#66992**: Exports plugin session types ([link](https://github.com/anomalyco/opencode/pull/66992))  
   - Improves type safety for auth plugins.  
10. **#70368**: Deprecates Seaglass Alpha Free ([link](https://github.com/anomalyco/opencode/pull/70368))  
    - Removes discontinued model from docs.  

---

#### **Feature Request Trends**  
- **Session management**: Delete projects (#28030), pause streaming follow (#64578).  
- **Debug tools**: Transcript outlines (#64367), Code Mode call bounds (#65291).  
- **Provider UX**: Clearer API key docs (#60544), model switching (#63678).  

---

#### **Developer Pain Points**  
1. **Windows instability**: Console flashes (#52266), test races (#70315).  
2. **State loss**: Permissions (#36347), prompts (#70071), contexts (#70369).  
3. **Toolchain friction**: Nix builds (#70251), PowerShell encoding (#69026).  
4. **Cost opacity**: Unlimited subagents (#64733), missing totals (#70125).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest: 2026-12-12  

## **Today's Highlights**  
Pi v1.10.0 introduces **GPT-6.3 Astra** support via OpenAI/Codex providers, while a surge of developer feedback targets onboarding ads and cache efficiency. Critical fixes address **Qwen token planning** and **prompt cache misses** after model switches.  

---  

## **Releases**  
- **[v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0):**  
  - Adds **GPT-6.3 Astra** (`openai`/`openai-codex` providers) with improved reasoning tiers.  
  - Extends **llama.cpp thinking levels** via chat templates.  

---  

## **Hot Issues**  
1. **[#3200](https://github.com/earendil-works/pi/issues/3200):** Multimodal `prompt` RPC command expansion (video/audio support). *17 comments, +9 reactions* — critical for Gemma 4/GPT-4o workflows.  
2. **[#13002](https://github.com/earendil-works/pi/issues/13002):** Backlash against fullscreen startup ads. *53 reactions* — community demands less intrusive monetization.  
3. **[#12547](https://github.com/earendil-works/pi/issues/12547):** Prompt cache misses from tool list reordering post-`/reload`. *P0 priority* — impacts Anthropic model efficiency.  
4. **[#12965](https://github.com/earendil-works/pi/issues/12965):** Google AI Ultra’s **46% prompt cache hit rate** under investigation. *6 comments* — costly for single-account users.  
5. **[#13010](https://github.com/earendil-works/pi/issues/13010):** Request for built-in context window size selector. *5 reactions* — aligns Pi with Copilot/Claude UX.  
6. **[#12265](https://github.com/earendil-works/pi/issues/12265):** Model override routing bug in virtual models. *Affects Qwen3.x hybrids* — devs report silent fallbacks.  
7. **[#12157](https://github.com/earendil-works/pi/issues/12157):** NodeExecutionEnv drops command output under load. *2 comments* — intermittent but disruptive.  
8. **[#13036](https://github.com/earendil-works/pi/issues/13036):** Windows `grep` crashes with long paths (`ENOTCONN`). *Quick fix demanded* — breaks toolchains.  
9. **[#12996](https://github.com/earendil-works/pi/issues/12996):** Qwen’s `off` thinking level clamped to `low`. *Fixed in PR #13023* — originally blocked energy-saving modes.  
10. **[#13048](https://github.com/earendil-works/pi/issues/13048):** Nix package omits GPT-6.3 Astra. *1 comment* — packaging inconsistency flagged.  

---  

## **Key PR Progress**  
1. **[#13040](https://github.com/earendil-works/pi/pull/13040):** Fixes tool order stability post-reload (#12547).  
2. **[#12959](https://github.com/earendil-works/pi/pull/12959):** Optimizes Markdown streaming by incremental lexing.  
3. **[#13023](https://github.com/earendil-works/pi/pull/13023):** Restores Qwen’s `off` thinking level with catalog tweaks.  
4. **[#13024](https://github.com/earendil-works/pi/pull/13024):** Aligns cache miss detection with served model IDs.  
5. **[#13027](https://github.com/earendil-works/pi/pull/13027):** Deduplicates paths by realpath (fixes Windows casing).  
6. **[#13037](https://github.com/earendil-works/pi/pull/13037):** Speeds up tests (90s vs. 13m) via Vitest optimizations.  
7. **[#12969](https://github.com/earendil-works/pi/pull/12969):** Adds model metadata to system prompts.  
8. **[#13015](https://github.com/earendil-works/pi/pull/13015):** Preserves Anthropic OAuth tool names (e.g., `Read` vs `read`).  
9. **[#13013](https://github.com/earendil-works/pi/pull/13013):** Simplifies login import to focus on API keys.  
10. **[#13012](https://github.com/earendil-works/pi/pull/13012):** Adds message recall to the composer (P4).  

---  

## **Hot Discussions**  
1. **[#12988](https://github.com/earendil-works/pi/discussions/12988):** Outcry over fullscreen Radius ads at startup (*37 reactions*).  
2. **[#13025](https://github.com/earendil-works/pi/discussions/13025):** Pi 1.6.1 performance benchmarks (128GB vs. 256GB rigs).  

---  

## **Feature Request Trends**  
- **Multimodal RPCs** (#3200, #8537).  
- **Prompt cache reliability** (#12547, #12965).  
- **UX polish**: context window selectors (#13010), non-intrusive ads (#13002).  
- **Virtual model routing** (#12265, #12996).  

## **Developer Pain Points**  
- **Cache inefficiencies** (misses, stale boundaries) dominate issue reports.  
- **Windows-specific bugs** (path handling, crashes) disrupt workflows.  
- **Toolchain fragility**: OAuth token loss (#12931), output drops (#12157).  

---  
*Digest generated from [earendil-works/pi](https://github.com/earendil-works/pi) data.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest - 2026-12-12  

## 1. Today's Highlights  
Web Shell improvements dominate today's updates, with PRs addressing mobile usability (#19843), adaptive table layouts (#19974), and session management enhancements (#20033). Managed Agent stability remains a focus, with multiple fixes targeting recovery states (#17383) and Action Parking rollout measurements (#20037).  

## 2. Releases  
- **v0.29.10** ([Release notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10)):  
  - Desktop and Web Shell now prioritize active PRs in UI  
  - Bundles TypeScript SDK v0.1.51 with CLI v0.29.10  
  - Fixes Managed Agent queue validation edge cases  

## 3. Hot Issues  
| Issue | Impact | Status |  
|-------|--------|--------|  
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | Blocking CI failures in Managed Agent tests | Open (692 comments) |  
| [#20115](https://github.com/QwenLM/qwen-code/issues/20115) | Vision model drops ALL images if one exceeds size limit | Open (P2) |  
| [#17383](https://github.com/QwenLM/qwen-code/issues/17383) | Sessions permanently stuck in RECOVERY_BLOCKED state | Needs info (P2) |  
| [#20037](https://github.com/QwenLM/qwen-code/issues/20037) | Action Parking Stage 7 rollout metrics | Open (P2 feature) |  
| [#13617](https://github.com/QwenLM/qwen-code/issues/13617) | Session handover command between actors | Ready (P2) |  
| [#18408](https://github.com/QwenLM/qwen-code/issues/18408) | CodeQL nightly scans timing out | Open (17 comments) |  
| [#20136](https://github.com/QwenLM/qwen-code/issues/20136) | Context-aware voice commands in existing sessions | Open (P3) |  
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | Architectural refactor of `qwen serve` package | In progress |  
| [#20027](https://github.com/QwenLM/qwen-code/issues/20027) | ACP shared loop context leak | Open (P2) |  
| [#20137](https://github.com/QwenLM/qwen-code/issues/20137) | Cross-daemon sub-session follow-ups | New (P2) |  

## 4. Key PR Progress  
| PR | Change | Impact |  
|----|--------|--------|  
| [#19964](https://github.com/QwenLM/qwen-code/pull/19964) | Hooks management API + Web UI | Security control surface |  
| [#20132](https://github.com/QwenLM/qwen-code/pull/20132) | Efficiency analytics dashboard | Performance monitoring |  
| [#20130](https://github.com/QwenLM/qwen-code/pull/20130) | Git worktree isolation for sub-sessions | Safe parallel editing |  
| [#20009](https://github.com/QwenLM/qwen-code/pull/20009) | Shared-loop tool validation retries | Model stability |  
| [#19873](https://github.com/QwenLM/qwen-code/pull/19873) | Workspace trust enforcement hardening | Security |  
| [#20124](https://github.com/QwenLM/qwen-code/pull/20124) | Web Shell message latency fixes | UX (P0) |  
| [#19843](https://github.com/QwenLM/qwen-code/pull/19843) | Mobile session UX improvements | Responsive design |  
| [#19748](https://github.com/QwenLM/qwen-code/pull/19748) | Session-scan security fixes | Post-merge hardening |  
| [#20138](https://github.com/QwenLM/qwen-code/pull/20138) | Catalog annotation limit isolation | Performance |  
| [#20110](https://github.com/QwenLM/qwen-code/pull/20110) | Per-session commit attribution | Git traceability |  

## 6. Feature Request Trends  
1. **Session Management** (#13617, #20137): Handover commands and cross-daemon workflows  
2. **Voice Integration** (#20136): Context-preserving voice command routing  
3. **Vision Model UX** (#20115): Progressive media processing  
4. **Security Controls** (#19964): Granular hooks management  
5. **CI/CD Reliability** (#18408): Test flake reduction  

## 7. Developer Pain Points  
1. **CI Instability**: 3/10 top issues relate to test flakes or infrastructure timeouts  
2. **State Recovery**: Recurring Managed Agent deadlocks (#17383)  
3. **Edge Case Handling**: Shared-loop context leaks (#20027) and batch tool retries  
4. **Multi-repo Conflicts**: PR number clashes in session bindings (#20098)  
5. **Mobile Usability**: Ongoing refinement needs for touch interfaces  

*Digest generated from [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) snapshot at 2026-12-12*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*