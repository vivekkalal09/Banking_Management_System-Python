# 🏦 Python Bank Management System

A simple, menu-driven **Bank Management System built using Python and Object-Oriented Programming (OOP)**. This project allows users to create bank accounts, deposit and withdraw money, check account balances, and maintain transaction history.

The system uses JSON file handling to store account information and transaction records, ensuring that data persists even after the program is closed.

## 🚀 Features

- **Create Bank Account:** Create new accounts with a unique account number, account holder name, and initial balance.
- **Deposit Money:** Deposit money into an existing account.
- **Withdraw Money:** Withdraw money with sufficient balance validation.
- **Check Balance:** View the current account balance.
- **Account Details:** Display complete account information.
- **Transaction History:** Track deposits and withdrawals.
- **View All Accounts:** Display details of all registered accounts.
- **Data Persistence:** Automatically save and load account information using JSON.
- **Input Validation:** Handle invalid amounts, duplicate account numbers, and insufficient funds.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OOP | Classes, objects, encapsulation, inheritance-related class methods |
| JSON | Data storage and persistence |
| File Handling | Reading and writing account data |

## 📂 Project Structure

```text
Python-Bank-Management-System/
│
├── python_bank_management_system.py
├── accounts.json          # Generated automatically
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/Python-Bank-Management-System.git
```

**2. Navigate to the project directory**

```bash
cd Python-Bank-Management-System
```

**3. Run the Python application**

```bash
python python_bank_management_system.py
```

**Requirements:**
- Python 3.x
- No external libraries required.

## 💻 Application Menu

When you run the program, you will see the following menu:

```text
==================== Welcome to ABC Bank ======================

1. Create Account
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. Show Account Details
6. Show Transaction History
7. Show All Accounts
8. Exit
```

Enter your choice to perform the desired banking operation.

## 🧠 Concepts Implemented

This project demonstrates practical implementation of:

- Object-Oriented Programming (OOP)
- Classes and Objects
- Encapsulation using private attributes
- Constructors (`__init__`)
- Properties and Getters
- Class Methods (`@classmethod`)
- Data Serialization and Deserialization
- JSON File Handling
- Exception Handling
- Lists and Dictionaries
- Input Validation
- Transaction Management

## 💾 Data Storage

The application stores account information in a JSON file named `accounts.json`.

The stored data includes:

- Account Number
- Account Holder Name
- Current Balance
- Transaction History

Account data is automatically loaded when the application starts and saved after account creation, deposits, and withdrawals.

## 🔮 Future Improvements

Some features that could be added in future versions:

- User authentication and login system
- PIN-based transaction security
- Transfer money between accounts
- Search and delete accounts
- SQLite or MySQL database integration
- Graphical User Interface (GUI)
- Improved transaction reports

## 👨‍💻 Author

**Vivek Kalal**

Aspiring AI-Powered Data Analyst | Python Developer | Data Analytics Enthusiast

- GitHub: https://github.com/vivekkalal09
- LinkedIn: https://www.linkedin.com/in/vivekkalal09/

## ⭐ Support

If you find this project useful for learning Python and Object-Oriented Programming, consider giving this repository a ⭐ on GitHub!

---

**Built with ❤️ using Python**
