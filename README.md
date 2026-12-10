# ShopEasy – RAG-Based Customer Support Chatbot

An AI-powered customer support chatbot built using **Retrieval-Augmented Generation (RAG)** that provides accurate, context-aware responses to customer queries based on ShopEasy's policy documents.

## Project Overview

ShopEasy is a fictional e-commerce company that receives numerous customer queries related to refunds, returns, deliveries, cancellations, warranties, and payments.

A traditional Large Language Model (LLM) may generate inaccurate or misleading responses because it does not have access to the company's specific policies.

To address this problem, this project implements a **Retrieval-Augmented Generation (RAG) pipeline** that retrieves relevant information from ShopEasy's policy documents and generates answers using Google's Gemini model.

The chatbot answers questions strictly based on the retrieved policy information. If the required information is unavailable, it responds with:

`Information not found.`

## Objectives

- Build a document-based customer support chatbot using RAG.
- Extract information from multiple PDF policy documents.
- Generate embeddings for document chunks.
- Store and retrieve embeddings using a vector database.
- Generate context-aware responses using an LLM.
- Minimize hallucinations by restricting responses to retrieved policy information.
- Provide an appropriate fallback when information is unavailable.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Google Gemini | LLM-based answer generation |
| Gemini Embedding | Text embedding generation |
| PyPDF | PDF text extraction |
| ChromaDB | Vector database |
| NumPy | Numerical operations |
| Pydantic | Structured response validation |
| Google Colab | Development environment |

## Policy Documents

The chatbot uses five ShopEasy policy documents as its knowledge base:

- Refund Policy
- Return Policy
- Delivery Policy
- Cancellation Policy
- Warranty Policy

These documents contain fictional sample policies created for this demonstration project.

## RAG Pipeline Architecture

The project follows these steps:

1. **Document Loading:** Upload and read the ShopEasy policy PDF documents using PyPDF.
2. **Text Extraction:** Extract text from the uploaded PDF files.
3. **Text Chunking:** Divide extracted text into smaller overlapping chunks to improve retrieval.
4. **Embedding Generation:** Convert document chunks into numerical vector representations using Gemini Embeddings.
5. **Vector Storage:** Store embeddings, text chunks, and metadata in ChromaDB.
6. **Semantic Retrieval:** Convert customer queries into embeddings and retrieve the most relevant policy chunks using cosine similarity.
7. **Answer Generation:** Pass the retrieved context to Gemini to generate accurate, context-aware responses.
8. **Fallback Handling:** Return `Information not found.` when sufficient information is unavailable in the retrieved context.

## Architecture Flow

```text
ShopEasy Policy PDF Documents
            |
            v
      PDF Text Extraction
            |
            v
        Text Chunking
            |
            v
    Gemini Embedding Model
            |
            v
       ChromaDB Storage
            |
            |
Customer Query
      |
      v
Query Embedding
      |
      v
Semantic Retrieval
      |
      v
Relevant Policy Chunks
      |
      v
Gemini LLM
      |
      v
Final Customer Support Response
      |
      v
If information is unavailable:
"Information not found."
```

## Key Features

- **Document-Based Question Answering:** Retrieves information from multiple company policy documents.
- **Semantic Search:** Finds relevant policy information based on query meaning rather than exact keyword matching.
- **Context-Grounded Responses:** Generates answers using retrieved policy content.
- **Hallucination Control:** Uses strict prompting and retrieval filtering to reduce unsupported answers.
- **Fallback Mechanism:** Returns a predefined response when the required information cannot be found.
- **Source Tracking:** Maintains document filenames and page numbers for retrieved information.

## Sample Customer Queries

| Customer Query | Expected Behaviour |
|---|---|
| How long does Damage Shield cover accidental damage? | Retrieves warranty policy information |
| How can I make a warranty claim? | Provides the warranty claim procedure |
| Can I transfer my extended warranty? | Answers using warranty policy |
| Who is the CEO of ShopEasy? | Information not found. |
| Does ShopEasy sell groceries? | Information not found. |

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ShopEasy-RAG-Chatbot.git
cd ShopEasy-RAG-Chatbot
```

### 2. Install Dependencies

```bash
pip install google-genai pypdf chromadb pydantic numpy
```

### 3. Configure Google Gemini API

Generate a Gemini API key through Google AI Studio.

In Google Colab, add the API key to Secrets using the name:

`GOOGLE_API_KEY`

The notebook accesses it securely using:

```python
client = genai.Client(
    api_key=userdata.get("GOOGLE_API_KEY")
)
```

### 4. Run the Notebook

Open `ShopEasy_RAG_Chatbot.ipynb` in Google Colab, upload the five policy PDF documents, configure your API key, and execute the notebook cells sequentially.

## Future Enhancements

- Develop an interactive chatbot interface using Gradio or Streamlit.
- Improve retrieval accuracy using hybrid search and reranking.
- Add conversation history for multi-turn customer interactions.
- Implement document-level source citations in chatbot responses.
- Evaluate retrieval performance using precision and recall metrics.

## Disclaimer

ShopEasy is a fictional e-commerce company. All policy documents and company information used in this project are sample data created for educational and demonstration purposes.

## Author

**Namisha Dhanaraj**

GitHub: https://github.com/namii07


---

*Built as a hands-on implementation of Retrieval-Augmented Generation using Python, Google Gemini, and ChromaDB.*
