# EchoVerse 📚

**An AI-powered reading assistant exploring accessible ways to read digital content.**

EchoVerse is a Streamlit application that combines document text extraction, OCR, AI-assisted text simplification and summarization, and speech features to support more accessible reading experiences.

## Features

- Extract text from PDFs with `pdfplumber`.
- Extract text from images using Tesseract OCR and `pytesseract`.
- Simplify or summarize text with IBM Granite through Hugging Face Transformers.
- Read text aloud with browser Speech Synthesis.
- Explore speech recognition support and multilingual language options.

## Tech stack

| Tool | Role |
| --- | --- |
| Python | Application logic |
| Streamlit | Web interface |
| IBM Granite / Transformers | Text enhancement |
| pdfplumber | PDF extraction |
| Tesseract / pytesseract | OCR |
| Pillow | Image processing |
| SpeechRecognition | Speech input |
| Browser Speech Synthesis | Text-to-speech |

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/vivekbairi2912/EchoVerse.git
   cd EchoVerse
   ```
2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\\Scripts\\Activate.ps1
   ```
3. Install the Python packages:

   ```bash
   pip install streamlit pdfplumber pytesseract Pillow SpeechRecognition transformers torch
   ```
4. Install the Tesseract OCR engine separately. Update the Tesseract executable path in `Main.py` if your installation uses a different location.
5. Start the app:

   ```bash
   streamlit run Main.py
   ```

## Important notes

- The IBM Granite model is downloaded/loaded on first use and may require substantial memory.
- OCR requires the Tesseract engine to be installed on the machine.
- Microphone access and browser support may be required for speech features.
- AI-generated summaries and rewritten text should be reviewed for accuracy.

## Project structure

```text
EchoVerse/
└── Main.py
```

## Author

**Vivek Bairi** · [GitHub](https://github.com/vivekbairi2912)

---
*Built as a · [LinkedIn](https://www.linkedin.com/in/bairi-vivek-342944374)n exploration of AI, OCR, and speech technologies for accessible reading.*
