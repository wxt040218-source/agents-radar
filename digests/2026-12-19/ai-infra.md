# AI 基础设施日报 2026-12-19

> 生成时间: 2026-12-19 01:39 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# 跨项目AI基础设施对比报告（2026-12-19）  

## 1. **生态概览**  
2026年AI基础设施领域呈现显著专业化趋势：vLLM与SGLang主导高性能推理服务，llama.cpp和Ollama则专注于边缘/消费级部署。多模态支持（视觉/视频）已成标配——vLLM的ViT优化与llama.cpp的Muse Glimmer集成便是例证。硬件多元化进程加速，AMD（R9700/MI355X）和Intel（Adreno）正与NVIDIA Blackwell形成竞争。安全性及成本管控成为焦点，LiteLLM的Docker签名与计费修复体现了这一趋势。  

## 2. **活跃度对比**  

| 项目      | 关键问题        | 活跃PR数   | 近期发布版本       | 主要稳定性风险                     |  
|-----------|-----------------|------------|-----------------|-----------------------------------|  
| vLLM      | 3个（#41530等） | 48+        | Humming量化版本  | TP=8解码崩溃，KV卸载内存溢出       |  
| SGLang    | 2个（#27194等） | 31+        | 无               | MoRI数据损坏，DP注意力失败         |  
| llama.cpp | 2个（#33941等） | 22+        | 无               | SYCL确定性异常，Vulkan NaN日志     |  
| Ollama    | 4个（#20655等） | 18+        | 无               | Flash-attn崩溃，Windows卸载问题    |  
| LiteLLM   | 2个（#26886等） | 29+        | v1.116.0-dev.1   | Prisma代理崩溃，预算窗口异常       |  
| Unsloth   | 2个（#24172等） | 12+        | v0.1.937-beta    | AMD MoE锁死，Metal CPU回退         |  

## 3. **模型支持竞赛**  
- **vLLM**：以Humming（Blackwell量化版）、LongCat-Flash-Lite和ViT多模态（Kimi K2.5/Qwen3.5）领先  
- **SGLang**：专注MXFP4/FP8 KV缓存优化（DeepSeek-V4.1/Qwen3.8）及HiDream-O1-Image NPU扩散模型  
- **llama.cpp**：新增Muse Glimmer 1.5视频/视觉支持及Adreno 850 MoE适配  
- **Ollama**：集成NemoChonk（Mistral 5）稀疏MQA，申请添加Clef 2支持  
- **Unsloth**：验证Muse Glimmer 30B-GGUF与AMD R9700 LoRA  

**优胜者**：vLLM凭借覆盖广度与量化技术领先，SGLang以AMD/NPU专项优化胜出  

## 4. **性能前沿**  
- **KV缓存**：vLLM（卸载稳定性）、SGLang（FP8 KV）、llama.cpp（Adreno注意力机制）  
- **批量处理**：SGLang的NVIDIA融合预填充（8k tokens仅1.9ms）、Ollama的DFlash队列  
- **量化技术**：vLLM的Humming（INT4/INT8/MXFP）、SGLang的MXFP4 AMD支持  
- **分布式**：vLLM的NIXL预填充器、SGLang的多节点DP注意力  
- **核心优化**：llama.cpp的SYCL/sOpenCL MoE矩阵运算、vLLM的ViT CUDA图  

## 5. **层级定位**  

| 项目      | 核心层级            | 次级层级               | 关键差异化优势                     |  
|-----------|--------------------|-----------------------|----------------------------------|  
| vLLM      | 云端推理引擎        | 多模态推理            | 高吞吐量TP/KV卸载                 |  
| SGLang    | 分布式服务框架      | 模式引导解码          | AMD/NPU优化、XGrammar规范支持     |  
| llama.cpp | 嵌入式/本地运行时   | 跨平台部署            | SYCL/OpenCL/Vulkan可移植性        |  
| Ollama    | 消费级本地运行时    | 智能体工具链          | 即插即用模型封装                   |  
| LiteLLM   | 网关代理            | 成本管控              | 多供应商路由（Emissary系统）       |  
| Unsloth   | 微调框架            | 应用集成              | LoRA/QLoRA内存效率优化             |  

## 6. **趋势信号与建议**  
- **硬件多元化**：AMD R9700（vLLM/SGLang/Unsloth）与Adreno（llama.cpp）正挑战NVIDIA统治地位。*需跟踪ROCm/OpenCL内核成熟度*  
- **量化技术争霸**：vLLM的Humming与SGLang的MXFP在Blackwell/AMD平台竞争。*应优先匹配目标硬件的格式兼容性*  
- **安全升级**：LiteLLM的Docker签名与Ollama的Windows路径修复反映供应链安全重视。*须强制执行构件验证*  
- **智能体工具成熟**：Ollama的工具调用修复与LiteLLM的Claude MCP处理提升可靠性。*需测试结构化输出解析器*  
- **多模态演进**：视觉/视频支持（vLLM/llama.cpp）扩展应用场景。*应评估实时流水线的预填充延迟*  

**行动建议**：大规模结构化输出服务建议采用Rust前端（vLLM）与XGrammar（SGLang），边缘应用应测试llama.cpp的Adreno/MoE优化方案。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

以下是 **2026-12-19** 的结构化 vLLM 技术简报：

---

### **今日亮点**  
- **Rust前端进展**：基于Rust的API服务器功能适配持续进行（[#44280](https://github.com/vllm-project/vllm/issues/44280)），现可通过`VLLM_USE_RUST_FRONTEND=1`开启实验性支持。  
- **视觉Transformer优化**：为多模态模型（如Kimi K2.5、Qwen3.5）中的ViT编码器添加CUDA图支持，目标缩短30-40%的预填充延迟（[#38175](https://github.com/vllm-project/vllm/issues/38175)）。  
- **KV卸载可靠性**：统一KV卸载后端的生命周期协议，防止卡顿与内存泄漏（[#74139](https://github.com/vllm-project/vllm/issues/74139)）。  

### **新模型与硬件支持**  
- **量化方案**：Humming取代Marlin成为NVIDIA架构（Hopper/Blackwell）新方案，支持INT4/INT8 GPTQ/AWQ、FP8及MXFP格式（[#65560](https://github.com/vllm-project/vllm/issues/65560)）。  
- **ROCm支持**：针对AMD Radeon AI PRO R9700（`gfx1201`）的W8A8 GEMM配置优化，使块级FP8吞吐提升2-3倍（[PR #68325](https://github.com/vllm-project/vllm/pull/68325)）。  
- **嵌入层**：现支持LongCat-Flash-Lite令牌嵌入，实现基于磁盘的显存高效利用（[#33528](https://github.com/vllm-project/vllm/issues/33528)）。  

### **性能与优化**  
- **推测解码**：修正草案模型的量化配置处理，解决10-15%的吞吐下降问题（[PR #70040](https://github.com/vllm-project/vllm/pull/70040)）。  
- **NIXL预填充器**：避免流水线并行场景下解码器引发的阻塞（[#72414](https://github.com/vllm-project/vllm/issues/72414)）。  
- **图像处理**：`mm_device_do_normalize`（GPU端）现支持40余种视觉架构；GPU端缩放+分块处理功能正在RFC阶段（[#71462](https://github.com/vllm-project/vllm/issues/71462)）。  

### **稳定性与问题回溯**  
- **严重问题**：TP=8推测解码时出现`EngineDeadError`（DeepSeek-V4-Pro环境下），根因排查中（[#41530](https://github.com/vllm-project/vllm/issues/41530)）。  
- **高危问题**：`--kv-offloading-size`参数导致主机内存超额分配1.92倍，可能引发OOM（[#53042](https://github.com/vllm-project/vllm/issues/53042)）。  
- **中等问题**：Blackwell SM120平台出现预热解码性能倒退（吞吐下降36%），KV容量收益被调度器变更抵消（[#75377](https://github.com/vllm-project/vllm/issues/75377)）。  

### **对应用开发者的影响**  
- **迁移至Humming量化方案**：获得更好的Blackwell支持与更广泛的格式兼容性。  
- **试用Rust前端**：降低高吞吐服务的资源开销（实验性功能）。  
- **检查KV卸载配置**：需验证主机内存用量及双向传输兼容性（[PR #75323](https://github.com/vllm-project/vllm/pull/75323)）。  

--- 

**风格说明**：聚焦基础设施领域，提供可操作建议并附GitHub链接便于深度查阅。如需扩展任何章节请告知！

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

以下是 **SGLang 技术简报** **2026-12-19** 期，面向技术读者的结构化内容：

---

### 1. **今日要点**  
- **CI 基础设施压力**：不稳定的测试和 H100 队列延迟（#42752、#59004）成为焦点，由于负载增加，PR 合并需等待约 12 小时。  
- **语法引导解码 RFC**：采用 `XGrammar` 生成结构化输出的提案（#57870）获广泛支持，旨在实现精确的 JSON/模式验证。  
- **DeepEP v2 优化**：围绕自动派发令牌默认值的讨论（#59522），以避免多级部署中的启动故障。  

---

### 2. **版本发布与重大变更**  
*过去 24 小时无新版本发布。*  

---

### 3. **新模型与硬件支持**  
- **AMD MI355X (gfx950)**：针对 `DeepSeek-V4.1-Flash`（#49327）和 `Qwen3.8-27B`（#49324）的性能追踪，支持 MXFP4 量化和 FP8 KV 缓存。  
- **HiDream-O1-Image**：新增支持 NPU 的扩散模型，适用于 DEV-2604 和文生图任务（#45137）。  
- **RDNA3/RDNA4 上游支持**：gfx1100/gfx1201 的 CI 测试与路线图（#46900）。  

---

### 4. **性能与优化**  
- **NVIDIA 内核**：为 `MiniMax-M3.1-Flash` 实现 FP8 KV 缓存的稀疏预填充融合（8k token 处理时间从 5.0ms 降至 1.9ms，#55242）。  
- **AMD 分块矩阵乘法**：在 gfx942 上扩展至批处理规模 ≤256（提速 1.11-2.23 倍，#59368）。  
- **CPU-GPU 重叠调度**：为 `Gemma4Renoise` 等 dLLM 算法推出通用调度方案（#58734）。  
- **DeepSeek DSpark**：RMSNorm+MXFP8 融合及零拷贝 KV 投影（#54707）。  

---

### 5. **稳定性与回归问题**  
- **高危问题**：  
  - 当 `SGLANG_MORI_NUM_MAX_DISPATCH_TOKENS_PER_RANK` 值较小时，MoRI 输出静默错误（#27194）。  
  - 多节点数据并行注意力机制因端口检查失败无法启动（#59263；暂无修复 PR）。  
- **中等问题**：  
  - NGRAM 字典树容量缺陷引发不可预测的内存释放（#36495）。  
  - RDNA 本地数据存储限制导致非确定性推理中断（#48968）。  

---

### 6. **对应用开发者的影响**  
- **采纳 XGrammar RFC**：通过参与 #57870 贡献，为结构化输出生成做好准备。  
- **关注 CI 延迟**：根据 H100 队列延迟（#59004）规划 PR 合并时间。  
- **利用新内核**：针对延迟敏感型任务，测试 `MiniMax-M3.1`（#55242）和 `DeepSeek-V4.1`（#54707）的融合预填充与量化特性。  
- **调试建议**：若输出异常，检查 AMD 平台的确定性推理标志位（#48968）。  

--- 

*实时更新请加入 [SGLang Slack](https://slack.sglang.io)。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **llama.cpp 摘要 - 2026-12-19**  

---

#### **1. 今日亮点**  
- **SYCL 优化**：新增调试标志 `GGML_SYCL_ENABLE_COMMU_FAST`，用于禁用 `commu_fast` 以优化张量处理（#[33609](https://github.com/ggml-org/llama.cpp/pull/33609)）。  
- **视频/视觉支持**：Muse Glimmer 1.5 投影仪新增与 Transformers 对齐的视频帧采样功能（#[35170](https://github.com/ggml-org/llama.cpp/pull/35170)）。  
- **Adreno GPU 改进**：OpenCL 后端针对 Adreno 850 进行了核心注意力机制优化（#[35146](https://github.com/ggml-org/llama.cpp/pull/35146)、#[35149](https://github.com/ggml-org/llama.cpp/pull/35149)）。  

---

#### **2. 版本与重大变更**  
*今日无。*  

---

#### **3. 新模型与硬件支持**  
- **Muse Glimmer 1.5**：新增面向视觉/视频任务的投影仪支持（#[35153](https://github.com/ggml-org/llama.cpp/pull/35153)）。  
- **Adreno 850**：OpenCL 后端现已支持 MoE 模型的融合闪存注意力机制及精简 GEMM 运算（#[35146](https://github.com/ggml-org/llama.cpp/pull/35146)）。  

---

#### **4. 性能与优化**  
- **Adreno GPU**：协同矩阵闪存注意力机制（解码速度提升 20%）及优化的 MoE GEMM 运算（#[35149](https://github.com/ggml-org/llama.cpp/pull/35149)）。  
- **Vulkan**：修复了 coopmat1 FLASH_ATTN_EXT 在部分 KV 分块中的 NaN 问题（#[35067](https://github.com/ggml-org/llama.cpp/issues/35067)）。  
- **OpenCL**：为 IQ4_XS MoE 层新增 int8 点积预填充 GEMM 运算（专家任务吞吐量提升约 2 倍）（#[34622](https://github.com/ggml-org/llama.cpp/pull/34622)）。  

---

#### **5. 稳定性与回归问题**  
- **高严重性**：  
  - **SYCL BF16 GEMM**：Qwen4-35B-A3B 出现非确定性输出（自 KL 散度 0.008）（#[33941](https://github.com/ggml-org/llama.cpp/issues/33941)）。  
  - **Vulkan**：Radeon 680M 出现全 NaN 逻辑值（通过禁用整数点积修复）（#[31509](https://github.com/ggml-org/llama.cpp/issues/31509)）。  
- **中等严重性**：  
  - **推测式解码**：量化目标在贪婪采样中与 BF16 结果出现偏差（#[25618](https://github.com/ggml-org/llama.cpp/issues/25618)）。  

---

#### **6. 对应用开发者的影响**  
- **Adreno 部署**：利用 OpenCL 对 MoE 和注意力机制的新优化降低移动端延迟。  
- **视频/视觉流程**：Muse Glimmer 1.5 支持赋能多模态应用（如逐帧分析）。  
- **调试工具**：使用 `GGML_SYCL_ENABLE_COMMU_FAST` 隔离 SYCL 任务中的张量问题。  

**行动项**：测试量化模型在推测式解码中的输出一致性，并监控生产环境 SYCL 后端的确定性。  

---  
*摘要生成自 [llama.cpp@b13491](https://github.com/ggml-org/llama.cpp/tree/b13491)。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### **Ollama 技术简报：2026年12月19日**  

---

#### **1. 今日要闻**  
- Windows 自启动漏洞 (#20671) 因路径空格未加引号触发文件弹窗，RTX 5060 笔记本上 CUDA 闪存注意力崩溃 (#20655) 问题持续存在，即使设置 `OLLAMA_FLASH_ATTENTION=0` 仍无效。  
- 模型兼容性回退影响 24GB MacBook 的 Qwen3.8:27b-mlx (#20669) 和 DGX Spark 的 Nemotron-3-nano (#20628)，正在排查中。  
- 合并的 PR 修复了工具调用解析边界问题 (#20672, #20673) 和 GPU 内存溢出 (#20670)，提升了智能体工作流的可靠性。  

---

#### **2. 版本与重大变更**  
*过去24小时无新版本发布。*  

---

#### **3. 新模型与硬件支持**  
- **NemoChonk**（Mistral 5）系列模型通过 #20649 加入，支持混合门控 DeltaProduct 注意力和稀疏 MQA，提供量化检查点导入。  
- 社区申请在 Ollama Cloud 集成 **Clef 2** (#20600)，这是 Cloudflare 基于 Apache 2.0 协议开源的决策模型。  
- **Intel UHD 0x4626** 在 Windows Vulkan 下的检测问题仍未修复 (#18672；未确定根本原因直接关闭)。  

---

#### **4. 性能与优化**  
- **MLX**：部分 FP8 块处理 (#20670) 减少边缘场景的内存浪费；分词修复 (#20661) 提升 Mistral 格式兼容性。  
- **DFlash**：草稿提案现需验证后排队 (#20590)，屏蔽未验证行以加速推测解码。  
- **稀疏注意力**：NemoChonk 的索引注意力内核避免长前缀填充时的完整 [L, K] 掩码 (#20663)。  

---

#### **5. 稳定性与回退**  
**严重问题：**  
- **Windows 卸载程序** 无限循环 (#20666；#20667 提出通过 `RunOnceId` 去重修复)。  
- `ollama ps` 与 `rocm-smi` 的 **显存报告** 不一致 (#17251；已开放5个月)。  

**高危问题：**  
- `fattn-mma-f16.cuh` 中的 **闪存注意力 CUDA 崩溃** (#20655；环境变量无效仍无修复)。  
- 更新后 **Qwen3.8:27b-mlx** 在 24GB MacBook 上崩溃 (#20669；日志显示内存不足)。  

**中等问题：**  
- **重复令牌限制** 错误意外截断输出 (#20654)。  
- **工具调用解析** 错误处理字面标签 (#20643；已通过 #20672/#20673 修复)。  

---

#### **6. 对应用开发者的影响**  
- **智能体工作流**：检查工具调用输出中的 XML 字面标签（如 `<tool_call>`）以防解析错误 (#20643)。通过分块处理长输出规避令牌限制 (#20654)。  
- **Windows**：自定义部署中为路径添加引号避免 CWE-428 漏洞 (#20671)；关注卸载程序修复 (#20667)。  
- **云模型**：追踪 Clef 2 集成进展 (#20600) 以用于轻量决策任务；测试 NemoChonk 在长上下文场景的效率 (#20649)。  

**调试技巧：**  
- 使用 `OLLAMA_FLASH_ATTENTION=0` + `OLLAMA_NO_THINK=true` (#17739) 隔离 CUDA/思考相关故障。  
- Mac 内存不足时，降级 Qwen3.8 或改用小型变体 (#20669)。  

---  
*[完整 GitHub 动态](https://github.com/ollama/ollama) | [Ollama 文档](https://ollama.com)*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM 技术简报 - 2026-12-19  

#### **今日要闻**  
- **安全与合规**：多个版本（v1.116.0-dev.1 至 v1.108.33-LTS）现强制执行通过 `cosign` 进行的 Docker 镜像签名验证，强化供应链安全（[#59647](https://github.com/BerriAI/litellm/pull/59647)）。  
- **成本追踪修复**：关键补丁修复了 Gemini 计费漏洞（[#49567](https://github.com/BerriAI/litellm/issues/49567)）以及提供商报告的美元数值导致的 100 万倍超额计费问题（[#48398](https://github.com/BerriAI/litellm/issues/48398)）。  
- **路由优化**：新增 "Emissary" 自动路由策略，与 "Switchyard" 并行支持成本感知的模型选择（[#59839](https://github.com/BerriAI/litellm/pull/59839)）。  

#### **版本与破坏性变更**  
- **v1.116.0-dev.1**：为 Claude Code 等工具新增细粒度个人访问令牌（auth v2）（[#59693](https://github.com/BerriAI/litellm/pull/59693)）。  
- **向后移植**：LTS（1.108.x）版本已接收 Gemini 日志记录（[#53422](https://github.com/BerriAI/litellm/pull/53422)）和 Azure 内容过滤器错误传播（[#59647](https://github.com/BerriAI/litellm/pull/59647)）的修复。  

#### **新模型与硬件支持**  
- **Gemini 4 Helium (EAP)**：因早期访问状态保密，已从公共成本地图中移除（[#59850](https://github.com/BerriAI/litellm/pull/59850)）。  
- **GitHub Copilot Gemini**：为解决验证/路由问题，输入令牌上限提升至 983K（[#59852](https://github.com/BerriAI/litellm/pull/59852)）。  

#### **性能与优化**  
- **Vertex AI 批处理**：新增缺失的 `startTime`/`endTime` 字段以精确计算计费时长（[#59660](https://github.com/BerriAI/litellm/pull/59660)）。  
- **Redis 管道**：修复 Redis 7+ 中元素弹出行为，确保缓存一致性（[#52612](https://github.com/BerriAI/litellm/pull/52612)）。  

#### **稳定性与回归问题**  
**严重（P0）：**  
- **Prisma 重连**：因查询引擎崩溃导致的代理不稳定（[#26886](https://github.com/BerriAI/litellm/issues/26886)）—— *尚无修复 PR*。  
- **预算窗口卡死**：无 Redis 时 TPM 限额无法重置（[#47340](https://github.com/BerriAI/litellm/issues/47340)）—— *已在主分支修复*。  

**高优先级（P1）：**  
- **Claude 工具调用**：MCP 自动执行中断客户端工具（[#37031](https://github.com/BerriAI/litellm/issues/37031)）—— *修复中*。  
- **PII 脱敏失效**：Presidio 在 OpenAI 兼容路径中跳过 `tool_calls[].arguments`（[#31950](https://github.com/BerriAI/litellm/issues/31950)）—— *部分修复已合并*。  

#### **对应用开发者的影响**  
1. **升级 LTS 镜像**：确保使用 `cosign verify` 校验 Docker 拉取以保障供应链完整性（[v1.108.33](https://github.com/BerriAI/litellm/releases/tag/v1.108.33)）。  
2. **监控预算**：验证第三方提供商（Azure/Vertex 已从 UI 移除）的成本对账。  
3. **工具使用边界案例**：若使用 Claude Code 等代理客户端，需测试 Claude/MCP 交互（[#37031](https://github.com/BerriAI/litellm/issues/37031)）。  

**格式说明**：为简洁起见，仅链接高影响力问题/PR；完整上下文参见 [GitHub](https://github.com/BerriAI/litellm)。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth 技术摘要：2026-12-19  
*面向AI基础设施工程师的技术分析*  

---  

## 1. **今日亮点**  
- **v0.1.937-beta** 新增与26款应用（GitHub、Notion、Google Workspace）的直接集成及节日主题界面（[#24485](https://github.com/unslothai/unsloth/pull/24485), [#24486](https://github.com/unslothai/unsloth/pull/24486)）。  
- **AMD Strix Halo优化**：开发工具现支持APU的BIOS内存预留配置，避免大模型加载时的OOM终止问题（[#24479](https://github.com/unslothai/unsloth/pull/24479)）。  

---  

## 2. **版本发布与重大变更**  
- **v0.1.937-beta**：  
  - **应用集成**：支持聊天中的`@提及`技能，新增11款主题。  
  - **缺陷修复**：涵盖训练、界面及推理的100多项补丁（[#24488](https://github.com/unslothai/unsloth/pull/24488)）。  

---  

## 3. **新增模型与硬件支持**  
- **Muse Glimmer 1.5-30B-GGUF**：支持CUDA环境下DFlash2草稿模型的自动检测（[#24487](https://github.com/unslothai/unsloth/pull/24487)）。  
- **AMD Radeon AI PRO R9700**：ROCm后端通过验证，修复了LoRA随机丢弃问题（[#22051](https://github.com/unslothai/unsloth/issues/22051)）。  

---  

## 4. **性能与优化**  
- **推理加速**：内核优化带来未明确的性能提升（详情待公布）。  
- **GGUF导出**：大模型导出现改为从磁盘流式读取，而非占用GPU内存（[#24471](https://github.com/unslothai/unsloth/pull/24471)）。  
- **NemoChonk-95B-A7B**：修正索引器缓存的内存计价逻辑，避免溢出（[#24489](https://github.com/unslothai/unsloth/pull/24489)）。  

---  

## 5. **稳定性与回归问题**  
### 严重问题：  
- **AMD Qwen4-35B-A3B**：专家模型无法锁定显存，吞吐量降至13–34 token/秒（暂无修复方案；[#24172](https://github.com/unslothai/unsloth/issues/24172)）。  
- **Metal后端**：自llama.cpp b12966版本起，解码回退至CPU运行，性能下降2–5倍（[#24213](https://github.com/unslothai/unsloth/issues/24213)）。  

### 高危问题：  
- **Windows内存泄漏**：窗口高度在每次保存/恢复周期增加43像素（[#24247](https://github.com/unslothai/unsloth/issues/24247)）。  
- **Triton内核**：非连续的`out`张量会静默破坏内存（已在[#23695](https://github.com/unslothai/unsloth/issues/23695)修复）。  

---  

## 6. **对应用开发者的影响**  
- **避免AMD混合专家模型负载**：在Radeon GPU上运行Qwen4-35B-A3B性能不可靠，需等待专家模型锁定问题解决。  
- **利用应用集成功能**：通过Notion/Linear的直接API调用简化工作流自动化（[#24485](https://github.com/unslothai/unsloth/pull/24485)）。  
- **监控Metal部署**：确认llama.cpp更新后解码未回退至CPU运行。  

---  
*摘要基于GitHub数据生成，截止于2026-12-19。*

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*