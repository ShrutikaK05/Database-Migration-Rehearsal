# Database Migration Rehearsal

A Python-based SQLite migration testing tool that rehearses database schema changes on disposable copies, verifies rollback operations, detects data loss, and generates evidence for release-readiness decisions.

## Overview

Database migrations can introduce unexpected schema changes, data loss, or rollback failures.

**Database Migration Rehearsal** helps identify these risks before deployment by executing migration scripts against an in-memory copy of an existing SQLite database rather than modifying the original database.

The tool captures database snapshots, compares schema and row-content hashes, tests declared rollback operations, validates invariants, and exports machine-readable and human-readable reports.

## Key Features

- **Database Snapshots:** Capture schema definitions, table row counts, row-content SHA-256 hashes, and AUTOINCREMENT sequences.
- **Safe Migration Rehearsal:** Execute migration SQL against a disposable in-memory database copy.
- **SQL Restrictions:** Restrict potentially unsafe operations such as ATTACH, DETACH, PRAGMA, virtual-table creation, and selected extension/file functions.
- **Execution Time Limit:** Apply a two-second SQLite progress deadline to SQL execution.
- **Schema Comparison:** Identify added, modified, and removed database objects.
- **Rollback Verification:** Execute declared rollback SQL and compare the restored database against its original snapshot.
- **Data Integrity Checks:** Validate row-count and data-preservation invariants.
- **Release Readiness Assessment:** Determine whether migration and rollback evidence satisfy the defined invariants.
- **Evidence Reports:** Export JSON receipts, schema differences, and an HTML review report.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core implementation |
| SQLite | Database snapshots and migration rehearsal |
| SQL | Migration and rollback operations |
| JSON | Input configuration and machine-readable evidence |
| HTML | Human-readable review report |
| Git & GitHub | Version control and project hosting |

The implementation uses Python's standard libraries.

## Project Workflow

1. Read the source SQLite database through a read-only connection.
2. Create a disposable in-memory database copy.
3. Capture the original database snapshot.
4. Execute the proposed migration on the copy.
5. Capture the resulting schema and data state.
6. Execute the declared rollback operation.
7. Compare the restored state with the original snapshot.
8. Evaluate configured database invariants.
9. Generate a rehearsal receipt and review reports.
10. Determine whether the evidence supports release readiness.

## Project Structure

```text
Database-Migration-Rehearsal/
│
├── samples/
│   └── input.json
│
├── screenshots/
│   ├── migration-review-1.PNG
│   └── migration-review-2.PNG
│
├── main.py
├── cli.py
├── presentation.py
├── STAGE-2.md
├── STAGE-3.md
├── STAGE-4.md
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Git

### Clone the Repository

```powershell
git clone https://github.com/ShrutikaK05/Database-Migration-Rehearsal.git
cd Database-Migration-Rehearsal
```

### Run the Project

Execute the sample rehearsal:

```powershell
python cli.py samples/input.json --output output
```

The CLI runs the migration rehearsal and prints a summary of the results.

## Generated Reports

The application generates the following files inside the specified output directory:

| File | Description |
|---|---|
| `rehearsal.json` | Complete migration, rollback, snapshot, and invariant evidence |
| `schema-diff.json` | Database schema changes |
| `review.html` | Human-readable migration review |
| `authored-sample.sqlite` | Sample database created for the demonstration when no database path is supplied |

Generated files are excluded from version control.

## Example Rehearsal Result

The included sample demonstrates a migration that adds a `city` column and deletes an attendee.

The forward migration succeeds, but the rollback does not restore the deleted record.

| Result | Outcome |
|---|---|
| Forward migration | Successful |
| Rollback execution | Successful |
| Exact rollback restoration | Failed |
| Data integrity invariants | Failed |
| Release readiness | Not approved |

This demonstrates how a migration can execute successfully while still being unsafe to release.

The sample intentionally produces a negative release-readiness result to demonstrate the application's ability to detect data loss.

## Automated Testing

The project was implemented and verified through four progressive stages:

| Stage | Focus | Tests |
|---|---|---:|
| 1 | Snapshot a local database and define invariants | 5 |
| 2 | Apply migrations only to the disposable copy | 5 |
| 3 | Exercise rollback and detect data loss | 5 |
| 4 | Export evidence for an explicit release decision | 5 |
| **Total** | | **20** |

Run the complete strict test suite from the project workspace:

```powershell
python "..\ai-engineering-from-scratch\scripts\project_test.py" database-migration-rehearsal --path . --strict
```

**Verification result: 20/20 tests passed.**

## Safety Considerations and Limitations

- The original SQLite database is never opened in writable mode by the rehearsal workflow.
- Migration scripts execute against disposable in-memory copies.
- Rollback SQL must be explicitly supplied; the application does not invent rollback operations.
- A successful rollback script does not necessarily mean the original database state was restored.
- Release readiness is evidence for human review, not automatic deployment approval.
- The two-second SQL progress deadline does not bound all backup or hashing operations.
- Large databases may consume substantial memory during rehearsal.

## Screenshots

### Migration Review Report – Part 1

![Migration Review Report - Part 1](screenshots/migration-review-1.PNG)

### Migration Review Report – Part 2

![Migration Review Report - Part 2](screenshots/migration-review-2.PNG)

## Project Objective

The objective of this project is to demonstrate practical Python engineering concepts involving database integrity, SQL execution controls, schema comparison, rollback verification, structured evidence generation, and release-readiness assessment.

---

**Developed as part of AI Engineering From Scratch.**

**Repository:** [Database Migration Rehearsal](https://github.com/ShrutikaK05/Database-Migration-Rehearsal)