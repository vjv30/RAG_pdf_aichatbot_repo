# RAG PDF AI Chatbot 

A simple Retrieval-Augmented Generation (RAG) chatbot built with **LangChain** that reads a PDF document and answers questions based strictly on its content.

## 🛠️ Tech Stack
- **Framework:** LangChain
- **PDF Loader:** PyPDF
- **Text Splitter:** RecursiveCharacterTextSplitter
- **Embeddings:** HuggingFace (`sentence-transformers/all-MiniLM-L6-v2`)
- **Vector Database:** ChromaDB
- **LLM:** Google Gemini (`gemini-3.5-flash-lite`)

## 🚀 How to Run
1. Open `Rag_pdf_AIChatBot.ipynb` in **Google Colab**.
2. Add your free **Google Gemini API Key** in the cell:
   ```python
   os.environ["GOOGLE_API_KEY"] = "ENTER API KEY"
3. There is also sample company_policies.pdf available you can use to validate.
