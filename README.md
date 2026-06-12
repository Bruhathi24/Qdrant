# Qdrant RAG Playground

A beginner-friendly Retrieval-Augmented Generation (RAG) project built using **Qdrant**, **Sentence Transformers**, and **Google Gemini**.

This project demonstrates how to:

* Upload documents
* Convert text into embeddings
* Store vectors in Qdrant Vector Database
* Retrieve relevant information using semantic search
* Generate answers using Gemini
* Perform sentiment analysis
* Detect contradictory statements in documents

---

## Features

### 1. Document Upload

Upload any text file and read its contents.

### 2. Embedding Generation

Convert text into numerical vector embeddings using:

```python
all-MiniLM-L6-v2
```

These embeddings capture the semantic meaning of the document.

### 3. Vector Storage with Qdrant

Store document embeddings inside a Qdrant collection for efficient similarity search.

### 4. Semantic Search

Ask natural language questions and retrieve the most relevant document chunks from Qdrant.

Example:

```
Question:
Does Ansh come to college daily?
```

The system retrieves the most relevant information before generating a response.

### 5. Gemini-Powered Question Answering

Retrieved context is passed to Google's Gemini model.

The model is instructed to:

* Answer only from the provided context
* Avoid assumptions
* Mention conflicts if contradictory information exists

### 6. Sentiment Analysis

Analyze uploaded documents and determine whether the sentiment is:

* Positive
* Negative

Built using Hugging Face Transformers.

### 7. Contradiction Detection

Detect conflicting statements within a document.

Example:

```
Ansh comes to college daily.
Ansh does not come to college daily.
```

Output:

```
Conflict Detected
```

This helps identify inconsistent information before generating responses.

---

## Tech Stack

| Technology                | Purpose                 |
| ------------------------- | ----------------------- |
| Python                    | Core Programming        |
| Qdrant                    | Vector Database         |
| Sentence Transformers     | Text Embeddings         |
| Google Gemini             | LLM Reasoning           |
| Hugging Face Transformers | Sentiment Analysis      |
| Google Colab              | Development Environment |

---

## Project Workflow

```text
Upload Document
       ↓
Generate Embedding
       ↓
Store in Qdrant
       ↓
User Question
       ↓
Convert Question to Embedding
       ↓
Retrieve Relevant Context
       ↓
Gemini Generates Answer
```

Additional Modules:

```text
Document
    ↓
Sentiment Analysis

Document
    ↓
Contradiction Detection
```

---

## Installation

Install required packages:

```bash
pip install qdrant-client
pip install sentence-transformers
pip install transformers
pip install google-generativeai
```

---

## Configuration

Add your credentials:

```python
QdrantClient(
    url="YOUR_QDRANT_URL",
    api_key="YOUR_QDRANT_API_KEY"
)

genai.configure(
    api_key="YOUR_GEMINI_API_KEY"
)
```

---

## Running the Project

1. Upload a text file.
2. Generate embeddings.
3. Store vectors in Qdrant.
4. Ask questions about the document.
5. Retrieve relevant context.
6. Generate answers using Gemini.

---

## Example

### Input Document

```text
Ansh comes to college daily.
Ansh does not come to college daily.
```

### Question

```text
Does Ansh come to college daily?
```

### Output

```text
Conflict Detected

The document contains contradictory statements.
A definitive answer cannot be determined.
```

---

## Learning Outcomes

Through this project you will learn:

* Vector Databases
* Embeddings
* Retrieval-Augmented Generation (RAG)
* Semantic Search
* LLM Prompting
* Sentiment Analysis
* Contradiction Detection
* Qdrant Integration

---

## Future Improvements

* PDF Support
* Multi-document Retrieval
* Chunking Large Documents
* Hybrid Search
* Streamlit UI
* LangChain Integration
* LangGraph Agents
* Metadata Filtering

---

## Author

Built as a hands-on learning project to understand modern RAG pipelines using Qdrant and Gemini.
