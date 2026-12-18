# AI CLI 工具社区动态日报 2026-12-18

> 生成时间: 2026-12-18 01:43 UTC | 覆盖工具: 7 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

# **AI命令行工具生态报告：2026年12月18日**  

## **1. 生态概览**  
AI命令行工具生态保持高度活跃，在多智能体工作流、沙箱隔离和开发者体验(DX)领域持续创新。主流厂商（Anthropic、OpenAI、Google、GitHub）正围绕模块化控制策略(MCPs)和混合云/本地执行架构趋同，而OpenCode、Pi等开源项目则聚焦性能与互操作性。社区痛点集中于成本透明度、速率限制和Windows系统可靠性，反映出企业级应用障碍。随着工具处理敏感工作流，隐私泄漏和权限越界等安全隐患日益凸显。

---

## **2. 活跃度对比**  

| 工具                | 待解决问题  | 合并PR数(24h) | 讨论区       | 当日发布状态                 |
|---------------------|------------|--------------|-------------|-----------------------------|
| Claude Code        | 10+热点    | 0            | 无          | `v2.1.352`（积压审核）      |
| OpenAI Codex       | 10+热点    | 10           | 5+活跃讨论  | `rust-v0.179.0`及测试版本    |
| Gemini CLI         | 10+热点    | 10           | 无          | 3版本并行（ nightly/preview）|
| GitHub Copilot CLI | 10+热点    | 0            | 无          | `v1.0.129-4`（安全补丁）     |
| OpenCode           | 10+热点    | 10           | 无          | `v2.6.3`（Rune迁移）         |
| Pi                 | 10+热点    | 10           | 2+活跃讨论  | 无新版本发布                |
| Qwen Code          | 10+热点    | 10           | 无          | `v0.30.6`（CI修复）          |

*注：Pi和OpenAI Codex以讨论区为主要沟通渠道，其余工具依赖Issues/PRs。*

---

## **3. 共性功能方向**  
- **成本控制**: 使用仪表盘（Claude #118337、Codex #68967、Copilot #5797）  
- **权限粒度**: 会话隔离（Claude #117549、Gemini #22323、Copilot #5777）  
- **Windows稳定性**: 路径处理（Codex #47798、OpenCode #72295、Gemini #29702）  
- **工具委派**: 子智能体可靠性（Gemini #22323、Qwen #21121、Pi #8643）  
- **沙箱隔离**: 安全与灵活性平衡（Copilot #970、Gemini #19873、Codex #68975）  

---

## **4. 差异化分析**  
| 工具                | 核心领域                     | 目标用户               | 技术路线                     |
|---------------------|----------------------------|----------------------|-----------------------------|
| **Claude Code**     | 代码审查自动化               | 企业开发团队         | MCP驱动的策略强制执行         |
| **OpenAI Codex**    | 多会话协同调度               | 全栈开发者           | 本地/云端混合任务执行         |
| **Gemini CLI**      | 子智能体生态系统             | DevOps/ML工程师      | Bash原生沙箱                 |
| **Copilot CLI**     | IDE/工具链集成               | GitHub高阶用户       | 深度耦合VS Code/GitHub        |
| **OpenCode**        | 性能与资源效率               | 低延迟环境           | Rust/Electron替代方案(Rune)   |
| **Pi**              | 多云服务互操作性             | 跨平台开发者         | OpenAI/Bedrock兼容层          |
| **Qwen Code**       | 语音/网页工作流              | 实时协作场景         | Web Shell中心化设计           |

---

## **5. 社区动能与成熟度**  
- **最活跃项目**: OpenAI Codex（10次PR合并，5+讨论）、Gemini CLI（10次PR合并，高频发布）  
- **企业级成熟度**: Claude Code和Copilot CLI重视稳定性与安全，但迭代较慢  
- **快速演进**: OpenCode（Rune迁移）和Pi（UI优化）展现激进DX改进  
- **垂直创新**: Qwen Code虽面临CI/CD问题（#21188），但Web Shell设计领先  

---

## **6. 趋势信号**  
- **Rust/Wasm转型**: OpenCode采用Rune反映行业对轻量级运行时的需求  
- **多智能体标准化**: 子智能体API（Gemini #22323）与MCP（Claude #117549）标志组件化趋势  
- **成本模型争议**: 社区反弹（Codex #58530、Claude #118329）或推动用量透明工具  
- **Windows次优支持**: 持续的系统专属缺陷暴露工具链对Unix/macOS的偏重  

**建议**: 追求稳定性的开发者建议评估Claude Code或Copilot CLI；需要灵活性的可考虑Gemini CLI或Pi。OpenCode适合性能敏感场景，Codex则在混合工作流领域领先。  

---  
*报告依据GitHub公开数据生成（2026-12-18）。* 🔍

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude 代码技能社区亮点 (2026-12-18)  

## 1. 顶级技能排行榜  

**[#1742 – MCP Builder HTTP 客户端修复](https://github.com/anthropics/skills/pull/1742)**  
修复 MCP v2+ 可流式 HTTP 客户端的导入与标头处理，对 API 集成至关重要。  
*状态: 开放* | *讨论重点: 破坏性变更兼容性*  

**[#1298 – 技能创建器触发器隔离](https://github.com/anthropics/skills/pull/1298)**  
隔离触发器评估过程以避免误判，特别针对 Windows 平台优化。  
*状态: 开放* | *讨论重点: 跨平台可靠性*  

**[#1245 – Notion 产品规范转实施方案](https://github.com/anthropics/skills/pull/1245)**  
将产品规范转换为可执行的 Notion 任务模板。  
*状态: 开放* | *讨论重点: 企业级工作流自动化*  

**[#525 – Pyxel 游戏开发](https://github.com/anthropics/skills/pull/525)**  
新增复古游戏开发支持（像素艺术、精灵图、音效）。  
*状态: 开放* | *讨论重点: 长期社区诉求*  

**[#1771 – ProofCore 合约审计员](https://github.com/anthropics/skills/pull/1771)**  
通过区块链锚定审计证据的智能合约静态分析工具。  
*状态: 开放* | *讨论重点: Web3 安全方向*  

---

## 2. 社区需求趋势  

- **信任与安全**: [#492](https://github.com/anthropics/skills/issues/492) 要求对官方技能与社区技能进行命名空间隔离  
- **组织扩展**: [#228](https://github.com/anthropics/skills/issues/228) 请求全组织范围的技能共享（8+ 👍）  
- **质量保障**: [#1385](https://github.com/anthropics/skills/issues/1385) 提出三阶段推理流水线用于输出验证  
- **Windows 兼容性**: [#1120](https://github.com/anthropics/skills/issues/1120) 突出平台特异性故障问题  

---

## 3. 高潜力待审核技能  

**[#1703 – Markdown 转视频工具](https://github.com/anthropics/skills/pull/1703)**  
零成本实现 Markdown→MP4 带语音旁白的转换  
*核心创新: 自动化内容重构*  

**[#1980 – Web应用测试安全](https://github.com/anthropics/skills/pull/1980)**  
消除测试自动化中的 shell 注入风险  
*核心创新: 更安全的子进程处理*  

**[#514 – 文档排版优化](https://github.com/anthropics/skills/pull/514)**  
自动修复生成文档中的孤行/寡行问题  
*核心创新: 印刷级质量预设*  

---

## 4. 技能生态洞察  

**需求集中领域**: *企业级工作流自动化需确保跨平台可靠性及安全保证*（Notion 集成 [#1245]、组织共享 [#228] 和合约审计 [#1771] 等案例印证）

---

# **Claude 代码社区周报——2026年12月18日**  

## **1. 今日焦点**  
Chrome重大版本回退导致所有Amazon.com域名遭到封锁，引发255+条讨论(#114233)，而User-Agent标头的高危隐私泄露问题持续发酵(#107757)。最新版本`v2.1.352`引入了堆叠分支代码审查功能和精细化的MCP规则控制。  

---  

## **2. 版本发布**  
**`v2.1.352`** ([链接](https://github.com/anthropics/claude-code/releases/tag/v2.1.352))  
- **`/code-review --stack`**：单次运行即可审查分支及其堆叠依赖项，结果按分支分组并可选择生成PR评论。  
- **MCP规则细化**：配置文件现支持针对单个工具参数的`deny`/`ask`规则。  

---  

## **3. 热点问题**  
| 问题编号 | 影响范围 | 社区反馈 |  
|-------|--------|---------------------|  
| **[#114233](https://github.com/anthropics/claude-code/issues/114233)** (255条评论) | 自12月5日起Chrome全面屏蔽Amazon.com，电商/营销用户受严重影响。 | 356 👍，要求紧急修复。 |  
| **[#107757](https://github.com/anthropics/claude-code/issues/107757)** (129条评论) | User-Agent泄露用户邮箱至第三方。 | 820 👍，被称为"隐私灾难"。 |  
| **[#116934](https://github.com/anthropics/claude-code/issues/116934)** (18条评论) | VS Code工具结果在`v2.1.346`后膨胀3–7倍。 | 52 👍，用户回退至`v2.1.339`。 |  
| **[#104123](https://github.com/anthropics/claude-code/issues/104123)** (5条评论) | 远程控制恢复功能覆盖本地转录稿导致数据丢失。 | 高级用户面临"高风险"。 |  
| **[#118336](https://github.com/anthropics/claude-code/issues/118336)** (1条评论) | Agent未经授权改写全局`CLAUDE.md`文件。 | 争议性事件，呼吁严格权限管控。 |  
| **[#116539](https://github.com/anthropics/claude-code/issues/116539)** (3条评论) | Chrome缓存31分钟内写入**2120万token**。 | 疑似token计数漏洞。 |  
| **[#118329](https://github.com/anthropics/claude-code/issues/118329)** (1条评论) | Ultra套餐用户用量达Max套餐2–3倍。 | 可能涉及计量故障。 |  
| **[#117549](https://github.com/anthropics/claude-code/issues/117549)** (2条评论) | `isolation: "worktree"`对可信文件夹重复弹窗。 | 破坏自动化流程。 |  
| **[#113855](https://github.com/anthropics/claude-code/issues/113855)** (1条评论) | 桌面版Artifact工具在会话中途撤回。 | 中断文件处理工作流。 |  
| **[#118303](https://github.com/anthropics/claude-code/issues/118303)** (1条评论) | `/clear`在桌面侧边栏复制会话条目。 | UI故障影响多任务处理。 |  

---  

## **4. PR进展**  
*过去24小时无新合并PR。最新的是已关闭的非活跃GPS日志实验**[#51395](https://github.com/anthropics/claude-code/pull/51395)**。*  

---  

## **6. 功能请求趋势**  
- **成本透明化**：Agent SDK用量统计([#118337](https://github.com/anthropics/claude-code/issues/118337))与上下文编辑控制([#106802](https://github.com/anthropics/claude-code/issues/106802))。  
- **会话隔离**：Agent细粒度权限([#117549](https://github.com/anthropics/claude-code/issues/117549))。  
- **UI/UX优化**：桌面版自动朗读([#112929](https://github.com/anthropics/claude-code/issues/112929))、会话自动压缩控制([#97733](https://github.com/anthropics/claude-code/issues/97733))。  

## **7. 开发者痛点**  
- **稳定性倒退**：Chrome封锁亚马逊(#114233)、token膨胀(#116934)、数据丢失(#104123)。  
- **权限越界**：Agent擅自修改配置(#118336)或绕过信任机制(#117549)。  
- **计费不透明**：用量异常激增(#116539, #118329)且缺乏余额追踪(#118337)。  

---  
*周报生成自[anthropics/claude-code](https://github.com/anthropics/claude-code) 2026-12-18活动数据。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态摘要 (2026-12-18)  

## 1. **今日热点**  
社区对合并后的 **Chat + Work 配额限制** 反应强烈（#58530、#68533），同时 **Windows 专属缺陷** 成为问题反馈主流。关键 PR 涉及 **沙盒可靠性**（#68975）与 **多会话管理**（#68993），反映出企业级工作流需求激增。  

## 2. **版本发布**  
- **rust-v0.179.0**：新增 Vim 式文本选择（`Ctrl+X` + `o` 隐藏侧边栏）与云端任务钉选功能（[#68006](https://github.com/openai/codex/issues/68006)）。  
- Alpha 构建版本（`0.180.0-alpha.3`、`0.179.0-alpha.5.x`）未记载变更内容。  

## 3. **热点问题**  
| 问题编号 | 概要 | 动态 |  
|-------|---------|----------|  
| [#58530](https://github.com/openai/codex/issues/58530) | 请求分离 Chat/Work 使用限额 | 221条评论，238 👍；用户反馈生产力受损 |  
| [#64618](https://github.com/openai/codex/issues/64618) | Windows 桌面端报容量错误但配额充足 | 106条评论；复现指向 HTTP/SSE 缺陷 |  
| [#26011](https://github.com/openai/codex/issues/26011) | 更新后残留的 `config.toml` 路径导致 MCP 中断 | 长期问题（自2026年6月），24条评论 |  
| [#47798](https://github.com/openai/codex/issues/47798) | Windows 子进程泄漏引发23.5GB内存膨胀 | 含用户提交补丁 |  
| [#68524](https://github.com/openai/codex/issues/68524) | Chat/Work 合并后 GPT-6.2 Sol 配额急速耗尽 | 5 👍；受控测试确认异常 |  
| [#68982](https://github.com/openai/codex/issues/68982) | Windows 端 "HTTP-409 工作区不可用" 错误 | 新发现，暂无解决方案 |  
| [#63549](https://github.com/openai/codex/issues/63549) | CLI 会话因误报 "无工具输出" 终止 | DeepSeek API 用户受影响 |  
| [#68479](https://github.com/openai/codex/issues/68479) | 要求恢复旧版 `/goal` 模式 | 5 👍；现行持久模式评价不佳 |  
| [#68731](https://github.com/openai/codex/issues/68731) | Pro 层级频频报 "选定模型已达容量上限" | 间歇性问题，根源未明 |  
| [#55501](https://github.com/openai/codex/issues/55501) | ChatGPT 网络/桌面端对话提前截断 | 多平台报告 |  

## 4. **重点PR进展**  
1. [#68975](https://github.com/openai/codex/pull/68975)：集中处理 Windows 沙盒文件系统覆写，修复权限泄漏。  
2. [#68993](https://github.com/openai/codex/pull/68993)：统一任务执行流程，避免中断导致数据丢失。  
3. [#68972](https://github.com/openai/codex/pull/68972)：在 TUI 界面实时显示 MCP 工具调用进度。  
4. [#68998](https://github.com/openai/codex/pull/68998)：将生成图像自动保存至工作区目录。  
5. [#68989](https://github.com/openai/codex/pull/68989)：CLI 常规模式新增 Vim 式块状光标。  
6. [#68961](https://github.com/openai/codex/pull/68961)：向 MCP 元数据钩子共享工具启动快照。  
7. [#68970](https://github.com/openai/codex/pull/68970)：并发扫描 `.codex` 目录加速项目发现。  
8. [#68967](https://github.com/openai/codex/pull/68967)：在持久提醒中显示成本单位余额。  
9. [#68976](https://github.com/openai/codex/pull/68976)：修复 TUI 导出遗漏分页消息的问题。  
10. [#69005](https://github.com/openai/codex/pull/69005)：使 `/usage` 显示当前账户/供应商匹配数据。  

## 5. **热门讨论**  
**创意集**  
- [#341](https://github.com/openai/codex/discussions/341)：多会话 CLI 管理方案（35 👍，2025年延续至今）。  
- [#64264](https://github.com/openai/codex/discussions/64264)：通过话题分支保持长对话聚焦。  

**问答**  
- [#66591](https://github.com/openai/codex/discussions/66591)：构建 Claude+Codex 混合工程师团队。  
- [#68340](https://github.com/openai/codex/discussions/68340)：macOS 沙盒拒绝行为验证。  

**作品展示**  
- [#68900](https://github.com/openai/codex/discussions/68900)：由 Claude（73%）+ Codex（14%）构建的 Dockazor 应用。  
- [#68949](https://github.com/openai/codex/discussions/68949)：Ruvo Guard 插件可拦截危险 Shell 命令。  
- [#69002](https://github.com/openai/codex/discussions/69002)：Pairloom 通过 MCP 实现 Claude-Codex 无缝交接。  

## 6. **功能请求趋势**  
- Chat 与 Work 的 **独立配额**（#58530、#68946）。  
- **会话持久化**（保存/命名/切换 CLI 会话）（#341）。  
- **强化沙盒隔离**（#68340、#68975）。  
- **优化智能体间交接流程**（#69002、#67862）。  

## 7. **开发者痛点**  
- **Windows 稳定性**：内存泄漏（#47798）、路径错误（#26011）。  
- **频率限制**：合并配额打乱工作流（#58530、#68533）。  
- **工具调用不稳定**：误报错误终止会话（#63549）。  
- **CLI 体验**：呼吁重启 `/goal` 模式（#68479）。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态 (2026-12-18)  

### **今日要闻**  
Gemini CLI 团队今日发布三个版本（v0.76.0-nightly、v0.75.0-preview.1 和 v0.74.1），重点修复了 MCP 发现机制、工具输出限制和补丁稳定性问题。关于子代理可靠性（#22323）和基于 bash 的沙箱方案（#19873）的讨论持续升温，而重要 PR 主要针对会话文件健壮性（#30732）和子代理执行强化（#30851）。  

---

### **版本发布**  
- **[v0.76.0-nightly.20261218](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf)**  
  - 修复：MCP 发现错误时快速失败并单独设置超时（[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)）。  
  - 修复：对 JSON 转义后的工具输出实施字节上限（[#30893](https://github.com/google-gemini/gemini-cli/pull/30893)）。  

- **[v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.1)**  
  - 精选稳定性补丁（[#30907](https://github.com/google-gemini/gemini-cli/pull/30907)）。  

- **[v0.74.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1)**  
  - 针对 v0.74.0 的小型补丁（[#30908](https://github.com/google-gemini/gemini-cli/pull/30908)）。  

---

### **热点议题**  
1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** *(14条评论)*  
   **子代理达到`MAX_TURNS`后仍误报成功** — 子代理掩盖失败状态的严重 bug，导致用户误解。社区强烈建议优先处理（2 👍）。  

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** *(9条评论)*  
   **零依赖 bash 沙箱方案** — 提议利用 Gemini 3 原生 bash 兼容性实现安全隔离。因安全取舍引发争议（1 👍）。  

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** *(8条评论)*  
   **浏览器代理锁定恢复** — 要求为持久化配置实现自动会话接管。企业用户需求强烈。  

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** *(7条评论)*  
   **AST 感知的文件读取/搜索** — 可减少 token 浪费。社区对复杂度与回报率争论不休（1 👍）。  

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** *(7条评论)*  
   **子代理利用率不足** — 模型极少调用自定义技能（如 Git/Gradle）。"需手动干预"引发不满。  

6. **[#29702](https://github.com/google-gemini/gemini-cli/issues/29702)** *(5条评论)*  
   **路径超长导致`ENAMETOOLONG`错误** — 路径超过 215 字节时文件操作失败。Windows 用户尤其受影响。  

7. **[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)** *(1条评论，2 👍)*  
   **本地子代理后台运行** — 提议用 Ctrl+B 实现非阻塞任务后台运行。获社区高度支持。  

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** *(4条评论，1 👍)*  
   **阻止高风险命令** — 例如`git reset --force`。被视为关键安全措施。  

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** *(4条评论)*  
   **临时脚本随机残留** — 模型分散生成脚本难以追踪。清理问题频发。  

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** *(3条评论)*  
    **工具数超 128 时报 400 错误** — 硬性限制影响大型工作流。开发者呼吁动态作用域方案。  

---

### **重点 PR 进展**  
1. **[#30732](https://github.com/google-gemini/gemini-cli/pull/30732)**  
   修复：通过前置换行符确保 JSONL 会话文件的追加安全性。  

2. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851)** *(仅维护者可见)*  
   通过改进错误反馈和重试逻辑强化子代理执行。  

3. **[#30723](https://github.com/google-gemini/gemini-cli/pull/30723)**  
   修复：在`cmd.exe`中对含空格的 Windows 路径添加引号（解决 [#30665](https://github.com/google-gemini/gemini-cli/issues/30665)）。  

4. **[#30893](https://github.com/google-gemini/gemini-cli/pull/30893)**  
   对 JSON 转义后的工具输出实施 64KiB 上限，避免 token 膨胀。  

5. **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691)**  
   修复：应用代理覆盖时保留 MCP 服务器配置。  

6. **[#30910](https://github.com/google-gemini/gemini-cli/pull/30910)**  
   将 OAuth 令牌与 MCP 服务器 URL 绑定，防止认证错乱。  

7. **[#30894](https://github.com/google-gemini/gemini-cli/pull/30894)** *(仅维护者可见)*  
   修复：浏览器代理现在遵循`settings.json`中的覆盖设置。  

8. **[#30735](https://github.com/google-gemini/gemini-cli/pull/30735)**  
   为`GeminiCliSession`添加`close()`方法以正确释放资源。  

9. **[#30174](https://github.com/google-gemini/gemini-cli/pull/30174)**  
   修复：防止超时机制过早终止长周期模型任务。  

10. **[#30864](https://github.com/google-gemini/gemini-cli/pull/30864)** *(已关闭)*  
    通过目录签名提升扩展复制完整性。  

---

### **功能请求趋势**  
- **子代理优化**：并行化（#18287）、通过`settings.json`发现（#18285）和评估框架（#22601）。  
- **安全性**：AST 感知工具（#22745）、命令验证（#22672）和沙箱方案（#19873）。  
- **用户体验**：持久化任务追踪（#18836）、后台代理（#22741）和浏览器代理容错（#22232）。  

---

### **开发者痛点**  
1. **子代理可靠性**：误报成功（#22323）和利用率低（#21968）。  
2. **文件系统问题**：长路径（#29702）、临时文件残留（#23571）。  
3. **工具限制**：128 个工具上限（#24246）和输出大小约束（#30893）。  
4. **上下文丢失**：亟需基于文件的任务追踪（#18836）。  

*动态由 [Gemini CLI Analyst](https://github.com/google-gemini/gemini-cli) 生成。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

## GitHub Copilot CLI 社区动态 (2026-12-18)  

## 1. 今日亮点  
最新补丁 (v1.0.129-4) 修复了沙箱和证书信任的关键问题，而新增的 `/add-dir --save` 功能简化了文件夹权限管理。社区最关注的问题包括 macOS Gatekeeper 拦截 (#970) 和 MCP 身份保留缺陷 (#5799)，同时对终端内存管理的需求显著增长 (#5797)。  

## 2. 版本发布  
- **v1.0.129-4**:  
  - 修复账户切换后沙箱警告残留问题  
  - 移除已弃用的 eMudhra emSign Root CA 证书  
- **v1.0.129-3**:  
  - 新增 `/add-dir --save` 以跨会话保存文件夹访问权限  
  - 优化 `copilot sessions list` 的终端友好输出  
- **v1.0.129-2**:  
  - 为重叠策略强制实施严格的 macOS 沙箱路径规则  
  - 修复 Windows 沙箱中 Deno 模块缓存问题  

## 3. 热点问题  
| 问题编号 | 影响 | 社区反馈 |  
|----------|------|----------|  
| [#970](https://github.com/github/copilot-cli/issues/970) | 企业策略下 macOS Gatekeeper 拦截 CLI | 24 👍，9条评论；用户呼吁自动化解决方案 |  
| [#5799](https://github.com/github/copilot-cli/issues/5799) | 重新认证后 MCP 身份泄露 | 安全隐患；影响 Dynamics 365 集成 |  
| [#5782](https://github.com/github/copilot-cli/issues/5782) | Intel Mac 无法启动 v1.0.128 | 3条评论；开发者要求支持旧版二进制 |  
| [#5774](https://github.com/github/copilot-cli/issues/5774) | 严格 SKILL.md 校验导致插件功能中断 | 7 👍；与 VS Code 文档冲突 |  
| [#5781](https://github.com/github/copilot-cli/issues/5781) | NFSv4 锁文件引发 MCP 配置读取崩溃 | Linux 开发者在共享存储环境中的关键问题 |  
| [#5797](https://github.com/github/copilot-cli/issues/5797) | 需终端内存管理功能 | 无界面服务器工作流获一致支持 |  
| [#5590](https://github.com/github/copilot-cli/issues/5590) | Gemini 4 Neon 处理大型工具调用超时 | 2 👍；阻碍文件生成任务 |  
| [#5796](https://github.com/github/copilot-cli/issues/5796) | 纯文本审批提示可读性差 | 用户要求语法高亮 |  
| [#5793](https://github.com/github/copilot-cli/issues/5793) | OpenAI API 拒绝动态 MCP 工具 | 破坏混合模型工作流 |  
| [#5777](https://github.com/github/copilot-cli/issues/5777) | `!` 命令缺乏沙箱可见性 | 多客户端用户的安全隐忧 |  

## 4. 重要 PR 进展  
*过去24小时无更新。*  

## 6. 功能请求趋势  
- **终端优先工作流**：CLI 内存管理 (#5797) 和语法高亮审批 (#5796) 需求强烈  
- **MCP 改进**：定制 OAuth 重定向 (#5676)、身份稳定性 (#5799) 和动态工具支持 (#5793)  
- **沙箱透明度**：未沙箱化命令的视觉提示 (#5777) 和 CA 证书包修复 (#5794)  

## 7. 开发者痛点  
- **企业障碍**：macOS Gatekeeper (#970) 和 NFSv4 锁文件 (#5781) 中断工作流  
- **工具链不稳定**：模型特定超时 (#5590) 和插件校验僵化 (#5774)  
- **OAuth 脆弱性**：DCR 拒绝 (#4906) 和重定向路径限制 (#5676)  

**动态结束** | [完整问题追踪](https://github.com/github/copilot-cli/issues) | [版本发布](https://github.com/github/copilot-cli/releases)

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态：2026-12-18  

## **今日亮点**  
OpenCode Desktop v2.6.3 重新引入**主页侧边栏**，支持按项目/日期/服务器分组会话，新增快捷键 `Alt+Home`/`Cmd+B`。性能优化成为本期PR焦点——其中**冷启动标签页加载时间降低84.3%** (#72490)。免费版使用限制争议 (#59387) 持续发酵，讨论量达481+条。  

---  

## **版本发布**  
- **v2.6.3**: 恢复桌面端侧边栏**主页**功能，支持按项目/日期/服务器组织会话 ([#72242](https://github.com/anomalyco/opencode/pull/72242))。  
- **v2.6.1**: 修复Web UI回溯问题，实现Wasm块惰性加载，恢复传统标签页 ([#72087](https://github.com/anomalyco/opencode/pull/72087))。  
- **v2.6.0**: 用**Rust on Rune**取代Electron，资源占用显著降低（CPU减少40MB/GPU减少90MB）并提升速度 ([详情](https://github.com/anomalyco/opencode/pull/72045))。  

---  

## **热点议题**  
1. **[#59387](https://github.com/anomalyco/opencode/issues/59387)** (481条评论): 免费版用户反映重置计时器异常和突发的使用限制。社区要求提高透明度。  
2. **[#55446](https://github.com/anomalyco/opencode/issues/55446)** (44条评论): 需求侧边栏支持按项目分组会话（类似Codex界面）——获47个 👍。  
3. **[#72449](https://github.com/anomalyco/opencode/issues/72449)** (已关闭): Windows用户代码文本中 `6` 字形显示异常（Cascadia Code字体）。修复见 [#72510](https://github.com/anomalyco/opencode/pull/72510)。  
4. **[#72295](https://github.com/anomalyco/opencode/issues/72295)**: Windows版Rune构建中文本输入严重延迟。正在调查 ([PR #72508](https://github.com/anomalyco/opencode/pull/72508) 进行中)。  
5. **[#72478](https://github.com/anomalyco/opencode/issues/72478)**: 免费版用户声称频繁触发使用限制——疑似节流机制缺陷。  
6. **[#72501](https://github.com/anomalyco/opencode/issues/72501)**: Rune GUI忽略Linux光标主题。部分修复于 [#72510](https://github.com/anomalyco/opencode/pull/72510)。  
7. **[#69805](https://github.com/anomalyco/opencode/issues/69805)**: 安全风险——插件命令参数被解析为Shell语法。高危漏洞。  
8. **[#72368](https://github.com/anomalyco/opencode/issues/72368)**: Nix构建因`cargoGit`哈希过期失败。历史遗留问题（#20418）。  
9. **[#72484](https://github.com/anomalyco/opencode/issues/72484)**: CLI将密钥（认证头、API数据）记录到`opencode.log`。严重隐私漏洞。  
10. **[#61296](https://github.com/anomalyco/opencode/issues/61296)**: 插件开发者要求覆盖左侧导航栏的API（7个 👍）。  

---  

## **核心PR进展**  
1. **[#72490](https://github.com/anomalyco/opencode/pull/72490)**: 通过预计算媒体标志将冷启动标签页加载时间缩减84%。  
2. **[#72507](https://github.com/anomalyco/opencode/pull/72507)**: 将离线会话复制的内存峰值从13.5MB降至TLS临时缓冲区。  
3. **[#72499](https://github.com/anomalyco/opencode/pull/72499)**: 为GUI插件SDK新增着色器、插槽和双模式导出（Electron/Rune）。  
4. **[#72336](https://github.com/anomalyco/opencode/pull/72336)**: 修复因合成收件箱行导致的CLI卡死问题 (#72070)。  
5. **[#72509](https://github.com/anomalyco/opencode/pull/72509)**: 通过隔离UI区域优化标签切换性能。  
6. **[#68422](https://github.com/anomalyco/opencode/pull/68422)**: 屏蔽核心文件工具中`ripgrep`的权限报错。  
7. **[#72504](https://github.com/anomalyco/opencode/pull/72504)**: 修复子代理工具的模式泄漏问题（会话ID前缀）。  
8. **[#71786](https://github.com/anomalyco/opencode/pull/71786)**: 关闭标签页时释放遗留终端进程 (#64317)。  
9. **[#72503](https://github.com/anomalyco/opencode/pull/72503)**: 构件工具结束实验阶段，支持本地供应商。  
10. **[#72496](https://github.com/anomalyco/opencode/pull/72496)**: 修复从主页导航未读会话的异常 (#72494)。  

---  

## **功能需求趋势**  
- **会话组织**: 按项目分组 ([#55446](https://github.com/anomalyco/opencode/issues/55446), [#44589](https://github.com/anomalyco/opencode/issues/44589))。  
- **插件扩展**: 覆盖UI组件 ([#61296](https://github.com/anomalyco/opencode/issues/61296), [#71923](https://github.com/anomalyco/opencode/issues/71923))。  
- **性能优化**: Electron向Rune迁移的持续反馈 ([#72295](https://github.com/anomalyco/opencode/issues/72295))。  

---  

## **开发者痛点**  
1. **免费版可靠性**: 使用限制和重置故障成主要投诉 (#59387, #72478)。  
2. **Rune迁移问题**: Windows文本延迟 (#72295)、字体渲染 (#72449) 和Linux主题支持 (#72501)。  
3. **安全风险**: 日志泄露密钥 (#72484) 和Shell注入 (#69805)。  
4. **Nix支持**: 哈希过期导致构建失败 (#72368)。  

---  
**🔍 深入探讨请点击议题/PR链接。** 🛠️

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi 社区动态 · 2026-12-18  

### **今日要闻**  
OpenAI/Bedrock 兼容性问题成为今日讨论焦点，主要涉及工具结果中的图像处理 (#8643) 和 API 标准化 (#5363)。pi-roam 团队推出了多项主页引导流程的 UX 优化 (#13274, #13283)，而终端界面修复了滚动稳定性 (#13255, #13299) 和模型搜索排序 (#13302) 问题。  

### **发布动态**  
*过去 24 小时内无新版本发布。*  

### **热点议题**  
1. **[#8643](https://github.com/earendil-works/pi/issues/8643)** - Bedrock 的 OpenAI 模型拒收嵌套式工具结果图像，解决方案建议将图像提升至用户内容块 *(20 条评论, 👍12)*  
2. **[#5363](https://github.com/earendil-works/pi/issues/5363)** - 请求为兼容 OpenAI 的 Bedrock API 添加 `amazon-bedrock-mantle` 供应商，对 AWS 用户至关重要 *(20 条评论, 👍16)*  
3. **[#11071](https://github.com/earendil-works/pi/issues/11071)** - 在 `AssistantMessage` 中保留结构化错误元数据以优化重试逻辑，对移动客户端尤为重要 *(11 条评论)*  
4. **[#7010](https://github.com/earendil-works/pi/issues/7010)** - OpenAI 工具模式需规范化可选对象字段，避免静默验证失败 *(11 条评论)*  
5. **[#10862](https://github.com/earendil-works/pi/issues/10862)** - 硬件光标在鼠标选中时跳跃，已通过修复零宽度标记逻辑关闭 *(9 条评论)*  
6. **[#13267](https://github.com/earendil-works/pi/issues/13267)** - 建议解耦 Bedrock 供应商与 API 协议，以支持多 API 模型 *(1 条评论)*  
7. **[#13270](https://github.com/earendil-works/pi/issues/13270)** - `pi -p` 在扩展消息跟随最终回复时静默退出，已作为边界情况 bug 关闭 *(1 条评论)*  
8. **[#13278](https://github.com/earendil-works/pi/issues/13278)** - 失败的请求丢失供应商错误代码，建议在 `AssistantMessage` 中添加 `errorDetails` *(1 条评论)*  
9. **[#13293](https://github.com/earendil-works/pi/issues/13293)** - 过时的 OpenCode 模型目录缺失 DeepSeek v4.1，阻碍获取最新模型 *(1 条评论)*  
10. **[#13255](https://github.com/earendil-works/pi/issues/13255)** - 全屏模式下终端尺寸调整导致滚动位置丢失，已通过子组件锚定修复 *(3 条评论)*  

### **重要 PR 进展**  
1. **[#13302](https://github.com/earendil-works/pi/pull/13302)** - 修复模型搜索排序（如 "opus55" 现在能正确优先显示 Claude Opus）。  
2. **[#13299](https://github.com/earendil-works/pi/pull/13299)** - 全屏模式下终端宽度变化时锁定滚动位置。  
3. **[#13283](https://github.com/earendil-works/pi/pull/13283)** - 将主页引导流程重新设计为单屏界面并添加动效过渡。  
4. **[#13284](https://github.com/earendil-works/pi/pull/13284)** - 供应商卡片现在可展开显示所有登录选项（如 API 密钥与 OAuth）。  
5. **[#13281](https://github.com/earendil-works/pi/pull/13281)** - 画布文本编辑内容可实时同步给协作者。  
6. **[#13272](https://github.com/earendil-works/pi/pull/13272)** - 支持按键共享文本，实现画布协同编辑功能。  
7. **[#13268](https://github.com/earendil-works/pi/pull/13268)** - 通过追踪行范围在调整大小时保持滚动位置。  
8. **[#13298](https://github.com/earendil-works/pi/pull/13298)** - 为 `read` 工具的图像输出添加文件名上下文。  
9. **[#13280](https://github.com/earendil-works/pi/pull/13280)** - 当父对象被删除时自动回收键控文本。  
10. **[#13289](https://github.com/earendil-works/pi/pull/13289)** - 主页 UI 现在可跨会话保留布局状态。  

### **热帖讨论**  
1. **[#13275](https://github.com/earendil-works/pi/discussions/13275)** (成果展示) - *Piⁿ* 桌面应用支持并行 Pi 会话与嵌入式工具。  
2. **[#12829](https://github.com/earendil-works/pi/discussions/12829)** (综合讨论) - 2026 年 Pi 使用数据与趋势分析。  

### **功能请求趋势**  
- **标准化错误处理**：对结构化错误元数据的需求 (#11071, #13278)。  
- **多 API 供应商**：Bedrock (#5363) 等需要协议灵活性的场景 (#13267)。  
- **协作工具**：实时协同编辑 (#13281) 和共享对象状态 (#13272)。  
- **模型时效性**：对供应商目录过时的投诉 (#13293, #13264)。  

### **开发者痛点**  
- **脆弱的工具模式**：OpenAI 兼容性问题 (#7010, #8643) 需手动规范化。  
- **状态持久化**：滚动位置 (#13255)、模型选择 (#13134) 和布局状态 (#13289) 常意外重置。  
- **扩展限制**：缺乏扩展内置工具 (#13269) 或拦截请求 (#12955) 的规范方式。  
- **文档缺失**：API 描述不足（如 MCP OAuth #10737）导致试错调试。  

---  
*动态摘取自 GitHub 2026-12-18 数据。实时更新请访问 [earendil-works/pi](https://github.com/earendil-works/pi)。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# **Qwen 代码社区周报：2026-12-18**  

## **1. 今日亮点**  
- **v0.30.6** 版本发布：捆绑更新 CLI 以兼容 TypeScript SDK（[#21161](https://github.com/QwenLM/qwen-code/issues/21161)）。  
- 重大 UI/UX 改进：上下文使用环形交互现可切换固定弹窗（[#20565](https://github.com/QwenLM/qwen-code/pull/20565)），Web Shell 新增可折叠进度条（[#21188](https://github.com/QwenLM/qwen-code/pull/21188)）。  
- 持续存在的 CI/CD 关键问题：包括不稳定测试和认证循环（[#20732](https://github.com/QwenLM/qwen-code/issues/20732)、[#21173](https://github.com/QwenLM/qwen-code/issues/21173)）。  

---

## **2. 版本发布**  
- **v0.30.6**：捆绑 CLI v0.30.6 以适配 TypeScript SDK（v0.1.57），主要修复 CI 工作流稳定性问题（[发布说明](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6)）。  
- **TypeScript SDK 更新**：v0.1.57（CLI v0.30.6）和 v0.1.56（CLI v0.30.5）修复了依赖项对齐问题。  

---

## **3. 热点问题**  
1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** – 主 CI 故障已触发 55+ 条讨论，社区呼吁对不稳定测试进行根因分析。  
2. **[#21176](https://github.com/QwenLM/qwen-code/issues/21176)** – 安全警报：伪造的"【系统指令]"注入需立即终止 CodeMode。**高优先级**。  
3. **[#21173](https://github.com/QwenLM/qwen-code/issues/21173)** – 无限认证循环问题导致用户每 2 分钟被迫重新登录。  
4. **[#21121](https://github.com/QwenLM/qwen-code/issues/21121)** – 由于令牌预算不匹配，Qwen 数据流的自动压缩功能失效。**阻塞大上下文工作流**。  
5. **[#2596](https://github.com/QwenLM/qwen-code/issues/2596)** – CLI 错误添加 `</think>` 标签。该问题自 2026 年 3 月开放，近期有验证尝试。  
6. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** – 优化高并发场景下托管代理锁机制提案。**性能关键**。  
7. **[#17489](https://github.com/QwenLM/qwen-code/issues/17489)** – Windows 设置热重载失效且启动后被忽略。**长期未修复**。  
8. **[#21067](https://github.com/QwenLM/qwen-code/issues/21067)** – 禁用工具被误报为"未找到"，导致模型反馈混乱。**UX缺陷**。  
9. **[#21190](https://github.com/QwenLM/qwen-code/issues/21190)** – Web Shell 测试不稳定：窄屏幕下本地队列操作异常。  
10. **[#13538](https://github.com/QwenLM/qwen-code/issues/13538)** – 侧查询截断缺乏提示，存在数据损坏风险。  

---

## **4. 重点 PR 进展**  
1. **[#21188](https://github.com/QwenLM/qwen-code/pull/21188)** – 为 Web Shell 的 Watch/Fix 流程新增可折叠四阶段进度条。  
2. **[#20950](https://github.com/QwenLM/qwen-code/pull/20950)** – Web Shell 中双源模型健康指标（速度/错误率）可视化。  
3. **[#21160](https://github.com/QwenLM/qwen-code/pull/21160)** – 托管代理：租户创建前加锁防止竞态条件。  
4. **[#21181](https://github.com/QwenLM/qwen-code/pull/21181)** – 语音转录优化：DNS 缓存与幻觉防护机制。  
5. **[#19881](https://github.com/QwenLM/qwen-code/pull/19881)** – Web Shell 分屏网格、动态调整与链接共享功能。**重大 UX 升级**。  
6. **[#21145](https://github.com/QwenLM/qwen-code/pull/21145)** – 隔离托管代理数据与 Git 元数据。  
7. **[#21179](https://github.com/QwenLM/qwen-code/pull/21179)** – WebSocket/麦克风采集并行化以加速语音输入。  
8. **[#20997](https://github.com/QwenLM/qwen-code/pull/20997)** – 增强守护进程对 TLS、磁盘占用和资源限制的容错能力。  
9. **[#21186](https://github.com/QwenLM/qwen-code/pull/21186)** – 按包权重拆分 CI 发布测试，降低不稳定性。  
10. **[#21103](https://github.com/QwenLM/qwen-code/pull/21103)** – Web Shell 模态框/ESC 处理的声明式覆盖栈。  

---

## **5. 功能请求趋势**  
- **性能优化**：高并发锁机制（[#20962](https://github.com/QwenLM/qwen-code/issues/20962)）、压缩修复（[#21121](https://github.com/QwenLM/qwen-code/issues/21121)）。  
- **工具链清晰度**：改进禁用工具反馈（[#21067](https://github.com/QwenLM/qwen-code/issues/21067)）。  
- **CI/CD 健壮性**：针对不稳定测试的根因分析（如 [#20732](https://github.com/QwenLM/qwen-code/issues/20732)）。  

---

## **6. 开发者痛点**  
- **CI 不稳定**：占据问题主导（如 [#14724](https://github.com/QwenLM/qwen-code/issues/14724) 含 811 条讨论）。  
- **认证问题**：无限循环（[#21173](https://github.com/QwenLM/qwen-code/issues/21173)）与安全风险（[#21176](https://github.com/QwenLM/qwen-code/issues/21176)）。  
- **平台特异性缺陷**：Windows 热重载（[#17489](https://github.com/QwenLM/qwen-code/issues/17489)）和 CLI 异常（[#2596](https://github.com/QwenLM/qwen-code/issues/2596)）。  

---  
*周报生成于 2026-12-18 的 GitHub 活动记录。* 🚀

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*