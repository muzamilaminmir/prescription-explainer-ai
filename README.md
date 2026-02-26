# Prescription Explainer - AI Medical Instruction Interpreter

An MVP web application that deciphers complex medical prescriptions and converts them into simple, easy-to-understand language.

## Features
- Parse text-based prescriptions or upload images for OCR extraction.
- Clear and simple explanations of medicines, dosages, and timings.
- Extraction of key prescription points into a structured format.
- Privacy-focused, local-only processing.

## Tech Stack
- **Backend:** Python, FastAPI, Tesseract OCR
- **Frontend:** Vanilla JS, HTML, Tailwind CSS

## Prerequisites
- Python 3.9+
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed and added to PATH (On Windows, ensure it's at `C:\Program Files\Tesseract-OCR\tesseract.exe`).

## Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/muzamilaminmir/prescription-explainer-ai.git
   cd prescription-explainer-ai
   ```

2. **Backend Setup:**
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```

3. **Frontend Setup:**
   ```bash
   cd frontend
   python -m http.server 8080
   ```
   Open `http://localhost:8080` or `http://127.0.0.1:8080` in your browser.

## Disclaimer
This tool is an AI assistant intended for informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always consult with a qualified healthcare provider regarding your health and medications.
