# Expense – Student Budget Tracker

Expense is a menu-driven command-line application written in Python that helps
students track everyday spending. Instead of relying on memory or scattered
notes, users can log each purchase, see where their money is going, and check
how much of their monthly budget is left.

## Features

- **Add Expense** – record an amount, category and description
- **View Expenses** – list all saved entries with serial numbers
- **Total Spent** – calculate overall spending
- **Category Summary** – see totals grouped by category (e.g. Food, Travel)
- **Monthly Budget Status** – set a budget, view the remaining amount, and get
  a warning if you overspend

## Built With

- Python 3 (standard library only: `json`, `os`)
- Concepts: functions, lists, dictionaries, loops, conditionals, file handling
  and exception handling

## How It Works

Expenses are stored as a list of dictionaries and saved to `expenses.json`, so
your data persists between runs. Invalid input (such as non-numeric amounts) is
handled with `try/except`.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Soozled-Harshit/python_expense_tracker

2. Run the program:
   ```bash
   python ExpenseTracker.py
   ```