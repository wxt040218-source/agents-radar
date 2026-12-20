# AI Infrastructure Digest 2026-12-20

> Generated: 2026-12-20 01:25 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# **AI Infrastructure Cross-Project Report — 2026-12-20**  

## **1. Ecosystem Overview**  
The AI infrastructure landscape remains fragmented, with projects specializing across the stack. **vLLM and SGLang** dominate high-performance serving (especially for MoE and long-context workloads), while **llama.cpp and Ollama** focus on edge/desktop deployment with broad hardware support. **LiteLLM** solidifies its role as the universal API gateway, and **Unsloth** carves a niche in fine-tuning and agent frameworks. AMD GPU support is now table stakes, with MXFP4, BF16, and FP8 optimizations becoming critical for next-gen models like Mistral 5 Nano.  

---

## **2. Activity Comparison**  
| Project    | New Issues (24h) | Active PRs (24h) | Release Status          |  
|------------|------------------|------------------|-------------------------|  
| vLLM       | 3                | 4                | Stable (no breaking changes) |  
| SGLang     | 2                | 5                | Draft RFCs for MoE/NVLink |  
| llama.cpp  | 1                | 3                | Vulkan MoE kernels merged |  
| Ollama     | 2                | 1                | `v0.40.25` (MLX focus)  |  
| LiteLLM    | 4                | 2                | `v1.114.2` (Cosign)     |  
| Unsloth    | 5                | 1                | `v0.1.939-beta` (Muse Glimmer) |  

**Key Insight**: Unsloth and LiteLLM show higher issue churn, reflecting rapid feature adoption and integration pain points.  

---

## **3. Model Support Race**  
| Project    | New Models/Architectures Supported (24h)                     | Leaderboard               |  
|------------|-------------------------------------------------------------|---------------------------|  
| vLLM       | Mistral 5 Nano (95B MoE), Muse Spark Open (Intel XPU)       | 🥇 Broadest vendor coverage |  
| SGLang     | Kimi-K3 SSM (BF16), H3 VAE (zero-copy CUDA)                 | 🥈 Specialized multimodal |  
| llama.cpp  | NemoChonk recurrent, Intel Arc Pro B70 Vulkan               | 🥉 Edge-first            |  
| Unsloth    | Meta Muse Glimmer 1.5 (30B vision), Mistral 5 Nano          | 🚀 Fastest new model onboarding |  

**Trend**: MoE support (MXFP4, fused kernels) is now a battleground, with vLLM and SGLang leading.  

---

## **4. Performance Frontier**  
- **KV Cache**: vLLM’s Rust-based management ([#72875](https://github.com/vllm-project/vllm/issues/72875)) vs. SGLang’s HostShm Allreduce ([#59387](https://github.com/sgl-project/sglang/issues/59387)).  
- **Quantization**: llama.cpp’s Q2_K→Q8_0 MMQ (+12% speedup, [#35103](https://github.com/ggml-org/llama.cpp/pull/35103)) vs. vLLM’s MXFP4 MoE.  
- **Distributed Serving**: SGLang’s NVLink-native SymmEP ([#59592](https://github.com/sgl-project/sglang/issues/59592)) targets GH200/NVLink clusters.  
- **Kernels**: Unsloth’s Triton fallback ([#17726](https://github.com/unslothai/unsloth/pull/17726)) vs. SGLang’s FlashInfer FMHA ([#59780](https://github.com/sgl-project/sglang/pull/59780)).  

**Winner**: SGLang for hyperscale, llama.cpp for edge efficiency.  

---

## **5. Layer Positioning**  
| Layer              | Projects                     | Differentiation                             |  
|--------------------|------------------------------|---------------------------------------------|  
| **Serving Engine** | vLLM, SGLang                 | High-throughput, MoE, multi-GPU            |  
| **Local Runtime**  | llama.cpp, Ollama            | Broad hardware support, quantization       |  
| **Gateway**        | LiteLLM                      | Unified APIs, multi-provider tool calling  |  
| **Fine-Tuning**    | Unsloth                      | Agent frameworks, memory management        |  

**Gap**: No project fully bridges distributed serving and edge deployment seamlessly.  

---

## **6. Trend Signals**  
- **Hardware Wars**: AMD (MI300X/CDNA3) and Intel (Arc Pro B70) are now first-class citizens alongside NVIDIA.  
- **MoE Everywhere**: Mistral 5 Nano’s 95B/7B active architecture demands MXFP4 and expert-dispersion optimizations ([vLLM #73053](https://github.com/vllm-project/vllm/pull/73053)).  
- **Agent Readiness**: Unsloth Claw ([#23523](https://github.com/unslothai/unsloth/pull/23523)) and LiteLLM’s tool-call bugs ([#48145](https://github.com/BerriAI/litellm/issues/48145)) highlight the push for reliable agents.  

**Action Items**:  
- Test KV offload fixes ([vLLM #75905](https://github.com/vllm-project/vllm/pull/75905)) for GH200 clusters.  
- Benchmark Vulkan MoE kernels ([llama.cpp #33745](https://github.com/ggml-org/llama.cpp/pull/33745)) on Intel/AMD.  
- Audit LiteLLM tool-call translations for agent workflows.  

**Style**: Data-driven, concise, and actionable for infrastructure teams.  
**Sources**: GitHub activity as of 2026-12-20.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM Digest — 2026-12-20**  

#### **1. Today's Highlights**  
- **AMD GPU Optimization**: Performance work for `Qwen3.8-Flash-Next` on MI355X (`gfx950`) advances with MXFP4 MoE and QuerySparse Attention optimizations ([#59575](https://github.com/vllm-project/vllm/issues/59575)).  
- **KV Offload Stability**: Critical fixes address FS-tier file sizing mismatches across hosts (e.g., GH200 64KiB vs. standard 4KiB pages) and P2P validation gaps ([#75711](https://github.com/vllm-project/vllm/issues/75711), [#75820](https://github.com/vllm-project/vllm/pull/75820)).  
- **Frontend Efficiency**: Rust-based KV cache management gains traction, with proposals to replace Python components for long-context workloads ([#72875](https://github.com/vllm-project/vllm/issues/72875)).  

#### **2. Releases & Breaking Changes**  
*None in the last 24h.*  

#### **3. New Model & Hardware Support**  
- **Mistral 5 Nano (ROCm)**: Initial support for `mistralai/NemoChonk-Nano-95B-A7B-Preview` (MXFP4 experts) on AMD CDNA3 (`gfx942`: MI300X/MI325X) ([#75802](https://github.com/vllm-project/vllm/issues/75802)).  
- **Intel XPU**: Muse Spark Open model support added for Intel Arc Pro B70 ([#75504](https://github.com/vllm-project/vllm/pull/75504)).  

#### **4. Performance & Optimization**  
- **DeepSeek-V4.1**: Proposal to skip non-candidate blocks in MXFP4 indexer prefill (A800 benchmarked at ~2.9x speedup) ([#75124](https://github.com/vllm-project/vllm/issues/75124)).  
- **DSpark**: Top-k Markov walk kernel fusion reduces per-step overhead by consolidating ~100 small kernels ([#64033](https://github.com/vllm-project/vllm/pull/64033)).  
- **EP Expert Dispersion**: Zero-calibration covariance-based placement for MoE models improves load-time balancing ([#73053](https://github.com/vllm-project/vllm/pull/73053)).  

#### **5. Stability & Regressions**  
- **Severe**:  
  - **FS-tier Corruption**: Files written on 4KiB-page hosts fail to load on 64KiB-page systems (GH200/GB200) — fixed in [#75905](https://github.com/vllm-project/vllm/pull/75905).  
  - **Thai Text Corruption**: `Qwen3.8-Flash-Next` outputs malformed Thai under vLLM but not llama.cpp ([#54739](https://github.com/vllm-project/vllm/issues/54739)).  
- **Moderate**:  
  - **Intel XPU Checkpoint Hang**: Memory faults during shard loading on Arc Pro B70 ([#61300](https://github.com/vllm-project/vllm/issues/61300)).  
  - **FP8 LoRA Kernel Corruption**: Hardcoded `float8e4nv` casts break `float8_e5m2` support ([#75787](https://github.com/vllm-project/vllm/issues/75787)).  

#### **6. What This Means for Application Developers**  
- **Upgrade Advisory**: Deploy [#75905](https://github.com/vllm-project/vllm/pull/75905) to avoid KV offload crashes in mixed-page-size environments (e.g., GH200 clusters).  
- **Model Selection**: Mistral 5 Nano (95B/7B active) is now viable on AMD MI300X with MXFP4 quantization.  
- **Perf Tuning**: Enable `initial_placement="covariance"` for MoE workloads to reduce expert contention during scaling.  

---  
*Digest produced from GitHub data as of 2026-12-20. For real-time updates, monitor the [vLLM repository](https://github.com/vllm-project/vllm).*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

### **SGLang Digest: 2026-12-20**  

---

#### **1. Today's Highlights**  
- **Diffusion & Video Optimizations**: Significant improvements in multimodal pipelines, including zero-copy CUDA tile assembly for H3 VAE ([#59782](https://github.com/sgl-project/sglang/pull/59782)) and FlashInfer FMHA support for SM100 (Blackwell) ([#59780](https://github.com/sgl-project/sglang/pull/59780)).  
- **MoE & Expert Parallelism**: Draft RFCs for NVLink-native SymmEP All-to-All ([#59592](https://github.com/sgl-project/sglang/issues/59592)) and declarative MoE execution planning ([#59591](https://github.com/sgl-project/sglang/issues/59591)) aim to simplify large-scale MoE deployment.  
- **CI Stability**: Persistent flaky test tracking remains a top issue, with 500+ comments on NVIDIA PR babysitting workflows ([#42752](https://github.com/sgl-project/sglang/issues/42752)).  

#### **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

#### **3. New Model & Hardware Support**  
- **AMD RDNA3/4**: ROCm support progress for gfx1100/gfx1201, including CI plans ([#46900](https://github.com/sgl-project/sglang/issues/46900)) and FlyDSL kernel optimizations for MI300X ([#59788](https://github.com/sgl-project/sglang/pull/59788)).  
- **FlashInfer BF16**: Enabled for Kimi-K3 SSM states on SM100/103 ([#49454](https://github.com/sgl-project/sglang/issues/49454)).  

#### **4. Performance & Optimization**  
- **Blackwell Routing**: B200-optimized hybrid attention routing with Ulysses pipelining (~5–8% speedup vs. cuDNN SDPA) ([#59781](https://github.com/sgl-project/sglang/pull/59781)).  
- **HostShm Allreduce**: Proposal for PCIe multi-GPU fallback to mitigate non-XGMI bottlenecks ([#59387](https://github.com/sgl-project/sglang/issues/59387)).  
- **Dense DWDP**: Block-FP8 and DeepSeek MLA/shared expert support landed ([#59401](https://github.com/sgl-project/sglang/pull/59401)).  

#### **5. Stability & Regressions**  
- **Critical**: FlashInfer auto-selection crashes on `head_dim=32` models (e.g., BGE-small) ([#59541](https://github.com/sgl-project/sglang/issues/59541)).  
- **High**: Hybrid-SWA KV pool sizing OOMs with `--dcp-size` ([#59670](https://github.com/sgl-project/sglang/issues/59670)).  
- **Fixed**: Deadlock in `fastokens` tokenizer backend during multimodal requests ([#45310](https://github.com/sgl-project/sglang/issues/45310)).  

#### **6. What This Means for Application Developers**  
- **Video/Image Pipelines**: Expect lower latency and memory usage in diffusion workloads (e.g., H3 VAE). Test with `--mm-feature-shm-budget-mb` to manage shared memory ([#58572](https://github.com/sgl-project/sglang/pull/58572)).  
- **Blackwell Users**: Leverage new `cute-dsl` FMHA and Ulysses optimizations for dense attention models ([#59780](https://github.com/sgl-project/sglang/pull/59780)).  
- **Tool Calling**: Verify strict schema validation behavior, especially with `qwen3_coder` and partial tool failures ([#45224](https://github.com/sgl-project/sglang/issues/45224), [#45225](https://github.com/sgl-project/sglang/issues/45225)).  

---  
*Digest powered by [sgl-project/sglang](https://github.com/sgl-project/sglang).*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

## **llama.cpp Digest - 2026-12-20**  

### **1. Today's Highlights**  
- **CUDA optimizations** landed for **Q2_K MMQ re-quantization** ([#35103](https://github.com/ggml-org/llama.cpp/pull/35103)) and **flash attention Turing+ kernels** ([#33995](https://github.com/ggml-org/llama.cpp/pull/33995)).  
- **Vulkan MoE support** expanded with **fused expert kernels** ([#33745](https://github.com/ggml-org/llama.cpp/pull/33745)) and **BF16 matmul support** ([#34878](https://github.com/ggml-org/llama.cpp/pull/34878)).  
- **Speculative decoding divergence** confirmed as a quantization-dependent issue ([#25618](https://github.com/ggml-org/llama.cpp/issues/25618)), with ongoing triage.  

### **2. Releases & Breaking Changes** *(None today)*  

### **3. New Model & Hardware Support**  
- **NemoChonk recurrent rollback** enabled for hybrid models ([#35206](https://github.com/ggml-org/llama.cpp/pull/35206)).  
- **Intel Arc Pro B70 (Linux ANV)** Vulkan optimizations in progress for flash attention ([#35083](https://github.com/ggml-org/llama.cpp/pull/35083)).  
- **Adreno 830 (Android)** fixes for Q4_K matvec pipelines ([#34728](https://github.com/ggml-org/llama.cpp/pull/34728)).  

### **4. Performance & Optimization**  
- **MMQ kernel tuning**:  
  - **Q2_K → Q8_0 re-quant** on load for **12% faster MMQ MMA** on CUDA ([#35103](https://github.com/ggml-org/llama.cpp/pull/35103)).  
  - **Mali-G715 INT8 dot-product** path restored ([#34771](https://github.com/ggml-org/llama.cpp/pull/34771)).  
- **Vulkan MoE** decode now **2.1x faster** with fused gate+up/down kernels ([#33745](https://github.com/ggml-org/llama.cpp/pull/33745)).  
- **Attention mask fill** CPU overhead reduced by **7 ms/batch** ([#35270](https://github.com/ggml-org/llama.cpp/pull/35270)).  

### **5. Stability & Regressions**  
- **Severe**:  
  - **SYCL memory overflow** with `--fit` flag ([#27595](https://github.com/ggml-org/llama.cpp/issues/27595)). *Fix pending.*  
  - **Vulkan coopmat2 crashes** on RTX 5090 with f32 accumulators ([#35147](https://github.com/ggml-org/llama.cpp/pull/35147)). *Mitigated in PR.*  
- **Notable**:  
  - **Hybrid model checkpoint invalidation** ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055)).  
  - **AMD RDNA1 prefill regression** in Vulkan ([#34753](https://github.com/ggml-org/llama.cpp/issues/34753)).  

### **6. What This Means for Application Developers**  
- **MoE workloads**: Leverage **Vulkan fused kernels** for **2x decode speed** (test with `--vulkan-moe-fused`).  
- **Speculative decoding**: Validate outputs against **BF16 baselines** to avoid quantization drift ([#25618](https://github.com/ggml-org/llama.cpp/issues/25618)).  
- **Router scalability**: Watch for **idle worker termination** feature ([#25570](https://github.com/ggml-org/llama.cpp/issues/25570)) to optimize resource usage.  

**For infrastructure teams**: Prioritize testing Vulkan MoE kernels and SYCL `--fit` corner cases. Benchmark **Q2_K MMQ** gains on Turing+ GPUs.  

---  
*Structured by [llama.app](https://llama.app) | [Attestations](https://github.com/ggml-org/llama.cpp/attestations/83942362)*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### **Ollama Digest – 2026-12-20**  

---

#### **1. Today’s Highlights**  
- **MLX Backend Expansion**: New [NemoChonk (Mistral 5) quantized support](https://github.com/ollama/ollama/pull/20649) lands in `v0.40.25`, adding high-throughput inference for Apple Silicon.  
- **Memory Leak Bug**: Critical regression in Qwen3.8’s MLX runner ([#19891](https://github.com/ollama/ollama/issues/19891)) causes unbounded memory growth (~0.6 GiB per prompt), impacting Mac Studio users.  
/  
- **AMD ROCm Stability**: Segfaults in `gemma4:31b` on Radeon 890M ([#20691](https://github.com/ollama/ollama/issues/20691)) and memory budgeting questions ([#20435](https://github.com/ollama/ollama/issues/20435)) highlight gaps in APU support.  

---

#### **2. Releases & Breaking Changes**  
- **`v0.40.25`**:  
  - Adds draft block verification for MLX runners ([#20590](https://github.com/ollama/ollama/pull/20590)).  
  - Skips browser launch in CLI mode (partial fix for Windows issues).  

---

#### **3. New Model & Hardware Support**  
- **Models**:  
  - `NemoChonk-Mistral5` (quantized trunk import) now supported via MLX ([#20649](https://github.com/ollama/ollama/pull/20649)).  
- **Hardware**:  
  - AMD APU memory management under scrutiny ([#20435](https://github.com/ollama/ollama/issues/20435)).  

---

#### **4. Performance & Optimization**  
- **Cold Load Regression**: DGX Spark users report ~2x slower loads (`20s → 50s`) for 81 GB MoE models in `v0.40.21` ([#20219](https://github.com/ollama/ollama/issues/20219)).  
- **Prefix-Cache Reuse**: Experimental Linux-only `OLLAMA_PREFILL_CACHE=1` reuses system prompts across reloads ([#17953](https://github.com/ollama/ollama/pull/17953)).  

---

#### **5. Stability & Regressions**  
- **Critical**:  
  - MLX memory leak in `qwen3.8-flash-next` ([#19891](https://github.com/ollama/ollama/issues/19891)) – no fix yet.  
  - `gemma4:31b` segfaults on ROCm ([#20691](https://github.com/ollama/ollama/issues/20691)).  
- **High**:  
  - Windows hangs with `OLLAMA_HOST` set ([#13377](https://github.com/ollama/ollama/issues/13377)).  
- **Moderate**:  
  - Qwen3.8:27b-MLX incompatible with 24GB MacBooks post-update ([#20669](https://github.com/ollama/ollama/issues/20669)).  

---

#### **6. What This Means for Application Developers**  
- **Avoid `v0.40.21`** for large MoE models (use `v0.40.19` or later).  
- **MLX Users**: Monitor memory growth in long-lived sessions; opt for stateless workflows where possible.  
- **AMD Workarounds**: Test `gemma4` workloads on CUDA/NVIDIA until ROCm fixes land.  
- **New Tooling**: Integrations like [Ergo](https://github.com/ollama/ollama/pull/20697) and [Tingo](https://github.com/ollama/ollama/pull/20687) expand local-first AI use cases.  

--- 

**🔍 For detailed tracking:**  
- [Ollama GitHub](https://github.com/ollama/ollama) | [Open Issues](https://github.com/ollama/ollama/issues) | [PRs](https://github.com/ollama/ollama/pulls)

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM Digest - 2026-12-20  
*Structured for AI infrastructure engineers*  

---

#### **Today's Highlights**  
- Critical **LLM translation bugs** dominate discussions, including silent drops of tool flags (`strict`, `is_error`) during provider conversions ([#48145](https://github.com/BerriAI/litellm/issues/48145), [#44979](https://github.com/BerriAI/litellm/issues/44979)).  
- Cloud **agent discovery** features see major UI and proxy-side progress, enabling centralized management of multi-provider agents ([PR #59109](https://github.com/BerriAI/litellm/pull/59109), [#59108](https://github.com/BerriAI/litellm/pull/59108)).  

---

#### **Releases & Breaking Changes**  
- **v1.114.2**: Verify with Cosign ([instructions](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)).  
  - No breaking changes; fixes include patched rate-limiting for Vertex AI (linked to [#59922](https://github.com/BerriAI/litellm/issues/59922)).  

---

#### **New Model & Hardware Support**  
- **Maple Proxy**: Request for first-class support as an OpenAI-compatible provider ([#58962](https://github.com/BerriAI/litellm/issues/58962)), targeting enclave-attested models like `maple/gpt-oss-120b`.  
- **Gemma 4.31b-IT**: Bug reported for `reasoning_effort` passthrough to Gemini API ([#44814](https://github.com/BerriAI/litellm/issues/44814)).  

---

#### **Performance & Optimization**  
- **Router startup**: Fixed O(n²) slowdown in deployment registration by optimizing case-insensitive model cost lookups ([#59778](https://github.com/BerriAI/litellm/issues/59778), fixed in [PR #59778](https://github.com/BerriAI/litellm/pull/59778)).  
- **Embedding pre-checks**: Need improved token limit handling for per-input and aggregate batch validation ([#35627](https://github.com/BerriAI/litellm/issues/35627)).  

---

#### **Stability & Regressions**  
- **Critical**:  
  - Tools silently dropped for JSON-defined OpenAI-like providers ([#48145](https://github.com/BerriAI/litellm/issues/48145)) – impacts reliability of agent workflows.  
  - Proxy `/model/new` drops pricing info despite 200 response, leading to $0 billing ([#58561](https://github.com/BerriAI/litellm/issues/58561)).  
- **High**:  
  - Context eviction during health probes for long sessions ([#49930](https://github.com/BerriAI/litellm/issues/49930)).  
  - Bedrock Converse duplicates tool IDs in interleaved streams ([#59820](https://github.com/BerriAI/litellm/issues/59820), fixed).  

---

#### **What This Means for Application Developers**  
- **Check tool integrity**: If using multi-provider tool calls, audit translations for lost flags (`strict`, `is_error`).  
- **Monitor proxy deployments**: Ensure model pricing is explicitly set in `config.yaml`, not `model_info` ([#58561](https://github.com/BerriAI/litellm/issues/58561)).  
- **Upgrade routers**: Deploy [startup optimization](https://github.com/BerriAI/litellm/pull/59778) to reduce cold latency in large deployments.  

---  
*Digest generated from [LiteLLM GitHub](https://github.com/BerriAI/litellm) activity as of 2026-12-20.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# **Unsloth Digest - 2026-12-20**  

## **1. Today's Highlights**  
- Unsloth introduces support for **Meta Muse Glimmer 1.5**—a 30B vision model with a 1M+ token context window—allowing local execution for AI agents and coding tasks ([#24469](https://github.com/unslothai/unsloth/issues/24469)).  
- **Mistral 5 Nano (6.7B active params)** integration now available, optimizing **95B MoE inference** efficiency ([#24343](https://github.com/unslothai/unsloth/issues/24343)).  
- **Unsloth Claw** PR marks progress toward an always-on personal agent framework with scheduled jobs and memory management ([#23523](https://github.com/unslothai/unsloth/pull/23523)).  

## **2. Releases & Breaking Changes**  
- **v0.1.939-beta**: Adds Muse Glimmer 1.5 and Mistral Nano support. Note:  
  - ROCm runtime now preferred on Linux Strix Halo (gfx1151) over Vulkan due to performance gains ([#24612](https://github.com/unslothai/unsloth/pull/24612)).  
  - Windows AMD users report VRAM allocation issues with Auto context sizing—manual tuning recommended ([#23525](https://github.com/unslothai/unsloth/issues/23525)).  

## **3. New Model & Hardware Support**  
- **Models**:  
  - **Meta Muse Glimmer 1.5 (30B)** ([Docs](https://unsloth.ai/docs/models/muse-glimmer)) & **Mistral 5 Nano (95B MoE, 6.7B active)** ([#24343](https://github.com/unslothai/unsloth/issues/24343)).  
- **Hardware**:  
  - **Apple Silicon**: Partial decode attention fallback to CPU observed on Metal since `llama.cpp b12966` ([#24213](https://github.com/unslothai/unsloth/issues/24213)).  
  - **AMD RDNA4 (gfx1201)**: Hangs with Qwen4-35B-A3B GGUF; Strix Halo (gfx1151) stable ([#21520](https://github.com/unslothai/unsloth/issues/21520)).  

## **4. Performance & Optimization**  
- **Throughput Drops**: Multiple reports of **~2.5x speed regressions** post-update (e.g., 70→20 t/s on RTX3060, 49→18 t/s on RX 6800 XT) ([#22937](https://github.com/unslothai/unsloth/issues/22937), [#22854](https://github.com/unslothai/unsloth/issues/22854)).  
- **VRAM Allocation**: Windows AMD GPUs misreport available memory, leading to suboptimal context sizing ([#24172](https://github.com/unslothai/unsloth/issues/24172)).  
- **Optimizations**:  
  - INT8 attention now falls back to Triton if CUDA kernel fails ([#17726](https://github.com/unslothai/unsloth/pull/17726)).  
  - MLX runtime requested for `qwen4_moe` on macOS ([#21543](https://github.com/unslothai/unsloth/issues/21543)).  

## **5. Stability & Regressions**  
- **Critical**:  
  - **AMD GPUs**: Qwen4 GGUF hangs Radeon AI PRO R9700 ([#21520](https://github.com/unslothai/unsloth/issues/21520)); fix under investigation.  
  - **Windows**: MXC installer crashes with Unicode errors on non-ASCII paths ([#24514](https://github.com/unslothai/unsloth/issues/24514)).  
- **High**:  
  - **CPU Fallbacks**: Vision tasks on Intel Arc B70 default to CPU due to VRAM warnings ([#24171](https://github.com/unslothai/unsloth/issues/24171)).  
- **Fixed**:  
  - ROCm context sizing now correctly prioritizes GPU RAM over host RAM ([#23525](https://github.com/unslothai/unsloth/issues/23525)).  

## **6. What This Means for Application Developers**  
- **Adopt Muse Glimmer for long-context vision tasks**, but validate throughput on target hardware due to reported regressions.  
- **AMD users**: Manually lock expert layers in RAM or downgrade for stable Qwen4 performance ([#24172](https://github.com/unslothai/unsloth/issues/24172)).  
- **Monitor Unsloth Claw PR** ([#23523](https://github.com/unslothai/unsloth/pull/23523)) for upcoming agent scheduling and memory APIs.  
- **Avoid `{{$time}}` in system prompts**—triggers full reprocessing per message ([#21521](https://github.com/unslothai/unsloth/issues/21521)).  

---  
**Format**: Concise, issue/PR-linked, actionable for infra teams.  
**Feedback?** Reply with specific queries for deeper dives.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*