# AI 基础设施日报 2026-12-20

> 生成时间: 2026-12-20 01:25 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# **AI基础设施跨项目报告 — 2026-12-20**

## **1. 生态概览**  
AI基础设施领域仍呈碎片化态势，各项目在技术栈不同层级专精发展。**vLLM与SGLang**主导高性能推理领域（尤擅MoE架构与长上下文负载），**llama.cpp和Ollama**则专注边缘/桌面端部署并提供广泛硬件支持。**LiteLLM**巩固了其作为通用API网关的地位，**Unsloth**在微调与智能体框架领域开辟细分市场。AMD GPU支持已成标配，MXFP4、BF16和FP8优化对Mistral 5 Nano等新一代模型至关重要。

---

## **2. 项目活跃度对比**  
| 项目       | 新问题(24h) | 进行中PR(24h) | 发布状态                  |  
|------------|-------------|---------------|---------------------------|  
| vLLM       | 3           | 4             | 稳定版（无破坏性变更）    |  
| SGLang     | 2           | 5             | MoE/NVLink功能草案RFC阶段 |  
| llama.cpp  | 1           | 3             | Vulkan MoE内核已合并      |  
| Ollama     | 2           | 1             | `v0.40.25`（侧重MLX）     |  
| LiteLLM    | 4           | 2             | `v1.114.2`（支持Cosign）  |  
| Unsloth    | 5           | 1             | `v0.1.939-beta`（Muse Glimmer） |  

**核心洞察**：Unsloth和LiteLLM的高问题周转率反映其快速功能迭代与集成痛点。  

---

## **3. 模型支持竞赛**  
| 项目       | 新增支持模型/架构(24h)                          | 领先优势                |  
|------------|------------------------------------------------|------------------------|  
| vLLM       | Mistral 5 Nano (95B MoE), Muse Spark Open (Intel XPU) | 🥇 最广厂商覆盖度    |  
| SGLang     | Kimi-K3 SSM (BF16), H3 VAE (零拷贝CUDA)        | 🥈 专业多模态支持    |  
| llama.cpp  | NemoChonk循环网络, Intel Arc Pro B70 Vulkan    | 🥉 边缘计算优先      |  
| Unsloth    | Meta Muse Glimmer 1.5 (30B视觉), Mistral 5 Nano | 🚀 最快新模型适配    |  

**趋势**：MoE支持（MXFP4、融合内核）成为主战场，vLLM与SGLang处于领先。  

---

## **4. 性能前沿**  
- **KV缓存**：vLLM基于Rust的管理方案([#72875](https://github.com/vllm-project/vllm/issues/72875))对决SGLang的HostShm Allreduce([#59387](https://github.com/sgl-project/sglang/issues/59387))  
- **量化技术**：llama.cpp的Q2_K→Q8_0矩阵乘法优化(+12%提速, [#35103](https://github.com/ggml-org/llama.cpp/pull/35103))对比vLLM的MXFP4 MoE方案  
- **分布式服务**：SGLang原生支持NVLink的SymmEP架构([#59592](https://github.com/sgl-project/sglang/issues/59592))针对GH200/NVLink集群优化  
- **计算内核**：Unsloth的Triton回退方案([#17726](https://github.com/unslothai/unsloth/pull/17726))对垒SGLang的FlashInfer FMHA([#59780](https://github.com/sgl-project/sglang/pull/59780))  

**赢家**：超大规模场景选SGLang，边缘效率优选llama.cpp。  

---

## **5. 层级定位**  
| 层级               | 代表项目                   | 差异化优势                              |  
|--------------------|---------------------------|-----------------------------------------|  
| **推理引擎**       | vLLM, SGLang              | 高吞吐、MoE支持、多GPU协同             |  
| **本地运行时**     | llama.cpp, Ollama         | 广泛硬件兼容、量化技术                 |  
| **网关层**         | LiteLLM                   | 统一API、多提供商工具调用              |  
| **微调框架**       | Unsloth                   | 智能体框架、内存管理                   |  

**缺口**：尚无项目能完整桥接分布式服务与边缘部署。  

---

## **6. 趋势信号**  
- **硬件大战**：AMD（MI300X/CDNA3）与Intel（Arc Pro B70）已与NVIDIA平起平坐  
- **MoE普及**：Mistral 5 Nano的95B/7B激活架构要求MXFP4与专家调度优化([vLLM #73053](https://github.com/vllm-project/vllm/pull/73053))  
- **智能体就绪**：Unsloth Claw([#23523](https://github.com/unslothai/unsloth/pull/23523))与LiteLLM工具调用缺陷([#48145](https://github.com/BerriAI/litellm/issues/48145))凸显可靠智能体需求  

**行动项**：  
- 在GH200集群测试KV卸载修复([vLLM #75905](https://github.com/vllm-project/vllm/pull/75905))  
- 在Intel/AMD平台基准测试Vulkan MoE内核([llama.cpp #33745](https://github.com/ggml-org/llama.cpp/pull/33745))  
- 审核LiteLLM工具调用转译对智能体工作流的影响  

**风格说明**：数据驱动、简明扼要、为基础设施团队提供行动指南。  
**数据来源**：GitHub截至2026-12-20的活动数据。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM 技术摘要 — 2026-12-20**  

#### **1. 今日亮点**  
- **AMD GPU 优化**：针对 MI355X (`gfx950`) 平台的 `Qwen3.8-Flash-Next` 模型性能优化取得进展，重点包括 MXFP4 混合专家和 QuerySparse 注意力机制优化（[#59575](https://github.com/vllm-project/vllm/issues/59575)）。  
- **KV 卸载稳定性**：关键修复解决了跨主机文件系统层文件大小不匹配问题（例如 GH200 的 64KiB 页与标准 4KiB 页差异）及点对点验证漏洞（[#75711](https://github.com/vllm-project/vllm/issues/75711)、[#75820](https://github.com/vllm-project/vllm/pull/75820)）。  
- **前端效率**：基于 Rust 的 KV 缓存管理方案获得关注，提议替代 Python 组件以支持长上下文工作负载（[#72875](https://github.com/vllm-project/vllm/issues/72875)）。  

#### **2. 版本与破坏性变更**  
*过去24小时内无更新。*  

#### **3. 新模型与硬件支持**  
- **Mistral 5 Nano (ROCm)**：初步支持 AMD CDNA3 (`gfx942`: MI300X/MI325X) 平台上的 `mistralai/NemoChonk-Nano-95B-A7B-Preview` 模型（MXFP4 专家模式）（[#75802](https://github.com/vllm-project/vllm/issues/75802)）。  
- **Intel XPU**：新增对 Intel Arc Pro B70 的 Muse Spark Open 模型支持（[#75504](https://github.com/vllm-project/vllm/pull/75504)）。  

#### **4. 性能与优化**  
- **DeepSeek-V4.1**：提议在 MXFP4 索引器预填充阶段跳过非候选块（A800 基准测试显示约 2.9 倍加速）（[#75124](https://github.com/vllm-project/vllm/issues/75124)）。  
- **DSpark**：通过融合约 100 个小内核，Top-k Markov 游走内核合并降低单步开销（[#64033](https://github.com/vllm-project/vllm/pull/64033)）。  
- **EP 专家分布**：采用零校准协方差分配策略优化混合专家模型的负载均衡（[#73053](https://github.com/vllm-project/vllm/pull/73053)）。  

#### **5. 稳定性与回归问题**  
- **严重问题**：  
  - **文件系统层损坏**：4KiB 页主机生成的文件无法在 64KiB 页系统（如 GH200/GB200）加载—修复见 [#75905](https://github.com/vllm-project/vllm/pull/75905)。  
  - **泰文文本异常**：`Qwen3.8-Flash-Next` 在 vLLM 下输出异常泰文（llama.cpp 无此问题）（[#54739](https://github.com/vllm-project/vllm/issues/54739)）。  
- **中度问题**：  
  - **Intel XPU 加载卡顿**：Arc Pro B70 在分片加载时出现内存错误（[#61300](https://github.com/vllm-project/vllm/issues/61300)）。  
  - **FP8 LoRA 内核损坏**：硬编码的 `float8e4nv` 转换导致 `float8_e5m2` 支持失效（[#75787](https://github.com/vllm-project/vllm/issues/75787)）。  

#### **6. 对开发者的影响**  
- **升级建议**：部署 [#75905](https://github.com/vllm-project/vllm/pull/75905) 以避免混合页大小环境（如 GH200 集群）中的 KV 卸载崩溃。  
- **模型选择**：Mistral 5 Nano（95B/7B 活跃参数）现可在 AMD MI300X 平台配合 MXFP4 量化使用。  
- **性能调优**：为混合专家工作负载启用 `initial_placement="covariance"` 以减少扩展时的专家争夺。  

---  
*摘要基于 GitHub 2026-12-20 数据生成。实时更新请关注 [vLLM 代码库](https://github.com/vllm-project/vllm)。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

### **SGLang 技术简报：2026-12-20**  

---

#### **1. 今日要点**  
- **扩散模型与视频优化**：多模态流水线显著改进，包括 H3 VAE 的零拷贝 CUDA 瓦片组装（[#59782](https://github.com/sgl-project/sglang/pull/59782)）以及 SM100（Blackwell）的 FlashInfer FMHA 支持（[#59780](https://github.com/sgl-project/sglang/pull/59780)）。  
- **混合专家系统（MoE）与专家并行**：针对 NVLink 原生对称专家全交换（SymmEP All-to-All）的草案 RFC（[#59592](https://github.com/sgl-project/sglang/issues/59592)）和声明式 MoE 执行规划（[#59591](https://github.com/sgl-project/sglang/issues/59591)）旨在简化大规模 MoE 部署。  
- **CI 稳定性**：持续存在的间歇性测试问题仍是焦点，NVIDIA PR 监护流程中已有 500+ 条讨论（[#42752](https://github.com/sgl-project/sglang/issues/42752)）。  

#### **2. 版本与破坏性变更**  
*过去24小时内无新版本发布。*  

#### **3. 新模型与硬件支持**  
- **AMD RDNA3/4**：gfx1100/gfx1201 的 ROCm 支持进展，包括 CI 计划（[#46900](https://github.com/sgl-project/sglang/issues/46900)）和 MI300X 的 FlyDSL 内核优化（[#59788](https://github.com/sgl-project/sglang/pull/59788)）。  
- **FlashInfer BF16**：已在 SM100/103 上为 Kimi-K3 SSM 状态启用（[#49454](https://github.com/sgl-project/sglang/issues/49454)）。  

#### **4. 性能与优化**  
- **Blackwell 路由**：针对 B200 优化的混合注意力路由与 Ulysses 流水线（相比 cuDNN SDPA 提速约5–8%）（[#59781](https://github.com/sgl-project/sglang/pull/59781)）。  
- **HostShm 全局归约**：提出 PCIe 多 GPU 回退方案以缓解非 XGMI 瓶颈（[#59387](https://github.com/sgl-project/sglang/issues/59387)）。  
- **密集 DWDP**：已支持 Block-FP8 及 DeepSeek MLA/共享专家（[#59401](https://github.com/sgl-project/sglang/pull/59401)）。  

#### **5. 稳定性与回归问题**  
- **严重**：FlashInfer 自动选择在 `head_dim=32` 模型（如 BGE-small）上崩溃（[#59541](https://github.com/sgl-project/sglang/issues/59541)）。  
- **高优先级**：混合 SWA KV 池在 `--dcp-size` 参数下出现内存溢出（[#59670](https://github.com/sgl-project/sglang/issues/59670)）。  
- **已修复**：多模态请求中 `fastokens` 分词器后端的死锁问题（[#45310](https://github.com/sgl-project/sglang/issues/45310)）。  

#### **6. 对应用开发者的影响**  
- **视频/图像流水线**：扩散任务（如 H3 VAE）的延迟和内存占用将降低。可通过 `--mm-feature-shm-budget-mb` 管理共享内存（[#58572](https://github.com/sgl-project/sglang/pull/58572)）。  
- **Blackwell 用户**：为密集注意力模型启用新版 `cute-dsl` FMHA 和 Ulysses 优化（[#59780](https://github.com/sgl-project/sglang/pull/59780)）。  
- **工具调用**：注意严格模式下的模式验证行为，特别是 `qwen3_coder` 和部分工具失败场景（[#45224](https://github.com/sgl-project/sglang/issues/45224), [#45225](https://github.com/sgl-project/sglang/issues/45225)）。  

---  
*简报由 [sgl-project/sglang](https://github.com/sgl-project/sglang) 提供。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

## **llama.cpp 技术摘要 - 2026-12-20**  

### **1. 今日亮点**  
- **CUDA优化**：为 **Q2_K MMQ再量化** ([#35103](https://github.com/ggml-org/llama.cpp/pull/35103)) 和 **Turing+架构的闪存注意力内核** ([#33995](https://github.com/ggml-org/llama.cpp/pull/33995)) 提交代码。  
- **Vulkan MoE支持扩展**：新增 **融合专家内核** ([#33745](https://github.com/ggml-org/llama.cpp/pull/33745)) 和 **BF16矩阵乘法支持** ([#34878](https://github.com/ggml-org/llama.cpp/pull/34878))。  
- **推测性解码分歧**确认为量化依赖性问题 ([#25618](https://github.com/ggml-org/llama.cpp/issues/25618))，问题排查中。  

### **2. 版本发布与破坏性变更** *(今日无)*  

### **3. 新模型与硬件支持**  
- 为混合模型启用 **NemoChonk循环回滚** ([#35206](https://github.com/ggml-org/llama.cpp/pull/35206))。  
- **Intel Arc Pro B70 (Linux ANV)** 的Vulkan闪存注意力优化进行中 ([#35083](https://github.com/ggml-org/llama.cpp/pull/35083))。  
- **Adreno 830 (Android)** 修复Q4_K矩阵向量流水线问题 ([#34728](https://github.com/ggml-org/llama.cpp/pull/34728))。  

### **4. 性能与优化**  
- **MMQ内核调优**：  
  - **Q2_K → Q8_0再量化** 加载实现 **CUDA上MMQ MMA加速12%** ([#35103](https://github.com/ggml-org/llama.cpp/pull/35103))。  
  - 恢复 **Mali-G715 INT8点积运算** 路径 ([#34771](https://github.com/ggml-org/llama.cpp/pull/34771))。  
- **Vulkan MoE** 解码速度提升 **2.1倍**，得益于融合门控+上下行内核 ([#33745](https://github.com/ggml-org/llama.cpp/pull/33745))。  
- **注意力掩码填充** CPU开销降低 **7毫秒/批次** ([#35270](https://github.com/ggml-org/llama.cpp/pull/35270))。  

### **5. 稳定性与回归问题**  
- **严重问题**：  
  - **SYCL内存溢出** 与 `--fit` 标志同时出现 ([#27595](https://github.com/ggml-org/llama.cpp/issues/27595))。 *修复待定。*  
  - **Vulkan coopmat2崩溃** 发生在RTX 5090配合f32累加器时 ([#35147](https://github.com/ggml-org/llama.cpp/pull/35147))。 *PR中已缓解。*  
- **值得注意**：  
  - **混合模型检查点失效** ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055))。  
  - **AMD RDNA1预填充性能回退** 于Vulkan ([#34753](https://github.com/ggml-org/llama.cpp/issues/34753))。  

### **6. 对应用开发者的影响**  
- **MoE工作负载**：利用 **Vulkan融合内核** 实现 **解码速度翻倍**（测试时启用 `--vulkan-moe-fused`）。  
- **推测性解码**：对照 **BF16基准** 验证输出以避免量化偏差 ([#25618](https://github.com/ggml-org/llama.cpp/issues/25618))。  
- **路由扩展性**：关注 **空闲工作线程终止** 功能 ([#25570](https://github.com/ggml-org/llama.cpp/issues/25570)) 以优化资源使用。  

**基础架构团队注意**：优先测试Vulkan MoE内核及SYCL `--fit`边界案例。评估 **Q2_K MMQ** 在Turing+ GPU上的增益。  

---  
*结构化生成自 [llama.app](https://llama.app) | [认证文件](https://github.com/ggml-org/llama.cpp/attestations/83942362)*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### **Ollama 动态摘要 – 2026-12-20**  

---

#### **1. 今日要点**  
- **MLX 后端扩展**：`v0.40.25` 新增 [NemoChonk (Mistral 5) 量化支持](https://github.com/ollama/ollama/pull/20649)，为 Apple Silicon 提供高吞吐量推理能力。  
- **内存泄漏缺陷**：Qwen3.8 的 MLX 运行器存在严重回归问题 ([#19891](https://github.com/ollama/ollama/issues/19891))，导致内存无限增长（约 0.6 GiB/提示），影响 Mac Studio 用户。  
- **AMD ROCm 稳定性**：Radeon 890M 上运行 `gemma4:31b` 出现段错误 ([#20691](https://github.com/ollama/ollama/issues/20691))，加之内存分配疑问 ([#20435](https://github.com/ollama/ollama/issues/20435))，暴露出 APU 支持短板。  

---

#### **2. 版本发布与破坏性变更**  
- **`v0.40.25`**：  
  - 为 MLX 运行器添加草稿块验证功能 ([#20590](https://github.com/ollama/ollama/pull/20590))。  
  - CLI 模式下跳过浏览器启动（部分修复 Windows 问题）。  

---

#### **3. 新模型与硬件支持**  
- **模型**：  
  - 通过 MLX 支持 `NemoChonk-Mistral5`（量化主干导入）([#20649](https://github.com/ollama/ollama/pull/20649))。  
- **硬件**：  
  - AMD APU 内存管理机制正接受审查 ([#20435](https://github.com/ollama/ollama/issues/20435))。  

---

#### **4. 性能与优化**  
- **冷加载性能倒退**：DGX Spark 用户反馈 `v0.40.21` 中 81 GB MoE 模型加载速度下降约 2 倍（`20 秒 → 50 秒`）([#20219](https://github.com/ollama/ollama/issues/20219))。  
- **前缀缓存复用**：实验性 Linux 专属指令 `OLLAMA_PREFILL_CACHE=1` 支持跨重载复用系统提示 ([#17953](https://github.com/ollama/ollama/pull/17953))。  

---

#### **5. 稳定性与回归问题**  
- **严重问题**：  
  - `qwen3.8-flash-next` 的 MLX 内存泄漏 ([#19891](https://github.com/ollama/ollama/issues/19891)) —— 目前无修复方案。  
  - ROCm 上运行 `gemma4:31b` 出现段错误 ([#20691](https://github.com/ollama/ollama/issues/20691))。  
- **高危问题**：  
  - 设置 `OLLAMA_HOST` 时 Windows 系统挂起 ([#13377](https://github.com/ollama/ollama/issues/13377))。  
- **中等问题**：  
  - 更新后 Qwen3.8:27b-MLX 与 24GB 内存 MacBook 不兼容 ([#20669](https://github.com/ollama/ollama/issues/20669))。  

---

#### **6. 应用开发者须知**  
- **大型 MoE 模型请避免使用 `v0.40.21`**（建议改用 `v0.40.19` 或更高版本）。  
- **MLX 用户**：长期会话中需监控内存增长，尽可能采用无状态工作流。  
- **AMD 临时方案**：ROCm 修复前，建议在 CUDA/NVIDIA 设备测试 `gemma4` 工作负载。  
- **新工具**：[Ergo](https://github.com/ollama/ollama/pull/20697) 和 [Tingo](https://github.com/ollama/ollama/pull/20687) 等集成扩展了本地优先 AI 应用场景。  

--- 

**🔍 详细追踪入口：**  
- [Ollama GitHub](https://github.com/ollama/ollama) | [待解决问题](https://github.com/ollama/ollama/issues) | [拉取请求](https://github.com/ollama/ollama/pulls)

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM 技术摘要 - 2026-12-20  
*面向AI基础设施工程师的结构化报告*  

---

#### **今日要点**  
- **大模型翻译缺陷**成为讨论焦点，涉及供应商转换时工具标志（`strict`、`is_error`）被静默丢弃的问题（[#48145](https://github.com/BerriAI/litellm/issues/48145)、[#44979](https://github.com/BerriAI/litellm/issues/44979)）。  
- 云端**智能体发现**功能取得重要进展，用户界面与代理端更新支持多供应商智能体的集中管理（[PR #59109](https://github.com/BerriAI/litellm/pull/59109)、[#59108](https://github.com/BerriAI/litellm/pull/59108)）。  

---

#### **版本发布与重大变更**  
- **v1.114.2**：支持Cosign验证（[说明文档](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)）。  
  - 无破坏性变更，重点修复Vertex AI速率限制问题（关联[#59922](https://github.com/BerriAI/litellm/issues/59922)）。  

---

#### **新模型与硬件支持**  
- **Maple Proxy**：申请作为首选OpenAI兼容供应商（[#58962](https://github.com/BerriAI/litellm/issues/58962)），目标支持如`maple/gpt-oss-120b`等 enclave验证模型。  
- **Gemma 4.31b-IT**：上报了`reasoning_effort`参数透传至Gemini API的缺陷（[#44814](https://github.com/BerriAI/litellm/issues/44814)）。  

---

#### **性能与优化**  
- **路由启动**：通过优化不区分大小写的模型成本查询，修复部署注册时的O(n²)性能瓶颈（[#59778](https://github.com/BerriAI/litellm/issues/59778)，修复于[PR #59778](https://github.com/BerriAI/litellm/pull/59778)）。  
- **嵌入预处理**：需改进单输入与批量验证的令牌限额处理机制（[#35627](https://github.com/BerriAI/litellm/issues/35627)）。  

---

#### **稳定性与回归问题**  
- **严重问题**：  
  - OpenAI兼容供应商静默丢弃JSON定义的工具调用（[#48145](https://github.com/BerriAI/litellm/issues/48145)）——影响智能体工作流可靠性。  
  - 代理接口`/model/new`在返回200时丢失计费信息，导致$0账单（[#58561](https://github.com/BerriAI/litellm/issues/58561)）。  
- **高危问题**：  
  - 长会话健康检查期间的上下文驱逐（[#49930](https://github.com/BerriAI/litellm/issues/49930)）。  
  - Bedrock Converse在交错流中重复生成工具ID（[#59820](https://github.com/BerriAI/litellm/issues/59820)，已修复）。  

---

#### **对应用开发者的影响**  
- **验证工具完整性**：若使用多供应商工具调用，需检查翻译过程中是否丢失标志（`strict`、`is_error`）。  
- **监控代理部署**：确保模型定价明确写入`config.yaml`而非`model_info`（[#58561](https://github.com/BerriAI/litellm/issues/58561)）。  
- **升级路由组件**：部署[启动优化方案](https://github.com/BerriAI/litellm/pull/59778)以减少大规模部署的冷启动延迟。  

---  
*摘要生成自2026-12-20的[LiteLLM GitHub](https://github.com/BerriAI/litellm)动态。*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# **Unsloth 技术摘要 - 2026-12-20**  

## **1. 今日亮点**  
- Unsloth 新增对 **Meta Muse Glimmer 1.5** 的支持——这是一款拥有100万+ token上下文窗口的300亿参数视觉模型，可实现本地运行AI代理与代码任务 ([#24469](https://github.com/unslothai/unsloth/issues/24469))。  
- 现已集成 **Mistral 5 Nano（67亿活跃参数）**，优化 **950亿MoE模型推理**效率 ([#24343](https://github.com/unslothai/unsloth/issues/24343))。  
- **Unsloth Claw** PR标志着向常驻个人代理框架的演进，支持计划任务与内存管理 ([#23523](https://github.com/unslothai/unsloth/pull/23523))。  

## **2. 版本与重大变更**  
- **v0.1.939-beta**：新增Muse Glimmer 1.5与Mistral Nano支持。注意事项：  
  - Linux Strix Halo (gfx1151)平台现优先采用ROCm运行时而非Vulkan，因性能提升显著 ([#24612](https://github.com/unslothai/unsloth/pull/24612))。  
  - Windows AMD用户报告自动上下文分配存在VRAM问题，建议手动调优 ([#23525](https://github.com/unslothai/unsloth/issues/23525))。  

## **3. 新模型与硬件支持**  
- **模型**：  
  - **Meta Muse Glimmer 1.5 (300亿)** ([文档](https://unsloth.ai/docs/models/muse-glimmer)) & **Mistral 5 Nano (950亿MoE，67亿活跃参数)** ([#24343](https://github.com/unslothai/unsloth/issues/24343))。  
- **硬件**：  
  - **Apple Silicon**：自`llama.cpp b12966`起，Metal后端出现注意力解码回退至CPU的情况 ([#24213](https://github.com/unslothai/unsloth/issues/24213))。  
  - **AMD RDNA4 (gfx1201)**：运行Qwen4-35B-A3B GGUF时出现卡顿；Strix Halo (gfx1151)表现稳定 ([#21520](https://github.com/unslothai/unsloth/issues/21520))。  

## **4. 性能与优化**  
- **吞吐量下降**：多起更新后性能下降报告（如RTX3060从70→20 token/秒，RX 6800 XT从49→18 token/秒）([#22937](https://github.com/unslothai/unsloth/issues/22937), [#22854](https://github.com/unslothai/unsloth/issues/22854))。  
- **VRAM分配**：Windows AMD GPU显存报告不准确，导致上下文分配欠优 ([#24172](https://github.com/unslothai/unsloth/issues/24172))。  
- **优化措施**：  
  - INT8注意力计算现可在CUDA内核失败时回退至Triton ([#17726](https://github.com/unslothai/unsloth/pull/17726))。  
  - 请求为macOS平台`qwen4_moe`添加MLX运行时支持 ([#21543](https://github.com/unslothai/unsloth/issues/21543))。  

## **5. 稳定性与缺陷**  
- **严重问题**：  
  - **AMD显卡**：Qwen4 GGUF导致Radeon AI PRO R9700卡死 ([#21520](https://github.com/unslothai/unsloth/issues/21520))，修复中。  
  - **Windows**：MXC安装器在非ASCII路径下因编码错误崩溃 ([#24514](https://github.com/unslothai/unsloth/issues/24514))。  
- **高危问题**：  
  - **CPU回退**：Intel Arc B70因VRAM告警默认使用CPU处理视觉任务 ([#24171](https://github.com/unslothai/unsloth/issues/24171))。  
- **已修复**：  
  - ROCm运行时现能正确优先分配GPU显存而非主机内存 ([#23525](https://github.com/unslothai/unsloth/issues/23525))。  

## **6. 对应用开发者的影响**  
- **采用Muse Glimmer处理长上下文视觉任务**，但需在目标硬件验证吞吐量（已知存在性能回退）。  
- **AMD用户**：建议手动锁定专家层至内存或降级以获得稳定Qwen4性能 ([#24172](https://github.com/unslothai/unsloth/issues/24172))。  
- **关注Unsloth Claw PR** ([#23523](https://github.com/unslothai/unsloth/pull/23523))，即将发布代理调度与内存管理API。  
- **避免在系统提示中使用`{{$time}}`**——会触发每条消息的完全重处理 ([#21521](https://github.com/unslothai/unsloth/issues/21521))。  

---  
**格式要求**：简洁、关联issue/PR、为基础设施团队提供可操作建议。  
**反馈**？请回复具体问题以获取深度解读。

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*