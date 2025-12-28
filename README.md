# ☕ Café Order Management System

A digital ordering system for a café that manages the complete flow from customer order placement to barista fulfillment.

## 📋 Overview

This project implements a café management system with two primary user flows:
- **Customer Flow** - For placing and tracking orders
- **Barista Flow** - For managing and fulfilling orders

## 🍽️ Customer Flow (The "Hungry" User)

### Journey Steps:
1. **Browse Menu** → View available items (coffee, pastries, etc.)
2. **Customize Order** → Select size, milk type, extras
3. **Add to Cart** → Review selections before checkout
4. **Checkout** → Confirm order and receive order number
5. **Track Order** → Monitor status from "Preparing" to "Ready"

### Key Features:
- Visual menu with categories
- Real-time order status updates
- Order history

## 👨‍🍳 Barista Flow (The "Busy" User)

### Journey Steps:
1. **View Incoming Orders** → See new orders as they arrive
2. **Start Preparing** → Mark order as "In Progress"
3. **Complete Order** → Mark as "Ready for Pickup"
4. **Hand Off** → Confirm customer pickup

### Key Features:
- Priority queue management
- Quick status updates
- Order notes visibility

## 🔄 Order State Transitions

| Action | From State | To State | Triggered By |
|--------|------------|----------|--------------|
| Start Order | - | PENDING | Customer |
| Cancel | PENDING | CANCELLED | Customer |
| Finish Drink | PREPARING | READY | Barista |
| Pickup | READY | COMPLETED | Barista/User |



## ⚠️ Edge Cases Handled

### Order Cancellation
- Customer can cancel before preparation starts
- Barista can cancel at any stage with reason

### Item Unavailability
- Real-time menu updates
- Alternative suggestions
- Automatic refunds for unavailable items

## 🛠️ Tech Stack

- **FastAPI** - Web framework for building Python APIs
- **Uvicorn** - ASGI web server to run FastAPI
- **SQLAlchemy** - ORM (translates Python objects ↔ database tables)
- **SQLite** - Simple file-based database (no setup needed!)
- **Pydantic** - Data validation

### How SQLAlchemy Works

```
Your Python Code  ←→  SQLAlchemy  ←→  SQLite Database
     (models.py)         (ORM)          (cafe.db file)
```

SQLAlchemy lets you write Python instead of raw SQL:
```python
# Instead of: "INSERT INTO orders (customer, status) VALUES ('Ella', 'PENDING')"
order = Order(customer="Ella", status="PENDING")
db.add(order)
```

## 📁 Project Structure (Simplified)

```
cozy-cafe/
│
├── app/                        # 📂 SOURCE CODE
│   ├── __init__.py
│   ├── main.py                 # 🏁 Entry Point + ALL ROUTES
│   │                           #    ├── /health
│   │                           #    ├── /orders/*
│   │                           #    ├── /menu/*
│   │                           #    └── /auth/*
│   │                           #    + Auto-seeds menu on startup (we're not using docker so theres no DB persitence)!
│   │
│   ├── database.py             # 🔌 SQLite Connection
│   ├── models.py               # 🗄 SQLAlchemy Models (Order, MenuItem tables)
│   └── schemas.py              # 🛡 Pydantic Validation
│
├── cafe.db                     #  SQLite database (auto-created)
├── requirements.txt            #  Python dependencies
└── .gitignore                  # 🙈 Ignore cafe.db, __pycache__, etc.
```

### What Got Simplified

| Removed | Why |
|---------|-----|
| `routers/` folder | All routes consolidated into `main.py` |
| `crud.py` | DB operations inline with routes |
| `alembic/` | No migrations - just recreate DB during dev |
| `docker-compose.yml` | SQLite needs no container |
| `.env` | No database passwords needed |

### Menu Auto-Seeding

The menu automatically populates on startup if empty:

```python
# In main.py
@app.on_event("startup")
def startup():
    db = SessionLocal()
    if db.query(MenuItem).count() == 0:
        seed_menu(db)  # Populates menu items!
    db.close()
```

This means:
- ✅ Menu auto-repopulates on next startup
- ✅ Order history gets wiped (that's fine for a demo!)

## 🚀 Getting Started

### 1. Install Dependencies

Create a `requirements.txt` with:

```
fastapi
uvicorn
sqlalchemy
pydantic
```

Then install:

```bash
pip install -r requirements.txt
```

### 2. Create .gitignore

```bash
touch .gitignore
```

Add the following to `.gitignore`:

```
# Python
__pycache__/
*.py[cod]

# Virtual environments
venv/

# Database
cafe.db

# IDEs
.vscode/
.idea/

# OS files
.DS_Store
```

### 3. Test FastAPI

Create `app/main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}
```

Run the server:

```bash
uvicorn app.main:app --reload
```

Test in browser: http://127.0.0.1:8000/health

You should see: `{"status": "ok"}` ✅

### How It Works

- **FastAPI** is a web framework that listens for HTTP requests and sends back JSON responses
- **Uvicorn** is the web server that runs our FastAPI app (FastAPI is the framework, Uvicorn is the server)
- When you visit `/health`, Uvicorn receives the HTTP request and forwards it to FastAPI
- The `health()` function runs and FastAPI converts the Python dict to JSON

## 👥 Authors

- Oumayma
- Ella

---

*Winter Project ☕*
