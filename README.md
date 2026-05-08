# Bank Management System – README File

## Project Title
Bank Management System using C++

## Project Description
This project is a simple Bank Management System developed in C++ using Object-Oriented Programming concepts.

The system allows users to:
- Create bank accounts
- Deposit money
- Withdraw money
- Calculate interest
- Display account information

The project demonstrates:
- Classes and Objects
- Inheritance
- Polymorphism
- Constructors
- Virtual Functions

Source code reference: :contentReference[oaicite:0]{index=0}

---

# Features

## 1. Savings Account
- Create savings account
- Add interest to balance
- Deposit and withdraw money

## 2. Checking Account
- Supports overdraft facility
- Withdraw amount beyond balance within overdraft limit

## 3. Fixed Deposit Account
- Fixed interest calculation
- Interest based on term period

## 4. Common Banking Operations
- Deposit amount
- Withdraw amount
- Display account details
- Calculate interest

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| C++ | Programming Language |
| OOP Concepts | Program Design |
| Console Application | User Interface |

---

# OOP Concepts Used

## 1. Inheritance
Derived classes:
- SavingsAccount
- CheckingAccount
- FixedDepositAccount

inherit from base class:
- BankAccount

---

## 2. Polymorphism
Virtual functions are used for:
- withdraw()
- calculateInterest()
- displayAccountInfo()

---

## 3. Encapsulation
Account details and balance are stored inside classes.

---

## 4. Constructor
Used for initializing account details.

---

# Class Details

## Base Class: BankAccount

### Data Members
- accountNumber
- accountHolderName
- balance

### Member Functions
- deposit()
- withdraw()
- getBalance()
- calculateInterest()
- displayAccountInfo()

---

## Derived Class: SavingsAccount

### Additional Member
- interestRate

### Function
- calculateInterest()

---

## Derived Class: CheckingAccount

### Additional Member
- overdraftLimit

### Function
- withdraw()

---

## Derived Class: FixedDepositAccount

### Additional Member
- term

### Function
- calculateInterest()

---

# Menu Options

```text
----- BANK MENU -----

1. Create Savings Account
2. Create Checking Account
3. Create Fixed Deposit Account
4. Deposit
5. Withdraw
6. Calculate Interest
7. Display Account Info
0. Exit
