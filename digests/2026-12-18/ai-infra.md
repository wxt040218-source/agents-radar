# AI 基础设施日报 2026-12-18

> 生成时间: 2026-12-18 01:43 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# **AI基础设施生态跨项目报告（2026-12-18）**

## **1. 生态概览**  
2026年末的AI基础设施领域呈现高度动态发展，各项目围绕三大核心主题展开：(1) _多模态推理效率_（视觉-文本-动作融合），(2) _硬件多元化_（AMD/Apple/NPU与NVIDIA性能持平），(3) _智能体导向优化_（结构化输出、浏览器自动化与确定性执行）。**vLLM**与**SGLang**领跑规模化服务领域，**llama.cpp**和**Ollama**聚焦边缘/嵌入式部署，**LiteLLM**以强化安全性主导LLM网关市场，**Unsloth**则在微调与应用层工具间架设桥梁。

---  

## **2. 活跃度对比** *(过去24小时)*  
| 项目       | 新开问题 | 合并PR | 活跃版本        | 严重回归问题           |  
|------------|---------|--------|----------------|-----------------------|  
| **vLLM**   | 4       | 3      | 0              | 1 (RTX PRO 6000)      |  
| **SGLang** | 5       | 4      | 0              | 2 (AMD RDNA/内存溢出) |  
| **llama.cpp** | 3    | 6      | 0              | 2 (Vulkan/Intel Arc)  |  
| **Ollama** | 2       | 2      | 1 (v0.40.24-rc1)| 1 (HTTP处理器卡死)    |  
| **LiteLLM** | 1      | 5      | 3 (回溯版本)    | 2 (预算/Gemini)       |  
| **Unsloth** | 1      | 4      | 1 (测试版)      | 1 (AMD速度下降)       |  

*核心洞察*：**SGLang**和**llama.cpp**展现高PR吞吐量，**LiteLLM**在企业级稳定性回溯版本方面领先。  

---  

## **3. 模型支持竞赛**  
- **vLLM**：新增支持**Qwen3.8-Flash-Next-MXFP4**、**DeepSeek-V4**和**ERNIE 5.5**（[#72770](https://github.com/vllm-project/vllm/issues/72770)）。  
- **SGLang**：集成AMD平台**Kimi-K3**单内核（[#57470](https://github.com/sgl-project/sglang/pull/57470)），并提案支持**MP4视频**输入（[#59117](https://github.com/sgl-project/sglang/issues/59117)）。  
- **llama.cpp**：支持**Aion Instruct**与**NemoChonk Nano/Flash**（[PR #35028](https://github.com/ggml-org/llama.cpp/pull/35028)）。  
- **Ollama**：推出浏览器智能体专用**MolmoWeb2**（[#20648](https://github.com/ollama/ollama/issues/20648)）。  
- **Unsloth**：添加**Qwen-Image-2.1**与苹果**oMLX/Splash**支持（[#21528](https://github.com/unslothai/unsloth/issues/21528)）。  

*胜出者*：**vLLM**在商用模型覆盖度领先，**SGLang**则开拓多模态前沿。  

---  

## **4. 性能前沿**  
| 优化领域       | 领先项目              | 突破性进展                                                                 |  
|----------------|-----------------------|---------------------------------------------------------------------------|  
| **KV缓存**     | vLLM, SGLang          | 分层卸载（[#61886](https://github.com/vllm-project/vllm/issues/61886)），按需加载（[PR #52221](https://github.com/sgl-project/sglang/pull/52221)） |  
| **批处理**     | vLLM, llama.cpp       | 批次不变性（[#27433](https://github.com/vllm-project/vllm/issues/27433)），MoE缓存适配（[b13435](https://github.com/ggml-org/llama.cpp/commit/b13435)） |  
| **量化**       | llama.cpp, Ollama     | NVFP4/FP8 GGUF强制标准（[#20636](https://github.com/ollama/ollama/issues/20636)），IQ2/3/4 Vulkan加速（[PR #34121](https://github.com/ggml-org/llama.cpp/pull/34121)） |  
| **分布式**     | SGLang, LiteLLM       | 对称内存增长修复（[#36943](https://github.com/sgl-project/sglang/issues/36943)），代理优化（[#59574](https://github.com/BerriAI/litellm/pull/59574)） |  
| **内核**       | Unsloth, llama.cpp    | ROCm VAE分块（[#24289](https://github.com/unslothai/unsloth/pull/24289)），RDNA3 MMQ修复（[b13418](https://github.com/ggml-org/llama.cpp/commit/b13418)） |  

*趋势*：硬件专用内核（AMD/Apple）与内存效率成为优化重点。  

---  

## **5. 层级定位**  
| 项目        | 核心层级               | 差异化优势                                                                 |  
|-------------|-----------------------|---------------------------------------------------------------------------|  
| **vLLM**    | 推理服务              | 企业级确定性（如批次不变性）与ROCm/CUDA协同设计。                          |  
| **SGLang**  | 多模态服务            | 统一视觉-语言-动作运行时，搭载XGrammar实现结构化输出。                     |  
| **llama.cpp** | 嵌入式/本地推理     | 广泛硬件支持（NPU/ARM）与边缘部署MoE优化。                                 |  
| **Ollama**  | 本地运行时+智能体      | 深度应用集成（如MolmoWeb2）和苹果MLX专注。                                  |  
| **LiteLLM** | LLM网关               | 多供应商安全护栏与成本追踪。                                               |  
| **Unsloth** | 微调+工具链           | 应用集成（@提及功能）与Apple/ROCm微调优化。                                 |  

---  

## **6. 趋势信号与开发者建议**  
- **多模态热潮**：视觉-文本融合（ViT CUDA图、MP4视频）成为关键——测试**vLLM**/[#71462](https://github.com/vllm-project/vllm/issues/71462)与**SGLang**/[#59117](https://github.com/sgl-project/sglang/issues/59117)。  
- **AMD崛起**：ROCm优化（如**Unsloth**/[#24289](https://github.com/unslothai/unsloth/pull/24289)）使AMD具备竞争力——建议重新评估硬件选型。  
- **智能体工具**：**Ollama**的**MolmoWeb2**与**Unsloth**的应用集成（[v0.1.936-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta)）简化智能体工作流。  
- **确定性需求**：**vLLM**的批次不变性（[#27433](https://github.com/vllm-project/vllm/issues/27433)）与**SGLang**的XGrammar（[#57870](https://github.com/sgl-project/sglang/issues/57870)）满足可重现智能体需求。  

*行动指南*：优先选择符合硬件堆栈与确定性要求的项目。智能体开发首选**SGLang/Ollama**，规模化部署优选**vLLM/LiteLLM**。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM 技术简报：2026-12-18**  

#### **1. 今日亮点**  
- **批处理不变性优化**（[#27433](https://github.com/vllm-project/vllm/issues/27433)）取得进展，目标是实现确定性大语言模型推理。  
- **ViT CUDA图支持**面向多模态模型（如Kimi K2.5、Qwen3.5-VL）推进（[#38175](https://github.com/vllm-project/vllm/issues/38175)），降低视觉预处理延迟。  
- **gRPC网关回环**（`GrpcLlm`）接近完成（[#71356](https://github.com/vllm-project/vllm/issues/71356)），支持为外部网关部署无状态前端。  

#### **2. 版本与重大变更**  
*过去24小时内无更新。*  

#### **3. 新模型与硬件支持**  
- **AMD MI355X (gfx950)**：优化了`Qwen3.8-Flash-Next-MXFP4`（[#59575](https://github.com/vllm-project/vllm/issues/59575)）和`Amazon-FMR/Ergo` MXFP4（[#73716](https://github.com/vllm-project/vllm/issues/73716)）的性能表现。  
- **ROCm DeepSeek-V4**稳定性修复（[#41820](https://github.com/vllm-project/vllm/issues/41820)）及**RTX PRO 6000**问题解决（[#40821](https://github.com/vllm-project/vllm/issues/40821)）。  
- **Transformers后端**：提议支持ERNIE 5.5和DeepSeek-V4变体（[#72770](https://github.com/vllm-project/vllm/issues/72770)）。  

#### **4. 性能与优化**  
- **KV卸载**：与张量并行无关的分层KV缓存设计（[#61886](https://github.com/vllm-project/vllm/issues/61886)）持续推进；修复了FS层级的卡顿问题（[#74671](https://github.com/vllm-project/vllm/pull/74671)）。  
- **视觉编码器**：提出GPU端图像缩放/分块处理方案（`mm_device_do_resize`）（[#71462](https://github.com/vllm-project/vllm/issues/71462)）。  
- **实时引擎重配**：关于热重载以避免完全重启的RFC（[#73184](https://github.com/vllm-project/vllm/issues/73184)）。  

#### **5. 稳定性与回归问题**  
- **严重问题**：DeepSeek-V4在RTX PRO 6000上出现卡顿（[#40821](https://github.com/vllm-project/vllm/issues/40821)）——修复方案在评审中。  
- **稀疏MLA**：修复了A100回退崩溃问题（[#75409](https://github.com/vllm-project/vllm/pull/75409)）。  
- **ROCM可扩展KV缓存**：Radeon AI PRO R9700解码速度下降约44%（[#69742](https://github.com/vllm-project/vllm/issues/69742)）。  

#### **6. 对应用开发者的影响**  
- **多模态任务**：随着ViT CUDA图和GPU端缩放的落地，预计延迟将有所改善。建议启用`mm_device_do_normalize`进行测试（[#72871](https://github.com/vllm-project/vllm/issues/72871)）。  
- **有状态代理**：关注`--prefix-caching-mode snapshot`（[#74749](https://github.com/vllm-project/vllm/pull/74749)）以减少重复计算开销。  
- **AMD用户**：针对Qwen/Ergo的MI355X优化可能值得升级，可通过夜间构建版本验证效果。  

*注：为简洁起见，内嵌了问题/PR链接。聚焦可操作性洞察。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

### **SGLang 技术摘要 - 2026-12-18**  

---

#### **1. 今日亮点**  
- **物理人工智能统一化** 取得进展，路线图 [#53203](https://github.com/sgl-project/sglang/issues/53203) 提出在共享服务栈下整合视觉-语言-行动策略与世界模型。  
- **结构化输出草拟** 通过 XGrammar 获得关注 ([RFC #57870](https://github.com/sgl-project/sglang/issues/57870))，提升了工具使用和 JSON 生成的可靠性。  
- **AMD 优化** 持续推进，Kimi-K3 单核集成 ([PR #57470](https://github.com/sgl-project/sglang/pull/57470)) 完成，并修复了 RDNA 波前假设问题 ([#58514](https://github.com/sgl-project/sglang/issues/58514))。  

---

#### **2. 版本与重大变更**  
*过去 24 小时内无新版本发布。*  

---

#### **3. 新模型与硬件支持**  
- **AMD 平台 Kimi-K3**：PR [#57470](https://github.com/sgl-project/sglang/pull/57470) 实现了 AMD 单核的第一阶段 MLA 投影，测试中的 KV/卷积融合草案见 [PR #56178](https://github.com/sgl-project/sglang/pull/56178)。  
- **Apple Silicon**：重新设计提案 [#32321](https://github.com/sgl-project/sglang/issues/32321) 推进了 Torch/MLX 互操作性以支持统一服务。  
- **MP4 视频输入**：功能请求 [#59117](https://github.com/sgl-project/sglang/issues/59117) 旨在为 Messages API 添加内联视频支持。  

---

#### **4. 性能与优化**  
- **DFlash**：针对选择器采样的 CUDA 图重放 ([PR #58256](https://github.com/sgl-project/sglang/pull/58256)) 降低了每步延迟。  
- **HiCache**：需求驱动的层加载回传 ([PR #52221](https://github.com/sgl-project/sglang/pull/52221)) 避免了传输队列瓶颈（Qwen3-VL 编码器速度提升 37–47%）。  
- **JIT 预热**：后台内核预加热 ([PR #55420](https://github.com/sgl-project/sglang/pull/55420)) 将冷启动延迟缩短数秒。  

---

#### **5. 稳定性与回归问题**  
- **严重问题**：  
  - AMD RDNA KV 缓存内核分配了重复槽位 ([#58514](https://github.com/sgl-project/sglang/issues/58514)) — 暂无修复方案。  
  - Kimi-K3 在多节点启动时使用 `cuda_vmm` 传输会出现内存溢出 ([#45345](https://github.com/sgl-project/sglang/issues/45345))。  
- **高级问题**：  
  - 解码批次超过 CUDA 图大小时会转为即时执行，导致吞吐量下降 ([#53431](https://github.com/sgl-project/sglang/issues/53431))。  
  - Mamba/GDN 混合服务器存在设备内存泄漏 ([#54161](https://github.com/sgl-project/sglang/issues/54161))。  
- **已修复**：  
  - NCCL 在对称内存增长时发生死锁的问题 ([#36943](https://github.com/sgl-project/sglang/issues/36943)) — 已解决。  

---

#### **6. 对应用开发者的启示**  
- **工具集成**：XGrammar ([#57870](https://github.com/sgl-project/sglang/issues/57870)) 将简化智能体的结构化输出生成流程。  
- **AMD 用户**：请验证 Kimi-K3 工作负载与单核更新 ([PR #57470](https://github.com/sgl-project/sglang/pull/57470)) 的兼容性。  
- **视频管线**：关注 MP4 支持 ([#59117](https://github.com/sgl-project/sglang/issues/59117)) 以启用多模态流处理。  
- **延迟敏感型应用**：JIT 预热 ([PR #55420](https://github.com/sgl-project/sglang/pull/55420)) 可减少冷启动尖峰 — 建议生产环境启用。  

---  

*摘要基于截至 2026-12-18 的 GitHub 活动生成。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### Llama.cpp 摘要 - 2026-12-18  

#### **今日亮点**  
1. **MoE缓存优化**：新增 `--moe-cache-fit` 参数自动选择专家保留参数（[b13435](https://github.com/ggml-org/llama.cpp/commit/b13435)），提升混合专家模型的内存效率。  
2. **新模型支持**：现支持 Aion Instruct 模型（[b13433](https://github.com/ggml-org/llama.cpp/commit/b13433)），扩展了精调商用模型的生态。  
3. **性能提升**：修复 RDNA3 CUDA MMQ 寄存器溢出问题（[b13418](https://github.com/ggml-org/llama.cpp/commit/b13418)），优化 AMD GPU 推理性能。  

#### **版本与破坏性变更**  
- **无**（今日无破坏性变更或主版本发布）。  

#### **新增模型与硬件支持**  
- **模型**：  
  - Aion Instruct（[b13433](https://github.com/ggml-org/llama.cpp/commit/b13433)）——商用级精调模型。  
  - NemoChonk Nano/Flash（PR [#35028](https://github.com/ggml-org/llama.cpp/pull/35028)）——支持基于 Mistral 的 MoE 变体。  
- **硬件**：  
  - 昇腾 NPU GDN 内核支持（PR [#34803](https://github.com/ggml-org/llama.cpp/pull/34803)）——可在华为 NPU 运行 Qwen3-Next。  
  - Mali GPU 调优（PR [#34771](https://github.com/ggml-org/llama.cpp/pull/34771)）——优化 ARM GPU 的 INT8 点积运算。  

#### **性能与优化**  
- **CUDA**：  
  - RDNA4 GPU 使用 FlashAttention 预填充速度提升约 4 倍（Issue [#30838](https://github.com/ggml-org/llama.cpp/issues/30838)）。  
  - 通过 Vulkan MMVQ 在 RTX 3090 上实现 IQ2/3/4 解码速度提升 21–25%（PR [#34121](https://github.com/ggml-org/llama.cpp/pull/34121)）。  
- **内存**：  
  - KV缓存耗尽时改为暂停/恢复请求而非直接失败（PR [#33562](https://github.com/ggml-org/llama.cpp/pull/33562)），提升高负载下的吞吐量。  

#### **稳定性与回归问题**  
1. **严重问题**：  
   - Vulkan FlashAttention 回退导致 Intel Arc 显卡出现 O(N²) 性能劣化（Issue [#27638](https://github.com/ggml-org/llama.cpp/issues/27638)）。  
   - Qwen4-35B Vulkan 解码速度慢于 Qwen3.6（Issue [#34069](https://github.com/ggml-org/llama.cpp/issues/34069)）。  
2. **中等问题**：  
   - SYCL BF16 GEMM 运算非确定性（Issue [#33941](https://github.com/ggml-org/llama.cpp/issues/33941)）——影响可复现的精调过程。  
   - OpenCL Adreno X2 在驱动 32.0.181.0 下性能下降 7 倍（Issue [#31960](https://github.com/ggml-org/llama.cpp/issues/31960)）。  

#### **对应用开发者的启示**  
- **MoE任务**：使用 `--moe-cache-fit` 参数可自动优化专家保留无需手动调参（[b13435](https://github.com/ggml-org/llama.cpp/commit/b13435)）。  
- **边缘部署**：Mali/Adreno 优化（PR [#34771](https://github.com/ggml-org/llama.cpp/pull/34771)）使移动/嵌入式推理更具可行性。  
- **调试建议**：若需数值可复现性，请验证 SYCL/Vulkan 计算一致性（Issue [#33941](https://github.com/ggml-org/llama.cpp/issues/33941)、[#34069](https://github.com/ggml-org/llama.cpp/issues/34069)）。  

---  
*摘要基于 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) 数据生成。*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

**Ollama 摘要 — 2026-12-18**  

### 1. **今日亮点**  
- **MolmoWeb2 浏览器智能体**（2B-27B 版本）现已[支持本地运行](https://github.com/ollama/ollama/issues/20648），可通过截图分析实现自动化网页任务。  
- 严重调度程序漏洞（[#20632](https://github.com/ollama/ollama/issues/20632)）导致客户端在模型加载队列期间断开连接时 HTTP 处理器挂起，目前尚无修复方案。  
- 原生智能体运行时集成（[PR #20443](https://github.com/ollama/ollama/pull/20443)）取得进展，`ollama run` 可充当具备文件访问能力的编程助手。  

---

### 2. **版本与破坏性变更**  
- **v0.40.24-rc1**：新增 MolmoWeb2 支持，未记录破坏性变更。  

---

### 3. **新模型与硬件支持**  
- **MolmoWeb2**（[文档](https://ollama.com/library/molmoweb2)）：2B-27B 规模的浏览器智能体，支持基于截图的网页任务。通过 `ollama pull molmoweb2:9b` 拉取。  
- **NemoChonk**（[PR #20649](https://github.com/ollama/ollama/pull/20649)）：Mistral 的 95B-A7B/422B-A24B 混合注意力模型，适用于 MLX（Apple Silicon）。  
- **NVFP4/FP8 GGUF**（[#20636](https://github.com/ollama/ollama/issues/20636)）：现强制要求转换时包含每张量缩放系数。  

---

### 4. **性能与优化**  
- **MLX 内存泄漏**：64GB Mac 因历史记录增长未受控导致交换空间耗尽（[#19886](https://github.com/ollama/ollama/issues/19886)）。  
- **Qwen4 MoE**：针对投影/收尾融合优化 Metal 内核（[PR #20339](https://github.com/ollama/ollama/pull/20339)）。  
- **CPU**：AMD Zen 2 IQ1 因 Haswell 后端 PDEP 指令使用出现性能回退（[#20624](https://github.com/ollama/ollama/issues/20624)）。  

---

### 5. **稳定性与回归问题** *(按严重性排序)*  
- **严重**：客户端断开连接时 HTTP 处理器挂起（[#20632](https://github.com/ollama/ollama/issues/20632)）。  
- **高优先级**：RTX 5060（8GB 显存）分配 KV 缓存时触发 CUDA 内存不足（[#20582](https://github.com/ollama/ollama/issues/20582)）。  
- **中优先级**：Qwen3/4 在 Pascal GPU 上崩溃（[#20619](https://github.com/ollama/ollama/issues/20619)）及 MLX 运行时恐慌（[#20594](https://github.com/ollama/ollama/issues/20594)）。  
- **已修复**：Go 工具链 CVE 漏洞（[#20609](https://github.com/ollama/ollama/issues/20609)）于 v0.40.21+ 版本修补。  

---

### 6. **对开发者的影响**  
- **采用 MolmoWeb2** 实现浏览器自动化时需监控 GPU 显存（27B 版本需 ≥24GB 显存）。  
- **处理断开连接**：为 `/api/chat` 请求实现超时机制以避免挂起（[#20632](https://github.com/ollama/ollama/issues/20632)）。  
- **谨慎升级**：测试 NVFP4/FP8 模型是否符合缩放张量规范（[#20637](https://github.com/ollama/ollama/issues/20637)）。  

*风格说明：保持最小编辑性，优先提供可操作建议，并通过 GitHub 链接支持深入查阅。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### **LiteLLM 简报 – 2026-12-18**  

---

#### **1. 今日要点**  
- **安全加固**：代理请求验证、MCP登录检查及防护栏计费对齐已部署至稳定分支 ([#59547](https://github.com/BerriAI/litellm/pull/59547), [#59550](https://github.com/BerriAI/litellm/pull/59550))。  
- **成本追踪修复**：将自定义定价检查反向移植至稳定分支，并解决代理聊天补全的分层计费差异问题 ([#59574](https://github.com/BerriAI/litellm/pull/59574), [#59576](https://github.com/BerriAI/litellm/pull/59576))。  
- **防护栏扩展**：实时语音会话现已筛查系统指令，且MCP工具调用全面集成至请求防护栏 ([#59038](https://github.com/BerriAI/litellm/pull/59038), [#59364](https://github.com/BerriAI/litellm/pull/59364))。  

---

#### **2. 版本与重大变更**  
- **稳定版更新**：针对自定义定价查询和安全漏洞的反向移植已覆盖 `stable/1.112.x`、`stable/1.113.x` 和 `stable/1.114.x`。  
  - **迁移提示**：使用JWT-upserted teams且配置 `default_team_params.models` 的团队需在更新后显式授予模型访问权限 ([#52387](https://github.com/BerriAI/litellm/pull/52387))。  

---

#### **3. 新模型与硬件支持**  
- **Bedrock印度区域**：新增对Claude模型 `in.` 前缀的识别，支持印度部署的提示缓存与令牌计数 ([#58936](https://github.com/BerriAI/litellm/pull/58936))。  

---

#### **4. 性能与优化**  
- **成本查询优化**：减少SDK/代理请求中的冗余定价字段检查，提升高吞吐工作流的响应速度 ([#59574](https://github.com/BerriAI/litellm/pull/59574))。  
- **供应商参数审计**：发现2,357处供应商声明与实际支持请求参数间的差异 ([#57686](https://github.com/BerriAI/litellm/pull/57686))。  

---

#### **5. 稳定性与回归问题**  
**严重 (P1):**  
- **预算绕过**：Redis TTL失效导致终端用户预算超支 ([#34238](https://github.com/BerriAI/litellm/issues/34238)) – *暂无修复PR*。  
- **Gemini 503错误**：高负载下间歇性出现503/APIConnectionError ([#50434](https://github.com/BerriAI/litellm/issues/50434)) – *调查中*。  

**高优先级 (P2):**  
- **工具错误掩码**：Anthropic `tool_result.is_error` 在OpenAI转换中丢失 ([#44979](https://github.com/BerriAI/litellm/issues/44979)) – *修复审查中*。  
- **MCP OAuth2令牌交换**：尽管IdP响应有效仍返回泛用“无有效令牌”错误 ([#42477](https://github.com/BerriAI/litellm/issues/42477)) – *修复测试中*。  

---

#### **6. 对应用开发者的影响**  
- **安全**：审核防护栏配置，确保显式处理MCP工具调用错误 ([#37031](https://github.com/BerriAI/litellm/issues/37031), [#49359](https://github.com/BerriAI/litellm/issues/49359))。  
- **成本追踪**：验证自定义定价层级是否正确应用，尤其是弹性输入场景 ([#59576](https://github.com/BerriAI/litellm/pull/59576))。  
- **区域就绪性**：测试Bedrock `in.` 部署的Claude专属功能（如Haiku 4.5令牌计数） ([#58936](https://github.com/BerriAI/litellm/pull/58936))。  

**行动项**：升级稳定分支以获取安全补丁，并监控Gemini部署的稳定性。  

---  
*风格：聚焦基础设施洞察，通过GitHub引用确保可追溯性。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

**Unsloth 技术简报 - 2026年12月18日**  

### 1. **今日要闻**  
Unsloth v0.1.936-beta 新增**与26款应用（GitHub、Notion、Google Workspace等）的直接集成**，通过聊天中的@提及功能为模型提供无缝工具支持。节日主题UI更新包含**11款圣诞/冬季主题**，后端改进则针对Apple Silicon（支持oMLX/Splash引擎）并优化了Qwen-Image-2.1在ROCm平台的解码性能。  

### 2. **版本发布与重大变更**  
- **v0.1.936-beta**：[应用集成](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta)、主题更新，以及修复llama.cpp速度回退的[错误修正](https://github.com/unslothai/unsloth/issues/22854)。  

### 3. **新模型与硬件支持**  
- **macOS**：为Apple Silicon（M系列芯片）原生支持[oMLX](https://omlx.ai/)和[Splash](https://github.com/unslothai/unsloth/issues/21528)推理引擎。  
- **Qwen-Image-2.1**：为16GB以上显存的ROCm GPU（如RX 9060 XT）优化[40x40 VAE图块解码](https://github.com/unslothai/unsloth/pull/24289)。  

### 4. **性能与优化**  
- **ROCm**：通过[潜在图块缩放技术](https://github.com/unslothai/unsloth/pull/24289)，RX 9060 XT上Qwen-Image-2.1解码速度提升2.3倍（9→4图块）。  
- **MoE模型**：为24GB显存的CUDA显卡自动配置Qwen4-35B-A3B的[分层预留内存](https://github.com/unslothai/unsloth/pull/24293)。  
- **可训练token**：[分块损失计算](https://github.com/unslothai/unsloth/pull/24291)降低PEFT语言模型头部的内存开销。  

### 5. **稳定性与问题追踪**  
- **严重**：RX 7900 GRE用户报告因RAM锁缺失导致Qwen4-35B-A3B[性能下降约60%](https://github.com/unslothai/unsloth/issues/24172)（修复方案审核中）。  
- **高优先级**：NumPy/torch图像输入导致[视觉数据整理器崩溃](https://github.com/unslothai/unsloth/issues/24085)（补丁已合并）。  
- **中优先级**：Ubuntu 24.04上即便配置MCP仍出现[Blender集成失效](https://github.com/unslothai/unsloth/issues/23779)。  

### 6. **对应用开发者的影响**  
- **智能体工具链**：利用新版[应用集成](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta)实现跨平台工作流（如GitHub+Linear）。  
- **macOS开发者**：测试[oMLX/Splash](https://github.com/unslothai/unsloth/issues/21528)以本地推理规避CUDA依赖。  
- **内存敏感型应用**：关注[ROCm优化](https://github.com/unslothai/unsloth/pull/24289)对多图像流程的影响，显存不足时可降低分辨率。  

**完整基准测试与PR详情请参阅[Unsloth GitHub仓库](https://github.com/unslothai/unsloth)。**

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*