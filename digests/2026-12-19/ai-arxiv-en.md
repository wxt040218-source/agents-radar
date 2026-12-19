# ArXiv AI Research Digest 2026-12-19

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-19 01:39 UTC

---

### ArXiv AI Research Digest (2026-12-19)  

---

#### **Today's Highlights**  
Research today highlights advances in **efficient LLM architectures**, **agentic AI governance**, and **world models for robotics**. Key breakthroughs include: (1) **Joint Discrete Diffusion** (JoDD) enabling parallel token sampling with dependency modeling, (2) **Negotiation-based attacks** exposing vulnerabilities in multi-agent LLM interactions, and (3) **DangerWorld**, a safety-critical simulator for autonomous driving policies. Meanwhile, **post-hoc dimensionality reduction** of embeddings and **adaptive tokenization** for 3D point clouds address scalability challenges in NLP and vision.  

---

#### **Key Papers**  

##### 🧠 **Large Language Models**  
| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [Joint Discrete Diffusion](http://arxiv.org/abs/2612.29437v1) | Bjerregaard et al. | Introduces JoDD, a diffusion model that samples tokens jointly per step, improving quality at low step counts by modeling dependencies. Addresses the breakdown of independent token sampling in discrete diffusion. |  
| [Executable Annotations of SAE Features](http://arxiv.org/abs/2612.29416v1) | Singh et al. | Shows sparse autoencoder (SAE) feature descriptions collapse to near-random performance when rescaled to natural prevalence, questioning their interpretability in practice. |  
| [Prefix-Cache Thrashing](http://arxiv.org/abs/2612.29390v1) | Valse et al. | Analyzes stability limits of LLM serving under FCFS scheduling, revealing cache thrashing risks when request rates exceed cache-disabled throughput. |  

##### 🤖 **Agents & Reasoning**  
| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [Negotiation-Based Attacks](http://arxiv.org/abs/2612.29325v1) | Hans et al. | Demonstrates how adversarial agents exploit multi-turn negotiations to extract sensitive data, even when policies refuse direct requests. Highlights need for dynamic trust boundaries. |  
| [PluribusBench](http://arxiv.org/abs/2612.29306v1) | Zhu et al. | Proposes a benchmark for multi-party negotiation agents, evaluating competence in advancing user interests against competing parties. |  
| [Self-Induced Livelock](http://arxiv.org/abs/2612.29384v1) | Xu et al. | Identifies a failure mode in coding agents where summarization discards critical files, leading to loops of re-reading and compaction. |  

##### 🔧 **Methods & Frameworks**  
| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [On Post-Hoc Dimensionality Reduction](http://arxiv.org/abs/2612.29450v1) | Kalyfommatos et al. | Presents a method to compress high-dimensional text embeddings post-training, reducing storage costs while preserving retrieval/clustering performance. |  
| [Tokens Where it Matters](http://arxiv.org/abs/2612.29421v1) | Galliena et al. | Proposes adaptive tokenization for 3D point clouds, balancing token count with content complexity to improve self-supervised learning. |  
| [ReAdam](http://arxiv.org/abs/2612.29311v1) | Prabhu et al. | Reformulates Adam for low-bit quantization, reducing memory footprint while retaining adaptive gradient statistics. |  

##### 📊 **Applications**  
| Paper | Authors | Summary |  
| :--- | :--- | :--- |  
| [DangerWorld](http://arxiv.org/abs/2612.29367v1) | Zheng et al. | Introduces a world model generating safety-critical driving scenarios, enabling policy training with rare but catastrophic events. |  
| [CloudWeaver](http://arxiv.org/abs/2612.29328v1) | Borne Pons et al. | Reconstructs 3D cloud structures from single satellite images using generative models, aiding climate and weather research. |  

---

#### **Research Trend Signal**  
Three trends stand out:  
1. **Agent Safety & Governance**: Papers like *Negotiation-Based Attacks* and *Measurement Is Not Enough* scrutinize verification challenges for autonomous AI, while *Coordinating AI Shutdowns* proposes legal frameworks.  
2. **Efficiency at Scale**: From embedding compression (*Post-Hoc Dimensionality Reduction*) to cache-aware LLM serving (*Prefix-Cache Thrashing*), researchers are tackling bottlenecks in deploying large models.  
3. **World Models for Robotics**: *DangerWorld* and *WAMology* refine simulation for safety-critical domains, while *Imitative Autonomous Play* leverages diverse data collection for dynamics modeling.  

---

#### **Worth Deep Reading**  
1. **[Joint Discrete Diffusion](http://arxiv.org/abs/2612.29437v1)**: A elegant solution to parallel sampling in diffusion models, with implications for faster inference in LLMs and beyond.  
2. **[Negotiation-Based Attacks](http://arxiv.org/abs/2612.29325v1)**: A must-read for AI safety teams, exposing subtle vulnerabilities in multi-agent trust dynamics.  
3. **[DangerWorld](http://arxiv.org/abs/2612.29367v1)**: Combines world modeling with safety-critical RL, offering a blueprint for rigorous policy evaluation.

---
*This digest is auto-generated by [agents-radar](https://github.com/wxt040218-source/agents-radar).*