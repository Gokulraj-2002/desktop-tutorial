# Setup Guide - Personal Finance Tracker

## 🎯 Overview

This is a **real-time personal finance tracker** with three interfaces:
- **Web Dashboard** (React) - Beautiful real-time UI
- **Python Backend** (FastAPI) - RESTful API + WebSocket
- **CLI Tool** - Quick command-line access

All three share the **same SQLite database**, so data stays in sync.

---

## ⚙️ Prerequisites

You'll need:
- **Python 3.8+** (backend & CLI)
- **Node.js 16+** (frontend)
- **npm** or **yarn** (frontend)

Check your versions:
```bash
python --version
node --version
npm --version
```

---

## 🚀 Quick Start (All 3 Components)

### Step 1: Backend Setup (Terminal 1)

```bash
cd backend
pip install -r requirements.txt
python app.py
```

✅ **Backend runs on:** `http://localhost:8000`
✅ **API Docs:** `http://localhost:8000/docs`

You should see:
```
✅ Database initialized successfully!
INFO:     Uvicorn running on http://0.0.0.0:8000
```

### Step 2: Frontend Setup (Terminal 2)

```bash
cd frontend
npm install
npm run dev
```

✅ **Frontend runs on:** `http://localhost:5173`

### Step 3: Use the CLI (Terminal 3, optional)

```bash
cd cli
pip install -r requirements.txt

# Add an expense
python cli.py add --amount 25.50 --category "Food & Dining" --description "Lunch"

# List recent expenses
python cli.py list --days 7

# View report
python cli.py report
```

---

## 📊 Real-Time Features

**WebSocket Connection:**
- Web dashboard auto-updates when expenses are added from CLI or another browser
- All three interfaces (web, CLI, mobile browser) stay synchronized
- Live expense notifications

**Try this:**
1. Open web app in two browser windows
2. Add expense in one window
3. Watch it appear instantly in the other
4. Use CLI to add an expense and see it update everywhere

---

## 🎮 Usage Examples

### Web Dashboard
1. Go to `http://localhost:5173`
2. Click **"Add Expense"** tab
3. Enter amount, category, description
4. Click "Add Expense"
5. Watch real-time updates in Dashboard tab

### CLI Commands

```bash
# Add expense
python cli.py add --amount 50 --category "Transportation" --description "Gas"

# List expenses from last 7 days
python cli.py list --days 7

# List specific category
python cli.py list --category "Food & Dining"

# View spending report (30 days)
python cli.py report

# View report for specific category
python cli.py report --category "Entertainment"

# List all categories
python cli.py categories

# Create custom category
python cli.py create-category --name "Subscriptions" --budget 50

# Check API health
python cli.py health
```

---

## 📱 API Endpoints

### Expenses
```
GET    /api/expenses?days=30&category_id=xxx
POST   /api/expenses
DELETE /api/expenses/{id}
```

### Categories
```
GET    /api/categories
POST   /api/categories
DELETE /api/categories/{id}
```

### Statistics
```
GET    /api/stats?days=30
```

### WebSocket
```
WS     /ws
```

**Full docs:** `http://localhost:8000/docs`

---

## 🗄️ Database Schema

**SQLite file:** `backend/finance.db` (auto-created)

### Tables
- **categories** - Expense categories with colors & budgets
- **expenses** - Individual expense transactions
- **budgets** - Monthly budget limits

Default categories included:
- Food & Dining
- Transportation
- Entertainment
- Shopping
- Bills & Utilities
- Healthcare
- Education
- Other

---

## 🔧 Configuration

### Change Database
Edit `backend/database.py`:
```python
DATABASE_URL = "sqlite:///./finance.db"  # SQLite (default)
# or
DATABASE_URL = "postgresql://user:password@localhost/finance"  # PostgreSQL
```

### Change Backend Port
Edit `backend/app.py`:
```python
uvicorn.run(app, host="0.0.0.0", port=8000)  # Change port here
```

### Change Frontend Port
Edit `frontend/vite.config.js`:
```javascript
server: {
  port: 5173,  // Change port here
}
```

### API Base URL
Update in `frontend/src/App.jsx`:
```javascript
// Change axios base URL if API is on different host
axios.defaults.baseURL = 'http://your-api-host:8000';
```

---

## 🐛 Troubleshooting

### "Cannot connect to API" error in CLI
**Problem:** Backend not running
**Solution:** Start backend in terminal 1
```bash
cd backend
python app.py
```

### WebSocket disconnects
**Problem:** Browser losing connection
**Solution:** Auto-reconnect is built-in (max 5 attempts), check browser console

### Database error
**Problem:** `finance.db` is locked or corrupted
**Solution:** Delete and recreate
```bash
rm backend/finance.db
# Restart backend - it will auto-create
```

### Port already in use
**Problem:** Another app using port 8000 or 5173
**Solution:** Check what's running
```bash
# On Mac/Linux
lsof -i :8000

# On Windows
netstat -ano | findstr :8000
```

---

## 📦 Project Structure

```
finance-tracker/
├── backend/
│   ├── app.py                 # Main FastAPI app
│   ├── models.py              # Database models
│   ├── database.py            # DB connection
│   ├── websocket_manager.py   # Real-time manager
│   ├── requirements.txt
│   └── finance.db             # SQLite (auto-created)
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx            # Main React component
│   │   ├── App.css            # Styling
│   │   ├── main.jsx           # Entry point
│   │   ├── websocket.js       # WS client
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── cli/
│   ├── cli.py                 # CLI commands
│   └── requirements.txt
│
├── README.md
└── SETUP.md (this file)
```

---

## 🚀 Deployment

### Deploy Backend
```bash
# Using Heroku
heroku login
heroku create your-app-name
git push heroku main

# Using Docker
docker build -t finance-tracker .
docker run -p 8000:8000 finance-tracker
```

### Deploy Frontend
```bash
# Build production bundle
npm run build

# Deploy to Vercel, Netlify, etc.
vercel deploy
```

---

## 📚 Next Steps

1. **Customize categories** - Add your own spending categories
2. **Set budgets** - Add monthly limits per category
3. **Export reports** - Add CSV/PDF export functionality
4. **Mobile app** - Wrap with React Native or Flutter
5. **Cloud sync** - Connect to cloud storage
6. **Authentication** - Add user accounts & login

---

## 💡 Tips & Tricks

**Faster CLI usage:**
```bash
# Create alias
alias tracker="python ~/finance-tracker/cli/cli.py"

# Now use: tracker add --amount 10 --category "Food & Dining"
```

**Bulk import:**
```bash
# Create script to import from CSV
# See cli.py for requests pattern
```

**Dashboard widget:**
```bash
# Pin web app as PWA to home screen (Chrome/Android)
```

---

## 📄 License

Open source - feel free to modify and use!

---

## ❓ Questions?

Check the API docs: `http://localhost:8000/docs`
