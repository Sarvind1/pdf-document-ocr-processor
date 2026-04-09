# PDF Document Processor with OCR

An AWS Lambda-ready Python application that extracts identifiers and data from PDF and image documents using Tesseract OCR and barcode detection. Designed to process shipping documents and extract INBSHIP and BATCH identifiers without requiring AWS Textract.

## Features

- **OCR Text Extraction** — Uses Tesseract for reliable text recognition from PDFs and images
- **Barcode Detection** — Detects and decodes barcodes using pyzbar
- **Multi-Format Support** — Handles PDF, JPG, and PNG files
- **Smart Pattern Matching** — OCR-error-tolerant regex patterns for INBSHIP and BATCH identifiers
- **AWS Lambda Compatible** — Designed to run as Lambda function with base64-encoded input
- **Configurable Detection Strategy** — Testing mode for debugging or production mode for efficiency

## Tech Stack

- **Python 3.x**
- **PyPDF2** — PDF manipulation
- **Pillow** — Image processing
- **pytesseract** — Tesseract OCR wrapper
- **pyzbar** — Barcode detection
- **AWS Lambda** — Serverless execution

## Setup

1. **Clone and install dependencies:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Install system dependencies:**
   - **Tesseract OCR:** `brew install tesseract` (macOS) or `apt-get install tesseract-ocr` (Linux)
   - **Zbar library:** `brew install zbar` (macOS) or `apt-get install libzbar0` (Linux)

3. **Run tests:**
   ```bash
   python test_lambda.py
   ```

## Usage

### Lambda Handler

The `lambda_handler` function accepts a Lambda event with base64-encoded image/PDF data:

```python
event = {
    "body": base64_encoded_image,
    "isBase64Encoded": True,
    "options": {
        "extract_barcodes": True
    }
}

result = lambda_handler(event, None)
```

### DocumentProcessor Class

For direct use in Python:

```python
from lambda_handler_no_textract import DocumentProcessor

processor = DocumentProcessor()
processor.ENABLE_BARCODE_DETECTION = True
processor.TESTING_MODE = False

# Process document and extract identifiers
result = processor.process_document(file_path)
```

## Configuration

Edit the `DocumentProcessor` class constants to customize behavior:
- `ENABLE_BARCODE_DETECTION` — Enable/disable barcode scanning
- `TESTING_MODE` — Return all detection results or stop at first match