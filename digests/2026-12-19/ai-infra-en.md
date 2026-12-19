# AI Infrastructure Digest 2026-12-19

> Generated: 2026-12-19 01:39 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project AI Infrastructure Comparison Report (2026-12-19)  

## 1. **Ecosystem Overview**  
The AI infrastructure landscape shows intensified specialization in 2026, with vLLM and SGLang leading high-performance serving, while llama.cpp and Ollama focus on edge/consumer-grade deployments. Multimodal support (vision/video) is now table stakes, evidenced by vLLM’s ViT optimizations and llama.cpp’s Muse Glimmer integration. Hardware diversification accelerates with AMD (R9700/MI355X) and Intel (Adreno) gaining traction alongside NVIDIA Blackwell. Security and cost control emerge as priorities, highlighted by LiteLLM’s Docker signing and billing fixes.  

## 2. **Activity Comparison**  

| Project   | Critical Issues | Active PRs | Recent Releases | Key Stability Concerns                |  
|-----------|-----------------|------------|-----------------|---------------------------------------|  
| vLLM      | 3 (#41530 etc)  | 48+        | Humming quant   | TP=8 decoding crashes, KV offload OOM |  
| SGLang    | 2 (#27194 etc)  | 31+        | None            | MoRI corruption, DP attention failure |  
| llama.cpp | 2 (#33941 etc)  | 22+        | None            | SYCL determinism, Vulkan NaN logs     |  
| Ollama    | 4 (#20655 etc)  | 18+        | None            | Flash-attn crashes, Windows uninstall |  
| LiteLLM   | 2 (#26886 etc)  | 29+        | v1.116.0-dev.1  | Prisma proxy crashes, budget windows  |  
| Unsloth   | 2 (#24172 etc)  | 12+        | v0.1.937-beta   | AMD MoE locking, Metal CPU fallback   |  

## 3. **Model Support Race**  
- **vLLM**: Leads with Humming (Blackwell quant), LongCat-Flash-Lite, and ViT multimodal (Kimi K2.5/Qwen3.5).  
- **SGLang**: Focused on MXFP4/FP8 KV cache for DeepSeek-V4.1/Qwen3.8 and HiDream-O1-Image NPU diffusion.  
- **llama.cpp**: Added Muse Glimmer 1.5 video/vision and Adreno 850 MoE support.  
- **Ollama**: Integrated NemoChonk (Mistral 5) sparse MQA and requested Clef 2.  
- **Unsloth**: Validated Muse Glimmer 30B-GGUF and AMD R9700 LoRA.  

**Winner**: vLLM for breadth and quantization leadership; SGLang for AMD/NPU specialization.  

## 4. **Performance Frontier**  
- **KV Cache**: vLLM (offload reliability), SGLang (FP8 KV), llama.cpp (Adreno attention)  
- **Batching**: SGLang’s NVIDIA fused prefill (1.9ms for 8k tokens), Ollama’s DFlash queuing  
- **Quantization**: vLLM’s Humming (INT4/INT8/MXFP), SGLang’s MXFP4 AMD support  
- **Distributed**: vLLM’s NIXL prefiller, SGLang’s multi-node DP attention  
- **Kernels**: llama.cpp’s SYCL/sOpenCL MoE GEMMs, vLLM’s ViT CUDA graphs  

## 5. **Layer Positioning**  

| Project   | Primary Layer            | Secondary Layer       | Key Differentiator                     |  
|-----------|--------------------------|-----------------------|----------------------------------------|  
| vLLM      | Cloud serving engine     | Multimodal inference  | High-throughput TP/KV offload          |  
| SGLang    | Distributed serving      | Schema-guided decoding| AMD/NPU optimization, XGrammar RFC     |  
| llama.cpp | Embedded/local runtime   | Cross-platform deploy | SYCL/OpenCL/Vulkan portability         |  
| Ollama    | Consumer local runtime   | Agent tooling         | Plug-and-play model packaging          |  
| LiteLLM   | Gateway/proxy            | Cost governance       | Multi-provider routing (Emissary)      |  
| Unsloth   | Fine-tuning framework    | App integration       | LoRA/QLoRA memory efficiency           |  

## 6. **Trend Signals & Recommendations**  
- **Hardware Diversity**: AMD R9700 (vLLM/SGLang/Unsloth) and Adreno (llama.cpp) challenge NVIDIA dominance. *Monitor ROCm/OpenCL kernel maturity.*  
- **Quantization Wars**: Humming (vLLM) vs. MXFP (SGLang) for Blackwell/AMD. *Prioritize format compatibility with target hardware.*  
- **Security Rising**: LiteLLM’s Docker signing and Ollama’s Windows path fixes reflect supply-chain focus. *Enforce artifact verification.*  
- **Agent-Ready Tooling**: Ollama’s tool-call fixes and LiteLLM’s Claude MCP handling improve reliability. *Test structured output parsers.*  
- **Multimodal Shift**: Vision/video support (vLLM/llama.cpp) expands use cases. *Evaluate prefill latency for real-time pipelines.*  

**Actionable Insight**: Deploy Rust frontends (vLLM) and XGrammar (SGLang) for high-scale serving with structured outputs, while edge apps should benchmark llama.cpp’s Adreno/MoE optimizations.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

Here's the structured vLLM digest for **2026-12-19**:

---

### **Today's Highlights**  
- **Rust Frontend Progress**: Feature parity work continues for Rust-based API servers ([#44280](https://github.com/vllm-project/vllm/issues/44280)), now experimental with `VLLM_USE_RUST_FRONTEND=1`.  
- **Vision Transformer Optimization**: CUDA graph support for ViT encoders in multimodal models (e.g., Kimi K2.5, Qwen3.5) aims to reduce prefill latency by 30-40% ([#38175](https://github.com/vllm-project/vllm/issues/38175)).  
- **KV Offload Reliability**: Lifecycle contract unification for KV offloading backends to prevent stalls and leaks ([#74139](https://github.com/vllm-project/vllm/issues/74139)).  

### **New Model & Hardware Support**  
- **Quantization**: Humming replaces Marlin for NVIDIA architectures (Hopper/Blackwell), supporting INT4/INT8 GPTQ/AWQ, FP8, and MXFP formats ([#65560](https://github.com/vllm-project/vllm/issues/65560)).  
- **ROCm**: Tuned W8A8 GEMM configs for AMD Radeon AI PRO R9700 (`gfx1201`) improve block-FP8 throughput by 2-3× ([PR #68325](https://github.com/vllm-project/vllm/pull/68325)).  
- **Embeddings**: LongCat-Flash-Lite token embeddings now supported for disk-backed VRAM efficiency ([#33528](https://github.com/vllm-project/vllm/issues/33528)).  

### **Performance & Optimization**  
- **Speculative Decoding**: Fixed quantization config handling for draft models, resolving 10-15% throughput drops ([PR #70040](https://github.com/vllm-project/vllm/pull/70040)).  
- **NIXL Prefiller**: Prevents decoder-induced stalls in pipeline-parallel setups ([#72414](https://github.com/vllm-project/vllm/issues/72414)).  
- **Image Processing**: `mm_device_do_normalize` (GPU-side) now covers 40+ vision architectures; resize+patchify GPU support in RFC ([#71462](https://github.com/vllm-project/vllm/issues/71462)).  

### **Stability & Regressions**  
- **CRITICAL**: `EngineDeadError` in TP=8 speculative decoding (DeepSeek-V4-Pro); root cause under investigation ([#41530](https://github.com/vllm-project/vllm/issues/41530)).  
- **HIGH**: `--kv-offloading-size` overallocates host memory by 1.92×, risking OOM ([#53042](https://github.com/vllm-project/vllm/issues/53042)).  
- **MEDIUM**: Warm decode regression (-36% throughput) on Blackwell SM120; KV capacity wins offset by scheduler changes ([#75377](https://github.com/vllm-project/vllm/issues/75377)).  

### **What This Means for Application Developers**  
- **Migrate to Humming** for NVIDIA quantization: Better Blackwell support and broader format coverage.  
- **Adopt Rust Frontend**: Lower overhead for high-throughput serving (experimental flag).  
- **Monitor KV Offload Configs**: Verify host memory usage and bidirectional transfer compatibility ([PR #75323](https://github.com/vllm-project/vllm/pull/75323)).  

--- 

**Style**: Infrastructure-focused, with actionable insights and GitHub references for deeper dives. Let me know if you'd like any section expanded!

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

Here’s the **SGLang Digest** for **2026-12-19**, structured for technical readers:

---

### 1. **Today's Highlights**  
- **CI Infrastructure Stress**: Flaky tests and H100 queue delays (#42752, #59004) dominate discussions, with PRs waiting ~12 hours due to increased workload.  
- **Grammar-Guided Decoding RFC**: Proposal to use `XGrammar` for structured output generation (#57870) gains traction, targeting precise JSON/schema validation.  
- **DeepEP v2 Optimization**: Debate on auto-deriving dispatch token defaults (#59522) to prevent startup failures in multi-rank deployments.  

---

### 2. **Releases & Breaking Changes**  
*No new releases in the last 24h.*  

---

### 3. **New Model & Hardware Support**  
- **AMD MI355X (gfx950)**: Performance tracking for `DeepSeek-V4.1-Flash` (#49327) and `Qwen3.8-27B` (#49324) with MXFP4 quantization and FP8 KV cache.  
- **HiDream-O1-Image**: NPU-supported diffusion model added for DEV-2604 and TI2I tasks (#45137).  
- **RDNA3/RDNA4 Upstreaming**: CI and roadmap for gfx1100/gfx1201 support (#46900).  

---

### 4. **Performance & Optimization**  
- **NVIDIA Kernels**: Fused sparse prefill for FP8 KV caches in `MiniMax-M3.1-Flash` (5.0ms → 1.9ms for 8k tokens, #55242).  
- **AMD Block-Scale GEMMs**: Extended to batch sizes ≤256 on gfx942 (1.11-2.23x speedup, #59368).  
- **CPU-GPU Overlap**: Generalized scheduling for dLLM algorithms like `Gemma4Renoise` (#58734).  
- **DeepSeek DSpark**: RMSNorm+MXFP8 fusion and zero-copy KV projection (#54707).  

---

### 5. **Stability & Regressions**  
- **High Severity**:  
  - Silent MoRI output corruption with small `SGLANG_MORI_NUM_MAX_DISPATCH_TOKENS_PER_RANK` (#27194).  
  - Multi-node DP Attention startup fails on port checks (#59263; no fix PR yet).  
- **Moderate**:  
  - Flaky NGRAM trie capacity bug causing invalid frees (#36495).  
  - RDNA LDS limits break deterministic inference (#48968).  

---

### 6. **What This Means for Application Developers**  
- **Adopt XGrammar RFC**: Future-proof structured output generation by contributing to #57870.  
- **Monitor CI Delays**: Plan PR merges around H100 queue delays (#59004).  
- **Leverage New Kernels**: Test fused prefill and quantization for `MiniMax-M3.1` (#55242) and `DeepSeek-V4.1` (#54707) for latency-sensitive workloads.  
- **Debugging Tip**: Validate deterministic inference flags on AMD (#48968) if outputs vary unexpectedly.  

--- 

*For real-time updates, join the [SGLang Slack](https://slack.sglang.io).*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

### **llama.cpp Digest - 2026-12-19**  

---

#### **1. Today's Highlights**  
- **SYCL optimization**: A debug flag (`GGML_SYCL_ENABLE_COMMU_FAST`) was added to disable `commu_fast` for better tensor-case handling (#[33609](https://github.com/ggml-org/llama.cpp/pull/33609)).  
- **Video/vision support**: Muse Glimmer 1.5 projector gains video frame sampling aligned with Transformers (#[35170](https://github.com/ggml-org/llama.cpp/pull/35170)).  
- **Adreno GPU improvements**: OpenCL backend sees major attention/kernel optimizations for Adreno 850 (#[35146](https://github.com/ggml-org/llama.cpp/pull/35146), #[35149](https://github.com/ggml-org/llama.cpp/pull/35149)).  

---

#### **2. Releases & Breaking Changes**  
*None today.*  

---

#### **3. New Model & Hardware Support**  
- **Muse Glimmer 1.5**: Added projector support for vision/video tasks (#[35153](https://github.com/ggml-org/llama.cpp/pull/35153)).  
- **Adreno 850**: OpenCL backend now supports fused flash-attention and lean GEMMs for MoE models (#[35146](https://github.com/ggml-org/llama.cpp/pull/35146)).  

---

#### **4. Performance & Optimization**  
- **Adreno GPUs**: Co-op matrix flash attention (+20% decode speed) and optimized MoE GEMMs (#[35149](https://github.com/ggml-org/llama.cpp/pull/35149)).  
- **Vulkan**: Fixed coopmat1 FLASH_ATTN_EXT NaN issue for partial KV tiles (#[35067](https://github.com/ggml-org/llama.cpp/issues/35067)).  
- **OpenCL**: Added int8 dot-product prefill GEMM for IQ4_XS MoE layers (~2x expert throughput) (#[34622](https://github.com/ggml-org/llama.cpp/pull/34622)).  

---

#### **5. Stability & Regressions**  
- **High severity**:  
  - **SYCL BF16 GEMM**: Non-deterministic outputs in Qwen4-35B-A3B (self-KLD 0.008) (#[33941](https://github.com/ggml-org/llama.cpp/issues/33941)).  
  - **Vulkan**: All-NaN logits on Radeon 680M (fixed by disabling integer dot product) (#[31509](https://github.com/ggml-org/llama.cpp/issues/31509)).  
- **Moderate**:  
  - **Speculative decoding**: Quantized targets diverge from BF16 in greedy sampling (#[25618](https://github.com/ggml-org/llama.cpp/issues/25618)).  

---

#### **6. What This Means for Application Developers**  
- **Adreno deployments**: Leverage new OpenCL optimizations for MoE and attention to reduce latency on mobile devices.  
- **Video/vision pipelines**: Muse Glimmer 1.5 support enables multimodal applications (e.g., frame-by-frame analysis).  
- **Debugging tools**: Use `GGML_SYCL_ENABLE_COMMU_FAST` to isolate tensor issues in SYCL workloads.  

**Action Items**: Test speculative decoding with quantized models for output consistency and monitor SYCL backend determinism in production.  

---  
*Digest generated from [llama.cpp@b13491](https://github.com/ggml-org/llama.cpp/tree/b13491).*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### **Ollama Digest: 2026-12-19**  

---

#### **1. Today’s Highlights**  
- A critical Windows autostart bug (#20671) triggers file dialog popups due to unquoted paths with spaces, while CUDA flash-attention crashes (#20655) persist on RTX 5060 laptops despite `OLLAMA_FLASH_ATTENTION=0`.  
- Model compatibility regressions hit Qwen3.8:27b-mlx on 24GB MacBooks (#20669) and Nemotron-3-nano on DGX Spark (#20628), with triage underway.  
- PRs land fixes for tool-call parsing edge cases (#20672, #20673) and GPU memory overflows (#20670), improving reliability for agent workflows.  

---

#### **2. Releases & Breaking Changes**  
*No new releases in the last 24h.*  

---

#### **3. New Model & Hardware Support**  
- **NemoChonk** (Mistral 5) models added via #20649, supporting hybrid Gated DeltaProduct attention and sparse MQA, with quantized checkpoint imports.  
- **Clef 2** requested for Ollama Cloud (#20600), Cloudflare’s Apache 2.0-licensed decision model.  
- **Intel UHD 0x4626** detection remains broken on Windows Vulkan (#18672; closed with unresolved root cause).  

---

#### **4. Performance & Optimization**  
- **MLX:** Partial FP8 block handling (#20670) reduces memory waste for edge cases; tokenization fixes (#20661) improve Mistral-format compatibility.  
- **DFlash:** Draft proposals now queue behind verification (#20590), masking unverified rows to accelerate speculative decoding.  
- **Sparse Attention:** NemoChonk’s indexed attention kernel avoids full [L, K] masking for long prefills (#20663).  

---

#### **5. Stability & Regressions**  
**Critical:**  
- **Windows Uninstaller** loops infinitely (#20666; fix proposed in #20667 via `RunOnceId` deduplication).  
- **VRAM Reporting** discrepancies between `ollama ps` and `rocm-smi` (#17251; open for 5 months).  

**High:**  
- **Flash-Attention CUDA Crashes** in `fattn-mma-f16.cuh` (#20655; no fix yet despite env flag).  
- **Qwen3.8:27b-mlx** broken after update on 24GB MacBooks (#20669; logs show OOM).  

**Medium:**  
- **Token Repeat Limit** errors truncate outputs unexpectedly (#20654).  
- **Tool-Call Parsing** mishandles literal tags (#20643; fixed in #20672/#20673).  

---

#### **6. What This Means for Application Developers**  
- **Agent Workflows:** Verify tool-call outputs for literal XML tags (e.g., `<tool_call>`) to avoid parsing errors (#20643). Mitigate token limits by chunking long outputs (#20654).  
- **Windows:** Quote paths in custom deployments to avoid CWE-428 issues (#20671); monitor uninstaller fixes (#20667).  
- **Cloud Models:** Track Clef 2 integration (#20600) for lightweight decision tasks; test NemoChonk’s efficiency for long-context workloads (#20649).  

**Debugging Tips:**  
- Use `OLLAMA_FLASH_ATTENTION=0` + `OLLAMA_NO_THINK=true` (#17739) to isolate CUDA/thinking-related instability.  
- For Mac OOMs, downgrade Qwen3.8 or switch to smaller variants (#20669).  

---  
*[Full GitHub Activity](https://github.com/ollama/ollama) | [Ollama Docs](https://ollama.com)*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM Digest - 2026-12-19  

#### **Today's Highlights**  
- **Security & Compliance**: Multiple releases (v1.116.0-dev.1 to v1.108.33-LTS) now enforce Docker image signature verification via `cosign`, hardening supply-chain security ([#59647](https://github.com/BerriAI/litellm/pull/59647)).  
- **Cost Tracking Fixes**: Critical patches address Gemini billing gaps ([#49567](https://github.com/BerriAI/litellm/issues/49567)) and 1M× cost overbilling from provider-reported USD values ([#48398](https://github.com/BerriAI/litellm/issues/48398)).  
- **Routing Improvements**: New "Emissary" auto-router strategy joins "Switchyard" for cost-aware model selection ([#59839](https://github.com/BerriAI/litellm/pull/59839)).  

#### **Releases & Breaking Changes**  
- **v1.116.0-dev.1**: Adds fine-grained personal access tokens (auth v2) for tools like Claude Code ([#59693](https://github.com/BerriAI/litellm/pull/59693)).  
- **Backports**: LTS (1.108.x) receives fixes for Gemini logging ([#53422](https://github.com/BerriAI/litellm/pull/53422)) and Azure content-filter error propagation ([#59647](https://github.com/BerriAI/litellm/pull/59647)).  

#### **New Model & Hardware Support**  
- **Gemini 4 Helium (EAP)**: Removed from public cost maps due to confidential early-access status ([#59850](https://github.com/BerriAI/litellm/pull/59850)).  
- **GitHub Copilot Gemini**: Input token limits raised to 983K for validation/routing fixes ([#59852](https://github.com/BerriAI/litellm/pull/59852)).  

#### **Performance & Optimization**  
- **Vertex AI Batches**: Added missing `startTime`/`endTime` fields for accurate billing durations ([#59660](https://github.com/BerriAI/litellm/pull/59660)).  
- **Redis Pipelines**: Fixed item-popping behavior in Redis 7+ for cache consistency ([#52612](https://github.com/BerriAI/litellm/pull/52612)).  

#### **Stability & Regressions**  
**Critical (P0):**  
- **Prisma Reconnection**: Proxy instability from crashing query engine ([#26886](https://github.com/BerriAI/litellm/issues/26886)) – *No fix PR yet*.  
- **Budget Window Stuck**: TPM limits fail to refill without Redis ([#47340](https://github.com/BerriAI/litellm/issues/47340)) – *Fixed in main*.  

**High (P1):**  
- **Claude Tool-Calling**: MCP auto-execution breaks client-side tools ([#37031](https://github.com/BerriAI/litellm/issues/37031)) – *Fix in progress*.  
- **PII Unmasking**: Presidio skips `tool_calls[].arguments` in OpenAI-compat paths ([#31950](https://github.com/BerriAI/litellm/issues/31950)) – *Partial fix merged*.  

#### **What This Means for Application Developers**  
1. **Upgrade LTS Images**: Ensure Docker pulls use `cosign verify` for supply-chain integrity ([v1.108.33](https://github.com/BerriAI/litellm/releases/tag/v1.108.33)).  
2. **Monitor Budgets**: Validate cost reconciliation for third-party providers (Azure/Vertex removed from UI).  
3. **Tool-Use Edge Cases**: Test Claude/MCP interactions if using agentic clients like Claude Code ([#37031](https://github.com/BerriAI/litellm/issues/37031)).  

**Style Note**: For brevity, only high-impact issues/PRs are linked; full context in [GitHub](https://github.com/BerriAI/litellm).

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest: 2026-12-19  
*Technical analysis for AI infrastructure engineers*  

---

## 1. **Today's Highlights**  
- **v0.1.937-beta** adds direct integration with 26 apps (GitHub, Notion, Google Workspace) and festive UI themes ([#24485](https://github.com/unslothai/unsloth/pull/24485), [#24486](https://github.com/unslothai/unsloth/pull/24486)).  
- **AMD Strix Halo optimization**: Studio now respects BIOS memory carve-outs for APUs, preventing OOM kills during large-model loads ([#24479](https://github.com/unslothai/unsloth/pull/24479)).  

---

## 2. **Releases & Breaking Changes**  
- **v0.1.937-beta**:  
  - **App integrations**: `@mention` skills in chat, 11 new themes.  
  - **Bug fixes**: 100+ patches across training, UI, and inference ([#24488](https://github.com/unslothai/unsloth/pull/24488)).  

---

## 3. **New Model & Hardware Support**  
- **Muse Glimmer 1.5-30B-GGUF**: Auto-detection for DFlash2 drafters on CUDA ([#24487](https://github.com/unslothai/unsloth/pull/24487)).  
- **AMD Radeon AI PRO R9700**: ROCm backend validated with LoRA dropout fixes ([#22051](https://github.com/unslothai/unsloth/issues/22051)).  

---

## 4. **Performance & Optimization**  
- **Inference speedup**: Unspecified gains from kernel optimizations (details pending).  
- **GGUF export**: Large-model exports now stream from disk instead of GPU memory ([#24471](https://github.com/unslothai/unsloth/pull/24471)).  
- **NemoChonk-95B-A7B**: Corrected memory pricing for indexer caches, preventing spillovers ([#24489](https://github.com/unslothai/unsloth/pull/24489)).  

---

## 5. **Stability & Regressions**  
### Critical:  
- **AMD Qwen4-35B-A3B**: Experts fail to lock in VRAM, dropping throughput to 13–34 tok/s (no fix yet; [#24172](https://github.com/unslothai/unsloth/issues/24172)).  
- **Metal backend**: Decoding falls back to CPU post-llama.cpp b12966, 2–5x slower ([#24213](https://github.com/unslothai/unsloth/issues/24213)).  

### High:  
- **Windows memory leaks**: Window height grows 43px per save/restore cycle ([#24247](https://github.com/unslothai/unsloth/issues/24247)).  
- **Triton kernels**: Non-contiguous `out` tensors silently corrupt memory (fixed in [#23695](https://github.com/unslothai/unsloth/issues/23695)).  

---

## 6. **What This Means for Application Developers**  
- **Avoid AMD MoE workloads**: Qwen4-35B-A3B performance is unreliable on Radeon GPUs until expert locking is resolved.  
- **Leverage app integrations**: Direct API calls to Notion/Linear simplify workflow automation ([#24485](https://github.com/unslothai/unsloth/pull/24485)).  
- **Monitor Metal deployments**: Verify decoding isn’t falling back to CPU after llama.cpp updates.  

---  
*Digest generated from GitHub data as of 2026-12-19.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*