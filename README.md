
# PDF/Word Document Analysis & Micro Course Preparation Tool

A Python-based document analysis application that extracts and organizes content from PDF and Word documents to automate micro-course preparation.

## Key Features

- **Document Extraction:** Extract text, tables, figures and chart data.
- **Computer Vision:** Analyze charts and extract numerical data using OpenCV.
- **Content Organization:** Detect document sections, preserve reading order and create slide-ready content.
- **AI Integration:** Generate summaries, learning questions and multilingual translations using Ollama.
- **Interactive Interface:** Edit and reorder sections using Streamlit.
- **Export:** Generate PowerPoint presentations, HTML slides and JSON data.

## Tech Stack

- Python
- Streamlit
- OpenCV
- PyMuPDF
- pdfplumber
- python-docx
- SQLite
- Ollama (LLM integration)

## Project Structure

```text
PDF-Word-Document-Analysis/
│
├── README.md
├── requirements.txt
├── .gitignore
│
└── app/
    ├── main.py
    ├── db.py
    ├── graphic.py
    │
    └── pipeline/
        ├── ai_summarizer.py
        ├── chunk_to_sections.py
        ├── extract_tables.py
        ├── extract_text.py
        └── extract_word.py
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/pdf-word-document-analysis-tool.git
cd pdf-word-document-analysis-tool
```

2. Create a virtual environment:

```bash
python -m venv venv
```

3. Activate it on Windows:

```bash
venv\Scripts\activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Run the application:

```bash
streamlit run app/main.py
```

6. Open the local URL displayed in your terminal.

## AI Setup

For AI-powered features, install Ollama and download the configured model:

```bash
ollama pull qwen2.5
```

Start Ollama before using the AI features.

## Screenshots

Add screenshots of the application here.

## Notes

- Python 3.10 or higher is recommended.
- OCR functionality may require additional system dependencies.
- AI features require a running Ollama service.
