# 🐛 Bugify — AI Code Intelligence Platform

> **Powered by Groq + Llama 3.3 70B** | Glassmorphic UI | Real-time Code Analysis

Bugify is a full-stack AI-powered code intelligence tool that reviews, rewrites, and deeply analyzes code across multiple programming languages — in seconds.

---

## ✨ Features

### 🔍 Code Review
- AI-powered review detecting **Critical, High, Medium, and Low** severity issues
- Covers **Bugs, Security vulnerabilities, Performance, and Best Practices**
- Toggle between **streaming** (real-time) and **non-streaming** responses
- **Smart review logic** — clean code shows a green ✅ banner with metric shortcuts instead of false positives

### ✍️ Fix & Rewrite
- Full AI-generated rewrite of your code with security and performance improvements
- **Side-by-side diff viewer** (original vs. improved)
- **Improvements list** with concise bullet-point summaries
- **Explanation** of what was changed and why
- Works correctly with all languages including C++ (`<<`, `>>` operators handled safely)

### 🌳 AST Analyzer
- Extracts functions, classes, and imports from your code
- Shows cyclomatic complexity score per function
- Reports docstring presence

### 🤢 Code Smells Detector
- Identifies 13+ categories of smells: Long Method, Magic Numbers, God Class, Dead Code, Hardcoded Secrets, and more
- Refactoring priority: Low → Medium → High → Immediate

### ⏱️ Time & Space Complexity
- Big-O notation analysis (time + space)
- Interactive **Scalability Graph** visualizing O(1) through O(n²) curves
- Quadratic curves highlighted in red for quick identification

### 🔄 Cyclomatic Complexity
- Per-function complexity scores
- Max nesting depth, parameter count, defect density estimate
- Risk rating: Low / Medium / High / Critical

### 💀 Dead Code Finder
- Detects unused variables, functions, and imports
- Grouped by type with line numbers and fix suggestions

### 🏷️ Type Coverage
- Checks parameter and return type annotations
- Grade: A–F with coverage percentage
- Lists missing annotations per function

### 📄 Doc Coverage
- Checks for docstrings on all functions and classes
- Quality rating: None / Minimal / Basic / Good
- Suggests missing documentation with specific guidance

### 🤖 Code Generator (Chat to Code)
- Chat interface to generate code in any language
- Isolated panel — doesn't appear on other pages

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, Vanilla CSS (Glassmorphic), JavaScript |
| **Styling** | Custom CSS with animations, gradients, dark theme |
| **Charts** | Chart.js |
| **Syntax Highlighting** | highlight.js |
| **Markdown Rendering** | marked.js |
| **Backend** | Python, FastAPI, Uvicorn |
| **AI Model** | Groq API — `llama-3.3-70b-versatile` |
| **Database** | SQLite (sessions & reviews) |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- A [Groq API Key](https://console.groq.com/)

### 1. Clone the repository
```bash
git clone https://github.com/vijayvittalraorompally-byte/bug.git
cd bug
```

### 2. Set up the backend
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables
Create a `.env` file inside the `backend/` folder:
```env
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Start the server
```bash
uvicorn main:app --port 8000 --reload
```

### 5. Open the app
Visit **[http://127.0.0.1:8000](http://127.0.0.1:8000)** in your browser.

**Default credentials:**
```
Email:    test@example.com
Password: test123
```

---

## 📁 Project Structure

```
bug/
├── backend/
│   ├── main.py           # FastAPI app — all API endpoints
│   ├── requirements.txt  # Python dependencies
│   └── bugify.db         # SQLite database
├── frontend/
│   ├── index.html        # Main application UI
│   ├── login.html        # Login / Sign Up page
│   └── app.js            # All client-side logic
├── .gitignore
└── README.md
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/login` | Authenticate user |
| `POST` | `/api/review` | Non-streaming code review |
| `POST` | `/api/review/stream` | Streaming code review (SSE) |
| `POST` | `/api/rewrite` | Fix & rewrite code |
| `POST` | `/api/generate` | Code generator (chat) |
| `POST` | `/api/ast-analyze` | AST structure analysis |
| `POST` | `/api/code-smells` | Code smell detection |
| `POST` | `/api/complexity` | Cyclomatic complexity |
| `POST` | `/api/time-complexity` | Big-O time & space analysis |
| `POST` | `/api/dead-code` | Dead code detection |
| `POST` | `/api/type-coverage` | Type annotation coverage |
| `POST` | `/api/doc-coverage` | Documentation coverage |
| `POST` | `/api/detect-language` | Auto-detect programming language |
| `POST` | `/api/logout` | Sign out |

---

## 🌐 Supported Languages

Python · JavaScript · TypeScript · Java · C · C++ · Go · Rust · and more

---

## 📸 Screenshots

| Code Review | Fix & Rewrite | Time Complexity |
|---|---|---|
| AI detects critical issues | Side-by-side diff viewer | O(n²) scalability graph |

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | ✅ Yes | Your Groq API key for LLM access |

> ⚠️ **Never commit your `.env` file.** It is excluded by `.gitignore` by default.

---

## 📄 License

MIT License — feel free to use, modify, and distribute.

---

<div align="center">
  Made with ❤️ · Powered by <strong>Groq + Llama 3.3 70B</strong>
</div>
