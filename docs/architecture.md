# MJ OS - Architecture Overview

## Overview
MJ OS is a modular desktop AI operating system designed around clean separation of concerns:
- **Backend Core**: Python 3.12, FastAPI, Uvicorn, Async WebSockets.
- **Desktop Shell**: PySide6 Qt, QWebEngineView, QSystemTrayIcon.
- **Frontend Layer**: React 18, TypeScript, Vite, TailwindCSS.

## Folder Blueprint & Responsibilities

- `backend/`: Core REST API server, lifecycle handlers (`startup.py`, `shutdown.py`), config loader, logger, and lightweight Pub/Sub event bus (`event_bus.py`).
- `frontend/`: Single Page Application providing a modern dark glassmorphism landing interface and system state monitoring.
- `launcher/`: PySide6 application responsible for auto-launching the FastAPI backend, embedding QWebEngineView, and providing system tray minimize/close capabilities.
- `services/`: Core OS services layer for hardware/software capabilities.
- `modules/`: Modular feature extensions.
- `plugins/`: Extensible plugin registration framework.
- `models/`: Centralized Pydantic models & event schemas.
- `memory/`: Memory subsystem placeholder.
- `docs/`: System documentation & architectural diagrams.
- `assets/`: Icons, logos, and visual branding assets.
- `config/`: Configuration JSON storage.
- `tests/`: Automated unit & integration tests.
- `logs/`: Application log output (`logs/mj.log`).
- `scripts/`: Dev scripts and build helpers.

## Communication Matrix
1. **Desktop Shell -> Backend**: Launched via subprocess in `launcher/main.py`.
2. **Frontend -> Backend REST**: Polls `GET /health` to verify API health (`{"status": "ok", "version": "0.0.1"}`).
3. **Frontend -> Backend WebSocket**: Establishes persistent connection on `ws://127.0.0.1:8000/ws` for event pub/sub.
