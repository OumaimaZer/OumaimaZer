<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=30&duration=3000&pause=1000&color=E0609A&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Oumaima+%F0%9F%91%8B;AI+%26+Data+Science+Engineer;LLMs+%C2%B7+RAG+%C2%B7+Prompt+Engineering+%C2%B7+NLP;I+design+AI+systems+people+can+trust" alt="Typing intro" />

**AI & Data Science Engineer** · Technical lead on an LLM-powered education platform · M.Sc. AI & Data Science (2026)

<a href="https://www.linkedin.com/in/oumaima-zerhouani"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:zerhouanioumaima@gmail.com"><img src="https://img.shields.io/badge/Email-E0609A?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Based_in-Morocco-444?style=for-the-badge&logo=googlemaps&logoColor=white" />
<img src="https://img.shields.io/badge/Open_to-AI_/_ML_roles-2EA44F?style=for-the-badge" />

</div>

---

## 👩‍💻 About me

I build **generative AI systems that are controlled, grounded and measurable**: not just a chatbot calling an API, but the orchestration, retrieval, guardrails and evaluation around it.

- 🧭 **Technical lead for 1 year** at **AriMayi** (Île-de-France), where I designed the architecture of an AI education platform and led the team that built it, from user stories to final integration.
- 🧠 Strongest in **LLM orchestration, RAG / GraphRAG, prompt engineering, NLP**, and the microservices that run them in production.
- 🎓 **M.Sc. in AI & Data Science** (excellence track, Université Moulay Ismail), and **ranked first in my class** for the B.Sc. in AI & Data Science.
- 🌍 French (C1) · English (C1) · Arabic (native)

---

## 🚀 Featured work

### 🎓 [LearNet](https://github.com/OumaimaZer/LearNet): a pedagogical middleware that keeps a general-purpose LLM on task
> *Master's thesis: controlled orchestration of a general LLM under documentary and pedagogical constraints.*

An orchestrator sits between students and a general-purpose LLM and decides what it is allowed to say, using which sources:

```mermaid
flowchart LR
    Q([Student question]) --> A[Query analysis<br/>intent · level · relevance]
    A --> R[Vector RAG on course books<br/>multilingual embeddings · hybrid search · reranking]
    R --> P[Prompt builder<br/>few-shot · templates · pedagogical guardrails]
    P --> L[Multi-provider<br/>LLM routing]
    L --> O([Cited answer · quiz · translation])
```

- **RAG with citations**: multilingual embeddings, hybrid search, reranking, and every answer cites its source.
- **Prompt engineering as code**: few-shot selection, versioned templates, regression tests on prompts.
- **Beyond Q&A**: quiz generation and grading, translation.

`FastAPI` `PostgreSQL / pgvector` `Redis` `Next.js` `Docker`

<table>
<tr>
<td width="50%" valign="top">

### 🧬 [Biomedical NER](https://github.com/OumaimaZer/biomedical-ner) + [relScan](https://github.com/OumaimaZer/relScan)
Reproduced and **beat the original paper's results** on biomedical NER (BiLSTM, Word2Vec / FastText embeddings) and on chemical-induced-disease relation extraction (XGBoost, SVM, J48, ComplementNB, voting ensembles).

`NLP` `BiLSTM` `XGBoost` `scikit-learn`

</td>
<td width="50%" valign="top">

### 🌱 [E-Agriculture](https://github.com/OumaimaZer/E-Agriculture)
IoT system (ESP32) that collects and geolocates field data, then combines it with the OpenMeteo API to **recommend suitable crops**.

`ESP32` `Spring Boot` `MongoDB` `OpenMeteo`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📝 [Arabic Summarization](https://github.com/OumaimaZer/arabic_summarization)
Reproduction of *Deep Transformer Language Models for Arabic Text Summarization*: fine-tuned seq2seq models (incl. mBART) for abstractive Arabic summaries, with a Streamlit demo.

`Hugging Face Transformers` `PyTorch` `Streamlit`

</td>
<td width="50%" valign="top">

### 🧑‍🏫 Face-recognition attendance · 🕵️ [LieDetector](https://github.com/OumaimaZer/LieDetector) · 💳 [CreditRisk](https://github.com/OumaimaZer/CreditRisk)
Real-time webcam attendance (OpenCV, face_recognition), lie detection from facial micro-expressions, and credit-risk prediction served with Flask.

`Computer Vision` `OpenCV` `ML` `Flask`

</td>
</tr>
</table>

---

## 🛠️ Tech stack

**Generative AI**
<br>
<img src="https://img.shields.io/badge/LLMs-E0609A?style=flat-square" />
<img src="https://img.shields.io/badge/RAG-E0609A?style=flat-square" />
<img src="https://img.shields.io/badge/GraphRAG-E0609A?style=flat-square" />
<img src="https://img.shields.io/badge/Prompt_Engineering-E0609A?style=flat-square" />
<img src="https://img.shields.io/badge/Guardrails-E0609A?style=flat-square" />
<img src="https://img.shields.io/badge/OCR-E0609A?style=flat-square" />
<img src="https://img.shields.io/badge/NLP-E0609A?style=flat-square" />

**ML, data, languages, backend and DevOps**
<br>
<img src="https://skillicons.dev/icons?i=py,tensorflow,sklearn,fastapi,django,spring,java,c,js,php,dart,flutter,nextjs,html,css,postgres,mongodb,redis,docker,git&perline=10" />

<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" />
<img src="https://img.shields.io/badge/Agile_/_Scrum-444?style=flat-square" />

---

## 📈 Experience

| When | Role | Where |
|---|---|---|
| **Nov 2025 to Nov 2026** | **AI technical lead** (architecture, development, project management): designed the microservices architecture (LLM orchestrator, prompt engineering, RAG/GraphRAG, backend, frontend), led planning and the team, built OCR and RAG pipelines | AriMayi · Île-de-France |
| Mar to Jul 2024 | Intelligent apps developer: computer-vision attendance system and a library management app, in a 6-developer agile team | Université Moulay Ismail · Meknès |
| Apr to Jun 2023 | Web developer: internal project management / HR app and workflow automation | Majal Technologies · Rabat |

## 🎓 Education

- **M.Sc. Artificial Intelligence & Data Science**, excellence track · Université Moulay Ismail · *2024 to 2026*
- **B.Sc. Artificial Intelligence & Data Science**, excellence track · 🥇 **ranked first in class** · *2023 to 2024*
- **DUT Computer Engineering / Software Engineering** · EST Meknès · *2021 to 2023*

---

<div align="center">

### 🤝 Let's talk
I'm interested in **LLM / RAG engineering, applied NLP, and AI tech lead roles**.
If you're building something where AI has to be *reliable*, I'd love to hear about it.

<a href="https://www.linkedin.com/in/oumaima-zerhouani"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:zerhouanioumaima@gmail.com"><img src="https://img.shields.io/badge/zerhouanioumaima@gmail.com-E0609A?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<img src="https://komarev.com/ghpvc/?username=OumaimaZer&color=e0609a&style=flat-square&label=Profile+views" />

</div>
