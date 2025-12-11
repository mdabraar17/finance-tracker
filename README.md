💰 Personal Finance Tracker

A Python-based command-line application for tracking income, expenses, and analyzing personal financial data with persistent storage and category-wise insights.






📌 Table of Contents

About

Features

Technologies

Installation

Usage

Project Structure

Screenshots

What I Learned

Future Enhancements

Contributing

License

Contact

🎯 About

Personal Finance Tracker is a CLI application designed to help users record income and expenses, view summaries, analyze spending patterns, and maintain persistent transaction data using JSON.

Why This Project?

To strengthen Object-Oriented Programming skills

To implement data persistence using JSON

To build a real-world utility tool

To showcase Python proficiency for internships and portfolios

✨ Features
Core Functionality

✅ Add Income & Expenses

✅ View Current Balance

✅ Category-wise Spending Breakdown

✅ Detailed Financial Summary

✅ Recent Transactions with timestamps

✅ Spending Analysis (avg, median, min, max)

✅ Automatic JSON-based data persistence

Technical Highlights

🏗️ OOP architecture

💾 Lightweight, file-based storage

📊 Built-in statistics module for analysis

🛡️ Error handling & input validation

🎨 Clean, user-friendly CLI

📝 Type hints for easy readability

🛠️ Technologies

Language: Python 3.7+
Standard Libraries Used:

json

datetime

statistics

typing

os

No external dependencies required.

📦 Installation
Prerequisites

Python 3.7 or above

Steps
git clone https://github.com/yourusername/finance-tracker.git
cd finance-tracker

Run the application
python finance_tracker.py

🚀 Usage
Main Menu Preview
==================================================
💰 PERSONAL FINANCE TRACKER 💰
==================================================
1. Add Income
2. Add Expense
3. View Balance
4. View Summary
5. Category Breakdown
6. Recent Transactions
7. Spending Analysis
8. Exit
==================================================

Example: Adding Income
Enter amount: 5000
Enter category: Salary
Enter description: December salary
✓ Income added successfully!

Example: Expense Breakdown
Groceries      $450.00
Transport      $200.00
Utilities      $100.00

📂 Project Structure
finance-tracker/
│
├── finance_tracker.py      # Main CLI application
├── finances.json           # Auto-generated data file
├── README.md               # Documentation
├── LICENSE                 # MIT License
└── .gitignore

Code Architecture
Transaction
 ├── to_dict()
 └── from_dict()

FinanceTracker
 ├── load_data()
 ├── save_data()
 ├── add_transaction()
 ├── get_balance()
 ├── get_summary()
 ├── get_category_breakdown()
 ├── get_recent_transactions()
 └── analyze_spending()

📸 Screenshots

(Add actual images if possible. For now placeholders are shown.)

Main Interface
💰 PERSONAL FINANCE TRACKER 💰  
[Menu displayed here]

Summary View
Balance:        $4850.00
Total Income:   $5000.00
Total Expense:   $150.00

🎓 What I Learned

Object-Oriented Programming

JSON serialization & file handling

Error handling

CLI design and user experience

Python’s statistics module

Clean code and modular architecture

Working with version control (Git & GitHub)

🔮 Future Enhancements
Upcoming Features

 Data visualizations (matplotlib charts)

 Monthly budget system

 Export reports (PDF/Excel)

 Recurring transactions

 Multi-currency support

 Search & filter for transactions

 SQLite database migration

 Web app version (Flask/Django)

 Cloud sync

 Mobile app version

Technical Enhancements

 Unit testing (pytest)

 CI/CD pipeline

 Docker setup

 REST API

 Authentication system

🤝 Contributing

Contributions are welcome!

Fork the repo

Create a feature branch

Commit your changes

Push to your branch

Open a Pull Request

📄 License

This project is licensed under the MIT License.
See the LICENSE file for details.
