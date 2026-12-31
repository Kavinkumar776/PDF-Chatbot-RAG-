# RAG PDF Chatbot

Upload a PDF and ask a question in plain English. The chatbot finds relevant passages and sends them to Google Gemini to generate an answer. This approach is called **retrieval-augmented generation (RAG)**.

For example, upload a course syllabus and ask *“Which topics are covered in Unit IV?”* The app searches the syllabus and displays the response in Gradio.

## Run in Google Colab

You'll need a Gemini API key and a PDF with selectable text.

1. Open a new notebook in [Google Colab](https://colab.research.google.com/).
2. Copy the three lines starting with `!pip install` from `chatbot_[rag]_.py` into the first cell and run it.
3. Copy everything from `from langchain_community.document_loaders import PyPDFLoader` through `demo.launch(share=True)` into a second cell and run it.
4. Enter your Gemini API key at the hidden prompt. Keep the key out of the source code and your GitHub repository.
5. In the Gradio interface, select **Upload PDF**, enter a question, and click **Submit**. Read the response under **AI Answer**.

> **Privacy:** The script enables a public Gradio share link. Anyone with the link can submit requests using your API access. The app sends each question and the retrieved passages to Gemini. Use a sample PDF without sensitive information and stop the notebook when finished.

## Run locally

The Python file was exported from Colab. Its three `!pip install` lines are notebook commands and cause a syntax error in standard Python. **Remove those three lines from your local copy** before running it.

In a terminal, open the project folder and run these commands in a Python virtual environment.

```bash
python -m pip install langchain langchain-community langchain-text-splitters sentence-transformers faiss-cpu pypdf google-genai gradio
python "chatbot_[rag]_.py"
```

For local use without a public link, change the last line to `demo.launch(share=False)` before starting the app.

## How it works

| Step | What the chatbot does |
| --- | --- |
| Extract | LangChain’s `PyPDFLoader` reads text from the uploaded PDF. |
| Split | `RecursiveCharacterTextSplitter` creates chunks of up to 500 characters with a target overlap of 50 characters. |
| Index | Sentence Transformers converts each chunk into a vector using `all-MiniLM-L6-v2`. FAISS indexes the vectors in memory. |
| Retrieve | FAISS returns up to three chunks most similar to the question. |
| Answer | Gemini receives the question and the retrieved text. Gradio displays the response. |

The prompt asks Gemini to use only the retrieved text and reply **“Answer not found in the document.”** when the passages lack the answer. Retrieval can miss relevant text, so check important answers against the PDF.

## Current limitations

- The app processes one PDF at a time and rebuilds the index for every question.
- Each question is independent. The app does not retain conversation history or display page citations.
- Image-only scans need optical character recognition (OCR) before upload.

## Troubleshooting

- **Model unavailable** — Check that your API key has access to the configured model, `gemini-3.5-flash-lite`. If needed, update the `model` argument in `rag_chatbot()` to a Gemini model available to your account.
- **Theme fails to load** — Remove the `theme=gr.Theme.from_hub(...)` line from `gr.Interface` to use Gradio’s default theme.
