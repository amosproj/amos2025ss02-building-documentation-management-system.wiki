# AI Integration

This page documents the AI integration components of Bit&Beam, specifically focusing on the Ollama AI service for document classification and metadata extraction.

## Overview

Bit&Beam leverages AI capabilities to enhance document management through:

- Automatic document classification
- Intelligent metadata extraction
- Natural language search assistance
- Context-aware AI assistant

The system uses the Ollama framework to integrate large language models (LLMs) for document analysis and user assistance.

## Architecture

The AI integration is built around the Ollama service, which runs as a dedicated container:

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│                │     │                │     │                │
│  Backend API   │────►│ Ollama Service │────►│    LLM Model   │
│                │     │                │     │                │
└────────────────┘     └────────────────┘     └────────────────┘
        │                      ▲                      │
        │                      │                      │
        ▼                      │                      ▼
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│                │     │                │     │                │
│   Document     │     │  AI Assistant  │◄────┤  Classification │
│    Content     │     │   Component    │     │     Results    │
│                │     │                │     │                │
└────────────────┘     └────────────────┘     └────────────────┘
```

## Key Components

### 1. OllamaService (Backend)

The OllamaService acts as a bridge between the backend and the Ollama AI server:

- **Responsible for**:
  - Document classification requests
  - Metadata extraction prompts
  - AI assistant interactions
  - Health monitoring

- **Implementation**:
  - C# service in the backend
  - RESTful API communication with Ollama
  - Prompt engineering for specific document tasks
  - Error handling and fallback strategies

### 2. Ollama AI Server

- **Features**:
  - Hosted LLM inference
  - API-based interaction
  - Configurable model selection
  - Container-based deployment

- **Models**:
  - Default model configured in environment settings
  - Specialized for document classification tasks
  - Fine-tuned for metadata extraction

### 3. AI Assistant Component (Frontend)

- **Features**:
  - Contextual help based on current view
  - Document-aware assistance
  - Chat-like interface for user queries
  - Responsive design that adapts to interface

## Document Classification Flow

```mermaid
sequenceDiagram
    User->>+Frontend: Upload Document
    Frontend->>+Backend: Send file for processing
    Backend->>+TikaService: Extract text content
    TikaService-->>-Backend: Return extracted text
    Backend->>+OllamaService: Send text for classification
    OllamaService->>+Ollama: Submit classification prompt
    Ollama-->>-OllamaService: Return classification results
    OllamaService-->>-Backend: Return document category
    Backend-->>-Frontend: Return suggested metadata
    Frontend->>+User: Show classification UI
```

## Metadata Extraction

The AI system extracts metadata from documents based on their content and classification:

1. **Base Extraction** - Common fields for all documents
2. **Category-Specific** - Fields relevant to the document type
3. **Contextual Enhancement** - Using document relationships

When a user changes a document's category, the system automatically re-analyzes the document to extract category-specific metadata, ensuring relevant information is captured.

## Health Monitoring

### Endpoints

The Ollama AI service health can be monitored through:

- **Production health check**: [http://amos-gpu.b-iq.net:11434/api/tags](http://amos-gpu.b-iq.net:11434/api/tags)
- **Development health check**: http://localhost:11434/api/tags (when running locally)

The health check endpoint returns information about:
- Available AI models
- Model status
- Server health

### Implementation

The backend implements health monitoring through the `CheckHealthAsync` method in `OllamaService`:

```csharp
public async Task<bool> CheckHealthAsync()
{
    var response = await _httpClient.GetAsync($"{_ollamaBaseUrl}/api/tags").ConfigureAwait(false);
    return response.IsSuccessStatusCode;
}
```

This method is called by the health check middleware to confirm the AI service is operational.

## Configuration

### Environment Variables

The AI integration is configured through the following settings:

| Variable | Description | Default |
|----------|-------------|---------|
| `Ollama:BaseUrl` | URL of the Ollama API server | http://ollama:11434 |
| `Ollama:Model` | Name of the LLM model to use | llama2 |
| `Ollama:TimeoutSeconds` | Request timeout in seconds | 30 |

### Docker Configuration

For production with GPU acceleration:

```yaml
# docker-compose-prod-ollama-gpu.yml
ollama:
  image: ollama/ollama:latest
  ports:
    - "11434:11434"
  volumes:
    - ollama_data:/root/.ollama
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

## AI Assistant Usage

The AI assistant provides contextual help throughout the application:

1. **Global Mode** - Available from any page for general questions
2. **Document Context** - Enhanced assistance when viewing documents
3. **Search Help** - Assists with query formulation

### User Interface

The assistant appears as a chat icon in the bottom-right corner of the interface. When clicked, it opens a chat interface where users can ask questions.

### Sample Interactions

Examples of how users can interact with the AI assistant:

- "What kind of documents can I upload?"
- "How do I associate this document with Building A?"
- "What fields are required for an energy certificate?"
- "Search for all building permits from 2024"

## Troubleshooting

### Common Issues

| Issue | Symptoms | Solution |
|-------|----------|----------|
| Slow Response | AI takes >30s to respond | Check GPU utilization, consider model optimization |
| Classification Errors | Incorrect document categories | Review training data, update prompts |
| Service Unavailable | 503 errors from AI endpoints | Check health endpoint, restart Ollama container |
| Memory Issues | Container crashes during processing | Increase container memory allocation |

### Logs

To view Ollama service logs:

```bash
# Production
docker logs ollama

# Development
docker compose logs ollama
```

## Future Enhancements

Planned improvements for the AI integration:

1. **Fine-tuned Models** - Domain-specific model training
2. **Multilingual Support** - Enhanced language processing
3. **Document Relationship Analysis** - AI-suggested document connections
4. **Advanced Search** - Semantic search capabilities

## Resources

- [Ollama Documentation](https://github.com/ollama/ollama)
- [LLM Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Model Performance Benchmarks](https://huggingface.co/spaces/lmsys/chatbot-arena-leaderboard)
