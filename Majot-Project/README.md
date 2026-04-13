# KiranaIQ - Hyperlocal Vendor Intelligence Platform

KiranaIQ is an AI-powered smart application designed to help Indian Kirana store owners manage their inventory, predict demand, set dynamic pricing, and negotiate with suppliers using conversational AI.

This repository contains both the **Frontend** (React + Vite) and **Backend** (FastAPI + PostgreSQL).

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed on your machine:
- **Node.js** (v18 or higher)
- **Python** (v3.10 or higher)
- **Git**

---

## 🚀 Setting Up the Backend

The backend is built with FastAPI, uses Supabase (PostgreSQL) for the database, and integrates Groq for the LLM agents.

### 1. Navigate to the backend directory
```bash
cd backend
```

### 2. Set up a Python Virtual Environment
**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```
**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Inside the `backend/` folder, create a file named `.env` and add your API keys and database URLs:

```env
GROQ_API_KEY=your_groq_api_key_here

# PostgreSQL connection strings (e.g., from Supabase)
DATABASE_URL=postgresql+asyncpg://user:password@host:port/dbname
SYNC_DATABASE_URL=postgresql+psycopg2://user:password@host:port/dbname
```

> **Note:** Get a free Groq API key from [Groq Console](https://console.groq.com/). For the database, you can use a free [Supabase](https://supabase.com/) Postgres instance.

### 5. Initialize the Database (Alembic)
Run the migration script to set up all tables in your database:
```bash
alembic upgrade head
```

### 6. (Optional) Seed the Database
To populate your local DB with sample data, you can run the provided seed scripts:
```bash
python seed_inventory.py
python seed_suppliers.py
```

### 7. Run the Backend Server
```bash
uvicorn app.main:app --reload --port 8000
```
Your backend will be running at `http://127.0.0.1:8000`. You can visit `http://127.0.0.1:8000/docs` to see the interactive API documentation.

---

## 💻 Setting Up the Frontend

The frontend is a modern React application powered by Vite, TailwindCSS, and Shadcn UI.

### 1. Navigate to the frontend directory
Open a **new terminal** window and navigate to the frontend folder:
```bash
cd frontend
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start the Development Server
```bash
npm run dev
```

The frontend will start on your local host (usually `http://localhost:5173`). Open this link in your browser to start using KiranaIQ!

---

## 🧠 Key Features 

- **Master Assistant:** Natural language chat interface connecting all agents.
- **Inventory Agent:** Smart stock tracking and low-stock alerts.
- **Forecast Agent:** Demand predictions based on recent sales and upcoming festivals/events.
- **Pricing Agent:** AI-recommended dynamic pricing based on stock levels and demand.
- **Supplier Agent:** Supplier discovery and automated negotiation message drafting.
- **Proactive Alerts:** Background tasks that push low-stock and expiry warnings.

---

## 🏗️ Tech Stack

**Frontend:** React 18, Vite, TailwindCSS, Zustand (State Management), Framer Motion, Recharts, Shadcn UI  
**Backend:** FastAPI, SQLAlchemy 2.0 (Async), asyncpg, Postgres (Supabase), Alembic (Migrations)  
**AI Integrations:** Groq (Llama-3.3-70b-versatile)
