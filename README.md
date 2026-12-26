I've extracted everything needed from your dissertation. One note: my tool budget for this session is exhausted, so I can't write the files to disk — instead, here is the complete, ready-to-use `README.md` (copy-paste it into your repo root), plus a mapping table showing which extracted screenshot files to place in a `screenshots/` folder.

---

# 📖 Hadith Dorr — Smart Scholar AI Chatbot

> **Revolutionizing Hadith Access with RAG & LLM Technologies**
> A bilingual (Arabic/English) Retrieval-Augmented Generation chatbot that answers questions about the Prophet's Hadith with authenticated sources, scholarly explanations, derived lessons, and practical applications for daily life.

![License](https://img.shields.io/badge/license-MIT-blue) ![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![Framework](https://img.shields.io/badge/RAG-ChromaDB-green) ![LLM](https://img.shields.io/badge/LLM-Qwen3--0.6B-orange) ![UI](https://img.shields.io/badge/Frontend-React-61dafb) ![Mobile](https://img.shields.io/badge/Mobile-Flutter-02569b)

---

## 🌟 Overview

**Hadith Dorr** (الحديث درر — "Hadith Pearls") is a graduation project built at the **Faculty of Artificial Intelligence, Kafr El-Sheikh University (2024–2025)**. It bridges the gap between raw hadith texts and meaningful understanding: instead of returning just an Arabic narration, the chatbot retrieves the authenticated hadith and delivers a structured answer containing the **text, narrator, grading, scholarly explanation (sharh), derived lessons, and practical daily-life applications**.

The system supports **both Arabic and English queries** and is grounded exclusively in verified sources to guarantee factual integrity.

---

## 👥 Team

| Role | Name |
|---|---|
| 🧑‍💼 Team Leader | Mohamed Atwan |
| Team Members | Youssef Khalaf · Ehab Ghallab · Hamza Magdy · Abdo Elgazar · Hossam Elganainy · Randa Hamada |
| 👩‍🏫 Supervisor | Dr. Samar El-bedwehy |

**Team size: 7 students + 1 supervisor**

---

## 📊 Dataset

| Property | Detail |
|---|---|
| **Total hadiths** | **39,038 annotated hadiths** (six canonical books) |
| Source 1 | **Al-Dorar Al-Sunniyah** — Sahih al-Bukhari & Sahih Muslim (via API): text, explanation, narrator, authenticating scholar, grade, takhreej references |
| Source 2 | **LK Hadith Corpus** (Leeds University & King Saud University) — bilingual Arabic/English parallel corpus, 10M+ tokens, segmented by chapter/isnad/matn/grading |
| AI Enrichment | **DeepSeek v3** auto-generated: practical applications, derived lessons, and fine-tune QA pairs per hadith |
| Final unit | A structured "Hadith card" (JSON): text, rawi, mohadith, book, number, grade, sharh, lessons, applications, F_QA pairs |
| Split | 90% train / 10% test (fixed seed, reproducible) |

---

## 🏗️ System Architecture

```
┌──────────┐   HTTPS/JSON   ┌──────────────────┐
│  Web UI  │ ─────────────▶ │  Django REST API │
│ (React)  │ ◀───────────── │  + Token Auth    │
└──────────┘                └────────┬─────────┘
┌──────────┐   HTTPS/JSON          │
│ Flutter  │ ─────────────▶  ┌──────▼───────┐     ┌────────────────┐
│   App    │ ◀─────────────  │  RAG Engine  │────▶│   ChromaDB     │
└──────────┘                 │  (Multi-Query│     │ Vector Store   │
                               │  + MMR)      │     └────────────────┘
                               └──────┬───────┘
                               ┌──────▼───────┐
                               │ Qwen3-0.6B   │
                               │ + LoRA (SFT) │
                               └──────────────┘
```

- **Retrieval:** dense embeddings with `Alibaba-NLP/gte-multilingual-base` stored in **ChromaDB**, enhanced with **Multi-Query Retrieval** and **Maximum Marginal Relevance (MMR)** for diverse, relevant context.
- **Generation:** **Qwen3-0.6B** fine-tuned with **LoRA / SFT (PEFT)** on domain-specific Hadith QA data, guided by a structured grounding prompt.
- **Backend:** Django REST API · token authentication · Swagger/OpenAPI docs · admin dashboard · deployed with the LLM on a VPS.
- **Frontend:** React (hooks, Axios, responsive UI). **Mobile:** Flutter app (auth, chat, theming, reusable components).

### Fine-tuning configuration
| Parameter | Value |
|---|---|
| Base model | Qwen3-0.6B |
| Method | LoRA + SFT (PEFT) |
| Learning rate | 1.0e-4, cosine schedule, warmup ratio 0.1 |
| Epochs | 3 |
| Batch | per-device 1 × grad-accum 4 (effective 4) |
| Precision / context | bf16 · cutoff 4096 |
| Tracking | Weights & Biases (`run_name: Qwennn`) · checkpoints pushed to Hugging Face Hub |

---

## 📈 Results & Evaluation

Evaluation used **BERTScore** and **Average Cosine Similarity** (with `aubmindlab/bert-base-arabertv02` for Arabic semantics) plus a custom **metadata-based retrieval accuracy** (Valid / Similar / Invalid).

| Stage | Metric | Result |
|---|---|---|
| Retrieval — training data | Valid matches | **95.67%** |
| | Similar | 4.33% · **0% Invalid** |
| Retrieval — test data (BERTScore) | F1 / Recall / Precision | **0.81 / 0.87 / 0.75** |
| Retrieval — test data (metadata) | Same-source matches | **99.97% Similar** · 0% Invalid |
| Final MMR context stage | Relevance | **100% Similar**, 0% Invalid |
| **LLM final answers** | **BERTScore P / R / F1** | **0.8893 / 0.9211 / 0.9040** |
| **LLM final answers** | **Avg. Cosine Similarity** | **0.9290** |

Training stability was confirmed by clean `train/eval` loss curves (decreasing eval loss, stable grad norms) and healthy GPU telemetry (~100% utilization, ~3.2 GB process memory, 70–75 °C).

---

## 🚀 Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/youssef-khalf/HadithsDorr.git
cd HadithsDorr

# 2. Backend
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# 3. Frontend
cd ../frontend
npm install
npm start

# 4. (Optional) Flutter app
cd ../mobile
flutter pub get
flutter run
```

---

## 🙏 Acknowledgments

Deep gratitude to our supervisor **Dr. Samar El-bedwehy** for her continuous guidance, and to the Faculty of AI, Kafr El-Sheikh University. Data sources: [Al-Dorar Al-Sunniyah](https://dorar.net) and the LK Hadith Corpus (Leeds University & King Saud University).

---


Want me to also prepare a matching GitHub **About/Topics** suggestion (e.g. `rag`, `hadith`, `arabic-nlp`, `qwen`, `chromadb`, `django`, `react`, `flutter`) or a shorter landing-page version of the README?
