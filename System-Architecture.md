# System Architecture

## Overview

The Horizon Intelligence platform is built with a modern microservices architecture, designed to handle complex research data processing and analysis tasks.

## Component Diagram

```ascii
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Frontend  │     │   Backend   │     │  Database   │
│  (Next.js)  │◄────┤  (FastAPI)  │◄────┤  (ChromaDB) │
└─────────────┘     └─────────────┘     └─────────────┘
      ▲                    ▲                    ▲
      │                    │                    │
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    Maps     │     │    AI/ML    │     │  Analytics  │
│  Services   │     │  Services   │     │  Services   │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Core Components

### 1. Frontend Services (Next.js)

#### Chat Interface
- Real-time messaging
- Document upload
- Response rendering
- Context management

#### Map Interface
- Interactive map display
- Layer management
- Data visualization
- Geographic analysis

#### Metrics Dashboard
- Data visualization
- Custom widgets
- Real-time updates
- Export capabilities

#### Analysis Tools
- Data processing interface
- Visualization tools
- Report generation
- Export functionality

### 2. Backend Services (FastAPI)

#### API Layer
- RESTful endpoints
- WebSocket support
- Rate limiting

#### Processing Layer
- Document processing
- Data analysis
- Map data handling
- Metric calculations

#### AI/ML Layer
- Chatbot processing
- Natural language understanding
- Pattern recognition

#### Storage Layer
- Vector store
- Document storage
- Metric data
- Map data

## Deployment Architecture

### Frontend Deployment (Vercel)
- Next.js application
- Server-side rendering
- Edge functions
- Automatic deployments

### Backend Deployment (Azure)
- Docker containerization
- Azure Container Instances
