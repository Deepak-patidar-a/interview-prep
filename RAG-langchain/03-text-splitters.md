# 03 · Text Splitters in LangChain

> **Source:** [Text Splitters in LangChain | Generative AI using LangChain | Video 11](https://www.youtube.com/watch?v=SEWS9P4ODmc) by CampusX (Nitish Singh), ~59 min, Hindi
> **Code from the video:** [campusx-official/langchain-text-splitters](https://github.com/campusx-official/langchain-text-splitters)
> **Docs:** [LangChain · Text splitters](https://python.langchain.com/docs/concepts/text_splitters/)

---

## TL;DR

- **Text splitting** = breaking large text (articles, PDFs, HTML pages, books) into **smaller, manageable chunks** that an LLM can handle well.
- **Why:** context-length limits, better embeddings, better semantic search, better summaries, less compute.
- **4 types of splitters:**
  1. **Length-based**: `CharacterTextSplitter`. Fast and simple, but cuts mid-word or mid-sentence.
  2. **Text-structure-based**: `RecursiveCharacterTextSplitter`. Tries paragraph → line → word → character. ⭐ **Most used.**
  3. **Document-structure-based**: `RecursiveCharacterTextSplitter.from_language(...)` for code, Markdown, HTML...
  4. **Semantic-meaning-based**: `SemanticChunker` (experimental). Splits where the topic changes, using embeddings.
- **`chunk_overlap`** keeps some shared text between neighbouring chunks so context isn't lost. **10–20% of `chunk_size`** is a good starting point for RAG.

---

## Video map

| Topic | Timestamp |
|---|---|
| Intro | [0:00](https://www.youtube.com/watch?v=SEWS9P4ODmc) |
| What is text splitting & why it matters | [0:37](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=37s) |
| Length-based splitting | [9:55](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=595s) |
| ↳ Loader + splitter workflow | [16:30](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=990s) |
| ↳ Chunk overlap | [19:55](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=1195s) |
| Text-structure-based splitting | [23:31](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=1411s) |
| ↳ Worked example (step by step) | [26:10](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=1570s) |
| Document-structure-based splitting | [39:05](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=2345s) |
| Semantic-meaning-based splitting | [48:26](https://www.youtube.com/watch?v=SEWS9P4ODmc&t=2906s) |

---

## 1. What is text splitting?

> *Text splitting is the process of breaking large chunks of text (like articles, PDFs, HTML pages, or books) into smaller, manageable pieces (chunks) that an LLM can handle effectively.*

- You could split by **page**, by **paragraph**, by a fixed **size**, or by **meaning**.
- The code that does it is called a **text splitter**.
- 📌 **Rule of thumb:** never feed one huge text to an LLM at once. Split it first. Output quality improves a lot.

```mermaid
flowchart LR
    L[Document Loader] -->|"list[Document]"| S[Text Splitter]
    S -->|"list[Document] (chunks)"| E[Embeddings → Vector Store]
```

---

## 2. Why text splitting matters

| # | Reason | Explanation |
|---|---|---|
| 1 | **Overcome model limits** | LLMs and embedding models have a max input size (context length). A 100,000-word PDF won't fit into a model with a 50,000-token limit. Splitting lets you process documents that would otherwise exceed it. |
| 2a | **Better embeddings** | One vector for a huge text can't capture all its meaning. Smaller chunks give vectors that represent meaning more accurately. |
| 2b | **Better semantic search** | Searching over focused chunks gives **more precise** matches than searching over one big text. |
| 2c | **Better summarization** | On big texts, LLMs tend to **drift** (go off-topic) or **hallucinate**. Chunked input gives better summaries. |
| 3 | **Optimize compute** | Smaller chunks use **less memory** and can be **processed in parallel**. |

**IPL example (embeddings + semantic search):**
- A text has one paragraph each on **CSK**, **MI**, and **RCB**.
- One embedding for the whole text = a blurry mix of all three teams.
- Split into **3 chunks**, embed each separately. The query *"Which IPL team does Virat Kohli play for?"* matches the **RCB** chunk best.

---

## 3. Length-based splitting → `CharacterTextSplitter`

**Idea:** decide the chunk size **upfront** (in characters or tokens), walk through the text, and cut every *N* units.

| ✅ Pros | ❌ Cons |
|---|---|
| Simplest and **fastest** | Ignores **grammar, linguistic structure, and meaning** |
| Easy to implement | Cuts **mid-word, mid-sentence, mid-paragraph** |
| | A paragraph about one topic can be split in half, so its meaning is spread across two chunks and the embeddings get worse |

> Fast, but **not used much** in practice for those reasons.
> 🔍 Try splitters visually with [ChunkViz](https://chunkviz.up.railway.app/) (the visualizer tool used in the video).

### Code: split a plain string

```python
from langchain_text_splitters import CharacterTextSplitter

splitter = CharacterTextSplitter(
    chunk_size=100,     # max characters per chunk
    chunk_overlap=0,    # explained below
    separator=''        # '' = cut exactly at the limit, anywhere
)

chunks = splitter.split_text(text)    # → list[str]
```

### Code: connect a Document Loader + Text Splitter

```python
from langchain_text_splitters import CharacterTextSplitter
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader('dl-curriculum.pdf')
docs = loader.load()                  # 1 Document per page

splitter = CharacterTextSplitter(chunk_size=200, chunk_overlap=0, separator='')

result = splitter.split_documents(docs)   # ← split_documents for Document objects
print(result[1].page_content)             # each chunk is itself a Document
```

| Method | Input | Output |
|---|---|---|
| `split_text(text)` | `str` | `list[str]` |
| `split_documents(docs)` | `list[Document]` | `list[Document]` (chunks keep metadata) |
| `create_documents([texts])` | `list[str]` | `list[Document]` |

> ⚠️ **Import note:** the video uses `from langchain.text_splitter import ...`. In current LangChain versions, splitters live in their own package:
> ```bash
> pip install langchain-text-splitters
> ```
> ```python
> from langchain_text_splitters import CharacterTextSplitter, RecursiveCharacterTextSplitter, Language
> ```

---

## 4. Chunk overlap ⭐

**`chunk_overlap`** = how many characters **two consecutive chunks share**.

```
chunk_size=20, chunk_overlap=5
text:    abcdefghijklmnopqrstuvwxyz0123456789
chunk 1: abcdefghijklmnopqrst
chunk 2:                pqrstuvwxyz012345678     ← starts 5 chars back
chunk 3:                               456789
```

- **Why:** when text is cut abruptly, context gets lost. Starting the next chunk **a little earlier** carries that context over.
- **Trade-off:**
  - Too little overlap → context lost at cut points
  - Too much overlap → **more chunks** → more compute and storage
- 📌 **Rule of thumb for RAG:** overlap = **10–20% of `chunk_size`** (e.g., chunk 100 → overlap 10–20). Scale it up with chunk size.

---

## 5. Text-structure-based splitting → `RecursiveCharacterTextSplitter` ⭐⭐

**Idea:** text has a natural **hierarchy**: paragraphs → sentences/lines → words → characters. Use it to split at **natural boundaries**.

**Default separators, tried in order:**

| Separator | Represents |
|---|---|
| `"\n\n"` | Paragraph |
| `"\n"` | Line / sentence |
| `" "` | Word |
| `""` | Character |

### The algorithm

```mermaid
flowchart TD
    A["Split by paragraphs (\n\n)"] --> B{Each piece ≤ chunk_size?}
    B -- No --> C["Split that piece by lines (\n)"]
    C --> D{≤ chunk_size?}
    D -- No --> E["Split by words (space)"]
    E --> F{≤ chunk_size?}
    F -- No --> G["Split by characters"]
    B -- Yes --> M[Merge small neighbouring pieces<br/>while total ≤ chunk_size]
    D -- Yes --> M
    F -- Yes --> M
    G --> M
    M --> R[Final chunks]
```

1. Try splitting on the **first** separator.
2. Any piece still **bigger than `chunk_size`** gets split again with the **next** separator (that's the *recursive* part).
3. Then **merge** small neighbouring pieces back together, as long as they stay within `chunk_size`.
4. Throughout, it **avoids cutting mid-word or mid-sentence** whenever it can.

### Worked example from the video

```text
My name is Nitish      (17 chars)
I am 35 years old      (17 chars)

I live in Gurgaon      (17 chars)
How are you            (11 chars)
```

| `chunk_size` | Result | What happened |
|---|---|---|
| **10** | `My name is` · `Nitish` · `I am 35` · `years old` · `I live in` · `Gurgaon` · `How are` · `you` | Split down to **words**, then merged words up to ≤10. No word was cut. |
| **25** | `My name is Nitish` · `I am 35 years old` · `I live in Gurgaon` · `How are you` | Split by **sentences**. Merging two (34 > 25) isn't allowed. |
| **50** | `My name is Nitish\nI am 35 years old` · `I live in Gurgaon\nHow are you` | Each **paragraph** fits (34 and 28 ≤ 50), so it stops at paragraph level. |

> Bigger `chunk_size` → splits at paragraphs. Smaller → sentences. Smaller still → words. Tiny → characters. Pick a sensible number and you get clean, meaningful chunks.

### Code

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text = """
Space exploration has led to incredible scientific discoveries. From landing on the Moon to exploring Mars, humanity continues to push the boundaries of what's possible beyond our planet.

These missions have not only expanded our knowledge of the universe but have also contributed to advancements in technology here on Earth. Satellite communications, GPS, and even certain medical imaging techniques trace their roots back to innovations driven by space programs.
"""

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=0,
)

chunks = splitter.split_text(text)
print(len(chunks))
print(chunks)
```

| `chunk_size` | Chunks | Note |
|---|---|---|
| 100 | 5 | Some breaks mid-sentence |
| 300 | 2 | One chunk per paragraph |
| 500 | 1 | Whole text in one chunk |

> 🏆 **This is the splitter you'll use most.** Splitting along paragraphs and sentences keeps context intact.

---

## 6. Document-structure-based splitting → `.from_language()`

**Problem:** some documents aren't plain prose. **Code**, **Markdown**, **HTML** are organized by **constructs** (classes, functions, headings, lists), not paragraphs.

**Solution:** same `RecursiveCharacterTextSplitter` algorithm, but with **language-specific separators**. It's an extension of the text-structure approach.

| Language | Separators (in order) |
|---|---|
| `Language.PYTHON` | `"\nclass "`, `"\ndef "`, `"\n\tdef "`, `"\n\n"`, `"\n"`, `" "`, `""` |
| `Language.MARKDOWN` | headings `#`–`######`, code fences ` ``` `, horizontal rules, then `"\n\n"`, `"\n"`, `" "`, `""` |

> Supported: Python, JavaScript, Java, PHP, HTML, Markdown, and many more. See the `Language` enum.

### Code: Python

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter, Language

text = """
class Student:
    def __init__(self, name, age, grade):
        self.name = name
        self.age = age
        self.grade = grade  # Grade is a float (like 8.5 or 9.2)

    def get_details(self):
        return self.name

    def is_passing(self):
        return self.grade >= 6.0


# Example usage
student1 = Student("Aarav", 20, 8.2)
print(student1.get_details())

if student1.is_passing():
    print("The student is passing.")
else:
    print("The student is not passing.")
"""

splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.PYTHON,
    chunk_size=300,
    chunk_overlap=0,
)

chunks = splitter.split_text(text)
print(len(chunks))
print(chunks[1])      # chunk 0 = the class, chunk 1 = the usage code
```

### Code: Markdown

```python
splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.MARKDOWN,
    chunk_size=200,
    chunk_overlap=0,
)
chunks = splitter.split_text(markdown_text)
```

> In the visualizer, a README with 4 sections gave 64 chunks at a tiny `chunk_size` and exactly **4 chunks (one per section)** at `chunk_size=175`. For the Python example, at 350 the class became one chunk and the usage code another.

---

## 7. Semantic-meaning-based splitting → `SemanticChunker` 🧪

**Problem:** length and structure don't always match **meaning**.

```text
Farmers were working hard in the fields... The sun was bright, and the air smelled of earth and fresh grass.
The Indian Premier League (IPL) is the biggest cricket league in the world. People all over the world watch...
                                     ↑ topic changes INSIDE paragraph 1

Terrorism is a big danger to peace and safety...
```

- A structure-based splitter gives **2 chunks** (2 paragraphs). Chunk 1 mixes **farming + IPL**, so its embedding is poor.
- Ideally you'd get **3 chunks**: agriculture · IPL · terrorism.

### How it works

```mermaid
flowchart LR
    A[Split text into sentences] --> B[Embed each sentence]
    B --> C["Cosine similarity between<br/>consecutive sentences<br/>(S1–S2, S2–S3, ...)"]
    C --> D{Sudden big drop?<br/>beyond threshold}
    D -- Yes --> E[✂️ Split here: topic changed]
    D -- No --> F[Same chunk]
```

1. Break the text into **sentences**.
2. **Embed** each sentence (e.g., OpenAI embeddings).
3. Compare **consecutive** sentences with **cosine similarity**, like a sliding window.
4. Where similarity **drops sharply**, the topic has changed, so **split there**.

**How much of a drop counts?** Set by `breakpoint_threshold_type`:

| Type | Idea |
|---|---|
| `"standard_deviation"` | Split where the distance is more than *X* standard deviations from the mean of all distances |
| `"percentile"` | Split at distances above the *X*th percentile |
| `"interquartile"` | Uses the IQR to find outliers |
| `"gradient"` | Looks at changes in distance |

`breakpoint_threshold_amount` sets *X*. **Higher = more tolerant = fewer splits.**

### Code

```bash
pip install langchain-experimental langchain-openai
```

```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai.embeddings import OpenAIEmbeddings
from dotenv import load_dotenv

load_dotenv()

text_splitter = SemanticChunker(
    OpenAIEmbeddings(),
    breakpoint_threshold_type="standard_deviation",
    breakpoint_threshold_amount=3,
)

docs = text_splitter.create_documents([sample])
print(len(docs))
print(docs)
```

**Results in the video:**
- With a threshold of 1 std dev → 3 chunks, but a farming sentence leaked into the IPL chunk.
- With 3 std devs → 1 chunk (too tolerant; everything treated as the same context).

> ⚠️ **Verdict from the video:** a promising idea, but still **experimental** (lives in `langchain_experimental`). Results weren't very accurate in his testing. It should get better as embedding models improve.

---

## 8. Which splitter should I use?

| Splitter | Splits by | Speed | Keeps context | When to use |
|---|---|---|---|---|
| `CharacterTextSplitter` | Fixed length | ⚡⚡⚡ | ❌ Poor | Quick experiments, uniform text |
| `RecursiveCharacterTextSplitter` | Paragraph → line → word → char | ⚡⚡ | ✅ Good | **Default choice for RAG** ⭐ |
| `.from_language(...)` | Code / Markdown / HTML constructs | ⚡⚡ | ✅ Good | Source code, READMEs, docs |
| `SemanticChunker` | Meaning (embedding similarity) | 🐢 (needs embeddings) | ✅✅ In theory | Mixed-topic text; experimental |

> 🏆 **As of the video:** `RecursiveCharacterTextSplitter` is the best and most-used option.

---

## 🔁 Quick revision

- **Text splitting** = big text → small chunks that LLMs handle well.
- **Why:** context limits · better embeddings · better semantic search · better summaries · less memory, parallel processing.
- **Key params:** `chunk_size` (max size per chunk), `chunk_overlap` (shared text between neighbours; **10–20%** for RAG).
- **Methods:** `split_text()` for strings, `split_documents()` for Document lists, `create_documents()` to make Documents from strings.
- **CharacterTextSplitter** = cut every N chars. Fast but breaks words and sentences.
- **RecursiveCharacterTextSplitter** = separators `\n\n` → `\n` → `" "` → `""`, split recursively, then merge small pieces. ⭐ Default choice.
- **`.from_language(Language.X)`** = same algorithm with code/Markdown-aware separators (`class`, `def`, `#` headings...).
- **SemanticChunker** = embed sentences, split where consecutive similarity drops past a threshold. Experimental.
- Modern import: `from langchain_text_splitters import ...`

## ❓ Self-test

1. Give three reasons text splitting improves LLM apps.
2. Why do smaller chunks give better embeddings? Use the IPL example.
3. What's the main drawback of `CharacterTextSplitter`?
4. What does `chunk_overlap` do, and what's a good value for RAG? What happens if it's too large?
5. What are the default separators of `RecursiveCharacterTextSplitter`, in order?
6. With text `"My name is Nitish\nI am 35 years old\n\nI live in Gurgaon\nHow are you"`, how many chunks for `chunk_size` 25? For 50?
7. What's the difference between `split_text()` and `split_documents()`?
8. How do you split Python code so classes and functions stay together?
9. Explain how `SemanticChunker` decides where to split.
10. What does increasing `breakpoint_threshold_amount` do?

<details>
<summary>Answers</summary>

1. Any three of: fits context-length limits; better embeddings; more precise semantic search; better summaries (less drift and hallucination); less memory and parallel processing.
2. One vector can't capture several topics well. Separate chunks for CSK, MI and RCB each get a focused vector, so a Kohli query matches the RCB chunk.
3. It ignores structure and meaning, so it can cut mid-word, mid-sentence or mid-paragraph, which spreads context across chunks.
4. It repeats some text between consecutive chunks to keep context across cuts. 10–20% of `chunk_size`. Too large means more chunks and more compute.
5. `"\n\n"`, `"\n"`, `" "`, `""` (paragraph, line, word, character).
6. 25 → 4 chunks (one per sentence). 50 → 2 chunks (one per paragraph).
7. `split_text` takes a string and returns strings. `split_documents` takes Document objects and returns Document chunks (keeping metadata).
8. `RecursiveCharacterTextSplitter.from_language(language=Language.PYTHON, chunk_size=..., chunk_overlap=...)`.
9. It splits into sentences, embeds each, computes similarity between consecutive sentences, and splits where the similarity drops beyond a threshold (e.g., *X* standard deviations).
10. It makes the splitter more tolerant, so you get fewer splits and bigger chunks (at 3 std devs the example became one chunk).
</details>

---

⬅️ Previous: [02 · Document Loaders](./02-document-loaders.md)
