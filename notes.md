# AI Foundations & Engineering Notes

---

## 1. AI Foundations

**Artificial Intelligence (AI)** refers to the simulation of human intelligence in machines that are programmed to think, learn, and solve problems. AI spans several subfields:

- **Machine Learning (ML):** Algorithms that learn patterns from data.
- **Deep Learning (DL):** A subset of ML using neural networks with many layers.
- **Natural Language Processing (NLP):** Enabling machines to understand and generate human language.
- **Computer Vision:** Enabling machines to interpret visual information.
- **Reinforcement Learning (RL):** Learning through trial and error via rewards and penalties.

**Key Concepts:**
- **Supervised Learning:** Training on labeled data.
- **Unsupervised Learning:** Finding hidden patterns in unlabeled data.
- **Neural Networks:** Computing systems inspired by biological neurons.
- **Model Training:** The process of optimizing a model to minimize error on a dataset.

---

## 2. AI Engineering

**AI Engineering** is the discipline of designing, building, deploying, and maintaining AI systems in production. It bridges research and real-world application.

**Core Responsibilities:**
- **Data Engineering:** Collecting, cleaning, and preparing datasets.
- **Model Development:** Selecting algorithms, training, and evaluating models.
- **MLOps (Machine Learning Operations):** Automating training pipelines, versioning models, and managing deployments.
- **Infrastructure:** Managing compute resources (GPUs, cloud services, edge devices).
- **Monitoring & Observability:** Tracking model performance, drift, and failures in production.
- **Governance & Ethics:** Ensuring fairness, transparency, and compliance.

**Key Tools & Platforms:**
- Frameworks: TensorFlow, PyTorch, JAX
- Orchestration: Kubernetes, Docker, MLflow
- Cloud: AWS SageMaker, Google Vertex AI, Azure AI

---

## 3. What is an LLM?

**LLM (Large Language Model)** is a type of AI model based on deep learning, specifically the Transformer architecture, trained on vast amounts of text data to understand and generate human-like language.

**Characteristics:**
- **Scale:** Billions (or trillions) of parameters.
- **Generative:** Can produce coherent text, code, summaries, and more.
- **General-Purpose:** Can be fine-tuned or prompted for a wide variety of tasks.
- **Pre-trained & Fine-tuned:** Typically pre-trained on large corpora, then adapted for specific domains.

**Examples:** GPT-4, Claude, LLaMA, Gemini, Mistral.

---

## 4. AI Coding Agent

**AI Coding Agent** (also known as an AI coding assistant or agent) is an AI-powered tool or system that autonomously or semi-autonomously assists with software development tasks.

**Capabilities:**
- **Code Generation:** Writing functions, classes, and boilerplate from natural language descriptions.
- **Code Review:** Suggesting improvements, detecting bugs, and enforcing style.
- **Refactoring:** Restructuring code without changing external behavior.
- **Debugging:** Identifying errors and proposing fixes.
- **Testing:** Generating unit tests and test cases.
- **Documentation:** Auto-generating docstrings and inline comments.

**How It Works:**
- Uses an LLM as its core engine.
- Receives context from the codebase (file structure, existing code, dependencies).
- Executes actions via tools (file read/write, terminal commands, API calls).
- Iterates in a loop: observe -> think -> act.

**Examples:** GitHub Copilot, Cursor, Devin, OpenCode.

---

## 5. What Is a Language Model?

A **Language Model (LM)** is a statistical or neural model that predicts the probability of a sequence of words (or tokens). It captures the structure, grammar, and semantics of language.

**Types:**
- **Statistical LMs:** N-gram models based on frequency counts.
- **Neural LMs:** Use Recurrent Neural Networks (RNNs), LSTMs, or Transformers.
- **Large LMs (LLMs):** Transformer-based models with massive scale and emergent capabilities.

**What It Does:**
- Given a sequence, it calculates `P(next_token | previous_tokens)`.
- By repeatedly sampling the next token, it can generate text, complete sentences, translate, summarize, and answer questions.

---

## 6. What is Context?

**Context** refers to the information provided to the model (or the information the model retains) that influences its understanding and output for a specific task.

**Types of Context:**
- **Prompt Context:** The immediate input text given in the prompt (instructions + examples + user query).
- **Conversation History:** Previous turns in a chat that the model uses to maintain continuity.
- **System Context:** Hidden instructions or persona definitions guiding behavior.
- **Retrieved Context:** External data fetched via RAG (Retrieval-Augmented Generation) to ground answers in facts.

**Why It Matters:**
- LLMs are stateless by default; context is how you inject memory, relevance, and specificity.
- Longer context windows allow the model to reason over larger documents or codebases.

---

## 7. Tokens and Why We Need Them

**Tokens** are the basic units of text that an LLM processes. A token can be a word, part of a word, a punctuation mark, or even a single character, depending on the tokenizer.

**Why Tokenization is Necessary:**
- **Efficiency:** Models operate on fixed-size vocabularies (e.g., 32k to 200k tokens) rather than infinite words.
- **Standardization:** Converts raw text into numerical IDs that neural networks can process.
- **Handling Subwords:** Allows the model to understand rare words by breaking them into known subwords (e.g., "unhappiness" -> ["un", "happiness"]).
- **Uniformity:** Works across languages, code, and symbols.

**Token Limits:**
- Models have a **context window** measured in tokens (e.g., 4k, 128k, 1M tokens).
- Both input and output count toward this limit.
- Exceeding the limit requires truncation, summarization, or RAG.

**Approximate Rule of Thumb:** 1 token ~ 0.75 English words.

---

## 8. Prompt Engineering

**Prompt Engineering** is the practice of designing and refining input prompts to guide an LLM toward producing desired, accurate, and high-quality outputs.

**Core Techniques:**
- **Zero-Shot Prompting:** Asking the model to perform a task without examples.
- **Few-Shot Prompting:** Providing a few input-output examples to steer the model.
- **Chain-of-Thought (CoT):** Encouraging the model to show its reasoning step-by-step.
- **Role Prompting:** Assigning a persona (e.g., "You are an expert Python developer").
- **Structured Output:** Specifying formats like JSON, Markdown, or XML.

**Best Practices:**
1. **Be Specific & Clear:** Vague prompts yield vague answers.
2. **Provide Context:** Give background necessary for the task.
3. **Use Delimiters:** Separate instructions, context, and examples clearly (e.g., triple backticks, XML tags).
4. **Iterate & Evaluate:** Test variations and measure output quality.
5. **Constraint Setting:** Define length, tone, style, and what to avoid.
6. **Break Complex Tasks:** Split large tasks into smaller, chained steps.

**Why It Matters:**
- It is the primary interface for leveraging pre-trained LLMs.
- Good prompts significantly improve accuracy, reduce hallucinations, and lower API costs.

---

## 9. Open Source AI Models

An **open source AI model** is a machine learning model whose **architecture, weights (parameters), and often training code are publicly released** under a permissive license, allowing anyone to use, study, modify, and distribute it.

### Key Characteristics

| Element | What it means |
| :--- | :--- |
| **Open Weights** | The trained model files are available for download. |
| **Open Architecture** | The neural network design is documented or code is shared. |
| **Open Data/Code** | Sometimes the training dataset and scripts are also shared (not always). |
| **License** | A legal framework (e.g., Apache 2.0, MIT, LLaMA License) defining how you can use it. |

### Open Source vs. Closed Source

| Feature | Open Source Models | Closed Source Models |
| :--- | :--- | :--- |
| **Access** | Download and run locally or on your own servers. | Accessed only via an API (e.g., GPT-4, Claude). |
| **Cost** | Usually free to download; you pay for your own compute. | Pay-per-use (tokens/API calls). |
| **Customization** | Can be fine-tuned, quantized, or modified. | No direct access to weights; limited customization. |
| **Privacy** | Data stays on your machine. | Data sent to the provider's servers. |
| **Examples** | LLaMA, Mistral, Qwen, DeepSeek, Gemma | GPT-4o, Claude 3.5, Gemini 1.5 Pro |

### Why Do Open Source Models Matter?
1. **Accessibility:** Researchers, startups, and individuals can experiment without high API costs.
2. **Transparency:** The community can audit the model for bias, safety, and capabilities.
3. **Innovation:** Developers build fine-tuned versions, new applications, and integrations.
4. **Privacy:** You can run them entirely offline (air-gapped), keeping sensitive data secure.

### Important Note on "Open"
Not all "open" models are equally free. Some are **"open weights"** (you get the model file but not the training data or full code), while others are **fully open source** (everything is shared). Always check the license before using one commercially.

---

## 10. Closed Source AI Models

**Closed source AI models** are machine learning models whose architecture, weights, training data, and implementation details are kept proprietary by the organization that created them. Access is provided only through controlled interfaces, typically APIs or web applications.

### Key Characteristics
- **Proprietary:** Owned and controlled by a single company or organization.
- **API-Only Access:** Users send inputs and receive outputs without direct access to the underlying model files.
- **Black Box:** Internal workings, training data, and exact parameters are not disclosed.
- **Managed Infrastructure:** The provider handles hosting, scaling, security, and updates.

### Major Providers & Models
| Provider | Notable Models |
| :--- | :--- |
| **OpenAI** | GPT-4, GPT-4o, GPT-3.5, DALL-E, Sora |
| **Anthropic** | Claude 3 (Opus, Sonnet, Haiku), Claude 3.5 Sonnet |
| **Google** | Gemini 1.5 (Ultra, Pro, Flash), Gemini Nano |
| **Microsoft** | Copilot models, Azure OpenAI exclusives |
| **Cohere** | Command, Embed, Rerank |
| **AI21 Labs** | Jurassic, Jamba |
| **Midjourney** | Image generation models |
| **Runway** | Video generation models |
| **xAI** | Grok (API-only versions) |
| **Amazon** | Titan (via Bedrock) |

### Advantages
- **State-of-the-Art Performance:** Often represent the current capability frontier.
- **Ease of Use:** No setup, infrastructure, or GPU management required.
- **Reliability:** Professionally managed with SLAs, monitoring, and support.
- **Safety Guardrails:** Built-in content filtering, moderation, and abuse prevention.

### Disadvantages
- **Cost:** Pay-per-use can become expensive at scale.
- **Vendor Lock-in:** Dependency on a single provider's API and pricing.
- **Privacy:** Data must be sent to the provider's servers.
- **Limited Customization:** Cannot fine-tune or modify the model directly.
- **Black Box:** Hard to audit for bias, hallucinations, or reasoning errors.

### The Trend
Frontier-level models (the most capable at any given time) tend to remain closed source, while slightly older or smaller versions are often open-sourced later to build ecosystems.

---

## 11. Model Recommendations by Use Case

The "best" model depends entirely on your task, budget, latency, and privacy needs. Below is a research-based breakdown of leading open and closed source models by purpose.

### 1. General-Purpose Chat & Reasoning
**Closed Source:**
- **OpenAI GPT-4o / o3:** Excellent all-around reasoning, instruction following, and tool use. Best for complex multi-step tasks.
- **Anthropic Claude 3.5 Sonnet / Claude 4:** Outstanding reasoning, safety, and nuanced writing. Known for very low hallucination rates.
- **Google Gemini 2.0 Flash / Pro:** Strong reasoning with massive context windows (up to 1M+ tokens). Great for document analysis.

**Open Source:**
- **DeepSeek-V3 / R1:** Near-frontier performance on reasoning and coding; extremely cost-efficient. R1 specializes in step-by-step reasoning.
- **Meta LLaMA 3 / 3.1 (70B/405B):** Highly capable generalist, great for fine-tuning and enterprise deployment.
- **Alibaba Qwen2.5 / Qwen3:** Strong multilingual performance and competitive benchmarks across math, coding, and reasoning.

### 2. Coding & Software Development
**Closed Source:**
- **OpenAI o3 / GPT-4o:** Best-in-class for architecture design, debugging, and complex refactoring.
- **Anthropic Claude 3.5 Sonnet:** Exceptional at understanding large codebases and generating clean, maintainable code.
- **GitHub Copilot (powered by OpenAI):** Best for real-time autocomplete and boilerplate generation inside IDEs.

**Open Source:**
- **DeepSeek-Coder-V2:** One of the top open models specifically trained for code; supports 300+ languages.
- **Meta CodeLlama / LLaMA 3:** Solid for general coding tasks and can be fine-tuned for internal codebases.
- **Mistral Codestral:** Strong performance on fill-in-the-middle (FIM) tasks, ideal for autocomplete.

### 3. Long-Context Document Analysis
**Closed Source:**
- **Google Gemini 1.5 Pro / 2.0 Pro:** 1M–2M token context window. Best for analyzing entire books, legal contracts, or massive repos.
- **Anthropic Claude 3:** 200k context window with excellent recall ("needle in a haystack" tests).

**Open Source:**
- **Meta LLaMA 3.1 405B:** 128k context support; good for long-document Q&A when run on sufficient hardware.
- **Qwen2.5:** Strong long-context retrieval and summarization capabilities.

### 4. Vision & Multimodal (Text + Image)
**Closed Source:**
- **OpenAI GPT-4o:** Native vision understanding; excellent at interpreting charts, diagrams, and photos.
- **Google Gemini 2.0 Flash:** Fast and accurate image and video understanding.
- **Anthropic Claude 3.5 Sonnet:** Strong visual reasoning and OCR capabilities.

**Open Source:**
- **LLaVA (Large Language and Vision Assistant):** Best open-source multimodal model for research and local deployment.
- **Qwen-VL / Qwen2-VL:** Highly capable open vision-language models supporting multiple image inputs.
- **BakLLaVA:** Optimized for local running with decent image comprehension.

### 5. Image Generation
**Closed Source:**
- **Midjourney v6.1:** Best overall aesthetic quality and artistic control.
- **OpenAI DALL-E 3:** Excellent prompt adherence and integration with ChatGPT.
- **Adobe Firefly:** Best for commercial-safe, enterprise design workflows.

**Open Source:**
- **Stable Diffusion 3 / SDXL:** Most flexible open image model; huge ecosystem of LoRAs and ControlNets.
- **FLUX.1 (Black Forest Labs):** Near-Midjourney quality, available in open weights (dev/schnell versions).

### 6. Video Generation
**Closed Source:**
- **OpenAI Sora:** High-fidelity, coherent long-form video generation.
- **Runway Gen-3 Alpha:** Strong for creative filmmaking and motion control.
- **Google Veo 2:** High-quality cinematic video generation.

**Open Source:**
- **CogVideo / CogVideoX:** Best open-source text-to-video models for research and experimentation.
- **Open-Sora:** Community effort to replicate Sora-like capabilities.

### 7. Audio & Voice
**Closed Source:**
- **OpenAI Whisper API + TTS:** Best integrated speech-to-text and text-to-speech pipeline.
- **ElevenLabs:** Industry standard for realistic, emotional voice cloning and synthesis.

**Open Source:**
- **OpenAI Whisper (open weights):** Best open-source speech recognition across 99 languages.
- **Meta MMS (Massively Multilingual Speech):** Excellent for low-resource languages.
- **Coqui TTS / Piper:** Best open text-to-speech engines for local deployment.
- **Bark (Suno):** Open-source generative audio model for realistic voice and sound effects.

### 8. Local / On-Device / Low-Cost Deployment
**Open Source (Small Models):**
- **Microsoft Phi-4 / Phi-3:** Tiny but surprisingly capable; runs well on consumer laptops and phones.
- **Google Gemma 3 (4B/12B/27B):** Excellent efficiency-to-performance ratio for edge devices.
- **Meta LLaMA 3.2 (1B/3B/11B):** Optimized for mobile and on-device inference.
- **Mistral 7B:** The original "small but mighty" model; still a great default for local chatbots.
- **Llama.cpp / Ollama:** Tools to run the above models efficiently on CPUs/Macs.

### Summary Quick-Reference Table

| Purpose | Best Closed Source | Best Open Source |
| :--- | :--- | :--- |
| General Chat & Reasoning | GPT-4o, Claude 3.5 Sonnet | DeepSeek-V3, LLaMA 3.1 405B |
| Coding | Claude 3.5 Sonnet, o3 | DeepSeek-Coder-V2, Codestral |
| Long Documents | Gemini 1.5 Pro | LLaMA 3.1 405B |
| Vision / Multimodal | GPT-4o, Gemini 2.0 | Qwen2-VL, LLaVA |
| Image Gen | Midjourney, DALL-E 3 | FLUX.1, SDXL |
| Video Gen | Sora, Runway Gen-3 | CogVideoX |
| Speech-to-Text | Whisper API | Whisper (local) |
| Local / Edge | N/A (API required) | Phi-4, Gemma 3, Mistral 7B |

> **Note:** The AI landscape evolves rapidly. Benchmarks and leaderboards (e.g., LMSYS Chatbot Arena, Hugging Face Open LLM Leaderboard) are the best real-time sources for comparing model quality.

---

## 12. Running Open Source Models on a 16 GB RAM / 256 GB HDD Machine

With **16 GB of system RAM**, the **RAM is the bottleneck**, not the 256 GB disk. Model weights must fit into RAM to run. The good news is that **7B–8B parameter models** (quantized to ~4–5 GB) run very well on this hardware and leave headroom for the OS and context.

### Your Sweet Spot: 7B – 8B Parameters (Q4_K_M Quantization)

| Model | Size | Why It’s Great for 16 GB RAM |
| :--- | :--- | :--- |
| **Meta LLaMA 3.1 8B Instruct** | ~5 GB (Q4_K_M) | Best all-rounder. Strong reasoning, coding, and instruction following for its class. The safest default choice. |
| **Mistral 7B Instruct v0.3** | ~4.5 GB (Q4_K_M) | Extremely fast and efficient. Excellent at creative writing and general chat. |
| **Qwen2.5 7B Instruct** | ~4.5 GB (Q4_K_M) | Top-tier multilingual support. Great for coding and math benchmarks in the 7B class. |
| **DeepSeek-R1 Distill (Qwen 7B or LLaMA 8B)** | ~4.5–5 GB (Q4_K_M) | Gives you advanced "step-by-step reasoning" (like OpenAI o1) in a tiny package. Great for math and logic. |
| **Google Gemma 3 4B IT** | ~2.5–3 GB (Q4_K_M) | Newer architecture. Surprisingly capable for only 4B parameters; leaves tons of RAM free for huge context windows. |
| **Microsoft Phi-4 (14B)** | ~8–9 GB (Q4_K_M) | **Pushing your limit.** It is one of the smartest small models, but on 16 GB system RAM it will be slow and may use disk swap. Only try this if you close all other apps. |

### What to Avoid
- **13B / 14B models at full precision:** They will likely crash or freeze your system.
- **70B models:** Impossible on 16 GB RAM.
- **Uncensored/unquantized models:** A 7B model at FP16 is ~14 GB — too big. Always download **GGUF** or **GPTQ** quantized versions (Q4_K_M or Q5_K_S).

### Best Tools to Run Them Locally
1. **Ollama** (Easiest)  
   Install → `ollama run llama3.1:8b`  
   Automatically downloads the correct quantized version.
2. **LM Studio** (Best GUI)  
   Shows you a RAM estimate before you load the model. Very beginner-friendly.
3. **llama.cpp** (Most Control)  
   Best for power users who want to tweak context size and CPU threads.

### Top Recommendation
Start with **LLaMA 3.1 8B Instruct** or **DeepSeek-R1 Distill LLaMA 8B** via **Ollama**. They offer the best balance of quality, speed, and stability on 16 GB RAM.

> **Tip:** If you have a dedicated GPU (e.g., an 8 GB VRAM graphics card), you can offload part of the model to the GPU and potentially run larger models much faster.

---

*Last updated: May 23, 2026*
