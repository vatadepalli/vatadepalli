# Vijaya Aditya Tadepalli

**Staff Software Engineer, AI Research & Development at [Pattern](https://pattern.com)** · Pune, India

I take generative AI from prototype to reliable, cost-efficient production: agents, NLP and LLM pipelines, image generation, and the GPU infrastructure under them. 6+ years shipping production systems, across full-stack engineering, data platforms and applied AI.

### Recent work

| Project | Result |
|---|---|
| **Portal**, a generative product-imagery platform | one API, SDK and UI to generate, edit, repair and audit product images: batch generation, background replacement with relighting, outpainting, upscaling and LoRA training; repair pipelines that fix garbled on-pack text and graphics with OCR, vision LLMs, segmentation and inpainting; automated quality audits; all on autoscaling GPU fleets. Pattern Innovation Cup winner, 2025 · featured at [AWS re:Invent 2025 (INV202)](https://www.youtube.com/watch?v=D0UkoghAVM0) |
| eCommerce Product Attributes Extraction | a state-machine harness that combines LLM generator and decision models with Python checks, an attribute registry and a corpus index. Grounded by design: no invented attributes, every content word accounted for, every decision auditable. Sampling ~1,000 listings per product type captures 84–96% of the attribute vocabulary at under 1% of the cost of processing every listing |
| eCommerce Attribute Intelligence Platform | turns 300M+ product listings and a year of shopper searches into answers: an n-gram corpus of 2.9B phrase keys on an S3 and Athena data lake; a text normalizer (phrase match rate 95.6% → 99.9%); a knowledge graph of typed attribute links (same-as, kind-of, opposite, sibling) mined from listing text and search clicks; and a query agent that answers plain-English questions over it by UI, API and MCP |
| Low-latency analytics serving layer on DuckDB | designed and built a cache service that moved heavy dashboard queries off Snowflake onto SSD-resident DuckDB files, refreshed by A/B hot-swap; page loads fell from 3–8 minutes to under 10 seconds |
| Product detail page (PDP) generation | led the pipeline that writes complete Amazon product pages (title, bullets, description and image briefs) in ~21 LLM calls, as one durable workflow with group-level retries, immutable versioned outputs and cost-bounded model tiers; hardened against gateway stalls with layered timeouts and per-call tracing |
| Team engineering assistant | answers engineering questions with cited sources across code, docs, chat and logs, in Slack, a web chat panel, an API and MCP; also triages the team's alerts, investigates them with read-only tools across multiple AWS accounts and replies in the alert's thread |
| Multi-agent customer-service system | Pattern Innovation Cup finalist, 2024 |

### What I do

- **Agents**: agent harnesses that keep control flow in code (state machines, verification gates), tool use over MCP, sandboxed code execution (Amazon Bedrock AgentCore), structured output and guardrails; Claude Code plugins and agent-ready codebases
- **NLP and LLM pipelines**: transformer fine-tuning, grounded extraction harnesses, knowledge graphs, RAG with citations, embeddings and vector search, durable workflows on Temporal
- **Image generation and computer vision**: diffusion and image-editing models on ComfyUI, LoRA fine-tuning, inpainting and outpainting, segmentation, OCR, vision-LLM quality audits
- **Model serving and GPU inference**: self-hosted open-weight LLMs on vLLM (Qwen, Gemma) with FP8 weights, prefix and KV caching and guided decoding; throughput and cost benchmarks on H200-class GPUs; embedding-model workers; GPU autoscaling on RunPod and ECS
- **Evaluation and cost**: gold sets and benchmarks, tracing and evals with Opik, decision-model voting, prompt caching, model tiering
- **Data and platform**: self-hosted Airflow on ECS Fargate that I deployed, run and scale (Celery workers autoscaled on queue depth), Snowflake and DuckDB; data lakes on S3, Parquet and Iceberg with Athena and Glue; multi-account AWS, Terraform and CI/CD
- **Technical leadership**: reference architectures, LLM-gateway and evaluation standards, and platform tooling adopted by peer teams

### Background

- **2026–present**: NLP and agents
- **2024–2026**: Image generation and computer vision
- **2021–2024**: Data engineering and analytics
- **2020–2021**: Full-stack engineering and security automation

### Education

- **M.S. Computer Science (Machine Learning)**, Georgia Institute of Technology, 2026–present
  - **Machine learning**: Deep Learning · Natural Language Processing · Machine Learning · Reinforcement Learning · Machine Learning for Trading
  - **Artificial intelligence**: Artificial Intelligence · Knowledge-Based AI
  - **Systems and algorithms**: GPU Hardware & Software · Distributed Computing · Graduate Algorithms
- **Postgraduate Diploma in Advanced Computing**, C-DAC, 2019–2020, Grade A: operating systems, algorithms and data structures, C++, Java and Spring, full-stack web, databases and cloud computing
- **B.Tech, Electrical & Electronics Engineering**, KL University, 2012–2016

### Certifications

- **AWS**: Certified Solutions Architect – Professional (2023)
- **Astronomer**: DAG Authoring for Apache Airflow (2024) · Apache Airflow Fundamentals (2024)
- **DeepLearning.AI and Stanford Online**: Deep Learning Specialization · Machine Learning Specialization · Agentic AI (2025)

### Stack

- **Languages**: `Python` · `TypeScript` · `SQL`
- **Models and inference**: `PyTorch` · `Hugging Face Transformers` · `vLLM` · `LLM fine-tuning` · `LoRA` · `FP8 / BF16 serving` · `guided decoding` · `ComfyUI` · `OpenCV`
- **Agents and LLM apps**: `Claude Agent SDK` · `MCP` · `LangGraph` · `OpenAI and Anthropic SDKs` · `Bedrock AgentCore` · `Opik` · `pgvector`
- **Backend and data**: `FastAPI` · `Next.js` · `Temporal` · `Airflow` · `Celery` · `PostgreSQL` · `Snowflake` · `DuckDB` · `Athena` · `Parquet`
- **Infrastructure**: `AWS (ECS, SQS, Lambda)` · `Terraform` · `Docker` · `Kubernetes` · `RunPod` · `Replicate` · `GitHub Actions` · `Datadog`

### Contact

[LinkedIn](https://www.linkedin.com/in/vatadepalli/) · vatadepalli@hotmail.com
