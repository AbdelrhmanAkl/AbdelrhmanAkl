<div align="center">

# Abdelrahman Akl

**AI Engineer** · Agentic Systems · RAG · Applied NLP

Egypt &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/abdelrahmanakl/) &nbsp;|&nbsp; [Email](mailto:abdoakl441@gmail.com) &nbsp;|&nbsp; [All Repositories](https://github.com/AbdelrhmanAkl?tab=repositories)

</div>

---

I design and ship end-to-end AI systems—from retrieval pipelines and fine-tuned models to REST APIs and deployed web interfaces. Most of my work focuses on **multi-agent workflows**, **evidence-grounded RAG**, and **hybrid architectures** where deterministic logic constrains LLM reasoning so outputs remain auditable and reliable.

Currently teaching AI & Machine Learning at **eYouth**, while building applied agentic systems with **Sprints** and **ZAWOLF.AI**.

---

### System Pattern — ORACLE-X Architecture

My flagship engine separates deterministic decision logic from LLM synthesis across six sequential stages, persisted in SQLite and served via FastAPI:

```mermaid
flowchart LR
    A["Input Signals"] --> B["DETECT"]
    B --> C["INVESTIGATE"]
    C --> D["DEBATE"]
    D --> E["SIMULATE"]
    E --> F["DECIDE"]
    F --> G["VALIDATE & REMEMBER"]
    G --> H["FastAPI / Streamlit"]
```

---

### Selected Systems

**[ORACLE-X](https://github.com/AbdelrhmanAkl/ORACLE-X)** — *Autonomous Decision Intelligence Engine* · [Live](https://oracle-x.streamlit.app/)
- **Problem:** Pure LLM recommendations hallucinate and cannot be audited in operational environments.
- **Approach:** Built a 6-stage multi-agent workflow combining root-cause analysis (RCA), scenario simulation, and deterministic decision checks with LLM-powered interpretation and validation.
- **Engineering:** `Python` · `FastAPI` · `Groq API` · `Pandas` · `NumPy` · `SQLite` · `Streamlit` · `pytest`

**[AI CFO](https://github.com/AbdelrhmanAkl/AI-CFO-Financial-Intelligence)** — *Multi-Agent Financial Intelligence* · [Live](https://ai-cfo-financial-intelligence.streamlit.app/)
- **Problem:** Financial risk detection and forecasting require both structured numerical accuracy and narrative synthesis.
- **Approach:** Coordinated specialized agents via LangGraph over structured SQL data to analyze statements, flag anomalies, and generate forecasts.
- **Engineering:** `LangGraph` · `SQL` · `LLMs` · `Streamlit`

**[SQLAgent-AI](https://github.com/AbdelrhmanAkl/SQLAgent-AI)** — *Natural Language to SQL & Analytics*
- **Problem:** Non-technical stakeholders struggle to extract ad-hoc metrics and visuals from relational databases.
- **Approach:** Designed a LangGraph-driven query agent translating plain-language questions into executable SQL with automated result visualization.
- **Engineering:** `LangGraph` · `Groq` · `Gemini` · `SQL`

**[RAG Talent Search](https://github.com/AbdelrhmanAkl/rag-talent-search-engine)** — *Evidence-Grounded Candidate Retrieval*
- **Problem:** Keyword screening misses strong profiles, while naive LLM summaries invent qualifications.
- **Approach:** Implemented hybrid ranking with dense vector search and evidence-grounded extraction over resumes.
- **Engineering:** `FAISS` · `Sentence Transformers` · `LLMs` · `Python`

---

### Technical Stack

| Layer | Tools & Technologies |
|---|---|
| **Agents & LLM Orchestration** | LangGraph, LangChain, Groq, Gemini, Vertex AI, Hugging Face |
| **Retrieval & NLP** | FAISS, Sentence Transformers, multilingual-e5, DistilBERT, BART, AraBERT, spaCy |
| **ML, Vision & Explainability** | PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, LightGBM, SHAP, OpenCV, YOLO11n |
| **Backend & Delivery** | Python, FastAPI, SQL, SQLite, Streamlit, Docker, Git, pytest |

---

### Experience & Key Programs

- **AI & Machine Learning Instructor** — eYouth *(Apr 2026 – Present)*
  Mentoring learners and reviewing projects across Python for AI, Data Analysis, ML, and Deep Learning.
- **Agentic AI Intern** — Sprints *(Dec 2026 – Present)* · **AI Engineer Intern** — ZAWOLF.AI *(Sep 2026 – Present)*
  Developing applied LLM workflows and end-to-end AI engineering prototypes.
- **Applied Tracks (2026):** Edrak For AI × Tips Hindawi *(126 hrs, GenAI — Top Performer)* · Elevvo Pathways *(NLP, 8 shipped apps — High Achiever)* · Orange Digital Center *(AI Agents)* · NTI / Huawei ICT Academy *(AI & ML Tracks)* · ITI × Google for Developers *(Build with AI)*
- **Earlier:** Arab Open University *(Data Science & ML, 2024)* · Zewail City IMPACT *(AI Program, 2023)*

---

### Education & Selected Credentials

- **B.Sc. in Computer Science** — Arab Open University
- **HCIA-AI V4.0** & **HCCDA – Tech Essentials** — Huawei ICT Academy
- **AI Agent Developer Training** — Orange Digital Center Egypt
- **Computer Vision & NLP Learning Paths** — MaharaTech (ITI)

<sub>Full list of 27 verified credentials available on [LinkedIn](https://www.linkedin.com/in/abdelrahmanakl/).</sub>

---

<details>
<summary><b>Archive — Additional Deployed Demos &amp; Benchmarks (19 repositories)</b></summary>

<br/>

**RAG & Agents**
- [KnowFlow-AI](https://github.com/AbdelrhmanAkl/KnowFlow-AI) — RAG assistant over PDFs & Google Sheets with conversational memory · [Live](https://knowflowai.streamlit.app/)
- [Arabic-FAQ-RAG](https://github.com/AbdelrhmanAkl/Arabic-FAQ-RAG) — Arabic FAQ retrieval with intent-aware reranking (`multilingual-e5` + `FAISS`) · [Live](https://arabic-faq-rag.streamlit.app/)
- [AI-Agent-Web-Chat](https://github.com/AbdelrhmanAkl/AI-Agent-Web-Chat) — FastAPI + Groq web chat interface for tool-using agents

**NLP**
- [NewsNER-AI](https://github.com/AbdelrhmanAkl/News-NER-Entity-Recognition) — Fine-tuned DistilBERT NER benchmarked against spaCy and rules · [Live](https://news-ner-entity-recognition.streamlit.app/)
- [NewsTopic-AI](https://github.com/AbdelrhmanAkl/NewsTopic-AI) — Topic modeling across 2,126 news articles (LDA / NMF) · [Live](https://newstopic-ai.streamlit.app/)
- [Question Answering](https://github.com/AbdelrhmanAkl/Question-Answering-with-Transformers) — DistilBERT extractive QA on SQuAD v1.1 · [Live](https://question-answering-with-transformers.streamlit.app/)
- [TruthLens AI](https://github.com/AbdelrhmanAkl/AI-Powered-Misinformation-Detection-System) — Misinformation classifier (TF-IDF + Linear SVM) · [Live](https://ai-powered-misinformation-detection-system.streamlit.app/)
- [SAMSum Summarization](https://github.com/AbdelrhmanAkl/SAMSum-BART-Dialogue-Summarization) — Dialogue summarization with fine-tuned BART
- [CNN/DailyMail Summarization](https://github.com/AbdelrhmanAkl/BART-CNN-DailyMail-Summarization) — News summarization with ROUGE evaluation
- [Arabic Sentiment Compass](https://github.com/AbdelrhmanAkl/arabic-sentiment-compass) — Arabic sentiment analysis with AraBERT

**Computer Vision & Audio**
- [SafeVision-AI](https://github.com/AbdelrhmanAkl/SafeVision-AI) — PPE and workplace safety detection (YOLO11n) · [Live](https://safevision-ai.streamlit.app/)
- [MusicMind-AI](https://github.com/AbdelrhmanAkl/MusicMind-AI) — CNN genre classifier, 82.43% test accuracy on GTZAN · [Live](https://musicmind-ai.streamlit.app/)
- [Lumpy Skin Disease](https://github.com/AbdelrhmanAkl/lumpy-skin-disease-ml) — Cattle disease image classification

**Applied Machine Learning**
- [LoanGuard AI](https://github.com/AbdelrhmanAkl/LoanGuard-AI) — Loan approval model (XGBoost) · [Live](https://loanguard-ai-1.streamlit.app/)
- [MovieMind AI](https://github.com/AbdelrhmanAkl/MovieMind-AI) — Hybrid recommender on MovieLens 100K · [Live](https://moviemind-ai-0.streamlit.app/)
- [ForestGuard AI](https://github.com/AbdelrhmanAkl/ForestGuard-AI) — Forest cover classification (Random Forest) · [Live](https://forestguard-ai.streamlit.app/)
- [Customer Segmentation](https://github.com/AbdelrhmanAkl/customer-segmentation) — K-Means clustering · [Live](https://customer-segmentation-ai1.streamlit.app/)
- [Telco Churn & Retention](https://github.com/AbdelrhmanAkl/Telco-Customer-Churn-Prediction-Retention-System) — Churn modeling with LightGBM & SHAP
- [Bank Marketing](https://github.com/AbdelrhmanAkl/Bank-Marketing-Subscription-Prediction) — Subscription propensity prediction

</details>

---

<sub>Open to AI / ML Engineer roles and technical collaborations on agentic systems, RAG, and LLM evaluation.</sub>
