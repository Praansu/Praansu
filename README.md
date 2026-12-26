<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Praansu/Praansu/main/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Praansu/Praansu/main/header-light.svg">
  <img alt="Praansu Karmacharya, ML/AI engineering, Kathmandu Nepal" src="https://raw.githubusercontent.com/Praansu/Praansu/main/header-light.svg">
</picture>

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
  Can 1B–9B open-source models actually work as agents? 45 tasks (31 capability, 14
  reliability), nine models, about 855 trials. Headline result: bigger was not more
  reliable. Qwen2.5-Coder 7B scored 85% composite reliability, Gemma2 9B scored 15%.
  Full tables in the repo's RESULTS.md.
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
  PyTorch ResNet-18 sorting bus, car, motorcycle and truck, served behind a FastAPI API.
  Honest note: re-running the released weights on my labelled set gives 50.4%, so the repo
  now publishes the confusion matrix instead of the original training-split number.
  `PyTorch · ResNet-18 · FastAPI · Docker`

- **[ParkX](https://github.com/Praansu/ParkX)** —
  Smart parking across ESP32 sensors, a FastAPI backend and a live dashboard, with tests.
  The chatbot runs on local Ollama with Groq fallback. No guardrails on it yet, and the
  repo says so.
  `ESP32 · FastAPI · Ollama · Groq`

- **[PDF Chat RAG](https://github.com/Praansu/pdf-chat-rag)** —
  Upload a PDF and ask it questions; answers stream token by token. Added document
  management and delete-docs after re-uploading the same file ten times.
  `FastAPI · PyMuPDF · ChromaDB`

- **[Health Guard ML](https://github.com/Praansu/health-guard-ml)** —
  Heart-disease prediction with XGBoost + SHAP so the model explains itself.
  Single-split accuracy 0.87, cross-validated 0.79. Numbers in the repo.
  `XGBoost · SHAP · scikit-learn`

- **[Demand Predictor ML](https://github.com/Praansu/demand-predictor-ml)** —
  Parking-occupancy forecasting: synthetic data, lag/rolling/cyclical features, and a
  Linear vs Random Forest vs XGBoost comparison. XGBoost reached R² 0.94 on a
  chronological split after I found and fixed a feature-leakage bug (written up in the repo).
  `Python · scikit-learn · XGBoost`

- **[Eco-Verda](https://github.com/Praansu/eco-verda)** —
  Full-stack eco store in Next.js, TypeScript and Prisma: auth, database cart, orders,
  and Stripe checkout with a signed webhook. Live demo at
  [eco-verda.vercel.app](https://eco-verda.vercel.app) (payments run in demo mode
  until Stripe keys are added).
  `Next.js · TypeScript · Prisma · PostgreSQL · Stripe`

Also: a [vehicle labelling tool](https://github.com/Praansu/vehicle-labeling-tool),
a [QGIS batch extraction pipeline](https://github.com/Praansu/qgis-batch-extraction),
and a [career stability analyser](https://github.com/Praansu/career-stability-analyzer).

## Tech stack

- **Languages:** Python, TypeScript, Java, C++
- **ML:** PyTorch, XGBoost, scikit-learn, SHAP, OpenCV, nnU-Net
- **LLM / agents:** RAG, ChromaDB, custom ReAct agent loops, tool-calling, Ollama, Groq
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
