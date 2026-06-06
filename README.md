# Flask App

A simple Flask web application with Docker containerization

## Quick Start

1. Install Docker
2. Build the image:
   ```bash
   docker build -t flask-app:1.0 .
   ```
3. Run the container:
   ```bash
   docker run -p 5000:5000 flask-app:1.0
   ```
4. Open http://localhost:5000

## API Endpoints

- `GET /` - Returns a greeting message
- `GET /api/health` - Health check endpoint (returns JSON)

## Technology Stack

- Python 3.11
- Flask
- Docker
