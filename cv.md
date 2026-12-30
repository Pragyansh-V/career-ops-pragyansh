# Pragyansh Vardhan

**AI / ML Engineer**

Edinburgh, UK (open to relocation) · Email and phone available on request · [GitHub](https://github.com/Pragyansh-V) · [Hugging Face](https://huggingface.co/Pragyansh14) · [LinkedIn](https://linkedin.com/in/pragyanshvardhan)

---

## Summary

AI/ML engineer (MSc Artificial Intelligence, Heriot-Watt University, Merit; dissertation 75) with hands-on work in LLM fine-tuning, RAG, multi-agent systems and model evaluation.

Built and deployed ML systems end to end (LoRA classifier live on Hugging Face, Vertex AI endpoint, Docker and GitHub Actions CI/CD, MLflow tracking), audited a toxicity model for identity bias (up to 7.2x disparity), and contributed to the evaluation and training of a safety-aligned medical LLM (100% safety recall on a 20-prompt benchmark).

Seeking AI/ML Engineer roles in the UK, bringing a UX-research background to evaluation and design; right to work in the UK on a 2-year Graduate visa (from 22 December 2026).

---

## Education

**MSc Artificial Intelligence** — Heriot-Watt University, Edinburgh
September 2025 – December 2026 | Merit overall | Dissertation: 75 (Distinction)

- Modules: Machine Learning and Data Mining, Natural Language Processing, Intelligent Agents, Conversational Agents, Biologically Inspired Computation, Big Data Management, Systems Thinking and Analysis
- Dissertation: Reliable Multi-Agent Architectures for Equity Portfolio Management (see Projects)

**BSc Computer Science and Mathematics** — Kristu Jayanti College, Bangalore
September 2021 – July 2024 | CGPA 9.4/10

---

## Projects

**Dissertation: Reliable Multi-Agent Architectures for Equity Portfolio Management** — MSc, Heriot-Watt (mark: 75) · [GitHub](https://github.com/Pragyansh-V/alpha-agents-ftse100)

- Built a four-agent LangGraph system (Quant Specialist, Fundamental Analyst with RAG, Portfolio Manager, XAI Auditor) to evaluate FTSE 100 equities, designed around EU AI Act Article 14 human-oversight requirements
- Reached 60% predictive accuracy on a 10-sector stress test against real 3-month returns (±5% threshold), and avoided drawdowns of −14.59% and −9.74% through asymmetric risk handling
- Stack: Python, LangGraph, Groq (Llama 3.3 70B), FAISS, yfinance, Streamlit, MLflow

**GateKeeper: Safety-Aligned Medical Conversational AI** — MSc team project (team of 5) · [GitHub](https://github.com/Pragyansh-V/Healthcare_chatbot)

- Contributed to evaluation planning and testing: a 20-prompt benchmark across the SafetyKit taxonomy, with inter-rater agreement of Cohen's κ = 1.000 (safety) and 0.747 (helpfulness) and ROUGE-1 of 0.374
- Contributed to LLM and safety model training for a Mistral-7B model using 4-bit QLoRA with a weighted multi-adapter merge (safety 0.50 / helpfulness 0.45 / MedMCQA 0.05), achieving 100% safety recall and an 80% improvement over baseline
- System includes a deterministic clinical router with safe, soft-refusal and hard-refusal paths
- Stack: Mistral-7B, QLoRA, FastAPI, Flutter, distil-whisper

**CI/CD Pipeline: Docker + GitHub Actions to Vertex AI** — [GitHub](https://github.com/Pragyansh-V/hf-cicd-pipeline)

- Automated test, build, push and deploy to Vertex AI on every git push, so releases need zero manual steps; keyless authentication via Workload Identity Federation
- Containerised a FastAPI model-serving app with Pydantic validation and 7 pytest unit tests
- Stack: Docker, GitHub Actions, FastAPI, Google Artifact Registry, Vertex AI, pytest

**MLflow Experiment Tracking Pipeline** — [GitHub](https://github.com/Pragyansh-V/mlflow-experiment-tracking)

- Ran an 18-run hyperparameter sweep (logistic regression, random forest, SVM) on the Wisconsin Breast Cancer dataset; best model logistic regression (C=0.1) with ROC AUC 0.9977
- Registered the best model in the MLflow Model Registry with a `@production` alias
- Stack: MLflow 3.x, scikit-learn, SQLite

**Cloud Deployment on Google Vertex AI** — [github.com/Pragyansh-V/hf-cloud-deployment](https://github.com/Pragyansh-V/hf-cloud-deployment)

- Deployed a fine-tuned DistilBERT emotion classifier to a live Vertex AI endpoint; REST predictions matched local results, with 81–99% confidence across test inputs
- Diagnosed and fixed 7 deployment failures (IAM permissions, container compatibility, tokeniser mismatch) and documented each cause
- Stack: Vertex AI, Cloud Storage, Hugging Face inference container, Python SDK

**Autonomous Research Agent with LangGraph** — [github.com/Pragyansh-V/hf-agent-langgraph](https://github.com/Pragyansh-V/hf-agent-langgraph)

- Built a plan, search and synthesise agent as a LangGraph state machine with three termination strategies (step limit, goal reached, error handling) to prevent runaway loops
- Ran Llama 3.1 8B locally through Ollama at temperature 0.1 for deterministic routing
- Stack: LangGraph, Ollama, Wikipedia REST API

**Toxicity Model Bias Audit and Debiasing Experiment** — [github.com/Pragyansh-V/hf-bias-audit](https://github.com/Pragyansh-V/hf-bias-audit)

- Measured identity bias with counterfactual sentence pairs: disparity ratios of 7.22x (sexuality), 4.12x (race) and 3.28x (religion); identical sentences scored 86.5% toxic (Muslim) vs 0.28% (Christian)
- A LoRA debiasing attempt on 40 balanced examples did not reduce the disparity; documented the root causes (bias held in embeddings, dataset too small) and better approaches
- Stack: PyTorch, Hugging Face transformers, PEFT, evaluate, pandas

**RAG Pipeline built from scratch** — [github.com/Pragyansh-V/hf-rag-pipeline](https://github.com/Pragyansh-V/hf-rag-pipeline)

- Built chunking, MiniLM embeddings, a FAISS index and grounded generation (Llama 3.3 70B via Groq) with source citations in a Gradio app, over a 6-document knowledge base
- Verified the system refuses out-of-scope questions instead of inventing an answer
- Stack: sentence-transformers, FAISS, LangChain, Groq, Gradio

**DistilBERT Emotion Classifier with LoRA** — [Hugging Face model](https://huggingface.co/Pragyansh14/distilbert-emotion-classifier) · [github.com/Pragyansh-V/-hf-finetuning-distilbert](https://github.com/Pragyansh-V/-hf-finetuning-distilbert)

- Cut trainable parameters from 66.9M to 742K (1.1%) with LoRA while reaching 87.3% accuracy and 0.87 weighted F1 on 6-class emotion classification; trained in 11 minutes on Apple MPS
- Identified that the minority class (surprise, F1 0.73) is served worst and proposed class-weighted loss; published the model on Hugging Face Hub
- Stack: PyTorch, Hugging Face Trainer, PEFT

**SST-2 Sentiment Model Audit** — [github.com/Pragyansh-V/hf-sentiment-audit](https://github.com/Pragyansh-V/hf-sentiment-audit)

- Audited a pre-trained sentiment model: 91.1% accuracy, but errors clustered at 0.99 confidence, so confidence scores cannot serve as a reliability filter; true-positive rate 93% vs true-negative rate 89%
- Stack: PyTorch, Hugging Face, pandas, seaborn

---

## Experience

**Crew Member** — McDonald's, Edinburgh
January 2026 – Present

- Customer-facing role in a high-volume, time-pressured environment, held alongside a full MSc workload and personal projects

**Product and UX Designer (Freelance)** — FiloWise
April 2025 – June 2025

- Redesigned the information architecture and navigation so startup clients can more easily understand the services and start engagements
- Built a responsive Figma design system (components, typography, spacing, accessibility notes) with developer handoff specs

**Content Designer** — Nerdish, Bengaluru
January 2025 – April 2025

- Created graphics and motion assets for social campaigns; improved design efficiency by 30% through faster iteration

**UI/UX Designer** — Coders Boutique, Bengaluru
September 2024 – November 2024

- Designed interfaces for EverythingTalent, an applicant-tracking platform; improved user engagement by 25% (KPI dashboard) and cut task completion time by 30% (streamlined navigation)
- Delivered 4+ UX research documents that aligned stakeholders and prioritised features

**UI/UX Designer Intern** — EazyByts, Bengaluru
August 2024

- Designed SEO Shakti, a responsive site for a digital-marketing agency; increased CTA click-through by 25%

**UI/UX Designer** — Software Development Center, Kristu Jayanti College
June 2023 – August 2023

- Designed conference-portal pages in Figma and worked with backend developers on integration

---

## Technical Skills

- **ML / AI:** PyTorch, Hugging Face Transformers, scikit-learn, LoRA, QLoRA, PEFT, sentence-transformers, FAISS, RAGAS
- **LLMs and agents:** LangGraph, LangChain, Groq API, Ollama, Llama 3.x, Mistral, DistilBERT, BERT, T5
- **MLOps and cloud:** MLflow, Docker, GitHub Actions, Google Vertex AI, Cloud Storage, Artifact Registry, Workload Identity Federation
- **Backend:** FastAPI, REST APIs, Pydantic, Gradio, Streamlit
- **Languages and data:** Python, SQL, pandas, NumPy, JavaScript; MySQL, MongoDB, Neo4j (Cypher), Cassandra
- **Evaluation:** Cohen's κ, ROUGE, RAGAS, counterfactual testing, disparity ratios, backtesting
- **Design:** Figma, UX research, usability testing, prototyping

---

## Certifications

- Google UX Design Professional Certificate (Coursera)
- NPTEL Database Management Systems (IIT); Programming in Java (IIT); Introduction to Python (Kristu Jayanti College)
