# End-to-End RAG System with API Integration on AWS

Cloud architecture labs and generative AI engineering projects showcasing end-to-end Retrieval-Augmented Generation (RAG) pipelines, serverless agentic workflows, and automated data processing on AWS.

---

# Hi there, I'm Anthony Jennings 👋
### Cloud Architect | Generative AI Engineer | Python Developer

I design and deploy scalable cloud architectures and intelligent Retrieval-Augmented Generation (RAG) pipelines on AWS. My work centers on bridging robust infrastructure, automated data processing, and foundation models to solve real-world technical challenges.

---

## 🏗️ Featured Project: End-to-End AWS RAG System with External Tools

An end-to-end Retrieval-Augmented Generation (RAG) Q&A system built from scratch using **Amazon SageMaker Studio (JupyterLab)** and **Amazon Bedrock**. The pipeline combines local vector similarity search (**FAISS**) with keyword-routed external tool integrations (**YouTube**, **Wikipedia**, and **Web Search**) inside an interactive **Gradio** web interface.

### System Architecture

```mermaid
flowchart TD
    %% Styling
    classDef user fill:#f9f,stroke:#333,stroke-width:2px;
    classDef aws fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold;
    classDef storage fill:#3B48CC,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ext fill:#2E7D32,stroke:#fff,stroke-width:2px,color:#fff;

    User((👤 End User)):::user

    subgraph UI ["Presentation Layer (Gradio Web UI)"]
        Gradio["🖥️ Gradio Interface<br/>- Query Input & Top-K Slider (1-5)<br/>- 'Use External Tools' Toggle<br/>- Answer & Source Attribution Display"]
    end

    subgraph AWS_Cloud ["AWS Cloud (us-east-1) - Amazon SageMaker Studio (JupyterLab)"]
        IAM["🔐 IAM Execution Role<br/>(Bedrock & S3 Full Access)"]
        
        subgraph Ingestion ["1. Data Ingestion & Indexing Pipeline"]
            RawDocs["📄 Raw Knowledge Base<br/>(rag-project/data/aws_rag.txt)"]
            Chunker["✂️ LangChain Text Splitter<br/>(500-char overlapping chunks)"]
            Titan["🧠 Amazon Bedrock<br/>(Titan Embeddings - 1536 dims)"]
            FAISS[("🗄️ Local Vector Store<br/>FAISS Index + Metadata Store")]
        end

        subgraph Orchestration ["2. Agentic RAG & Routing Engine"]
            Router{"🚦 Query Router &<br/>Orchestrator"}
            SimSearch["🔍 Vector Similarity Search<br/>(Top-K Retrieval)"]
            PromptAug["📝 Prompt Augmentation<br/>(Query + Internal Context + External Data)"]
            BedrockLLM["🤖 Amazon Bedrock<br/>(Foundation LLM)"]
            Metrics["📊 Evaluation & Export<br/>(Latency Metrics / JSON & TXT Logs)"]
        end
    end

    subgraph External_Tools ["3. External Tool Integrations (Keyword-Triggered)"]
        YT["🎥 YouTube API<br/>(Keywords: video, tutorial, how to)"]
        Wiki["📖 Wikipedia API<br/>(Keywords: what is, who is, define)"]
        Web["🌐 Web Search API<br/>(Keywords: latest, recent, news)"]
    end

    %% Connections
    User <-->|HTTP / Gradio Live URL| Gradio
    Gradio -->|Submits Query + Params| Router
    IAM -.->|Authorizes| Titan & BedrockLLM

    %% Ingestion Flow
    RawDocs --> Chunker --> Titan --> FAISS

    %% Query & Retrieval Flow
    Router -->|Always| SimSearch
    SimSearch <-->|Semantic Search| FAISS
    SimSearch -->|Top-K Chunks + Links| PromptAug

    %% External Routing
    Router -->|If Toggle ON + Keywords| YT & Wiki & Web
    YT & Wiki & Web -->|Additional Context| PromptAug

    %% Generation Flow
    PromptAug --> BedrockLLM
    BedrockLLM -->|Grounded Answer + Sources| Gradio
    BedrockLLM -.->|Logs Performance| Metrics
```

### Key Features & Capabilities
* **Document Ingestion & Chunking:** Parses raw knowledge-base documents (`aws_rag.txt`) via **LangChain** into overlapping 500-character chunks.
* **Vector Embeddings & Indexing:** Generates 1536-dimensional dense vector representations using **Amazon Bedrock (Titan Embeddings)** and persists them in a local **FAISS** index alongside source metadata.
* **Dynamic Multi-Source Routing:** Combines top-*k* internal semantic search (configurable 1–5 sources) with conditional external tool routing triggered by user intent keywords (`video`/`tutorial`, `what is`/`define`, `latest`/`news`).
* **Performance & Observability:** Tracks end-to-end latency (~0.75s average per query: ~0.20s retrieval, ~0.54s generation) and exports batch Q&A runs to `.json` and `.txt` logs.
* **Interactive Gradio Web UI:** Provides real-time querying, source attribution (internal + external), and public tunnel sharing.

---

## 🚀 Other Featured Work
* **Serverless GenAI Agent Architecture**
  * Architected event-driven AI workflows combining **Amazon Bedrock Agents**, **OpenSearch Service** vector datastores, **AWS Lambda**, and Model Context Protocol (MCP) integrations.
* **Statistical Data & Automation Pipelines**
  * Developed automated Python scripts utilizing `pandas` and `numpy` to ingest, parse, and run statistical frequency analysis on historical datasets.

---

## 🛠️ Tech Stack & Cloud Ecosystem

| Domain | Technologies & Services |
| :--- | :--- |
| **Cloud & Infrastructure** | AWS (Bedrock, SageMaker AI, IAM, S3, EC2, Lambda, OpenSearch, VPC) |
| **AI / ML & RAG** | Amazon Nova, Titan Embeddings, LangChain, FAISS, Gradio, MCP |
| **Languages & Data** | Python, JSON, SQL, Pandas, NumPy |
| **DevOps & Security** | Least-Privilege IAM Policies, JupyterLab, Git, Linux/Windows System Administration |

---

## 📊 GitHub Stats

![Anthony's GitHub Stats](https://github-readme-stats.vercel.app/api?username=ajennings5&show_icons=true&theme=tokyonight)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ajennings5&layout=compact&theme=tokyonight)

---

## 📫 Connect With Me
* **LinkedIn:** [linkedin.com/in/anthony-jennings-306a65157](https://www.linkedin.com/in/anthony-jennings-306a65157)
* **Email:** ajennings5@me.com

  BedrockLLM -->|Grounded Answer + Sources| Gradio
  
  BedrockLLM -.->|Logs Performance| Metrics
