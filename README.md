# CodeAlpha Django Web Server using Docker

A Django web application containerized using Docker and deployed with Gunicorn.

## Features

- Django-based web application
- Docker containerization
- Gunicorn application server
- WhiteNoise static file handling
- Docker health checks
- Environment-based configuration
- Container lifecycle management

## Technologies Used

- Python
- Django
- Docker
- Gunicorn
- WhiteNoise
- Linux (Ubuntu/WSL2)

## Project Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd CodeAlpha_Django_WebServer
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.example` to `.env` and add your own Django secret key.

### 5. Run with Docker

```bash
sudo docker build -t codealpha-django:latest .
sudo docker run -d --name codealpha-webserver --env-file .env.docker -p 8000:8000 codealpha-django:latest
```

Open http://localhost:8000

## Docker Management

```bash
sudo docker ps
sudo docker logs codealpha-webserver
sudo docker restart codealpha-webserver
sudo docker stop codealpha-webserver
sudo docker start codealpha-webserver
```

## Health Monitoring

The Dockerfile includes a HEALTHCHECK instruction to monitor application availability.

## Author

CodeAlpha DevOps Internship – Task 4
