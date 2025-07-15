# Bit&Beam System Architecture

This document outlines the technical architecture of the Bit&Beam intelligent document management system.

## Architecture Overview

Bit&Beam uses a modern microservices architecture with the following key components:

1. **Angular Frontend** - User interface and client-side application
2. **ASP.NET Core Backend API** - Core business logic and API endpoints
3. **PostgreSQL Database** - Structured data storage with multi-tenant isolation
4. **Apache Tika + Tesseract OCR** - Document processing and text extraction
5. **Ollama AI Service** - Large language model for document classification
6. **Nginx** - Reverse proxy and static content serving

### Component Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  Angular        │     │  ASP.NET Core   │     │  PostgreSQL     │
│  Frontend       │◄────┤  Backend API    │◄────┤  Database       │
│                 │     │                 │     │                 │
└────────┬────────┘     └────────┬────────┘     └─────────────────┘
         │                       │
         │                       │
         ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  Document       │     │  Apache Tika +  │     │  Ollama AI      │
│  Storage        │     │  Tesseract OCR  │     │  Service        │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Component Details

### 1. Angular Frontend

- **Technology**: Angular 19 with TypeScript 5.4.x
- **Key Features**:
  - Responsive user interface
  - Dynamic component loading
  - JWT authentication and session management
  - OpenAPI-generated API client
  - Drag-and-drop document upload

**Key Components**:
- Authentication service for JWT handling
- Building service for structure management
- Document upload component with progress tracking
- Sidebar navigation with state persistence
- AI assistant for contextual help

### 2. ASP.NET Core Backend API

- **Technology**: C# 8.0 with ASP.NET Core 8.0
- **Key Features**:
  - RESTful API endpoints
  - JWT-based authentication and authorization
  - Multi-tenant data isolation
  - Document processing pipeline
  - Health monitoring endpoints

**Controllers and Services**:
- AuthController - Authentication and token management
- BuildingsController - Building data management
- DocumentsController - Document operations and search
- TikaService - OCR and text extraction
- OllamaService - AI integration for document classification

### 3. PostgreSQL Database

- **Technology**: PostgreSQL 17 with Entity Framework Core
- **Key Features**:
  - Multi-tenant schema with organization isolation
  - Full-text search capabilities
  - Advanced indexing for performance
  - Entity Framework Core migrations

**Primary Entities**:
- Organizations - Top-level tenant boundaries
- Users - System users with role-based permissions
- Buildings - Organizational structures for documents
- Documents - Core document records with metadata
- Categories - Document classification taxonomy

### 4. Apache Tika + Tesseract OCR

- **Technology**: Apache Tika 2.x with Tesseract 5.0.0
- **Key Features**:
  - Multi-format document processing
  - OCR for scanned documents and images
  - Metadata extraction
  - Multi-language support (English, German, French)
  - Performance optimization

**Processing Steps**:
1. Initial text extraction attempt
2. Content evaluation for OCR necessity
3. OCR application with language detection
4. Metadata extraction and processing

### 5. Ollama AI Service

- **Technology**: Ollama with large language model
- **Key Features**:
  - Document classification
  - Key information extraction
  - Natural language processing
  - Document content analysis
  - AI assistant capabilities

**API Integration**:
- Document type prediction
- Metadata extraction assistance
- Contextual help generation
- Search query enhancement

## Authentication Flow

```
┌───────────┐     ┌───────────┐     ┌───────────┐     ┌───────────┐
│           │     │           │     │           │     │           │
│  Browser  │────►│  Angular  │────►│  Backend  │────►│ Database  │
│           │     │  Frontend │     │   API     │     │           │
│           │     │           │     │           │     │           │
└───────────┘     └───────────┘     └───────────┘     └───────────┘
      │                 ▲                 │
      │                 │                 │
      └─────────────────┼─────────────────┘
                        │
                   JWT Token
```

Authentication process:
1. User submits credentials to Angular frontend
2. Frontend sends login request to Backend API
3. Backend validates credentials against Database
4. Upon success, Backend issues a signed JWT token with claims:
   - UserId
   - OrganizationId
   - Roles
   - Expiration (1 hour)
5. Frontend stores the JWT token
6. Subsequent API requests include the token in Authorization header

## Document Processing Pipeline

```
┌───────────┐     ┌───────────┐     ┌───────────┐
│           │     │           │     │           │
│  Upload   │────►│  Backend  │────►│   Tika    │
│ Component │     │    API    │     │  Service  │
│           │     │           │     │           │
└───────────┘     └───────────┘     └───────────┘
                       │                 │
                       ▼                 ▼
                  ┌───────────┐     ┌───────────┐
                  │           │     │           │
                  │  Ollama   │◄────┤ Extracted │
                  │  Service  │     │   Text    │
                  │           │     │           │
                  └───────────┘     └───────────┘
                       │
                       ▼
                  ┌───────────┐
                  │           │
                  │ Metadata  │
                  │ Extraction│
                  │           │
                  └───────────┘
```

Document processing flow:
1. User uploads document through the Angular frontend
2. Backend API receives the file and stores it
3. Tika Service processes the document:
   - Extracts text using appropriate parser
   - Applies OCR if necessary
   - Returns extracted text and metadata
4. Ollama Service analyzes the document content:
   - Classifies document type
   - Extracts key information
   - Suggests metadata values
5. Backend stores processed data and metadata
6. User reviews and confirms AI-suggested metadata
7. Document becomes searchable and accessible

## Multi-Tenant Security Model

Bit&Beam implements strict multi-tenancy through:

1. **JWT Claims** - Tokens include OrganizationId claim
2. **API Authorization** - Controllers verify organization access
3. **Database Filtering** - Entity Framework global query filters
4. **Service Isolation** - Organization context maintained

This ensures that users can only access data belonging to their organization, with the organization boundary enforced at multiple layers of the application.

## Deployment Architecture

```
┌───────────────────────────────┐
│         Docker Compose        │
│                               │
│  ┌─────────┐     ┌─────────┐  │
│  │         │     │         │  │
│  │ Frontend│     │ Backend │  │
│  │         │     │         │  │
│  └─────────┘     └─────────┘  │
│                               │
│  ┌─────────┐     ┌─────────┐  │
│  │         │     │         │  │
│  │   Tika  │     │ Postgres│  │
│  │         │     │         │  │
│  └─────────┘     └─────────┘  │
│                               │
│  ┌─────────┐     ┌─────────┐  │
│  │         │     │         │  │
│  │ Ollama  │     │  Nginx  │  │
│  │   AI    │     │         │  │
│  └─────────┘     └─────────┘  │
│                               │
└───────────────────────────────┘
```

The system uses Docker Compose for both development and production deployments:
- **docker-compose.yml** - Development environment
- **docker-compose-prod.yml** - Production environment
- **docker-compose-prod-ollama.yml** - Production with local Ollama
- **docker-compose-prod-ollama-gpu.yml** - Production with GPU-accelerated Ollama

## Monitoring and Health Checks

The system provides comprehensive health monitoring:
- Backend API health: `http://amos.b-iq.net:5000/healthz`
- Ollama LLM status: `http://amos-gpu.b-iq.net:11434/api/tags`
- Database connection status via Backend health checks
- GitHub Actions CI/CD status via badges

## Performance Considerations

The architecture addresses performance through:
1. **OCR Optimization** - Language-specific processing and timeouts
2. **Database Indexing** - Optimized for document search and retrieval
3. **Frontend Caching** - Local storage for frequently accessed data
4. **API Pagination** - Chunked data retrieval for large result sets
5. **Asynchronous Processing** - Non-blocking document processing
