# EnvGuard — Industrial Wastewater Quality Monitoring

AI-powered environmental intelligence platform for real-time industrial wastewater monitoring, forecasting, ESG analytics, and digital twin simulation.

---

## Project Structure

```
envguard/
├── .env                    ← Root environment variables (copy this to backend/.env too)
├── README.md
├── backend/                ← FastAPI Python backend
│   ├── main.py
│   ├── requirements.txt
│   ├── api/v1/routes/      ← All API endpoints
│   ├── core/               ← DB, Redis, config, security
│   ├── models/             ← Pydantic schemas
│   ├── services/           ← AI, alerts, forecasting, simulation
│   └── workers/            ← Celery background tasks
└── frontend/               ← React + Vite frontend
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── App.jsx
        ├── main.jsx
        ├── index.css
        ├── context/AuthContext.jsx
        ├── services/api.js
        └── pages/
            ├── LoginPage.jsx
            ├── DashboardPage.jsx
            ├── SensorsPage.jsx
            ├── AlertsPage.jsx
            ├── ForecastPage.jsx
            ├── ESGPage.jsx
            └── DigitalTwinPage.jsx
```

---

## Prerequisites

Install these before starting:

- Python 3.11+ — https://www.python.org/downloads/
- Node.js 18+ — https://nodejs.org/
- MongoDB 7 — https://www.mongodb.com/try/download/community
- Redis — https://redis.io/docs/install/
  - Windows: use WSL2 or https://github.com/tporadowski/redis/releases

---

## How to Run in VS Code

Open 4 terminal tabs (use the + button in the terminal panel):

### Terminal 1 — Start MongoDB

```bash
# macOS/Linux
mongod --dbpath /usr/local/var/mongodb

# Windows (if installed as service, may already be running)
# Check: services.msc → look for "MongoDB Server"
```

### Terminal 2 — Start Redis

```bash
# macOS/Linux
redis-server

# Windows (WSL)
redis-server

# Verify with: redis-cli ping  →  should print PONG
```

### Terminal 3 — Run the Backend

```bash
cd backend

# Create virtual environment (first time only)
python -m venv venv

# Activate venv
# macOS/Linux:
source venv/bin/activate
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# Windows CMD:
venv\Scripts\activate.bat

# Install dependencies (first time only)
pip install -r requirements.txt

# Copy environment config
cp ../.env .env

# Start the backend
uvicorn main:app --reload --port 8000
```

Backend will be live at: http://localhost:8000
Swagger docs at: http://localhost:8000/api/docs

### Terminal 4 — Run the Frontend

```bash
cd frontend

# Install Node packages (first time only)
npm install

# Start dev server
npm run dev
```

Frontend will be live at: http://localhost:5173

---

## Open the App

Go to: http://localhost:5173

Click "Continue with Demo Account" to instantly log in without registering.
This calls GET /api/v1/auth/demo-token and gives you an admin JWT.

---

## How Frontend Connects to Backend

The Vite dev server proxies all /api/* requests to http://localhost:8000.
This is configured in frontend/vite.config.js:

```js
proxy: {
  '/api': { target: 'http://localhost:8000', changeOrigin: true }
}
```

All API calls in src/services/api.js use /api/v1/... paths.
Authentication uses JWT tokens stored in localStorage with automatic refresh on expiry.

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/v1/auth/demo-token | GET | Get demo admin token |
| /api/v1/auth/login | POST | Login |
| /api/v1/auth/register | POST | Register |
| /api/v1/sensors/readings | GET/POST | List / ingest readings |
| /api/v1/sensors/live/{plant_id} | WS | WebSocket live stream |
| /api/v1/alerts/ | GET | List alerts |
| /api/v1/alerts/{id}/resolve | PATCH | Resolve alert |
| /api/v1/analytics/dashboard | GET | KPI summary |
| /api/v1/analytics/esg | GET | ESG report |
| /api/v1/analytics/compliance | GET | Compliance by plant |
| /api/v1/forecast/ | POST | Run forecast |
| /api/v1/digital-twin/simulate | POST | Run simulation |

---

## Water Quality Parameters & Safe Ranges

| Parameter | Unit | Safe Range |
|-----------|------|-----------|
| pH | — | 6.5 – 8.5 |
| Turbidity | NTU | < 4.0 |
| Dissolved Oxygen | mg/L | > 5.0 |
| Temperature | C | < 30 |
| Conductivity | uS/cm | < 1500 |
| Ammonia | mg/L | < 0.5 |
| Nitrate | mg/L | < 10 |

---

## Troubleshooting

Backend won't start:
  - Make sure MongoDB and Redis are running
  - Ensure venv is activated (you should see (venv) in the terminal prompt)
  - Run: pip install pydantic-settings  if you see ModuleNotFoundError

Frontend can't connect to API:
  - Confirm backend is running on port 8000
  - The Vite proxy only works with npm run dev, not the built version

Windows Redis:
  - Download from: https://github.com/tporadowski/redis/releases
  - Or use WSL2: wsl --install, then sudo apt install redis

---

## Production Build

```bash
# Build frontend static files
cd frontend && npm run build
# Output in frontend/dist/

# Run backend with gunicorn
cd backend
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```
"# waste-water-monitoring" 
"# waste-water-monitoring" 
