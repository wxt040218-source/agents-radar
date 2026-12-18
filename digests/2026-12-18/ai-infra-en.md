# AI Infrastructure Digest 2026-12-18

> Generated: 2026-12-18 01:43 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# **AI Infrastructure Ecosystem Cross-Project Report (2026-12-18)**  

## **1. Ecosystem Overview**  
The AI infrastructure landscape in late 2026 is highly dynamic, with projects converging around three core themes: **(1)** _multimodal inference efficiency_ (vision-text-action fusion), **(2)** _hardware diversification_ (AMD/Apple/NPU parity with NVIDIA), and **(3)** _agent-oriented optimizations_ (structured outputs, browser automation, and deterministic execution). **vLLM** and **SGLang** lead in scalable serving, while **llama.cpp** and **Ollama** focus on edge/embedded deployments. **LiteLLM** dominates the LLM gateway space with hardened security, and **Unsloth** bridges fine-tuning with application-layer tooling.  

---  

## **2. Activity Comparison** *(Last 24h)*  
| Project     | Issues Opened | PRs Merged | Active Releases | Critical Regressions |  
|-------------|--------------|------------|-----------------|----------------------|  
| **vLLM**    | 4            | 3          | 0               | 1 (RTX PRO 6000)     |  
| **SGLang**  | 5            | 4          | 0               | 2 (AMD RDNA/OOM)     |  
| **llama.cpp** | 3          | 6          | 0               | 2 (Vulkan/Intel Arc) |  
| **Ollama**  | 2            | 2          | 1 (v0.40.24-rc1)| 1 (HTTP handler hang)|  
| **LiteLLM** | 1            | 5          | 3 (backports)   | 2 (Budget/Gemini)    |  
| **Unsloth** | 1            | 4          | 1 (beta)        | 1 (AMD speed drop)   |  

*Key Insight*: **SGLang** and **llama.cpp** show high PR velocity, while **LiteLLM** leads in backports for enterprise stability.  

---  

## **3. Model Support Race**  
- **vLLM**: Added **Qwen3.8-Flash-Next-MXFP4**, **DeepSeek-V4**, and **ERNIE 5.5** ([#72770](https://github.com/vllm-project/vllm/issues/72770)).  
- **SGLang**: Integrated **Kimi-K3** monokernel for AMD ([#57470](https://github.com/sgl-project/sglang/pull/57470)) and proposed **MP4 video** input ([#59117](https://github.com/sgl-project/sglang/issues/59117)).  
- **llama.cpp**: Supported **Aion Instruct** and **NemoChonk Nano/Flash** ([PR #35028](https://github.com/ggml-org/llama.cpp/pull/35028)).  
- **Ollama**: Launched **MolmoWeb2** for browser agents ([#20648](https://github.com/ollama/ollama/issues/20648)).  
- **Unsloth**: Added **Qwen-Image-2.1** and Apple **oMLX/Splash** support ([#21528](https://github.com/unslothai/unsloth/issues/21528)).  

*Winner*: **vLLM** leads in commercial model coverage, while **SGLang** pushes multimodal frontiers.  

---  

## **4. Performance Frontier**  
| Focus Area       | Leaders                  | Breakthroughs                                                                 |  
|------------------|--------------------------|------------------------------------------------------------------------------|  
| **KV Cache**     | vLLM, SGLang             | Tiered offloading ([#61886](https://github.com/vllm-project/vllm/issues/61886)), demand-driven loading ([PR #52221](https://github.com/sgl-project/sglang/pull/52221)) |  
| **Batching**     | vLLM, llama.cpp          | Batch invariance ([#27433](https://github.com/vllm-project/vllm/issues/27433)), MoE cache-fit ([b13435](https://github.com/ggml-org/llama.cpp/commit/b13435)) |  
| **Quantization** | llama.cpp, Ollama        | NVFP4/FP8 GGUF enforcement ([#20636](https://github.com/ollama/ollama/issues/20636)), IQ2/3/4 Vulkan speedups ([PR #34121](https://github.com/ggml-org/llama.cpp/pull/34121)) |  
| **Distributed**  | SGLang, LiteLLM          | Symmetric memory growth fixes ([#36943](https://github.com/sgl-project/sglang/issues/36943)), proxy optimizations ([#59574](https://github.com/BerriAI/litellm/pull/59574)) |  
| **Kernels**      | Unsloth, llama.cpp       | ROCm VAE tiles ([#24289](https://github.com/unslothai/unsloth/pull/24289)), RDNA3 MMQ fixes ([b13418](https://github.com/ggml-org/llama.cpp/commit/b13418)) |  

*Trend*: Hardware-specific kernels (AMD/Apple) and memory efficiency dominate optimization efforts.  

---  

## **5. Layer Positioning**  
| Project     | Primary Layer               | Differentiation                                                                 |  
|-------------|-----------------------------|---------------------------------------------------------------------------------|  
| **vLLM**    | Inference serving           | Enterprise-scale determinism (e.g., batch invariance) and ROCm/CUDA co-design.  |  
| **SGLang**  | Multimodal serving          | Unified vision-language-action runtime with XGrammar for structured outputs.    |  
| **llama.cpp** | Embedded/local inference | Broad hardware support (NPU/ARM) and MoE optimizations for edge deployments.   |  
| **Ollama**  | Local runtime + agents      | Tight app integration (e.g., MolmoWeb2) and Apple MLX focus.                    |  
| **LiteLLM** | LLM gateway                 | Multi-provider security guardrails and cost tracking.                           |  
| **Unsloth** | Fine-tuning + tooling       | App integrations (@mentions) and Apple/ROCm fine-tuning optimizations.          |  

---  

## **6. Trend Signals & Developer Takeaways**  
- **Multimodal Surge**: Vision-text fusion (ViT CUDA graphs, MP4 video) is critical—test **vLLM**/[#71462](https://github.com/vllm-project/vllm/issues/71462) and **SGLang**/[#59117](https://github.com/sgl-project/sglang/issues/59117).  
- **AMD Ascendancy**: ROCm optimizations (e.g., **Unsloth**/[#24289](https://github.com/unslothai/unsloth/pull/24289)) make AMD competitive—re-evaluate hardware choices.  
- **Agent Tooling**: **Ollama**’s **MolmoWeb2** and **Unsloth**’s app integrations ([v0.1.936-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta)) simplify agent workflows.  
- **Determinism Demand**: **vLLM**’s batch invariance ([#27433](https://github.com/vllm-project/vllm/issues/27433)) and **SGLang**’s XGrammar ([#57870](https://github.com/sgl-project/sglang/issues/57870)) cater to reproducible agents.  

*Action*: Prioritize projects aligning with your stack’s hardware and determinism requirements. For agents, **SGLang/Ollama** lead; for scale, **vLLM/LiteLLM** dominate.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM Digest: 2026-12-18**  

#### **1. Today’s Highlights**  
- **Batch Invariance Optimization** progresses ([#27433](https://github.com/vllm-project/vllm/issues/27433)), targeting deterministic LLM inference.  
- **ViT CUDA Graph support** for multimodal models (e.g., Kimi K2.5, Qwen3.5-VL) advances ([#38175](https://github.com/vllm-project/vllm/issues/38175)), reducing latency in vision preprocessing.  
- **gRPC Gateway Loopback** (`GrpcLlm`) nears completion ([#71356](https://github.com/vllm-project/vllm/issues/71356)), enabling stateless frontends for external gateways.  

#### **2. Releases & Breaking Changes**  
*None in the last 24h.*  

#### **3. New Model & Hardware Support**  
- **AMD MI355X (gfx950)**: Performance optimization for `Qwen3.8-Flash-Next-MXFP4` ([#59575](https://github.com/vllm-project/vllm/issues/59575)) and `Amazon-FMR/Ergo` MXFP4 ([#73716](https://github.com/vllm-project/vllm/issues/73716)).  
- **ROCm DeepSeek-V4** stabilization ([#41820](https://github.com/vllm-project/vllm/issues/41820)) and **RTX PRO 6000** fixes ([#40821](https://github.com/vllm-project/vllm/issues/40821)).  
- **Transformers Backend**: Proposed support for ERNIE 5.5 and DeepSeek-V4 variants ([#72770](https://github.com/vllm-project/vllm/issues/72770)).  

#### **4. Performance & Optimization**  
- **KV Offloading**: TP-agnostic tiered KV cache design ([#61886](https://github.com/vllm-project/vllm/issues/61886)) progresses; fixes for FS-tier hangs ([#74671](https://github.com/vllm-project/vllm/pull/74671)).  
- **Vision Encoder**: GPU-resident image resize/patchify (`mm_device_do_resize`) proposed ([#71462](https://github.com/vllm-project/vllm/issues/71462)).  
- **Live Engine Reconfig**: RFC for hot reloads to avoid full restarts ([#73184](https://github.com/vllm-project/vllm/issues/73184)).  

#### **5. Stability & Regressions**  
- **Critical**: DeepSeek-V4 hangs on RTX PRO 6000 ([#40821](https://github.com/vllm-project/vllm/issues/40821)) — fix in review.  
- **Sparse MLA**: A100 fallback crashes fixed ([#75409](https://github.com/vllm-project/vllm/pull/75409)).  
- **ROCM Extensible KV Cache**: ~44% decode slowdown on Radeon AI PRO R9700 ([#69742](https://github.com/vllm-project/vllm/issues/69742)).  

#### **6. What This Means for Application Developers**  
- **Multimodal Workloads**: Expect latency improvements as ViT CUDA graphs and GPU-resize land. Test with `mm_device_do_normalize` enabled ([#72871](https://github.com/vllm-project/vllm/issues/72871)).  
- **Stateful Agents**: Watch for `--prefix-caching-mode snapshot` ([#74749](https://github.com/vllm-project/vllm/pull/74749)) to reduce recomputation costs.  
- **AMD Users**: MI355X optimizations for Qwen/Ergo may justify upgrades; validate with nightly builds.  

*Style: Issue/PR links embedded for brevity. Focus on actionable insights.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

### **SGLang Digest – 2026-12-18**  

---

#### **1. Today's Highlights**  
- **Physical AI unification** advances with roadmap [#53203](https://github.com/sgl-project/sglang/issues/53203), targeting vision-language-action policies and world models under a shared serving stack.  
- **Structured output drafting** via XGrammar gains traction ([RFC #57870](https://github.com/sgl-project/sglang/issues/57870)), improving reliability for tool-use and JSON generation.  
- **AMD optimizations** progress with Kimi-K3 monokernel integration ([PR #57470](https://github.com/sgl-project/sglang/pull/57470)) and fixes for RDNA wavefront assumptions ([#58514](https://github.com/sgl-project/sglang/issues/58514)).  

---

#### **2. Releases & Breaking Changes**  
*No releases in the last 24h.*  

---

#### **3. New Model & Hardware Support**  
- **Kimi-K3 on AMD**: PR [#57470](https://github.com/sgl-project/sglang/pull/57470) enables Stage 1 MLA projections for AMD’s monokernel, with draft KV/conv fusions in testing ([PR #56178](https://github.com/sgl-project/sglang/pull/56178)).  
- **Apple Silicon**: Redesign proposal ([#32321](https://github.com/sgl-project/sglang/issues/32321)) advances Torch/MLX interoperability for unified serving.  
- **MP4 video input**: Feature request [#59117](https://github.com/sgl-project/sglang/issues/59117) targets inline video support in Messages API.  

---

#### **4. Performance & Optimization**  
- **DFlash**: CUDA Graph replay for selector sampling ([PR #58256](https://github.com/sgl-project/sglang/pull/58256)) reduces per-step latency.  
- **HiCache**: Demand-driven layer load-back ([PR #52221](https://github.com/sgl-project/sglang/pull/52221)) avoids transfer queue bottlenecks (37–47% speedup for Qwen3-VL encoders).  
- **JIT warmup**: Background kernel prewarming ([PR #55420](https://github.com/sgl-project/sglang/pull/55420)) cuts cold-start latency by seconds.  

---

#### **5. Stability & Regressions**  
- **Critical**:  
  - AMD RDNA KV-cache kernel assigns duplicate slots ([#58514](https://github.com/sgl-project/sglang/issues/58514)) — no fix yet.  
  - Kimi-K3 OOMs on multi-node startup with `cuda_vmm` transport ([#45345](https://github.com/sgl-project/sglang/issues/45345)).  
- **High**:  
  - Decode batches exceeding CUDA Graph size run eagerly, degrading throughput ([#53431](https://github.com/sgl-project/sglang/issues/53431)).  
  - Mamba/GDN hybrid servers leak device memory ([#54161](https://github.com/sgl-project/sglang/issues/54161)).  
- **Fixed**:  
  - NCCL deadlock with symmetric memory growth ([#36943](https://github.com/sgl-project/sglang/issues/36943)) — resolved.  

---

#### **6. What This Means for Application Developers**  
- **Tool integration**: XGrammar ([#57870](https://github.com/sgl-project/sglang/issues/57870)) will simplify structured output generation for agents.  
- **AMD users**: Validate Kimi-K3 workloads against monokernel updates ([PR #57470](https://github.com/sgl-project/sglang/pull/57470)).  
- **Video pipelines**: Watch for MP4 support ([#59117](https://github.com/sgl-project/sglang/issues/59117)) to enable multimodal streaming.  
- **Latency-sensitive apps**: JIT warmup ([PR #55420](https://github.com/sgl-project/sglang/pull/55420)) reduces cold-start spikes — enable for production.  

---  

*Digest generated from GitHub activity as of 2026-12-18.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### Llama.cpp Digest - 2026-12-18  

#### **Today's Highlights**  
1. **MoE Cache Optimization**: Added `--moe-cache-fit` to auto-select expert retention parameters ([b13435](https://github.com/ggml-org/llama.cpp/commit/b13435)), improving memory efficiency for Mixture-of-Experts models.  
2. **New Model Support**: Aion Instruct models now supported ([b13433](https://github.com/ggml-org/llama.cpp/commit/b13433)), expanding the ecosystem for fine-tuned commercial models.  
3. **Performance Boost**: Fixed RDNA3 MMQ register spills in CUDA ([b13418](https://github.com/ggml-org/llama.cpp/commit/b13418)), optimizing inference for AMD GPUs.  

#### **Releases & Breaking Changes**  
- **N/A** (No breaking changes or major version releases today).  

#### **New Model & Hardware Support**  
- **Models**:  
  - Aion Instruct ([b13433](https://github.com/ggml-org/llama.cpp/commit/b13433)) – Commercial-grade fine-tuned model.  
  - NemoChonk Nano/Flash (PR [#35028](https://github.com/ggml-org/llama.cpp/pull/35028)) – Support for Mistral-based MoE variants.  
- **Hardware**:  
  - Ascend NPU GDN kernel support (PR [#34803](https://github.com/ggml-org/llama.cpp/pull/34803)) – Enables Qwen3-Next on Huawei NPUs.  
  - Mali GPU tuning (PR [#34771](https://github.com/ggml-org/llama.cpp/pull/34771)) – Optimized INT8 dot-product for ARM GPUs.  

#### **Performance & Optimization**  
- **CUDA**:  
  - ~4x faster prefill for RDNA4 GPUs with FlashAttention (Issue [#30838](https://github.com/ggml-org/llama.cpp/issues/30838)).  
  - 21–25% faster IQ2/3/4 decode on RTX 3090 via Vulkan MMVQ (PR [#34121](https://github.com/ggml-org/llama.cpp/pull/34121)).  
- **Memory**:  
  - KV cache exhaustion now pauses/resumes requests instead of failing (PR [#33562](https://github.com/ggml-org/llama.cpp/pull/33562)), improving throughput under load.  

#### **Stability & Regressions**  
1. **Severe**:  
   - Vulkan FlashAttention fallback causes O(N²) perf degradation on Intel Arc (Issue [#27638](https://github.com/ggml-org/llama.cpp/issues/27638)).  
   - Qwen4-35B Vulkan decode slower than Qwen3.6 (Issue [#34069](https://github.com/ggml-org/llama.cpp/issues/34069)).  
2. **Moderate**:  
   - SYCL BF16 GEMM non-determinism (Issue [#33941](https://github.com/ggml-org/llama.cpp/issues/33941)) – Impacts reproducible fine-tuning.  
   - OpenCL Adreno X2 7x slower with driver 32.0.181.0 (Issue [#31960](https://github.com/ggml-org/llama.cpp/issues/31960)).  

#### **What This Means for Application Developers**  
- **MoE Workloads**: Use `--moe-cache-fit` to optimize expert retention without manual tuning ([b13435](https://github.com/ggml-org/llama.cpp/commit/b13435)).  
- **Edge Deployments**: Mali/Adreno optimizations (PR [#34771](https://github.com/ggml-org/llama.cpp/pull/34771)) make mobile/embedded inference more viable.  
- **Debugging**: Validate SYCL/Vulkan numerical consistency if reproducibility is critical (Issues [#33941](https://github.com/ggml-org/llama.cpp/issues/33941), [#34069](https://github.com/ggml-org/llama.cpp/issues/34069)).  

---  
*Digest generated from [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) data.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

**Ollama Digest — 2026-12-18**  

### 1. **Today’s Highlights**  
- **MolmoWeb2 browser agents** (2B-27B) are now [supported locally](https://github.com/ollama/ollama/issues/20648), enabling automated web tasks via screenshot analysis.  
- A critical scheduler bug ([#20632](https://github.com/ollama/ollama/issues/20632)) causes HTTP handler hangs when clients disconnect during model load queues — no fix yet.  
- Native agent runtime integration ([PR #20443](https://github.com/ollama/ollama/pull/20443)) progresses, letting `ollama run` act as a coding assistant with file access.  

---

### 2. **Releases & Breaking Changes**  
- **v0.40.24-rc1**: Adds MolmoWeb2 support. No breaking changes noted.  

---

### 3. **New Model & Hardware Support**  
- **MolmoWeb2** ([docs](https://ollama.com/library/molmoweb2)): Browser agents in 2B-27B sizes for screenshot-based web tasks. Pull via `ollama pull molmoweb2:9b`.  
- **NemoChonk** ([PR #20649](https://github.com/ollama/ollama/pull/20649)): Mistral’s 95B-A7B/422B-A24B hybrid attention models for MLX (Apple Silicon).  
- **NVFP4/FP8 GGUF** ([#20636](https://github.com/ollama/ollama/issues/20636)): Now enforced to include per-tensor scales during conversion.  

---

### 4. **Performance & Optimization**  
- **MLX memory leak**: 64GB Macs hit swap exhaustion ([#19886](https://github.com/ollama/ollama/issues/19886)) due to unchecked history growth.  
- **Qwen4 MoE**: Optimized Metal kernels for projection/epilogue fusion ([PR #20339](https://github.com/ollama/ollama/pull/20339)).  
- **CPU**: AMD Zen 2 IQ1 performance regression ([#20624](https://github.com/ollama/ollama/issues/20624)) due to Haswell backend’s PDEP usage.  

---

### 5. **Stability & Regressions** *(Severity Order)*  
- **Critical**: HTTP handler hang on client disconnect ([#20632](https://github.com/ollama/ollama/issues/20632)).  
- **High**: CUDA OOM during KV cache allocation ([#20582](https://github.com/ollama/ollama/issues/20582)) on RTX 5060 (8GB VRAM).  
- **Medium**: Qwen3/4 crashes on Pascal GPUs ([#20619](https://github.com/ollama/ollama/issues/20619)) and MLX panics ([#20594](https://github.com/ollama/ollama/issues/20594)).  
- **Fixed**: CVE in Go toolchain ([#20609](https://github.com/ollama/ollama/issues/20609)) patched in v0.40.21+.  

---

### 6. **What This Means for Application Developers**  
- **Adopt MolmoWeb2** for browser automation but monitor GPU memory (27B requires >=24GB VRAM).  
- **Handle disconnects**: Implement timeouts for `/api/chat` requests to avoid hangs ([#20632](https://github.com/ollama/ollama/issues/20632)).  
- **Upgrade cautiously**: Test NVFP4/FP8 models for scale tensor compliance ([#20637](https://github.com/ollama/ollama/issues/20637)).  

*Style: Minimal editorializing, prioritizes actionable insights with GitHub links for drill-down.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### **LiteLLM Digest – 2026-12-18**  

---

#### **1. Today's Highlights**  
- **Security hardening**: Proxy request validation, MCP sign-in checks, and guardrail billing alignment landed across stable branches ([#59547](https://github.com/BerriAI/litellm/pull/59547), [#59550](https://github.com/BerriAI/litellm/pull/59550)).  
- **Cost tracking fixes**: Backported custom pricing checks to stable branches and resolved tiered billing discrepancies for proxy chat completions ([#59574](https://github.com/BerriAI/litellm/pull/59574), [#59576](https://github.com/BerriAI/litellm/pull/59576)).  
- **Guardrail expansion**: Realtime voice sessions now screen system instructions and MCP tool calls are fully integrated into request guardrails ([#59038](https://github.com/BerriAI/litellm/pull/59038), [#59364](https://github.com/BerriAI/litellm/pull/59364)).  

---

#### **2. Releases & Breaking Changes**  
- **Stable updates**: Backports to `stable/1.112.x`, `stable/1.113.x`, and `stable/1.114.x` address custom pricing lookups and security gaps.  
  - **Migration note**: Teams using JWT-upserted teams with `default_team_params.models` must ensure model access is explicitly granted post-update ([#52387](https://github.com/BerriAI/litellm/pull/52387)).  

---

#### **3. New Model & Hardware Support**  
- **Bedrock India region**: Added `in.` prefix recognition for Claude models, enabling prompt caching and token counting for India-based deployments ([#58936](https://github.com/BerriAI/litellm/pull/58936)).  

---

#### **4. Performance & Optimization**  
- **Cost lookup optimization**: Reduced redundant pricing field checks in SDK/proxy requests, improving latency for high-throughput workloads ([#59574](https://github.com/BerriAI/litellm/pull/59574)).  
- **Provider parameter audit**: Identified 2,357 discrepancies between declared and actual supported request parameters across providers ([#57686](https://github.com/BerriAI/litellm/pull/57686)).  

---

#### **5. Stability & Regressions**  
**Critical (P1):**  
- **Budget bypass**: Redis TTL misses allow end-user budget overages ([#34238](https://github.com/BerriAI/litellm/issues/34238)) – *No fix PR yet*.  
- **Gemini 503s**: Intermittent failures with 503/APIConnectionError under load ([#50434](https://github.com/BerriAI/litellm/issues/50434)) – *Investigation ongoing*.  

**High (P2):**  
- **Tool error masking**: Anthropic `tool_result.is_error` dropped in OpenAI translations ([#44979](https://github.com/BerriAI/litellm/issues/44979)) – *Fix in review*.  
- **MCP OAuth2 token exchange**: Fails with generic "no usable token" despite valid IdP responses ([#42477](https://github.com/BerriAI/litellm/issues/42477)) – *Fix in testing*.  

---

#### **6. What This Means for Application Developers**  
- **Security**: Audit guardrail configurations and ensure MCP tool calls are explicitly error-handled ([#37031](https://github.com/BerriAI/litellm/issues/37031), [#49359](https://github.com/BerriAI/litellm/issues/49359)).  
- **Cost tracking**: Verify custom pricing tiers are correctly applied, especially for flex inputs ([#59576](https://github.com/BerriAI/litellm/pull/59576)).  
- **Region readiness**: Test Bedrock `in.` deployments for Claude-specific features (e.g., Haiku 4.5 token counting) ([#58936](https://github.com/BerriAI/litellm/pull/58936)).  

**Action items**: Upgrade stable branches for security fixes and monitor Gemini deployments for instability.  

---  
*Style: Targeted infrastructure insights with GitHub references for traceability.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

**Unsloth Digest - 2026-12-18**  

### 1. **Today's Highlights**  
Unsloth v0.1.936-beta adds **direct integration with 26 apps** (GitHub, Notion, Google Workspace, etc.), enabling seamless tooling for models via @mentions in chat. Holiday-themed UI updates include **11 Christmas/Winter themes**, while backend improvements target Apple Silicon (oMLX/Splash support) and ROCm optimizations for Qwen-Image-2.1 decoding.  

### 2. **Releases & Breaking Changes**  
- **v0.1.936-beta**: [App integrations](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta), theme updates, and [bug fixes](https://github.com/unslothai/unsloth/issues/22854) for llama.cpp speed regressions.  

### 3. **New Model & Hardware Support**  
- **macOS**: Native support for [oMLX](https://omlx.ai/) and [Splash](https://github.com/unslothai/unsloth/issues/21528) inference engines on Apple Silicon (M-series).  
- **Qwen-Image-2.1**: Optimized [40x40 VAE tile decoding](https://github.com/unslothai/unsloth/pull/24289) for 16GB+ ROCm GPUs (e.g., RX 9060 XT).  

### 4. **Performance & Optimization**  
- **ROCm**: Qwen-Image-2.1 decode speed improved by 2.3x (9 → 4 tiles) on RX 9060 XT via [latent tile scaling](https://github.com/unslothai/unsloth/pull/24289).  
- **MoE models**: Auto-sized [layer-major reserves](https://github.com/unslothai/unsloth/pull/24293) for Qwen4-35B-A3B on 24GB CUDA cards.  
- **Trainable tokens**: [Chunked loss computation](https://github.com/unslothai/unsloth/pull/24291) reduces memory overhead for PEFT LM heads.  

### 5. **Stability & Regressions**  
- **Critical**: RX 7900 GRE users report [~60% speed drop](https://github.com/unslothai/unsloth/issues/24172) with Qwen4-35B-A3B due to missed RAM locks (fix in review).  
- **High**: [Vision collator crashes](https://github.com/unslothai/unsloth/issues/24085) on NumPy/torch images (fix merged).  
- **Medium**: [Blender integration failures](https://github.com/unslothai/unsloth/issues/23779) on Ubuntu 24.04 despite MCP setup.  

### 6. **What This Means for Application Developers**  
- **Agent tooling**: Leverage new [app integrations](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta) for cross-platform workflows (e.g., GitHub + Linear).  
- **macOS devs**: Test [oMLX/Splash](https://github.com/unslothai/unsloth/issues/21528) for local inference to bypass CUDA dependency.  
- **Memory-bound apps**: Monitor [ROCm optimizations](https://github.com/unslothai/unsloth/pull/24289) for multi-image pipelines; reduce resolution if VRAM is tight.  

**For detailed benchmarks and PRs, refer to the [Unsloth GitHub](https://github.com/unslothai/unsloth).**

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*