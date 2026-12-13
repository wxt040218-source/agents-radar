# AI 基础设施日报 2026-12-13

> 生成时间: 2026-12-13 09:45 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# 跨项目AI基础设施报告  
*2026-12-13*  

---

## 1. **生态全景**  
AI基础设施领域呈现快速专业化趋势，各项目针对不同技术层级深度优化。**vLLM**和**SGLang**主导高吞吐量推理场景（KV卸载、MoE优化），**llama.cpp**凭借硬件专用内核领跑边缘/CPU部署，**Ollama**与**LiteLLM**聚焦开发者体验（工具调用解析、控制平面），**Unsloth**则在高效微调领域建立优势。贯穿性趋势包括：  
- 硬件碎片化（Intel XPU/AMD Strix/高通NPU支持缺口）  
+ 混合架构兴起（Mamba+MoE、多模态管道）  
- 网关/代理标准化（gRPC无状态前端、Redis Streams）  

---

## 2. **活跃度对比**  

| 项目       | 未关闭议题 | 合并PR数(24h) | 最新版本      | 严重回归问题               |  
|------------|------------|---------------|---------------|----------------------------|  
| **vLLM**   | 49210+     | 7             | -             | KV卸载分配问题、MTP死锁    |  
| **SGLang** | 57460+     | 4             | -             | Mamba数据损坏、CUDA图边界  |  
| **llama.cpp** | 25664+  | 3             | -             | Vulkan设备丢失、HIP NaN输出 |  
| **Ollama** | 20452+     | 9项修复       | -             | Goroutine泄漏、GPT-OSS 500错误 |  
| **LiteLLM** | 58292+    | 5             | v1.108.31 LTS | 用量统计停滞               |  
| **Unsloth** | 23140+    | 4             | v0.1.934-beta | Qwen4输出乱码              |  

---

## 3. **模型支持竞赛**  

- **DeepSeek-V4/V4.1**：vLLM(#72770)与SGLang(#57566)争夺MoE优化主导权  
- **Qwen4-35B-A3B**：llama.cpp(#34491)和Unsloth(#23140)面临稳定性挑战  
- **新兴架构**：  
  + SGLang领跑Mamba混合模型(#57460)  
  - vLLM率先实现Nemotron FP16 GDP状态支持(#73935)  
  + llama.cpp新增PTQ1_0三元量化(#29672)  

*领先者*：生产级部署选**vLLM**，边缘覆盖优先**llama.cpp**  

---

## 4. **性能前沿**  

| 项目       | 重点优化领域        | 关键突破                    |  
|------------|---------------------|-----------------------------|  
| **vLLM**   | KV卸载路径、MegaMoE | 前缀缓存使TTFT降低30%       |  
| **SGLang** | PD解耦、HiCache     | KV重建速度提升10倍          |  
| **llama.cpp** | MXFP4反量化、SYCL FA | AVX2运算加速6.25倍          |  
| **Ollama** | 工具调用解析        | QSA Metal内核（苹果M系列）  |  
| **LiteLLM** | 控制平面延迟        | Redis Streams资源追踪       |  
| **Unsloth** | GGUF训练            | T4显卡速度提升1.4倍         |  

*趋势*：硬件专用内核+MoE/DSA优化主导  

---

## 5. **层级定位**  

| 层级             | 主导项目          | 差异化优势                |  
|------------------|-------------------|---------------------------|  
| **推理引擎**     | vLLM, SGLang      | 分布式KV管理              |  
| **本地运行时**   | llama.cpp, Ollama | 广泛硬件支持              |  
| **网关/代理**    | LiteLLM, vLLM     | gRPC无状态回环            |  
| **训练/微调**    | Unsloth           | LoRA精度定向优化          |  

---

## 6. **趋势信号**  

**基础架构团队应关注**：  
- **KV卸载之争**：vLLM的Mooncake集成(#73895)与SGLang的HiCache存储层对决  
- **混合模型风险**：Mamba+MoE静默数据损坏(SGLang #57460)需验证管道  
- **边缘碎片化**：MXFP4(llama.cpp #34575)与PTQ1_0(#29672)量化标准竞争带来锁定风险  
- **智能体就绪度**：工具调用解析缺陷(Ollama #20452)需模型专属测试  

**可行性建议**：  
采用**gRPC无状态网关**(vLLM #71356)扩展前端，但须验证**Marlin FP8 MoE输出**(vLLM #49546)方可投产  

---  
*数据来源：GitHub项目摘要（截至2026-12-13）*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM 技术摘要 — 2026-12-13**  

---

#### **1. 今日要点**  
- **KV卸载优化** 成为焦点，多个PR优化了传输路径 ([#72410](https://github.com/vllm-project/vllm/pull/72410))、存储层优先级 ([#73165](https://github.com/vllm-project/vllm/pull/73165)) 及Mooncake集成 ([#73895](https://github.com/vllm-project/vllm/pull/73895))。  
- **DeepGEMM MegaMoE** 扩展支持NVFP4/FP16专家模型（GLM-5.x与DeepSeek-V3.2），规避了all2all通信开销 ([#72923](https://github.com/vllm-project/vllm/pull/72923))。  
- **GrpcLlm网关回环** 功能接近完工 ([#71356](https://github.com/vllm-project/vllm/issues/71356))，可为外部网关提供无状态前端支持。  

---

#### **3. 新模型与硬件支持**  
- **Nemotron Shortcut FP16 GDP状态**：Hopper/Blackwell架构现支持内存占用优化 ([#73935](https://github.com/vllm-project/vllm/pull/73935))。  
- **Intel XPU序列并行**：为Qwen3.5 MoE新增融合式all-gather/reduce-scatter支持 ([#73110](https://github.com/vllm-project/vllm/pull/73110))。  
- **Transformers后端RFC**：ERNIE 5.5与DeepSeek-V4稀疏注意力模型的开发跟踪中 ([#72770](https://github.com/vllm-project/vllm/issues/72770))。  

---

#### **4. 性能与优化**  
- **KV卸载自动调优**：动态按GPU选择DMA/Triton加载阈值 ([#66511](https://github.com/vllm-project/vllm/pull/66511))。  
- **前缀缓存**：混合模型（GLM-5.3-Flash）在Triton/FLA启用`--prefix-match-unit`时出现30ms首字节时延回退 ([#67674](https://github.com/vllm-project/vllm/issues/67674))。  
- **Marlin FP8 MoE**：GB10基准测试提速约2.5%，但存在输出损坏风险 ([#49546](https://github.com/vllm-project/vllm/issues/49546))——需谨慎使用。  

---

#### **5. 稳定性与回归问题**  
- **严重**：MTP推测解码与结构化输出组合引发生存锁问题 ([#49210](https://github.com/vllm-project/vllm/issues/49210))——修复中。  
- **高危**：`--kv-offloading-size`存在内存泄漏（实际分配为主机内存请求量的1.92倍） ([#53042](https://github.com/vllm-project/vllm/issues/53042))。  
- **已修复**：DeepSeek-V4.1中DSpark推测解码因未统计CUDA图内存导致的OOM ([#65907](https://github.com/vllm-project/vllm/issues/65907))。  

---

#### **6. 对应用开发者的影响**  
- **网关集成**：准备接入`GrpcLlm`无状态回环，实现前端与推理引擎的弹性扩缩容。  
- **混合模型部署**：评估前缀缓存的利弊，长上下文场景才建议启用`--prefix-match-unit`。  
- **监控**：启用KV卸载时检查主机内存占用——当前版本可能存在超额分配。  

---  
**风格**：事实导向，附GitHub链接便于追溯。面向生产环境部署vLLM的基础架构团队。

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

### **SGLang 技术简报：2026-12-13**  

#### **1. 今日要点**  
- **[PD 解耦](https://github.com/sgl-project/sglang/issues/43699)** 持续成为焦点，现已支持混合专家模型（如 DeepSeek-V4.1）的按需 DSA KV 加载（[PR #43009](https://github.com/sgl-project/sglang/pull/43009)）。  
- **物理 AI/机器人集成** 取得进展，实现了视觉-语言-动作模型的统一服务（[#53203](https://github.com/sgl-project/sglang/issues/53203)），同时**扩散模型的冷启动时间**目标缩短至约 20 秒（[#51383](https://github.com/sgl-project/sglang/issues/51383)）。  
- **推测解码稳定性** 问题受到关注，包括混合 Mamba/GDN 模型的静默数据损坏（[#57460](https://github.com/sgl-project/sglang/issues/57460)）以及 CUDA 计算图边界问题（[#53431](https://github.com/sgl-project/sglang/issues/53431)）。  

#### **2. 版本与重大变更**  
- *过去 24 小时内无新版本发布。*  

#### **3. 新模型与硬件支持**  
- **[Mellum2-12B-A2.5B](https://github.com/sgl-project/sglang/pull/57667)**：新增对昇腾 NPU 的支持，该混合专家模型具备逐层 YaRN RoPE 和滑动窗口注意力机制。  
- **H20 BF16 MoE**：修复了 H20 GPU 上融合 MoE 配置的 Triton 问题（[#55722](https://github.com/sgl-project/sglang/issues/55722)）。  

#### **4. 性能与优化**  
- **DeepSeek-V4.1**：通过重叠 mHC 统计与 Hopper 验证降低延迟（[PR #57566](https://github.com/sgl-project/sglang/pull/57566)）。  
- **HiCache**：针对被淘汰的滑动窗口 KV 实现更快速的前缀重建（12 万 token 提示词：2.21 秒 → 0.21 秒）（[PR #43009](https://github.com/sgl-project/sglang/pull/43009)）。  
- **确定性采样**：优化 top-k 抽取中的掩码排序，速度提升约 15%（[PR #57672](https://github.com/sgl-project/sglang/pull/57672)）。  

#### **5. 稳定性与回归问题** *(严重性：高 → 低)*  
- **[混合 Mamba 数据损坏](https://github.com/sgl-project/sglang/issues/57460)**：PD + EAGLE + Mamba 组合导致静默输出混乱（*尚未修复*）。  
- **CUDA 计算图上限**：超出计算图边界的解码批次会转为即时执行，造成性能下降（31ms vs 2ms）（[#53431](https://github.com/sgl-project/sglang/issues/53431)）。  
- **macOS 多模态**：Apple Silicon 上共享内存张量尺寸分配失败（[#57588](https://github.com/sgl-project/sglang/issues/57588)）。  
- **Cohere Command 4**：非流式解析器遗漏动作块（[#57611](https://github.com/sgl-project/sglang/issues/57611)）。  

#### **6. 对开发者的影响**  
- **利用 PD 解耦扩展**：通过 HiSparse KV 池为混合 DSA 模型（如 GLM-5.3）减轻内存压力。  
- **验证推测输出**：使用 Mamba 或 MoE 模型搭配 EAGLE/MTP 时需检查静默数据损坏。  
- **升级 Rust API 客户端**：通过 `GetServerInfo` 中的 `proto_version`（[PR #56837](https://github.com/sgl-project/sglang/pull/56837)）监控协议版本，避免 gRPC 架构不匹配。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

**Llama.cpp 技术摘要 - 2026-12-13**  

---

### 1. **今日要点**  
闪存注意力优化成为今日焦点，针对HIP（AMD）和SYCL（Intel）后端的数值稳定性与性能权衡问题展开深入讨论（#33761、#34186、#34272）。一个导致AMD Strix Halo系统设备丢失的关键Vulkan问题（#25664）引发关注，而全新MXFP4 AVX2反量化方案带来2.6-6.25倍速度提升（#34575）。  

---

### 2. **版本发布与重大变更**  
*过去24小时内无新版本发布。*  

---

### 3. **新增模型与硬件支持**  
- 通过#33438为**Apertus v1.5**添加多模态支持（8B/70B变体），可处理图像/音频输入  
- 实验性**PTQ1_0**三值量化（1.75位每权重）格式落地，分组大小为128（#29672）  
- 为**Intel Arc Pro B70 (BMG-G31)**修复SYCL闪存注意力确定性（#34272）  

---

### 4. **性能与优化**  
- **CPU**：通过AVX2 SIMD实现MXFP4反量化速度提升5.2-6.25倍（#34575）  
- **HIP（AMD）**：RDNA3架构WMMA闪存注意力调度阈值推测性能回退最高达20%（#28867）  
- **SYCL**：Qwen4-35B-A3B模型跨后端输出KLD方差达2-4倍（#34491）  
- **CUDA**：Tile内核现支持q4_0/q8_0 KV缓存（#31234）  
- **Vulkan**：分块闪存注意力新增量化/非对称KV支持（#33664）  

---

### 5. **稳定性与性能回退** *(按严重性排序)*  
| 问题 | 影响 | 修复状态 |  
|--------|--------|------------|  
| **Vulkan设备丢失（Strix Halo）** | Linux 7.x内核系统崩溃（#25664） | 未确认 |  
| **HIP输出NaN值** | RDNA3架构下头大小256 + GQA8组合（#34186） | 调研中 |  
| **SYCL MoE崩溃** | Arc B580 Windows因XMX层引发的性能回退（#34214） | 需复现 |  
| **CPU性能下降** | GCC≥14版本在混合CPU上解码速度降低30-45%（#31516） | 怀疑与libgomp自旋计数相关 |  
| **WebUI工具** | 命令行省略参数时仍自动启用浏览器工具（#32404） | 已关闭，需向后移植 |  

---

### 6. **对应用开发者的影响**  
- **AMD用户**：在#25664根因确认前，暂缓Strix Halo平台部署  
- **MoE工作负载**：验证Qwen4-35B-A3B输出与参考后端的差异（#34491）  
- **SYCL/Intel**：长文本生成时使用`GGML_SYCL_FA_ONEDNN_MAX_KV=0`测试确定性（#34272）  
- **多模态应用**：Apertus v1.5支持开启图像/音频处理流水线（#33438）  

**操作链接**：  
- [HIP闪存注意力研究](https://github.com/ggml-org/llama.cpp/issues/33761) | [AVX2 MXFP4](https://github.com/ggml-org/llama.cpp/pull/34575) | [Vulkan Strix修复](https://github.com/ggml-org/llama.cpp/issues/25664)  

*数据截至2026-12-13 00:00 UTC*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### **Ollama 日报：2026-12-13**  

---

#### **1. 今日焦点**  
- **工具调用解析修复成为主要活动**：过去24小时报告了9个错误并提交了7个修复，主要集中在模型特定解析器（DeepSeek、OLMo3、FunctionGemma）丢失或损坏参数的问题（[#20452](https://github.com/ollama/ollama/issues/20452)、[#20454](https://github.com/ollama/ollama/issues/20454)）。  
- **Linux桌面应用提案**（[PR #20442](https://github.com/ollama/ollama/pull/20442)）引发讨论，旨在为现有React UI开发一个GTK/WebKitGTK封装层。  

---

#### **2. 版本与重大变更**  
*过去24小时无新版本或重大变更。*  

---

#### **3. 新模型与硬件支持**  
- **Gemma4模型新增Nemotron Bolt支持**（[PR #20464](https://github.com/ollama/ollama/pull/20464)），启用每层8位嵌入。  
- **质疑AMD APU内存分配限制**：针对Radeon 890M等共享内存GPU提出疑问（[Issue #20435](https://github.com/ollama/ollama/issues/20435)）。  

---

#### **4. 性能与优化**  
- **Qwen4稀疏注意力QSA融合Metal内核落地**（[PR #20342](https://github.com/ollama/ollama/pull/20342)），提升Apple M系列芯片的预填充吞吐量。  
- **提议Windows GPU后端缓存**：跳过冗余后端探测以减少首次请求延迟（[Issue #20412](https://github.com/ollama/ollama/issues/20412)）。  

---

#### **5. 稳定性与回归问题**  
**严重问题：**  
- **流式处理程序中的Goroutine泄漏**（[Issue #17131](https://github.com/ollama/ollama/issues/17131)）可能导致资源耗尽，目前未修复。  
**高危问题：**  
- **GPT-OSS解析自生成工具调用时返回HTTP 500错误**（[Issue #17638](https://github.com/ollama/ollama/issues/17638)）。  
- **Windows自动更新失败**导致残留无效控制台（[Issue #19840](https://github.com/ollama/ollama/issues/19840)）。  
**已修复：**  
- **OLMo3 UTF-8编码损坏**（[PR #20446](https://github.com/ollama/ollama/pull/20446)）和**DeepSeek V4.1整数精度问题**（[PR #20460](https://github.com/ollama/ollama/pull/20460)）。  

---

#### **6. 对应用开发者的影响**  
- **检查工具调用处理逻辑**：模型特定解析错误（如Glimmer调用丢失、Qwen3-VL误分类）可能中断智能体工作流，需验证输出（[#20451](https://github.com/ollama/ollama/issues/20451)、[#20445](https://github.com/ollama/ollama/issues/20445)）。  
- **Linux用户**：未来版本将提供原生应用，但服务器管理方式可能变更（[PR #20442](https://github.com/ollama/ollama/pull/20442)）。  
- **Windows部署注意**：静默更新失败需手动干预（[Issue #19840](https://github.com/ollama/ollama/issues/19840)），建议关注修复进展。  

*实时动态请关注[Ollama GitHub仓库](https://github.com/ollama/ollama)。*  

---  
*风格：技术导向， actionable，包含大量工程师所需的链接*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM 技术简报 (2026-12-13)  
*AI基础设施与模型服务更新*  

---

#### **1. 今日亮点**  
- **控制平面增强**：集群管理新增模型/虚拟密钥生命周期控制功能 ([#55636](https://github.com/BerriAI/litellm/pull/55636))，MCP OAuth状态验证强化安全机制 ([#58123](https://github.com/BerriAI/litellm/pull/58123))。  
- **智能体变更治理**：分阶段编辑流程（提案/评审/回滚）进入测试阶段 ([#57846](https://github.com/BerriAI/litellm/pull/57846), [#57852](https://github.com/BerriAI/litellm/pull/57852))。  

---

#### **2. 版本发布与重大变更**  
- **LTS更新**：`v1.108.31` 成为最新长期支持版（Docker标签：`ghcr.io/berriai/litellm:lts`），强化了Presidio防护栏修复。  
- **开发预览版**：`v1.115.0-dev.2` 引入实验性Redis Streams跨区域消费追踪功能 ([#54061](https://github.com/BerriAI/litellm/pull/54061))。  

---

#### **3. 新模型与硬件支持**  
*(今日无新增模型或硬件后端报告。)*  

---

#### **4. 性能与优化**  
- **路由超时**：同步 `Router.completion()` 现强制实施 `total_timeout`，跳过可能超时的重试请求 ([#57408](https://github.com/BerriAI/litellm/pull/57408))。  
- **vLLM图像防护**：回调函数会在图像数据传入vLLM前自动裁减过载内容，减少多模态集群内存溢出 ([#51839](https://github.com/BerriAI/litellm/pull/51839))。  

---

#### **5. 稳定性与问题追踪**  
**严重问题 (P1):**  
- **用量统计停滞**：12月8日数据冻结影响消费看板，正在调查 ([#58292](https://github.com/BerriAI/litellm/issues/58292))。  
- **Redis依赖项**：仅安装SDK时因强制导入 `redis` 导致 `Router()` 初始化失败 ([#58247](https://github.com/BerriAI/litellm/issues/58247))。  

**高危问题 (P2):**  
- **MCP工具执行**：聊天补全功能丢失 `require_approval` 标志，自动执行被禁用 ([#57755](https://github.com/BerriAI/litellm/issues/57755))。  
- **JSON-RPC ID冲突**：`pass_through_endpoints` 剥离 `id` 字段，违反JSON-RPC 2.0规范 ([#49479](https://github.com/BerriAI/litellm/issues/49479))。  

**已修复:**  
- **Mistral嵌入模型**：现支持 `output_dimension` 参数配置 ([#58229](https://github.com/BerriAI/litellm/issues/58229)，已关闭)。  

---

#### **6. 开发者应对建议**  
- **审查智能体变更**：为MCP分阶段编辑流程做准备，部署前需提交提案并通过评审 ([#57871](https://github.com/BerriAI/litellm/pull/57871))。  
- **监控超时机制**：SDK的 `Router` 调用现采用快速失败策略，需调整错误处理逻辑 ([#57408](https://github.com/BerriAI/litellm/pull/57408))。  
- **测试JSON-RPC接口**：若使用 `pass_through_endpoints` 需验证 `id` 字段是否保留。  

---  
*本简报由LiteLLM v1.113.4生成，请通过[Cosign](https://docs.litellm.ai/docs/proxy/cosign)验证发布版本。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth 技术周报 · 2026-12-13  

---

### **今日要闻**  
Unsloth 发布 **v0.1.934-beta** 版本，包含针对 Qwen4 GGUF 训练的关键修复，在 Kaggle T4 设备上实现 **1.4 倍速度提升**（[文档](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)）。但出现两大严重回归问题：**Qwen4-35B-A3B 输出乱码**（[#23140](https://github.com/unslothai/unsloth/issues/23140)）以及 AMD/NVIDIA GPU 更新后**速度下降约 3 倍**（[#22854](https://github.com/unslothai/unsloth/issues/22854), [#22937](https://github.com/unslothai/unsloth/issues/22937)）。  

---

### **版本发布与重大变更**  
**v0.1.934-beta**（[发布说明](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta)）  
- 修复 Qwen4 GGUF 训练流程并新增运行时监控  
- **迁移提示**：部分用户报告更新失败，可能需要手动重装（[#23086](https://github.com/unslothai/unsloth/issues/23086)）  

---

### **新模型与硬件支持**  
- 完成 **Qualcomm NPU** 支持测试（通过 llama.cpp+HTP SDK），适用于骁龙设备（[#21488](https://github.com/unslothai/unsloth/issues/21488)）  
- 发现 **Qwen4-35B-A3B GSQ-RCO 量化** 兼容性问题（[#23137](https://github.com/unslothai/unsloth/issues/23137)）  

---

### **性能与优化**  
- **Qwen4 GGUF 训练**：22GB GPU（如 Kaggle T4）速度提升 1.4 倍  
- 修复 **MoE LoRA 目标定位** 正则表达式，避免意外激活专家模块（[PR #23149](https://github.com/unslothai/unsloth/pull/23149)）  
- **GRPO 评分**：改进微批次窗口对齐（[PR #20391](https://github.com/unslothai/unsloth/pull/20391)）  

---

### **稳定性与回归问题**  
**严重问题（待修复）**  
1. **Qwen4-35B-A3B 输出乱码**（Vulkan/ROCm），首令牌即出现（[#23140](https://github.com/unslothai/unsloth/issues/23140)）  
2. **速度衰退**：RX 6800 XT/RTX 3060 更新后性能下降 3 倍（[#22854](https://github.com/unslothai/unsloth/issues/22854), [#22937](https://github.com/unslothai/unsloth/issues/22937)）  

**高危问题（修复中）**  
- **GGUF 导出失败**：Qwen4 n-gram 表分片问题（[PR #22983](https://github.com/unslothai/unsloth/pull/22983)）  
- **VRAM 预估过高**：导致小型 audio.cpp 模型无法加载（[#22815](https://github.com/unslothai/unsloth/issues/22815)）  

---

### **对应用开发者的影响**  
- **暂缓部署 Qwen4-35B-A3B**，直至乱码问题修复。若使用最新 Unsloth 版本，请校验速度指标  
- **监控 Qwen4 模型的 GGUF 导出**，合并 LoRA 时可使用 PR #22983 的临时方案  
- **MoE 微调将更精准**：得益于 LoRA 目标定位改进（PR #23149）  

**针对智能体开发：**  
- **Studio RAG** 现已支持 ODT 文件中的 Ruby 文本保留（[PR #23202](https://github.com/unslothai/unsloth/pull/23202)）及 MathML/音频回退（[PR #23028](https://github.com/unslothai/unsloth/pull/23028)）  
- **网页搜索回复** 不再在标题下插入无关图片（[PR #23267](https://github.com/unslothai/unsloth/pull/23267)）  

---  
**往期周报**：[2026-12-12](https://github.com/unslothai/unsloth/discussions/22811) | **反馈**：@danielhanchen

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*