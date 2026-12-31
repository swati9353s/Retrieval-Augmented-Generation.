# Retrieval-Augmented Generation (RAG)

A practical learning repository covering **Retrieval-Augmented Generation (RAG)**, from fundamentals to advanced RAG techniques, using Python, LangChain, and LangGraph.

This repository contains chapter-wise code implementations, hands-on projects, learning notes, and revision materials to understand how RAG systems work and how to build them.

## Objectives

- Understand the fundamentals and architecture of RAG.
- Learn document loading, text splitting, embeddings, vector stores, and retrievers.
- Build document-based question-answering applications.
- Implement RAG workflows using LangChain and LangGraph.
- Explore advanced RAG techniques such as Corrective RAG (CRAG) and Self-RAG.
- Understand retrieval evaluation, hallucination detection, and query rewriting.

## Repository Structure

```text
Retrieval-Augmented-Generation/
│
├── PDF-Based Q&A System Using RAG/
│   └── PDF-Based Q&A System Using RAG-Langgraph.ipynb
│
├── YouTube Video Q&A System Using RAG/
│   └── YouTube video Q&A system using RAG - LangChain.ipynb
│
├── Rag Chapter wise Code/
│   │
│   ├── 1_DocumentLoaders/
│   │   ├── Text Loader
│   │   ├── PDF Loader
│   │   ├── Directory Loader
│   │   ├── CSV Loader
│   │   └── WebBaseLoader
│   │
│   ├── 2_TextSplitters/
│   │   ├── Length-Based Splitting
│   │   ├── Text-Structure-Based Splitting
│   │   ├── Document-Structure-Based Splitting
│   │   └── Semantic Meaning-Based Splitting
│   │
│   ├── 3_VectorStores/
│   │   └── Vector Store and ChromaDB
│   │
│   ├── 4_Retrievers/
│   │   └── Retriever Implementations
│   │
│   ├── 5_RAG/
│   │   └── Basic RAG Implementation
│   │
│   ├── 6_Corrective RAG/
│   │   └── CRAG Implementation
│   │
│   └── 7_self-rag/
│       └── Self-RAG Implementation
│
├── Rag Notes/
│   ├── Document Loaders in LangChain
│   ├── Text Splitters in LangChain
│   ├── Vector Stores in LangChain
│   ├── Retrievers in LangChain
│   ├── Retrieval Augmented Generation
│   ├── RAG with LangGraph
│   ├── Corrective RAG
│   └── Self-RAG
│
├── RAG Concepts.xlsx
│
└── README.md
```

## 1. RAG Fundamentals

### Introduction to Retrieval-Augmented Generation

- What is RAG?
- Why is RAG needed?
- How does RAG work?
- RAG Architecture and Workflow
- Key Components of RAG
- Advantages and Limitations of RAG

## 2. Document Loaders in LangChain

- Introduction to Document Loaders
- Text Loader
- PyPDFLoader
- Limitations of Document Loaders
- Directory Loader
- Load vs. Lazy Load
- WebBaseLoader
- CSVLoader
- Other Document Loaders
- Custom Document Loader

## 3. Text Splitting in LangChain

- Introduction to Text Splitting
- Length-Based Text Splitting
- Text-Structure-Based Text Splitting
- Document-Structure-Based Text Splitting
- Semantic Meaning-Based Text Splitting

## 4. Vector Stores in LangChain

- Why Do We Need Vector Stores?
- What Are Vector Stores?
- Vector Store vs. Vector Database
- Vector Stores in LangChain
- Chroma Vector Store – Implementation

## 5. Retrievers in LangChain

- What Are Retrievers?
- Types of Retrievers
- Wikipedia Retriever
- Vector Store Retriever
- Maximum Marginal Relevance (MMR)
- Multi-Query Retriever
- Contextual Compression Retriever
- Other Types of Retrievers

## 6. Building a RAG Application

- Introduction to RAG Application Development
- Problem Statement
- Plan of Action
- Document Loading and Processing
- Embeddings Generation
- Vector Store Integration
- Retriever Implementation
- Prompt Construction
- LLM Integration
- Answer Generation
- RAG Application Improvements

## 7. RAG with LangGraph

- Converting a Chatbot into a RAG Chatbot
- PDF Upload and Document-Based Question Answering
- RAG Architecture and Workflow
- Document Splitting and Embeddings
- FAISS Vector Store
- Retriever and Top-K Similarity Search
- Integrating Retriever as an LLM Tool
- Building LangGraph Nodes
- Chat Node and Tool Node
- RAG Workflow Tracing and Observability
- Integrating RAG into an Existing Chatbot

## 8. Corrective RAG (CRAG)

- Introduction to Corrective RAG
- Limitations of Traditional RAG
- Blind Trust in Retrieved Documents
- Handling Out-of-Distribution Queries
- CRAG Research Paper and Architecture
- Three Retrieval Evaluation Cases:
  - Correct Retrieval
  - Incorrect Retrieval
  - Ambiguous Retrieval
- Retrieval Evaluator
- Internal vs. External Knowledge
- Knowledge Refinement
  - Document Decomposition
  - Knowledge Filtration
- Retrieval Evaluation and Thresholding Logic
- Pydantic Schema
- External Web Search Integration Using Tavily
- Query Rewriting
- Combining Internal and External Context
- CRAG Implementation vs. Original Research Paper

## 9. Self-RAG (Self-Reflective RAG)

- Introduction to Advanced RAG Techniques
- Limitations of Traditional RAG
  - Unnecessary Retrieval
  - Blind Trust in Documents
  - Lack of Answer Verification
- Introduction to Self-RAG
- Four Key Questions in Self-RAG
- Self-RAG Architecture and Workflow
- Retrieval Decision Node
- Document Relevance Filtering
- Answer Generation Using Retrieved Context
- Hallucination Detection – Support Node
- Revised Answer Generation Loop
- Answer Usefulness Evaluation
- Query Rewriting
- Testing and Evaluating the Self-RAG Workflow

## 10. Hands-on Projects

### PDF-Based Q&A System Using RAG

A document question-answering application that uses RAG and LangGraph to retrieve relevant information from uploaded PDF documents and generate context-based answers.

### YouTube Video Q&A System Using RAG

A question-answering application that uses YouTube video transcripts as the knowledge source to retrieve relevant information and answer user queries.

## 11. Learning Notes and Revision

The `Rag Notes` folder contains chapter-wise notes covering the concepts, architectures, workflows, and implementations.

The `RAG Concepts.xlsx` file contains a structured topic-wise learning tracker.

## Technologies and Tools

- **Programming Language:** Python
- **LLM Frameworks:** LangChain, LangGraph
- **Embeddings:** Text Embeddings
- **Vector Stores:** ChromaDB, FAISS
- **Document Processing:** PyPDFLoader, CSVLoader, TextLoader, WebBaseLoader
- **Retrieval Techniques:** Vector Store Retrieval, MMR, Multi-Query Retrieval, Contextual Compression
- **Advanced RAG:** Corrective RAG (CRAG), Self-RAG
- **External Search:** Tavily
- **Data Validation:** Pydantic
- **Development:** Jupyter Notebook

## How to Use This Repository

1. Clone the repository.
2. Navigate to the chapter-wise code folder.
3. Follow the chapters in sequence, starting with Document Loaders.
4. Run the Python scripts and Jupyter notebooks.
5. Refer to the `Rag Notes` folder for concept explanations and revision.
6. Explore the PDF and YouTube Q&A projects.
7. Study CRAG and Self-RAG to understand advanced retrieval techniques.

### Clone the Repository

```bash
git clone https://github.com/swati9353s/Retrieval-Augmented-Generation..git

cd Retrieval-Augmented-Generation.
```

### Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the dependencies required by the individual notebooks and scripts before running them.

## Learning Progression

```text
RAG Fundamentals
       |
       v
Document Loaders
       |
       v
Text Splitting
       |
       v
Embeddings & Vector Stores
       |
       v
Retrievers
       |
       v
Basic RAG Application
       |
       v
RAG with LangGraph
       |
       v
Corrective RAG (CRAG)
       |
       v
Self-RAG
       |
       v
Hands-on RAG Projects
```

## Purpose

This repository serves as my hands-on learning space for understanding and implementing Retrieval-Augmented Generation, progressing from basic concepts to advanced RAG architectures and practical applications.

---

**Repository:** [Retrieval-Augmented-Generation](https://github.com/swati9353s/Retrieval-Augmented-Generation.)
