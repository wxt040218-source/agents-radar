# AI Infrastructure Digest 2026-12-16

> Generated: 2026-12-15 16:13 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# **AI Infrastructure Ecosystem Cross-Project Report – 2026-12-16**  

## **1. Ecosystem Overview**  
The AI infrastructure landscape remains dynamic, with projects increasingly specializing—**vLLM** and **SGLang** lead in high-throughput serving optimizations (batch invariance, HiCache/KV offloading), while **llama.cpp** and **Ollama** focus on edge/local runtimes (Metal/SYCL/MLX). **LiteLLM** solidifies its role as the gateway orchestrator (multi-provider routing, cost tracking), and **Unsloth** pushes fine-tuning efficiency (MoE offloading, NVFP4 quantization). Multimodal support (ViT CUDA Graphs, DeepSeek-V4.1-Flash) and hardware-specific kernels (ROCm mono-kernels, Blackwell MXFP4) dominate optimization efforts.  

---

## **2. Activity Comparison**  
| **Project**  | **New Issues**  | **New PRs**  | **Latest Release**         | **Critical Regressions**            |  
|--------------|----------------|-------------|----------------------------|-------------------------------------|  
| **vLLM**     | 4              | 3           | None (last: 2026-12-14)    | ROCm 18x cold prefill slowdown      |  
| **SGLang**   | 5              | 2           | None (last: 2026-12-13)    | HiCache OOM crashes (#45989)        |  
| **llama.cpp**| 3              | 4           | `b13335` (Metal fixes)     | CUDA illegal memory access (#33673) |  
| **Ollama**   | 6              | 5           | `v0.40.23-rc0`             | VRAM over-prediction (#19463)       |  
| **LiteLLM**  | 7              | 8           | `v1.113.5` (security)      | Provider cost overbilling (#48398)  |  
| **Unsloth**  | 9              | 6           | `v0.1.935-beta` (UI update)| AMD GPU misdetection (#23525)       |  

*Data reflects GitHub activity on 2026-12-15/16. LiteLLM leads in PR velocity; Unsloth has the most open issues.*  

---

## **3. Model Support Race**  
- **Frontier Models**: **vLLM** (Qwen3-VL/Kimi K2.5 ViT CUDA Graphs) and **SGLang** (Kimimath V3 MXFP8) lead in cutting-edge architectures, while **LiteLLM** rapidly integrates production-ready APIs (DeepSeek-V4.1-Flash, Qwen4-35B-A3B).  
- **Hybrid/Edge**: **llama.cpp** supports Qwen4-35B-A3B on Vulkan/SYCL, and **Ollama** prioritizes MLX runtimes for Apple Silicon.  
- **Fine-Tuning**: **Unsloth** dominates with DeepSeek-V4.1-Flash MoE offloading, but lags in MLX support.  

**Winner**: **vLLM** and **LiteLLM** for enterprise-scale deployments; **Ollama** for edge.  

---

## **4. Performance Frontier**  
| **Project**  | **Optimization Focus**                          | **Key Improvement**                                      | **Regression/Alerts**                     |  
|--------------|------------------------------------------------|---------------------------------------------------------|-------------------------------------------|  
| **vLLM**     | KV offloading, batch invariance                | 30% latency reduction for Kimi-K3.1 (#70948)            | ROCm 18x slowdown (#72840)                |  
| **SGLang**   | HiCache, disaggregated serving                 | 99.8% prefix reuse efficiency (#57725)                  | Mooncake deadlocks (#58109)               |  
| **llama.cpp**| Backend-specific kernels (SYCL/Vulkan)         | 2.2x RDNA3 speedups (#34153)                            | Vega iGPU regressions (#34519)            |  
| **Ollama**   | MLX runtime, VRAM prediction                   | Concurrent Qwen4 context isolation (#20466)             | VRAM over-counting (#19463)               |  
| **LiteLLM**  | Streaming cost tracking                        | Incremental PII unmasking (#58800)                      | Bedrock billing leaks (#57987)            |  
| **Unsloth**  | Quantization, MoE offloading                   | 30% VRAM reduction for DeepSeek-V4.1                    | AMD/Windows speed drops (#22854, #21945)  |  

*KV cache optimization and hardware-specific kernels dominate; **SGLang** leads in distributed serving.*  

---

## **5. Layer Positioning**  
| **Layer**                | **Projects**                  | **Differentiators**                                      |  
|--------------------------|-------------------------------|---------------------------------------------------------|  
| **Serving Engines**      | vLLM, SGLang                  | Batch invariance, HiCache, TP-agnostic layouts          |  
| **Local Runtimes**       | llama.cpp, Ollama             | Metal/SYCL/MLX, edge optimizations                      |  
| **Gateway/Orchestration**| LiteLLM                       | Multi-provider routing, cost tracking, PII unmasking    |  
| **Fine-Tuning**          | Unsloth                       | Quantization, MoE offloading, UI-assisted workflows     |  

*Clear specialization: **vLLM/SGLang** for scale, **LiteLLM** for abstraction, **Unsloth** for training efficiency.*  

---

## **6. Trend Signals**  
1. **Hardware Fragmentation**: ROCm/RDNA4 (#72840), Blackwell (#57022), and MLX (#19463) optimizations reveal escalating backend specialization. *Action: Validate workloads per hardware.*  
2. **Multimodal Maturity**: ViT CUDA Graphs (#38175) and Qwen3-VL support signal convergence of vision-language pipelines. *Watch vLLM’s gRPC gateway (#71356).*  
3. **Cost Control**: LiteLLM’s incremental PII streaming (#58800) and **vLLM**’s stateless frontends highlight demand for operational efficiency. *Audit billing APIs (#48398).*  
4. **Edge Readiness**: Apple Silicon (MLX) and Vulkan SYCL (#34153) push local inference boundaries. *Test Ollama’s Qwen4-MLX vs. llama.cpp’s RDNA3 gains.*  

**Top 2027 Predictions**:  
- **vLLM/SGLang** will compete for disaggregated serving dominance.  
- **LiteLLM** may expand into compile-time cost guards.  
- **Unsloth’s** quantization could disrupt fine-tuning SaaS.  

---  
**Style**: Data-driven, concise, optimized for infrastructure architects. Prioritizes actionable comparisons and trend extraction. Let me know if you'd like deeper dives.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

Here’s your structured **vLLM Digest** for **2026-12-16**:

---

### **1. Today's Highlights**  
- **Batch Invariance Optimization** ([#27433](https://github.com/vllm-project/vllm/issues/27433)) saw significant discussion, aiming to reduce nondeterminism in LLM inference while maintaining throughput.  
- **ViT CUDA Graph Support** ([#38175](https://github.com/vllm-project/vllm/issues/38175)) progresses for multimodal models (e.g., Qwen3-VL, Kimi K2.5), targeting fused GPU-side image normalization.  
- **gRPC Gateway Integration** ([#71356](https://github.com/vllm-project/vllm/issues/71356)) now enables stateless frontends with `vllm-rs`, streamlining gateway deployments.  

---

### **2. Releases & Breaking Changes**  
*No new releases in the last 24 hours.*  

---

### **3. New Model & Hardware Support**  
- **Vision Models**: ViT CUDA Graph support ([#38175](https://github.com/vllm-project/vllm/issues/38175)) for **Qwen3-VL/3.5** and **Kimi K2.5** on NVIDIA GPUs.  
- **ROCm MonoKernels**: Specialized decode paths for **MiniMax-M3.1** on gfx1250 (MI455X) ([#74676](https://github.com/vllm-project/vllm/pull/74676)).  
- **Hybrid Sparsity**: HiSparse + KV offloading validation for hybrid models ([#73859](https://github.com/vllm-project/vllm/issues/73859)).  

---

### **4. Performance & Optimization**  
- **Batch Invariance**: FlashInfer kernels now support `batch_invariant=True` ([#70948](https://github.com/vllm-project/vllm/issues/70948)), with Kimi-K3.1 as a test case (target: **30% latency reduction**).  
- **KV Offloading**: TP-agnostic canonical layouts ([#61886](https://github.com/vllm-project/vllm/issues/61886)) and HiSparse tiered offloading ([#74322](https://github.com/vllm-project/vllm/pull/74322)) reduce host-GPU transfers.  
- **ROCm GEMM**: Skipped MXFP4 MoE padding on RDNA ([#71131](https://github.com/vllm-project/vllm/pull/71131)) saves **7% compute waste**.  

---

### **5. Stability & Regressions**  
- **Severe**: Cold prefill slowdown (**18x**) on ROCm/RDNA4 with Qwen3.8-27B ([#72840](https://github.com/vllm-project/vllm/issues/72840)) – no fix yet.  
- **High**: API server SIGTERM handling leaks 500 errors during shutdown ([#70844](https://github.com/vllm-project/vllm/issues/70844)) – PR pending.  
- **Moderate**: Draft model misclassification for Qwen3.5 ([#74403](https://github.com/vllm-project/vllm/issues/74403)) – root cause identified.  

---

### **6. What This Means for Application Developers**  
- **Gateway Deployments**: Use `GrpcLlm` ([#71356](https://github.com/vllm-project/vllm/issues/71356)) for stateless proxy setups.  
- **Multimodal Workloads**: Await ViT CUDA Graph support ([#38175](https://github.com/vllm-project/vllm/issues/38175)) to reduce prefill latency for vision-language models.  
- **ROCm Users**: Validate performance with MiniMax-M3.1 mono-kernels ([#74676](https://github.com/vllm-project/vllm/pull/74676)) and report regressions.  

--- 

*Style: Infrastructure-focused, actionable, with traceable GitHub references.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# **SGLang Technical Digest: 2026-12-16**  

## **1. Today's Highlights**  
- Major focus on **Blackwell (SM120) optimizations**, including fixes for deterministic Qwen4 sparse attention (#57022) and MXFP4 Marlin batch alignment (#58404).  
- **HiCache stability** remains a priority, with fixes for buffer-only mode crashes (#45989) and prefix reuse limitations (#57725).  
- **Disaggregation improvements** address Mooncake deadlock risks (#58109) and DFLASH speculative decoding validation (#58503).  

## **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

## **3. New Model & Hardware Support**  
- **Ergo LoRA + MXFP8 reload** support added for Blackwell RL training in `sglang-miles` (#58423).  
- **Ascend A5 NPU** now supports block-FP8 MoE weights via MXFP8 serialization (#49177).  
- **Kimimath V3** integration progresses with quantization fixes for compressed-tensors checkpoints (#55920).  

## **4. Performance & Optimization**  
- **Blackwell MegaMoE**: Reserved SMs for concurrent HiCache/HiSparse kernel I/O (#57435) mitigate grid sync stalls.  
- **Prefill CUDA graphs** now persist for breakable backends (e.g., hybrid models) (#54256).  
- **GLM-5.3-Flash**: Addressed 15s freezes during prefill compilation for mHC checkpoints (#56409).  

## **5. Stability & Regressions**  
- **Critical**: Mooncake L3 OOM crashes in HiCache `buffer_only` due to locked radix nodes (#45989). *Fix pending.*  
- **High**: Hybrid Mamba/GDN embedding servers show monotonic device memory leaks (#54161).  
- **Moderate**: Kimi K3 deterministic crashes with DSPARK + DCP due to `cumsum(None)` (#34920). *Closed but warrants review.*  

## **6. What This Means for Application Developers**  
- **Blackwell deployments**: Validate deterministic outputs for Qwen4 sparse attention (#57022) and MXFP4 MoE (#58404).  
- **HiCache users**: Monitor prefix reuse efficiency in `buffer_only` mode (87.5% → 99.8% with checkpoint adjustments, #57725).  
- **Disaggregated serving**: Upgrade to avoid Mooncake transfer deadlocks (#58109) and ensure DFLASH draft validation (#58503).  

---  
*Digest generated from GitHub data as of 2026-12-15. For real-time tracking, subscribe to [SGLang Issues](https://github.com/sgl-project/sglang/issues).*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

Here's your structured technical digest for llama.cpp as of 2026-12-16:

---

### **1. Today's Highlights**  
- Metal backend fixed for FA KV cache alignment issues ([#34789](https://github.com/ggml-org/llama.cpp/issues/34789)), improving stability on Apple Silicon.  
- SYCL flash attention optimized for RDNA3 GPUs with 1.76-2.2x speedups ([PR #34153](https://github.com/ggml-org/llama.cpp/pull/34153)), while Vulkan saw fixes for AMD Vega register spills ([#34519](https://github.com/ggml-org/llama.cpp/issues/34519)).  

---

### **2. Releases & Breaking Changes**  
No breaking changes today. Minor releases focused on backend fixes:  
- `b13335`: Metal KV cache alignment for non-16-divisible head sizes.  
- `b13333`: SYCL sigmoid/hardsigmoid precision fixes.  

---

### **3. New Model & Hardware Support**  
- **Models**: Qwen4-35B-A3B DFlash2 conversion path added ([PR #33695](https://github.com/ggml-org/llama.cpp/pull/33695)), enabling draft speculation.  
- **Hardware**: Vulkan improvements for AMD RDNA3 discrete GPUs ([#34153](https://github.com/ggml-org/llama.cpp/pull/34153)) and Intel Arc Pro B70 tuning ([#34272](https://github.com/ggml-org/llama.cpp/issues/34272)).  

---

### **4. Performance & Optimization**  
- **Vulkan**: Scalar flash attention 30x slower on Vega iGPUs due to register spills ([#34519](https://github.com/ggml-org/llama.cpp/issues/34519)); coopmat1 FP16 ulp variance fixed ([#34760](https://github.com/ggml-org/llama.cpp/issues/34760)).  
- **CUDA**: MUL_MAT_ID expert-tile contiguity improves MoE cache reuse ([PR #34805](https://github.com/ggml-org/llama.cpp/pull/34805)).  
- **AArch64**: Non-dotprod kernels for Q4/5/6_K landed ([PR #33374](https://github.com/ggml-org/llama.cpp/pull/33374)), benefiting Cortex-A53.  

---

### **5. Stability & Regressions**  
- **Critical**: CUDA illegal memory access in Qwen4-35B draft-MTP ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)) – no fix yet.  
- **High**: SYCL MoE crashes on Arc B580 post-b13039 ([#34214](https://github.com/ggml-org/llama.cpp/issues/34214)) – under investigation.  
- **Medium**: OpenCL flash attention disabled on Adreno A7x due to compiler crashes ([#34800](https://github.com/ggml-org/llama.cpp/issues/34800)).  

---

### **6. What This Means for Application Developers**  
- **MoE Workloads**: Optimize expert routing with `--moe-cache-mib` and leverage CUDA’s MUL_MAT_ID improvements for batch processing.  
- **Long Context**: Test Vulkan flash attention paths on RDNA3 (2x gains) but avoid Vega iGPUs for now.  
- **Cross-Platform**: Metal fixes ensure reliable FA on Apple devices; SYCL remains unstable for MoE on older Intel GPUs.  

--- 

**Style**: Technical and data-driven, prioritizing actionable insights for infrastructure teams. Links provided for deeper investigation. Let me know if you'd like emphasis adjusted on any section.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# **Ollama Digest – 2026-12-16**  

---

### **1. Today's Highlights**  
Ollama's focus today centers on **MLX runtime enhancements for Qwen4 and hybrid architectures**, with fixes for concurrent context isolation ([#20466](https://github.com/ollama/ollama/pull/20466)) and host-backed PLE staging ([#20343](https://github.com/ollama/ollama/pull/20343)). Meanwhile, **VRAM over-prediction for KV caches in hybrid models** (e.g., Qwen3.5/3.8) remains a critical open issue, evicting models prematurely ([#19463](https://github.com/ollama/ollama/issues/19463)).  

---

### **2. Releases & Breaking Changes**  
- **`v0.40.23-rc0`**:  
  - Improves Qwen4 MLX performance by offloading PLE rows from host files ([#20343](https://github.com/ollama/ollama/pull/20343)).  
  - Docs: Extended error context for 5 additional edge cases ([#20368](https://github.com/ollama/ollama/pull/20368)).  

---

### **3. New Model & Hardware Support**  
- **Terminus 1** (1.7B, `spark2_5` architecture) requested for multilingual support (Hindi/Bengali/Tamil, 32K context) ([#20528](https://github.com/ollama/ollama/issues/20528)).  
- **RDNA1 (Vulkan) regression**: RX 5700 XT users report **13x slower prompt processing** vs. upstream `llama.cpp` ([#19747](https://github.com/ollama/ollama/issues/19747)).  

---

### **4. Performance & Optimization**  
- **MLX runner**: Fixed garbled context in concurrent Qwen4 requests ([#20466](https://github.com/ollama/ollama/pull/20466)).  
- **VRAM prediction**: Over-counts KV cache by **4–8x** for hybrid models (SSM/recurrent blocks), triggering unnecessary evictions ([#19463](https://github.com/ollama/ollama/issues/19463)).  
- **Prefix cache**: DFlash2 models lose cache on small rewinds ([#20517](https://github.com/ollama/ollama/issues/20517)).  

---

### **5. Stability & Regressions**  
#### **Critical**  
- **Model loading fails** due to VRAM over-prediction ([#19463](https://github.com/ollama/ollama/issues/19463)) – no fix PR yet.  
- **DFlash2 cache drops**: Full re-prompting on minor rewinds ([#20517](https://github.com/ollama/ollama/issues/20517)).  

#### **High**  
- **Tools + JSON output**: Forces final answer, blocking tool calls ([#20531](https://github.com/ollama/ollama/issues/20531)). **Fix underway** ([#20533](https://github.com/ollama/ollama/pull/20533)).  
- **MLX memory leaks**: Qwen4 prefix cache grows ~0.6 GiB per prompt ([#19891](https://github.com/ollama/ollama/issues/19891)).  

---

### **6. What This Means for Application Developers**  
- **Avoid combining `tools` and `response_format`** until [#20533](https://github.com/ollama/ollama/pull/20533) lands.  
- **Hybrid models (Qwen3.5/3.8)** may underperform on constrained VRAM due to KV cache overestimation – set `OLLAMA_KV_CACHE_TYPE=f16` as a workaround.  
- **Desktop apps**: New settings for **context length sliders** (4K–1M) and **MTP toggles** are incoming ([#20274](https://github.com/ollama/ollama/pull/20274), [#20276](https://github.com/ollama/ollama/pull/20276)).  

---  
🔗 **Ollama GitHub**: [github.com/ollama/ollama](https://github.com/ollama/ollama)

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM Digest — 2026-12-16  

#### **Today's Highlights**  
- Critical fixes for Presidio guardrails (#58800, #31959) and ChatGPT subscription rate limits (#58798) address high-priority stability and cost-tracking issues.  
- New model support added for DeepSeek V4.1 Flash 1214 (#58736, #58755) and Qwen4-35b-A3B (#58738), expanding multi-modal and long-context capabilities.  

#### **Releases & Breaking Changes**  
- **v1.113.5** and **v1.112.7** released with security-signed containers ([verification commands](https://github.com/BerriAI/litellm/releases)). No breaking changes noted.  

#### **New Model & Hardware Support**  
- **Fireworks**: DeepSeek V4.1 Flash 1214 added for Standard, US, and Ultra-fast routing tiers (#58736).  
- **NVIDIA NIM**: Qwen4-35b-A3B supported with 1M context, image input, and tools (#58738).  
- **Baseten**: DeepSeek-V4.1-Flash-1214 added with identical pricing to prior snapshots (#58755).  

#### **Performance & Optimization**  
- **Streaming efficiency**: Presidio PII unmasking now streams incrementally (#58800), reducing memory overhead for large responses.  
- **Cold-start latency**: JWKS auth now serves stale keys during refresh (#58165), avoiding request stalls during key rotation.  

#### **Stability & Regressions**  
- **High**: Provider-reported costs trusted without validation (#48398) could overbill by 1M×; no fix PR yet.  
- **High**: Client disconnects during Bedrock streaming continue to bill full response (#57987); mitigation in progress.  
- **Medium**: Concurrent requests can bypass `max_budget_per_session` (#34732); fix pending.  
- **Fixed**:  
  - Presidio PII unmasking corrupts multi-message responses (#31959, #58800).  
  - ChatGPT rate limits ignore Codex reset headers (#58798).  

#### **What This Means for Application Developers**  
- **Cost vigilance**: Audit provider-reported costs (#48398) and implement client-side disconnection handling for Bedrock (#57987).  
- **Upgrade advised**: Adopt v1.113.5 for Presidio stream fixes (#58800) and subscription rate-limit handling (#58798).  
- **New models**: Leverage DeepSeek V4.1 Flash 1214 for cost-effective long-context tasks (#58736, #58755).  

**Links**:  
- [Releases](https://github.com/BerriAI/litellm/releases) | [Issues](https://github.com/BerriAI/litellm/issues?q=updated%3A2026-12-15) | [PRs](https://github.com/BerriAI/litellm/pulls?q=updated%3A2026-12-15)

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth Digest – 2026-12-16  

---

#### **1. Today's Highlights**  
Unsloth introduced **[DeepSeek-V4.1-Flash-1214](https://unsloth.ai/docs/models/deepseek-v4.1-flash)** support with automatic MoE offloading and a revamped composer menu featuring in-chat image generation ([v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta)). Meanwhile, critical performance regressions surfaced, including severe speed drops on AMD GPUs (RX 6800 XT, R9700) and NVIDIA (RTX 3060/3090) after updates, with ongoing fixes in PRs like [#23675](https://github.com/unslothai/unsloth/pull/23675).  

---

#### **2. Releases & Breaking Changes**  
- **`v0.1.935-beta`**: Adds DeepSeek-V4.1-Flash-1214 inference, redesigned UI with searchable model menus, and Assistants integration. **[Release notes](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta)**.  
- **Breaking**: NVFP4 model conversion now enforces scale tensor checks ([#20277](https://github.com/unslothai/unsloth/issues/20277)).  

---

#### **3. New Model & Hardware Support**  
- **Models**: DeepSeek-V4.1-Flash-1214 (MoE offloading), Qwen4-35B-A3B (MLX runtime support pending [#21543](https://github.com/unslothai/unsloth/issues/21543)).  
- **Backends**: ROCm torch fixes for Radeon AI PRO R9700 ([#23525](https://github.com/unslothai/unsloth/issues/23525)), oMLX/Splash macOS support requested ([#21528](https://github.com/unslothai/unsloth/issues/21528)).  

---

#### **4. Performance & Optimization**  
- **DeepSeek-V4.1-Flash**: Automatic MoE offloading reduces VRAM usage by ~30% for large contexts.  
- **Regression Fixes**: [#23675](https://github.com/unslothai/unsloth/pull/23675) adjusts Windows CUDA Auto VRAM accounting; [#23698](https://github.com/unslothai/unsloth/pull/23698) optimizes KV cache for PCIe 3 x4 GPUs.  
- **Throughput Drops**: Qwen4-35B-A3B speeds fell from 49 t/s to 18 t/s on RX 6800 XT ([#22854](https://github.com/unslothai/unsloth/issues/22854)) and 70 t/s to 20 t/s on RTX 3060 ([#22937](https://github.com/unslothai/unsloth/issues/22937)).  

---

#### **5. Stability & Regressions** (**Top Issues**)  
1. **Critical**: AMD GPUs misdetected post-update, forcing CPU fallback ([#23525](https://github.com/unslothai/unsloth/issues/23525)).  
2. **High**: CUDA GPU unusable after `llama.cpp` update on Windows ([#21945](https://github.com/unslothai/unsloth/issues/21945)).  
3. **Medium**: Gemini provider 503 errors and slow first-token latency ([#23567](https://github.com/unslothai/unsloth/issues/23567)).  
4. **Fix In Progress**: Tokenizer corruption from multi-role token miscounting ([#23616](https://github.com/unslothai/unsloth/issues/23616)).  

---

#### **6. What This Means for Application Developers**  
- **Adopt DeepSeek-V4.1-Flash** for MoE workloads, but validate performance on your hardware (check [#22854](https://github.com/unslothai/unsloth/issues/22854) for AMD issues).  
- **Delay updates** if using Qwen4-35B-A3B or NVFP4-quantized models until fixes land.  
- **Monitor Gemini integrations** for transient 503s and implement retry logic.  
- **Upcoming macOS devs**: Track oMLX/Splash support ([#21528](https://github.com/unslothai/unsloth/issues/21528)) for Apple Silicon optimizations.  

**For Engineers**: Test KV cache adjustments ([#23698](https://github.com/unslothai/unsloth/pull/23698)) on PCIe-limited setups and verify tokenizer integrity after updates.  

---  
*Digest generated from [Unsloth GitHub](https://github.com/unslothai/unsloth) activity on 2026-12-16.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*