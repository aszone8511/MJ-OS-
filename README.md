# MJ OS - Foundation Architecture

Production-quality foundation for **MJ OS**—a desktop AI Operating System architecture built using Python 3.12, FastAPI, WebSockets, PySide6 Qt, React 18, TypeScript, Vite, and TailwindCSS.

---

## 🏛️ Project Architecture

```
mj-os/
    backend/        # FastAPI application, lifecycle hooks, Event Bus, Logger, REST/WS routes
    frontend/       # React + TypeScript + Vite + TailwindCSS landing UI & system telemetry
    services/       # Hardware and OS service layer abstractions
    modules/        # System feature modules
    plugins/        # Modular plugin registration architecture
    models/         # Data models and Pydantic event schemas
    memory/         # Memory subsystem placeholder
    docs/           # System documentation and diagrams
    assets/         # Icons, branding SVGs, and visual assets
    config/         # JSON system configuration file (config.json)
    launcher/       # PySide6 Qt desktop application window and System Tray manager
    tests/          # Automated pytest test suite
    logs/           # Centralized log output (logs/mj.log)
    scripts/        # Developer utility and runner scripts
```

---

## ⚡ Quick Start

### 1. Install Dependencies
```bash
# Python Backend & Desktop Shell Dependencies
pip install -r requirements.txt

# Frontend Node Dependencies
cd frontend
npm install
```

### 2. Run Desktop Application
```bash
python launcher/main.py
```
This automatically:
- Launches the FastAPI Uvicorn backend server (`http://127.0.0.1:8000`).
- Opens the PySide6 desktop window embedding the React interface.
- Mounts the System Tray Icon.

---

## 🛰️ API Endpoints

- **Health Check**: `GET /health`
  ```json
  {
    "status": "ok",
    "version": "0.0.1"
  }
  ```
- **WebSocket Event Bus**: `ws://127.0.0.1:8000/ws`

---

## 🧪 Running Automated Tests
```bash
pytest tests/
```
