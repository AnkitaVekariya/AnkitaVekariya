<p align="center">
  <img src="assets/banner.svg" alt="Ankita Vekariya, AI/ML Engineer" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=7C3AED&center=true&vCenter=true&width=640&lines=Building+LLM+agents+%26+MCP+servers;Real-time+voice+AI+for+Indian+languages;WhatsApp+AI+agents+that+take+real+orders;Self-hosting+LLMs+with+vLLM+%26+SGLang" alt="Typing tagline" />
</p>

<p align="center">
  <a href="https://ankitavekariya.github.io/ankita-portfolio/"><img src="https://img.shields.io/badge/Portfolio-F5F3FF?style=for-the-badge&logo=githubpages&logoColor=7C3AED" /></a>
  <a href="https://www.linkedin.com/in/ankita4904/"><img src="https://img.shields.io/badge/LinkedIn-ECFEFF?style=for-the-badge&logo=linkedin&logoColor=0891B2" /></a>
  <a href="mailto:vekariyaankita73@gmail.com"><img src="https://img.shields.io/badge/Email-FDF4FF?style=for-the-badge&logo=gmail&logoColor=C026D3" /></a>
  <img src="https://img.shields.io/badge/Open_to-Freelance-DDD6FE?style=for-the-badge" />
</p>

---

## 🧠 `whoami`

```python
class Ankita:
    role        = "AI/ML Developer @ Ankpal Technologies"
    location    = "Ahmedabad, India"
    education   = "B.E. AI & Data Science, LJIET (2026)"
    builds      = ["LLM agents", "MCP servers", "real-time voice AI", "WhatsApp agents"]
    open_source = "8 merged PRs on a real-time voice agent"
    open_to     = "freelance AI projects"
```

---

## 🔓 Open source contributions

<p>
  <img src="https://img.shields.io/badge/merged_PRs-8-8957E5?style=flat-square&logo=github" />
  <img src="https://img.shields.io/badge/focus-real--time_voice_AI-0891B2?style=flat-square" />
</p>

**[nexus-enterprise-agent](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent)**: a real-time voice agent (VAD → STT → LLM → TTS). I fixed latency, streaming and concurrency issues in its voice pipeline.

| PR | What it changed | Merged |
|---|---|---|
| [#11](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/11) | `barge_in_min_speech_ms` now counts only speech when deciding if the user is interrupting | Nov 2026 |
| [#10](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/10) | faster-whisper language detection runs calls in parallel with `num_workers` | Nov 2026 |
| [#8](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/8) | TTS audio streams to the caller chunk by chunk as it is synthesized | Nov 2026 |
| [#7](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/7) | LLM stream keeps being read while earlier sentences are synthesized | Oct 2026 |
| [#6](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/6) | Engine calls moved off the event loop so servers don't stall each other | Oct 2026 |
| [#5](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/5) | TTS sentence splitting only at real sentence boundaries | Oct 2026 |
| [#4](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/4) | Configured TTS voice used for every reply language | Oct 2026 |
| [#3](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pull/3) | gRPC TTS streaming no longer sends the text twice | Oct 2026 |

[See all my merged PRs →](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pulls?q=is%3Apr+author%3AAnkitaVekariya+is%3Amerged)

---

## ⚡ What I build

```mermaid
flowchart LR
    U(["User<br/>voice · WhatsApp · ChatGPT/Claude"]) --> O{"Orchestrator<br/>agent"}
    O --> S["Agent skills<br/>& tools"]
    O --> M[("Persistent<br/>memory")]
    O --> L["Self-hosted LLM<br/>vLLM · SGLang"]
    S --> R(["Action<br/>order placed · answer · report"])
    L --> R
```

- 🤖 **AI agents and MCP servers**: an orchestrator routing to agent skills, with persistent memory and scheduled automations, exposed over MCP so they work inside ChatGPT or Claude
- 💬 **WhatsApp AI agents**: natural-language Q&A and end-to-end ordering, multi-tenant with strict tenant isolation
- 🎙️ **Real-time voice agents**: streaming VAD → STT → LLM → TTS pipelines for Indian languages
- 🚀 **Self-hosted LLM serving**: benchmarking and deploying vLLM and SGLang on throughput, concurrency, TTFT and inter-token latency
- 👁️ **Document and vision AI**: VLM-based auto-annotation, YOLO + OCR for reading product labels

---

## 🧪 Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AnkitaVekariya/Multi-Tenant-WhatsApp-AI-Agent-Platform-for-Real-Estate-Agencies">💬 Multi-Tenant WhatsApp AI Agent</a></h3>
      <p>One deployment serves many real-estate agencies, each with its own WhatsApp number, listings and leads. Tenant isolation enforced at transport and tool layers, covered by 15 isolation tests.</p>
      <sub><code>FastAPI</code> <code>PostgreSQL</code> <code>Twilio</code> <code>LLM tool calling</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AnkitaVekariya/AI-Interviewer-MCP">🎯 AI Interviewer MCP</a></h3>
      <p>Technical-interview agent over Model Context Protocol (SSE). Parses resumes, generates questions and scores answers, with an HR analytics dashboard.</p>
      <sub><code>FastAPI</code> <code>FastMCP</code> <code>PostgreSQL</code> <code>Streamlit</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AnkitaVekariya/computer-archaeology-agent">🔍 Computer Archaeology Agent</a></h3>
      <p>Read-only forensic agent that surveys your filesystem, git repos, processes and packages, ranks findings by novelty and digs into the top one.</p>
      <sub><code>Python</code> <code>uv</code> <code>OpenRouter</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AnkitaVekariya/auto-annotate">🏷️ Auto-Annotate</a></h3>
      <p>Auto-annotates medicine label photos with a Qwen VLM, returning region-level boxes for product name and batch/MRP/expiry.</p>
      <sub><code>Qwen VLM</code> <code>Gradio</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AnkitaVekariya/resume-matcher">📄 Resume Matcher</a></h3>
      <p>Ranks resumes against a job description with semantic similarity and skill matching, on an explainable dashboard.</p>
      <sub><code>SentenceTransformers</code> <code>Flask</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AnkitaVekariya/linkedin-ai-writing-assistant">✍️ LinkedIn AI Writing Assistant</a></h3>
      <p>Generates LinkedIn posts by topic, tone and writing style using few-shot prompting.</p>
      <sub><code>LLMs</code> <code>Streamlit</code> <code>SQLite</code></sub>
    </td>
  </tr>
</table>

---

## 🛠️ Tech stack

**GenAI and agents**<br/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/MCP-EDE9FE?style=for-the-badge&logo=modelcontextprotocol&logoColor=6D28D9" />
<img src="https://img.shields.io/badge/RAG-DDD6FE?style=for-the-badge" />
<img src="https://img.shields.io/badge/Multi--Agent-DDD6FE?style=for-the-badge" />
<img src="https://img.shields.io/badge/Vector_DBs-DDD6FE?style=for-the-badge" />

**LLM serving**<br/>
<img src="https://img.shields.io/badge/vLLM-EDE9FE?style=for-the-badge" />
<img src="https://img.shields.io/badge/SGLang-EDE9FE?style=for-the-badge" />
<img src="https://img.shields.io/badge/LiteLLM-EDE9FE?style=for-the-badge" />
<img src="https://img.shields.io/badge/AWQ_%2F_FP8-EDE9FE?style=for-the-badge" />

**Speech and vision**<br/>
<img src="https://img.shields.io/badge/VAD_%E2%86%92_STT_%E2%86%92_TTS-CFFAFE?style=for-the-badge" />
<img src="https://img.shields.io/badge/YOLO-CFFAFE?style=for-the-badge" />
<img src="https://img.shields.io/badge/OCR-CFFAFE?style=for-the-badge" />
<img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" />
<img src="https://img.shields.io/badge/CVAT_%2B_Nuclio-CFFAFE?style=for-the-badge" />

**ML and deep learning**<br/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />

**Languages, backend and data**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
<img src="https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />

**Tools**<br/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logoColor=black" />

---

<p align="center">
  <b>Have an AI agent, voice bot or WhatsApp automation in mind? Let's build it.</b><br/><br/>
  <a href="mailto:vekariyaankita73@gmail.com"><img src="https://img.shields.io/badge/Let's_talk-7C3AED?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>
