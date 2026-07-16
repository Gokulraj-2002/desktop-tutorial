# Real-Time Personal Finance Tracker

A cross-platform personal finance application with real-time updates, built with Python (FastAPI), React, and SQLite.

## Features

✅ **Real-Time Tracking**
- Live expense updates across all connected clients
- Real-time dashboard with spending analytics
- Instant category totals and budget alerts

✅ **Web Interface**
- Modern React dashboard
- Real-time charts and expense list
- Add/edit/delete expenses on-the-fly
- Category management

✅ **CLI Tool**
- Quick expense logging from terminal
- Generate reports directly from CLI
- Works with same backend

✅ **Cross-Platform**
- Runs on Windows, Mac, Linux
- Web browser compatible
- CLI works everywhere Python is installed

## Project Structure

```
finance-tracker/
├── backend/
│   ├── app.py              # FastAPI main app
│   ├── models.py           # Database models
│   ├── database.py         # Database setup
│   ├── routes.py           # API endpoints
│   ├── websocket_manager.py # Real-time connections
│   ├── requirements.txt
│   └── finance.db          # SQLite database (auto-created)
│
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── App.jsx         # Main app
│   │   └── websocket.js    # WebSocket client
│   ├── package.json
│   └── vite.config.js
│
├── cli/
│   ├── cli.py              # CLI commands
│   └── requirements.txt
│
└── README.md
```

## Quick Start

### Backend Setup
```bash
cd backend
pip install -r requirements.txt
python app.py
# Runs on http://localhost:8000
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
# Opens on http://localhost:5173
```

### CLI Usage
```bash
python cli/cli.py add --amount 50 --category food --description "Lunch"
python cli/cli.py list --days 7
python cli/cli.py report --category spending
```

## Real-Time Features

- WebSocket connection for live updates
- Automatic refresh when new expenses added
- Real-time spending calculations
- Live budget alerts

## Next Steps

1. Set up backend first
2. Configure database
3. Start frontend development
4. Connect CLI to backend

Enjoy! 💰
