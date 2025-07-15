# Tika Document Processing Pipeline

This page details the Apache Tika + Tesseract OCR pipeline used in Bit&Beam for document text extraction and processing.

## Overview

The document processing pipeline is a critical component of Bit&Beam that enables:

- Text extraction from various file formats (PDF, Office documents, images)
- Optical Character Recognition (OCR) for scanned documents
- Metadata extraction from document properties
- Multi-language text recognition

## Architecture

The pipeline uses Apache Tika 2.x integrated with Tesseract 5.0.0 OCR engine, running as a dedicated service container within the application stack.

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│                │     │                │     │                │
│  Backend API   │────►│  Tika Service  │────►│ Tesseract OCR  │
│                │     │                │     │                │
└────────────────┘     └────────────────┘     └────────────────┘
        │                      │                      │
        ▼                      ▼                      ▼
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│                │     │                │     │                │
│  Extracted     │────►│   Ollama AI    │────►│   Document     │
│     Text       │     │    Analysis    │     │   Database     │
│                │     │                │     │                │
└────────────────┘     └────────────────┘     └────────────────┘
```

## Processing Flow

### Step 1: Initial Text Extraction

When a document is uploaded, the system first attempts basic text extraction:

```mermaid
flowchart TD
    A[Document Upload] -->|API Request| B(Backend Controller)
    B -->|File Stream| C(TikaService)
    C -->|HTTP Request| D[Tika Server /meta endpoint]
    D -->|JSON Response| E{Sufficient Text?}
    E -->|Yes| F[Return Text & Metadata]
    E -->|No| G[Proceed to OCR]
```

### Step 2: OCR Processing (If Needed)

If the initial extraction yields insufficient text (less than 50 characters), the system applies OCR:

```mermaid
flowchart TD
    A[Document with Little/No Text] -->|OCR Headers| B(Tika Server /tika endpoint)
    B -->|OCR Request| C[Tesseract Engine]
    C -->|Process Document| D{Language Detection}
    D -->|Apply Language Models| E[Extract Text]
    E -->|Return Results| F[Text & Metadata with OCR Flag]
```

## Configuration

The Tika service is configured through `tika-config.xml`:

```xml
<properties>
  <parsers>
    <parser class="org.apache.tika.parser.ocr.TesseractOCRParser"/>
  </parsers>
  <service-loader initializableProblemHandler="ignore"/>
  <tika-config pdfocrStrategy="auto" language="eng+deu+fra" maxExtractLength="1000000" ocrTimeoutSeconds="20"/>
</properties>
```

### Key Configuration Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `pdfocrStrategy` | auto | Automatically determines when OCR is needed |
| `language` | eng+deu+fra | Supported languages (English, German, French) |
| `maxExtractLength` | 1000000 | Maximum text extraction size (1MB) |
| `ocrTimeoutSeconds` | 20 | Maximum OCR processing time per document |

## API Integration

### Request Headers

The backend uses specific HTTP headers when calling Tika:

```
X-Tika-PDFOcrStrategy: auto
X-Tika-OCRLanguage: eng+deu+fra
X-Tika-OCRTimeoutMillis: 20000
X-Tika-MaxExtract: 1000000
```

### Response Handling

The Tika server returns:

1. **Extracted text** - Plain text content from the document
2. **Metadata** - Document properties (author, creation date, etc.)
3. **XHTML content** - For more structured extraction when needed
4. **Processing flags** - Including whether OCR was applied

## Language Support

The system currently supports three languages:

- **English** (primary) - Default language for OCR
- **German** - Full support for German documents
- **French** - Support for French content

### Adding New Languages

To add support for additional languages:

1. Update the Dockerfile to install language packages:
   ```dockerfile
   RUN apt-get update && apt-get install -y \
       tesseract-ocr \
       tesseract-ocr-eng \
       tesseract-ocr-deu \
       tesseract-ocr-fra \
       tesseract-ocr-<new-language-code>
   ```

2. Update the configuration in `tika-config.xml`:
   ```xml
   <tika-config pdfocrStrategy="auto" language="eng+deu+fra+<new-language-code>" ... />
   ```

3. Rebuild and restart the Tika container:
   ```bash
   docker compose build tika && docker compose up -d tika
   ```

## Performance Optimization

### Execution Speed

Several strategies improve processing performance:

1. **Two-phase extraction** - Only applying OCR when necessary
2. **Language limitation** - Only loading required language packs
3. **Timeout controls** - Preventing excessive processing time
4. **Extract size limits** - Avoiding memory issues with large documents

### Resource Usage

Tika OCR operations can be resource-intensive. The configuration balances accuracy and performance:

- **Container Resources**: At least 2GB RAM recommended
- **CPU Usage**: OCR operations are CPU-intensive
- **Processing Time**: Most documents complete in 5-15 seconds
- **GPU Acceleration**: Not currently configured but possible

## Troubleshooting

### Common Issues

| Issue | Symptoms | Solution |
|-------|----------|----------|
| OCR Timeout | Error 500, "OCR timed out" | Increase `ocrTimeoutSeconds` in config |
| Poor Recognition | Gibberish text, incorrect characters | Ensure proper language pack is installed |
| Service Crashes | API returns 503 | Check Docker logs with `docker compose logs tika` |
| Memory Errors | Container exits unexpectedly | Increase container memory allocation |

### Debugging Tools

To debug OCR quality or processing issues:

```bash
# Test direct file processing
curl -T sample.pdf http://localhost:9998/tika --header "X-Tika-OCRLanguage: eng+deu+fra"

# Check Tika version and capabilities
curl http://localhost:9998/version
curl http://localhost:9998/parsers

# View container logs
docker compose logs tika
```

## Health Monitoring

The Tika service health is monitored through:

1. **Direct health endpoint**: `/version` returns service status
2. **Backend integration**: `/healthz/tika` checks service availability
3. **Docker health checks**: Container health status in Docker Compose

## Resources

- [Apache Tika Documentation](https://tika.apache.org/2.0.0/index.html)
- [Tesseract OCR Documentation](https://tesseract-ocr.github.io/tessdoc/)
- [OCR Language Data Files](https://github.com/tesseract-ocr/tessdata)
