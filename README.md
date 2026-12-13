# QuickBills AI

An experimental AI invoice-extraction tool built with Python and Streamlit.
Upload an invoice PDF, extract its fields into structured JSON, review the
result, and optionally sync it toward QuickBooks.

> Status: experimental / early-stage. This project was built in early 2026,
> shared and promoted for a short period, and then paused. It is published
> here as open-source work in progress, not as a finished commercial product.
> There is no guarantee of accuracy — always review extracted invoice data
> before using it for accounting.

## What it does

- Extracts invoice data from PDF files (`invoice_extractor.py`)
- Uses OCR and PDF parsing for scanned or text-based invoices
  (EasyOCR, pdfplumber, pdf2image, OpenCV, Pillow)
- Uses the DeepSeek API to structure extracted text into invoice fields
- Provides a Streamlit web interface (`app.py`)
- Provides a command-line entry point (`main.py`) that prints extracted JSON
- Includes an optional QuickBooks adapter (`quickbooks_adapter.py`, sandbox
  by default) and Supabase-related code for accounts / credits experiments

## Tech stack

- Python
- Streamlit, pandas, pydantic, requests, python-dotenv
- pdfplumber, pdf2image, Pillow, EasyOCR, opencv-python-headless, openpyxl
- DeepSeek API
- Optional: QuickBooks API, Supabase

## Getting started

1. Clone the repository and install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   Note: `pdf2image` also needs Poppler installed on your system, and
   EasyOCR will download OCR models on first use.

2. Create a local `.env` file from the example — never commit the real file:

   ```bash
   cp .env.example .env
   ```

   Then fill in your own values, at minimum:

   ```text
   DEEPSEEK_API_KEY=your_own_key
   ```

   QuickBooks variables in `.env.example` are optional and default to the
   sandbox environment.

3. Run the web interface:

   ```bash
   streamlit run app.py
   ```

   Or run the command-line extractor on an invoice PDF:

   ```bash
   python main.py <invoice_pdf_path>
   python main.py <invoice_pdf_path> --sync   # also try QuickBooks sync
   ```

## Security note

Real credentials must never be committed to this repository. Keep them in a
local `.env` file (ignored by Git) or in your deployment platform's secret
settings. If a key has ever been committed or shared, rotate it — deleting
the file from the latest commit does not remove it from Git history.

## Maintainer

Built and maintained by [@tyzclj-bot](https://github.com/tyzclj-bot).
Issues and suggestions are welcome, but response times may be slow while
the project is paused.
