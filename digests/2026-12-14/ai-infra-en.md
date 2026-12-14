# AI Infrastructure Digest 2026-12-14

> Generated: 2026-12-14 10:12 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# **AI Infrastructure Ecosystem Report — 2026-12-14**  
*Cross-project comparison of inference engines, model serving, and fine-tuning frameworks*  

---

## **1. Ecosystem Overview**  
The AI infrastructure landscape in late 2026 is dominated by three trends:  
- **Multimodal acceleration**: Projects like vLLM and SGLang are prioritizing vision-transformer (ViT) optimizations (e.g., CUDA graphs for OCR) to support models like Qwen3-VL and DeepSeek-V4.1-Flash.  
- **Hardware fragmentation**: AMD ROCm (RDNA4), Intel XPU, and RISC-V backends are gaining traction, but stability issues persist, particularly in hybrid CPU/GPU workflows (see Ollama’s APU struggles).  
- **Specialization splits**: vLLM and SGLang lead in high-throughput serving, while llama.cpp and Unsloth focus on edge/local deployments with quantization and MoE optimizations. LiteLLM consolidates heterogeneous backends under unified routing.  

---

## **2. Activity Comparison**  
| **Project**   | **Open Issues** (Critical) | **PRs Merged** | **Recent Releases** |  
|---------------|---------------------------|---------------|--------------------|  
| **vLLM**      | 5 (1 🔴)                 | 8             | None (last: 1d)   |  
| **SGLang**    | 11 (2 🔴)                | 4             | None (last: 3d)   |  
| **llama.cpp** | 14 (2 🔴)                | 6             | None (last: 2d)   |  
| **Ollama**    | 5 (1 🔴)                 | 5             | None (last: 4d)   |  
| **LiteLLM**   | 3 (1 🔴)                 | 3             | None (last: 1w)   |  
| **Unsloth**   | 7 (2 🔴)                 | 4             | None (last: 5d)   |  

*Key Takeaway*: llama.cpp and SGLang have the highest issue backlogs, reflecting broader hardware support challenges (SYCL/Vulkan/AMD). LiteLLM’s lower activity suggests maturity in gateway/abstraction layer.  

---

## **3. Model Support Race**  
| **Project**   | **New Model Support**                              | **Architectural Advances**                     |  
|---------------|---------------------------------------------------|-----------------------------------------------|  
| **vLLM**      | DeepSeek-V4.1-Flash, GLM-5.3-Flash, Kimi K2.5    | HiSparse+KV offloading, MegaAttention kernels |  
| **SGLang**    | DeepSeek-V4.1, Step-3.5/3.7-Flash (Xeon)         | T-Head PPU roadmap, Cambricon MLU proposal    |  
| **llama.cpp** | IBM Granite Docling V2, Qwen4-exp MoE            | RVV (RISC-V) VLEN 512/1024 fixes              |  
| **Ollama**    | Qwen4 NVFP4 PLE, Gemma4 tool rendering           | Metal MXFP8 kernels for Apple Silicon         |  
| **Unsloth**   | MiniMax-H3-Image, Qwen4 ROCm optimizations       | AMD NPU/iGPU hybrid execution proposals       |  

*Leader*: **vLLM** is ahead in cutting-edge model support (sparse/hybrid architectures), while llama.cpp and Ollama cater to niche/edge deployments.  

---

## **4. Performance Frontier**  
- **KV Cache**: vLLM and Unsloth lead with allocations (30% V1 scheduler gains) and ROCm optimizations (4.8x Qwen4 speedup).  
- **Batching**: SGLang’s prefill chunk sharing ([#54949](https://github.com/sgl-project/sglang/pull/54949)) and llama.cpp’s SYCL MoE MMVQ ([#33903](https://github.com/ggml-org/llama.cpp/pull/33903)) improve concurrency.  
- **Quantization**: Ollama’s Metal MXFP8 and llama.cpp’s q8_0/q4_0/f8_e4m3 dequant fusion ([#31802](https://github.com/ggml-org/llama.cpp/pull/31802)) reduce memory overhead.  
- **Distributed Serving**: LiteLLM’s router retry fixes ([#58434](https://github.com/BerriAI/litellm/issues/58434)) address multi-cloud reliability.  

---

## **5. Layer Positioning**  
| **Layer**               | **Leading Projects**      | **Focus**                                  |  
|-------------------------|--------------------------|-------------------------------------------|  
| **Serving Engine**      | vLLM, SGLang             | High-throughput, multimodal scheduling    |  
| **Local Runtime**       | llama.cpp, Ollama        | Edge/quantized inference (Metal, SYCL)    |  
| **Gateway/Proxy**       | LiteLLM                  | Multi-provider routing, cost optimization |  
| **Fine-Tuning**         | Unsloth                  | LoRA/QLoRA optimizations, studio tools    |  

*Gap*: **Distributed training** remains underserved outside Unsloth’s ROCm-focused efforts.  

---

## **6. Trend Signals**  
1. **Rust Adoption**: vLLM’s experimental Rust frontend ([#44280](https://github.com/vllm-project/vllm/issues/44280)) signals a shift toward low-latency serving stacks.  
2. **Hardware Fragmentation**: AMD ROCm (RDNA4) and Intel XPU support is advancing but unstable—developers must validate backends (see Ollama’s [#20435](https://github.com/ollama/ollama/issues/20435)).  
3. **Multimodal Bottlenecks**: ViT CUDA graphs (vLLM) and SGLang Diffusion ([#53203](https://github.com/sgl-project/sglang/issues/53203)) are critical for OCR/robotics workloads.  
4. **Cost Control**: LiteLLM’s token caps ([#48772](https://github.com/BerriAI/litellm/pull/48772)) and Grid AI integrations ([#39907](https://github.com/BerriAI/litellm/pull/39907)) reflect demand for predictable pricing.  

**Recommendation**: Prioritize vLLM/SGLang for datacenter serving, llama.cpp/Ollama for edge, and monitor Unsloth’s ROCm fixes for AMD deployments.  

---  
*Report generated from GitHub activity on 2026-12-14. For deeper analysis, subscribe to project-specific digests.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM Digest — 2026-12-14**  

#### **1. Today’s Highlights**  
- Rust frontend parity efforts accelerate ([#44280](https://github.com/vllm-project/vllm/issues/44280)), with Rust now serving as a drop-in alternative to Python for API servers (experimental).  
- Major optimizations for KV cache management land ([#74222](https://github.com/vllm-project/vllm/pull/74222)), eliminating redundant dispatches and allocations in the V1 scheduler hot path.  
- Vision transformer (ViT) CUDA graph support advances ([#38175](https://github.com/vllm-project/vllm/issues/38175)), targeting multimodal models like Qwen3-VL and Kimi K2.5.  

#### **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

#### **3. New Model & Hardware Support**  
- **DeepSeek-V4.1-Flash** support matures ([#57448](https://github.com/vllm-project/vllm/issues/57448)), with kernel integration for MegaAttention and sparse logits indexers completed.  
- **GLM-5.3-Flash** hybrid models gain HiSparse+KV offloading support ([#73859](https://github.com/vllm-project/vllm/issues/73859)), enabling prefix caching for MLA+KDA layers.  
- **XPU** W4A16 quantization fixes ([#72563](https://github.com/vllm-project/vllm/pull/72563)) allow 8-bit layers (e.g., `lm_head`) in otherwise 4-bit models.  

#### **4. Performance & Optimization**  
- **KV Cache Efficiency**: Up to **30% reduction** in per-step overheads for V1 scheduler ([#74222](https://github.com/vllm-project/vllm/pull/74222)).  
- **ViT CUDA Graphs**: PaddleOCR-VL encoder graphs ([#74223](https://github.com/vllm-project/vllm/pull/74223)) reduce first-token latency for OCR workloads.  
- **Deterministic Top-K**: Fixes tied-token ordering issues for sparse MLA models ([#74070](https://github.com/vllm-project/vllm/pull/74070)).  

#### **5. Stability & Regressions** (**🔴 Critical** → **🟡 Minor**)  
- **🔴 HiSparse KV offloading** loses prefix hits in hybrid models ([#72828](https://github.com/vllm-project/vllm/issues/72828)).  
- **🟠 ROCm RDNA4** regresses cold prefill speed (18x slower vs. warm) on Qwen3.8-27B ([#72840](https://github.com/vllm-project/vllm/issues/72840)).  
- **🟡 Gemma4 speculative decoding** crashes on aarch64 GPUs ([#48848](https://github.com/vllm-project/vllm/issues/48848), closed with fix).  

#### **6. What This Means for Application Developers**  
- **Rust adoption**: Consider experimenting with the Rust frontend ([#44280](https://github.com/vllm-project/vllm/issues/44280)) for low-latency serving, but await feature parity.  
- **Multimodal latency**: ViT CUDA graphs ([#38175](https://github.com/vllm-project/vllm/issues/38175)) will soon cut visual-processing overheads for OCR/vision tasks.  
- **Hybrid model caution**: Verify prefix caching behavior when combining HiSparse with offloading ([#72828](https://github.com/vllm-project/vllm/issues/72828)) in GLM-5.3 deployments.  

---  
*Digest generated from GitHub activity as of 2026-12-14. For real-time updates, subscribe to [vLLM’s RSS feed](https://github.com/vllm-project/vllm/releases.atom).*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

Here’s the structured digest for **SGLang, 2026-12-14**:

---

### 1. **Today's Highlights**  
- **Flaky CI Tests** dominate discussions, with Issue [#42752](https://github.com/sgl-project/sglang/issues/42752) tracking 404 comments on NVIDIA PR babysitting failures.  
- **Physical AI/Robotics Roadmap** advances ([#53203](https://github.com/sgl-project/sglang/issues/53203)), unifying vision-language-action policies and world models under SGLang Diffusion.  
- **AMD Consumer GPU Support** ([#30599](https://github.com/sgl-project/sglang/issues/30599)) gains traction, proposing RDNA3/RDNA4 enablement beyond datacenter Instinct chips.  

---

### 2. **Releases & Breaking Changes**  
*No new releases or breaking changes in the last 24h.*  

---

### 3. **New Model & Hardware Support**  
- **T-Head PPU** (Zhenwu 810/M890P) support roadmap ([#37519](https://github.com/sgl-project/sglang/issues/37519)) targets LLM/graph workloads.  
- **Cambricon MLU** backend proposal ([#45615](https://github.com/sgl-project/sglang/issues/45615)) seeks upstream integration.  
- **Intel Xeon CPUs** now support Step-3.5/3.7-Flash ([PR #56379](https://github.com/sgl-project/sglang/pull/56379)).  

---

### 4. **Performance & Optimization**  
- **DeepSeek-V4.1** optimizations: Fused attention metadata refresh ([PR #56495](https://github.com/sgl-project/sglang/pull/56495)) and SM103a hyper-connection kernels ([PR #56577](https://github.com/sgl-project/sglang/pull/56577)) target 10-15% latency reductions.  
- **Prefill Chunk Sharing** ([PR #54949](https://github.com/sgl-project/sglang/pull/54949)) reduces redundant compute in high-concurrency scenarios.  
- **Vidu-S3 Mini** server tests land ([PR #56317](https://github.com/sgl-project/sglang/pull/56317)), validating end-to-end media pipelines.  

---

### 5. **Stability & Regressions**  
- **Critical**: `double free` scheduler crash ([#42508](https://github.com/sgl-project/sglang/issues/42508)) permanently hangs servers (no fix yet).  
- **High**: HiCache **L3 storage quota** conflicts ([#47021](https://github.com/sgl-project/sglang/issues/47021)) risk cache corruption on shared filesystems.  
- **Medium**: **Hybrid GDN cache drift** ([#41351](https://github.com/sgl-project/sglang/issues/41351)) affects repeated branch scoring (reproducible). Fixes pending for **grammar/bitmask** corruption ([#57735](https://github.com/sgl-project/sglang/issues/57735)).  

---

### 6. **What This Means for Application Developers**  
- **Avoid NVIDIA PR babysitting** until CI flakiness ([#42752](https://github.com/sgl-project/sglang/issues/42752)) is resolved.  
- **Leverage Physical AI Stack**: Start prototyping with SGLang Diffusion ([#53203](https://github.com/sgl-project/sglang/issues/53203)) for multimodal agents.  
- **Monitor HiCache L3** if using shared storage; explicit quotas recommended ([#47021](https://github.com/sgl-project/sglang/issues/47021)).  

--- 

**Style Note**: Links embedded for direct actionability; severity ranked for triage. Let me know if you'd like deeper dives on any section.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **llama.cpp Digest - 2026-12-14**  

---

#### **1. Today’s Highlights**  
- **Performance focus**: Major CUDA optimizations landed (e.g., BF16 RMS_NORM speedup, fused KV dequant for flash-attention [#31802](https://github.com/ggml-org/llama.cpp/pull/31802)), while SYCL improved MoE MMVQ multi-token support [#33903](https://github.com/ggml-org/llama.cpp/pull/33903)).  
- **Stability issues**: Vulkan misaligned `MUL_MAT_ID` fixed [#34679](https://github.com/ggml-org/llama.cpp/pull/34679)), but FP8 KV cache crashes persist [#32315](https://github.com/ggml-org/llama.cpp/issues/32315)).  
- **Research**: Flash Attention for sparse prompts on Vulkan proposed [#33836](https://github.com/ggml-org/llama.cpp/issues/33836)), AMD HIP attention constraints investigated [#33761](https://github.com/ggml-org/llama.cpp/issues/33761)).  

---

#### **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

---

#### **3. New Model & Hardware Support**  
- **Models**: IBM Granite Docling V2 (2B/500M) conversion/inference support added [#33607](https://github.com/ggml-org/llama.cpp/pull/33607)).  
- **Backends**:  
  - BF16 GEMV and permuted tensor support for SYCL [#34671](https://github.com/ggml-org/llama.cpp/pull/34671)).  
  - RVV (RISC-V) fixes for VLEN 512/1024 quants [#34484](https://github.com/ggml-org/llama.cpp/issues/34484)).  

---

#### **4. Performance & Optimization**  
- **CUDA**:  
  - Faster BF16 RMS_NORM (3x block occupancy) for 2049–4096 rows [#33137](https://github.com/ggml-org/llama.cpp/pull/33137)).  
  - Fused q8_0/q4_0/f8_e4m3 KV dequant in MMA flash-attention kernels (reduces scratch memory) [#31802](https://github.com/ggml-org/llama.cpp/pull/31802)).  
- **SYCL**: MoE MMVQ now supports multi-token batches (speculative decoding) [#33903](https://github.com/ggml-org/llama.cpp/pull/33903)).  
- **Vulkan**: Proposed sparse Flash Attention for Qwen4 QSA prompts [#33836](https://github.com/ggml-org/llama.cpp/issues/33836)).  

---

#### **5. Stability & Regressions**  
- **Critical**:  
  - SYCL heap corruption on Arc A770 with Qwen4exp MoE [#34314](https://github.com/ggml-org/llama.cpp/issues/34314)).  
  - Vulkan FP8 KV cache aborts at load [#32315](https://github.com/ggml-org/llama.cpp/issues/32315)).  
- **High**:  
  - ~4x higher KLD variance in Qwen4-35B across backends [#34491](https://github.com/ggml-org/llama.cpp/issues/34491)).  
  - Qwen4-35B output depends on batch splits [#33751](https://github.com/ggml-org/llama.cpp/issues/33751)).  
- **Fixed**: Misaligned Vulkan `MUL_MAT_ID` [#34679](https://github.com/ggml-org/llama.cpp/pull/34679)).  

---

#### **6. What This Means for Application Developers**  
- **Optimize for CUDA/MoE**: Leverage fused flash-attention dequant (lower memory) and multi-token SYCL MoE for higher throughput.  
- **Test Qwen4 carefully**: Output consistency and KLD variance require validation across backends. Track fixes for FP8 KV cache ([#32315](https://github.com/ggml-org/llama.cpp/issues/32315)) and Vulkan regressions.  
- **Monitor HIP/RDNA3.5**: AMD-specific attention constraints ([#33761](https://github.com/ggml-org/llama.cpp/issues/33761)) may impact MHA model performance.  

---  

*For deeper dives, follow the linked GitHub issues/PRs.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# **Ollama Digest – 2026-12-14**  
*Technical insights for AI infrastructure teams*

---

## **Today's Highlights**  
- Multiple optimizations landed for **Qwen4** and **Qwen3.8** on Metal (MLX), including fused MXFP8 kernels for projections and shared expert layers (#20339, #20177).  
- Critical **KV cache reuse** bug fixed for models with dynamic thinking levels (e.g., `qwen4:35b`), preventing unnecessary recomputation (#20253).  
- Desktop app enhancements progressed, including a **Linux GTK port** (#20442) and Windows install location customization (#20472).

---

## **Releases & Breaking Changes**  
*No new releases in the last 24 hours.*

---

## **New Model & Hardware Support**  
- **Gemma4** now supports **Nemotron Bolt**-style tool rendering (#20464).  
- **AMD APU memory budget enforcement** under discussion for shared-memory systems (e.g., Radeon 890M) (#20435).  
- **Qwen4 NVFP4 PLE layers** face loading issues on 32GB Apple Silicon due to MLX runner memory checks (#20177).  

---

## **Performance & Optimization**  
- **MLX Runner**:  
  - Added `OLLAMA_MLX_CACHE_LIMIT` to bound prompt/prefix caches (#20076).  
  - Fused **MXFP8 projection kernels** for Qwen4/3.8, reducing Metal launch overhead (#20339).  
- **KV cache**: Reuse validated for dynamic `think` parameter changes, avoiding redundant computation (#20253).  
- **Embeddings**: Token ID preservation during truncation (#20031) fixes context window handling for long inputs.  

---

## **Stability & Regressions**  
### **Critical/High Severity**  
- **Corrupted blob loading** silently serves wrong outputs due to missing verification (#20349).  
- **AMD APU memory limits**: Runtime enforcement gaps may cause OOMs (#20435).  
- **Streaming leaks**: Goroutines and semaphore slots leak on client disconnect (#17131).  

### **Fixed/Mitigated**  
- **KV cache invalidation** resolved when switching thinking levels (#20253).  

---

## **What This Means for Application Developers**  
1. **Avoid silent failures**: Verify model blobs post-download (e.g., checksums) until #20349 is addressed.  
2. **Optimize for Metal/MLX**: Use `OLLAMA_MLX_CACHE_LIMIT` for predictable performance on Apple Silicon (#20076).  
3. **Dynamic thinking levels**: Reuse KV cache by minimizing `think` parameter changes in chat sessions (#20253).  
4. **Desktop app UX**: Expect Linux support soon and Windows install flexibility (#20442, #20472).  

**Links**: [Issues](https://github.com/ollama/ollama/issues) | [PRs](https://github.com/ollama/ollama/pulls)  

---  
*Stay ahead by monitoring MLX runner and Qwen4 optimizations for latency-sensitive deployments.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM Digest: 2026-12-14  

---

#### **1. Today's Highlights**  
- **Packaging overhaul**: Universal SDK wheels now ship with a standalone native runtime ([#58472](https://github.com/BerriAI/litellm/pull/58472)), simplifying cross-platform deployments and enabling locked-source builds ([#58469](https://github.com/BerriAI/litellm/pull/58469)).  
- **Critical fixes**: Health check failures now degrade gracefully ([#34281](https://github.com/BerriAI/litellm/issues/34281)), and router retry logic has been corrected ([#58434](https://github.com/BerriAI/litellm/issues/58434)).  

---

#### **2. Releases & Breaking Changes**  
- **None** in the last 24h.  

---

#### **3. New Model & Hardware Support**  
- **New provider**: The Grid AI (OpenAI-compatible inference market) added with 17 instrument-specific cost mappings ([#39907](https://github.com/BerriAI/litellm/pull/39907)).  
- **VPC support for Bedrock**: Batch jobs now configurable with subnet/security group IDs ([#58055](https://github.com/BerriAI/litellm/issues/58055)).  

---

#### **4. Performance & Optimization**  
- **Overhead metrics**: `litellm_overhead_latency_metric` now excludes guardrail time, aligning with Prometheus docs ([#57343](https://github.com/BerriAI/litellm/issues/57343)).  
- **Max token caps**: Per-deployment `max_output_tokens_cap` added for self-hosted backends ([#48772](https://github.com/BerriAI/litellm/pull/48772)).  

---

#### **5. Stability & Regressions**  
- **Router issues**: Wildcard deployments with `mode: "responses"` 404 on chat completions ([#35879](https://github.com/BerriAI/litellm/issues/35879)) – *fix pending*.  
- **Auth bypass**: Cache control checks silently fail on exceptions ([#58423](https://github.com/BerriAI/litellm/issues/58423)) – **fixed in [#58540](https://github.com/BerriAI/litellm/pull/58540)**.  
- **Streaming leaks**: Parallel request slots released early for Responses/text completions ([#58454](https://github.com/BerriAI/litellm/issues/58454)) – *fix pending*.  

---

#### **6. What This Means for Application Developers**  
- **Deployment flexibility**: Use universal SDK wheels to simplify cross-platform rollouts ([#58472](https://github.com/BerriAI/litellm/pull/58472)).  
- **Cost control**: Leverage Grid AI or per-deployment token caps to optimize spend ([#39907](https://github.com/BerriAI/litellm/pull/39907), [#48772](https://github.com/BerriAI/litellm/pull/48772)).  
- **Debugging**: Check router logs for misconfigured `responses`-mode models ([#35879](https://github.com/BerriAI/litellm/issues/35879)) and validate cache control hooks ([#58423](https://github.com/BerriAI/litellm/issues/58423)).  

--- 

**Style**: Technical, action-oriented, with embedded GitHub links for context. Prioritized by impact on production reliability (e.g., auth/retry fixes over feature additions).

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth Digest — 2026-12-14  
*Tracking AI infrastructure efficiency for inference, serving, and fine-tuning*  

---

#### **1. Today's Highlights**  
- ROCm performance fixes dominate activity, with specific focus on reducing Qwen4 KV cache quantization overhead (up to [4.8x speedup for cold encodes](https://github.com/unslothai/unsloth/pull/23451)) and optimizing MiniMax-H3-Image reference frame handling ([2.6x faster staging](https://github.com/unslothai/unsloth/pull/23449)).  
- A major UX overhaul for Studio's composer panel ([#23416](https://github.com/unslothai/unsloth/pull/23416)) introduces searchable, sectioned menus with inline descriptions.  
- AMD NPU and iGPU hybrid execution requests gain traction ([#18501](https://github.com/unslothai/unsloth/issues/18501), [#20835](https://github.com/unslothai/unsloth/issues/20835)), signaling demand for broader accelerator support.  

---

#### **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

---

#### **3. New Model & Hardware Support**  
- **MiniMax-H3-Image**: Now correctly leverages matmul optimizations on ROCm ([#23451](https://github.com/unslothai/unsloth/pull/23451)).  
- **AMD RDNA 3.5/4 iGPUs**: Reports of detection failures (`gfx1201`) persist ([#22093](https://github.com/unslothai/unsloth/issues/22093)), though workarounds for Radeon 890M ROCm crashes are emerging ([#20432](https://github.com/unslothai/unsloth/issues/20432)).  

---

#### **4. Performance & Optimization**  
- **Qwen4 ROCm KV Cache**: Retains f16 KV cache below 64K context (vs. q8_0 fallback) to avoid [HIP kernel bottlenecks](https://github.com/unslothai/unsloth/pull/22924) (~30% decode speedup).  
- **Xet Downloads**: Resumes interrupted transfers instead of restarting ([#23478](https://github.com/unslothai/unsloth/pull/23478)), critical for large GGUF models.  
- **MLX Speculative Drafting**: Reduced prompt-cache recomputation by [preserving context windows](https://github.com/unslothai/unsloth/pull/23459).  

---

#### **5. Stability & Regressions**  
- **High Severity**:  
  - **ROCm Crashes**: Persistent `0xC0000374` crashes on Radeon 890M/8060S ([#20432](https://github.com/unslothai/unsloth/issues/20432), [#20480](https://github.com/unslothai/unsloth/issues/20480)); no fixes merged yet.  
  - **Context Loss**: Long chats lose history after model reloads due to KV slot timing ([#9037](https://github.com/unslothai/unsloth/issues/9037)).  
- **Fixed**: Discord login blank pages ([#23208](https://github.com/unslothai/unsloth/issues/23208)) and CPU training halts ([#23287](https://github.com/unslothai/unsloth/issues/23287)).  

---

#### **6. What This Means for Application Developers**  
- **ROCm Users**: Benchmark Qwen4 with f16 KV cache for latency-sensitive workloads; avoid Inkling-2-Mini GGUF on Windows/ROCm ([#20480](https://github.com/unslothai/unsloth/issues/20480)).  
- **Studio Integrators**: Expect composer UX changes ([#23416](https://github.com/unslothai/unsloth/pull/23416)) and plan for upcoming model folder scan timeout configurability ([#23342](https://github.com/unslothai/unsloth/issues/23342)).  
- **Multi-GPU Systems**: Manually select devices in Studio until automatic GPU prioritization improves ([#21383](https://github.com/unslothai/unsloth/issues/21383)).  

---  
*Digest generated from [unslothai/unsloth@2026-12-14](https://github.com/unslothai/unsloth).*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*