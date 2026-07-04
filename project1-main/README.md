# 📑 Smart Library Management System

A high-performance, object-oriented console application built in C++ designed to manage library operations, track inventory transactions, and handle member allocations. This project utilizes clean software engineering principles, structural design patterns, and robust file-handling mechanisms for local data persistence.

---

## 🚀 Key Features

*   **Role-Based Access Control (RBAC):** Distinct administrative modes and member (student) interfaces with secure password authentication.
*   **Dynamic Inventory Tracking:** Add, update, delete, and search books via multiple indices (Title, Author, or ISBN).
*   **Transaction Engine:** Handles book issues and returns with built-in validation checks (e.g., tracking available copies, preventing duplicate issues).
*   **Automated Fine Calculation:** Tracks due dates and dynamically applies penalty calculations for overdue assets.
*   **Data Persistence Layer:** Writes and parses system matrices to flat `.txt` or `.dat` storage files ensuring state preservation across sessions.

---

## 🏗️ Architecture & OOP Principles Applied

This system is built from scratch utilizing standard **Object-Oriented Programming (OOP)** practices to ensure extensibility and maintainable code:

*   **Encapsulation:** Data members (like book status, account hashes, and fine structures) are kept strictly `private`, exposed safely through explicit public getters and setters.
*   **Inheritance:** A polymorphic base `User` class branches into distinct `Librarian` and `Student` child classes to handle specialized business logics cleanly.
*   **File Stream Serialization:** Custom memory manipulation structures leverage `std::ifstream` and `std::ofstream` to serialize system states seamlessly.

---

## 📁 System Architecture File Tree

```text
LibraryManagementSystem/
│
├── include/                 # Header files (.h)
│   ├── Book.h               # Book entity blueprint
│   ├── User.h               # Base User class structure
│   ├── Librarian.h          # Librarian dashboard controls
│   ├── Student.h            # Student member actions
│   └── DatabaseManager.h    # File I/O stream handler
│
├── src/                     # Implementation files (.cpp)
│   ├── Book.cpp
│   ├── User.cpp
│   ├── Librarian.cpp
│   ├── Student.cpp
│   ├── DatabaseManager.cpp
│   └── main.cpp             # System loop execution engine
│
├── data/                    # Local flat file persistence layer
│   ├── inventory.txt
│   └── users.txt
│
└── README.md

💻 Technical Stack
Language: C++11 / C++14 Standard

Compiler: GCC / MinGW-w64

Environment: Windows/Linux Command Line Interface (CLI)

🛠️ Installation & Compilation
1. Clone the Repository
Pull down the project code to your local machine from your GitHub workspace:

Bash
git clone [https://github.com/Ehsanul-Nabil/LibraryManagementSystem_CapstoneProject.git](https://github.com/Ehsanul-Nabil/LibraryManagementSystem_CapstoneProject.git)
cd LibraryManagementSystem_CapstoneProject
2. Compile Source Code
Compile all modules down into a single runnable binary executable using the standard g++ compiler layout:

Bash
g++ -Iinclude src/*.cpp -o LibrarySystem
3. Execute Application
Launch the compiled console ecosystem inside your terminal interface layer:

Bash
./LibrarySystem
👥 Contributors
Ehsanul Nabil - Lead System Architect & Developer - GitHub Profile

📄 License
This project is open-source software licensed under the MIT License.