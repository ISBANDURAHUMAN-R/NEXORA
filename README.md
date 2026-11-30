# ◈ NEXORA — Skill Tree & Personal Growth Engine

<p align="center">
  <img src="assets/banner.png" alt="NEXORA Banner" width="100%">
</p>

<p align="center">
  An RPG-inspired personal growth platform that transforms learning activities, habits, and skill development into an interactive progression system.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-14-black?logo=next.js" alt="Next.js">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite" alt="SQLite">
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/NEXORA/actions">
    <img src="https://github.com/ISBANDURAHUMAN-R/NEXORA/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
</p>

---

## ✴︎ About

NEXORA is a web application that organizes learning activities, habits, and self-development into an interactive RPG-style skill tree.

Instead of simple task lists, it structures progression across interconnected competency nodes with prerequisite dependencies and deterministic XP leveling mechanics.

## ❖ Key Features

- **Interactive Skill Tree:** Visual skill tree canvas with pan, zoom, and dynamic status indicators.
- **Deterministic XP Engine:** Calculates experience and levels using quadratic leveling curves and difficulty multipliers.
- **Learning Session Logging:** Records study duration, activity notes, and earned experience.
- **Prerequisite Validation:** Rule-based recommendation engine evaluates skill readiness without external AI APIs.
- **Node Unlocking:** Manages competency progression through prerequisite dependencies.
- **Learning Analytics:** Dashboard featuring XP growth trajectories and weekly learning distribution charts.
- **Streak Tracking:** Tracks progression consistency and learning activity.

## ➴ System Architecture

```mermaid
flowchart TD
    A["User Study Activity / Habit Completion"]

    subgraph BACKEND["Backend - FastAPI"]
        B["FastAPI Backend"]
        C["Deterministic XP Engine"]
        D["Competency Graph & Prerequisite Validator"]
        E["Level Progression & Streak Analytics"]
        F["Node Unlocking & Propagation"]

        B --> C
        B --> D
        C --> E
        D --> F
    end

    subgraph STORAGE["Persistence Layer"]
        G["SQLAlchemy 2.0"]
        H[("SQLite Database")]
        G --> H
    end

    subgraph FRONTEND["Frontend - Next.js 14"]
        I["React 18 & TypeScript"]
        J["Interactive Skill Tree Canvas"]
        K["Analytics Dashboard"]
        L["Tailwind CSS Interface"]

        I --> J
        I --> K
        I --> L
    end

    A --> B
    E --> G
    F --> G
    H --> I
```

## ➵ Quick Start

Launch the backend and frontend in separate terminals.

### 1. Start the Backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Install dependencies and start the server:

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 2. Start the Frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

### 3. Access the Application

Open the frontend development server in your browser:

`http://localhost:3000`

## ⬢ Technologies Used

**Backend**
- Python 3.10+
- FastAPI
- Pydantic v2
- SQLAlchemy 2.0
- SQLite

**Frontend**
- Next.js 14 (App Router)
- React 18
- TypeScript
- Tailwind CSS
- Recharts
- Lucide React

## ⟡ Requirements

- Python 3.10 or higher
- Node.js 18 or higher
- npm
- pip

## ▲ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ISBANDURAHUMAN-R/NEXORA.git
```

### 2. Navigate to the Project

```bash
cd NEXORA
```

### 3. Configure the Backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

### 4. Configure the Frontend

Open another terminal from the project root:

```bash
cd frontend
npm install
```

### 5. Run the Development Servers

**Terminal 1 — Backend**

From the backend directory:

```bash
uvicorn main:app --reload --port 8000
```

**Terminal 2 — Frontend**

From the frontend directory:

```bash
npm run dev
```

### 6. Open NEXORA

Visit:

`http://localhost:3000`

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

NEXORA is an independently developed personal growth engine that transforms learning and habit building into a structured RPG-style progression experience.
