# File-Based Database Management System

A C++17 team project at IIT Jodhpur exploring database internals, binary-file persistence and SQL-like query processing.

**This fork is an earlier snapshot.** For the completed implementation, documentation and full development history, visit the [original team repository](https://github.com/harishbabu2007/ICS-Project-File-Based-Database).

## My contributions — Ashhar Bashar Ansari

My primary contribution was the query interpreter and command handlers. The following links document my merged work in the original repository.

| Contribution | Evidence |
| --- | --- |
| C++ query tokenization | [PR #7](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/7) |
| SQL-like CREATE, INSERT and SELECT handlers | [PR #10](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/10) |
| Row deletion, binary record and NULL-handling fixes | [PR #12](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/12) |
| Range-based row deletion | [PR #13](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/13) |
| Quoted-string tokenization | [PR #27](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/27) |
| Improved missing-table error messages | [PR #37](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/37) |
| Table schema visualization | [PR #39](https://github.com/harishbabu2007/ICS-Project-File-Based-Database/pull/39) |

## Build this fork

Requires GCC/g++ with C++17 support and GNU Make in a Unix-like environment (Linux, macOS or WSL).

```bash
make compile
make run
```

The executable is generated at `bin/ics_dbms`. For the completed SQL-like CLI, use the original repository and its documentation.

## Team

Harish, Abhishek, Rahul and Ashhar Ansari. Database engine and interpreter functionality were developed collaboratively; the contributions above identify my own work.

## Scope

An educational database implementation, not a production database. The completed version is documented upstream.
