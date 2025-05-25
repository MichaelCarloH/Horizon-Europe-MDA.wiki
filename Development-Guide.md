# Development Guide

## Quick Start

1. **Clone and Setup**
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

4. **Environment Setup**
   - Copy `.env.example` to `.env` in backend
   - Set your OpenAI API key
   - Database is static - contact maintainers for local DB setup

## Running the Application

1. **Start Backend**
   ```bash
   cd backend
   python main.py
   ```

2. **Start Frontend**
   ```bash
   cd frontend
   npm run dev
   ```

3. **Access the Application**
   - Frontend: http://localhost:8000
   - Backend: http://localhost:8000

## Development Workflow

1. **Create a New Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write code
   - Add tests
   - Update documentation

3. **Submit Changes**
   ```bash
   git add .
   git commit -m "Description of changes"
   git push origin feature/your-feature-name
   ```

4. **Create Pull Request**
   - Go to GitHub
   - Create PR from your branch
   - Request review

## Testing

### Running Tests
```bash
cd backend
python -m pytest tests/yourtest.py
```

## Code Style

- Use Black for Python formatting
- Use ESLint for JavaScript/TypeScript
- Follow existing code patterns
- Write clear comments

## Common Tasks

### Adding a New API Endpoint
1. Add route in `backend/src/routes/`
2. Add tests in `backend/tests/`
3. Update API documentation

### Adding a New Frontend Page
1. Create page in `frontend/src/app/`
2. Add components in `frontend/src/components/`
3. Update navigation if needed

## Database

- The application uses a static database
- For local database setup, contact the maintainers
- No database migrations needed

## Getting Help

- Check the [Troubleshooting Guide](Troubleshooting)
- Open an issue on GitHub
- Contact the maintainers