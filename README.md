# Hi, I'm Ankita 👋

AI/ML engineer from Ahmedabad, India. I build agentic AI systems that run in production: LLM agents, MCP servers, real-time voice bots and WhatsApp agents.

- Currently an **AI/ML Developer Trainee at Ankpal Technologies**
- B.E. in AI and Data Science, L.J. Institute of Engineering and Technology (2026)
- **Open to freelance projects**: AI agents, WhatsApp bots, voice agents, MCP servers

---

## What I build

- **AI agents and MCP servers**: multi-agent systems with an orchestrator, persistent memory and scheduled automations, exposed over MCP so they work inside ChatGPT or Claude
- **WhatsApp AI agents**: natural-language Q&A and end-to-end ordering, multi-tenant with strict tenant isolation
- **Real-time voice agents**: streaming VAD → STT → LLM → TTS pipelines for Indian languages
- **Self-hosted LLM serving**: benchmarking and deploying vLLM and SGLang (throughput, concurrency, TTFT, inter-token latency)
- **Document and vision AI**: VLM-based auto-annotation, YOLO + OCR for reading product labels

---

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [Multi-Tenant WhatsApp AI Agent Platform](https://github.com/AnkitaVekariya/Multi-Tenant-WhatsApp-AI-Agent-Platform-for-Real-Estate-Agencies) | One deployment serves many real-estate agencies, each with its own WhatsApp number, listings and leads. Tenant isolation enforced at transport and tool layers, covered by 15 isolation tests. | FastAPI, PostgreSQL, Twilio, LLM tool calling |
| [AI Interviewer MCP](https://github.com/AnkitaVekariya/AI-Interviewer-MCP) | Technical-interview agent over Model Context Protocol (SSE). Parses resumes, generates questions, scores answers, with an HR analytics dashboard. | FastAPI, FastMCP, PostgreSQL, Streamlit |
| [Computer Archaeology Agent](https://github.com/AnkitaVekariya/computer-archaeology-agent) | Read-only forensic agent that surveys your filesystem, git repos, processes and packages, ranks findings by novelty and digs into the top one. | Python, uv, OpenRouter |
| [Auto-Annotate](https://github.com/AnkitaVekariya/auto-annotate) | Auto-annotates medicine label photos with a Qwen VLM, returning region-level boxes for product name and batch/MRP/expiry. | Qwen VLM, Gradio |
| [Resume Matcher](https://github.com/AnkitaVekariya/resume-matcher) | Ranks resumes against a job description with semantic similarity and skill matching, on an explainable dashboard. | SentenceTransformers, Flask |
| [LinkedIn AI Writing Assistant](https://github.com/AnkitaVekariya/linkedin-ai-writing-assistant) | Generates LinkedIn posts by topic, tone and writing style using few-shot prompting. | LLMs, Streamlit, SQLite |

---

## Open source

- **[nexus-enterprise-agent](https://github.com/gowrav-vishwakarma/nexus-enterprise-agent/pulls?q=is%3Apr+author%3AAnkitaVekariya+is%3Amerged)**: 8 merged PRs on the real-time voice pipeline, including streaming TTS audio as it is synthesized, reading the LLM stream while sentences are synthesized, moving engine calls off the event loop, and running faster-whisper language ID in parallel.

---

## Tech stack

- **Languages and databases:** Python, SQL, PostgreSQL, SQLite, Java
- **GenAI and agents:** LLMs, multi-agent systems, MCP, RAG, LangChain, vector databases, prompt engineering
- **LLM serving:** vLLM, SGLang, LiteLLM, AWQ/FP8 quantization
- **Speech and vision:** VAD, STT, TTS, YOLO, OCR, ONNX, CVAT, Nuclio
- **ML/DL:** scikit-learn, TensorFlow, Hugging Face Transformers, SentenceTransformers
- **Backend and frontend:** FastAPI, Flask, NestJS, Vue.js, Streamlit, Twilio
- **Tools:** Git, Linux, Jupyter, Power BI

---

## Get in touch

[Portfolio](https://ankitavekariya.github.io/ankita-portfolio/) · [LinkedIn](https://www.linkedin.com/in/ankita4904/) · [Email](mailto:vekariyaankita73@gmail.com)
