# PDF Document Processor

A Python-based document processor that extracts text and detects barcodes from PDF and image files using open-source OCR and barcode detection tools. No AWS Textract required. Designed to run as an AWS Lambda function.

## Features

- **OCR Text Extraction**: Extract text from PDFs and images using Tesseract
- **Barcode Detection**: Identify and decode barcodes using pyzbar
- **Pattern Matching**: Extract specific identifiers (BATCH, INBSHIP codes) from documents
- **OCR Error Handling**: Automatically normalize common OCR errors (O→0, I→1, etc.)
- **Multi-format Support**: Process PDF, JPG, and PNG files
- **Lambda-Ready**: Designed for AWS Lambda deployment with Base64-encoded input
- **No External APIs**: Uses only open-source tools, no dependency on AWS Textract

## Tech Stack

- **Language**: Python 3
- **PDF Processing**: PyPDF2
- **Image Processing**: Pillow (PIL)
- **OCR**: Tesseract
- **Barcode Detection**: pyzbar
- **AWS**: Lambda runtime compatible

## Setup

### Prerequisites
- Python 3.7+
- Tesseract OCR system library

#### Install Tesseract (macOS)
```bash
brew install tesseract
```

#### Install Tesseract (Ubuntu/Debian)
```bash
sudo apt-get install tesseract-ocr
```

#### Install Tesseract (Windows)
Download installer from: https://github.com/UB-Mannheim/tesseract/wiki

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
```bash
python test_lambda.py
```

### As AWS Lambda Handler
```python
from lambda_handler_no_textract import lambda_handler

event = {
    "body": "<base64-encoded-image>",
    "isBase64Encoded": True,
    "options": {
        "extract_barcodes": True
    }
}

result = lambda_handler(event, None)
```

### Configuration
Edit `lambda_handler_no_textract.py` to adjust:
- `ENABLE_BARCODE_DETECTION`: Toggle barcode detection on/off
- `TESTING_MODE`: Run all detection methods or stop at first match
- Custom regex patterns for identifier extraction

## License

MIT