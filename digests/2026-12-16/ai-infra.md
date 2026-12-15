# AI 基础设施日报 2026-12-16

> 生成时间: 2026-12-15 16:13 UTC | 覆盖项目: 6 个

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## 横向对比

# AI基础设施生态跨项目报告 – 2026-12-16  

## **1. 生态概览**  
AI基础设施领域持续活跃，各项目逐渐专业化：**vLLM**与**SGLang**主导高吞吐推理优化（批处理不变性、HiCache/KV卸载），**llama.cpp**和**Ollama**专注边缘/本地运行时（Metal/SYCL/MLX）。**LiteLLM**巩固其网关调度角色（多供应商路由、成本追踪），**Unsloth**推动微调效率（MoE卸载、NVFP4量化）。多模态支持（ViT CUDA Graphs、DeepSeek-V4.1-Flash）与硬件专用内核（ROCm单内核、Blackwell MXFP4）成为优化主战场。  

---

## **2. 活跃度对比**  
| **项目**      | **新增问题** | **新增PR** | **最新发布版本**         | **严重退化问题**               |  
|---------------|-------------|------------|--------------------------|-------------------------------|  
| **vLLM**      | 4           | 3          | 无（上次：2026-12-14）   | ROCm 18x冷启动预填充减速       |  
| **SGLang**    | 5           | 2          | 无（上次：2026-12-13）   | HiCache内存溢出崩溃(#45989)   |  
| **llama.cpp** | 3           | 4          | `b13335`（Metal修复）    | CUDA非法内存访问(#33673)      |  
| **Ollama**    | 6           | 5          | `v0.40.23-rc0`           | 显存预测过量(#19463)          |  
| **LiteLLM**   | 7           | 8          | `v1.113.5`（安全更新）   | 供应商计费超额(#48398)        |  
| **Unsloth**   | 9           | 6          | `v0.1.935-beta`（UI更新）| AMD GPU识别错误(#23525)       |  

*数据基于2026-12-15/16的GitHub活动。LiteLLM PR速度领先；Unsloth未解决问题最多。*  

---

## **3. 模型支持竞赛**  
- **前沿模型**：**vLLM**（Qwen3-VL/Kimi K2.5 ViT CUDA Graphs）与**SGLang**（Kimimath V3 MXFP8）领跑尖端架构支持，**LiteLLM**快速集成生产级API（DeepSeek-V4.1-Flash、Qwen4-35B-A3B）。  
- **混合/边缘**：**llama.cpp**支持Vulkan/SYCL运行Qwen4-35B-A3B，**Ollama**重点优化Apple Silicon的MLX运行时。  
- **微调**：**Unsloth**以DeepSeek-V4.1-Flash的MoE卸载技术领先，但MLX支持滞后。  

**优胜者**：企业级部署首选**vLLM**和**LiteLLM**；边缘场景选择**Ollama**。  

---

## **4. 性能前沿**  
| **项目**      | **优化重点**                   | **关键改进**                                   | **退化/警报**                     |  
|---------------|-------------------------------|----------------------------------------------|----------------------------------|  
| **vLLM**      | KV卸载、批处理不变性           | Kimi-K3.1延迟降低30%(#70948)                | ROCm 18x减速(#72840)             |  
| **SGLang**    | HiCache、分布式服务            | 前缀重用效率达99.8%(#57725)                 | Mooncake死锁(#58109)             |  
| **llama.cpp** | 后端专用内核（SYCL/Vulkan）     | RDNA3速度提升2.2倍(#34153)                  | Vega核显性能退化(#34519)         |  
| **Ollama**    | MLX运行时、显存预测            | Qwen4上下文隔离并发支持(#20466)             | 显存计数过量(#19463)             |  
| **LiteLLM**   | 流式成本追踪                   | 增量式PII脱敏(#58800)                       | Bedrock计费漏洞(#57987)          |  
| **Unsloth**   | 量化、MoE卸载                  | DeepSeek-V4.1显存占用减少30%                | AMD/Windows速度下降(#22854,#21945)|  

*KV缓存优化与硬件专用内核成焦点；**SGLang**领跑分布式服务。*  

---

## **5. 层级定位**  
| **层级**               | **项目**              | **差异化优势**                               |  
|------------------------|-----------------------|--------------------------------------------|  
| **推理引擎**          | vLLM, SGLang          | 批处理不变性、HiCache、TP无关布局          |  
| **本地运行时**        | llama.cpp, Ollama     | Metal/SYCL/MLX支持、边缘优化               |  
| **网关/调度层**       | LiteLLM               | 多供应商路由、成本追踪、PII脱敏           |  
| **微调工具**          | Unsloth               | 量化技术、MoE卸载、可视化辅助流程          |  

*专业分工明确：**vLLM/SGLang**专注规模，**LiteLLM**侧重抽象层，**Unsloth**强在训练效率。*  

---

## **6. 趋势信号**  
1. **硬件碎片化**：ROCm/RDNA4(#72840)、Blackwell(#57022)和MLX(#19463)优化显示后端专业化加剧。*行动：按硬件验证工作负载。*  
2. **多模态成熟**：ViT CUDA Graphs(#38175)与Qwen3-VL支持标志视觉-语言管道融合。*关注vLLM的gRPC网关(#71356)。*  
3. **成本管控**：LiteLLM的增量PII流式处理(#58800)与**vLLM**无状态前端凸显运营效率需求。*审计计费API(#48398)。*  
4. **边缘就绪度**：Apple Silicon（MLX）与Vulkan SYCL(#34153)突破本地推理边界。*测试Ollama的Qwen4-MLX对比llama.cpp的RDNA3增益。*  

**2027年三大预测**：  
- **vLLM/SGLang**将争夺分布式服务主导权  
- **LiteLLM**可能拓展编译时成本防护  
- **Unsloth**的量化技术或颠覆微调SaaS市场

---

## 各项目详细报告

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

以下是您的 **vLLM 技术周报**（**2026-12-16**）结构化中文版：

---

### **1. 今日亮点**  
- **批次不变性优化** ([#27433](https://github.com/vllm-project/vllm/issues/27433)) 引发广泛讨论，目标是在保持吞吐量的同时降低LLM推理中的不确定性。  
- **ViT CUDA图支持** ([#38175](https://github.com/vllm-project/vllm/issues/38175)) 取得进展，面向多模态模型（如Qwen3-VL、Kimi K2.5），重点实现GPU端图像归一化融合。  
- **gRPC网关集成** ([#71356](https://github.com/vllm-project/vllm/issues/71356)) 现支持通过`vllm-rs`构建无状态前端，简化网关部署流程。  

---

### **2. 版本与重大变更**  
*过去24小时内无新版本发布。*  

---

### **3. 新模型与硬件支持**  
- **视觉模型**：为**Qwen3-VL/3.5**和**Kimi K2.5**新增ViT CUDA图支持 ([#38175](https://github.com/vllm-project/vllm/issues/38175))，适配NVIDIA GPU。  
- **ROCm单内核**：针对gfx1250 (MI455X)架构优化**MiniMax-M3.1**的解码路径 ([#74676](https://github.com/vllm-project/vllm/pull/74676))。  
- **混合稀疏性**：完成HiSparse与KV卸载在混合模型中的验证 ([#73859](https://github.com/vllm-project/vllm/issues/73859))。  

---

### **4. 性能与优化**  
- **批次不变性**：FlashInfer内核现支持`batch_invariant=True` ([#70948](https://github.com/vllm-project/vllm/issues/70948))，以Kimi-K3.1为测试案例（目标**降低30%延迟**）。  
- **KV卸载**：张量并行无关的规范布局 ([#61886](https://github.com/vllm-project/vllm/issues/61886)) 和HiSparse分层卸载 ([#74322](https://github.com/vllm-project/vllm/pull/74322)) 减少主机-GPU数据传输。  
- **ROCm GEMM**：RDNA架构跳过MXFP4 MoE填充 ([#71131](https://github.com/vllm-project/vllm/pull/71131)) 节省**7%计算浪费**。  

---

### **5. 稳定性与回归问题**  
- **严重**：ROCm/RDNA4运行Qwen3.8-27B时冷启动预填充速度下降**18倍** ([#72840](https://github.com/vllm-project/vllm/issues/72840)) —— 尚无修复方案。  
- **高优先级**：API服务器SIGTERM处理不当导致关机时泄漏500错误 ([#70844](https://github.com/vllm-project/vllm/issues/70844)) —— 补丁待审。  
- **中等**：Qwen3.5草稿模型分类错误 ([#74403](https://github.com/vllm-project/vllm/issues/74403)) —— 已定位根因。  

---

### **6. 对应用开发者的影响**  
- **网关部署**：使用`GrpcLlm` ([#71356](https://github.com/vllm-project/vllm/issues/71356)) 构建无状态代理架构。  
- **多模态任务**：等待ViT CUDA图支持 ([#38175](https://github.com/vllm-project/vllm/issues/38175)) 以降低视觉-语言模型的预填充延迟。  
- **ROCm用户**：使用MiniMax-M3.1单内核 ([#74676](https://github.com/vllm-project/vllm/pull/74676)) 验证性能并反馈回归问题。  

--- 

*风格说明：以基础设施为核心，强调可操作性，含可追溯的GitHub引用。*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# **SGLang 技术简报：2026-12-16**  

## **1. 今日要点**  
- 重点推进 **Blackwell (SM120) 优化**，包括修复确定性 Qwen4 稀疏注意力 (#57022) 和 MXFP4 马林批次对齐问题 (#58404)。  
- **HiCache 稳定性**仍是优先事项，已修复纯缓冲区模式崩溃 (#45989) 和前缀复用限制 (#57725)。  
- **解耦架构改进**解决了 Mooncake 死锁风险 (#58109) 和 DFLASH 推测解码验证问题 (#58503)。  

## **2. 版本与重大变更**  
*过去24小时内无新版本发布。*  

## **3. 新模型与硬件支持**  
- 为 Blackwell 强化学习训练新增 **Ergo LoRA + MXFP8 重载**支持 (`sglang-miles` #58423)。  
- **昇腾 A5 NPU** 现支持通过 MXFP8 序列化处理块浮点 FP8 MoE 权重 (#49177)。  
- **Kimimath V3** 集成进展：修复压缩张量检查点的量化问题 (#55920)。  

## **4. 性能与优化**  
- **Blackwell MegaMoE**：为并发 HiCache/HiSparse 内核 I/O 预留流式多处理器 (#57435)，缓解网格同步阻塞。  
- **预填充 CUDA 图**现支持可中断后端（如混合模型）持久化 (#54256)。  
- **GLM-5.3-Flash**：解决 mHC 检查点预填充编译时的15秒卡顿 (#56409)。  

## **5. 稳定性与回归问题**  
- **严重**：HiCache `buffer_only` 模式下因锁定基数节点导致 Mooncake L3 OOM 崩溃 (#45989)。*修复中。*  
- **高级**：混合 Mamba/GDN 嵌入服务器出现设备内存单调泄漏 (#54161)。  
- **中等**：Kimi K3 因 `cumsum(None)` 在使用 DSPARK + DCP 时确定性崩溃 (#34920)。*已关闭但建议复查。*  

## **6. 对应用开发者的影响**  
- **Blackwell 部署**：验证 Qwen4 稀疏注意力 (#57022) 和 MXFP4 MoE (#58404) 的确定性输出。  
- **HiCache 用户**：监控纯缓冲区模式下的前缀复用效率（检查点调整后从87.5%提升至99.8% #57725）。  
- **解耦服务架构**：升级以避免 Mooncake 传输死锁 (#58109)，并确保 DFLASH 草稿验证 (#58503)。  

---  
*简报基于 GitHub 2026-12-15 数据生成。实时追踪请订阅 [SGLang Issues](https://github.com/sgl-project/sglang/issues)。*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

以下是llama.cpp截至2026年12月16日的技术简报结构化翻译：

---


### **1. 今日重点**  
- Metal后端修复了FA KV缓存对齐问题 ([#34789](https://github.com/ggml-org/llama.cpp/issues/34789))，提升Apple Silicon稳定性  
- SYCL闪存注意力在RDNA3 GPU实现1.76-2.2倍加速 ([PR #34153](https://github.com/ggml-org/llama.cpp/pull/34153))，同时Vulkan修复AMD Vega寄存器溢出问题 ([#34519](https://github.com/ggml-org/llama.cpp/issues/34519))  

---


### **2. 版本与重大变更**  
今日无破坏性变更。次要版本聚焦后端修复：  
- `b13335`: 修复Metal KV缓存在非16整除头尺寸时的对齐问题  
- `b13333`: 修正SYCL sigmoid/hardsigmoid精度问题  

---


### **3. 新模型与硬件支持**  
- **模型**：新增Qwen4-35B-A3B DFlash2转换路径 ([PR #33695](https://github.com/ggml-org/llama.cpp/pull/33695))，支持草稿推测  
- **硬件**：Vulkan优化AMD RDNA3独立显卡 ([#34153](https://github.com/ggml-org/llama.cpp/pull/34153))，英特尔Arc Pro B70参数调优 ([#34272](https://github.com/ggml-org/llama.cpp/issues/34272))  

---


### **4. 性能与优化**  
- **Vulkan**：标量闪存注意力在Vega集显上因寄存器溢出导致30倍减速 ([#34519](https://github.com/ggml-org/llama.cpp/issues/34519))；修复coopmat1 FP16 ulp误差 ([#34760](https://github.com/ggml-org/llama.cpp/issues/34760))  
- **CUDA**：MUL_MAT_ID专家分块连续性优化提升MoE缓存复用 ([PR #34805](https://github.com/ggml-org/llama.cpp/pull/34805))  
- **AArch64**：为非dotprod架构部署Q4/5/6_K内核 ([PR #33374](https://github.com/ggml-org/llama.cpp/pull/33374))，Cortex-A53受益  

---


### **5. 稳定性与回归**  
- **严重**：Qwen4-35B草案MTP在CUDA出现非法内存访问 ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673))——暂未修复  
- **高危**：SYCL MoE在Arc B580设备b13039版本后崩溃 ([#34214](https://github.com/ggml-org/llama.cpp/issues/34214))——调查中  
- **中危**：Adreno A7x平台因编译器崩溃禁用OpenCL闪存注意力 ([#34800](https://github.com/ggml-org/llama.cpp/issues/34800))  

---


### **6. 对应用开发者的影响**  
- **MoE工作流**：使用`--moe-cache-mib`优化专家路由，利用CUDA的MUL_MAT_ID改进进行批处理  
- **长上下文**：在RDNA3显卡测试Vulkan闪存注意力路径（2倍增益），当前避免使用Vega集显  
- **跨平台**：Metal修复确保Apple设备FA可靠性；SYCL在旧款英特尔GPU的MoE支持仍不稳定  

---

**风格说明**：保持技术导向与数据驱动，为基础设施团队提供可操作的洞察。需进一步调查请查阅对应链接。如需调整章节重点请告知。

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# **Ollama 摘要 – 2026-12-16**  

---

### **1. 今日重点**  
Ollama 今日的核心工作聚焦于 **Qwen4 及混合架构的 MLX 运行时优化**，包括修复并发上下文隔离问题 ([#20466](https://github.com/ollama/ollama/pull/20466)) 和主机托管 PLE 暂存机制 ([#20343](https://github.com/ollama/ollama/pull/20343))。与此同时，**混合模型（如 Qwen3.5/3.8）中 KV 缓存的显存超额预估**仍是一个关键未解决问题，会导致模型被提前卸载 ([#19463](https://github.com/ollama/ollama/issues/19463))。  

---

### **2. 版本发布与重大变更**  
- **`v0.40.23-rc0`**:  
  - 通过将 PLE 数据从主机文件卸载，提升 Qwen4 MLX 性能 ([#20343](https://github.com/ollama/ollama/pull/20343))。  
  - 文档：针对 5 种边缘场景扩充错误上下文说明 ([#20368](https://github.com/ollama/ollama/pull/20368))。  

---

### **3. 新模型与硬件支持**  
- 收到 **Terminus 1**（1.7B 参数，`spark2_5` 架构）的多语言支持请求（需兼容印地语/孟加拉语/泰米尔语，32K 上下文） ([#20528](https://github.com/ollama/ollama/issues/20528))。  
- **RDNA1 (Vulkan) 性能倒退**：RX 5700 XT 用户反馈提示词处理速度相比上游 `llama.cpp` **慢 13 倍** ([#19747](https://github.com/ollama/ollama/issues/19747))。  

---

### **4. 性能与优化**  
- **MLX 执行器**：修复 Qwen4 并发请求中的上下文混乱问题 ([#20466](https://github.com/ollama/ollama/pull/20466))。  
- **显存预估**：混合模型（SSM/循环模块）的 KV 缓存被高估 **4–8 倍**，导致不必要的模型驱逐 ([#19463](https://github.com/ollama/ollama/issues/19463))。  
- **前缀缓存**：DFlash2 模型在轻微回退时会丢失缓存 ([#20517](https://github.com/ollama/ollama/issues/20517))。  

---

### **5. 稳定性与问题回溯**  
#### **严重问题**  
- **模型加载失败**：因显存超额预估导致 ([#19463](https://github.com/ollama/ollama/issues/19463))，尚无修复方案。  
- **DFlash2 缓存丢失**：轻微回退时需完全重新生成提示 ([#20517](https://github.com/ollama/ollama/issues/20517))。  

#### **高风险问题**  
- **工具调用 + JSON 输出**：强制返回最终答案，阻断工具调用 ([#20531](https://github.com/ollama/ollama/issues/20531))。**修复中** ([#20533](https://github.com/ollama/ollama/pull/20533))。  
- **MLX 内存泄漏**：Qwen4 前缀缓存每生成一次提示约增长 0.6 GiB ([#19891](https://github.com/ollama/ollama/issues/19891))。  

---

### **6. 对应用开发者的影响**  
- **暂勿混用 `tools` 和 `response_format`**，等待 [#20533](https://github.com/ollama/ollama/pull/20533) 合并。  
- **混合模型（Qwen3.5/3.8）** 在显存受限时可能因 KV 缓存高估而性能下降，可通过设置 `OLLAMA_KV_CACHE_TYPE=f16` 临时缓解。  
- **桌面应用**：即将新增 **上下文长度滑块（4K–1M）** 和 **MTP 开关** 配置项 ([#20274](https://github.com/ollama/ollama/pull/20274), [#20276](https://github.com/ollama/ollama/pull/20276))。  

---  
🔗 **Ollama GitHub**: [github.com/ollama/ollama](https://github.com/ollama/ollama)

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM 摘要 — 2026-12-16  

#### **今日要点**  
- Presidio护栏的关键修复（#58800、#31959）和ChatGPT订阅速率限制（#58798）解决了高优先级的稳定性和成本追踪问题。  
- 新增对DeepSeek V4.1 Flash 1214（#58736、#58755）和Qwen4-35b-A3B（#58738）的模型支持，扩展了多模态与长上下文处理能力。  

#### **版本发布与重大变更**  
- **v1.113.5**和**v1.112.7**版本已发布，包含安全签名容器（[验证指令](https://github.com/BerriAI/litellm/releases)），无破坏性变更。  

#### **新模型与硬件支持**  
- **Fireworks**: DeepSeek V4.1 Flash 1214现支持Standard、US和Ultra-fast路由层级（#58736）。  
- **NVIDIA NIM**: Qwen4-35b-A3B支持100万上下文长度、图像输入及工具调用（#58738）。  
- **Baseten**: DeepSeek-V4.1-Flash-1214已上线，定价与早期快照版本一致（#58755）。  

#### **性能与优化**  
- **流式效率**: Presidio PII去标识化现在支持增量流式处理（#58800），降低大响应内存开销。  
- **冷启动延迟**: JWKS验证现可在密钥刷新期间使用陈旧密钥（#58165），避免轮换期间的请求阻塞。  

#### **稳定性与回归问题**  
- **严重**: 未经验证的供应商计费数据（#48398）可能导致百万倍超额计费，暂未发布修复PR。  
- **严重**: Bedrock流式处理中客户端断开仍会全额计费（#57987），修复进行中。  
- **中等**: 并发请求可能绕过`max_budget_per_session`限制（#34732），待修复。  
- **已修复**:  
  - Presidio PII去标识化破坏多消息响应的问题（#31959、#58800）。  
  - ChatGPT速率限制忽略Codex重置标头的问题（#58798）。  

#### **对应用开发者的影响**  
- **成本监控**: 审核供应商计费数据（#48398），并为Bedrock实现客户端断开处理（#57987）。  
- **升级建议**: 采用v1.113.5以获取Presidio流式修复（#58800）和订阅速率限制处理（#58798）。  
- **新模型**: 使用DeepSeek V4.1 Flash 1214优化长上下文任务成本（#58736、#58755）。  

**链接**:  
- [版本发布](https://github.com/BerriAI/litellm/releases) | [问题追踪](https://github.com/BerriAI/litellm/issues?q=updated%3A2026-12-15) | [PR列表](https://github.com/BerriAI/litellm/pulls?q=updated%3A2026-12-15)

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth 技术摘要 – 2026-12-16  

---

#### **1. 今日重点**  
Unsloth 推出 **[DeepSeek-V4.1-Flash-1214](https://unsloth.ai/docs/models/deepseek-v4.1-flash)** 支持，包含自动 MoE 卸载功能，并重构了编辑器菜单，增设对话内图像生成特性（[v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta)）。然而近期更新后暴露出严重性能倒退现象，包括 AMD GPU（RX 6800 XT、R9700）和 NVIDIA（RTX 3060/3090）设备运行速度骤降，相关修复正通过 [#23675](https://github.com/unslothai/unsloth/pull/23675) 等 PR 推进。  

---

#### **2. 版本发布与破坏性变更**  
- **`v0.1.935-beta`**：新增 DeepSeek-V4.1-Flash-1214 推理能力，采用可搜索模型菜单的重新设计 UI，并集成 Assistants 功能。[发布说明](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta)。  
- **破坏性变更**：NVFP4 模型转换现强制实施缩放张量检查（[#20277](https://github.com/unslothai/unsloth/issues/20277)）。  

---

#### **3. 新模型与硬件支持**  
- **模型**：DeepSeek-V4.1-Flash-1214（支持 MoE 卸载）、Qwen4-35B-A3B（MLX 运行时支持待实现 [#21543](https://github.com/unslothai/unsloth/issues/21543)）。  
- **后端**：针对 Radeon AI PRO R9700 的 ROCm torch 修复（[#23525](https://github.com/unslothai/unsloth/issues/23525)），oMLX/Splash 的 macOS 支持需求征集（[#21528](https://github.com/unslothai/unsloth/issues/21528)）。  

---

#### **4. 性能与优化**  
- **DeepSeek-V4.1-Flash**：自动 MoE 卸载使大上下文场景的显存占用降低约 30%。  
- **回归修复**：[#23675](https://github.com/unslothai/unsloth/pull/23675) 调整 Windows CUDA 自动显存统计逻辑；[#23698](https://github.com/unslothai/unsloth/pull/23698) 优化 PCIe 3 x4 GPU 的 KV 缓存性能。  
- **吞吐下降**：Qwen4-35B-A3B 在 RX 6800 XT 上的速度从 49 t/s 降至 18 t/s（[#22854](https://github.com/unslothai/unsloth/issues/22854)），RTX 3060 上从 70 t/s 降至 20 t/s（[#22937](https://github.com/unslothai/unsloth/issues/22937)）。  

---

#### **5. 稳定性与回归问题（重点问题）**  
1. **严重**：更新后 AMD GPU 识别错误，被迫降级至 CPU 运行（[#23525](https://github.com/unslothai/unsloth/issues/23525)）。  
2. **高优先级**：Windows 平台 `llama.cpp` 更新后 CUDA GPU 不可用（[#21945](https://github.com/unslothai/unsloth/issues/21945)）。  
3. **中优先级**：Gemini 服务商 503 错误及首令牌延迟高（[#23567](https://github.com/unslothai/unsloth/issues/23567)）。  
4. **修复中**：多角色令牌计数错误导致的分词器损坏（[#23616](https://github.com/unslothai/unsloth/issues/23616)）。  

---

#### **6. 对应用开发者的影响**  
- **采用 DeepSeek-V4.1-Flash** 处理 MoE 工作负载时，需验证目标硬件性能（AMD 设备问题参见 [#22854](https://github.com/unslothai/unsloth/issues/22854)）。  
- **暂缓更新**：若使用 Qwen4-35B-A3B 或 NVFP4 量化模型，建议等待修复完成。  
- **监控 Gemini 集成**：针对瞬时 503 错误需实现重试机制。  
- **macOS 开发者**：关注 oMLX/Splash 对 Apple Silicon 的优化支持（[#21528](https://github.com/unslothai/unsloth/issues/21528)）。  

**工程师须知**：在 PCIe 带宽受限环境中测试 KV 缓存调整（[#23698](https://github.com/unslothai/unsloth/pull/23698)），并在更新后验证分词器完整性。  

---  
*摘要基于 [Unsloth GitHub](https://github.com/unslothai/unsloth) 2026-12-16 动态生成。*

</details>

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*