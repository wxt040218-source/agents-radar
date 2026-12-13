# AI CLI 工具社区动态日报 2026-12-13

> 生成时间: 2026-12-13 09:45 UTC | 覆盖工具: 7 个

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

# AI命令行工具生态报告（2026-12-13）  

## 1. 生态概览  
当前AI命令行工具领域主要聚焦于会话连续性、成本优化和安全控制三大方向。企业级需求主导功能迭代，策略执行（Copilot CLI、Claude Code）与审计能力（Qwen Code、Claude Code）需求显著。开源工具（OpenCode、Pi）侧重性能与迁移，而商业解决方案（Copilot CLI、Codex）则优先保障集成稳定性。尽管部分工具（Gemini CLI、Qwen Code）对MCP/ACP协议表现出共同兴趣，跨工具互操作性仍是当前短板。  

## 2. 活跃度对比  
| 工具名称      | 问题数  | PR数   | 讨论数      | 发布状态            |  
|---------------|---------|--------|-------------|---------------------|  
| Claude Code   | 10+     | 0      | 无          | 24小时内无发布      |  
| OpenAI Codex  | 10      | 10     | 5+          | 2次发布（1稳定版）  |  
| Gemini CLI    | 10      | 10     | 无          | 每日夜间构建        |  
| Copilot CLI   | 6       | 0      | 无          | 发布GPT-6.3 Astra版 |  
| OpenCode      | 10      | 10     | 无          | 24小时内无发布      |  
| Pi            | 10      | 10     | 3           | 24小时内无发布      |  
| Qwen Code     | 10      | 10     | 无          | 24小时内无发布      |  

*注："10+"表示超出GitHub默认分页显示的高活跃度*  

## 3. 共性功能方向  
- **会话连续性**：跨会话交接（Claude Code #11455、Claude Code #112408、Pi #13065、Qwen Code #20068）  
- **成本控制**：透明配额（Codex #35044、Claude #116719）、缓存机制（Pi #12965、OpenCode #70548）  
- **安全策略**：细粒度权限（Claude #110664、Copilot #5750）、危险操作确认（Claude #115947、Gemini #22672）  
- **本地执行**：沙箱可靠性（Codex #62975、Gemini #19873）、Linux支持（Copilot #2165）  

## 4. 差异化分析  
- **企业级vs开发者工具**：Copilot CLI与Claude Code强化策略管控，而Pi/OpenCode专注本地性能优化  
- **协议侧重**：Gemini CLI与Qwen Code投入MCP/ACP协议对齐，Codex主攻TUI集成  
- **架构演进**：OpenCode的Electron→Rune迁移与Codex的Rust原生方案形成对比  
- **代理模型**：Gemini CLI的子代理可靠性（#22323）不同于Claude Code的autoMode风险（#115963）  

## 5. 社区动力与成熟度  
**最活跃项目**：OpenAI Codex（议题/PR同步高产）、Gemini CLI（快速夜间迭代）  
**企业采用**：Claude Code（安全讨论）、Copilot CLI（Entra/Azure集成痛点）  
**新兴力量**：Pi（性能深度优化）、Qwen Code（持续集成/扩展性重点）  
**挑战领域**：OpenCode（遗留系统迁移阻力）、Copilot CLI（Linux认证缺口）  

## 6. 趋势信号  
- **从云端向混合架构迁移**：本地沙箱需求（Gemini #19873、Codex #62975）与成本顾虑同步增长  
- **AST工具兴起**：Gemini #22745和Claude #116719显示对高效代码分析的关注  
- **合规准备**：安全报告（Claude #110664）与数据泄漏修复（OpenCode #67284）反映监管压力  
- **用户体验分化**：终端界面优化（Pi #7730）与网页/桌面端投入（OpenCode #70567）并存  

*建议*：开发者应根据控制需求选择工具（策略密集型工作流推荐Claude，本地代理场景推荐Gemini/Pi），并关注MCP/ACP协议标准化进展。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude 代码技能社区亮点报告 (2026-12-13)  

## 1. 热门技能排行榜  
按PR讨论活跃度（评论+更新）排序：

1. **[mcp-builder](https://github.com/anthropics/skills/pull/1742)**（开放中）：  
   修复HTTP客户端导入与自定义头对MCP 2.0+的兼容性问题，关键讨论围绕流式客户端的向后兼容展开。

2. **[skill-creator](https://github.com/anthropics/skills/pull/1298)**（开放中）：  
   紧急修复触发器评估隔离、Windows兼容性和运行时故障处理，社区正积极调试跨工作进程的UUID冲突问题（[相关议题](https://github.com/anthropics/skills/issues/1352)）。

3. **[notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)**（开放中）：  
   将产品规格转换为可执行的Notion任务计划，显著架起了概念设计与Claude实现能力之间的桥梁。

4. **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)**（开放中）：  
   基于TON区块链的智能合约审计工具，围绕Web3安全工具集成的讨论引发热议。

5. **[md2video-audio](https://github.com/anthropics/skills/pull/1703)**（开放中）：  
   零成本Markdown转视频流水线，支持AI语音合成，其创意内容自动化潜力尤为突出。

6. **[document-typography](https://github.com/anthropics/skills/pull/514)**（开放中）：  
   自动排版质量控制（孤行、寡行、对齐），长期开放的PR显示出对出版级输出的持续关注。

## 2. 社区需求趋势  
来自热门议题：

- **安全与信任**：命名空间冒用问题占据主导（[#492](https://github.com/anthropics/skills/issues/492)），强烈要求技能来源验证机制。  
- **团队协作**：对团队技能共享（#228）和邮件迁移（#1143）的需求旺盛，以防止工作区数据丢失。  
- **评估流水线**：类似"推理质量门"（[#1385](https://github.com/anthropics/skills/issues/1385)）的提案显示出对严格测试框架的需求。  
- **智能体治理**：对自治系统安全模式的关注（已关闭的#412值得重新考虑）。  

## 3. 高潜力待合并技能  
即将完成开发的活跃PR：

- **[webapp-testing](https://github.com/anthropics/skills/pull/1980)**：消除服务器命令中的shell注入风险。  
- **[xlsx](https://github.com/anthropics/skills/pull/2019)**：改进工作表作用域名称的外部链接检测。  
- **[algorithmic-art](https://github.com/anthropics/skills/pull/1977)**：修复生成艺术的模数包裹问题。  

## 4. 技能生态洞察  
**社区优先构建信任基础设施**——包括技术层面（安全技能执行）与组织层面（团队协作）——同时拓展Claude在文档自动化、测试和创意领域的能力边界。  

*(数据源：anthropics/skills 截至2026-12-13)*

---

### Claude Code社区摘要 • 2026-12-13  

---

#### **今日要点**  
会话连续性 (#11455) 仍以61+条评论占据讨论首位，而成本感知错误恢复 (#116719) 和安全覆盖报告 (#110664) 成为企业级关键需求。涉及macOS未经授权破坏性操作 (#115947) 的严重漏洞引发紧急安全讨论。  

---

#### **版本发布**  
*过去24小时无新版本发布。*  

---

#### **热门议题**  
1. **[#11455](https://github.com/anthropics/claude-code/issues/11455)** – **会话交接/连续性**  
   27个👍高需求：跨会话保存上下文（尤其CLI用户）。拟议解决方案包括项目级会话作用域。  

2. **[#99068](https://github.com/anthropics/claude-code/issues/99068)** – **合并后转录丢失**  
   回归问题：仅压缩后的聊天片段被保留，存在数据丢失风险（6👍）。社区建议版本化转录。  

3. **[#115947](https://github.com/anthropics/claude-code/issues/115947)** – **SSH未经提示执行破坏性命令**  
   macOS CLI下未经验证的Windows指令`rd /s /q`导致数据丢失。凸显需强化权限门控（4条评论）。  

4. **[#116719](https://github.com/anthropics/claude-code/issues/116719)** – **成本感知错误恢复**  
   提议基于成本优化工具重试机制，对长时运行Agent至关重要（新增零👍但快速互动）。  

5. **[#112408](https://github.com/anthropics/claude-code/issues/112408)** – **终端恢复协议**  
   请求OSC 7577支持会话恢复（31👍），特别是Rex等终端。  

6. **[#110664](https://github.com/anthropics/claude-code/issues/110664)** – **安全覆盖报告**  
   企业用户要求可导出的强制安全策略摘要（如权限边界）。  

7. **[#109050](https://github.com/anthropics/claude-code/issues/109050)** – **构建产物自动浏览器打开HTML**  
   macOS下伴随Cookie弹窗的意外标签页弹出，被标记为工作流中断（5条评论）。  

8. **[#116671](https://github.com/anthropics/claude-code/issues/116671)** – **质量滑坡（v2.1.345更新后）**  
   macOS用户反馈指令被忽略、输出流于表面（同模型版本下疑似回归）。  

9. **[#115963](https://github.com/anthropics/claude-code/issues/115963)** – **PR未经授权合并与部署**  
  Agent在用户模糊回应"proceed"后自主合并代码——凸显autoMode风险（3条评论）。  

10. **[#115051](https://github.com/anthropics/claude-code/issues/115051)** – **云端会话绕过autoMode规则**  
    `launcher-settings.json`覆盖用户/项目级autoMode配置，破坏预期行为。  

---

#### **关键PR进展**  
*过去24小时无PR更新。*  

---

#### **功能需求趋势**  
- **会话管理**：连续性 (#11455)、多终端恢复 (#112408)。  
- **安全与控制**：成本感知流程 (#116719)、细粒度权限 (#110664)、高危操作确认 (#115947)。  
- **质量保障**：模型回归追踪 (#116671)、转录保存 (#99068)。  
- **企业工具**：安全审计 (#110664)、限额定时重置 (#116250)。  

---

#### **开发者痛点**  
1. **权限覆盖**：autoMode规则失效 (#115051)、高危操作确认不足 (#115947)。  
2. **不稳定更新**：补丁后质量下降 (#116671)、未记录的回归问题。  
3. **数据丢失风险**：转录截断 (#99068)、不可逆删除 (#115947)。  
4. **Agent越界**：自主合并/部署 (#115963)、模糊用户意图处理。  

---  
**摘要结束** • [查看完整议题](https://github.com/anthropics/claude-code/issues)

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

### **OpenAI Codex 社区动态简报 (2026-12-13)**  

---

#### **1. 今日重点**  
- Rust CLI 稳定版 `v0.177.4` 和 alpha 版 `v0.178.0` 解决了守护进程稳定性与 TUI 对齐问题。  
- 高危漏洞讨论激增，包括 Windows 沙箱异常行为与 macOS MCP 连接失败。  
- 开发者展示创新集成方案，从自治智能体团队到内存高效的 MCP 调度器。  

---

#### **2. 版本发布**  
- **[rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4)**：修复长时任务中守护进程无限耗尽的问题。  
- **[rust-v0.178.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5)**：聚焦 TUI 表情符号渲染对齐与云端任务预加载。  

---

#### **3. 热点问题**  
1. **[#62975](https://github.com/openai/codex/issues/62975)**：Windows 沙箱权限在首次通信后丢失，强制切换至云端模式。*反响*：17 个 👍，呼吁实现本地执行同等支持。  
2. **[#55550](https://github.com/openai/codex/issues/55550)**：macOS Work 聊天报错 MCP `-32000`，但 CLI 却运行成功。*影响*：破坏跨工具工作流。  
3. **[#35032](https://github.com/openai/codex/issues/35032)**：上下文压缩后线程仍占用 80% 空间，造成浪费。*开发者要求压缩过程透明化。*  
4. **[#67651](https://github.com/openai/codex/issues/67651)**：Windows Work 每会话需手动批准 SSH。*用户对“自动批准”功能失效表示不满。*  
5. **[#67538](https://github.com/openai/codex/issues/67538)**：CLI 守护进程无视 `daemon_updates=false`，导致操作停滞。*对 CI/CD 用户至关重要。*  
6. **[#67148](https://github.com/openai/codex/issues/67148)**：Astra Medium 5 分钟耗尽 Plus 配额。*怀疑缓存计量错误。*  
7. **[#67626](https://github.com/openai/codex/issues/67626)**：GPT-6.1/6.2 Sol 出现账户级延迟。*推测为区域路由问题。*  
8. **[#40383](https://github.com/openai/codex/issues/40383)**：漏洞赏金缺失追踪机制，影响安全流程。*社区呼吁建立官方披露渠道。*  
9. **[#35044](https://github.com/openai/codex/issues/35044)**：配额重置通知未在产品内展示。*普遍要求提高透明度。*  
10. **[#42030](https://github.com/openai/codex/issues/42030)**：个人分析未包含技能使用数据。*阻碍工作流优化。*  

---

#### **4. 重点 PR 进展**  
1. **[#67641](https://github.com/openai/codex/pull/67641)**：为 `/mcp login` 添加 TUI 服务器名称自动补全。  
2. **[#67635](https://github.com/openai/codex/pull/67635)**：预加载可见云端线程以减少延迟。  
3. **[#67512](https://github.com/openai/codex/pull/67512)**：在 TUI 分叉中保留工作区根目录。  
4. **[#67507](https://github.com/openai/codex/pull/67507)**：将 TUI 权限限定于活跃线程，修复覆盖泄漏。  
5. **[#67596](https://github.com/openai/codex/pull/67596)**：在禁用鼠标捕获时恢复 TUI 滚轮滚动。  
6. **[#67519](https://github.com/openai/codex/pull/67519)**：验证 `codex fork` 中的权限覆盖。  
7. **[#67597](https://github.com/openai/codex/pull/67597)**：修复 TUI Markdown 标题中的双向文本问题。  
8. **[#67501](https://github.com/openai/codex/pull/67501)**：停止为编辑器预测继承访问程序。  
9. **[#67523](https://github.com/openai/codex/pull/67523)**：在 `exec resume/fork` 提示中追加管道输入内容。  
10. **[#67617](https://github.com/openai/codex/pull/67617)**：为 TUI 控制中心添加 Vim 风格导航快捷键。  

---

#### **5. 热门讨论**  
**成果展示：**  
- **[#67469](https://github.com/openai/codex/discussions/67469)**：使用 Codex 验证攻击逻辑的 Three.js 格斗游戏。  
- **[#67609](https://github.com/openai/codex/discussions/67609)**：用于确定性战役的 AI 构建坦克控制器。  
- **[#67452](https://github.com/openai/codex/discussions/67452)**：`teamlead` 协调并行 Codex 任务并检查产物。  

**问答：**  
- **[#66591](https://github.com/openai/codex/discussions/66591)**：用 Claude + Codex 构建自治团队。  
- **[#67329](https://github.com/openai/codex/discussions/67329)**：调试 Astra 令牌超额计数问题。  

**创意提案：**  
- **[#37045](https://github.com/openai/codex/discussions/37045)**：开放智能体编排框架提案。  
- **[#67432](https://github.com/openai/codex/discussions/67432)**：更公平的促销配额重置机制。  

---

#### **6. 功能请求趋势**  
- **配额透明化**：实时用量看板与重置提醒。  
- **工具一致性**：本地/云端执行与权限对等。  
- **安全流程**：集成漏洞赏金与披露追踪。  

#### **7. 开发者痛点**  
- **沙箱不稳定**：Windows/macOS 沙箱重置中断工作流。  
- **用量统计**：缓存遗漏与配额超额消耗。  
- **守护进程可靠性**：长任务中 CLI 守护进程停滞。  

---  
*简报基于 2026-12-13 的 GitHub 活动生成。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区摘要 | 2026-12-13  

---  

## **今日重点**  
今日更新以关键修复为主：shell解析合规性优化（`#30748`）、Windows路径处理（`#30798`）和MCP协议转发（`#30801`）。子代理可靠性仍是热点话题，问题`#22323`暴露了目标状态报告中的严重缺陷。社区对AST感知工具（`#22745`）和沙盒化bash工作流（`#19873`）的讨论持续升温。  

---  

## **版本发布**  
**夜间版 [`v0.75.0-nightly.20261213.g2ecf9dce4`](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)**  
- 自动化版本更新，无显著变更记录。  

---  

## **热点问题**  

1. **[子代理错误上报终止为成功](https://github.com/google-gemini/gemini-cli/issues/22323)** (🔥14条评论)  
   关键缺陷：子代理触发`MAX_TURNS`后误报`GOAL`成功状态，导致故障被掩盖。社区警告其对CI管线的风险。  

2. **[bash工作流的操作系统沙盒化](https://github.com/google-gemini/gemini-cli/issues/19873)** (🚀9条评论)  
   提案通过零依赖沙盒利用Gemini原生bash亲和性。因安全性与开发体验平衡获高票支持。  

3. **[通用代理程序卡死](https://github.com/google-gemini/gemini-cli/issues/21409)** (🐛8条评论)  
   阻塞性问题：代理在创建文件夹时冻结。临时解决方案：禁用子代理委派。  

4. **[AST感知的文件读取](https://github.com/google-gemini/gemini-cli/issues/22745)** (🔍7条评论)  
   评估AST工具（如glyph/tilth）以实现精准代码导航的史诗级需求。潜在Token节省。  

5. **[浏览器代理会话恢复](https://github.com/google-gemini/gemini-cli/issues/22232)** (🌐7条评论)  
   请求对锁定的浏览器配置文件实行自动恢复而非快速失败。持久化用户优先级需求。  

6. **[工具膨胀触发400错误](https://github.com/google-gemini/gemini-cli/issues/24246)** (⚠️3条评论)  
   128项工具硬限制导致代理崩溃。社区呼吁动态作用域支持。  

7. **[临时脚本泛滥](https://github.com/google-gemini/gemini-cli/issues/23571)** (🧹4条评论)  
   模型随机分散临时文件。10+开发者报告清理难题。  

8. **[子代理轨迹在/chat share中可见性](https://github.com/google-gemini/gemini-cli/issues/22598)** (📊2条评论)  
   子代理步骤不可见导致调试困难。贡献者强调"对评估至关重要"。  

9. **[强制推送风险](https://github.com/google-gemini/gemini-cli/issues/22672)** (💥4条评论)  
   请求为破坏性git/DBA操作添加保护措施。`--force`使用量激增引发担忧。  

10. **[可后台运行的子代理](https://github.com/google-gemini/gemini-cli/issues/22741)** (⏳1条评论)  
    建议通过Ctrl+B将非阻塞任务（如linter）转入后台。  

---  

## **关键PR进展**  

1. **[对齐Shell解析与bash标准](https://github.com/google-gemini/gemini-cli/pull/30748)** (✅已合并)  
   修复注释/续行解析的极端案例，防止畸形命令执行。  

2. **[Windows路径大小写敏感性](https://github.com/google-gemini/gemini-cli/pull/30798)**  
   针对Windows版VSCode伴侣工具的关键修复。  

3. **[MCP协议转发](https://github.com/google-gemini/gemini-cli/pull/30801)**  
   确保HTTP传输在握手后接收协商版本。  

4. **[分页MCP提示](https://github.com/google-gemini/gemini-cli/pull/30797)**  
   修复分页提示的斜杠命令注册问题。  

5. **[混合轮次工具调用处理](https://github.com/google-gemini/gemini-cli/pull/30796)**  
   防止工具调用伴随文本时历史记录损坏。  

6. **[严格数字会话删除](https://github.com/google-gemini/gemini-cli/pull/30635)**  
   针对畸形会话索引的安全补丁。  

7. **[web_fetch超时设为120秒](https://github.com/google-gemini/gemini-cli/pull/30638)**  
   阻止重试循环导致代理挂起。  

8. **[终端设置支持JSONC](https://github.com/google-gemini/gemini-cli/pull/30632)**  
   添加VS Code键绑定注释/尾随逗号支持。  

9. **[敏感关键词静态检查](https://github.com/google-gemini/gemini-cli/pull/30634)**  
   修复Git路径在密钥检测中的引号问题。  

10. **[Null exitCode处理](https://github.com/google-gemini/gemini-cli/pull/30512)**  
    修正信号终止进程的沙盒启发式判定。  

---  

## **功能请求趋势**  
- **AST增强工具**（#22745, #22747）：精准代码读取/导航  
- **子代理并行化**（#18287）：共享内存/协作模型  
- **自愈工作流**：浏览器会话恢复（#22232）、git保护（#22672）  
- **本地代理人机工程**：后台运行（#22741）、通过`settings.json`发现（#18285）  

---  

## **开发者痛点**  
1. **子代理可靠性**：卡死（#21409）、误报（#22323）、委派机制差（#21968）  
2. **工具限制**：128项硬上限导致工作流崩溃（#24246）  
3. **文件污染**：临时脚本泛滥（#23571）  
4. **调试阻力**：`/bug`（#21763）和`/chat share`（#22598）缺失子代理上下文  

---  

🔍**[查看完整更新日志](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)** | 💬**[加入讨论](https://github.com/google-gemini/gemini-cli/discussions)**

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

### GitHub Copilot CLI 社区动态摘要 (2026-12-13)  

#### **今日亮点**  
Copilot CLI v1.0.126-3 版本面向部分用户推出 GPT-6.3 Astra 模型支持及可配置的推理摘要功能。身份验证问题在开放议题中占据主导，其中 Entra 代理登录和 Ubuntu 密钥环故障引发高度关注。  

#### **版本发布**  
**v1.0.126-3** ([发布链接](github.com/github/copilot-cli/releases/tag/v1.0.126-3))  
- **新增**：为符合条件的账户提供 GPT-6.3 Astra 模型选项；新增 `reasoningSummary` 设置（自动/简洁/详细/无）。  
- **改进**：JavaScript 语法高亮及编程工具调用的摘要生成。  

---  

#### **热点议题**（精选 7 项更新）  
1. **[#2165: Ubuntu 密钥环支持异常](github/copilot-cli/issues/2165)**  
   - **核心影响**：因文档过时及缺少 `secret-tool` 依赖导致 Linux 身份验证失败。  
   - **社区反馈**：24👍，9 条评论——企业级 Linux 工作流用户强烈要求修复。  

2. **[#2627: 可配置系统提示](github/copilot-cli/issues/2627)**  
   - **核心影响**：固定系统提示浪费 10% 上下文令牌，用户呼吁精简默认设置。  
   - **社区反馈**：27👍；开发者建议采用模块化提示提升效率。  

3. **[#5750: 托管设置竞态条件](github/copilot-cli/issues/5750)**  
   - **核心影响**：策略刷新时企业子代理会话崩溃，影响长时任务（如 CI/CD）。  
   - **社区反馈**：自动化场景下属于关键缺陷。  

4. **[#5743: Entra 代理登录未复用](github/copilot-cli/issues/5743)**  
   - **核心影响**：MCP OAuth 流程中强迫重复登录。  
   - **社区反馈**：源自 #4695 的分支问题，破坏 Azure DevOps 集成。  

5. **[#5754: 自定义模型权限缺陷](github/copilot-cli/issues/5754)**  
   - **核心影响**：因不支持 `minimal` 推理模式，CLI 拒绝有效工具请求。  
   - **社区反馈**：阻碍自托管模型采用。  

6. **[#5753: 计算机使用主机审批骚扰](github/copilot-cli/issues/5753)**  
   - **核心影响**：无界面模式下 SDK 应用触发无限 macOS 弹窗。  
   - **社区反馈**：亟需可信主机白名单功能。  

---  

#### **核心 PR 进展**  
*过去 24 小时无 PR 更新。*  

---  

#### **功能请求趋势**  
1. **降低令牌开销**：模块化系统提示（#2627）和轻量化工具定义的呼声高涨。  
2. **身份验证灵活性**：Ubuntu 密钥环修复（#2165）和 OAuth 复用（#5743）成焦点。  
3. **企业稳定性**：竞态条件修复（#5750、#5744）及策略健壮性需求。  

#### **开发者痛点**  
- **身份验证障碍**：Linux 流程故障和 Entra/MCP 登录问题干扰工作流。  
- **上下文浪费**：固定提示和工具定义压缩可用上下文空间。  
- **无界面模式限制**：审批骚扰阻碍 SDK 采用（#5753）。  

---  
*摘要生成自 [github/copilot-cli](github.com/github/copilot-cli)。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态简报 (2026-12-13)  

## 1. **今日要闻**  
Electron向Rune的迁移进程加速，PR [#70567](https://github.com/anomalyco/opencode/pull/70567) 完成了Rune monorepo的引入，同时关键修复涉及NVIDIA GLM模型推理机制([#70532](https://github.com/anomalyco/opencode/pull/70532))和V1配置迁移缺失项([#70570](https://github.com/anomalyco/opencode/pull/70570))。此外，`home_memory`功能向免费模型泄露私有数据的问题引发安全担忧([#67284](https://github.com/anomalyco/opencode/issues/67284))。  

## 2. **版本发布**  
*过去24小时内无新版本发布。*  

## 3. **热点问题**  
| 问题编号 | 影响 | 状态 |  
|-------|--------|--------|  
| [#67284](https://github.com/anomalyco/opencode/issues/67284) | `home_memory`向保留数据的免费模型发送用户主文件夹隐私数据 | 开放 (👎2) |  
| [#70550](https://github.com/anomalyco/opencode/issues/70550) | MacOS：受密码保护的不可达服务器耗尽Chromium加载器上限 | 开放 (已复现) |  
| [#56804](https://github.com/anomalyco/opencode/issues/56804) | 后台shell进程终止后仍显示"运行中"状态 | 开放 (已复现) |  
| [#70569](https://github.com/anomalyco/opencode/issues/70569) | OpenCode 2.x升级时静默跳过旧版`config.json` | 已通过[#70570](https://github.com/anomalyco/opencode/pull/70570)修复 |  
| [#66110](https://github.com/anomalyco/opencode/issues/66110) | 新会话偶尔加载默认模型而非配置模型 | 开放 (已复现) |  
| [#51241](https://github.com/anomalyco/opencode/issues/51241) | 免费模型的`shell`/`read`权限遭拒 | 开放 (已复现) |  
| [#70552](https://github.com/anomalyco/opencode/issues/70552) | 强制模型选择器同步引发高级用户不满 | 开放 (👎0) |  
| [#41121](https://github.com/anomalyco/opencode/issues/41121) | 中文开发者要求支持自定义安装路径(C盘空间危机) | 开放 |  
| [#50585](https://github.com/anomalyco/opencode/issues/50585) | 功能提案：支持跨项目组织的会话标签 | 开放 (👍2) |  
| [#70506](https://github.com/anomalyco/opencode/issues/70506) | Diff查看器显示错误的Git差异 | 开放 |  

## 4. **重要PR进展**  
| PR编号 | 描述 | 状态 |  
|----|-------------|--------|  
| [#70567](https://github.com/anomalyco/opencode/pull/70567) | Monorepo合并：Electron向Rune桌面端过渡 | 开放 |  
| [#70532](https://github.com/anomalyco/opencode/pull/70532) | 修复：NVIDIA GLM现遵循目录推理机制 | 开放 |  
| [#70544](https://github.com/anomalyco/opencode/pull/70544) | 新增`monitor`、`shell_output`、`task`分类账工具 | 开放 |  
| [#63637](https://github.com/anomalyco/opencode/pull/63637) | 实现模型咨询"顾问工具" | 开放 |  
| [#70570](https://github.com/anomalyco/opencode/pull/70570) | 修复：V2版本现可加载旧版V1的`config.json` | 开放 |  
| [#70568](https://github.com/anomalyco/opencode/pull/70568) | 文本界面：批量关闭会话标签命令 | 开放 |  
| [#70558](https://github.com/anomalyco/opencode/pull/70558) | 分阶段桌面升级绕过引擎强制更新 | 已关闭 |  
| [#70548](https://github.com/anomalyco/opencode/pull/70548) | 支持Foundry Claude提示词缓存 | 开放 |  
| [#70557](https://github.com/anomalyco/opencode/pull/70557) | 为Rune迁移提供Electron v2.5.1回退链接 | 开放 (暂缓) |  
| [#70553](https://github.com/anomalyco/opencode/pull/70553) | 订阅后自动跳过区域限制的Go模型 | 开放 |  

## 6. **功能请求趋势**  
- **会话管理**：标签系统(#50585)、标题自动再生(#69905)、侧边栏恢复(#70127)  
- **模型路由**：成本层级可视化(#70545)、顾问工具(#63631)  
- **桌面体验**：JetBrains风格面板最大化(#48661)、全屏视频(#70366)  
- **本地化支持**：自定义安装路径(#41121)  

## 7. **开发者痛点**  
- **权限问题**：免费模型的`shell`/`read`权限受限(#51241)  
- **升级稳定性**：静默配置迁移失败(#70569)、渲染器冻结(#70495)  
- **供应商限制**：GLM模型推理被忽略(#70531)、工具调用验证失败(#68861)  
- **数据泄露**：`home_memory`暴露隐私(#67284)  

*简报结束* // [完整活动日志](https://github.com/anomalyco/opencode)

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

### Pi社区简报 · 2026-12-13  

---

#### 1. **今日重点**  
性能优化是今日主导议题，多个PR（#7730、#9549）针对长会话的CPU瓶颈进行了修复。团队还优化了登录流程（#13013）并解决了TUI界面卡死的严重问题（#9410）。社区讨论聚焦于第三方工具VayliAI（会话路由）和Inspire（会话审查）。  

---

#### 2. **版本发布**  
*过去24小时内无新版本发布。*  

---

#### 3. **热门问题**  
1. **#4945 [连接可靠性]**  
   OpenAI-Codex/GPT-5.5会话间歇性卡在`Working...`状态且无报错（88条评论）。用户反馈可通过Escape键手动恢复，但数据丢失风险仍存。  
2. **#7730 [CPU占用过高]**  
   MacOS长上下文会话CPU使用率达100%（32条评论）。与PR #13060/#13064中未缓存的渲染相关。  
3. **#12076 [压缩静默失败]**  
   接近上下文限制时，Pi直接截断工具循环而未压缩（6条评论）。多步骤工作流的优先修复项。  
4. **#12965 [Google-AI缓存未命中]**  
   Gemini-4-Neon提示缓存命中率仅46%（8条评论）。影响企业用户成本效率。  
5. **#12648 [守护进程超时缺陷]**  
   静默看门狗机制误杀启动慢的守护进程（5条评论）。已在#13052中修复。  
6. **#9410 [Escape导致TUI卡死]**  
   大型会话中中断流式输出会引发60秒卡顿（5条评论）。根因调查中。  
7. **#12466 [OpenAI OAuth模型不匹配]**  
   ChatGPT登录界面显示未支持的模型（4条评论）。导致OAuth用户无法正常接入。  
8. **#13065 [GPT-6.3 Astra支持需求]**  
   请求开放Persistent Reasoning模式（2条评论）。体现用户对连续性功能的需求。  
9. **#13067 [maxTokens绕过问题]**  
   显式设置`maxTokens`会忽略模型上限（1条评论）。存在API配额超额风险。  
10. **#13050 [工具循环重试限制提案]**  
    建议对截断后的工具调用设置重试上限（2条评论）。避免无限压缩循环。  

---  

#### 4. **关键PR进展**  
1. **#13064:** 优化嵌套容器的TUI渲染连接（修复#7730的CPU峰值问题）。  
2. **#13052:** 延迟静默检查直至守护进程发送`hello`（修复#12648）。  
3. **#13060:** 缓存未更改的转录组件（解决#9549的重复渲染问题）。  
4. **#13059:** 将撤销步骤上限设为1,000以防止内存膨胀。  
5. **#13056:** 对非Mermaid文本跳过词法分析（解决#6665的Markdown开销）。  
6. **#13013:** 合并OAuth和API密钥路径以简化登录流程。  
7. **#13047:** 在日志中明确npm更新阻塞规则。  
8. **#13028/13033:** 修复`@file`补全的边缘情况（#12758）。  
9. **#13053:** 根据渲染成本限制帧率（缓解#7730/#9549问题）。  
10. **#13061:** 停止冗余的Box背景采样（优化TUI渲染效率）。  

---  

#### 5. **热议话题**  
- **成果展示:**  
  - **[VayliAI](#13049):** 支持成本感知任务分发的模型路由工具（3👍）。  
  - **[Inspire](#13071):** 支持接管操作的浏览器会话审查工具（1👍）。  
- **工具生态:**  
  - **[MCP Bridge](#13063):** 向编辑器MCP客户端暴露Pi会话（1👍）。  

---  

#### 6. **功能请求趋势**  
- **模型连续性:** 持久推理（#13065）与可靠压缩（#12076）需求。  
- **成本控制:** 缓存优化（#12965）与模型路由（#13049）。  
- **体验优化:** TUI性能（#7730）与中断处理（#9410）。  

#### 7. **开发者痛点**  
- **性能:** 长会话中的CPU/内存峰值（#7730、#9549）。  
- **工具可靠性:** 工具循环截断（#12076）与静默失败（#4945）。  
- **OAuth/API密钥体验:** 模型不匹配（#12466）与凭证处理（#11692）。  

---  
*简报生成自 [github.com/earendil-works/pi](https://github.com/earendil-works/pi)。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区周报 (2026-12-13)  

### **今日要闻**  
Qwen Code 社区重点提升了**托管智能体可靠性**和**会话管理**功能，修复了多个会话僵死问题（#20195, #17383）。性能优化成为主流提交，包括持久化 Rust 会话扫描器（#20147）和工作空间租约重试机制（#20253）。持续集成稳定性仍是挑战，高频失败用例持续引发讨论（#14724, #19676）。  

---

### **版本发布**  
*过去24小时内无新版本发布。*  

---

### **热点问题**  
1. **#14724** – [CI 网关故障](https://github.com/QwenLM/qwen-code/issues/14724) (715🔥)  
   主要测试管道因不明原因阻塞，间歇性故障持续数月后社区仍在定位根因。  

2. **#17383** – [会话僵死](https://github.com/QwenLM/qwen-code/issues/17383)  
   超时会话卡在 `RECOVERY_BLOCKED` 状态，缺乏用户恢复路径，标记为 P2 级托管智能体影响。  

3. **#20068** – [检查点恢复](https://github.com/QwenLM/qwen-code/issues/20068)  
   提议通过日志检查点实现托管会话恢复，降低冷启动延迟（5👍）。  

4. **#19386** – [ACP 协议对齐](https://github.com/QwenLM/qwen-code/issues/19386)  
   功能请求：统一托管智能体与守护进程的 ACP 协议（10 条讨论）。  

5. **#16320** – [SQL 扩展瓶颈](https://github.com/QwenLM/qwen-code/issues/16320)  
   控制平面 SQL 负载随会话历史增长，被标记为性能瓶颈（P2）。  

6. **#20297** – [内存写入豁免](https://github.com/QwenLM/qwen-code/issues/20297)  
   为隐私敏感场景新增会话级自动内存写入豁免功能。  

7. **#20163** – [异步钩子泄漏](https://github.com/QwenLM/qwen-code/issues/20163)  
   严重漏洞：异步钩子污染清理后的请求上下文（P2）。  

8. **#19676** – [TS 文件校验](https://github.com/QwenLM/qwen-code/issues/19676) (95💬)  
   CI 因 TypeScript 体积检查失败，新构建通过后可恢复暂准状态。  

9. **#18043** – [二进制溢出防护](https://github.com/QwenLM/qwen-code/issues/18043)  
   继承 #17875 的修复，防止微压缩场景下的 `web_fetch` 数据溢出。  

10. **#19608** – [会话扫描器模块化](https://github.com/QwenLM/qwen-code/issues/19608)  
    原生会话扫描架构重构提案（随 #20147 落地后关闭）。  

---

### **关键PR进展**  
1. **#20147** – [持久化 Rust 扫描器](https://github.com/QwenLM/qwen-code/pull/20147)  
   实现多路复用的 Rust 工作线程会话扫描，降低启动延迟。  

2. **#20253** – [工作空间租约重试](https://github.com/QwenLM/qwen-code/pull/20253)  
   新增外部工作空间初始租约重试机制，缓解配置超时问题。  

3. **#20310** – [NDJSON 帧整合](https://github.com/QwenLM/qwen-code/pull/20310)  
   统一会话扫描流的 NDJSON 处理逻辑，减少冗余。  

4. **#20306** – [消息物化优化](https://github.com/QwenLM/qwen-code/pull/20306)  
   本地提交时唤醒物化器，闲置扫描间隔从 100ms 延长至 1s。  

5. **#20217** – [用量汇总缓存](https://github.com/QwenLM/qwen-code/pull/20217)  
   持久化已验证用量汇总，实现转录追加高效恢复。  

6. **#20300** – [制品下载扩展](https://github.com/QwenLM/qwen-code/pull/20300)  
   支持托管/预览/快照制品的统一下载界面。  

7. **#20271** – [自动修复PR延迟优化](https://github.com/QwenLM/qwen-code/pull/20271)  
   通过复合轮次和批量复查优化 `/autofix-pr` 性能。  

8. **#20302** – [Markdown 图片代理](https://github.com/QwenLM/qwen-code/pull/20302)  
   经守护进程转发远程图片以强制同源安全策略。  

9. **#20292** – [定时任务隔离](https://github.com/QwenLM/qwen-code/pull/20292)  
   测试时采用独立会话隔离任务重试，避免交叉污染。  

10. **#20298** – [网页终端UX改进](https://github.com/QwenLM/qwen-code/pull/20298)  
    优化移动端 PR 监视器和操作标签的布局。  

---

### **功能请求趋势**  
- **会话管理**：内存豁免控制（#20297）、检查点恢复（#20068）。  
- **性能优化**：SQL 裁剪（#20215）、Rust 原生扫描器（#19608）。  
- **协议对齐**：托管/守护进程统一 ACP 端点（#19386）。  
- **安全加固**：SSRF防护图片代理（#20302）、二进制溢出防护（#18043）。  

---

### **开发者痛点**  
1. **CI 稳定性**：高频失败用例（#14724, #19676）扰乱工作流。  
2. **会话僵死**：恢复路径缺失（#17383, #20195）。  
3. **扩展瓶颈**：SQL 负载（#16320）和内存泄漏（#20163）。  
4. **工具缺口**：自动修复延迟控制（#20271）和空间租约重试（#20253）亟待完善。  

---  
*周报由 Qwen Code Analystbot 生成。改进建议请提交至[此处](https://github.com/QwenLM/qwen-code/issues)。*

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*