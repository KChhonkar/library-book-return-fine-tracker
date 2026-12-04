# Library Book Return & Fine Tracker

A menu-driven Python project for recording library loans, calculating due dates and late-return fines, enforcing borrowing rules, and generating library reports. The project was developed collaboratively for the Computational Thinking and Programming course (2026CSAE100) at Bennett University.

## Project team

| Team member | Project role |
|---|---|
| Keshav Chhonkar (Team Leader) | Data and menu lead; CSV handling, input helpers, lookups, integration |
| Lakshya Sharma | Rules and algorithm lead; due dates, fine slabs, reliability scoring, borrowing checks |
| Harshit Jain | Transactions lead; catalogue, members, issue/return, fine payment |
| Devang Rajkumar Pandit | Reports and analysis lead; overdue/fine reports, popularity ranking, summary report |

## Features

- Add books, register members, view the catalogue, and search by title, author, or category
- Issue and return books while updating available-copy counts
- Calculate due dates: 14 days for Students and 30 days for Faculty
- Calculate progressive late fines: Rs. 2/day for days 1–7, Rs. 5/day for days 8–14, and Rs. 10/day from day 15, capped at Rs. 500 per loan
- Enforce borrowing limits: 3 books for Students and 5 for Faculty
- Block borrowing when a member has an overdue book or unpaid fines of Rs. 200 or more
- Track a member reliability score from 0 to 100, with Good, Warning, and Poor standings
- Record fine payments; view overdue books, member status, fine totals by category, and most borrowed books
- Generate `library_report.txt` with library totals, member ranking, and popular books
- Validate interactive inputs and handle expected file and input errors

## Requirements

- Python 3.8 or newer
- No third-party packages; the program uses the Python standard library

## Run the program

Keep `library_tracker.py`, `books.csv`, `members.csv`, and `transactions.csv` in the same folder. From that folder, run:

```bash
python3 library_tracker.py
```

Choose an option from the menu. At date prompts, press Enter to use today's date or enter a date as `DD-MM-YYYY`.

If a CSV data file is missing, the program creates it with a header row. The included CSV files are sample data (10 books, 6 members, and 10 transactions). Back them up before using the program with real records.

## Data files

| File | Purpose |
|---|---|
| `books.csv` | Book catalogue and total/available copy counts |
| `members.csv` | Member IDs, names, and member types |
| `transactions.csv` | Issue/return dates, fine amounts, payment state, and transaction status |
| `library_report.txt` | Generated summary report (created when requested) |

Dates are stored in CSV files as `YYYY-MM-DD` and displayed as `DD-MM-YYYY`.

## Fine calculation example

A book returned 10 days late incurs Rs. 29: `7 × Rs. 2 + 3 × Rs. 5`. At 60 or more days late, the Rs. 500 cap applies.

## Testing

The project report records 27 test cases run against the sample data, including fine slab boundaries, due-date calculations, loan restrictions, invalid inputs, reporting, and the fine cap. The report states that all 27 passed.

## Project structure

```text
library-tracker/
├── library_tracker.py
├── books.csv
├── members.csv
├── transactions.csv
└── README.md
```

## Upload to GitHub

Create an empty repository on GitHub. In a terminal opened in the project folder, run:

```bash
git init
git add library_tracker.py books.csv members.csv transactions.csv README.md
git commit -m "Add library book return and fine tracker"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with the one GitHub provides for your repository. Complete GitHub's sign-in prompt if asked.

## Scope and future improvements

This is a local, single-user console program. It stores records in CSV files and has no database, network service, or graphical interface. The project report identifies possible future improvements such as stronger CSV data checks, loan renewals and part-payments, SQLite storage, due-date reminders, charts, and a graphical or web interface.
