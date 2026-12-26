<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Praansu/Praansu/main/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Praansu/Praansu/main/header-light.svg">
  <img alt="Praansu Karmacharya, ML/AI engineering, Kathmandu Nepal" src="https://raw.githubusercontent.com/Praansu/Praansu/main/header-light.svg">
</picture>

> I build ML models and the products around them.
> Things break. I fix them. I ship what works.

I'm Praansu, a CS student at Islington College, Kathmandu (class of 2028). I work across the
whole stack: PyTorch training loops, RAG pipelines and agent tool-calling on the ML side,
FastAPI and Next.js on the product side, and the odd ESP32 when hardware gets involved.

Before coding full-time I taught myself deep learning from scratch and kept building until
something worked. Most of what's below is that process, in public: real numbers, including
the ones that came out worse than I hoped.

**Portfolio:** [praansu.github.io](https://praansu.github.io) · **Email:** praansu12@gmail.com

---

## Featured work

| Project | What it is | Stack | Proof |
| --- | --- | --- | --- |
| [Small Agent Reliability](https://github.com/Praansu/small-agent-reliability) | Can 1B–9B open models work as agents? 45 tasks, 9 models, ~855 trials. Bigger was **not** more reliable: Qwen2.5-Coder 7B 85% composite, Gemma2 9B 15% | Python · LLM eval · tool-calling | [RESULTS.md](https://github.com/Praansu/small-agent-reliability/blob/main/RESULTS.md) |
| [nnU-Net Road Cracks](https://github.com/Praansu/nnunet-road-cracks) | One-click nnU-Net v2 package for pavement crack segmentation, built for non-technical users | PyTorch · nnU-Net · OpenCV | [result sheets](https://github.com/Praansu/nnunet-road-cracks) |
| [AI Research Agent](https://github.com/Praansu/ai-research-agent) | Custom agent loop (no LangChain) routing between local docs and web search, streaming every tool call | FastAPI · ChromaDB · SSE | [demo GIF](https://github.com/Praansu/ai-research-agent) |
| [Eco-Verda](https://github.com/Praansu/eco-verda) | Full-stack eco store: auth, database cart, orders, Stripe checkout with signed webhook | Next.js · TypeScript · Prisma · PostgreSQL | [live demo](https://eco-verda.vercel.app) |
| [ParkX](https://github.com/Praansu/ParkX) | Smart parking: ESP32 sensors, FastAPI backend, live dashboard, payments, tests. Chatbot has no guardrails yet, and the repo says so | ESP32 · FastAPI · Ollama · Groq | [dashboard shot](https://github.com/Praansu/ParkX) |
| [PDF Chat RAG](https://github.com/Praansu/pdf-chat-rag) | Upload a PDF, ask questions, answers stream token by token with page citations | FastAPI · PyMuPDF · ChromaDB | [demo GIF](https://github.com/Praansu/pdf-chat-rag) |
| [Vehicle Classifier](https://github.com/Praansu/vehicle-image-classifier) | ResNet-18 over bus/car/motorcycle/truck behind a FastAPI API. Honest note: released weights re-evaluate at **50.4%**, confusion matrix published in repo | PyTorch · ResNet-18 · FastAPI | [confusion matrix](https://github.com/Praansu/vehicle-image-classifier) |
| [Health Guard ML](https://github.com/Praansu/health-guard-ml) | Heart-disease prediction with XGBoost + SHAP. Single-split 0.87, cross-validated 0.79 | XGBoost · SHAP · scikit-learn | results in repo |
| [Demand Predictor](https://github.com/Praansu/demand-predictor-ml) | Parking occupancy forecasting; XGBoost R² 0.94 after I found and fixed a feature-leakage bug (written up in repo) | scikit-learn · XGBoost | results in repo |

Also: a [vehicle labelling tool](https://github.com/Praansu/vehicle-labeling-tool),
a [QGIS batch extraction pipeline](https://github.com/Praansu/qgis-batch-extraction), and a
[career stability analyser](https://github.com/Praansu/career-stability-analyzer).

---

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | Python · TypeScript · Java · C++ |
| ML | PyTorch · XGBoost · scikit-learn · SHAP · OpenCV · nnU-Net |
| LLM / agents | RAG · ChromaDB · custom ReAct loops · tool-calling · Ollama · Groq |
| Backend & web | FastAPI · Flask · Next.js · Prisma · Streamlit |
| Hardware & data | ESP32 · Docker · SQLite · Pandas / NumPy · QGIS |

---

## Currently

- BSc Computing with AI at Islington College, class of 2028
- Running the small-agent reliability experiments (next: a documented reproducible rerun)
- Improving these repos in public, a little most days

## Connect

- **Portfolio:** https://praansu.github.io
- **LinkedIn:** https://www.linkedin.com/in/praansu-karmacharya-694944368
- **Email:** praansu12@gmail.com
