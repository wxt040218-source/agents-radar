# AI Infrastructure Digest 2026-12-13

> Generated: 2026-12-13 09:45 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project AI Infrastructure Report  
*2026-12-13*  

---

## 1. **Ecosystem Overview**  
The AI infrastructure landscape shows rapid specialization, with projects optimizing for distinct layers. **vLLM** and **SGLang** lead in high-throughput serving (KV offloading, MoE optimizations), while **llama.cpp** dominates edge/CPU deployments with hardware-specific kernels. **Ollama** and **LiteLLM** focus on developer ergonomics (tool-call parsing, control planes), and **Unsloth** carves a niche in efficient fine-tuning. Cross-cutting trends include:  
- Hardware fragmentation (Intel XPU/AMD Strix/QCOM NPU support gaps)  
- Emergence of hybrid architectures (Mamba+MoE, multimodal pipelines)  
- Gateway/proxy standardization (gRPC stateless frontends, Redis Streams)  

---

## 2. **Activity Comparison**  

| Project     | Open Issues | PRs Merged (24h) | Latest Release | Critical Regressions |  
|-------------|------------|------------------|----------------|----------------------|  
| **vLLM**    | 49210+     | 7                | -              | KV offload alloc, MTP livelock |  
| **SGLang**  | 57460+     | 4                | -              | Mamba corruption, CUDA graph bounds |  
| **llama.cpp** | 25664+   | 3                | -              | Vulkan device loss, HIP NaN outputs |  
| **Ollama**  | 20452+     | 9 fixes          | -              | Goroutine leaks, GPT-OSS 500s |  
| **LiteLLM** | 58292+     | 5                | v1.108.31 LTS  | Usage tracking stall |  
| **Unsloth** | 23140+     | 4                | v0.1.934-beta  | Qwen4 garbled output |  

---

## 3. **Model Support Race**  

- **DeepSeek-V4/V4.1**: vLLM (#72770) and SGLang (#57566) compete on MoE optimizations  
- **Qwen4-35B-A3B**: llama.cpp (#34491) and Unsloth (#23140) struggle with stability  
- **Emerging Architectures**:  
  - SGLang leads in Mamba hybrids (#57460)  
  - vLLM ships Nemotron FP16 GDP states first (#73935)  
  - llama.cpp adds PTQ1_0 ternary quantization (#29672)  

*Leader*: **vLLM** for production-scale, **llama.cpp** for edge coverage.  

---

## 4. **Performance Frontier**  

| Project     | Top Optimization Targets | Key Breakthroughs |  
|-------------|--------------------------|-------------------|  
| **vLLM**    | KV offload paths, MegaMoE | 30% TTFT drop with prefix caching |  
| **SGLang**  | PD disaggregation, HiCache | 10x KV rebuild speedup |  
| **llama.cpp** | MXFP4 dequant, SYCL FA | 6.25x AVX2 speedup |  
| **Ollama**  | Tool-call parsing | QSA Metal kernels (Apple M-series) |  
| **LiteLLM** | Control plane latency | Redis Streams spend tracking |  
| **Unsloth** | GGUF training | 1.4x T4 speedup |  

*Trend*: Hardware-specific kernels + MoE/DSA optimizations dominate.  

---

## 5. **Layer Positioning**  

| Layer              | Leading Projects | Differentiators |  
|--------------------|------------------|------------------|  
| **Serving Engine** | vLLM, SGLang     | Distributed KV management |  
| **Local Runtime**  | llama.cpp, Ollama | Broad hardware support |  
| **Gateway/Proxy**  | LiteLLM, vLLM    | gRPC stateless loopback |  
| **Training/FT**    | Unsloth          | LoRA precision targeting |  

---

## 6. **Trend Signals**  

**Infrastructure Teams Should Watch:**  
- **KV Offload Wars**: vLLM’s Mooncake integration (#73895) vs SGLang’s HiCache signal storage-tier battles  
- **Hybrid Model Risks**: Silent corruption in Mamba+MoE (SGLang #57460) demands validation pipelines  
- **Edge Fragmentation**: MXFP4 (llama.cpp #34575) vs PTQ1_0 (#29672) quant races create format lock-in risks  
- **Agent Readiness**: Tool-call parsing flaws (Ollama #20452) require model-specific testing  

**Actionable Insight**:  
Adopt **gRPC stateless gateways** (vLLM #71356) for frontend scaling, but validate **Marlin FP8 MoE outputs** (vLLM #49546) before production rollout.  

---  
*Data sources: GitHub project digests as of 2026-12-13*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

### **vLLM Digest — 2026-12-13**  

---

#### **1. Today's Highlights**  
- **KV offload improvements** dominate discussions, with multiple PRs optimizing transfer paths ([#72410](https://github.com/vllm-project/vllm/pull/72410)), storage-tier priority ([#73165](https://github.com/vllm-project/vllm/pull/73165)), and Mooncake integration ([#73895](https://github.com/vllm-project/vllm/pull/73895)).  
- **DeepGEMM MegaMoE** expands to NVFP4/FP16 experts for GLM-5.x and DeepSeek-V3.2, avoiding all2all overhead ([#72923](https://github.com/vllm-project/vllm/pull/72923)).  
- **GrpcLlm gateway loopback** feature nears completion ([#71356](https://github.com/vllm-project/vllm/issues/71356)), enabling stateless frontends for external gateways.  

---

#### **3. New Model & Hardware Support**  
- **Nemotron Shortcut FP16 GDP state**: Hopper/Blackwell support for reduced memory usage ([#73935](https://github.com/vllm-project/vllm/pull/73935)).  
- **Intel XPU sequence parallelism**: Now supports Qwen3.5 MoE with fused all-gather/reduce-scatter ([#73110](https://github.com/vllm-project/vllm/pull/73110)).  
- **Transformers backend RFC**: Tracked for ERNIE 5.5 and DeepSeek-V4 sparse attention models ([#72770](https://github.com/vllm-project/vllm/issues/72770)).  

---

#### **4. Performance & Optimization**  
- **KV offload autotuning**: Dynamically selects DMA/Triton load cutoffs per-GPU ([#66511](https://github.com/vllm-project/vllm/pull/66511)).  
- **Prefix caching**: Hybrid models (GLM-5.3-Flash) see 30ms TTFT regression with `--prefix-match-unit` on Triton/FLA ([#67674](https://github.com/vllm-project/vllm/issues/67674)).  
- **Marlin FP8 MoE**: ~2.5% speedup on GB10 but risks output corruption ([#49546](https://github.com/vllm-project/vllm/issues/49546))—use with caution.  

---

#### **5. Stability & Regressions**  
- **Critical**: Engine livelock with MTP speculative decoding + structured outputs ([#49210](https://github.com/vllm-project/vllm/issues/49210))—fix pending.  
- **High**: Memory leaks in `--kv-offloading-size` (allocates 1.92× requested host memory) ([#53042](https://github.com/vllm-project/vllm/issues/53042)).  
- **Fixed**: DSpark speculative decoding OOMs in DeepSeek-V4.1 due to unaccounted CUDA graph memory ([#65907](https://github.com/vllm-project/vllm/issues/65907)).  

---

#### **6. What This Means for Application Developers**  
- **Gateway integration**: Prepare for `GrpcLlm` stateless loopback to decouple scaling of frontends and inference engines.  
- **Hybrid model deployment**: Benchmark prefix caching tradeoffs; consider `--prefix-match-unit` only for long-context workloads.  
- **Monitoring**: Check host memory usage when enabling KV offloading—current releases may over-allocate.  

---  
**Style**: Fact-driven, with GitHub links for traceability. Prioritized for infrastructure teams deploying vLLM in production.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

### **SGLang Digest: 2026-12-13**  

#### **1. Today’s Highlights**  
- **[PD Disaggregation](https://github.com/sgl-project/sglang/issues/43699)** remains a key focus, now supporting hybrid MoE models (e.g., DeepSeek-V4.1) with on-demand DSA KV loading ([PR #43009](https://github.com/sgl-project/sglang/pull/43009)).  
- **Physical AI/Robotics integration** advances with unified serving for vision-language-action models ([#53203](https://github.com/sgl-project/sglang/issues/53203)), while **cold-start times for diffusion models** are targeted for reduction to ~20s ([#51383](https://github.com/sgl-project/sglang/issues/51383)).  
- **Speculative decoding stability** is under scrutiny, with silent corruption in hybrid Mamba/GDN models ([#57460](https://github.com/sgl-project/sglang/issues/57460)) and CUDA graph boundary issues ([#53431](https://github.com/sgl-project/sglang/issues/53431)) reported.  

#### **2. Releases & Breaking Changes**  
- *No new releases in the last 24h.*  

#### **3. New Model & Hardware Support**  
- **[Mellum2-12B-A2.5B](https://github.com/sgl-project/sglang/pull/57667)**: Added Ascend NPU support for this MoE model with per-layer YaRN RoPE and sliding-window attention.  
- **H20 BF16 MoE**: Triton fixes for fused-MoE configs on H20 GPUs ([#55722](https://github.com/sgl-project/sglang/issues/55722)).  

#### **4. Performance & Optimization**  
- **DeepSeek-V4.1**: Overlapping mHC stats with Hopper verification reduces latency ([PR #57566](https://github.com/sgl-project/sglang/pull/57566)).  
- **HiCache**: Faster prefix rebuilds for evicted sliding-window KV (120K-token prompt: 2.21s → 0.21s) ([PR #43009](https://github.com/sgl-project/sglang/pull/43009)).  
- **Seeded sampling**: Trimmed masked ranks in top-k draws for ~15% speedup ([PR #57672](https://github.com/sgl-project/sglang/pull/57672)).  

#### **5. Stability & Regressions** *(Critical → Low)*  
- **[Hybrid Mamba corruption](https://github.com/sgl-project/sglang/issues/57460)**: Silent output garbling with PD + EAGLE + Mamba (*no fix yet*).  
- **CUDA graph ceiling**: Decode batches exceeding graph bounds run eagerly, causing slowdowns (31ms vs. 2ms) ([#53431](https://github.com/sgl-project/sglang/issues/53431)).  
- **macOS multimodal**: Shared-memory tensor sizing fails on Apple Silicon ([#57588](https://github.com/sgl-project/sglang/issues/57588)).  
- **Cohere Command 4**: Non-streaming parser drops action blocks ([#57611](https://github.com/sgl-project/sglang/issues/57611)).  

#### **6. What This Means for Application Developers**  
- **Scale with PD Disaggregation**: Leverage HiSparse KV pools for hybrid DSA models (e.g., GLM-5.3) to reduce memory pressure.  
- **Validate speculative outputs**: Check for silent corruption when using Mamba or MoE models with EAGLE/MTP.  
- **Upgrade Rust API clients**: Monitor `proto_version` in `GetServerInfo` ([PR #56837](https://github.com/sgl-project/sglang/pull/56837)) to avoid gRPC schema mismatches.  

---  
*Style: GitHub links inline; conciseness prioritized; infrastructure-focused.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

**Llama.cpp Digest - 2026-12-13**  

---

### 1. **Today's Highlights**  
Flash attention optimization work dominates activity, with HIP (AMD) and SYCL (Intel) backends under scrutiny for numerical instability and performance tradeoffs (#33761, #34186, #34272). A critical Vulkan issue causing device loss on AMD Strix Halo systems (#25664) gains traction, while new MXFP4 AVX2 dequantization delivers 2.6-6.25x speedups (#34575).  

---

### 2. **Releases & Breaking Changes**  
*No new releases in the last 24h.*  

---

### 3. **New Model & Hardware Support**  
- **Apertus v1.5** multimodal support added for image/audio inputs (8B/70B variants) via #33438  
- **PTQ1_0** ternary quantization (1.75bpw) lands as experimental format with group size 128 (#29672)  
- **Intel Arc Pro B70 (BMG-G31)** sees SYCL flash attention fixes for determinism (#34272)  

---

### 4. **Performance & Optimization**  
- **CPU**: 5.2-6.25x faster MXFP4 dequantization via AVX2 SIMD (#34575)  
- **HIP (AMD)**: Up to 20% speculation regressions in WMMA FA dispatch threshold on RDNA3 (#28867)  
- **SYCL**: 2-4x KLD variance in Qwen4-35B-A3B outputs across backends (#34491)  
- **CUDA**: Tile kernel now supports q4_0/q8_0 KV cache (#31234)  
- **Vulkan**: Tiled FA gains quantized/asymmetric KV support (#33664)  

---

### 5. **Stability & Regressions** *(Severity Order)*  
| Issue | Impact | Fix Status |  
|--------|--------|------------|  
| **Vulkan device loss (Strix Halo)** | Crashes on Linux 7.x kernels (#25664) | Unconfirmed |  
| **HIP NaN outputs** | Head size 256 + GQA8 on RDNA3 (#34186) | Research underway |  
| **SYCL MoE crashes** | Arc B580 Windows regression from XMX layer (#34214) | Reproduction needed |  
| **CPU perf drop** | 30-45% decode slowdown on hybrid CPUs with GCC≥14 (#31516) | Libgomp spin count suspected |  
| **WebUI tools** | Browser tools auto-enable despite CLI omission (#32404) | Closed, needs backport |  

---

### 6. **What This Means for Application Developers**  
- **AMD users**: Hold deployments on Strix Halo until #25664 root cause is identified.  
- **MoE workloads**: Validate Qwen4-35B-A3B outputs against reference backends (#34491).  
- **SYCL/Intel**: Test determinism with `GGML_SYCL_FA_ONEDNN_MAX_KV=0` for long prompts (#34272).  
- **Multimodal apps**: Apertus v1.5 support enables image/audio pipelines (#33438).  

**Actionable Links**:  
- [HIP FA Research](https://github.com/ggml-org/llama.cpp/issues/33761) | [AVX2 MXFP4](https://github.com/ggml-org/llama.cpp/pull/34575) | [Vulkan Strix Fix](https://github.com/ggml-org/llama.cpp/issues/25664)  

*Data as of 2026-12-13 00:00 UTC*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

### **Ollama Digest: 2026-12-13**  

---

#### **1. Today's Highlights**  
- **Tool-call parsing fixes dominate activity**, with 9 bugs reported and 7 fixes submitted in the last 24 hours, primarily around model-specific parsers (DeepSeek, OLMo3, FunctionGemma) dropping or corrupting arguments ([#20452](https://github.com/ollama/ollama/issues/20452), [#20454](https://github.com/ollama/ollama/issues/20454)).  
- **Linux desktop app proposal** ([PR #20442](https://github.com/ollama/ollama/pull/20442)) sparks discussion, introducing a GTK/WebKitGTK wrapper for the existing React UI.  

---

#### **2. Releases & Breaking Changes**  
*No new releases or breaking changes in the last 24h.*  

---

#### **3. New Model & Hardware Support**  
- **Nemotron Bolt support** added for Gemma4 models ([PR #20464](https://github.com/ollama/ollama/pull/20464)), enabling per-layer 8-bit embeddings.  
- **AMD APU memory budget enforcement** questioned for shared-memory GPUs like Radeon 890M ([Issue #20435](https://github.com/ollama/ollama/issues/20435)).  

---

#### **4. Performance & Optimization**  
- **QSA fused Metal kernels** for Qwen4 sparse attention land ([PR #20342](https://github.com/ollama/ollama/pull/20342)), improving prefill throughput on Apple M-series.  
- **Windows GPU backend caching** proposed to skip redundant backend probes ([Issue #20412](https://github.com/ollama/ollama/issues/20412)), reducing first-request latency.  

---

#### **5. Stability & Regressions**  
**Critical:**  
- **Goroutine leaks** in streaming handlers ([Issue #17131](https://github.com/ollama/ollama/issues/17131)) risk resource exhaustion; no fix yet.  
**High:**  
- **GPT-OSS HTTP 500s** when parsing self-generated tool calls ([Issue #17638](https://github.com/ollama/ollama/issues/17638)).  
- **Windows auto-update failures** leave dead consoles ([Issue #19840](https://github.com/ollama/ollama/issues/19840)).  
**Fixed:**  
- **OLMo3 UTF-8 corruption** ([PR #20446](https://github.com/ollama/ollama/pull/20446)) and **DeepSeek V4.1 integer precision** ([PR #20460](https://github.com/ollama/ollama/pull/20460)) patched.  

---

#### **6. What This Means for Application Developers**  
- **Audit tool-call handling**: Model-specific parsing bugs (e.g., dropped calls in Glimmer, Qwen3-VL misclassification) may break agent workflows; verify outputs ([#20451](https://github.com/ollama/ollama/issues/20451), [#20445](https://github.com/ollama/ollama/issues/20445)).  
- **Linux users**: Expect a native app in future releases, but server management may change ([PR #20442](https://github.com/ollama/ollama/pull/20442)).  
- **Windows deployment**: Silent auto-update failures require manual intervention ([Issue #19840](https://github.com/ollama/ollama/issues/19840)); monitor for fixes.  

*For real-time updates, track the [Ollama GitHub](https://github.com/ollama/ollama).*  

---  
*Style: Technical, actionable, and link-heavy for engineers.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

### LiteLLM Digest (2026-12-13)  
*AI Infrastructure & Model Serving Update*  

---

#### **1. Today's Highlights**  
- **Control Plane Enhancements**: Fleet management gains model/virtual key lifecycle controls ([#55636](https://github.com/BerriAI/litellm/pull/55636)), while MCP OAuth state validation tightens security ([#58123](https://github.com/BerriAI/litellm/pull/58123)).  
- **Agent Change Governance**: Draft workflows for staged agent edits (proposal/review/rollback) enter testing ([#57846](https://github.com/BerriAI/litellm/pull/57846), [#57852](https://github.com/BerriAI/litellm/pull/57852)).  

---

#### **2. Releases & Breaking Changes**  
- **LTS Update**: `v1.108.31` tagged as latest LTS (Docker tag: `ghcr.io/berriai/litellm:lts`) with enhanced Presidio guardrail fixes.  
- **Dev Preview**: `v1.115.0-dev.2` introduces experimental Redis Streams for cross-region spend tracking ([#54061](https://github.com/BerriAI/litellm/pull/54061)).  

---

#### **3. New Model & Hardware Support**  
*(No new models or hardware backends reported today.)*  

---

#### **4. Performance & Optimization**  
- **Router Timeouts**: Sync `Router.completion()` now strictly enforces `total_timeout`, skipping retries that would exceed it ([#57408](https://github.com/BerriAI/litellm/pull/57408)).  
- **vLLM Image Guard**: Callback trims oversized image payloads pre-vLLM, reducing OOMs in multimodal clusters ([#51839](https://github.com/BerriAI/litellm/pull/51839)).  

---

#### **5. Stability & Regressions**  
**Critical (P1):**  
- **Usage Tracking Stalls**: Dec 8th data freeze affects spend dashboards; under investigation ([#58292](https://github.com/BerriAI/litellm/issues/58292)).  
- **Redis Dependency**: SDK-only installs fail on `Router()` due to unconditional `redis` import ([#58247](https://github.com/BerriAI/litellm/issues/58247)).  

**High (P2):**  
- **MCP Tool Execution**: Chat completions drop `require_approval` flag, disabling auto-execution ([#57755](https://github.com/BerriAI/litellm/issues/57755)).  
- **JSON-RPC `id` Collision**: `pass_through_endpoints` strips `id` fields, breaking JSON-RPC 2.0 compliance ([#49479](https://github.com/BerriAI/litellm/issues/49479)).  

**Fixed:**  
- **Mistral Embeddings**: Now respect `output_dimension` parameter ([#58229](https://github.com/BerriAI/litellm/issues/58229), closed).  

---

#### **6. What This Means for Application Developers**  
- **Audit Agent Changes**: Prepare for staged edit workflows in MCP; proposals will require review before deployment ([#57871](https://github.com/BerriAI/litellm/pull/57871)).  
- **Monitor Timeouts**: SDK `Router` calls now fail-fast on timeout; adjust error handling ([#57408](https://github.com/BerriAI/litellm/pull/57408)).  
- **Test JSON-RPC Endpoints**: Verify `id` field persistence if using `pass_through_endpoints` with JSON-RPC.  

---  
*Digest powered by LiteLLM v1.113.4. Verify releases with [Cosign](https://docs.litellm.ai/docs/proxy/cosign).*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest · 2026-12-13  

---

### **Today's Highlights**  
Unsloth released **v0.1.934-beta** with critical Qwen4 GGUF training fixes, achieving **1.4x faster speeds on Kaggle T4s** ([docs](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)). Two major regressions surfaced: **Qwen4-35B-A3B garbled output** ([#23140](https://github.com/unslothai/unsloth/issues/23140)) and **~3x speed drops after updates** on AMD/NVIDIA GPUs ([#22854](https://github.com/unslothai/unsloth/issues/22854), [#22937](https://github.com/unslothai/unsloth/issues/22937)).  

---

### **Releases & Breaking Changes**  
**v0.1.934-beta** ([release notes](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta))  
- Fixed Qwen4 GGUF training pipeline and added runtime monitoring.  
- **Migration note:** Some users report update failures; manual reinstall may be needed ([#23086](https://github.com/unslothai/unsloth/issues/23086)).  

---

### **New Model & Hardware Support**  
- **Qualcomm NPU** support (via llama.cpp+HTP SDK) tested for Snapdragon devices ([#21488](https://github.com/unslothai/unsloth/issues/21488)).  
- **Qwen4-35B-A3B GSQ-RCO quantization** compatibility issues identified ([#23137](https://github.com/unslothai/unsloth/issues/23137)).  

---

### **Performance & Optimization**  
- **Qwen4 GGUF training:** 1.4x speedup on 22GB GPUs (e.g., Kaggle T4s).  
- **MoE LoRA targeting** regex fix prevents unintended expert activation ([PR #23149](https://github.com/unslothai/unsloth/pull/23149)).  
- **GRPO scoring:** Micro-batch window alignment improved ([PR #20391](https://github.com/unslothai/unsloth/pull/20391)).  

---

### **Stability & Regressions**  
**Critical (Fix Pending)**  
1. **Qwen4-35B-A3B garbled output** (Vulkan/ROCm) from token 1 ([#23140](https://github.com/unslothai/unsloth/issues/23140)).  
2. **Speed regressions:** 3x drops post-update on RX 6800 XT/RTX 3060 ([#22854](https://github.com/unslothai/unsloth/issues/22854), [#22937](https://github.com/unslothai/unsloth/issues/22937)).  

**High Severity (Fix in PR)**  
- **GGUF exports failing** on Qwen4 n-gram table sharding ([PR #22983](https://github.com/unslothai/unsloth/pull/22983)).  
- **VRAM overestimates** block small audio.cpp models ([#22815](https://github.com/unslothai/unsloth/issues/22815)).  

---

### **What This Means for Application Developers**  
- **Hold Qwen4-35B-A3B deployments** until garbled output fix lands. Verify speed metrics if using recent Unsloth updates.  
- **Monitor GGUF exports** for Qwen4 models; use PR #22983 workaround if merging LoRAs.  
- **Expect improved MoE fine-tuning** with precise LoRA targeting (PR #23149).  

**For agents:**  
- **Studio RAG** now preserves Ruby text in ODT files ([PR #23202](https://github.com/unslothai/unsloth/pull/23202)) and MathML/audio fallbacks ([PR #23028](https://github.com/unslothai/unsloth/pull/23028)).  
- **Web search replies** no longer splice irrelevant images under headings ([PR #23267](https://github.com/unslothai/unsloth/pull/23267)).  

---  
**Previous Digest:** [2026-12-12](https://github.com/unslothai/unsloth/discussions/22811) | **Feedback:** @danielhanchen

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*