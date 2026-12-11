# ArXiv AI Research Digest 2026-12-11

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-11 11:47 UTC

---

# ArXiv AI Research Digest — 2026-12-11  

---

## **Today's Highlights**  
Recursive self-improvement (RSI) gains traction with benchmarks like **Mini-Frontier-Lab**, testing agentic automation of AI research. Multimodal reasoning advances in **MI-MMSearch**, revealing limitations in shallow reasoning despite tool-augmented MLLMs. Physical plausibility emerges as a key challenge, addressed by **SoPhy** (video generation) and **PhysHow** (procedural knowledge grounding). Trustworthiness concerns surface in **Smoke on the AI Waters**, questioning alignment legitimacy beyond technical control, while **DocTwin** tackles generative document forgery detection through paired datasets.  

---

## **Key Papers**  

### 🧠 **Large Language Models**  

| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM](http://arxiv.org/abs/2612.17241v1) | Yi-Chia Chen et al. | Fully open 32B-parameter model achieving IMO-medalist-level math reasoning; pioneers transparency with released data, code, and checkpoints. |  
| [ATLAS: Agentic ASR Tuning for Research Labor Scaling](http://arxiv.org/abs/2612.17287v1) | Masao Someki et al. | Reduces human trial-and-error for low-resource ASR adaptation using agentic automation. |  
| [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](http://arxiv.org/abs/2612.17155v1) | Thomas Anato et al. | Theorizes Transformers' ability to learn functions with varying smoothness in-context, broadening their regression applicability. |  

### 🤖 **Agents & Reasoning**  

| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1) | Jiacheng Zhu et al. | Probes RSI scalability by benchmarking agentic AI research automation with constrained resources. |  
| [Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](http://arxiv.org/abs/2612.17231v1) | Akshat Pandey et al. | Replaces heavyweight reviewers with typed plans for efficient tool-call verification in multi-step tasks. |  
| [Intervened Partial Replay for Multi-Turn Agent Trajectory Repair](http://arxiv.org/abs/2612.17271v1) | Hanav Modasiya et al. | Introduces trajectory repair for agents failing in long-horizon tasks, reducing manual fixes. |  

### 🔧 **Methods & Frameworks**  

| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [SoPhy: Physically Plausible Video Generation via Self-Distillation](http://arxiv.org/abs/2612.17344v1) | Md Haider Zama et al. | Uses self-distillation to align video diffusion models with physical motion priors. |  
| [Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](http://arxiv.org/abs/2612.17340v1) | Alejandro J. Garza et al. | Predicts electron densities for molecular properties, bypassing costly ab initio methods. |  
| [PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training](http://arxiv.org/abs/2612.17260v1) | Artavazd Maranjyan et al. | Accelerates large-batch training via asynchronous pipelines, improving optimizer update frequency. |  

### 📊 **Applications**  

| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [MatterGen2: Inverse design of inorganic materials with up to 100 atoms](http://arxiv.org/abs/2612.17224v1) | Daniel Zügner et al. | Diffusion model generates stable, symmetric inorganic materials, scaling to 100-atom structures. |  
| [RealHDR: AIGC-Synthesized Realistic Degradations for Color Historical Document Restoration](http://arxiv.org/abs/2612.17201v1) | Huiguo He et al. | Uses AI-generated degradations and radical-aware DiTs for authentic document restoration. |  
| [Learning Acoustic Scene Decomposition](http://arxiv.org/abs/2612.17263v1) | Yiduo Hao et al. | Separates audio into dry sources and RIRs, enabling precise acoustic scene editing. |  

---

## **Research Trend Signal**  
Today’s submissions highlight three converging directions:  
1. **Agentic Automation**: From RSI benchmarks (*Mini-Frontier-Lab*) to ASR tuning (*ATLAS*), agents are increasingly tasked with meta-research and labor scaling, but require robust trajectory repair (*Intervened Partial Replay*).  
2. **Physical Grounding**: Video (*SoPhy*), procedural knowledge (*PhysHow*), and material design (*MatterGen2*) demand alignment with real-world constraints, moving beyond pixel/parameter optimization.  
3. **Trust & Transparency**: Open-weight models (*FM-Pochi-32B*) and document forgery detection (*DocTwin*) address generative misuse, while *Smoke on the AI Waters* critiques alignment governance.  

---

## **Worth Deep Reading**  
1. **[FM-Pochi-32B](http://arxiv.org/abs/2612.17241v1)**  
   *Why*: A rare fully open model (weights, data, code) achieving expert-level math reasoning, setting a transparency precedent for frontier-model research.  

2. **[SoPhy](http://arxiv.org/abs/2612.17344v1)**  
   *Why*: Tackles the critical yet understudied gap in video diffusion models—physical plausibility—via self-distillation, with implications for robotics/simulation.  

---  
*Digest generated by an AI research analyst. Follow trends at [ArXiv](https://arxiv.org/).*

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*