<div align="center">

# Metrix76

**Digital type approval and laboratory information management for weighing instruments.**

![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

## Overview

Metrix76 is a laboratory information management system (LIMS) for Non-Automatic Weighing Instruments (NAWIs). It digitizes testing workflows, supports compliance assessment against OIML R 76-1 and R 76-2, and generates standardized reports in the context of India's Legal Metrology Act, 2009.

## Features

- Digital recording of laboratory test data.
- Automated calculations and compliance checks against OIML R 76 criteria.
- Standardized PDF and DOCX report generation.
- Structured data management, authentication and storage through Supabase.
- Containerized deployment with Docker Compose.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS |
| Data visualization | TanStack Table, Recharts |
| Backend | Python, FastAPI, Pydantic, NumPy |
| Database & storage | Supabase, PostgreSQL |
| Reporting | WeasyPrint, python-docx |
| Deployment | Docker Compose |

## Getting Started

### Clone the repository

```bash
git clone https://github.com/prayas-bit/Metrix76.git
cd Metrix76
```

Review `.env.example` and [initial_setup.md](initial_setup.md) for environment configuration and Supabase setup before starting the application.

### Docker

```bash
docker compose up --build
```

### Local development

**Backend**

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

On Windows, activate the virtual environment with `venv\Scripts\activate` instead.

**Frontend** (in a separate terminal, from the repository root)

```bash
cd frontend
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000) to access the application.

## Testing

Run the backend test suite from the `backend` directory with the virtual environment activated:

```bash
pytest
```

## Project Structure

```text
Metrix76/
├── backend/              # API, calculations and reporting
├── frontend/             # Web application
├── supabase/
│   └── migrations/       # Database migrations
├── .github/workflows/    # GitHub Actions workflows
├── .env.example          # Environment configuration template
├── docker-compose.yml    # Container configuration
└── initial_setup.md      # Setup documentation
```

## License

See the [license file](LICENSE%20%281%29) for licensing terms.

## Acknowledgments

Forked from [shivamS0-78/Metrix76](https://github.com/shivamS0-78/Metrix76). Credit to the original project contributors.
