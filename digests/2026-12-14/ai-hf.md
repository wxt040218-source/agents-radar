# Hugging Face 热门模型周报 2026-12-14

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-14 10:12 UTC

---

# Hugging Face 热门模型日报 | 2026-12-14  

## **今日亮点**  
Hugging Face Hub 当前由 **Qwen4-35B-A3B** 系列模型主导，其多种量化版本（GGUF）及未经审查的微调变体占据了下载榜前列。**Lightricks/LTX-2.5** 以最高点赞数成为焦点，凸显市场对视频生成工具的旺盛需求。**Ideogram-4.6-dev** 及其 ComfyUI 变体持续推动图像编辑领域的创新，而 **Cohere的transcribe-2.0** 系列模型则反映了对轻量级语音识别方案的关注升温。亚马逊的 **Amazon-FMR/Ergo** 与百度的 **Baidu-Unlimited-SVG** 等商业模型入选，表明企业持续加码开放权重模型发布。  

---

## **热门模型**  

### 🧠 语言模型  

| 模型 | 作者 | 点赞数 | 下载量 | 简介 |  
| :--- | :--- | ---: | ---: | :--- |  
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,417 | 290,818 | 350亿参数混合专家模型，擅长图文多模态任务，Apache 2.0协议与强大跨模态能力是其热门主因 |  
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,495 | 10,420 | 专为文本生成优化的30亿参数紧凑模型，因高效能与低资源需求受追捧 |  
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 3,150 | 51,784 | 亚马逊对话型大语言模型，以为低延迟对话系统设计的人体工学架构著称 |  
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 423 | 3,366 | 专注土耳其语处理的90亿参数模型，在小语种NLP社群引发关注 |  

### 🎨 多模态与生成  

| 模型 | 作者 | 点赞数 | 下载量 | 简介 |  
| :--- | :--- | ---: | ---: | :--- |  
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,529 | 3,179,986 | 领跑视频生成领域，其文生视频/图生视频管线反映创意工具市场需求爆发 |  
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,040 | 6,432 | 具备强大扩散能力的尖端图像编辑模型，受艺术创作流程青睐 |  
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 677 | 0 | 面向数字人的新型视频编辑器，虽未开放下载已引发期待 |  
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 646 | 3,428 | 高速文生音频模型，因实时音乐生成能力获关注 |  

### 🔧 垂直领域模型  

| 模型 | 作者 | 点赞数 | 下载量 | 简介 |  
| :--- | :--- | ---: | ---: | :--- |  
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | 381 | 35,262 | 将脑电/功能磁共振数据解码为文本，拓展神经科技应用边界 |  
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | 293 | 572 | 稀疏视角3D场景重建工具，虽处实验阶段但展现AR/VR潜力 |  
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 273 | 944 | 专注机器人GUI/浏览器自动化的视觉语言行动模型，小众但增长显著 |  

### 📦 微调与量化  

| 模型 | 作者 | 点赞数 | 下载量 | 简介 |  
| :--- | :--- | ---: | ---: | :--- |  
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,807 | 28,462,711 | 下载量最高的GGUF变体，为本地推理优化效能 |  
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,529 | 10,046,735 | 未经审查的Qwen4微调，在开放场景应用中广受欢迎 |  
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,174 | 5,609,525 | 激进量化与开放调优结合的GGUF版本，平衡体积与性能 |  

---

## **生态信号**  
**Qwen4-35B-A3B** 生态系占据绝对优势，其变体包揽Top30中的9席，宽松许可与混合专家架构是关键推手。GGUF量化模型（如unsloth变体2800万下载量）主导下载榜，显示边缘计算需求旺盛。Cohere、亚马逊等企业持续推出轻量级垂直模型（如 **cohere-transcribe-2.0-nano**），而开放权重的视频生成工具（如 **LTX-2.5**）受欢迎度已超越图像类。未经审查的微调模型持续走热，体现社群对低限制模型的强烈兴趣。  

## **推荐探索**  
1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 下载量突破310万的视频生成标杆  
2. **[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)** — 具有辅助应用潜力的神经科技前沿模型  
3. **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — 融合Qwen4性能与量化效率的本地部署优选方案

---
*本日报由 [agents-radar](https://github.com/wxt040218-source/agents-radar) 自动生成。*