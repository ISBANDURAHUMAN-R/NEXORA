## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/NEXORA/actions"><img src="https://github.com/ISBANDURAHUMAN-R/NEXORA/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>   <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">   <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" alt="FastAPI">   <img src="https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white" alt="Next.js 14">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
NEXORA/
├── .github/
│   └── workflows/
├── assets/
│   └── banner.png
├── backend/
│   ├── services/
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   ├── requirements.txt
│   ├── schemas.py
│   └── seed.py
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── next-env.d.ts
│   ├── next.config.mjs
│   ├── package-lock.json
│   ├── package.json
│   ├── postcss.config.mjs
│   ├── tailwind.config.ts
│   └── tsconfig.json
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```
```

❖ Key Features

- Interactive visual skill tree canvas with pan, zoom, and dynamic status indicators.
- Deterministic XP and leveling engine with quadratic leveling curves and difficulty multipliers.
- Session logging module recording study duration, activity notes, and earned experience.
- Rule-based recommendation engine evaluating prerequisite readiness without external AI APIs.
- Analytics dashboard featuring XP growth trajectories and weekly learning distribution charts.

➵ Quick Start



⌘ REST API

*Document endpoints.*

⬢ Technologies Used

- **Backend:** Python 3.10+, FastAPI, Pydantic v2, SQLAlchemy 2.0, SQLite
- **Frontend:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS
- **Visualization & Icons:** Recharts, Lucide React

➴ System Architecture

```mermaid
flowchart TD
    User["User Study Activity\n/<br/>Habit\nCompletion"] --> API["FastAPI\nBackend<br/>(Pydantic\nv2 + SQLite)"]
    API --> XP["Deterministic\nXP<br/>Engine\n(Quadratic)"]
    API --> Graph["Competency Graph\n&<br/>Prerequisite\nValidator"]
    XP --> Level["Level Progression\n&<br/>Streak\nAnalytics"]
    Graph --> Unlocks["Node Unlocking\n&<br/>Propagation"]
    Level --> DB[("SQLAlchemy\n2.0<br/>Persistence")]
    Unlocks --> DB
    DB --> UI["Next.js 14\nRouter<br/>+ Tailwind\nCanvas"]
```

```mermaid
flowchart LR
    Start["Launch Backend\n&<br/>Frontend\nServers"] --> Seed["Initialize\nSQLite<br/>& Seed\nSkill Nodes"]
    Seed --> Log["Log Study\nSession<br/>or Habit\nAction"]
    Log --> Calc["Compute Quadratic\nXP<br/>& Difficulty\nBonus"]
    Calc --> Check["Validate\nNode<br/>Prerequisites\n"]
    Check --> Render["Update Skill\nTree<br/>& Analytics\nCharts"]
```

⟡ Requirements

- Python 3.10 or higher
- Node.js 18 or higher

▲ Installation



※ Developer

**Isbandu Rahuman R.**

## About The Project

NEXORA is a web application that organizes learning activities, habits, and self-development into an interactive RPG-style skill tree. Instead of simple task lists, it structures progression across interconnected competency nodes with prerequisite dependencies and deterministic XP leveling mechanics.

## System Architecture

```mermaid
flowchart TD
    User["User Study Activity /<br/>Habit Completion"] --> API["FastAPI Backend<br/>(Pydantic v2 + SQLite)"]
    API --> XP["Deterministic XP<br/>Engine (Quadratic)"]
    API --> Graph["Competency Graph &<br/>Prerequisite Validator"]
    XP --> Level["Level Progression &<br/>Streak Analytics"]
    Graph --> Unlocks["Node Unlocking &<br/>Propagation"]
    Level --> DB[("SQLAlchemy 2.0<br/>Persistence")]
    Unlocks --> DB
    DB --> UI["Next.js 14 Router<br/>+ Tailwind Canvas"]
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Start["Launch Backend &<br/>Frontend Servers"] --> Seed["Initialize SQLite<br/>& Seed Skill Nodes"]
    Seed --> Log["Log Study Session<br/>or Habit Action"]
    Log --> Calc["Compute Quadratic XP<br/>& Difficulty Bonus"]
    Calc --> Check["Validate Node<br/>Prerequisites"]
    Check --> Render["Update Skill Tree<br/>& Analytics Charts"]
```

## Setup

```bash

## 1. Backend Setup

cd backend
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

## 2. Frontend Setup

cd ../frontend
npm install
```

## Usage

```bash

## 1. Start Backend (From Backend/)

uvicorn main:app --reload --port 8000

## 2. Start Frontend (From Frontend/)

npm run dev
```

Open `http://localhost:3000` in your browser to access the skill tree dashboard.

## Testing

```bash

## Verify Python Backend Syntax Compilation (Matches Ci)

python -m compileall backend

## Lint Frontend

cd frontend
npm run lint
```

## Future Improvements

- Multi-user authentication and cloud database sync.
- Exportable skill tree templates and JSON import/export.
- Customizable XP curves and streak freeze mechanics.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, commit your changes, and open a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

