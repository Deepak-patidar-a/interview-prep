# 01 · What is RAG? (Retrieval-Augmented Generation)

> **Source:** [Retrieval Augmented Generation | What is RAG | How does RAG Work](https://www.youtube.com/watch?v=X0btK9X0Xnk) by CampusX (Nitish Singh), ~59 min, Hindi
> **Series:** Generative AI using LangChain
> **Type:** Concepts only. The *next* video builds a RAG system in LangChain.

---

## TL;DR

- LLMs keep everything they know **inside their weights** (*parametric knowledge*). Prompting can only reach what's already in there.
- That fails in three cases: **private data**, **recent data** (knowledge cutoff), and **hallucination**.
- **Fine-tuning** can help, but it's expensive, needs experts, and has to be redone every time the data changes.
- **In-context learning** showed that big LLMs can learn a task from what you put **in the prompt**, with no weight updates.
- **RAG = in-context learning, but you put relevant *context* in the prompt instead of examples.** That context is *retrieved* from an external knowledge base.
- A RAG pipeline has 4 steps: **Indexing → Retrieval → Augmentation → Generation**.

---

## Roadmap of the video (Why → What → How)

| Part | Topic | Timestamp |
|---|---|---|
| Recap | 4 RAG components covered earlier: Document Loaders, Text Splitters, Vector Stores, Retrievers | [1:28](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=88s) |
| Why | How LLMs store knowledge | [3:39](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=219s) |
| Why | The 3 problems with plain prompting | [6:29](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=389s) |
| Why | Fine-tuning as a fix + its problems | [10:59](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=659s) |
| Why | In-context learning & few-shot prompting | [23:05](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=1385s) |
| What | From in-context learning → RAG | [31:29](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=1889s) |
| How | 4 steps of a RAG pipeline (overview) | [36:50](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=2210s) |
| How | Indexing in detail | [41:07](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=2467s) |
| How | Retrieval in detail | [49:05](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=2945s) |
| How | Augmentation & Generation | [53:02](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=3182s) |
| Wrap | How RAG solves the 3 problems + RAG vs fine-tuning | [55:14](https://www.youtube.com/watch?v=X0btK9X0Xnk&t=3314s) |

---

## 1. How LLMs store knowledge

- An LLM is a huge **transformer-based neural network** with billions of parameters (weights and biases).
- It is **pre-trained** on internet-scale text, so it picks up general knowledge about the world.
- That knowledge is stored **as numbers in the parameters**, so it's called **parametric knowledge**.
- More parameters means more capacity to store knowledge (7B < 13B < 70B ...).
- You access that knowledge through **prompting**: send a query, and the model generates the answer token by token from its parametric knowledge.

```mermaid
flowchart LR
    U[User] -->|prompt| L[LLM<br/>parametric knowledge]
    L -->|response| U
```

---

## 2. Three situations where plain prompting fails

| # | Problem | Why it happens | Example from video |
|---|---|---|---|
| 1 | **Private data** | The model never saw your data during pre-training | Asking ChatGPT about a specific point in a CampusX course video |
| 2 | **Recent data** | Every model has a **knowledge cutoff date** | "What's the biggest news in India today?" on an open-source model from Hugging Face |
| 3 | **Hallucination** | Generation is probabilistic, so the model can confidently invent facts | "Einstein played football for Germany in his early years" (made up) |

> 💡 ChatGPT *can* answer recent questions because it has **web search** as a tool, not because the base model knows. A plain downloaded model can't.

---

## 3. First fix: Fine-tuning

**Definition:** Take a pre-trained LLM and train it further on a **smaller, domain-specific dataset**.

**Analogy:**
- Engineering degree = **pre-training** (broad general knowledge)
- 2–3 months of on-the-job training at a company = **fine-tuning** (domain-specific skills)

### Types of fine-tuning

| Type | Data | Notes |
|---|---|---|
| **Supervised Fine-Tuning (SFT)** | Labeled `(prompt, desired output)` pairs, roughly 1K to 1M examples | Most commonly preferred |
| **Continued Pre-Training** | Unlabeled domain text (e.g., lecture transcripts) | Unsupervised; same training objective as pre-training |
| **RLHF** | Human feedback + reinforcement learning | Teaches the model how to *behave* |
| **LoRA / QLoRA** | — | *Parameter-efficient* methods (see below) |

### SFT process (4 steps)

1. **Collect data**: labeled prompt → desired-output pairs from your domain.
2. **Choose a method**: full-parameter fine-tuning, or parameter-efficient (LoRA / QLoRA).
3. **Train** for a few epochs (it's compute-heavy).
   - Full fine-tuning updates **all** weights.
   - LoRA/QLoRA **freeze the base weights** and train only a small set of extra weights.
4. **Evaluate**: exact match, factuality, hallucination rate, safety tests, etc.

### How fine-tuning addresses the 3 problems

- **Private data** ✅ Your data becomes part of the parametric knowledge.
- **Recent data** ⚠️ Works, but you must **re-fine-tune every time** data changes (new course added, old course removed...).
- **Hallucination** ✅ (partly) Add tricky prompts to the training set where the correct answer is *"I don't know"*, which teaches the model to stick to facts.

### ❌ Problems with fine-tuning

1. **Expensive**: training a huge model costs real compute money, even on a small dataset.
2. **Needs expertise**: you need proper AI engineers / data scientists.
3. **Painful to update**: every add or delete of knowledge means another fine-tuning run. A bad fit for domains where information changes fast.

---

## 4. Second fix: In-Context Learning (ICL)

**Definition:** A core capability of large LLMs (GPT-3, Claude, Llama...) where the model **learns to solve a task purely from examples in the prompt, without updating its weights.**

### Few-shot prompting example (sentiment analysis)

```text
Below are examples of text labeled with their sentiment.
Use the examples to determine the sentiment of the final text.

Text: "I love this phone. It's so smooth."   → Positive
Text: "This app crashes a lot."              → Negative
Text: "The camera is amazing."               → Positive

Text: "I hate the battery life."             → ?
```

The model learns the pattern from the examples and answers **Negative**.
The same idea works for named-entity recognition, math problems, or tasks from your own domain.

> Prompts with examples like this are called **few-shot prompts**.

### ICL is an *emergent property*

- **Emergent property:** a behavior that **suddenly appears** once a system reaches a certain scale or complexity, even though nobody explicitly programmed it.
- GPT-1 / GPT-2 (smaller) → ICL was unreliable.
- **GPT-3 (~175B parameters)** → ICL clearly showed up.
- Landmark paper: **"Language Models are Few-Shot Learners"** (Brown et al., OpenAI, 2020). This is where in-context learning was first discussed at length. 📄 [arXiv:2005.14165](https://arxiv.org/abs/2005.14165)
  - Key argument: humans can do a new language task from a few examples, while fine-tuning needs thousands of labeled rows. Can LLMs work like humans? With GPT-3, yes.
- Later models (GPT-3.5, GPT-4...) got much better at ICL thanks to alignment techniques (SFT, RLHF).

---

## 5. From In-Context Learning → RAG 🎯

**Key idea:** Instead of putting *examples* in the prompt, put **the context needed to answer the question**.

### Example: doubt-solving chatbot on a course website

- A 2-hour lecture on **linear regression**.
- A student has a doubt about **gradient descent**.
- Send the LLM **two things**:
  1. The student's question
  2. The transcript of the part of the lecture where gradient descent is taught (e.g., minute 5 to 25)
- The model uses that context plus its own parametric knowledge to answer.

> **RAG** is a way to make a language model smarter by giving it **extra information at the moment you ask your question**.

```mermaid
flowchart LR
    Q[User query] --> P[Prompt]
    C[Context<br/>relevant knowledge] --> P
    P --> L[LLM<br/>parametric knowledge]
    L --> R[Response]
```

### Typical RAG prompt template

```text
You are a helpful assistant.
Answer the question ONLY from the provided context.
If the context is insufficient, just say "I don't know".

Context:
{context}

Question:
{question}
```

> The *"only from the context / say I don't know"* instruction is what reduces hallucination.

---

## 6. How RAG works: the 4-step pipeline

RAG is a **marriage of two concepts**:
- **Information Retrieval**: a very old computer science topic
- **Text Generation**: became popular with LLMs

```mermaid
flowchart TD
    subgraph IDX["① INDEXING (offline, done once / on updates)"]
        D[Source docs<br/>PDF, Drive, S3, YouTube...] --> L1[Document ingestion<br/>Document Loaders]
        L1 --> S[Text chunking<br/>Text Splitters]
        S --> E[Embedding generation<br/>Embedding model]
        E --> V[(Vector store<br/>vectors + chunk text + metadata)]
    end

    subgraph RT["② RETRIEVAL (at query time)"]
        Q[User query] --> QE[Embed query<br/>same embedding model]
        QE --> SS[Semantic search<br/>similarity / MMR / ...]
        V --> SS
        SS --> RK[Rank / re-rank]
        RK --> TOP[Top-k chunks = context]
    end

    subgraph AUG["③ AUGMENTATION"]
        TOP --> PR[Prompt = instructions + context + query]
        Q --> PR
    end

    subgraph GEN["④ GENERATION"]
        PR --> LLM[LLM]
        LLM --> ANS[Answer]
    end
```

### Step ① Indexing: build the external knowledge base

> *Indexing is the process of preparing your knowledge base so it can be searched efficiently at query time.*

| Sub-step | What happens | LangChain tools mentioned |
|---|---|---|
| **1. Document ingestion** | Load source knowledge into memory (from your server, Google Drive, AWS S3...) | Document loaders: `PyPDFLoader`, `YoutubeLoader`, `WebBaseLoader`... |
| **2. Text chunking** | Break the big document into **small, semantically meaningful chunks** | `RecursiveCharacterTextSplitter` (most popular), semantic chunker, HTML / Markdown splitters |
| **3. Embedding generation** | Convert each chunk into a **dense vector** that captures its meaning | OpenAI embeddings, Sentence-Transformers, etc. |
| **4. Storage** | Store **vector + original chunk text + metadata** in a vector store | Local: **FAISS**, **Chroma** · Cloud: **Pinecone**, **Weaviate**, **Milvus**, **Qdrant** |

**Why chunk at all?**
1. **Context length limit**: an LLM can only take so many tokens in a prompt.
2. **Semantic search quality** is poor on very large documents.

> ⚠️ Chunks should be **meaningful**: ideally one topic per chunk, never cut off mid-thought.

### Step ② Retrieval: find the relevant chunks

> *Retrieval is the real-time process of finding the most relevant pieces of information from a pre-built index (the vector store), based on the user's question.*
> Basically: "From everything I know, which 3–5 chunks are most helpful for this query?"

The **retriever** does 4 things:
1. **Embed the query** using the **same embedding model** as indexing (same dimensions).
2. **Search** the vector store for the closest vectors: simple semantic search, or advanced methods like **MMR** or **contextual compression**.
3. **Rank** the results (e.g., by **cosine similarity**) or use advanced **re-ranking** algorithms.
4. **Fetch the text** of the top-ranked chunks. **That text is the context.**

Example: in a linear regression lecture split into chunks about OLS, multiple linear regression, and gradient descent (×2), a gradient descent question retrieves only the **two gradient descent chunks**.

### Step ③ Augmentation: build the prompt

Combine **user query + retrieved context** into one prompt (template above).
It's called *augmentation* because you are **adding extra knowledge on top of** the model's parametric knowledge.

### Step ④ Generation: get the answer

Send the prompt to the LLM. It uses its **text-generation ability + in-context learning** to answer from its parametric knowledge **plus** the injected context.

---

## 7. How RAG solves the 3 problems

| Problem | How RAG solves it |
|---|---|
| **Private data** | The knowledge base is built **from your own data**, so context and answers come from your data. |
| **Recent data** | Just add new articles/docs to the knowledge base (embed → store). **No retraining.** |
| **Hallucination** | Answers are **grounded** in the provided context, and the prompt says "answer only from the context, else say I don't know". |

### RAG vs Fine-tuning

| | Fine-tuning | RAG |
|---|---|---|
| Changes model weights? | ✅ Yes | ❌ No |
| Needs labeled dataset? | ✅ Usually (SFT) | ❌ Use documents as they are |
| Cost | 💸 High (training compute) | 💰 Lower |
| Expertise needed | High | Lower |
| Updating knowledge | Re-train every time | Add/remove docs in the vector store |
| Complexity | Higher | Simpler |

> 🧠 **Bottom line:** For private, frequently changing, or fact-sensitive knowledge, RAG is the **cheaper and simpler** option. Advanced RAG systems are built by improving this basic setup.

---

## 8. Map to LangChain components (from earlier videos in the series)

| RAG step | LangChain component |
|---|---|
| Document ingestion | **Document Loaders** |
| Text chunking | **Text Splitters** |
| Embedding + storage | **Embeddings** + **Vector Stores** |
| Retrieval | **Retrievers** |
| Augmentation | **Prompt Templates** |
| Generation | **Chat Models / LLMs** |

<details>
<summary>🧪 Minimal code sketch (my addition, not shown in this video)</summary>

```python
# pip install langchain langchain-community langchain-openai langchain-text-splitters faiss-cpu pypdf
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import FAISS
from langchain_core.prompts import PromptTemplate

# ① Indexing
docs = PyPDFLoader("notes.pdf").load()
chunks = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200).split_documents(docs)
vector_store = FAISS.from_documents(chunks, OpenAIEmbeddings())

# ② Retrieval
retriever = vector_store.as_retriever(search_type="similarity", search_kwargs={"k": 4})
question = "How do we perform the optimization step in gradient descent?"
context = "\n\n".join(d.page_content for d in retriever.invoke(question))

# ③ Augmentation
prompt = PromptTemplate.from_template(
    "You are a helpful assistant.\n"
    "Answer ONLY from the provided context. If the context is insufficient, say you don't know.\n\n"
    "Context:\n{context}\n\nQuestion: {question}"
).invoke({"context": context, "question": question})

# ④ Generation
print(ChatOpenAI(model="gpt-4o-mini").invoke(prompt).content)
```
</details>

---

## 🔁 Quick revision

- **Parametric knowledge** = knowledge stored in model weights.
- **3 problems:** private data · knowledge cutoff · hallucination.
- **Fine-tuning** = retrain a pre-trained LLM on domain data (SFT, continued pre-training, RLHF, LoRA/QLoRA). Downsides: cost, expertise, re-training on every update.
- **In-context learning** = learn a task from examples in the prompt, no weight update. **Emergent** at GPT-3 scale (175B). Paper: *Language Models are Few-Shot Learners*.
- **RAG** = ICL with **retrieved context** instead of examples.
- **Pipeline:** Indexing (load → chunk → embed → store) → Retrieval (embed query → search → rank → fetch) → Augmentation (prompt) → Generation (LLM).
- Use the **same embedding model** for chunks and queries.
- **Grounding prompt:** "Answer only from the context; otherwise say I don't know."

## ❓ Self-test

1. What is parametric knowledge, and why does a bigger model hold more of it?
2. Name the three situations where plain prompting fails. Give one example of each.
3. What is the difference between supervised fine-tuning and continued pre-training?
4. Why is fine-tuning a poor fit for a course catalog that changes every week?
5. What does it mean that in-context learning is an *emergent property*?
6. How is RAG different from few-shot prompting?
7. List the four sub-steps of indexing. Why do we chunk documents?
8. Why must the query be embedded with the same model used for the chunks?
9. Name two local and two cloud vector stores.
10. Which part of a RAG system reduces hallucination, and how?

<details>
<summary>Answers</summary>

1. Knowledge stored as numbers in the model's weights and biases. More parameters means more capacity to store it.
2. Private data (your course videos), recent data (today's news, past the cutoff), hallucination (made-up facts stated confidently).
3. SFT uses labeled prompt→output pairs. Continued pre-training uses unlabeled domain text with the same objective as pre-training.
4. Every add or removal of a course needs another costly fine-tuning run.
5. It wasn't explicitly programmed. It appeared once models reached a large scale (GPT-3, ~175B parameters).
6. Few-shot puts *examples of how to solve the task* in the prompt. RAG puts the *knowledge needed to answer* (retrieved context) in the prompt.
7. Ingestion → chunking → embedding → storage. Chunking works around context-length limits and improves semantic search quality.
8. Similarity is computed in one vector space. Different models produce incompatible vectors (and often different dimensions).
9. Local: FAISS, Chroma. Cloud: Pinecone, Weaviate, Milvus, Qdrant.
10. Augmentation: grounding the answer in retrieved context, plus the instruction to say "I don't know" when the context is insufficient.
</details>
