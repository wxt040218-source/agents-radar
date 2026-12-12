# AI Infrastructure Digest 2026-12-12

> Generated: 2026-12-12 11:58 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

### **Cross-Project AI Infrastructure Report (2026-12-12)**  
*For Infrastructure Engineers & Technical Decision-Makers*  

---

#### **1. Ecosystem Overview**  
The AI infrastructure landscape is rapidly diversifying, with **vLLM and SGLang** leading high-scale serving (e.g., GrpcLlm gateways, PD disaggregation), while **llama.cpp and Ollama** focus on edge/MLX optimizations. **LiteLLM** dominates provider abstraction, and **Unsloth** captures the fine-tuning niche with GGUF training. Critical themes include hardware-specific kernels (e.g., SM120, Ryzen AI), deterministic decoding bugs, and cost-aware routing.  

---

#### **2. Activity Comparison**  
| **Project**  | **Critical Issues**                          | **PRs Merged (24h)** | **Release Status**         |  
|--------------|---------------------------------------------|----------------------|----------------------------|  
| **vLLM**     | 2 (Qwen3.8, NIXL segfault)                  | 5                    | Stable, no recent releases |  
| **SGLang**   | 3 (PD+Mamba corruption, auth bypass)        | 4                    | No releases                |  
| **llama.cpp**| 2 (CUDA mem access, Vulkan hangs)           | 6                    | No releases                |  
| **Ollama**   | 2 (MLX concurrency, device indexing)        | 3                    | No releases                |  
| **LiteLLM**  | 2 (Azure routing leak, MCP drift)           | 7                    | v1.114.0-rc.3 (pre-release)|  
| **Unsloth**  | 1 (AMD 49→18 t/s regression)                | 4                    | v0.1.934-beta              |  

---

#### **3. Model Support Race**  
- **vLLM**: GLM-5.3-Flash (HiSparse), Qwen3.8-Flash-Next (buggy), SM120 MoE consolidation.  
- **SGLang**: Qwen4-35B-A3B-FP8 (block-FP8), Kimi-K3.1 (MXFP4 KV compression).  
- **llama.cpp**: PTQ1.0 ternary weights (1.75b), IBM zDNN MMAP.  
- **Ollama**: Inkling2 Small (48-layer), Qwen4-NVFP4 (limited by Mac VRAM).  
- **Unsloth**: Qwen4-35B-A3B GGUF training (T4-friendly).  
**Leader**: *SGLang* for cutting-edge MoE/FP8 support; *vLLM* for breadth.  

---

#### **4. Performance Frontier**  
| **Project**  | **Key Optimizations**                                      | **Tradeoffs**                          |  
|--------------|-----------------------------------------------------------|----------------------------------------|  
| **vLLM**     | FlashInfer kernels (Kimi-K3.1), GPU-resize RFCs           | Qwen3.8 determinism bugs               |  
| **SGLang**   | PCIe TP2 peer partials (45 GB/s), MXFP4 KV compression    | Hybrid GDN silent corruption           |  
| **llama.cpp**| AVX512-VNNI (+19% IQ2_XXS), sparse KV offloading          | AMD RDNA flash attention instability   |  
| **Ollama**   | Metal kernel fusion (Qwen4), unified KV cache             | 40% decode drop with non-contiguous KV |  
| **Unsloth**  | 1.4x Qwen4 GGUF training, FP8 MoE (sm80/86)               | AMD ROCm regressions                   |  

---

#### **5. Layer Positioning**  
| **Layer**               | **Projects**                     | **Differentiators**                          |  
|-------------------------|----------------------------------|----------------------------------------------|  
| **Serving Engine**      | vLLM, SGLang                     | Batch invariance, PD disaggregation          |  
| **Local Runtime**       | llama.cpp, Ollama                | CPU/GPU hybrid, MLX optimizations            |  
| **Gateway/Abstraction** | LiteLLM                          | Multi-provider routing, cost tracking        |  
| **Training/Fine-Tuning**| Unsloth                          | GGUF training, FP8 LoRA                      |  

---

#### **6. Trend Signals**  
- **Hardware Fragmentation**: SM120 (RTX 5090), Ryzen AI Halo, and IBM zDNN demand per-project tuning.  
- **Determinism Gaps**: Qwen3.8/vLLM issues highlight risks for agentic workflows.  
- **Cost-Aware Serving**: LiteLLM’s unbilled OpenRouter tokens and Redis overages signal billing maturity gaps.  
- **Edge Shift**: Ollama’s Metal kernels and llama.cpp’s ternary weights push viable edge inference.  

**Actionable Insights**:  
1. **Avoid Qwen3.8-Flash-Next** for deterministic flows until [#54521](https://github.com/vllm-project/vllm/issues/54521) resolves.  
2. **Benchmark SGLang PD disaggregation** for MoE workloads but disable EAGLE drafts ([#57460](https://github.com/sgl-project/sglang/issues/57460)).  
3. **Audit LiteLLM budgets** with Redis coordination gaps ([#42653](https://github.com/BerriAI/litellm/issues/42653)).  

---  
**Style**: Data-driven, concise, and anchored to specific issues/optimizations. Targets deployability tradeoffs.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### vLLM Digest (2026-12-12)  

#### **Today's Highlights**  
- A critical **batch-invariance bug** affecting Qwen3.8-Flash-Next’s deterministic decoding ([#54521](https://github.com/vllm-project/vllm/issues/54521)) and a **segmentation fault** in NIXL KV offloading after prefill restarts ([#49238](https://github.com/vllm-project/vllm/issues/49238)) dominated discussion.  
- The **GrpcLlm** gateway feature ([#71356](https://github.com/vllm-project/vllm/issues/71356)) progressed with proposals for stateless frontend deployment, while **image pre-processing** optimization advanced with GPU-resize RFCs ([#71462](https://github.com/vllm-project/vllm/issues/71462)).  

#### **Releases & Breaking Changes**  
*No new releases in the last 24h.*  

#### **New Model & Hardware Support**  
- **SM120 (RTX 5090/PRO 6000)**: Fragmented MoE backend paths are under consolidation ([#71480](https://github.com/vllm-project/vllm/issues/71480)).  
- **GLM-5.3-Flash** with HiSparse: Reports of **prefix-cache hit losses** due to partial offloading ([#72828](https://github.com/vllm-project/vllm/issues/72828)).  
- **AMD Ryzen AI Halo**: CI integration requested ([#66915](https://github.com/vllm-project/vllm/issues/66915)).  

#### **Performance & Optimization**  
- **Batch-invariant throughput**: FlashInfer’s kernels now support Kimi-K3.1 ([#70948](https://github.com/vllm-project/vllm/issues/70948)), though with throughput tradeoffs.  
- **Speculative decoding**: Draft-temperature scales can now be read from drafter configs ([#73762](https://github.com/vllm-project/vllm/pull/73762)), reducing deployment friction.  
- **Activation sparsity**: Proposed for MoE FFNs on ReLU² models ([#73735](https://github.com/vllm-project/vllm/pull/73735)).  

#### **Stability & Regressions**  
- **Critical**:  
  - Non-deterministic Qwen3.8 decoding near `indexer_budget` ([#54521](https://github.com/vllm-project/vllm/issues/54521)) – no fix yet.  
  - NIXL segfaults during decode after prefill pod restarts ([#49238](https://github.com/vllm-project/vllm/issues/49238)) – under investigation.  
- **High**:  
  - Hybrid-model prefix caching drops to 0% with Mamba checkpoints ([#45238](https://github.com/vllm-project/vllm/issues/45238)).  
- **Fixed**:  
  - Frontend LoRA locks now released when unused ([#73837](https://github.com/vllm-project/vllm/pull/73837)).  

#### **What This Means for Application Developers**  
- **Agentic workloads**: Review **GLM-5.x** deployments for unintended "thinking phase" token budgets ([#48201](https://github.com/vllm-project/vllm/issues/48201)).  
- **Multimodal apps**: GPU-resize RFCs ([#71462](https://github.com/vllm-project/vllm/issues/71462)) may soon reduce CPU bottlenecks for large images.  
- **Determinism**: Avoid `Qwen3.8-Flash-Next` with `temperature=0` for critical deterministic flows until [#54521](https://github.com/vllm-project/vllm/issues/54521) is resolved.  

*For real-time updates, monitor the [vLLM GitHub](https://github.com/vllm-project/vllm).*  

---  
*Style: Infrastructure-focused, minimal fluff, with direct GitHub links for drill-down.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest: 2026-12-12

## 1. Today's Highlights  
- The team is advancing **Prefill-Decode (PD) Disaggregation** ([#43699](https://github.com/sgl-project/sglang/issues/43699)) with near-universal model and parallelism support, now targeting tighter integration with speculative decoding workflows.  
- **Physical AI** serving is being unified across diffusion models, robotics policies, and world models ([#53203](https://github.com/sgl-project/sglang/issues/53203)), aiming for shared session management.  
- High-severity bugs in **hybrid GDN models** (Mamba + MoE) surfaced today, including silent output corruption with PD disaggregation + EAGLE speculative decoding ([#57460](https://github.com/sgl-project/sglang/issues/57460)).

## 2. Releases & Breaking Changes  
*None in the last 24 hours.*

## 3. New Model & Hardware Support  
- **AMD MXFP4 MLA** ([#54178](https://github.com/sgl-project/sglang/pull/54178)): Latent KV encoder support for MI350X/MI355X reduces KV storage by ~39% for models like Kimi-K3.1.  
- **RTX PRO 6000 (SM120)** block-FP8 MoE kernels ([#57498](https://github.com/sgl-project/sglang/pull/57498)): Tuned Triton configs added for Qwen4-35B-A3B-FP8.  

## 4. Performance & Optimization  
- **Logits unification** ([#56903](https://github.com/sgl-project/sglang/pull/56903)): Replaces ad-hoc per-worker logic with a formal `LogitsLayout` contract.  
- **Hopper vision attention** ([#55584](https://github.com/sgl-project/sglang/pull/55584)): Qwen-VL layers now use SRT’s `fa3` backend, improving prefill throughput by 1.5–1.8x.  
- **PCIe TP2 peer partials** ([#55589](https://github.com/sgl-project/sglang/pull/55589)): Copy-engine push mode avoids SM stalls, achieving 45 GB/s without NVLink.  

## 5. Stability & Regressions  
- **Critical**:  
  - **Mori PD transfer backend** allows unauthenticated control messages ([#57486](https://github.com/sgl-project/sglang/issues/57486)).  
- **High**:  
  - **Hybrid GDN silent corruption** ([#57460](https://github.com/sgl-project/sglang/issues/57460)) in PD + EAGLE speculative decoding workflows.  
  - **Qwen3.6-35B-A3B crashes** under DP attention + expert parallelism ([#56751](https://github.com/sgl-project/sglang/issues/56751)).  
- **Medium**:  
  - **KV pool offsets** overflow in >2 GiB per-layer pools ([#57331](https://github.com/sgl-project/sglang/pull/57331), fix merged).  

## 6. What This Means for Application Developers  
- **Benchmarking reliability**: Queue times under open-loop load are now tracked separately ([#57335](https://github.com/sgl-project/sglang/pull/57335))—update SLA thresholds accordingly.  
- **Diffusion cold starts**: Expect upcoming sub-20s init times ([#51383](https://github.com/sgl-project/sglang/issues/51383)) for models like MiniMax-H3.  
- **Action required**: Disable PD + EAGLE speculative decoding for hybrid Mamba models until [#57460](https://github.com/sgl-project/sglang/issues/57460) is resolved.  

*For real-time updates, join the Slack community at [sglang.io/slack](https://slack.sglang.io).*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **llama.cpp Digest (2026-12-12)**  
*— AI Infrastructure Spotlight*  

---

#### **1. Today's Highlights**  
- **Multi-GPU draft model performance** regressions under investigation, with fixes proposed for speculative decode (#27428, #33774).  
- **Vulkan and SYCL backends** see critical fixes for AMD RDNA-based flash attention (#28507) and Intel Arc BF16 support (#34476).  
- **Disk cache and prompt hashing** implementations mature (#32303, #34449), reducing redundant computations in server deployments.  

---

#### **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

---

#### **3. New Model & Hardware Support**  
- **IBM zDNN**: MMAP support added to reduce memory overhead ([#34478](https://github.com/ggml-org/llama.cpp/pull/34478)).  
- **PTQ1.0 quantization**: Ternary weights (1.75 bits/weight) now supported for hybrid CPU/GPU inference ([#29672](https://github.com/ggml-org/llama.cpp/pull/29672)).  
- **Vulkan BF16**: Depthwise 2D convolution (`GGML_OP_CONV_2D_DW`) gains BF16 support ([#34476](https://github.com/ggml-org/llama.cpp/pull/34476)).  

---

#### **4. Performance & Optimization**  
- **Speculative Decode**: Zero-copy host-mapped sparse KV offloading reduces VRAM pressure ([#33774](https://github.com/ggml-org/llama.cpp/pull/33774)).  
- **AVX512-VNNI**: Tiled microkernel optimizations yield **+19% throughput** for IQ2_XXS on MSVC ([#34472](https://github.com/ggml-org/llama.cpp/pull/34472)).  
- **AMD RDNA Flash Attention**: Shared memory staging enabled for scalar path, improving prefill speed ([#28507](https://github.com/ggml-org/llama.cpp/pull/28507)).  

---

#### **5. Stability & Regressions**  
- **Critical**:  
  - CUDA illegal memory access in Qwen4-35B-A3B with `-fa on` ([#33871](https://github.com/ggml-org/llama.cpp/issues/33871)).  
  - Vulkan GPU hangs on Intel Gen9.5 iGPUs with q8_0 KV cache ([#29054](https://github.com/ggml-org/llama.cpp/issues/29054)).  
- **High**:  
  - Multi-GPU draft-MTP halves prompt processing speed ([#27428](https://github.com/ggml-org/llama.cpp/issues/27428)).  
  - SYCL crashes on Intel Arc with MoE models ([#34214](https://github.com/ggml-org/llama.cpp/issues/34214)) – fix pending.  

---

#### **6. What This Means for Application Developers**  
- **Optimize VRAM usage**: Leverage `--kv-offload-sparse` for MoE or long-context workloads ([#33774](https://github.com/ggml-org/llama.cpp/pull/33774)).  
- **Monitor for Vulkan regressions**: Test AMD/Intel iGPU deployments thoroughly after updates ([#34033](https://github.com/ggml-org/llama.cpp/issues/34033)).  
- **Adopt disk caching**: Use `--disk-cache` to reduce redundant prompt processing in multi-tenant setups ([#32303](https://github.com/ggml-org/llama.cpp/pull/32303)).  

---  
*For detailed discussions, follow the linked GitHub threads.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Technical Digest: 2026-12-12  

## **Today's Highlights**  
- Qwen4 performance optimizations dominate MLX runner PRs ([#20340](https://github.com/ollama/ollama/pull/20340), [#20342](https://github.com/ollama/ollama/pull/20342)), improving routed-expert Metal kernels and sparse attention fusion for Apple Silicon.  
- Critical device-indexing bug reports surface in CUDA/ROCm discovery logic ([#18772](https://github.com/ollama/ollama/issues/18772)), with a fix PR ready ([#18773](https://github.com/ollama/ollama/pull/18773)).  
- Concurrency-related stability issues emerge for Qwen4-35B on MLX ([#20402](https://github.com/ollama/ollama/issues/20402)) and KV cache fragmentation ([#20398](https://github.com/ollama/ollama/issues/20398)).  

## **Releases & Breaking Changes**  
*[No releases in the last 24h]*  

## **New Model & Hardware Support**  
- **Inkling2 Small** support added ([#20371](https://github.com/ollama/ollama/pull/20371)) – 48-layer variant without the loop architecture.  
- **Qwen4-NVFP4 PLE tables** loading blocked on 32GB Macs due to host-memory accounting ([#20177](https://github.com/ollama/ollama/issues/20177)).  

## **Performance & Optimization**  
- MLX runner sees **40%+ decode throughput drop** with non-contiguous KV cache slots; unified cache flag recommended for `OLLAMA_NUM_PARALLEL>1` ([#20398](https://github.com/ollama/ollama/issues/20398)).  
- Metal kernel fusion for Qwen4:  
  - Single-launch expert routing and MXFP8 projections ([#20339](https://github.com/ollama/ollama/pull/20339)).  
  - Sparse attention optimizations via QSA fused kernels ([#20342](https://github.com/ollama/ollama/pull/20342)).  
- iGPU memory accounting fixed for discrete GPUs with firmware carve-outs ([#19670](https://github.com/ollama/ollama/pull/19670)).  

## **Stability & Regressions**  
- **Severe**: Device indexing mismatch for filtered pseudo-devices (e.g., BLAS) corrupts CUDA/ROCm metadata ([#18772](https://github.com/ollama/ollama/issues/18772)) – fix in review ([#18773](https://github.com/ollama/ollama/pull/18773)).  
- **High**: Qwen4-35B garbles context with concurrent requests on MLX ([#20402](https://github.com/ollama/ollama/issues/20402)) – no fix yet.  
- **Medium**: macOS app fails to detect models on delayed volume mounts ([#20379](https://github.com/ollama/ollama/issues/20379)).  

## **What This Means for Application Developers**  
- **Concurrency caution**: Avoid parallel Qwen4-35B requests on MLX; opt for `--kv-unified` if using multiple slots.  
- **Upcoming fixes**: Wait for [#18773](https://github.com/ollama/ollama/pull/18773) before deploying multi-GPU workloads with filtered backends.  
- **Tool calls**: NUL bytes in Qwen tool arguments now preserved ([#20397](https://github.com/ollama/ollama/pull/20397)) – update agents parsing XML responses.  

*Data source: [github.com/ollama/ollama](https://github.com/ollama/ollama) as of 2026-12-12.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### **LiteLLM Digest – 2026-12-12**  

---

#### **1. Today's Highlights**  
- **Critical bugfixes** landed for MCP tool execution (`is_error` flag propagation) and Bedrock guardrail error handling ([#58274](https://github.com/BerriAI/litellm/pull/58274)).  
- **New provider support**: OpenCheap and AI Stupid Level added as native OpenAI-compatible providers ([#48838](https://github.com/BerriAI/litellm/pull/48838), [#47336](https://github.com/BerriAI/litellm/pull/47336)).  
- **Cost tracking gaps** identified, including unbilled OpenRouter extractions ([#58089](https://github.com/BerriAI/litellm/pull/58089)) and Redis-coordinated budget overages ([#42653](https://github.com/BerriAI/litellm/issues/42653)).  

---

#### **2. Releases & Breaking Changes**  
- **v1.114.0-rc.3**: Pre-release fixes for MCP tool caching ([#58181](https://github.com/BerriAI/litellm/pull/58181)) and OAuth session stability ([#58094](https://github.com/BerriAI/litellm/pull/58094)).  
- **v1.113.3 / v1.112.5**: Patch releases with Cosign-verified containers.  

---

#### **3. New Model & Hardware Support**  
- **New models**: Added `opencode_go/step-5`, `zai/glm-5.4`, and `zai/glm-5-turbo` to cost map ([#58096](https://github.com/BerriAI/litellm/pull/58096)).  
- **Vercel AI Gateway**: Native extraction model support ([#58153](https://github.com/BerriAI/litellm/pull/58153)).  

---

#### **4. Performance & Optimization**  
- **Semantic routing**: Eliminated duplicate embedding calls during cold-start layer builds ([#58054](https://github.com/BerriAI/litellm/pull/58054)).  
- **MCP tool caching**: Reduced search latency by honoring `LITELLM_MCP_TOOLS_LIST_CACHE_TTL` (2-7s → sub-ms for repeated searches) ([#58181](https://github.com/BerriAI/litellm/pull/58181)).  
- **Langfuse OTel**: Capped trace payload size for high-volume input/output ([#58095](https://github.com/BerriAI/litellm/pull/58095)).  

---

#### **5. Stability & Regressions**  
- **High Severity**:  
  - Azure OpenAI Responses API bypasses routing, leaks to `api.openai.com` ([#45033](https://github.com/BerriAI/litellm/issues/45033)).  
  - MCP tool pinning ignores annotations, risking destructive drift ([#44093](https://github.com/BerriAI/litellm/issues/44093)).  
- **Medium Severity**:  
  - Bedrock streams continue billing after client disconnect ([#57987](https://github.com/BerriAI/litellm/issues/57987)).  
  - Vertex AI silently drops non-text content parts ([#44336](https://github.com/BerriAI/litellm/issues/44336)).  
- **Fixed**:  
  - Gemini multimodal response conversion ([#29324](https://github.com/BerriAI/litellm/pull/29324)).  

---

#### **6. What This Means for Application Developers**  
- **MCP tooling**: Test pinned tools for schema drift and validate `is_error` propagation for failure handling.  
- **Cost controls**: Audit budgets—Redis coordination gaps may lead to overages during scale-out.  
- **Streaming**: Monitor Bedrock streaming requests for unnecessary token generation post-disconnect.  

**Action Items**:  
- Upgrade to `v1.114.0-rc.3` for MCP stability fixes.  
- Use `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` (though ineffective for Bedrock; track [#57987](https://github.com/BerriAI/litellm/issues/57987)).  

---  
**Style**: Concise, actionable, and anchored to specific issues/PRs for reproducibility. Focus on deployability and observability impacts.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

### Unsloth Digest - 2026-12-12  

---  

#### 1. **Today's Highlights**  
- **Qwen4 optimizations** land with **1.4x faster GGUF training** on Kaggle’s T4s ([v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta)), alongside a new live **Monitor** feature.  
- **Severe performance regressions** reported (e.g., t/s drops from 49 to 18 on RX 6800 XT [#22854](https://github.com/unslothai/unsloth/issues/22854)), partly addressed by FP8 cache fixes ([PR #23100](https://github.com/unslothai/unsloth/pull/23100)).  

---  

#### 2. **Releases & Breaking Changes**  
- **v0.1.934-beta**: Patch for Qwen4 GGUF training fixes and Monitor page ([Release notes](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta)).  
- **Migration note**: Ensure `llama.cpp` runtime compatibility if using RX 6000-series GPUs (see [#22854](https://github.com/unslothai/unsloth/issues/22854)).  

---  

#### 3. **New Model & Hardware Support**  
- **Qwen4-35B-A3B** now supports **GGUF training** on T4s (22 GB VRAM) ([Docs](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)).  
- **Experimental ROCm optimizations** for 8-bit AdamW on RDNA3 ([PR #23102](https://github.com/unslothai/unsloth/pull/23102)).  

---  

#### 4. **Performance & Optimization**  
- **1.4x faster Qwen4 GGUF training** on dual T4s ([v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta)).  
- **FP8 block quantization** improvements for MoE models (sm80/sm86) ([PR #23109](https://github.com/unslothai/unsloth/pull/23109)).  
- **VRAM tradeoffs**: Spilled Qwen4 now balances Auto context and expert cache ([PR #23082](https://github.com/unslothai/unsloth/pull/23082)).  

---  

#### 5. **Stability & Regressions**  
- **Critical**: Speed drops on RX 6800 XT (49→18 t/s) post-llama.cpp update ([#22854](https://github.com/unslothai/unsloth/issues/22854)) – *no fix yet*.  
- **High**: Multi-GPU GGUF decode **12x slower** on Windows (P8 state lock) ([#22281](https://github.com/unslothai/unsloth/issues/22281)) – *investigating*.  
- **Medium**: VRAM overestimation blocks audio model loads ([#22815](https://github.com/unslothai/unsloth/issues/22815)) – *PR pending*.  

---  

#### 6. **What This Means for Application Developers**  
- **Monitor new Qwen4 GGUF speeds** for cost-efficient fine-tuning on mid-tier GPUs.  
- **Test FP8 MoE routes** (e.g., via `UNSLOTH_FP8_EXPERTS_KEEP_SM80`) for A100/3090 LoRA workloads.  
- **Hold on AMD deployments** until RX 6000-series regressions are resolved ([#22854](https://github.com/unslothai/unsloth/issues/22854)).  

---  

**Style**: Infrastructure-focused, linking to issues/PRs for actionable follow-up.  

**Next Steps**:  
- Track FP8 MoE optimizations ([PR #23109](https://github.com/unslothai/unsloth/pull/23109)) and ROCm AdamW rollout ([PR #23102](https://github.com/unslothai/unsloth/pull/23102)).  
- Validate fixes for Windows multi-GPU users ([#22281](https://github.com/unslothai/unsloth/issues/22281)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*