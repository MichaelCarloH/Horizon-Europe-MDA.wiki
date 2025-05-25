# API Documentation

## Base URL
`http://localhost:8000`

## Endpoints

### Health Check
`GET /health`
- Returns API health status and version

### Query
`POST /query`
- Process questions and get answers
- Body: `{ "text": "your question", "conversation_id": "optional" }`

## Error Handling
- 500 errors return: `{ "error": "message", "timestamp": "..." }`

## CORS
Allowed origins:
- localhost:3000, localhost:8000
- mda-horizon-backend-2025.azurewebsites.net
- * (production)