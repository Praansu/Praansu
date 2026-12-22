# Praansu Karmacharya

> I build ML models and the products around them.
> Things break. I fix them. I ship what works.

I'm Praansu — a CS student at Islington College, Kathmandu (class of 2028), and an AI
developer intern at Aviyaan Tech. I work across the whole stack: PyTorch training loops,
RAG pipelines, agent tool-calling, and the FastAPI / Next.js layers that ship them.

At Aviyaan Tech I work on ensemble methods for traffic-count estimation and
road-damage segmentation. Before that I taught myself deep learning from scratch
and kept building until something worked.

Portfolio: [praansu.github.io](https://praansu.github.io) · Email: praansu12@gmail.com

## Featured work

- **[Small Agent Reliability](https://github.com/Praansu/small-agent-reliability)** —
  Testing whether 3B–9B open-source models can actually work as agents. Fourteen tasks;
  they kept breaking in weird ways, so the repo documents the failures, not just the wins.
  `Python · LLM eval · tool-calling`

- **[nnU-Net Road Crack Segmentation](https://github.com/Praansu/nnunet-road-cracks)** —
  A one-click nnU-Net v2 package for road crack and pavement distress segmentation:
  dataset preparation, training, prediction, and result export. Built for non-technical users.
  `PyTorch · nnU-Net v2 · OpenCV`

- **[AI Research Agent](https://github.com/Praansu/ai-research-agent)** —
  A custom agent loop, no LangChain. Routes between local docs (ChromaDB) and web search
  by itself, streaming every tool call live. Spent two days on a bug where it kept calling
  the wrong tool — the system prompt was too vague.
  `Python · FastAPI · ChromaDB · SSE`

- **[Vehicle Image Classifier](https://github.com/Praansu/vehicle-image-classifier)** —
  PyTorch ResNet-18 sorting bus, car, bike and truck at around 90% on a 400-image set I
  labelled myself (with my own labelling tool). Served behind FastAPI, containerized.
  `PyTorch · ResNet-18 · FastAPI · Docker`

- **[ParkX](https://github.com/Praansu/ParkX)** —
  Smart parking across ESP32, FastAPI and a dashboard. Local Ollama chatbot with Groq
  fallback, guardrailed to parking questions only.
  `ESP32 · FastAPI · Ollama · Groq`

- **[PDF Chat RAG](https://github.com/Praansu/pdf-chat-rag)** —
  Upload a PDF and ask it questions; answers stream token by token. Added document
  management and delete-docs after re-uploading the same file ten times.
  `FastAPI · PyMuPDF · ChromaDB`

- **[Health Guard ML](https://github.com/Praansu/health-guard-ml)** —
  Heart-disease prediction with XGBoost + SHAP so the model explains itself.
  Still an honest work in progress.
  `XGBoost · SHAP · scikit-learn`

- **[Demand Predictor ML](https://github.com/Praansu/demand-predictor-ml)** —
  Parking-occupancy forecasting: synthetic data, lag/rolling/cyclical features, and a
  Linear vs Random Forest vs XGBoost comparison.
  `Python · scikit-learn · XGBoost`

Also: [Eco-Verda](https://github.com/Praansu/eco-verda) (a Next.js store I built to learn
the stack properly — Stripe webhooks took two attempts), a
[vehicle labelling tool](https://github.com/Praansu/vehicle-labeling-tool),
a [QGIS batch extraction pipeline](https://github.com/Praansu/qgis-batch-extraction),
and a [career stability analyser](https://github.com/Praansu/career-stability-analyzer).

## Research & experiments

- **small-agent-reliability** — can small models (3B–9B) work as agents? Behavioral
  testing across 14 tasks, with the failures written up.
- **health-guard-ml** — interpretable heart-disease prediction (XGBoost + SHAP).
- **demand-predictor-ml** — time-series forecasting experiments on parking occupancy.

## Tech stack

- **Languages:** Python, TypeScript, Java, C++
- **ML:** PyTorch, XGBoost, scikit-learn, SHAP, OpenCV, nnU-Net
- **LLM / agents:** RAG, ChromaDB, LangChain, tool-calling, Ollama, Groq
- **Backend & web:** FastAPI, Flask, Next.js, Prisma, Streamlit
- **Hardware & data:** ESP32, Docker, SQLite, Pandas / NumPy, QGIS

## Currently

- Interning at Aviyaan Tech (traffic-count ensembles, road-damage segmentation)
- BSc Computing with AI at Islington College, class of 2028
- Running the small-agent reliability experiments

## Connect

- Portfolio: https://praansu.github.io
- LinkedIn: https://www.linkedin.com/in/praansu-karmacharya-694944368
- Email: praansu12@gmail.com
