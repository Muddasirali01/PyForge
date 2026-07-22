# 🐍 PyForge — Python Compiler

A full-stack Python compiler with a sleek dark IDE interface.

## Features
- ✅ Run any Python code in real-time
- 📊 Matplotlib plot rendering
- 📚 11+ pre-loaded code snippets
- ⌨️ Smart editor (tab, Ctrl+Enter, Ctrl+/ comment)
- 🧩 All major Python libraries pre-imported
- ⏱️ 30-second timeout protection
- 🔴 Syntax error checking before execution

## Libraries Available
numpy, pandas, matplotlib, scipy, sympy, PIL (Pillow), requests, math, random, datetime, re, json, csv, os, sys, collections, itertools, functools, statistics, dataclasses, enum, typing, and ALL Python standard library modules.

## Setup & Run

### 1. Install dependencies
```bash
pip install flask flask-cors numpy pandas matplotlib scipy sympy Pillow requests
```

### 2. Start the backend
```bash
cd backend
python server.py
```

### 3. Open the frontend
Open `frontend/index.html` in your browser.

Or just run:
```bash
bash start.sh
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/run` | Execute Python code |
| GET | `/libraries` | List available libraries |
| GET | `/health` | Backend health check |

## Keyboard Shortcuts
| Key | Action |
|-----|--------|
| `Ctrl + Enter` | Run code |
| `Tab` | Insert 4 spaces |
| `Ctrl + /` | Toggle comment |
