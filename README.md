# 🎓 CodSoft C++ Programming Internship

Welcome to my repository for the **CodSoft C++ Programming Internship**! This workspace contains five highly optimized, CLI-based C++ applications developed to solve real-world problems, ranging from algorithmic games to secure, data-driven systems.

---

## 🚀 Overview

This repository is structured as a collection of standalone tasks that showcase fundamental programming concepts, algorithm design, data structures, and object-oriented principles in **Modern C++**.

[![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![Git](https://img.shields.io/badge/Version%20Control-Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 📁 Repository Structure

```directory
d:\CODSOFT-C++ Intern
│
├── 🎯 Number_Guessing_Game---CodSoft_Task-1.cpp
├── 🧮 Simple_Calculator---CodSoft_Task-2.cpp
├── ❌ Tic-Tac-Toe_Game---CodSoft_Task-3.cpp
├── 📝 To-Do_List---CodSoft_Task-4.cpp
└── 📚 Library_Management_System---CodSoft_Task-5.cpp
```

---

## 🛠️ Project Showcases & Key Features

Here is a summary of the 5 tasks built during this internship:

| Task No. | Project Name | 🏷️ Category | ⚙️ Highlights / Algorithms |
| :---: | :--- | :--- | :--- |
| **1** | [Number Guessing Game](#1-number-guessing-game-) | Game / Logic | Random number generation, custom ranges, dynamic feedback loops, and score persistence. |
| **2** | [Simple Calculator](#2-simple-calculator-) | Utility | Robust switch-case math engine handling arithmetic, modulo division, powers, and loop-driven interactive states. |
| **3** | [AI-Powered Tic-Tac-Toe](#3-ai-powered-tic-tac-toe-) | AI / Game Tree | **Minimax Algorithm** for an unbeatable single-player CPU, multi-player local mode, dynamic board drawing. |
| **4** | [CLI To-Do List Manager](#4-cli-to-do-list-manager-) | Utility | Persistent task mapping, status tracking, insert/view/remove/mark operations. |
| **5** | [Library Management System](#5-library-management-system-) | Systems / DBMS | Multi-user secure login gate, full CRUD book records database, automated checkouts/returns, and dynamic fine counter. |

---

### 1. Number Guessing Game 🎯
**File:** [Number_Guessing_Game---CodSoft_Task-1.cpp](file:///d:/CODSOFT-C%2B%2B%20Intern/Number_Guessing_Game---CodSoft_Task-1.cpp)

An interactive, option-based CLI game where users guess a randomly generated number within a custom-defined range.
- **Dynamic Hints:** System analyzes inputs and guides the user (`Higher` / `Lower` hints).
- **Session Memory:** Keeps track of your last score (tries to win) in a continuous session context.
- **Infinite Replayability:** Uses a dynamic game-loop interface allowing quick resets or score checking.

---

### 2. Simple Calculator 🧮
**File:** [Simple_Calculator---CodSoft_Task-2.cpp](file:///d:/CODSOFT-C%2B%2B%20Intern/Simple_Calculator---CodSoft_Task-2.cpp)

A CLI calculator performing basic and scientific operations.
- **Arithmetic Suite:** Supports addition (+), subtraction (-), multiplication (\*), quotient division (/), remainder modulo (%), and power operations (^).
- **Control Flow:** Loop-driven console window prompts to continue calculations or cleanly exit.
- **User Validation:** Prevents bad math operations and has an intuitive UI format.

---

### 3. AI-Powered Tic-Tac-Toe ❌⭕
**File:** [Tic-Tac-Toe_Game---CodSoft_Task-3.cpp](file:///d:/CODSOFT-C%2B%2B%20Intern/Tic-Tac-Toe_Game---CodSoft_Task-3.cpp)

An advanced Tic-Tac-Toe CLI game designed to provide both collaborative and single-player modes.
- **Unbeatable AI Engine:** Utilizes the **Minimax Algorithm** (recursive backtracking) to check all board configurations, ensuring the computer never makes an sub-optimal move.
- **Multiple Game Modes:**
  1. single-player (vs Smart Computer)
  2. Multi-player (pass-and-play with a friend)
- **Demo Grid Guidance:** Interactive setup explaining board indexing from 1 to 9 for easier placement selection.

---

### 4. CLI To-Do List Manager 📝
**File:** [To-Do_List---CodSoft_Task-4.cpp](file:///d:/CODSOFT-C%2B%2B%20Intern/To-Do_List---CodSoft_Task-4.cpp)

A fully featured command-line utility for keeping track of daily items.
- **State Management:** Employs C++ standard library maps (`std::map`) to securely bind numeric indices to task details and completion states.
- **Complete CRUD Lifecycle:** Add multiple tasks sequentially, view full list status in real-time, mark tasks as `[Completed]`, and erase unwanted tasks safely.
- **Resilient Layout:** Exception-safe task manipulation ensuring smooth transitions during incorrect selections.

---

### 5. Library Management System 📚
**File:** [Library_Management_System---CodSoft_Task-5.cpp](file:///d:/CODSOFT-C%2B%2B%20Intern/Library_Management_System---CodSoft_Task-5.cpp)

A complete, lightweight database simulator for academic library systems.
- **Secure Credentials Gate:** Access is blocked until the librarian logs in with valid, pre-mapped Credentials (IDs: `Soumyadip`, `Soumya`, `Dip` paired with unique PIN keys).
- **Interactive Book DBMS:** High-speed records manipulation to create new volumes, update book metadata, view specific volumes, or display the entire collection catalog.
- **Checkout & Return Flow:** Validates borrowing actions, prevents double checkouts, and records individual items in user profiles.
- **Intelligent Penalty System:** Auto-imposes a Rs. 2.50 daily fine past the initial free 30-day borrowing duration.

---

## 💻 How to Compile and Run

To run these applications on your system, you need a modern C++ compiler (like `GCC/g++` or `Clang`).

### 📦 Prerequisites

Ensure you have `g++` installed. You can verify it using:
```bash
g++ --version
```

### ⚙️ Compilation & Execution

Open your terminal, navigate to the project directory, and compile any C++ source file.

For example, to run the **AI-Powered Tic-Tac-Toe**:
```bash
# 1. Compile the C++ program
g++ Tic-Tac-Toe_Game---CodSoft_Task-3.cpp -o TicTacToe

# 2. Execute the compiled binary
./TicTacToe
```

To run the **Library Management System**:
```bash
g++ Library_Management_System---CodSoft_Task-5.cpp -o LibrarySystem
./LibrarySystem
```

---

> [!NOTE]
> All applications are written with clean, standard-compliant C++ code and use `<bits/stdc++.h>` or standard templates for compatibility across Windows, Linux, and macOS platforms.

---

## 🌟 Acknowledgments

A huge thanks to **CodSoft** for organizing this fantastic opportunity, allowing me to refine my core software engineering and object-oriented paradigm skills in C++.

---
*Created by Soumyadip. Pushed automatically and formatted with care.*
