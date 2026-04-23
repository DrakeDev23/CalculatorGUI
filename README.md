# ATM System (Python GUI)

A simple ATM simulation built using **Python (OOP)** and **Tkinter GUI**.
This project allows users to log in using a PIN, check balance, deposit, and withdraw money.

---

##  Features

* PIN-based login system
* Check account balance
* Deposit money
* Withdraw money
* Graphical User Interface (Tkinter)
* Clean OOP structure (Classes & Abstraction)

---

## Requirements

* Python 3.x
* Tkinter (usually included with Python)

---

##  Installation (Step-by-Step)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/atm-system.git
cd atm-system
```

---

### 2. (Optional) Create a virtual environment

```bash
python -m venv myenv
```

Activate it:

* **Linux / Arch**

```bash
source myenv/bin/activate
```

* **Windows**

```bash
myenv\Scripts\activate
```

---

### 3. Install Tkinter (if not installed)

#### Arch Linux:

```bash
sudo pacman -S tk
```

#### Ubuntu/Debian:

```bash
sudo apt install python3-tk
```

#### Windows / macOS:

Tkinter is usually already included with Python.

---

### 4. Run the application

```bash
python app.py
```

---

##  Default Login

* **Name:** John Doe
* **PIN:** 1234

---

## How to Use

1. Launch the app
2. Enter the PIN (1234)
3. Choose from the menu:

   * Check Balance
   * Deposit
   * Withdraw
   * Exit
4. Follow on-screen instructions

---

##  Project Structure

```
atm-system/
│
├── app.py          # Main application (GUI + logic)
├── README.md       # Documentation
└── myenv/          # Virtual environment (optional)
```

---

## Concepts Used

* Object-Oriented Programming (OOP)
* Abstraction (`ABC`, `@abstractmethod`)
* Encapsulation (`_balance`, `_pin`)
* GUI programming with Tkinter

---

##  Notes

* This is a **basic simulation** (no real banking system)
* Data is not saved permanently (resets when app closes)
* No encryption for PIN (for learning purposes only)

---

##  Future Improvements

* Multiple users
* Database integration (SQLite/MySQL)
* Better UI design (themes, dark mode)
* Transaction history
* PIN encryption

---

##  License

This project is for hands on practice only

---

##  Author

DrakeDev23
