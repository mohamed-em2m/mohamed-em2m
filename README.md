<a name="top"></a>
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1B2A,50:0A3D2E,100:0F5132&height=140&section=header&text=Mohamed%20Emam&fontSize=44&fontColor=4ADE80&fontAlignY=62&desc=AI%20Engineer%20%7C%20LLM%2FVLM%20Systems%20%C2%B7%20Multi-Agent%20%C2%B7%20Generative%20AI&descAlignY=84&descSize=15&descColor=6EE7B7"/>
</p>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=3500&pause=1200&color=4ADE80&center=true&vCenter=true&width=700&height=35&lines=Production+agentic+AI+and+real-time+multimodal+systems;High-throughput+LLM%2FVLM+serving+%C2%B7+RAG+%C2%B7+Rust;Open-source+contributor+%C2%B7+Published+researcher" alt="Typing SVG" />
</div>

<br/>

<div align="center">
  <a href="https://www.linkedin.com/in/mohamed-emam-599970208/"><img src="https://img.shields.io/badge/LinkedIn-0d1b2a?style=for-the-badge&logo=linkedin&logoColor=4ADE80"/></a>
  <a href="mailto:emam200232@gmail.com"><img src="https://img.shields.io/badge/Email-0d1b2a?style=for-the-badge&logo=gmail&logoColor=4ADE80"/></a>
  <a href="https://kaggle.com/elemam"><img src="https://img.shields.io/badge/Kaggle-0d1b2a?style=for-the-badge&logo=kaggle&logoColor=4ADE80"/></a>
  <a href="https://pypi.org/project/dyna-prompt/"><img src="https://img.shields.io/badge/PyPI-dyna--prompt-0d1b2a?style=for-the-badge&logo=pypi&logoColor=4ADE80"/></a>
</div>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=mohamed-em2m&style=flat-square&color=0f5132&label=Profile+Views"/>
  <img src="https://img.shields.io/github/followers/mohamed-em2m?style=flat-square&color=0a3d2e&labelColor=0d1b2a&label=Followers"/>
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#oss-projects">Projects</a> ·
  <a href="#built">Production Work</a> ·
  <a href="#research">Research</a> ·
  <a href="#contrib">Contributions</a> ·
  <a href="#stack">Stack</a> ·
  <a href="#contact">Contact</a>
</p>

---

<a name="about"></a>
## 👋 About

AI Engineer focused on **production agentic AI**, **high-throughput LLM/VLM serving**, and **real-time multimodal systems**. I build the whole path: multi-agent pipelines, low-latency retrieval, speech-to-avatar generation, and self-hosted inference clusters.

- 🎓 B.Sc. Computer Science & AI, Banha University (CGPA 3.5/4.0, graduation project A+)
- 🧠 Focus: **LLMs · VLMs · Agents · RAG · Model serving · Generative AI**
- 📄 Published: **SAGE**, LLM fine-tuning + RAG for multilingual grading (NILES 2026)
- 🌍 Contributor to agentic, memory, and generative AI codebases (browser-use, MuseTalk, autoresearch, and more)

**Experience:** &nbsp; COA Holding (2026) → TechTroll (2025) → VRtualize, Italy (2024–25) → Deeb Realities (2023–24)

---

<a name="oss-projects"></a>
## ⭐ Open-Source Projects

| Project | What it is | Highlights |
|---|---|---|
| **Fast-FLOAT** | Real-time talking-avatar generation, an open-source alternative to third-party avatar APIs | **30 → 90 FPS** on a free Colab T4 (**105 FPS** with TensorRT), ~3 GB VRAM per user, LiveKit/WebRTC voice agents |
| **llmog** | VLM object grounding and auto-annotation | Iterative Detector–Judge loop, sub-patch tiling + NMS, Set-of-Mark prompting, automated YOLO dataset relabeling |
| **MeshForge 3D** | Image → textured `.glb` mesh synthesis | Hunyuan3D-2, custom C++/CUDA rasterizers, containerized with `uv` |
| **[DynaPrompt](https://pypi.org/project/dyna-prompt/)** | LLM prompt management as code | `pip install dyna-prompt` |

---

<a name="built"></a>
## 🚀 Production Work

> *Systems that shipped, with the numbers.*

| Project | What it does | Impact | Stack |
|---|---|---|---|
| 🌍 **Maika** | Multi-agent travel platform: real-time flight, hotel, and destination discovery | Rust retrieval tool: vector queries **<3s**, end-to-end agents **<10s** | `LangGraph` `RAG` `Rust` |
| 🤖 **Deeb Bot** | WhatsApp, Instagram, and Messenger assistant synced with Odoo CRM, built solo | **99.9% uptime** on GCP | `LangGraph` `FastAPI` `BigQuery Vector` |
| 🏛️ **CairoAI** | Regulatory intelligence for Saudi banking: clause-level compliance gap analysis, audit-ready reports | Local inference routing across vLLM, llama.cpp, and SGLang to keep data sovereign | `FastAPI` `vLLM` `SGLang` `OCR` |
| 📞 **Echolyzer** | Call-center QA: fine-tuned LLMs audit Bitrix24 calls for compliance, agent scoring, and anomalies | Live BI dashboard sync | `LLM fine-tuning` `Audio` |
| 📢 **Auto-Camp** | Autonomous ad agents: KPI monitoring, dynamic budgets, targeting optimization | No manual intervention | `LLM Agents` |
| 📝 **Multimodal Grader** | VLM + RAG grading of handwritten answers | **94%** (EN), **86%** (AR), **80%** less manual grading | `VLM` `RAG` `FastAPI` |
| 🎭 **Ava** | Speech-driven photoreal avatar with 7 controllable emotions | **50%+ faster** than diffusion | `Flow Matching` `wav2vec2` |

---

<a name="research"></a>
## 🔬 Research

- **SAGE: Scalable, Adaptive Grading with Efficient LLM Fine-Tuning for English and Arabic Short Answers**, *NILES 2026, Nile University*. **97%** accuracy (EN), **90%** (AR), **0.2277** weighted RMSE on ASAG2024.
- **Leveraging EVA-02 for Robust Very High-Resolution Remote Sensing Scene Classification**, *submitted to 3SCEA 2027*. Up to **95.56%** accuracy and **333.3 FPS** on dual T4 GPUs (UC Merced, NWPU-RESISC45).

---

<a name="contrib"></a>
## 🌐 Open-Source Contributions

| Repository | Contribution |
|---|---|
| **[karpathy/autoresearch](https://github.com/karpathy/autoresearch)** | Single-GPU support via a VRAM lifecycle manager that swaps memory between the agent and training (#621) |
| **[browser-use/browser-use](https://github.com/browser-use/browser-use)** | Fixed execution bugs and improved stability in multi-step web agents (#3499, #3512, #3513) |
| **[TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk)** | FastAPI serving, multi-platform Docker (Linux and Apple Silicon), checkpoint scripts, demo notebooks (#397, #398) |
| **[mistralai/mistral-common](https://github.com/mistralai/mistral-common)** | Standardized API responses, async streaming via `httpx` (#139) |
| **[BAI-LAB/MemoryOS](https://github.com/BAI-LAB/MemoryOS)** | Memory architecture refinements and bug fixes (#22, #23) |
| **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** | Docling parsing, Pydantic validation, `pyproject.toml` packaging (#101) |
| **Lucebox-Hub** (2.6k+ ★) | CORS middleware, health-check probes, defensive 503 guards (#83) |
| **[google/adk-docs](https://github.com/google/adk-docs)** | Clarified MCP client dependencies in Google ADK (#2067) |

---

<a name="stack"></a>
## 🧠 Tech Stack

**🤖 LLM, Agents & Serving**

![LangGraph](https://img.shields.io/badge/LangGraph-0d1b2a?style=flat-square&logoColor=4ADE80)
![LangChain](https://img.shields.io/badge/LangChain-0d1b2a?style=flat-square&logoColor=4ADE80)
![Google ADK](https://img.shields.io/badge/Google_ADK-0d1b2a?style=flat-square&logo=google&logoColor=4ADE80)
![MCP](https://img.shields.io/badge/MCP-0d1b2a?style=flat-square&logoColor=4ADE80)
![RAG](https://img.shields.io/badge/RAG-0d1b2a?style=flat-square&logoColor=4ADE80)
![LoRA/QLoRA](https://img.shields.io/badge/LoRA_%7C_QLoRA_%7C_GRPO-0d1b2a?style=flat-square&logoColor=4ADE80)
![vLLM](https://img.shields.io/badge/vLLM-0d1b2a?style=flat-square&logoColor=4ADE80)
![SGLang](https://img.shields.io/badge/SGLang-0d1b2a?style=flat-square&logoColor=4ADE80)
![llama.cpp](https://img.shields.io/badge/llama.cpp-0d1b2a?style=flat-square&logoColor=4ADE80)
![TensorRT](https://img.shields.io/badge/TensorRT-0d1b2a?style=flat-square&logo=nvidia&logoColor=4ADE80)
![Triton](https://img.shields.io/badge/Triton_Inference_Server-0d1b2a?style=flat-square&logo=nvidia&logoColor=4ADE80)
![ONNX](https://img.shields.io/badge/ONNX-0d1b2a?style=flat-square&logo=onnx&logoColor=4ADE80)

**⚙️ Core**

<p>
  <img src="https://skillicons.dev/icons?i=py,rust,cpp,ts,js,pytorch,fastapi,docker&theme=dark" />
  <br/>
  <img src="https://skillicons.dev/icons?i=gcp,azure,aws,postgres,redis,neo4j,linux,git&theme=dark" />
</p>

**🎙️ Real-time & Generative**

![WebRTC](https://img.shields.io/badge/WebRTC-0d1b2a?style=flat-square&logo=webrtc&logoColor=4ADE80)
![LiveKit](https://img.shields.io/badge/LiveKit-0d1b2a?style=flat-square&logoColor=4ADE80)
![WebSocket](https://img.shields.io/badge/WebSocket-0d1b2a?style=flat-square&logoColor=4ADE80)
![Flow Matching](https://img.shields.io/badge/Flow_Matching-0d1b2a?style=flat-square&logoColor=4ADE80)
![Diffusion](https://img.shields.io/badge/Diffusion-0d1b2a?style=flat-square&logoColor=4ADE80)
![BigQuery Vector](https://img.shields.io/badge/BigQuery_Vector-0d1b2a?style=flat-square&logo=googlebigquery&logoColor=4ADE80)

---

## 🎓 Education & Certifications

**B.Sc. Computer Science & AI**, Banha University (2020–2024) · CGPA 3.5/4.0

<p>
  <img src="https://img.shields.io/badge/ML_Specialization-DeepLearning.AI-0d1b2a?style=flat-square&logo=coursera&logoColor=4ADE80"/>
  <img src="https://img.shields.io/badge/NLP_Specialization-DeepLearning.AI-0d1b2a?style=flat-square&logo=coursera&logoColor=4ADE80"/>
  <img src="https://img.shields.io/badge/React_Developer-DEPI_MCIT-0d1b2a?style=flat-square&logo=react&logoColor=4ADE80"/>
  <img src="https://img.shields.io/badge/Linux_Administration-NTI-0d1b2a?style=flat-square&logo=linux&logoColor=4ADE80"/>
</p>

---

## 📊 GitHub Stats

<details>
<summary><b>Show stats</b></summary>
<br/>
<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=mohamed-em2m&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&border_radius=12&bg_color=0d1b2a&title_color=4ADE80&icon_color=6EE7B7&text_color=a7f3d0" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=mohamed-em2m&layout=compact&langs_count=6&hide_border=true&border_radius=12&bg_color=0d1b2a&title_color=4ADE80&text_color=a7f3d0" height="165"/>
  <br/><br/>
  <img src="https://streak-stats.demolab.com/?user=mohamed-em2m&hide_border=true&border_radius=12&background=0d1b2a&ring=4ADE80&fire=6EE7B7&currStreakLabel=4ADE80&sideLabels=a7f3d0&dates=6b7280" alt="GitHub Streak"/>
</div>
</details>

---

<a name="contact"></a>
## 📬 Let's Talk

Open to **AI engineering roles, research collaborations, and hard problems** in agents, multimodal systems, and LLM serving.

| 📧 Email | 📍 Location | 💼 LinkedIn | 🌐 Kaggle |
|:---:|:---:|:---:|:---:|
| [emam200232@gmail.com](mailto:emam200232@gmail.com) | Cairo, Egypt 🇪🇬 | [mohamed-emam](https://www.linkedin.com/in/mohamed-emam-599970208/) | [elemam](https://kaggle.com/elemam) |

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F5132,50:0A3D2E,100:0D1B2A&height=110&section=footer&text=Let's+Build+Intelligent+Things&fontSize=20&fontColor=4ADE80&fontAlignY=62"/>
</p>

<p align="center"><a href="#top"><img src="https://img.shields.io/badge/Back_to_top-0d1b2a?style=flat-square&logoColor=4ADE80"/></a></p>
