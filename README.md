# Human vs. AI Code Analyzer

A Flask web application that compares human-written and AI-generated Python
programs. Both programs receive the same input, and the application compares
their output, execution time, errors, and cyclomatic complexity.

The application does not detect whether code was written by AI. The user labels
the two samples before comparing them.

## Features

- Account registration with hashed passwords
- Login and logout using Flask sessions
- Separate human and AI code inputs
- Python syntax validation and a three-second execution limit
- Up to three test cases with individual passed and failed results
- Execution-time and complexity measurements
- Side-by-side results
- PostgreSQL storage for users, code samples, and analysis results
- Private comparison history for each user

## Technology

- Python and Flask
- Flask-SQLAlchemy
- PostgreSQL
- HTML and CSS
- Pytest

## Run the project

1. From the project folder, create a Python virtual environment and install the
   dependencies.

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

   In Windows PowerShell, use `py -m venv .venv` to create the environment and
   `.\.venv\Scripts\Activate.ps1` to activate it.

2. Install and start PostgreSQL. If you installed PostgreSQL 15 with Homebrew
   on macOS, start it and add its tools to your current shell.

   ```bash
   brew services run postgresql@15
   export PATH="$(brew --prefix postgresql@15)/bin:$PATH"
   ```

3. Generate a password for the app's database role.

   ```bash
   python -c "import secrets; print(secrets.token_hex(24))"
   ```

   Open `psql` as your local PostgreSQL administrator. For Homebrew, try
   `psql -d postgres`, which uses your macOS username. On Linux installations
   that use the system `postgres` account, use `sudo -u postgres psql -d postgres`.
   If your installer created a password-protected `postgres` administrator, use
   `psql -h 127.0.0.1 -U postgres -d postgres`.

   In the `psql` prompt, run the following commands. Enter the generated
   password twice when `\password` prompts you. If this project is already set
   up on your machine, reuse its database, role, and password.

   ```sql
   CREATE ROLE code_analyzer_app LOGIN;
   \password code_analyzer_app
   CREATE DATABASE code_analyzer OWNER code_analyzer_app;
   \q
   ```

4. Copy `.env.example` to `.env` in the project folder. Replace
   `REPLACE_WITH_DATABASE_PASSWORD` in `DATABASE_URL` with the password you
   set for `code_analyzer_app`. If your PostgreSQL server uses a different
   port, update `5432` in the URL. Keep your local `.env` private.

   To keep sessions across restarts, generate a separate secret with
   `python -c "import secrets; print(secrets.token_hex(32))"` and set
   `SECRET_KEY` in `.env`.

5. Start Flask from the project folder.

   ```bash
   python -m flask --app app run --port 5050
   ```

   Flask creates the database tables at startup. Open
   [the registration page](http://127.0.0.1:5050/register) and create a local
   account.

If Flask reports that the `postgres` role does not exist, check that `.env`
uses `code_analyzer_app` in `DATABASE_URL`. In `psql -d postgres`, `postgres`
is the database name.

## How to compare programs

Both programs should be complete Python scripts that read from standard input
with `input()` and print their answer with `print()`. For example:

```python
number = int(input())
print(number * 2)
```

For this program, a test input of `4` and expected output of `8` will pass.
Line endings are normalized, and whitespace at the beginning and end of the
output is ignored.

The first test case is required. Two more cases can be added to check edge cases,
such as zero, negative values, or larger inputs. The results page shows every
case separately and totals the number passed and failed.
The verdict goes to the solution that passes more cases. When both pass every
case, lower complexity breaks the tie. Reported execution times include Python
startup and are shown for reference.

## Requirements traceability

| Requirement | Implementation | Automated check |
| --- | --- | --- |
| Create an account | `/register` and `User` model | Registration tests |
| Log in and log out | `/login`, `/logout`, and Flask session | Authentication tests |
| Enter human code | Human code field on `/compare` | Comparison form test |
| Enter AI code | AI code field on `/compare` | Comparison form test |
| Submit both samples | Comparison form POST request | Comparison route test |
| Run test cases | `analyze_test_cases()` | Multiple-case analyzer test |
| Display passed and failed totals | Results metrics and case details | Three-case route test |
| Measure execution time | `analyze_code()` timer | Analyzer tests |
| Calculate complexity | `calculate_complexity()` | Complexity tests |
| Show side-by-side results | `results.html` result grid | Comparison route test |
| Save comparisons | PostgreSQL comparison models | Database save test |
| View previous results | `/history` and detail page | History and privacy tests |

## Project structure

- `app.py` contains the Flask routes and form handling.
- `models.py` contains the database classes from the class diagram.
- `analyzer.py` validates and analyzes submitted Python programs.
- `templates/` contains the HTML pages.
- `static/` contains the shared stylesheet.
- `tests/` contains the automated tests.
- `uml-diagrams/` contains the use-case, sequence, and class diagrams.

## Run the tests

```bash
pytest
```

The test suite covers accounts, authentication, input validation, multiple test
cases, runtime errors, analysis measurements, saved history, and user privacy.

## Reset a local password

If a local account password is forgotten, activate the virtual environment and
run the command below. The password prompt does not display the typed password.

```bash
python -m flask --app app reset-password student@example.com
```

## Safety note

This is a local classroom project, not a production code-execution service.
Submitted programs run in a temporary directory with isolated Python mode and a
three-second timeout, but they are not placed inside a full operating-system
sandbox. Only run code that you trust.
