<h1 align="center">Sree Lakshmi Addepalli</h1>

<p align="center"><b>Senior AI Engineer</b><br/>I build AI agents that work on real enterprise data.</p>

<p align="center">
<a href="https://lakshmiaddepalli.github.io"><img src="https://img.shields.io/badge/Interactive_portfolio-3F3CBB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Interactive portfolio" /></a>
<a href="https://www.linkedin.com/in/sree-lakshmi-addepalli/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

> ### 👉 [lakshmiaddepalli.github.io](https://lakshmiaddepalli.github.io)
> **20 projects**, each with an architecture diagram and a problem → approach → result case study. Ask it about my work, or paste a job description to see where my projects overlap.

At Yahoo I lead work on **Context AI Copilot**, an LLM agent that answers questions about Yahoo's data from the trusted enterprise catalog, and own the agentic engineering track of the company-wide Agentic Development Program. Before that I built cloud and data infrastructure at Millennium and Diebold Nixdorf. I care about agents that are grounded, measurable and safe, and about bringing more women into AI engineering.

## At a glance

| | |
|:---:|---|
| **8+ years** | Building software, from banking and hedge-fund infrastructure to AI agents |
| **4 companies** | Yahoo, Credit Suisse, Millennium and Diebold Nixdorf |
| **20 projects** | Agents, platforms and research, with results below |
| **2 AI awards** | Best Use of Yahoo AI 2026 and Coolest Learning Award 2025 |

## How I build agents

```mermaid
flowchart LR
  C["Context<br/>catalog · lineage"] --> T["MCP tools<br/>governed access"] --> A["Agent<br/>plan · reason · act"] --> O["Orchestrate<br/>Airflow · evals"]
  O -. "observe → evaluate → improve" .-> C
```

## Projects

### At Yahoo · 2022 – present

| Project | What it does | Result |
|---|---|---|
| **Context AI Copilot** · LLM agent | Answers data questions from the trusted enterprise catalog, with lineage across BigQuery, Airflow and Spanner | Answer quality **6 → 9 / 10** across 120 scored runs |
| **spec-check agent** · Code review agent | Verifies every production change against its written spec | **2,530** AI code reviews in its first four weeks |
| **Pipeline Cost Flow** · MCP agent | Shows each Airflow pipeline's cloud cost and recommends savings | **Coolest Learning Award**, CTO Innovation Day 2025 |
| **Yahoo Lens** · Chrome extension | Links any article to Finance, Sports and News insights, using Claude | Built in **48 hours**; **Best Use of Yahoo AI 2026** |
| **Claude Code workflows** · Developer tooling | Workflows and guardrails that let teams ship with Claude Code, backed by 2,708 automated tests | **25% faster** write-to-merge |
| **Airflow Cloud Commons** · Data platform | Multi-cloud Airflow on AWS EMR and GCP Dataproc for Search, News, Sports and Finance | **~14 teams** run their pipelines on it |
| **Cloud Spanner connector for DataHub** · Data connector | Brings Cloud Spanner datasets, including property graphs, into the data catalog | **113 / 113** datasets validated on the first run |

### At NYU Courant · 2018 – 2020

| Project | What it does | Result |
|---|---|---|
| **Driving perception** · Yann LeCun's Deep Learning course | Predicts a top-down road map and detects objects from 6 car cameras, with self-supervised pretraining | **11th of 58** teams |
| **[Human priors vs deep RL](https://github.com/Lakshmiaddepalli/Human-Priors-and-Deep-Reinforcement-Learning-for_Video-Games)** | Compares human players with a Dueling DQN agent to measure how much prior knowledge helps | Advised by Dr. Brenden Lake and Dr. Todd Gureckis |
| **Multimodal retrieval** · Rob Fergus's Computer Vision course | Finds images from text queries using self-supervised features learned from Wikipedia | **33.67%** top-10 accuracy, on par with supervised models |
| **[Chicago crime prediction](https://github.com/Lakshmiaddepalli/BigDataProject)** | Arrest-prediction model and a safe-places-to-live recommender on Spark | Built over six public datasets |
| **Toxic comment classification** | Multi-label toxic comment detection, comparing CNN, LSTM and GRU models | **97.5%** (RNN) and **97.3%** (CNN) accuracy |
| **Visual question answering survey** | Compares VQA systems from baselines to state of the art | CNNs, LSTMs and attention models |
| **POS tagger and named entity recognizer** | Viterbi over Hidden Markov Models; Maximum Entropy with word embeddings | Built end to end |
| **Image classifiers in PyTorch** | MNIST, CIFAR-10 and German traffic signs with a Spatial Transformer Network | Three classifiers |
| **Multi-GPU deep learning training** | Distributed SGD across multiple GPUs, with hyperparameter profiling | PyTorch, CUDA, cuDNN |
| **Replicated distributed database** | Multi-version concurrency control, deadlock detection, replication and recovery | Built from scratch in Python |

### Earlier roles and hackathons

| Project | What it does | Result |
|---|---|---|
| **S3Sync** · Millennium | Firm-wide log archival on AWS S3, searchable with Athena | Any team onboards in **5 minutes**, zero code |
| **Vynamic Insights on Azure** · Diebold Nixdorf | Migrated ATM analytics software to Azure | Environments in **30 min instead of 2 h**, at **50% lower cost** |
| **[FendBend.ai](https://github.com/Lakshmiaddepalli/dvHacks_autoclaim.ai)** · BCG DV Hacks | AI agent for auto-insurance claims | Hackathon project |

Architecture diagrams and full case studies for all of these are on [my portfolio](https://lakshmiaddepalli.github.io/#projects).

## Experience

| | | |
|---|---|---|
| 2022 – Present | **Yahoo** | Senior Software AI Engineer |
| May – Sep 2022 | **Credit Suisse** | Software Engineer |
| 2020 – 2022 | **Millennium** | Software Engineer (joined after a 2019 internship, 1 of 40 interns) |
| 2018 – 2020 | **NYU Courant** | MS in Computer Science · Graduate teaching assistant |
| 2016 – 2018 | **Diebold Nixdorf** | Software Engineer II |

## Open source

- **[microsoft/PyRIT #438](https://github.com/microsoft/PyRIT/pull/438)** (merged): added the TDC23 red-teaming dataset (+1,804 lines) for testing GenAI systems
- **[Atcold/NYU-DLSP20 #133](https://github.com/Atcold/NYU-DLSP20/pull/133)** (merged): documentation fix
- Contributing next: MCP Python SDK · DataHub MCP server · Apache Airflow AI provider

## Skills

| | |
|---|---|
| **Agentic AI** | AI agents, agentic AI development, multi-agent systems, Model Context Protocol (MCP), tool use, prompt engineering, agent evaluation |
| **LLMs and generative AI** | Large language models, generative AI, RAG, context engineering, LLM evaluation, AI safety and red-teaming, responsible AI |
| **Machine learning** | Deep learning, PyTorch, NLP, transformers and BERT, attention, encoder-decoder models, computer vision |
| **AI developer tools** | Claude Code, Cursor, GitHub Copilot, spec-driven workflows |
| **Data platforms** | Airflow (Cloud Composer, MWAA), Spark, Flink, Hadoop, Hive, BigQuery, Dataflow, Dataproc, EMR, DataHub, Cloud Spanner |
| **Cloud and infrastructure** | AWS, Google Cloud, Azure, Kubernetes, Docker, Terraform, Jenkins, Datadog, microservices, distributed systems |
| **Languages** | Python, Java, Scala, C#, C, C++, JavaScript, Node.js |

<p><img src="https://skillicons.dev/icons?i=python,go,java,cs,scala,pytorch,aws,gcp,azure,kubernetes,docker,terraform,githubactions,jenkins,elasticsearch,graphql" alt="Python, Go, Java, C#, Scala, PyTorch, AWS, GCP, Azure, Kubernetes, Docker, Terraform, GitHub Actions, Jenkins, Elasticsearch, GraphQL" /></p>

## Awards and community

- **Best Use of Yahoo AI**, company-wide AI hackathon, 2026 · **Coolest Learning Award**, CTO Innovation Day, 2025
- Full scholarship to Grace Hopper Celebration 2024 · Women in Computer Vision sponsorship, CVPR 2021
- Airflow Summit 2025 volunteer (1 of 5 selected) · GHC 2025 proposal reviewer · VTHacks 12 judge · Grace Hopper Open Source Day mentor
- [IJCA 2016 paper](https://www.ijcaonline.org/research/volume138/number3/addepalli-2016-ijca-908757.pdf) on review sentiment and product recommendation, [cited in IEEE research](https://ieeexplore.ieee.org/abstract/document/8258391)

<p align="center">Hiring for an AI engineering role? Message me on <a href="https://www.linkedin.com/in/sree-lakshmi-addepalli/">LinkedIn</a>, or ask my <a href="https://lakshmiaddepalli.github.io">portfolio</a> about my work.</p>
