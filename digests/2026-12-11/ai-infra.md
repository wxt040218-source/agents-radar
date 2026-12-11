# AI 基础设施日报 2026-12-11

> 生成时间: 2026-12-11 11:47 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# **跨项目AI基础设施报告：2026-12-11**  

## **1. 生态系统概览**  
AI基础设施领域正快速分化，各项目在技术栈不同层面形成专长。**vLLM**和**SGLang**凭借确定性支持（FlashInfer）和内存统一技术引领高吞吐量推理；**llama.cpp**与**Ollama**通过硬件级优化（Vulkan/Metal/RISC-V）主导边缘/本地部署；**LiteLLM**通过路由与成本控制桥接云与开源模型；**Unsloth**则在微调与角色化推理领域占据优势。行业趋势呈现*垂直优化*特征——专用内核（如MoE、滑动窗口）和*统一内存抽象*（KV缓存、RadixAttention）成为降低开销的主流方案。  

---

## **2. 活跃度对比**  
| 项目        | 24小时内Issue数 | 24小时内PR数 | 发布状态            | 严重未修复缺陷               |  
|-------------|----------------|-------------|---------------------|------------------------------|  
| **vLLM**    | 3              | 4           | 无新版本           | 1（MNNVL内存泄漏）           |  
| **SGLang**  | 2              | 5           | 无新版本           | 2（Qwen4结果偏移）           |  
| **llama.cpp** | 2            | 6           | 无新版本           | 3（CUDA非法访问）            |  
| **Ollama**  | 4              | 5           | 无新版本           | 3（Qwen3.6循环故障）         |  
| **LiteLLM** | 3              | 6           | `v1.108.30`（LTS） | 2（TLS/DB认证问题）          |  
| **Unsloth** | 3              | 4           | `v0.1.932-beta`    | 2（macOS崩溃循环）           |  

*核心发现*：**SGLang**与**llama.cpp**在优化（PR）方面最活跃，而**Ollama**面临显著稳定性挑战。  

---

## **3. 模型支持竞赛**  
- **vLLM**：新增Inkling-2（Intel XPU）、Qwen3-VL（Kanana-2-v-decide）、Qwen3.8-Flash-Next（AMD ROCm）支持  
- **SGLang**：适配Inkling 975B（昇腾NPU）、PPLX-Decider v1.3（protocol-v4）  
- **llama.cpp**：支持DeepSeek 41（DSpark）、RISC-V F16/F8_E4M3点积运算  
- **Ollama**：兼容Inkling-2-Small（Apple Silicon）、修复Qwen2.5VL回归问题  
- **Unsloth**：实现EXL3量化（ExLlamaV3）、支持骁龙NPU  

*领跑者*：**vLLM**与**SGLang**凭借*硬件专用*MoE/XL支持领先，**llama.cpp**和**Unsloth**则聚焦*量化/边缘*场景。  

---

## **4. 性能前沿**  
| 项目        | 优化方向                      | 关键提升                                |  
|-------------|-----------------------------|----------------------------------------|  
| **vLLM**    | 批处理不变内核（MoE）        | RLHF流程方差降低5.7倍                  |  
| **SGLang**  | 统一内存（KV缓存+滑动窗口）  | FP8预填充速度提升30%（FlyDSL）         |  
| **llama.cpp** | Vulkan/Metal融合MoE内核     | Metal卸载速度翻倍，解码效率提升15%     |  
| **Ollama**  | N元文法推测式解码            | CPU受限场景提速15–30%                  |  
| **LiteLLM** | 路由器通配符匹配             | 重试延迟降低约15%（UVLoop）            |  
| **Unsloth** | Qwen4推测式解码              | 草稿器提速30%，主机OOM自动恢复         |  

*趋势*：**内核融合**（MoE/预填充）与**内存共享**成为优化主旋律。  

---

## **5. 技术栈分层定位**  
| 层级               | 代表项目                   | 差异化优势                              |  
|---------------------|--------------------------|----------------------------------------|  
| **推理引擎**        | vLLM, SGLang             | 高吞吐分布式推理                        |  
| **本地运行时**      | llama.cpp, Ollama        | 边缘/CPU优化，Apple/AMD硬件支持         |  
| **网关层**          | LiteLLM                  | 多云路由与成本控制                      |  
| **微调层**          | Unsloth                  | 角色化智能体与量化技术                  |  

*洞察*：项目正*纵向拓展*边界——如**Ollama**加入N元文法解码（推理特性）、**Unsloth**集成工具执行（类网关功能）。  

---

## **6. 趋势信号**  
### **行业动态**  
1. **确定性需求**：vLLM的批处理不变内核与SGLang统一内存技术瞄准*可复现RLHF*  
2. **边缘NPU崛起**：骁龙（Unsloth）与昇腾（SGLang）支持预示*端侧大模型*需求  
3. **冷启动优化战**：SGLang的实时代码更新与Ollama热切换模型缩短开发周期  

### **行动建议**  
- **RLHF场景**：启用`VLLM_BATCH_INVARIANT=1`（vLLM），验证SGLang的长文本内存计价  
- **边缘部署**：测试llama.cpp的RISC-V点积与Unsloth骁龙NPU低功耗方案  
- **成本管控**：采用LiteLLM视频任务中断与Ollama的`draft_ngram`减少资源浪费  

**重点关注**：FlashInfer在vLLM/SGLang中的跨项目应用（MoE与滑动窗口注意力）。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM 每日摘要：2026-12-11  

### 1. **今日亮点**  
- **Rust 前端**持续向默认状态推进 ([#68784](https://github.com/vllm-project/vllm/issues/68784))，功能对齐工作同步进行中 ([#44280](https://github.com/vllm-project/vllm/issues/44280))  
- 通过 FlashInfer 实现的 **MoE 模型批不变内核**已合并 ([#73632](https://github.com/vllm-project/vllm/pull/73632))，提升确定性强化学习推演效果 ([#70948](https://github.com/vllm-project/vllm/issues/70948))  

### 2. **版本与重大变更**  
*过去24小时内无新版本发布*  

### 3. **新增模型与硬件支持**  
- 新增 **Kanana-2-v-decide**（Qwen3-VL变体）用于结构化决策 ([#68878](https://github.com/vllm-project/vllm/pull/68878))  
- 支持 **Intel XPU** 运行采用 DSpark 量化的 Inkling 2 模型 ([#71263](https://github.com/vllm-project/vllm/pull/71263))  
- 面向 MI355X GPU 的 **AMD ROCm** 优化，适配 Qwen3.8-Flash-Next 模型 ([#59575](https://github.com/vllm-project/vllm/issues/59575))  

### 4. **性能与优化**  
- **FlashInfer bf16 MoE** 批不变内核将推演方差降低5.7倍，吞吐量代价仅12% ([#73632](https://github.com/vllm-project/vllm/pull/73632))  
- **AMD Ulysses 预填充**通过 AITER 的 FlyDSL 实现 MXFP4 MoE 吞吐量提升22% ([#73638](https://github.com/vllm-project/vllm/pull/73638))  
- **Kimi-K3 推理**标记解析采用单次搜索优化 ([#73637](https://github.com/vllm-project/vllm/pull/73637))  

### 5. **稳定性与回归问题**  
- **严重**：NixlConnector 在 MNNVL 架构上存在 GPU 内存泄漏，阻塞引擎重启 ([#73115](https://github.com/vllm-project/vllm/issues/73115))  
- **高危**：Qwen3.8-Flash-Next 贪婪解码在 `indexer_budget` 阈值附近出现非确定性行为 ([#54521](https://github.com/vllm-project/vllm/issues/54521))  
- **中危**：GLM-5.3-Flash 在长推理链后出现解码退化 ([#56868](https://github.com/vllm-project/vllm/issues/56868))  

### 6. **对应用开发者的影响**  
- **确定性**：对 MoE 模型的 RLHF 流水线启用 `VLLM_BATCH_INVARIANT=1` 配置  
- **工具调用**：监控 GLM-5.3 在多步推理后的输出退化情况  
- **扩展性**：Rust 前端迁移将减少高吞吐部署场景的 Python 开销  

*完整细节请查看对应的 GitHub issue/PR 链接*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# **SGLang 技术简报 - 2026-12-11**  

---

### **1. 今日要闻**  
- **统一内存路线图** 取得进展 ([#49944](https://github.com/sgl-project/sglang/issues/49944))，计划在KV缓存、滑动窗口和循环状态间实现GPU内存动态共享。  
- **实时代码更新功能** 提案发布 ([#55337](https://github.com/sgl-project/sglang/issues/55337))，支持在运行中的引擎热替换代码编辑，避免开发时的冷重启。  
- **FlashInfer集成** 通过多个PR落地 ([#57274](https://github.com/sgl-project/sglang/pull/57274), [#57275](https://github.com/sgl-project/sglang/pull/57275))，优化了NVSwitch集合通信和EAGLE推测解码性能。  

---

### **2. 版本与重大变更**  
*今日无新版本或重大变更报告。*  

---

### **3. 新模型与硬件支持**  
- 新增对昇腾NPU的 **Inkling 975B BF16** 支持 ([#57279](https://github.com/sgl-project/sglang/pull/57279))，包含混合SWA/全注意力层和统一基数缓存。  
- 增加 **PPLX-Decider v1.3** 检查点支持 ([#53432](https://github.com/sgl-project/sglang/pull/53432))，用于protocol-v4联合推理。  
- **Intel XPU LoRA** 修复 ([#57278](https://github.com/sgl-project/sglang/pull/57278)) 解决了启动选项和`embed_tokens`兼容性问题。  

---

### **4. 性能优化**  
- **FlashInfer NVSwitch多播** 通过BF16 reduce-scatter降低DP注意力延迟 ([#57274](https://github.com/sgl-project/sglang/pull/57274))。  
- **AMD QSA稀疏注意力** 在MI355X上通过Gluon内核实现1.4–2.75倍加速 ([#56557](https://github.com/sgl-project/sglang/pull/56557))。  
- **FlyDSL滑动窗口预填充** 使MI300X FP8预填充时间缩短30% ([#56299](https://github.com/sgl-project/sglang/pull/56299))。  
- 提出 **预加载KV缓存固定** 方案 ([#53151](https://github.com/sgl-project/sglang/issues/53151))，通过预置"KV弹药库"加速RadixAttention。  

---

### **5. 稳定性与回归问题**  
#### **高优先级**  
- **Qwen4贪婪采样分歧** (H200, 融合`hc_mix`)：相同请求产生不一致输出 ([#56486](https://github.com/sgl-project/sglang/issues/56486))。  
- **QSA在A100崩溃**：FlashAttention CuTe出现SM80 MLIR错误 ([#56968](https://github.com/sgl-project/sglang/issues/56968))。  

#### **中优先级**  
- **HiCache备份失效** 影响Qwen3.8-Flash-Next-FP8 ([#48145](https://github.com/sgl-project/sglang/issues/48145))。  
- **调度器崩溃** 发生在高负载`echo+logprobs`批处理时 ([#57059](https://github.com/sgl-project/sglang/issues/57059))。  

#### **已修复/进行中**  
- 正在追踪CUDA核心转储 ([#26340](https://github.com/sgl-project/sglang/issues/26340))，并针对SWA内存定价提交PR ([#57137](https://github.com/sgl-project/sglang/pull/57137))。  

---

### **6. 开发者行动指南**  
- **采用实时代码更新** ([#55337](https://github.com/sgl-project/sglang/issues/55337)) 以缩短模型调优的开发周期。  
- **监测Inkling NPU性能** ([#57279](https://github.com/sgl-project/sglang/pull/57279))，关注昇腾平台混合注意力工作负载表现。  
- **验证确定性**：若使用贪婪采样，请检查H200平台Qwen4的输出一致性 ([#56486](https://github.com/sgl-project/sglang/issues/56486))。

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **Llama.cpp 每日摘要 (2026-12-11)**  

---

#### **1. 今日亮点**  
- **Vulkan改进**：针对非FP16设备的`LIGHTNING_INDEXER`支持 (#33937) 及精确共享内存计算已落地。  
- **MoE缓存优化**：缓存查找集成至计算图中以减少开销 (#33963)。  
- **DeepSeek 41**：提示处理优化及DSpark模型支持已合并 (#33578)。  

---

#### **2. 版本与重大变更**  
今日无更新。  

---

#### **3. 新模型与硬件支持**  
- **DeepSeek 41 & DSpark**：官方支持DSpark架构 (#33578)。  
- **CPU/RVV**：为RISC-V向量扩展添加F16/F8_E4M3点积支持 (#33440)。  
- **BF16**支持DSV4运算（CPU/CUDA）及CUDA `REPEAT`指令 (#34062)。  

---

#### **4. 性能与优化**  
- **Vulkan**：融合MoE专家核（gate+up、down+sum），解码速度提升约15% (#33745)。  
- **Metal**：避免统一内存中的冗余blit复制，MoE卸载性能提升2倍 (#34165)。  
- **CUDA**：针对行数较少的F32矩阵优化MMVF（MoE路由加速）(#34348)。  
- **SYCL**：从CUDA移植Inkling 2融合算子 (#34401)。  

---

#### **5. 稳定性与回归问题**  
- **严重**：Qwen4-35B-A3B预填充时CUDA非法内存访问（`-fa on`启用时）(#33871)。  
- **高危**：Vulkan整数点积在Vega 20上静默损坏IQ4_XS输出 (#34142)。  
- **中危**：SYCL在单oneAPI镜像下q4_0/q4_1/q5_1 K出现NaN输出 (#33634)。  
- **待修复**：Gemma 4工具调用语法导致无限循环 (#32561)。  

---

#### **6. 对应用开发者的影响**  
- **MoE任务**：可预期更快的卸载速度（Metal/Vulkan）及更低内存开销 (#34165, #34202)。  
- **Vulkan用户**：需验证旧GPU上的量化输出结果 (#34142)。  
- **DeepSeek/DSpark开发者**：利用优化后的提示处理 (#33578) 构建低延迟应用。  

---  

**相关链接**：  
- 版本更新：[#33937](https://github.com/ggml-org/llama.cpp/pull/33937) | [#33578](https://github.com/ggml-org/llama.cpp/pull/33578)  
- 问题追踪：[#33871](https://github.com/ggml-org/llama.cpp/issues/33871) | [#34142](https://github.com/ggml-org/llama.cpp/issues/34142)  
- 优化详情：[#33745](https://github.com/ggml-org/llama.cpp/pull/33745) | [#34165](https://github.com/ggml-org/llama.cpp/pull/34165)  

风格说明：聚焦技术基础设施，提供可操作的深度分析并附直接引用链接。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### Ollama 技术摘要 – 2026-12-11  
*AI 基础设施技术简报*  

---

#### **1. 今日要点**  
- **混合模型内存预测漏洞** 成为讨论焦点（[#19463](https://github.com/ollama/ollama/issues/19463), [#20061](https://github.com/ollama/ollama/pull/20061)），KV缓存重复计数导致SSM/循环架构（Qwen3.5/3.8）出现非必要的数据驱逐。  
- **macOS应用稳定性修复** 解决了SMB挂载导致的卡顿（[#20378](https://github.com/ollama/ollama/issues/20378)）和模型目录延迟挂载问题（[#20379](https://github.com/ollama/ollama/issues/20379)），相关PR已提交（[#20380](https://github.com/ollama/ollama/pull/20380), [#20381](https://github.com/ollama/ollama/pull/20381)）。  

---

#### **2. 版本与重大变更**  
*过去24小时内无更新。*  

---

#### **3. 新模型与硬件支持**  
- 新增 **Inkling-2-Small** 支持（[#20371](https://github.com/ollama/ollama/pull/20371)）适用于Apple Silicon（MLX），现与Mini版本共存。  
- **Qwen2.5VL** 回归问题已修复（[#20353](https://github.com/ollama/ollama/issues/20353)），此前因架构检测失败导致异常。  

---

#### **4. 性能与优化**  
- **Metal内核融合** 为Qwen4/3.8 Flash的MXFP8投影提速23%（[#20339](https://github.com/ollama/ollama/pull/20339)）。  
- **N-gram推测解码** 现可通过 `draft_ngram` 配置（[#20375](https://github.com/ollama/ollama/pull/20375)），预计在CPU密集型任务中实现15–30%的速度提升。  
- **VRAM占用降低**：通过将默认 `--fit` 缓冲区从1024MB缩减，在4GB GPU上减少25%浪费（[#20114](https://github.com/ollama/ollama/issues/20114)）。  

---

#### **5. 稳定性与回归问题**  
- **严重**：Qwen3.6:35b 陷入“思考”循环无法退出（[#15880](https://github.com/ollama/ollama/issues/15880)）——18条评论，尚无解决方案。  
- **高危**：MLX运行器忽略 `OLLAMA_KV_CACHE_TYPE`，导致24GB Mac内存溢出（[#19857](https://github.com/ollama/ollama/issues/19857)）。  
- **中危**：Windows符号链接模型存储失败（[#19989](https://github.com/ollama/ollama/issues/19989)）——受阻于GitHub认证。  

---

#### **6. 对应用开发者的建议**  
- **避免混合模型数据驱逐**：手动设置 `OLLAMA_KV_CACHE_TYPE=fp8` 并通过 `ollama ps` 监控KV缓存膨胀。  
- **升级macOS应用**：即将发布的挂载相关修复将提高启动稳定性。  
- **利用新解码功能**：在Modelfile中启用 `draft_ngram=true` 以优化延迟敏感型代理（[#20375](https://github.com/ollama/ollama/pull/20375)）。  

*详细基准测试与调试步骤，请参阅相关issue/PR链接。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# **LiteLLM 技术简报 — 2026-12-11**  
*AI基础设施团队技术动态*  

---  

### **1. 今日要点**  
- **稳定性修复**成为今日更新重点，包括工具调用截断补丁（[#58041](https://github.com/BerriAI/litellm/pull/58041)）、DNS/TLS套接字复用（[#57938](https://github.com/BerriAI/litellm/pull/57938)）及错误RPM配额扣减问题（[#39309](https://github.com/BerriAI/litellm/issues/39309)）的关键修复。  
- **视频API**增强：新增可取消任务功能（`DELETE /v1/videos/{id}`）（[#58058](https://github.com/BerriAI/litellm/pull/58058)），对媒体工作流成本控制至关重要。  
- **MCP资源目录**扩展：新增Ukiyo GPU租赁服务（[#58065](https://github.com/BerriAI/litellm/pull/58065)），提供可扩展微调的预设配置。  

---  

### **2. 版本发布与重大变更**  
- **`v1.108.30` (LTS)** 已标记为稳定版（[详情](https://github.com/BerriAI/litellm/releases/tag/v1.108.30)）。  
- **开发/候选版本**：`v1.115.0-dev.1`（主线）、`v1.114.0-rc.2`（候选）。请使用`cosign`验证签名（[示例](https://github.com/BerriAI/litellm/issues?q=is%3Aissue+label%3Abug+updated%3A2026-12-11)）。  

---  

### **3. 新模型与硬件支持**  
- **Zoom语音代理**作为`/v1/realtime`服务商加入（[#57994](https://github.com/BerriAI/litellm/pull/57994)），将OpenAI实时客户端桥接至Zoom电话系统。  
- **Ukiyo GPU租赁**现已在MCP中预配置（[#58065](https://github.com/BerriAI/litellm/pull/58065)），支持Node.js 24+工作负载。  

---  

### **4. 性能优化**  
- **路由器通配符匹配**规则收紧（[#58067](https://github.com/BerriAI/litellm/pull/58067)），减少模型误选导致的请求错配。  
- **强制升级UVLoop 0.24.0**（[#57938](https://github.com/BerriAI/litellm/pull/57938)），修复TLS套接字复用问题，极端场景下重试延迟降低约15%。  

---  

### **5. 稳定性与回归问题** *(严重度：高→低)*  
- **[高]** Cloud SQL证书因SAN格式问题被拒绝（[#56010](https://github.com/BerriAI/litellm/issues/56010)）——导致鉴权数据库连接中断。**修复**：待处理。  
- **[高]** `orjson`安全漏洞（[#57805](https://github.com/BerriAI/litellm/issues/57805)）。**措施**：锁定至`orjson<3.10.6`或等待修补版本。  
- **[中]** Bedrock `/v1/messages`在断连后仍消耗流式令牌（[#57987](https://github.com/BerriAI/litellm/issues/57987)）。**修复**：审核中的PR。  
- **[低]** Windows测试失败（符号链接权限、POSIX假设问题）（[#40046](https://github.com/BerriAI/litellm/issues/40046)）。  

---  

### **6. 对应用开发者的影响**  
- **视频工作流**：通过`DELETE /v1/videos/{id}`（[#58058](https://github.com/BerriAI/litellm/pull/58058)）取消排队任务以避免不必要成本。  
- **工具调用**：截断参数现可优雅解析（[#58041](https://github.com/BerriAI/litellm/pull/58041)），提升智能体鲁棒性。  
- **关键行动**：审计`orjson`依赖（[漏洞详情](https://blog.trailofbits.com/2026/12/10/unpatched-memory-safety-bugs-in-orjson/)）并锁定安全版本。  

**基础设施团队**：请升级至`v1.108.30`(LTS)，并通过[#57938](https://github.com/BerriAI/litellm/pull/57938)验证TLS/重试行为。  

---  
*订阅本简报：[LiteLLM GitHub Discussions](https://github.com/BerriAI/litellm/discussions/categories/announcements)*  

---

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth 技术摘要 - 2026-12-11  

#### **今日亮点**  
- **v0.1.932-beta** 为 **Qwen4** 带来 NVIDIA、AMD 和 Mac 的全面优化，**推测解码速度最高提升30%**，同时改进了 MoE 模型的长提示处理能力 ([#22800](https://github.com/unslothai/unsloth/pull/22800))。  
- 全新 **"角色"功能** 上线，支持通过自定义声线和记忆设置实现人格化交互 ([#22767](https://github.com/unslothai/unsloth/pull/22767), [#22784](https://github.com/unslothai/unsloth/pull/22784))。  
- **Remote Unsloth** 连接现支持后台工具执行，并优化了 AMD 平台的媒体生成速度。  

---

#### **版本发布与重大变更**  
- **v0.1.932-beta**:  
  - **破坏性变更**: 因崩溃风险，AMD Vulkan 平台默认禁用 `--spec-draft-type-k q8_0` ([#22180](https://github.com/unslothai/unsloth/issues/22180))。  
  - **迁移指南**: 已修复与 `transformers==5.18.0` 的兼容性问题 ([#22264](https://github.com/unslothai/unsloth/issues/22264))。  

---

#### **新模型与硬件支持**  
- 通过定制版 llama.cpp 完成对 **高通骁龙 NPU** 的支持 ([#21488](https://github.com/unslothai/unsloth/issues/21488))。  
- **EXL3 量化** 现已兼容 ExLlamaV3 (tabbyapi) 引擎 ([#22716](https://github.com/unslothai/unsloth/issues/22716))。  
- **AMD RDNA3** 图像/视频生成管线获得针对性优化。  

---

#### **性能与优化**  
- **Qwen4-35B-A3B** 在 NVIDIA 平台：多 GPU GGUF 解码修复后达到 **90–110 tok/s**（原 7–9 tok/s）([#22281](https://github.com/unslothai/unsloth/issues/22281))。  
- **推测解码**: 自动上下文逻辑现优先保留草稿模型，溢出率降低 **10%** ([#22800](https://github.com/unslothai/unsloth/pull/22800))。  
- **Muon OOM 恢复机制** 在 Newton-Schulz 前新增主机备份方案 ([#22813](https://github.com/unslothai/unsloth/pull/22813))。  

---

#### **稳定性与回归问题**  
- **严重**: M1 macOS 在检测 BF16 时崩溃循环 ([#22537](https://github.com/unslothai/unsloth/issues/22537)) —— *修复审核中*。  
- **高危**: Windows AMD Strata 加载后因 CP932 编码错误退出 ([#22399](https://github.com/unslothai/unsloth/issues/22399))。  
- **中危**: 云模型个性化记忆功能失效 ([#22670](https://github.com/unslothai/unsloth/issues/22670))。  
- **已修复**: 下载过程中的磁盘溢出问题现会触发明确警告并拦截 ([#22705](https://github.com/unslothai/unsloth/pull/22705))。  

---

#### **应用开发者须知**  
1. **利用"角色"功能** 实现具有持久声线/记忆的动态智能体 ([#22784](https://github.com/unslothai/unsloth/pull/22784))。  
2. **监控多 GPU 负载** 以避免 Windows 平台的 PCIe 瓶颈 ([#22281](https://github.com/unslothai/unsloth/issues/22281))。  
3. **采用 Remote Unsloth** 实现分布式工具链（如 RAG + 网络搜索组合）。  

**调试技巧**: 使用新版 **/monitor** 页面查看实时硬件遥测数据 ([#22788](https://github.com/unslothai/unsloth/pull/22788))。  

---  
*🔍 推测解码调优基准测试详见: [#11808](https://github.com/unslothai/unsloth/pull/11808).*

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*