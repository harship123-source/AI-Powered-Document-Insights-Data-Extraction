# Pfizer Externship

A question-answering system for pharmaceutical documents. Upload digital or scanned PDFs, ask questions in plain English, and get answers with document types, page ranges, and confidence scores.

It runs on open-source models, so the main notebook needs no LLM API key.

## Features

- **OCR for scanned pages:** deskews and cleans page images, then keeps the most confident Tesseract reading
- **Document detection:** splits a combined PDF into separate documents and classifies each one (e.g. Certificate of Quality, Packaging Specification, Chain of Custody)
- **Query routing:** searches the most relevant document type first, merged with results from all documents
- **Date checks:** finds expired or overdue items using exact date calculations instead of the LLM
- **Summaries:** summarizes each document separately
- **Gradio chat interface:** multi-PDF upload, document filters, and chat export

## How It Works

PDF → text extraction / OCR → document detection → chunking → embeddings → FAISS → retrieval → Mistral-7B → answer with sources

| Component | Technology |
|---|---|
| PDF extraction | PyMuPDF |
| OCR | Tesseract (pytesseract), OpenCV |
| Chunking | Sliding window, 500 words with 100-word overlap |
| Embeddings | BAAI/bge-small-en-v1.5 |
| Vector search | FAISS, cosine similarity |
| LLM | Mistral-7B-Instruct v0.2 (GGUF, via llama.cpp) |
| Interface | Gradio |

## Results

| Metric | Overall | Digital | Scanned |
|---|---|---|---|
| Recall@4 | 98.0% | 98.3% | 97.6% |
| MRR | 0.95 | 0.96 | 0.95 |
| Precision@4 | 28.5% | 24.6% | 33.9% |
| Answer accuracy | 94.0% | 96.6% | 90.5% |
| Citation accuracy | 39.0% | 31.0% | 50.0% |
| Avg. response time | 8.1 s | 8.0 s | 8.2 s |

See the [final presentation](Pfizer%20Final%20Presentation%20.pdf) for the full results and design decisions.

## Repository Structure

| Path | Contents |
|---|---|
| [Enhanced_Document_Q&A_System_with_Intelligent_RAG_Pipeline.ipynb](Enhanced_Document_Q%26A_System_with_Intelligent_RAG_Pipeline.ipynb) | Final pipeline and chatbot (start here) |
| [Gradio_Chatbot.ipynb](Gradio_Chatbot.ipynb) | Base chat interface template |
| [rag pipeline/](rag%20pipeline) | Earlier RAG pipelines |
| [prep_activities/](prep_activities) | Practice notebooks on chatbots, chunking, and embeddings |

## Getting Started

1. Open the final pipeline notebook in Google Colab and select a GPU runtime.
2. Make `llama-cpp-python` (CUDA 12 build) available. The notebook loads it from `MyDrive/colab_packages` in Google Drive, so install it there or change that cell to install it directly.
3. Run the cells in order. The Mistral model downloads automatically.
4. Open the Gradio link, upload your PDFs, click **Process Documents**, and ask a question.

Some notebooks in the other folders need a `GROQ_API_KEY` saved in Colab Secrets.

## Limitations

- Handwritten text and very low-quality scans are difficult to read
- Scanned files and multi-step questions take longer to process
- Highly inconsistent document layouts are harder to scale to

## Author

Harshi Palakurthy
