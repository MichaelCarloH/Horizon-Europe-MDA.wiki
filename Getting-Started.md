# Getting Started

This guide will help you set up and run the Horizon Intelligence platform on your local machine.

## Prerequisites

- Python 3.11 or higher
- Node.js 18 or higher
- Git
- Docker
- Azure CLI (for deployment)

## Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/MichaelCarloH/Horizon-Europe-MDA.git
   cd Horizon-Europe-MDA
   ```

2. **Backend Setup**
   ```bash
   cd backend
   python3.11 -m venv .venv-py311
   source .venv-py311/bin/activate  # or `.venv-py311\Scripts\activate` on Windows
   pip install -r requirements.txt
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   ```

## Running the Application

1. **Start the Backend**
   ```bash
   cd backend
   python main.py
   ```

2. **Start the Frontend**
   ```bash
   cd frontend
   npm run dev
   ```

3. **Access the Application**
   - Frontend: http://localhost:8000
   - Backend API: http://localhost:8000

## Key Features Overview

### Chatbot
- Access the chatbot interface
- Upload research documents
- Ask questions about your research
- Get AI-powered insights

## Environment Variables Setup

### Backend Environment Variables
Create a `.env` file in the `backend` directory with the following variables:

```bash
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key

# ChromaDB Configuration
CHROMA_PATH=./data/chroma #or your preferred path
```

### Metrics Dashboard
- Monitor key indicators
- Create custom visualizations
- Track research progress
- Generate reports

### Analysis Tools
- Process research data
- Run statistical analysis
- Generate insights
- Create visualizations

## Development Workflow

1. **Code Changes**
   - Create a new branch for your feature
   - Make your changes
   - Write tests
   - Submit a pull request

2. **Testing**
   ```bash
   # Backend tests
   cd backend
   python -tests/theTestYouWantToRun.py

   # Frontend tests
   cd frontend
   npm test # tests have to be added
   ```

3. **Deployment**
   - Frontend automatically deploys to Vercel
   - Backend deploys to Azure Container Instances
   - Database is now static

## Next Steps

- Review the [System Architecture](System-Architecture) documentation
- Explore the [API Documentation](API-Documentation)
- Check out the [Development Guide](Development-Guide)

## Troubleshooting

If you encounter any issues:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Review the error logs
3. Open an issue on GitHub
4. Contact the maintainers

## Additional Resources

- [Project Documentation](Home)
- [API Reference](API-Documentation)
- [Contributing Guidelines](Contributing-Guide)
- [Security Policy](Security-Policy)