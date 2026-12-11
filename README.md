MIT103 Assessment 3 – Personal Finance Tracker

Project Overview

This project is a Python-based Personal Finance Tracker developed for MIT103 Assessment 3 (Phase 2).

The application allows users to manage financial transactions while providing basic security through role-based access and password verification.

Features

Add, display, search and delete transactions.

Store transactions using CSV files.

Load and save transaction data.

Admin and Viewer login roles.

Role-based permissions.

Password verification using salted PBKDF2 hashing.

Category totals using Python dictionaries.

Input validation and file exception handling.

User Roles

Admin

Add transactions.

Display transactions.

Search transactions.

Delete transactions.

View category totals.

Viewer

Display transactions.

Search transactions.

View category totals.

Cannot add or delete transactions.

Technologies Used

Python

CSV file handling

pathlib

hashlib

hmac

Files

MIT103 Assessment 3 notebook (.ipynb)

Synthetic sample transactions CSV

Data Storage

The application uses a separate working CSV file named my_transactions.csv. The original sample CSV is preserved.

Disclaimer

This is an educational demonstration project. All sample transaction data is fictional. It is not intended for storing real personal financial information.
