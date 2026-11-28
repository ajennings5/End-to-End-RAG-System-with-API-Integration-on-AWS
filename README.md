# K21-Academy-Labs/Projects
Labs and projects displaying (Featured Work, Tech Stack &amp; Cloud Ecosystem and GitHub Stats).

# Hi there, I'm Anthony Jennings 👋

### Cloud Architect | Generative AI Engineer | Python Developer

I design and deploy scalable cloud architectures and intelligent Retrieval-Augmented Generation (RAG) pipelines on AWS. My work centers on bridging robust infrastructure, automated data processing, and foundation models to solve real-world technical challenges.

### 🚀 Featured Work

* **End-to-End AWS RAG System & Gradio UI**
  * Built a full-stack conversational Q&A pipeline powered by **Amazon Bedrock** (Nova Micro & Titan Embeddings), **FAISS** vector search, and **LangChain**.
  * Engineered multi-source context augmentation integrating local knowledge bases with live Wikipedia, YouTube, and web search tools inside an interactive **Gradio** web interface.
* **Serverless GenAI Agent Architecture**
  * Architected event-driven AI workflows combining **Amazon Bedrock Agents**, **OpenSearch Service** vector datastores, **AWS Lambda**, and Model Context Protocol (MCP) integrations.
* **Statistical Data & Automation Pipelines**
  * Developed automated Python scripts utilizing `pandas` and `numpy` to ingest, parse, and run statistical frequency analysis on historical datasets.

 ### 🛠️ Tech Stack & Cloud Ecosystem

| Domain | Technologies & Services |
| :--- | :--- |
| **Cloud & Infrastructure** | AWS (Bedrock, SageMaker AI, IAM, S3, EC2, Lambda, OpenSearch, VPC) |
| **AI / ML & RAG** | Amazon Nova, Titan Embeddings, LangChain, FAISS, Gradio, MCP |
| **Languages & Data** | Python, JSON, SQL, Pandas, NumPy |
| **DevOps & Security** | Least-Privilege IAM Policies, JupyterLab, Git, Linux/Windows System Administration |

### 📊 GitHub Stats

![Your GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=tokyonight&hide_border=true)

### 📫 Connect With Me

* **LinkedIn:** www.linkedin.com/in/anthony-jennings-306a65157
* **Email:** ajennings5@me.com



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
