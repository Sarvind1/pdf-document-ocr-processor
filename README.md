# Document Identifier Extractor

A Python Lambda function that automatically extracts BATCH and INBSHIP identifiers from documents using OCR and barcode detection. Built with open-source tools (Tesseract, pyzbar) for cost-effective document processing without AWS Textract.

## Features

- **OCR-based text extraction** using Tesseract for PDFs, JPGs, and PNGs
- **Barcode detection** with automatic identifier extraction (INBSHIP: 5 digits, BATCH: 7 digits)
- **OCR error correction** that handles common character misrecognition (O→0, I→1, S→5, B→8)
- **Flexible detection strategy** with testing mode for debugging or sequential matching for production
- **Lambda-ready** with base64 image encoding support

## Tech Stack

- **Python 3.x**
- **PyPDF2** – PDF manipulation
- **PIL/Pillow** – Image processing
- **pytesseract** – OCR text extraction
- **pyzbar** – Barcode/QR code detection

## Setup

### Prerequisites

- Tesseract OCR must be installed on your system:
  - **macOS**: `brew install tesseract`
  - **Ubuntu/Debian**: `apt-get install tesseract-ocr`
  - **Windows**: [Download installer](https://github.com/UB-Mannheim/tesseract/wiki)

### Installation

1. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Local Testing

Run the test script with a sample image:

```bash
python test_lambda.py
```

### Lambda Handler

```python
import base64
from lambda_handler_no_textract import lambda_handler

# Prepare base64-encoded image
with open('document.png', 'rb') as f:
    image_base64 = base64.b64encode(f.read()).decode('utf-8')

# Create Lambda event
event = {
    "body": image_base64,
    "isBase64Encoded": True,
    "options": {
        "extract_barcodes": True
    }
}

# Invoke handler
result = lambda_handler(event, None)
print(result)
```

### Configuration

Edit `DocumentProcessor` class in `lambda_handler_no_textract.py`:

- `ENABLE_BARCODE_DETECTION` – Enable/disable barcode scanning
- `TESTING_MODE` – When `True`, returns all detection results; when `False`, returns first match

## Output Format

```json
{
  "statusCode": 200,
  "body": {
    "identifiers": {
      "inbship": "12345",
      "batch": "1234567"
    },
    "source": "barcode or text"
  }
}
```