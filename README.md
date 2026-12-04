# Personal Finance Tracker – Phase 2

MIT103 Building Blocks of Coding, Assessment 3 (Trimester 3, 2026) – Niraj Baral

A menu-driven Python program that records income and expenses, stores them in CSV, and protects them with Admin/Viewer login. Phase 2 of my Assessment 2 tracker.

## Features

| Area | What it does |
|---|---|
| Core (Stage A) | `Transaction` class with ID; add, display, search (by ID or category) and delete by ID; repeated menu |
| CSV (B1) | Loads the supplied sample with `csv.DictReader`; saves every change to a separate `my_transactions.csv` with `csv.DictWriter` |
| Login (B2) | Fictional `admin` and `viewer` accounts. Viewer can only display/search; role checks run **inside** add/delete, so direct calls are denied too |
| Errors (B3) | Invalid amounts, menu choices, IDs and dates are re-prompted; missing files and malformed CSV rows are reported, not crashed on |
| Dictionaries (C1) | `{transaction_id: Transaction}` index for ID lookup; `{category: total}` for category totals |
| Passwords (C2) | Random 16-byte salt + `hashlib.pbkdf2_hmac` (SHA-256, 200,000 iterations), checked with `hmac.compare_digest` |
| Enhancement 1: Edit | Admin can edit a record's date, category, description or amount (menu option 6). Values are validated; the ID cannot change; Viewer is denied inside `edit_transaction()` |
| Enhancement 2: Audit log | Logins, adds, edits, deletes and **denied** attempts are appended to `audit_log.csv` (timestamp, user, action, ID, result). No passwords are logged; only Admin can view it (menu option 7) |

## Repository layout

```
MIT103_A3_Finance_Tracker.ipynb   the program, with saved evidence outputs
data/MIT103_A3_Revised_T3_2026_Sample_Transactions.csv   supplied synthetic sample (read-only)
.gitignore                        keeps accounts and generated CSVs out of Git
```

## Running it in Google Colab

1. Open the notebook in Colab (*File → Open notebook → GitHub*, or upload it).
2. Copy the sample CSV into `My Drive/MIT103_A3/` (recommended) or upload it to the Colab Files panel.
3. *Runtime → Run all*. With `USE_GOOGLE_DRIVE = True` Colab asks to mount Drive.
4. The final cell runs `main()`. On the first run it asks you to choose passwords for the two fictional accounts; they are typed hidden with `getpass` and only salted verifiers are written to `accounts.json`.
5. Log in as `admin` or `viewer` and use the menu.

Running locally works too (`jupyter notebook`): the program uses the current folder and finds the sample in `data/`.

## Restoring data after a fresh session

All changes are saved to `my_transactions.csv` straight after each successful add or delete. When the notebook starts, `prepare_working_file()` restores that file if it exists, and only copies the sample on the very first run.

* **With Google Drive:** the file lives in `My Drive/MIT103_A3/`, so after *Runtime → Restart session* (or a new day) just run all cells again – the output shows `Restoring saved data from my_transactions.csv`.
* **Without Drive:** download `my_transactions.csv` before closing Colab and upload it again next time.

## Security notes

* No plaintext passwords are stored or committed. `accounts.json`, the working CSV, `audit_log.csv` and evidence files are in `.gitignore`.
* All transaction data is synthetic. Do not use real financial records or real passwords with this demo.
* This is a classroom demo: the CSV files are not encrypted, and anyone with access to the files can read or change the transactions and the audit log.

## Development history

Developed in stages (see commit history): starter files → Stage A core operations → CSV persistence → login and password hashing → `feature/category-totals` branch (dictionary improvements) merged into `main` → evidence and documentation → `feature/edit-transaction` (pull request #1) → `feature/audit-log` (pull request #2).

AI assistance (Claude) was used during development and is declared in the report.
