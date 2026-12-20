# 02 · Document Loaders in LangChain

> **Source:** [Document Loaders in LangChain | Generative AI using LangChain | Video 10](https://www.youtube.com/watch?v=bL92ALSZ2Cg) by CampusX (Nitish Singh), ~57 min, Hindi
> **Code from the video:** [campusx-official/langchain-document-loaders](https://github.com/campusx-official/langchain-document-loaders)
> **Docs:** [LangChain · Document loaders](https://python.langchain.com/docs/concepts/document_loaders/)
> **Skipped:** intro and the YouTube auto-dubbing announcement (0:00–2:22)

---

## TL;DR

- A **document loader** pulls data from any source (txt, PDF, web page, CSV, cloud, DB...) and turns it into one **standard format: `Document` objects**.
- Every `Document` has two parts: **`page_content`** (the text) and **`metadata`** (source, page, author, dates...).
- Every loader returns a **list of `Document`s**, and every loader works the same way: create the loader → call `.load()`.
- How the data gets split into Documents depends on the loader:
  - `TextLoader` → **1 Document per file**
  - `PyPDFLoader` → **1 Document per page**
  - `WebBaseLoader` → **1 Document per URL**
  - `CSVLoader` → **1 Document per row**
- `DirectoryLoader` loads many files from a folder at once, using a **glob** pattern and a `loader_cls`.
- `.load()` = **eager** (everything in memory, returns a list). `.lazy_load()` = **lazy** (one at a time, returns a generator). Use lazy loading for large or many files.
- If no loader fits your source, write a **custom loader** by inheriting from `BaseLoader`.

---

## Video map

| Topic | Timestamp |
|---|---|
| Recap of the playlist | [2:22](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=142s) |
| What is RAG? (quick intro) | [3:50](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=230s) |
| RAG components | [8:30](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=510s) |
| Document Loaders in LangChain | [10:56](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=656s) |
| TextLoader | [13:15](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=795s) |
| PyPDFLoader | [22:02](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=1322s) |
| PDF loader limitations & alternatives | [26:50](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=1610s) |
| DirectoryLoader | [29:43](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=1783s) |
| Load vs Lazy Load | [37:22](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=2242s) |
| WebBaseLoader | [42:19](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=2539s) |
| CSVLoader | [49:37](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=2977s) |
| Other document loaders | [52:33](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=3153s) |
| Custom document loader | [54:35](https://www.youtube.com/watch?v=bL92ALSZ2Cg&t=3275s) |

---

## 1. Quick context: RAG and its components

> Full theory is in [01 · What is RAG?](./01-what-is-rag.md).

- ChatGPT-style chatbots fail on **current affairs**, **personal data** (e.g., your emails), and **company docs** (e.g., internal documentation), because the model never saw that data.
- **RAG** connects the LLM to an **external knowledge base** (company DB, PDFs, personal docs). The model looks up the answer there.
- *RAG combines information retrieval with language generation. The model retrieves relevant documents from a knowledge base and uses them as context to generate accurate, grounded responses.*

**Benefits of RAG mentioned:**
1. **Up-to-date information**
2. **Privacy**: ask questions about confidential documents without uploading them to ChatGPT
3. **No document size limit**: a 1 GB document won't fit in a context window, but RAG splits it into chunks

### The 4 building blocks of any RAG app

```mermaid
flowchart LR
    A["📄 Document Loaders<br/>(this video)"] --> B["✂️ Text Splitters"]
    B --> C["🗄️ Vector Stores"]
    C --> D["🔎 Retrievers"]
```

Plan of the series: learn these 4 components one by one, then build a full RAG app.

---

## 2. What is a Document Loader?

> *Document loaders are components in LangChain used to load data from various sources into a **standardized format** (usually `Document` objects), which can then be used for chunking, embedding, retrieval, and generation.*

**Why they exist:** data lives everywhere (PDFs, text files, databases, cloud providers, hundreds of sources). LangChain needs it all in **one common format** so the other components (splitters, vector stores, chains) can work with it.

### The `Document` object

```python
Document(
    page_content="The actual text content...",
    metadata={
        "source": "filename.pdf",
        "page": 1,
        # ... author, creation date, last modified, etc.
    }
)
```

```mermaid
flowchart LR
    S1[TXT] --> L[Document Loader]
    S2[PDF] --> L
    S3[Web page] --> L
    S4[CSV] --> L
    S5[S3 / Drive / DB...] --> L
    L --> D["list[Document]<br/>page_content + metadata"]
```

### The common pattern (same for every loader)

```python
from langchain_community.document_loaders import SomeLoader   # all loaders live in langchain_community

loader = SomeLoader(<source>, **options)   # 1. create a loader object
docs = loader.load()                        # 2. load → list[Document]

docs[0].page_content   # text
docs[0].metadata       # dict
```

```bash
pip install -U langchain-community
```

> 💡 Learn the pattern once and you can use any loader. There are hundreds; you **don't** need to learn them all.

---

## 3. TextLoader

**What:** The simplest loader. Reads a `.txt` file and returns it as a `Document`.
**Use for:** log files, code snippets, transcripts (e.g., a YouTube transcript saved as text).
**Output:** **1 Document per file.**

```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader('cricket.txt', encoding='utf-8')   # encoding needed if the file has special characters
docs = loader.load()

print(type(docs))            # <class 'list'>
print(len(docs))             # 1
print(type(docs[0]))         # Document
print(docs[0].page_content)  # the poem
print(docs[0].metadata)      # {'source': 'cricket.txt'}
```

### Using a loaded document in a chain (summarize a poem)

```python
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()
prompt = PromptTemplate(
    template='Write a summary for the following poem - \n {poem}',
    input_variables=['poem']
)
parser = StrOutputParser()

chain = prompt | model | parser
print(chain.invoke({'poem': docs[0].page_content}))
```

> 💡 You could also wrap `loader.load()` + `page_content` extraction in a `RunnableLambda` to make it part of the chain.

---

## 4. PyPDFLoader

**What:** Reads PDF files and converts them into `Document`s.
**Key behavior:** works **page by page**, so a **25-page PDF gives 25 Documents**.
**Metadata:** includes `page`, `source`, `total_pages`, producer, creator, creation date, title...
**Under the hood:** uses the **`pypdf`** library.

```bash
pip install pypdf
```

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader('dl-curriculum.pdf')   # 23-page PDF
docs = loader.load()

print(len(docs))               # 23  → one per page
print(docs[0].page_content)    # text of page 1
print(docs[1].metadata)        # page number, source, total pages, etc.
```

### ⚠️ Limitations → pick a different PDF loader

`PyPDFLoader` is best for **simple, mostly-text PDFs**. It struggles with **scanned PDFs** and **complex layouts**.

| Use case | Loader |
|---|---|
| Simple, text-based PDFs | `PyPDFLoader` |
| PDFs with **tables** | `PDFPlumberLoader` |
| **Scanned / image** PDFs | `UnstructuredPDFLoader` or `AmazonTextractPDFLoader` |
| Need **layout** + image data | `PyMuPDFLoader` |
| Want **structure** extraction | `UnstructuredPDFLoader` |

> 📌 Don't study every PDF loader. Learn the concept, then check the docs when a project needs a specific one.

---

## 5. DirectoryLoader

**What:** Loads **multiple files from a folder** at once.

```python
from langchain_community.document_loaders import DirectoryLoader, PyPDFLoader

loader = DirectoryLoader(
    path='books',            # folder path
    glob='*.pdf',            # which files to pick
    loader_cls=PyPDFLoader   # which loader to use for each file
)

docs = loader.load()
print(len(docs))   # 1186 = 326 + 392 + 468 pages from 3 books
```

- Each **page of every PDF** becomes a `Document`. The total is the sum of all pages.
- `docs[325]` = last page of book 1 (0-indexed). `docs[326]` = first page of book 2.
- Metadata tells you which file (`source`) and which page each Document came from.
- Works with **any** loader class (`TextLoader`, `CSVLoader`, ...), not only PDFs.

### Glob patterns

| Pattern | Meaning |
|---|---|
| `**/*.txt` | All `.txt` files in **all subfolders** |
| `*.pdf` | All `.pdf` files in the **root** folder |
| `data/*.csv` | All `.csv` files inside `data/` |
| `**/*` | **All files**, any type, all subfolders |

### ⚠️ Problems with this approach

1. **Slow**: 3 PDFs took ~10 s; 100 PDFs would take much longer.
2. **Memory**: `.load()` puts **everything into RAM at once**. Fine for 3 PDFs, impossible for 500.

The fix is lazy loading 👇

---

## 6. `load()` vs `lazy_load()` ⭐

Every LangChain document loader has **both** methods.

| | `load()` | `lazy_load()` |
|---|---|---|
| Strategy | **Eager** loading | **Lazy** (on-demand) loading |
| Returns | `list[Document]` | **Generator** of `Document`s |
| Memory | Loads **everything at once** | **One document at a time**, then it's released |
| Start-up | Long upfront wait | Starts producing output immediately |
| Use when | Few or small documents; you need everything in memory | **Many / large files**, or **stream processing** without using lots of memory |

```python
docs = loader.lazy_load()        # generator, nothing loaded yet

for document in docs:            # each Document is loaded → processed → released
    print(document.metadata)
```

```mermaid
sequenceDiagram
    participant Code
    participant Loader
    Note over Code,Loader: load()
    Code->>Loader: load()
    Loader-->>Code: [doc1, doc2, ... docN] (all in memory)
    Note over Code,Loader: lazy_load()
    Code->>Loader: next()
    Loader-->>Code: doc1
    Code->>Loader: next()
    Loader-->>Code: doc2 (doc1 can be released)
```

> 🧠 **Rule of thumb:** if your documents can't all fit in memory at once, use `lazy_load()`.

---

## 7. WebBaseLoader

**What:** Loads and extracts **text content from web pages**.
**Under the hood:**
- **`requests`** sends the HTTP request to the page
- **`BeautifulSoup`** parses the HTML, strips tags, and keeps the text

**Best for:** **static** sites such as blogs, news articles, public pages.
**Limitation:** not good with **JavaScript-heavy** pages (content that loads on user actions). Use **`SeleniumURLLoader`** for those.
**Output:** **1 Document per URL**. You can pass a **list of URLs** to get one Document each.

### Ask questions about a web page (Flipkart MacBook Air page)

```python
from langchain_community.document_loaders import WebBaseLoader
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()
prompt = PromptTemplate(
    template='Answer the following question \n {question} from the following text - \n {text}',
    input_variables=['question', 'text']
)
parser = StrOutputParser()

url = 'https://www.flipkart.com/apple-macbook-air-m2-16-gb-256-gb-ssd-macos-sequoia-mc7x4hn-a/p/itmdc5308fa78421'
loader = WebBaseLoader(url)          # or WebBaseLoader([url1, url2, ...])
docs = loader.load()

chain = prompt | model | parser
print(chain.invoke({
    'question': 'What is the product that we are talking about?',
    'text': docs[0].page_content
}))
# → Apple MacBook Air M2 ...
```

> When asked about "peak brightness" (not on the page), the model said the text doesn't contain that information. It stayed grounded in the page content.

💡 **Project idea from the video:** a **Chrome extension** that lets you chat with whatever page you're on. Behind the scenes, an API uses `WebBaseLoader` plus an LLM.

---

## 8. CSVLoader

**What:** Loads CSV files.
**Output:** **1 Document per row.**

```python
from langchain_community.document_loaders import CSVLoader

loader = CSVLoader(file_path='Social_Network_Ads.csv')   # 400 rows, 5 columns
docs = loader.load()

print(len(docs))   # 400
print(docs[1])     # 2nd row
```

- `page_content` = a string of **`column_name: value`** pairs for that row (User ID, Gender, Age, EstimatedSalary, Purchased).
- `metadata` = `source` + `row` number.
- For big CSVs, use `lazy_load()` and process row by row.
- Useful for questions like "what's the max value in column X?" and data-analysis-style apps.

---

## 9. Other document loaders

LangChain's [document loader integrations page](https://python.langchain.com/docs/integrations/document_loaders/) groups loaders into categories:

| Category | Examples |
|---|---|
| Web pages | WebBaseLoader, UnstructuredURLLoader, SitemapLoader, Hyperbrowser, AgentQL |
| PDFs | PyPDF, PDFPlumber, PyMuPDF, Unstructured, Amazon Textract |
| Cloud providers | AWS S3, Azure Blob, Dropbox, Google Drive |
| Social platforms | Various |
| Messaging services | Various |
| Productivity tools | GitHub, ... |
| Common file types | CSV, JSON, Directory... |
| Others | **YouTube transcripts**, and many more |

> 📌 **Advice from the video:** learn loaders **project by project**. Know the core pattern, and look up a specific loader in the docs when you need it.

---

## 10. Custom Document Loader

If no built-in loader supports your data source, **build your own**:

1. Create a class that **inherits from `BaseLoader`**
2. Implement your own **`lazy_load()`** (and/or `load()`) with your custom logic

> All the loaders in `langchain_community` exist because community developers built custom loaders for their own use cases and contributed them. That's why they live in the *community* package.

<details>
<summary>🧪 Minimal custom loader sketch (my addition, not shown in this video)</summary>

```python
from typing import Iterator
from langchain_core.document_loaders import BaseLoader
from langchain_core.documents import Document

class LineByLineLoader(BaseLoader):
    """Creates one Document per non-empty line of a text file."""

    def __init__(self, file_path: str) -> None:
        self.file_path = file_path

    def lazy_load(self) -> Iterator[Document]:
        with open(self.file_path, encoding="utf-8") as f:
            for line_number, line in enumerate(f):
                if line.strip():
                    yield Document(
                        page_content=line.strip(),
                        metadata={"source": self.file_path, "line": line_number},
                    )

# .load() comes for free from BaseLoader (it calls lazy_load and returns a list)
docs = LineByLineLoader("cricket.txt").load()
```
</details>

📄 Docs: [How to create a custom document loader](https://python.langchain.com/docs/how_to/document_loader_custom/)

---

## 🔁 Quick revision

- **Document loader** = source → `list[Document]` (standardized format).
- **`Document`** = `page_content` + `metadata`.
- All loaders: `from langchain_community.document_loaders import ...` → `loader = X(...)` → `loader.load()`.
- **TextLoader** → 1 Doc per file (set `encoding='utf-8'` if needed).
- **PyPDFLoader** → 1 Doc per page (needs `pypdf`). Bad for scanned or complex PDFs. Alternatives: PDFPlumber (tables), Unstructured / Textract (scanned), PyMuPDF (layout).
- **DirectoryLoader**(`path`, `glob`, `loader_cls`) → many files at once.
- **`load()`** eager → list. **`lazy_load()`** lazy → generator; use it for large data.
- **WebBaseLoader** → 1 Doc per URL (requests + BeautifulSoup). Static pages only; use SeleniumURLLoader for JS-heavy pages.
- **CSVLoader** → 1 Doc per row.
- **Custom loader** → inherit `BaseLoader`, implement `lazy_load()`.

## ❓ Self-test

1. What problem do document loaders solve?
2. What two attributes does every `Document` have?
3. How many Documents do you get from: a 1-file txt, a 40-page PDF, 3 URLs, and a 250-row CSV?
4. Which package contains the document loaders?
5. When should you *not* use `PyPDFLoader`? What would you use instead for a scanned PDF? For a PDF full of tables?
6. What three arguments did we pass to `DirectoryLoader`? What does `glob='**/*.txt'` mean?
7. What does `lazy_load()` return, and why is it better for 500 PDFs?
8. Which two Python libraries does `WebBaseLoader` use internally? Which loader handles JS-heavy sites?
9. What does the `page_content` of a CSVLoader Document look like?
10. How do you create a custom document loader?

<details>
<summary>Answers</summary>

1. Data lives in many sources and formats. Loaders bring all of it into one standard `Document` format that the rest of LangChain can use.
2. `page_content` and `metadata`.
3. 1, 40, 3, 250.
4. `langchain_community` (`langchain_community.document_loaders`).
5. For scanned or image PDFs and complex layouts. Scanned: `UnstructuredPDFLoader` or `AmazonTextractPDFLoader`. Tables: `PDFPlumberLoader`.
6. `path`, `glob`, `loader_cls`. `**/*.txt` means all `.txt` files in all subfolders.
7. A generator. It loads one Document at a time and releases it, so memory stays low and output starts right away.
8. `requests` and `BeautifulSoup`. `SeleniumURLLoader` handles JS-heavy sites.
9. A string of `column: value` pairs for that row. Metadata holds `source` and `row`.
10. Inherit from `BaseLoader` and implement `lazy_load()` (and/or `load()`) with your own logic.
</details>

---

⬅️ Previous: [01 · What is RAG?](./01-what-is-rag.md)
