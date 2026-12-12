# AI 基础设施日报 2026-12-12

> 生成时间: 2026-12-12 11:58 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

### **跨项目AI基础设施报告（2026-12-12）**  
*面向基础设施工程师与技术决策者*  

---

#### **1. 生态概览**  
AI基础设施领域正快速分化：**vLLM与SGLang**主导高规模推理服务（如GrpcLlm网关、PD解耦架构），**llama.cpp和Ollama**聚焦边缘/MLX优化。**LiteLLM**领跑多供应商抽象层，**Unsloth**则以GGUF训练占据微调细分市场。核心趋势包括硬件专用内核（如SM120、Ryzen AI）、确定性解码缺陷及成本感知路由。  

---

#### **2. 活跃度对比**  
| **项目**    | **关键问题**                                | **合并PR数（24小时）** | **发布状态**            |  
|-------------|--------------------------------------------|-----------------------|-------------------------|  
| **vLLM**    | 2项（Qwen3.8错误、NIXL段故障）              | 5                    | 稳定版，近期无更新      |  
| **SGLang**  | 3项（PD+Mamba数据损坏、认证绕过）           | 4                    | 未发布正式版            |  
| **llama.cpp**| 2项（CUDA内存访问、Vulkan卡死）             | 6                    | 未发布正式版            |  
| **Ollama**  | 2项（MLX并发、设备索引错误）                | 3                    | 未发布正式版            |  
| **LiteLLM** | 2项（Azure路由泄漏、MCP漂移）               | 7                    | v1.114.0-rc.3（预发布） |  
| **Unsloth** | 1项（AMD性能从49→18 t/s衰退）               | 4                    | v0.1.934-beta           |  

---

#### **3. 模型支持竞赛**  
- **vLLM**：GLM-5.3-Flash（HiSparse）、问题频发的Qwen3.8-Flash-Next、SM120混合专家架构整合。  
- **SGLang**：Qwen4-35B-A3B-FP8（区块FP8）、Kimi-K3.1（MXFP4 KV压缩）。  
- **llama.cpp**：PTQ1.0三元权重（1.75b）、IBM zDNN内存映射。  
- **Ollama**：Inkling2 Small（48层）、受Mac显存限制的Qwen4-NVFP4。  
- **Unsloth**：适配T4的Qwen4-35B-A3B GGUF训练。  
**领先者**：*SGLang*凭借前沿MoE/FP8支持；*vLLM*以广度取胜。  

---

#### **4. 性能前沿**  
| **项目**    | **核心优化**                                       | **代价**                              |  
|-------------|---------------------------------------------------|---------------------------------------|  
| **vLLM**    | FlashInfer内核（Kimi-K3.1）、GPU动态调整RFC        | Qwen3.8确定性缺陷                     |  
| **SGLang**  | PCIe TP2对等分片（45 GB/s）、MXFP4 KV压缩         | 混合GDN静默数据损坏                   |  
| **llama.cpp**| AVX512-VNNI（IQ2_XXS性能+19%）、稀疏KV卸载        | AMD RDNA架构闪存注意力不稳定          |  
| **Ollama**  | Metal内核融合（Qwen4）、统一KV缓存                | 非连续KV导致解码性能下降40%           |  
| **Unsloth** | Qwen4 GGUF训练1.4倍加速、FP8 MoE（sm80/86）      | AMD ROCm性能衰退                      |  

---

#### **5. 层级定位**  
| **层级**               | **项目**                     | **差异化优势**                          |  
|------------------------|------------------------------|----------------------------------------|  
| **推理引擎**           | vLLM, SGLang                 | 批处理不变性、PD解耦架构               |  
| **本地运行时**         | llama.cpp, Ollama            | CPU/GPU混合计算、MLX优化               |  
| **网关/抽象层**        | LiteLLM                      | 多供应商路由、成本追踪                 |  
| **训练/微调**          | Unsloth                      | GGUF训练、FP8 LoRA                     |  

---

#### **6. 趋势信号**  
- **硬件碎片化**：SM120（RTX 5090）、Ryzen AI Halo与IBM zDNN要求逐项目调优。  
- **确定性缺失**：Qwen3.8/vLLM问题凸显智能体工作流风险。  
- **成本感知服务**：LiteLLM未计费的OpenRouter令牌和Redis超额暴露计费成熟度短板。  
- **边缘化演进**：Ollama的Metal内核与llama.cpp三元权重推动边缘推理落地。  

**行动建议**：  
1. **避免**在确定性流程中使用Qwen3.8-Flash-Next，直到修复[#54521](https://github.com/vllm-project/vllm/issues/54521)。  
2. **测试**SGLang的PD解耦架构应对MoE负载，但需禁用EAGLE草稿[#57460](https://github.com/sgl-project/sglang/issues/57460)。  
3. **审计**LiteLLM的Redis协同缺口导致的预算问题[#42653](https://github.com/BerriAI/litellm/issues/42653)。

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### vLLM 简报 (2026-12-12)  

#### **今日要点**  
- **批次不变性错误**（影响 Qwen3.8-Flash-Next 的确定性解码，[#54521](https://github.com/vllm-project/vllm/issues/54521)）和 **段错误**（NIXL KV 卸载在预填充重启后发生，[#49238](https://github.com/vllm-project/vllm/issues/49238)）成为讨论焦点。  
- **GrpcLlm** 网关功能（[#71356](https://github.com/vllm-project/vllm/issues/71356)）推进了无状态前端部署方案，同时 **图像预处理** 优化取得进展，GPU 缩放相关 RFC 已提交（[#71462](https://github.com/vllm-project/vllm/issues/71462)）。  

#### **版本与重大变更**  
*过去24小时内无新版本发布。*  

#### **新模型与硬件支持**  
- **SM120 (RTX 5090/PRO 6000)**：碎片化 MoE 后端路径正在整合（[#71480](https://github.com/vllm-project/vllm/issues/71480)）。  
- **GLM-5.3-Flash with HiSparse**：报告显示部分卸载导致 **前缀缓存命中率下降**（[#72828](https://github.com/vllm-project/vllm/issues/72828)）。  
- **AMD Ryzen AI Halo**：请求 CI 集成支持（[#66915](https://github.com/vllm-project/vllm/issues/66915)）。  

#### **性能与优化**  
- **批次不变吞吐量**：FlashInfer 内核已支持 Kimi-K3.1（[#70948](https://github.com/vllm-project/vllm/issues/70948)），但需权衡吞吐量。  
- **推测式解码**：现可从草案配置读取温度参数（[#73762](https://github.com/vllm-project/vllm/pull/73762)），降低部署难度。  
- **激活稀疏化**：针对 ReLU² 模型的 MoE FFN 提出优化方案（[#73735](https://github.com/vllm-project/vllm/pull/73735)）。  

#### **稳定性与衰退**  
- **严重问题**：  
  - Qwen3.8 在 `indexer_budget` 附近出现非确定性解码（[#54521](https://github.com/vllm-project/vllm/issues/54521)）——尚未修复。  
  - NIXL 在预填充容器重启后解码时发生段错误（[#49238](https://github.com/vllm-project/vllm/issues/49238)）——正在排查。  
- **高级问题**：  
  - 混合模型前缀缓存在 Mamba 检查点场景下降至0%（[#45238](https://github.com/vllm-project/vllm/issues/45238)）。  
- **已修复**：  
  - 前端 LoRA 锁现会在未使用时释放（[#73837](https://github.com/vllm-project/vllm/pull/73837)）。  

#### **对应用开发者的影响**  
- **代理工作流**：检查 **GLM-5.x** 部署中"思考阶段"的令牌预算是否异常（[#48201](https://github.com/vllm-project/vllm/issues/48201)）。  
- **多模态应用**：GPU 缩放 RFC（[#71462](https://github.com/vllm-project/vllm/issues/71462)）或将缓解大图像处理的 CPU 瓶颈。  
- **确定性要求**：在 [#54521](https://github.com/vllm-project/vllm/issues/54521) 修复前，关键流程应避免使用 `temperature=0` 的 `Qwen3.8-Flash-Next`。  

*实时更新请关注 [vLLM GitHub](https://github.com/vllm-project/vllm)。*  

---  
*风格说明：聚焦基础设施，去冗余表达，GitHub 链接直达细节。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang 简报：2026-12-12

## 1. 今日要点  
- 团队正推进**预填充-解码（PD）解耦技术** ([#43699](https://github.com/sgl-project/sglang/issues/43699)) ，现已实现近乎全模型与并行模式支持，目前聚焦与推测式解码流程的深度集成。  
- **物理AI**服务层正统一整合扩散模型、机器人策略与世界模型 ([#53203](https://github.com/sgl-project/sglang/issues/53203))，以实现共享会话管理为目标。  
- **混合GDN模型**（Mamba + MoE）暴露出高优先级缺陷，包括PD解耦与EAGLE推测式解码联用时的静默输出错误 ([#57460](https://github.com/sgl-project/sglang/issues/57460))。

## 2. 版本与破坏性变更  
*过去24小时内无更新。*

## 3. 新模型与硬件支持  
- **AMD MXFP4 MLA** ([#54178](https://github.com/sgl-project/sglang/pull/54178))：MI350X/MI355X的潜在KV编码器支持可为Kimi-K3.1等模型减少约39%的KV存储开销。  
- **RTX PRO 6000 (SM120)**区块FP8 MoE内核 ([#57498](https://github.com/sgl-project/sglang/pull/57498))：新增针对Qwen4-35B-A3B-FP8优化的Triton配置方案。  

## 4. 性能与优化  
- **逻辑值统一** ([#56903](https://github.com/sgl-project/sglang/pull/56903))：用标准`LogitsLayout`契约取代各工作节点的临时逻辑。  
- **Hopper视觉注意力** ([#55584](https://github.com/sgl-project/sglang/pull/55584))：Qwen-VL层现使用SRT的`fa3`后端，预填充吞吐提升1.5–1.8倍。  
- **PCIe TP2对等分片传输** ([#55589](https://github.com/sgl-project/sglang/pull/55589))：拷贝引擎推送模式避免SM停滞，无NVLink时仍可实现45 GB/s速率。  

## 5. 稳定性与回归问题  
- **严重**:  
  - **Mori PD传输后端**存在未授权控制消息漏洞 ([#57486](https://github.com/sgl-project/sglang/issues/57486))。  
- **高优先级**:  
  - **混合GDN静默错误** ([#57460](https://github.com/sgl-project/sglang/issues/57460)) 出现在PD+EAGLE推测式解码流程中。  
  - **Qwen3.6-35B-A3B崩溃** 于DP注意力+专家并行场景下 ([#56751](https://github.com/sgl-project/sglang/issues/56751))。  
- **中优先级**:  
  - **KV池偏移量**在单层池>2 GiB时溢出 ([#57331](https://github.com/sgl-project/sglang/pull/57331)已修复)。  

## 6. 对应用开发者的影响  
- **基准测试可靠性**：开环负载下的队列时间现已独立追踪 ([#57335](https://github.com/sgl-project/sglang/pull/57335))，请相应调整SLA阈值。  
- **扩散模型冷启动**：预计MiniMax-H3等模型的初始化时间将缩短至20秒内 ([#51383](https://github.com/sgl-project/sglang/issues/51383))。  
- **需立即行动**：在 [#57460](https://github.com/sgl-project/sglang/issues/57460) 修复前，请禁用混合Mamba模型的PD+EAGLE推测式解码组合。  

*实时更新请加入Slack社区 [sglang.io/slack](https://slack.sglang.io)。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **llama.cpp 技术简报 (2026-12-12)**  
*—— AI基础设施聚焦*  

---

#### **1. 今日要闻**  
- **多GPU草案模型性能**：回退问题正在调查中，推测解码已提出修复方案（#27428, #33774）。  
- **Vulkan与SYCL后端**：针对AMD RDNA架构的Flash Attention（#28507）和Intel Arc BF16支持（#34476）进行了关键修复。  
- **磁盘缓存与提示哈希**：实现趋于成熟（#32303, #34449），降低了服务器部署中的冗余计算。  

---

#### **2. 版本与破坏性变更**  
*过去24小时内无新版本发布。*  

---

#### **3. 新增模型与硬件支持**  
- **IBM zDNN**：新增MMAP支持以减少内存开销（[#34478](https://github.com/ggml-org/llama.cpp/pull/34478)）。  
- **PTQ1.0量化**：支持三值权重（1.75比特/权重）的混合CPU/GPU推理（[#29672](https://github.com/ggml-org/llama.cpp/pull/29672)）。  
- **Vulkan BF16**：深度2D卷积（`GGML_OP_CONV_2D_DW`）新增BF16支持（[#34476](https://github.com/ggml-org/llama.cpp/pull/34476)）。  

---

#### **4. 性能与优化**  
- **推测解码**：零拷贝主机映射稀疏KV卸载缓解VRAM压力（[#33774](https://github.com/ggml-org/llama.cpp/pull/33774)）。  
- **AVX512-VNNI**：分块微内核优化使MSVC平台IQ2_XXS吞吐量提升**19%**（[#34472](https://github.com/ggml-org/llama.cpp/pull/34472)）。  
- **AMD RDNA Flash Attention**：标量路径启用共享内存暂存，提高预填充速度（[#28507](https://github.com/ggml-org/llama.cpp/pull/28507)）。  

---

#### **5. 稳定性与回退问题**  
- **严重问题**：  
  - 在启用`-fa on`时，Qwen4-35B-A3B出现CUDA非法内存访问（[#33871](https://github.com/ggml-org/llama.cpp/issues/33871)）。  
  - Intel Gen9.5核显使用q8_0 KV缓存时Vulkan GPU挂起（[#29054](https://github.com/ggml-org/llama.cpp/issues/29054)）。  
- **高优先级**：  
  - 多GPU草案MTP使提示处理速度减半（[#27428](https://github.com/ggml-org/llama.cpp/issues/27428)）。  
  - Intel Arc运行MoE模型时SYCL崩溃（[#34214](https://github.com/ggml-org/llama.cpp/issues/34214)）——修复待定。  

---

#### **6. 对应用开发者的影响**  
- **优化VRAM使用**：针对MoE或长上下文工作负载启用`--kv-offload-sparse`（[#33774](https://github.com/ggml-org/llama.cpp/pull/33774)）。  
- **警惕Vulkan回退**：更新后需全面测试AMD/Intel核显部署（[#34033](https://github.com/ggml-org/llama.cpp/issues/34033)）。  
- **采用磁盘缓存**：在多租户环境中使用`--disk-cache`减少重复提示处理（[#32303](https://github.com/ggml-org/llama.cpp/pull/32303)）。  

---  
*深入讨论请查阅相关GitHub议题。*  

---

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama 技术摘要：2026-12-12  

## **今日亮点**  
- Qwen4 性能优化占据 MLX 执行器 PR 主导地位（[#20340](https://github.com/ollama/ollama/pull/20340)、[#20342](https://github.com/ollama/ollama/pull/20342)），改进了 Apple Silicon 的专家路由 Metal 内核与稀疏注意力融合机制。  
- CUDA/ROCm 设备发现逻辑曝出关键索引错误报告（[#18772](https://github.com/ollama/ollama/issues/18772)），修复 PR 已就绪（[#18773](https://github.com/ollama/ollama/pull/18773)）。  
- Qwen4-35B 在 MLX 平台出现并发相关稳定性问题（[#20402](https://github.com/ollama/ollama/issues/20402)）及 KV 缓存碎片化现象（[#20398](https://github.com/ollama/ollama/issues/20398)）。  

## **版本与重大变更**  
*[过去24小时无新版本发布]*  

## **新增模型与硬件支持**  
- 新增 **Inkling2 Small** 支持（[#20371](https://github.com/ollama/ollama/pull/20371)）—— 48层架构版本，不含循环结构。  
- 32GB Mac 设备因主机内存计算问题导致 **Qwen4-NVFP4 PLE 表** 加载受阻（[#20177](https://github.com/ollama/ollama/issues/20177)）。  

## **性能与优化**  
- 非连续 KV 缓存槽导致 MLX 执行器**解码吞吐量下降40%+**，建议为 `OLLAMA_NUM_PARALLEL>1` 启用统一缓存标志（[#20398](https://github.com/ollama/ollama/issues/20398)）。  
- Qwen4 Metal 内核融合：  
  - 单次启动专家路由与 MXFP8 投影（[#20339](https://github.com/ollama/ollama/pull/20339)）。  
  - 通过 QSA 融合内核实现稀疏注意力优化（[#20342](https://github.com/ollama/ollama/pull/20342)）。  
- 修复了独立 GPU 固件预留内存导致的集成显卡内存计算错误（[#19670](https://github.com/ollama/ollama/pull/19670)）。  

## **稳定性与回归问题**  
- **严重**：经筛选的伪设备（如BLAS）索引不匹配导致 CUDA/ROCm 元数据损坏（[#18772](https://github.com/ollama/ollama/issues/18772)）—— 修复正在审核（[#18773](https://github.com/ollama/ollama/pull/18773)）。  
- **高危**：MLX 平台并行请求导致 Qwen4-35B 上下文错乱（[#20402](https://github.com/ollama/ollama/issues/20402)）—— 暂无修复方案。  
- **中危**：macOS 应用无法检测延迟挂载卷中的模型（[#20379](https://github.com/ollama/ollama/issues/20379)）。  

## **对应用开发者的影响**  
- **并发警告**：避免在 MLX 平台并行请求 Qwen4-35B；若需多槽位运行建议启用 `--kv-unified` 参数。  
- **待修复项**：部署多 GPU 工作负载前请等待 [#18773](https://github.com/ollama/ollama/pull/18773) 合并（涉及后端筛选场景）。  
- **工具调用**：Qwen 工具参数中的 NUL 字节现可保留（[#20397](https://github.com/ollama/ollama/pull/20397)）—— 需更新解析 XML 响应的代理逻辑。  

*数据源：[github.com/ollama/ollama](https://github.com/ollama/ollama) 截至2026-12-12。*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### **LiteLLM 技术简报 – 2026-12-12**  

---

#### **1. 今日要闻**  
- **关键缺陷修复**：MCP工具执行的`is_error`标志传递问题及Bedrock护栏错误处理已修复（[#58274](https://github.com/BerriAI/litellm/pull/58274)）。  
- **新增供应商支持**：OpenCheap和AI Stupid Level现作为原生OpenAI兼容供应商接入（[#48838](https://github.com/BerriAI/litellm/pull/48838)、[#47336](https://github.com/BerriAI/litellm/pull/47336)）。  
- **成本追踪漏洞**：发现未计费的OpenRouter提取（[#58089](https://github.com/BerriAI/litellm/pull/58089)）和Redis协调的预算超支问题（[#42653](https://github.com/BerriAI/litellm/issues/42653)）。  

---

#### **2. 版本发布与重大变更**  
- **v1.114.0-rc.3**：预发布版本修复了MCP工具缓存（[#58181](https://github.com/BerriAI/litellm/pull/58181)）和OAuth会话稳定性问题（[#58094](https://github.com/BerriAI/litellm/pull/58094)）。  
- **v1.113.3 / v1.112.5**：包含Cosign验证容器的补丁版本。  

---

#### **3. 新模型与硬件支持**  
- **新增模型**：成本映射表中添加`opencode_go/step-5`、`zai/glm-5.4`和`zai/glm-5-turbo`（[#58096](https://github.com/BerriAI/litellm/pull/58096)）。  
- **Vercel AI Gateway**：原生支持提取模型（[#58153](https://github.com/BerriAI/litellm/pull/58153)）。  

---

#### **4. 性能与优化**  
- **语义路由**：冷启动层构建时消除了重复的嵌入调用（[#58054](https://github.com/BerriAI/litellm/pull/58054)）。  
- **MCP工具缓存**：遵循`LITELLM_MCP_TOOLS_LIST_CACHE_TTL`显著降低搜索延迟（重复搜索从2-7秒降至亚毫秒级）（[#58181](https://github.com/BerriAI/litellm/pull/58181)）。  
- **Langfuse OTel**：为高吞吐量输入/输出限定了追踪载荷大小（[#58095](https://github.com/BerriAI/litellm/pull/58095)）。  

---

#### **5. 稳定性与退化问题**  
- **严重问题**：  
  - Azure OpenAI响应API绕过路由，泄露至`api.openai.com`（[#45033](https://github.com/BerriAI/litellm/issues/45033)）。  
  - MCP工具固定功能忽略注解，可能导致破坏性漂移（[#44093](https://github.com/BerriAI/litellm/issues/44093)）。  
- **中等问题**：  
  - Bedrock流式请求在客户端断开后仍持续计费（[#57987](https://github.com/BerriAI/litellm/issues/57987)）。  
  - Vertex AI静默丢弃非文本内容块（[#44336](https://github.com/BerriAI/litellm/issues/44336)）。  
- **已修复**：  
  - Gemini多模态响应转换问题（[#29324](https://github.com/BerriAI/litellm/pull/29324)）。  

---

#### **6. 对应用开发者的影响**  
- **MCP工具**：测试固定工具是否存在模式漂移，并验证`is_error`传递的故障处理逻辑。  
- **成本控制**：审计预算——Redis协调漏洞可能在横向扩展时导致超支。  
- **流式处理**：监控Bedrock流式请求是否在断开连接后仍生成冗余令牌。  

**行动项**：  
- 升级至`v1.114.0-rc.3`以获取MCP稳定性修复。  
- 设置`ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0`（但对Bedrock无效，需跟踪[#57987](https://github.com/BerriAI/litellm/issues/57987)）。  

---  
**风格**：简明、可操作，并锚定具体问题/PR以确保可复现性，重点关注部署与可观测性影响。

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth 技术摘要 - 2026-12-12  

---  

#### 1. **今日亮点**  
- **Qwen4优化**落地，配合新版实时**监控**功能，在Kaggle T4显卡上实现**GGUF训练速度提升1.4倍**（[v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta)）。  
- 报告存在**严重性能回退**（如RX 6800 XT显卡t/s从49降至18 [#22854](https://github.com/unslothai/unsloth/issues/22854)），FP8缓存修复已部分解决该问题（[PR #23100](https://github.com/unslothai/unsloth/pull/23100)）。  

---  

#### 2. **版本发布与重大变更**  
- **v0.1.934-beta**：修复Qwen4 GGUF训练问题并新增监控页面（[发布说明](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta)）。  
- **迁移提示**：若使用RX 6000系列显卡，需确保`llama.cpp`运行时兼容性（参见[#22854](https://github.com/unslothai/unsloth/issues/22854)）。  

---  

#### 3. **新模型与硬件支持**  
- **Qwen4-35B-A3B**现支持在T4显卡（22GB显存）上进行**GGUF训练**（[文档](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)）。  
- **实验性ROCm优化**：RDNA3架构现支持8-bit AdamW（[PR #23102](https://github.com/unslothai/unsloth/pull/23102)）。  

---  

#### 4. **性能与优化**  
- 双T4显卡上**Qwen4 GGUF训练提速1.4倍**（[v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta)）。  
- MoE模型**FP8块量化**改进（sm80/sm86架构）（[PR #23109](https://github.com/unslothai/unsloth/pull/23109)）。  
- **显存权衡**：溢出处理的Qwen4现可平衡Auto上下文与专家缓存（[PR #23082](https://github.com/unslothai/unsloth/pull/23082)）。  

---  

#### 5. **稳定性与问题回退**  
- **严重**：RX 6800 XT显卡在llama.cpp更新后速度骤降（49→18 t/s）（[#22854](https://github.com/unslothai/unsloth/issues/22854)）——*暂未修复*。  
- **高危**：Windows系统多GPU GGUF解码**速度降低12倍**（P8状态锁）（[#22281](https://github.com/unslothai/unsloth/issues/22281)）——*调查中*。  
- **中危**：显存过高预估导致音频模型加载失败（[#22815](https://github.com/unslothai/unsloth/issues/22815)）——*PR审核中*。  

---  

#### 6. **对应用开发者的影响**  
- **监控Qwen4 GGUF新速度**，可在中端显卡上实现低成本微调。  
- **测试FP8 MoE路径**（如通过`UNSLOTH_FP8_EXPERTS_KEEP_SM80`）优化A100/3090的LoRA任务。  
- **暂停AMD部署**，直至RX 6000系列性能问题解决（[#22854](https://github.com/unslothai/unsloth/issues/22854)）。  

---  

**风格**：聚焦基础设施，附带问题/PR链接以供后续跟进。  

**后续动作**：  
- 追踪FP8 MoE优化（[PR #23109](https://github.com/unslothai/unsloth/pull/23109)）与ROCm AdamW推广（[PR #23102](https://github.com/unslothai/unsloth/pull/23102)）。  
- 验证Windows多GPU用户修复方案（[#22281](https://github.com/unslothai/unsloth/issues/22281)）。

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*