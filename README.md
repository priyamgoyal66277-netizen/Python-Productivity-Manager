# Python Productivity Management System

**Student Name:** Priyam  
**Roll Number:** 2601420028  
**Program:** B.Tech CSE (Data Science), K.R. Mangalam University  

## Project Overview
A unified command-line task and productivity tracking application built in Python. It manages daily tasks in persistent CSV storage (`tasks_data.csv`), performs productivity analytics using `pandas`, generates visual charts with `matplotlib`, handles invalid/boundary inputs safely, and includes automated unit tests.

## 5-Phase Implementation Breakdown
- **Phase 1 — Task Management Design & Planning:** Defined task fields (`task_id`, `title`, `category`, `priority`, `status`, `hours_spent`, `date`), priority and completion rules, CSV schema, and CLI workflow.
- **Phase 2 — Task Implementation & File Storage (`task_manager.py`):** Implemented add, view, update, delete, and search operations with CSV persistence and input validation.
- **Phase 3 — Productivity Analysis & Visualization (`analytics.py`):** Computed completion rate, hours invested per category, and priority distribution using Pandas, and exported visual charts (`productivity_trends.png`).
- **Phase 4 — Testing & Exception Handling (`main.py`, `test_app.py`):** Added defensive error handling, empty/invalid input checks, and `unittest` cases covering valid, invalid, and boundary scenarios.
- **Phase 5 — Final Report & Demonstration:** Documented execution steps, sample data records, analytics outputs, and repository structure.

## Repository Structure
- `main.py` — CLI entry point and menu loop with exception handling
- `task_manager.py` — Task CRUD operations and CSV storage logic
- `analytics.py` — Pandas data analysis and Matplotlib chart generator
- `tasks_data.csv` — Task dataset (CSV storage)
- `test_app.py` — Unit tests for valid, invalid, and boundary cases
- `requirements.txt` — Python dependencies (`pandas`, `matplotlib`)
- `README.md` — Project documentation and phase summary

## How to Run
```bash
pip install -r requirements.txt
python main.py
