# Architecture & Tech Stack

TaskMind uses a **Monorepo Architecture** to maintain a cohesive environment between the Next.js Frontend and the Django Backend. This ensures streamlined configuration, unified deployment scripts (using `pnpm`), and tighter end-to-end testing integration.

---

## Technology Stack

### Frontend (FE)
- **Framework:** Next.js 15 (App Router)
- **Library:** React 19
- **Language:** TypeScript
- **Styling:** Sass, Radix UI (for accessible headless components), Framer Motion (for smooth micro-animations).
- **Design Tokens:** Managed via *Style Dictionary*

### Backend (BE)
- **Framework:** Django 5.x + Django REST Framework
- **Language:** Python 3.10+
- **Database:** SQLite for Development / PostgreSQL for Production
- **Authentication:** JWT (SimpleJWT)
- **AI Integration:** Groq API SDK (groq/compound model)
- **API Documentation:** drf-spectacular (Swagger/OpenAPI UI)

### Ops & Testing
- **Package Manager:** `pnpm`
- **Containerization:** Docker & Docker Compose
- **Unit Testing:** Jest (FE), Pytest (BE)
- **E2E Testing:** Cucumber.js + Playwright

---

## Project Structure Map

```text
TaskMind/  
├── BE/                    # Backend - Django Rest Framework
│   ├── apps/
│   │   ├── accounts/      # User authentication & JWT logic
│   │   └── goals/         # Core business logic: Goal & Task management, AI generation
│   ├── config/            # Django Core settings & base URLs
│   ├── .env               # Secrets (API_KEY, DB credentials)
│   ├── db.sqlite3         # Local development database
│   ├── pytest.ini         # Pytest configuration
│   ├── manage.py          # Django CLI entrypoint
│   └── requirements.txt   # Python dependencies
│
├── FE/                    # Frontend Environment
│   └── web-ui/            # Next.js Application Core
│       ├── (Next.js standard App folder structure...)
│       └── package.json
│
├── e2e/                   # End-to-end tests (BDD matching FE and BE logic)
├── reports/               # Automated test coverage reports  
│
├── docker-compose.yml     # Container orchestration
├── Dockerfile             # Generic container definitions
├── package.json           # Root defined pnpm workspace scripts
└── pnpm-workspace.yaml    # Monorepo workspace configuration
```

## Data Architecture Flow

1. **Client Interaction:** Users interact with the `Next.js` interface.
2. **API Requests:** The frontend communicates with the backend via REST endpoints under `/v1/` using JWT Bearer tokens.
3. **Internal Backend Ops:**
   - Standard CRUD operations manipulate data directly via the Django ORM to SQLite/Postgres.
   - For **AI Tasks**, the `services.py` layer intercepts the request, builds a prompt context containing the user's overarching goal, strictly formats it, and makes a synchronous call to the external **Groq API**.
4. **AI Generation:** The AI decomposes the goal, returns JSON payload to the Django service, which securely parses it and persists the new Tasks in the database before resolving the initial request.
