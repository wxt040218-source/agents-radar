# AI 基础设施日报 2026-12-14

> 生成时间: 2026-12-14 10:12 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# **AI基础设施生态报告 — 2026-12-14**  
*跨项目对比：推理引擎、模型服务与微调框架*  

---

## **1. 生态概览**  
2026年末的AI基础设施领域呈现三大趋势：  
- **多模态加速**：vLLM和SGLang等项目正优先优化视觉Transformer（ViT），例如采用CUDA图技术提升OCR性能，以支持Qwen3-VL和DeepSeek-V4.1-Flash等模型。  
- **硬件碎片化**：AMD ROCm（RDNA4）、Intel XPU和RISC-V后端逐渐兴起，但在混合CPU/GPU工作流中稳定性问题仍存（如Ollama的APU适配问题）。  
- **专业化分工**：vLLM与SGLang主导高吞吐量服务，llama.cpp和Unsloth则专注于通过量化和混合专家（MoE）优化实现边缘/本地部署，LiteLLM通过统一路由整合异构后端。  

---

## **2. 活跃度对比**  
| **项目**      | **未解决问题**（严重） | **合并PR数** | **最近发布**       |  
|---------------|-----------------------|-------------|--------------------|  
| **vLLM**      | 5（1 🔴）            | 8           | 无（上次：1天前）  |  
| **SGLang**    | 11（2 🔴）           | 4           | 无（上次：3天前）  |  
| **llama.cpp** | 14（2 🔴）           | 6           | 无（上次：2天前）  |  
| **Ollama**    | 5（1 🔴）            | 5           | 无（上次：4天前）  |  
| **LiteLLM**   | 3（1 🔴）            | 3           | 无（上次：1周前）  |  
| **Unsloth**   | 7（2 🔴）            | 4           | 无（上次：5天前）  |  

**关键结论**：llama.cpp和SGLang的积压问题最多，折射出SYCL/Vulkan/AMD等硬件支持挑战；LiteLLM低活跃度反映其网关/抽象层已趋成熟。  

---

## **3. 模型支持竞赛**  
| **项目**      | **新增模型支持**                          | **架构突破**                              |  
|---------------|------------------------------------------|------------------------------------------|  
| **vLLM**      | DeepSeek-V4.1-Flash、GLM-5.3-Flash、Kimi K2.5 | HiSparse+KV卸载、MegaAttention内核       |  
| **SGLang**    | DeepSeek-V4.1、Step-3.5/3.7-Flash（Xeon） | 平头哥PPU路线图、寒武纪MLU提案           |  
| **llama.cpp** | IBM Granite Docling V2、Qwen4-exp MoE    | RISC-V RVV指令集VLEN 512/1024修复        |  
| **Ollama**    | Qwen4 NVFP4 PLE、Gemma4工具渲染          | Apple Silicon专用Metal MXFP8内核         |  
| **Unsloth**   | MiniMax-H3-Image、Qwen4 ROCm优化         | AMD NPU/iGPU混合执行方案                 |  

**领先者**：**vLLM**在尖端模型（稀疏/混合架构）支持上领先，llama.cpp与Ollama则深耕边缘/小众场景。  

---

## **4. 性能前沿**  
- **KV缓存**：vLLM与Unsloth凭借分配优化（V1调度器性能提升30%）和ROCm适配（Qwen4速度提升4.8倍）领先。  
- **批处理**：SGLang的预填充块共享（[#54949](https://github.com/sgl-project/sglang/pull/54949)）与llama.cpp的SYCL MoE MMVQ（[#33903](https://github.com/ggml-org/llama.cpp/pull/33903)）提升了并发能力。  
- **量化**：Ollama的Metal MXFP8与llama.cpp的q8_0/q4_0/f8_e4m3反量化融合（[#31802](https://github.com/ggml-org/llama.cpp/pull/31802)）降低了内存开销。  
- **分布式服务**：LiteLLM的路由重试修复（[#58434](https://github.com/BerriAI/litellm/issues/58434)）增强了多云可靠性。  

---

## **5. 层级定位**  
| **层级**            | **主导项目**        | **核心方向**                              |  
|---------------------|--------------------|------------------------------------------|  
| **服务引擎**        | vLLM、SGLang       | 高吞吐量多模态调度                       |  
| **本地运行时**      | llama.cpp、Ollama  | 边缘/量化推理（Metal、SYCL）             |  
| **网关/代理**       | LiteLLM            | 多供应商路由与成本优化                   |  
| **微调框架**        | Unsloth            | LoRA/QLoRA优化与开发工具集成             |  

**缺口**：除Unsloth的ROCm方案外，**分布式训练**领域仍缺乏成熟支持。  

---

## **6. 趋势信号**  
1. **Rust浪潮**：vLLM试验性Rust前端（[#44280](https://github.com/vllm-project/vllm/issues/44280)）预示低延迟服务栈的技术转向。  
2. **硬件适配阵痛**：AMD ROCm（RDNA4）与Intel XPU支持进展显著但欠稳定，需验证后端兼容性（参考Ollama的[#20435](https://github.com/ollama/ollama/issues/20435)）。  
3. **多模态瓶颈**：ViT CUDA图（vLLM）与SGLang扩散模型优化（[#53203](https://github.com/sgl-project/sglang/issues/53203)）是OCR/机器人场景的关键突破点。  
4. **成本管控**：LiteLLM的令牌限额（[#48772](https://github.com/BerriAI/litellm/pull/48772)）与Grid AI集成（[#39907](https://github.com/BerriAI/litellm/pull/39907)）回应了定价透明化需求。  

**行动建议**：数据中心场景首选vLLM/SGLang，边缘计算侧重llama.cpp/Ollama，AMD用户需跟踪Unsloth的ROCm修复进展。  

---  
*报告基于2026-12-14的GitHub活动生成。深度分析请订阅项目专属简报。*

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM 技术动态摘要 — 2026-12-14**  

#### **1. 今日亮点**  
- Rust 前端对等开发加速（[#44280](https://github.com/vllm-project/vllm/issues/44280)），现可实验性替代 Python 作为 API 服务器。  
- KV 缓存管理重大优化落地（[#74222](https://github.com/vllm-project/vllm/pull/74222)），消除 V1 调度器热路径中的冗余分派和内存分配。  
- 视觉Transformer（ViT）CUDA图支持取得进展（[#38175](https://github.com/vllm-project/vllm/issues/38175)），目标支持Qwen3-VL、Kimi K2.5等多模态模型。  

#### **2. 版本与重大变更**  
*过去24小时内无新版本发布。*  

#### **3. 新模型与硬件支持**  
- **DeepSeek-V4.1-Flash** 支持趋近完善（[#57448](https://github.com/vllm-project/vllm/issues/57448)），已完成MegaAttention内核集成与稀疏逻辑索引器。  
- **GLM-5.3-Flash** 混合模型新增HiSparse+KV卸载支持（[#73859](https://github.com/vllm-project/vllm/issues/73859)），支持MLA+KDA层的前缀缓存。  
- **XPU** W4A16量化修复（[#72563](https://github.com/vllm-project/vllm/pull/72563)）允许4比特模型中的8比特层（如`lm_head`）运行。  

#### **4. 性能与优化**  
- **KV缓存效率**：V1调度器单步开销最高降低**30%**（[#74222](https://github.com/vllm-project/vllm/pull/74222)）。  
- **ViT CUDA图**：PaddleOCR-VL编码器图（[#74223](https://github.com/vllm-project/vllm/pull/74223)）降低OCR任务的首Token延迟。  
- **确定性Top-K**：修复稀疏MLA模型的并列Token排序问题（[#74070](https://github.com/vllm-project/vllm/pull/74070)）。  

#### **5. 稳定性与退化问题** （**🔴 严重** → **🟡 轻微**）  
- **🔴 HiSparse KV卸载**在混合模型中丢失前缀命中（[#72828](https://github.com/vllm-project/vllm/issues/72828)）。  
- **🟠 ROCm RDNA4** 在Qwen3.8-27B上冷预填充速度退化（较热状态慢18倍）（[#72840](https://github.com/vllm-project/vllm/issues/72840)）。  
- **🟡 Gemma4推测解码**在aarch64 GPU上崩溃（[#48848](https://github.com/vllm-project/vllm/issues/48848)，已修复）。  

#### **6. 对应用开发者的影响**  
- **Rust采用**：可尝试Rust前端（[#44280](https://github.com/vllm-project/vllm/issues/44280)）用于低延迟服务，但需等待功能完全对等。  
- **多模态延迟**：ViT CUDA图（[#38175](https://github.com/vllm-project/vllm/issues/38175)）将显著降低OCR/视觉任务的图像处理开销。  
- **混合模型注意**：在GLM-5.3部署中若结合HiSparse与卸载（[#72828](https://github.com/vllm-project/vllm/issues/72828)），需验证前缀缓存行为。  

---  
*摘要生成于2026-12-14的GitHub活动。实时更新请订阅[vLLM的RSS源](https://github.com/vllm-project/vllm/releases.atom)。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

以下是 **SGLang 2026-12-14** 的技术报告结构化摘要：

---

### 1. **今日要闻**  
- **CI测试稳定性问题**成为焦点，Issue [#42752](https://github.com/sgl-project/sglang/issues/42752) 中关于NVIDIA PR维护失败的讨论已达404条评论。  
- **物理AI/机器人路线图**取得进展 ([#53203](https://github.com/sgl-project/sglang/issues/53203))，通过SGLang Diffusion框架整合视觉-语言-动作策略与世界模型。  
- **AMD消费级GPU支持** ([#30599](https://github.com/sgl-project/sglang/issues/30599)) 获热议，提案计划将RDNA3/RDNA4架构支持扩展至数据中心Instinct芯片之外。  

---

### 2. **版本与破坏性变更**  
*过去24小时内无新版本或破坏性变更。*  

---

### 3. **新模型与硬件支持**  
- **平头哥PPU**（震武810/M890P）支持路线图 ([#37519](https://github.com/sgl-project/sglang/issues/37519)) 瞄准大语言模型与图计算工作负载。  
- **寒武纪MLU**后端提案 ([#45615](https://github.com/sgl-project/sglang/issues/45615)) 寻求上游集成。  
- **英特尔至强CPU**现已支持Step-3.5/3.7-Flash架构 ([PR #56379](https://github.com/sgl-project/sglang/pull/56379))。  

---

### 4. **性能与优化**  
- **DeepSeek-V4.1优化**：融合注意力元数据刷新机制 ([PR #56495](https://github.com/sgl-project/sglang/pull/56495)) 与SM103a超连接内核 ([PR #56577](https://github.com/sgl-project/sglang/pull/56577)) 目标降低10-15%延迟。  
- **预填充块共享** ([PR #54949](https://github.com/sgl-project/sglang/pull/54949)) 减少高并发场景下的冗余计算。  
- **Vidu-S3 Mini**服务器测试落地 ([PR #56317](https://github.com/sgl-project/sglang/pull/56317))，验证端到端媒体流水线。  

---

### 5. **稳定性与回归问题**  
- **严重**：调度器`double free`崩溃 ([#42508](https://github.com/sgl-project/slang/issues/42508)) 导致服务永久挂起（尚无修复方案）。  
- **高危**：HiCache的**L3存储配额**冲突 ([#47021](https://github.com/sgl-project/slang/issues/47021)) 可能引发共享文件系统缓存损坏。  
- **中危**：**混合GDN缓存漂移** ([#41351](https://github.com/sgl-project/slang/issues/41351)) 影响分支重复评分（可复现）。针对**语法/位掩码**损坏的修复 ([#57735](https://github.com/sgl-project/slang/issues/57735)) 仍在进行。  

---

### 6. **对应用开发者的影响**  
- **暂缓NVIDIA PR维护**，直至CI稳定性问题 ([#42752](https://github.com/sgl-project/slang/issues/42752)) 解决。  
- **物理AI栈应用**：可通过SGLang Diffusion框架 ([#53203](https://github.com/sgl-project/slang/issues/53203)) 开始多模态智能体原型开发。  
- **监控HiCache L3**：若使用共享存储，建议显式配置配额 ([#47021](https://github.com/sgl-project/slang/issues/47021))。  

---

**风格说明**：内链确保直接可操作性，问题按严重性分级标注。如需深入解析某个板块请告知。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **llama.cpp 摘要 - 2026-12-14**  

---

#### **1. 今日亮点**  
- **性能聚焦**：重大CUDA优化落地（如BF16 RMS_NORM加速、为flash-attention融合KV反量化[#31802](https://github.com/ggml-org/llama.cpp/pull/31802)），同时SYCL改进MoE MMVQ多令牌支持[#33903](https://github.com/ggml-org/llama.cpp/pull/33903)）。  
- **稳定性问题**：Vulkan下错位的`MUL_MAT_ID`已修复[#34679](https://github.com/ggml-org/llama.cpp/pull/34679)），但FP8 KV缓存崩溃问题持续存在[#32315](https://github.com/ggml-org/llama.cpp/issues/32315)）。  
- **研究**：提出Vulkan稀疏提示的Flash Attention方案[#33836](https://github.com/ggml-org/llama.cpp/issues/33836)），调研AMD HIP注意力限制问题[#33761](https://github.com/ggml-org/llama.cpp/issues/33761)）。  

---

#### **2. 版本与重大变更**  
*过去24小时内无新版本发布。*  

---

#### **3. 新模型与硬件支持**  
- **模型**：新增IBM Granite Docling V2（2B/500M）转换与推理支持[#33607](https://github.com/ggml-org/llama.cpp/pull/33607)）。  
- **后端**：  
  - SYCL支持BF16 GEMV及张量置换[#34671](https://github.com/ggml-org/llama.cpp/pull/34671)）。  
  - 修复RISC-V（RVV）在VLEN 512/1024量化下的问题[#34484](https://github.com/ggml-org/llama.cpp/issues/34484)）。  

---

#### **4. 性能与优化**  
- **CUDA**：  
  - 针对2049–4096行的BF16 RMS_NORM提速（区块占用率提升3倍）[#33137](https://github.com/ggml-org/llama.cpp/pull/33137)）。  
  - 在MMA flash-attention内核中融合q8_0/q4_0/f8_e4m3 KV反量化（减少暂存内存）[#31802](https://github.com/ggml-org/llama.cpp/pull/31802)）。  
- **SYCL**：MoE MMVQ现支持多令牌批处理（推测解码）[#33903](https://github.com/ggml-org/llama.cpp/pull/33903)）。  
- **Vulkan**：针对Qwen4 QSA提示提出稀疏Flash Attention方案[#33836](https://github.com/ggml-org/llama.cpp/issues/33836)）。  

---

#### **5. 稳定性与回归问题**  
- **严重问题**：  
  - SYCL在Arc A770上运行Qwen4exp MoE时出现堆损坏[#34314](https://github.com/ggml-org/llama.cpp/issues/34314)）。  
  - Vulkan FP8 KV缓存加载时终止[#32315](https://github.com/ggml-org/llama.cpp/issues/32315)）。  
- **重要问题**：  
  - Qwen4-35B在各后端中KLD方差增加约4倍[#34491](https://github.com/ggml-org/llama.cpp/issues/34491)）。  
  - Qwen4-35B输出结果依赖批次分割方式[#33751](https://github.com/ggml-org/llama.cpp/issues/33751)）。  
- **已修复**：Vulkan下`MUL_MAT_ID`错位问题[#34679](https://github.com/ggml-org/llama.cpp/pull/34679)）。  

---

#### **6. 对应用开发者的启示**  
- **CUDA/MoE优化**：利用融合flash-attention反量化（降低内存）和SYCL多令牌MoE以提升吞吐量。  
- **谨慎测试Qwen4**：需跨后端验证输出一致性与KLD方差。追踪FP8 KV缓存（[#32315](https://github.com/ggml-org/llama.cpp/issues/32315)）及Vulkan回归问题修复进展。  
- **关注HIP/RDNA3.5**：AMD特有的注意力限制（[#33761](https://github.com/ggml-org/llama.cpp/issues/33761)）可能影响MHA模型性能。  

---  

*深入探讨请关注相关GitHub议题/PR。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# **Ollama 技术简报 – 2026-12-14**  
*面向AI基础设施团队的技术洞察*

---

## **今日重点**  
- 针对Metal（MLX）平台的**Qwen4**和**Qwen3.8**完成多项优化：包括为投影层和共享专家层引入融合式MXFP8算子内核 (#20339, #20177)  
- 修复动态思考层级模型（如`qwen4:35b`）**KV缓存重用**关键缺陷，避免无效重复计算 (#20253)  
- 桌面应用功能增强：包括推进**Linux GTK移植** (#20442) 和Windows安装路径自定义支持 (#20472)  

---

## **版本与重大变更**  
*过去24小时内无新版本发布*

---

## **新模型与硬件支持**  
- **Gemma4** 新增支持 **Nemotron Bolt** 风格工具渲染 (#20464)  
- **AMD APU内存配额**机制正在讨论中（适用于Radeon 890M等共享内存系统）(#20435)  
- **Qwen4 NVFP4 PLE层**在32GB Apple Silicon设备上因MLX运行器内存检查导致加载异常 (#20177)  

---

## **性能与优化**  
- **MLX运行器**：  
  - 新增`OLLAMA_MLX_CACHE_LIMIT`用于限制提示/前缀缓存容量 (#20076)  
  - 为Qwen4/3.8融合**MXFP8投影内核**，降低Metal启动开销 (#20339)  
- **KV缓存**：动态`think`参数变更时已验证缓存复用机制，避免冗余计算 (#20253)  
- **嵌入处理**：截断时保留Token ID的功能 (#20031) 修复了长输入上下文窗口处理问题  

---

## **稳定性与回归问题**  
### **严重/高危问题**  
- **模型文件加载损坏**时未经验证即输出错误结果 (#20349)  
- **AMD APU内存限制**：运行时强制机制缺失可能导致内存溢出 (#20435)  
- **流式传输泄漏**：客户端断开连接时goroutine与信号量槽泄漏 (#17131)  

### **已修复/缓解**  
- 切换思考层级时的**KV缓存失效**问题已解决 (#20253)  

---

## **对应用开发者的影响**  
1. **规避静默故障**：在#20349修复前，下载后需验证模型文件完整性（如校验和）  
2. **Metal/MLX优化**：通过`OLLAMA_MLX_CACHE_LIMIT`确保Apple Silicon设备性能稳定 (#20076)  
3. **动态思考层级**：在会话中减少`think`参数变更以复用KV缓存 (#20253)  
4. **桌面应用体验**：即将支持Linux系统及Windows自定义安装路径 (#20442, #20472)  

**相关链接**：[问题追踪](https://github.com/ollama/ollama/issues) | [合并请求](https://github.com/ollama/ollama/pulls)  

---  
*持续关注MLX运行器与Qwen4优化，为延迟敏感型部署抢占先机*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM 摘要：2026-12-14  

---

#### **1. 今日重点**  
- **打包优化**：通用SDK轮子文件现内置独立原生运行时（[#58472](https://github.com/BerriAI/litellm/pull/58472)），简化跨平台部署并支持锁定源码构建（[#58469](https://github.com/BerriAI/litellm/pull/58469)）。  
- **关键修复**：健康检查失败现支持优雅降级（[#34281](https://github.com/BerriAI/litellm/issues/34281)），路由器重试逻辑已修正（[#58434](https://github.com/BerriAI/litellm/issues/58434)）。  

---

#### **2. 版本发布与破坏性变更**  
- 过去24小时内**无**更新。  

---

#### **3. 新模型与硬件支持**  
- **新增供应商**：集成Grid AI（兼容OpenAI的推理市场）并配备17种设备专属成本映射（[#39907](https://github.com/BerriAI/litellm/pull/39907)）。  
- **Bedrock支持VPC**：批处理任务现可配置子网/安全组ID（[#58055](https://github.com/BerriAI/litellm/issues/58055)）。  

---

#### **4. 性能与优化**  
- **开销指标**：`litellm_overhead_latency_metric`现排除防护栏时间，符合Prometheus文档规范（[#57343](https://github.com/BerriAI/litellm/issues/57343)）。  
- **最大令牌限制**：自托管后端新增单部署`max_output_tokens_cap`参数（[#48772](https://github.com/BerriAI/litellm/pull/48772)）。  

---

#### **5. 稳定性与回归问题**  
- **路由器问题**：通配符部署在`mode: "responses"`模式下聊天补全会404（[#35879](https://github.com/BerriAI/litellm/issues/35879)）——*修复中*。  
- **认证绕过**：缓存控制检查在异常时静默失败（[#58423](https://github.com/BerriAI/litellm/issues/58423)）——**已在[#58540](https://github.com/BerriAI/litellm/pull/58540)修复**。  
- **流式泄漏**：响应/文本补全的并行请求槽位过早释放（[#58454](https://github.com/BerriAI/litellm/issues/58454)）——*修复中*。  

---

#### **6. 对应用开发者的影响**  
- **部署灵活性**：使用通用SDK轮子文件简化跨平台发布（[#58472](https://github.com/BerriAI/litellm/pull/58472)）。  
- **成本控制**：利用Grid AI或单部署令牌限制优化支出（[#39907](https://github.com/BerriAI/litellm/pull/39907)、[#48772](https://github.com/BerriAI/litellm/pull/48772)）。  
- **调试建议**：检查路由器日志中配置错误的`responses`模式模型（[#35879](https://github.com/BerriAI/litellm/issues/35879)），并验证缓存控制钩子（[#58423](https://github.com/BerriAI/litellm/issues/58423)）。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth 摘要 — 2026-12-14  
*追踪AI基础设施在推理、服务与微调中的效率优化*  

---

#### **1. 今日要点**  
- ROCm性能修复成为焦点，重点包括降低Qwen4键值缓存(KV cache)量化开销（冷编码速度提升[最高4.8倍](https://github.com/unslothai/unsloth/pull/23451)），以及优化MiniMax-H3-Image参考帧处理（分阶段处理速度[提升2.6倍](https://github.com/unslothai/unsloth/pull/23449)）。  
- Studio编辑器面板迎来重大用户体验更新（[#23416](https://github.com/unslothai/unsloth/pull/23416)），新增支持搜索的分区菜单与内联描述。  
- AMD NPU与iGPU混合执行方案需求升温（[#18501](https://github.com/unslothai/unsloth/issues/18501), [#20835](https://github.com/unslothai/unsloth/issues/20835)），表明市场对扩展加速器支持的需求。  

---

#### **2. 版本发布与重大变更**  
*过去24小时内无新版本发布。*  

---

#### **3. 新模型与硬件支持**  
- **MiniMax-H3-Image**：现已正确启用ROCm的矩阵乘法优化（[#23451](https://github.com/unslothai/unsloth/pull/23451)）。  
- **AMD RDNA 3.5/4核显**：针对`gfx1201`的识别故障报告持续存在（[#22093](https://github.com/unslothai/unsloth/issues/22093)），但Radeon 890M的ROCm崩溃临时解决方案开始涌现（[#20432](https://github.com/unslothai/unsloth/issues/20432)）。  

---

#### **4. 性能与优化**  
- **Qwen4 ROCm键值缓存**：在64K上下文长度以下维持f16 KV缓存（而非回退到q8_0），避免[HIP内核瓶颈](https://github.com/unslothai/unsloth/pull/22924)（解码速度提升约30%）。  
- **Xet下载**：支持断点续传而非重新开始（[#23478](https://github.com/unslothai/unsloth/pull/23478)），对于大型GGUF模型至关重要。  
- **MLX推测式草稿**：通过[保留上下文窗口](https://github.com/unslothai/unsloth/pull/23459)减少提示缓存重复计算。  

---

#### **5. 稳定性与回归问题**  
- **高优先级**：  
  - **ROCm崩溃**：Radeon 890M/8060S上持续出现`0xC0000374`崩溃（[#20432](https://github.com/unslothai/unsloth/issues/20432), [#20480](https://github.com/unslothai/unsloth/issues/20480)），暂无修复方案合并。  
  - **上下文丢失**：模型重载时因KV槽时序问题导致长对话记录丢失（[#9037](https://github.com/unslothai/unsloth/issues/9037)）。  
- **已修复**：Discord登录白屏（[#23208](https://github.com/unslothai/unsloth/issues/23208)）与CPU训练卡死（[#23287](https://github.com/unslothai/unsloth/issues/23287)）。  

---

#### **6. 对应用开发者的影响**  
- **ROCm用户**：在延迟敏感场景下测试Qwen4的f16 KV缓存性能；Windows/ROCm环境请避免使用Inkling-2-Mini的GGUF格式（[#20480](https://github.com/unslothai/unsloth/issues/20480)）。  
- **Studio集成方**：需适应编辑器面板UX变更（[#23416](https://github.com/unslothai/unsloth/pull/23416)），并规划模型文件夹扫描超时配置功能（[#23342](https://github.com/unslothai/unsloth/issues/23342)）。  
- **多GPU系统**：在自动GPU优先级优化前（[#21383](https://github.com/unslothai/unsloth/issues/21383)），需在Studio中手动选择设备。  

---  
*摘要生成自[unslothai/unsloth@2026-12-14](https://github.com/unslothai/unsloth)。*

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*