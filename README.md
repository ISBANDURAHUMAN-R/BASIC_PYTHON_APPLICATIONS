# ◈ CODSOFT — Python Programming Tasks

<p align="center">
  <img src="assets/banner.png" alt="BASIC_PYTHON_APPLICATIONS Banner" width="100%">
</p>

<p align="center">
  A collection of beginner-friendly Python applications developed during the CodSoft Python Programming Internship.
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PYTHON/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PYTHON/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Applications-4-333333?style=for-the-badge" alt="Four Applications">
  <img src="https://img.shields.io/badge/Interface-CLI-DC143C?style=for-the-badge" alt="CLI">
</p>

---

## ✴︎ About

This repository contains a collection of foundational Python projects completed during the CodSoft Python Programming Internship.

The applications cover everyday productivity tools, mathematical utilities, password generation, and interactive game logic. Each project is designed to strengthen core Python programming concepts through practical implementation.

## ❖ Key Features

- **To-Do List (`TO_DO_LIST.py`):** Console-based task manager supporting task creation, updating, deletion, and status tracking.
- **Calculator (`CALCULATOR.py`):** Terminal arithmetic calculator supporting addition, subtraction, multiplication, and division with error handling.
- **Password Generator (`PASSWORD_GENERATOR.py`):** Generates configurable passwords based on user-defined length and character complexity.
- **Rock Paper Scissors (`ROCK_PAPER_SCISSOR.py`):** Interactive game against computer-generated choices with scorekeeping and rematch support.

## ➴ System Architecture

```mermaid
flowchart TD
    A["CodSoft Python Applications"] --> B["To-Do List"]
    A --> C["Calculator"]
    A --> D["Password Generator"]
    A --> E["Rock Paper Scissors"]

    B --> B1["Task Input"]
    B1 --> B2["Create, Update & Delete"]
    B2 --> B3["Task Status Management"]

    C --> C1["Numeric Input"]
    C1 --> C2["Operation Selection"]
    C2 --> C3{"Division by Zero?"}
    C3 -->|Yes| C4["Error Handling"]
    C3 -->|No| C5["Calculate Result"]

    D --> D1["Length & Complexity"]
    D1 --> D2["Character Set Selection"]
    D2 --> D3["Random Character Generation"]
    D3 --> D4["Generated Password"]

    E --> E1["User Choice"]
    E --> E2["Computer Random Choice"]
    E1 --> E3["Outcome Evaluation"]
    E2 --> E3
    E3 --> E4["Score Tracking"]
    E4 --> E5["Rematch or Exit"]
```

## ⬢ Technologies Used

- **Python 3** — Application development and programming logic
- **Random Module** — Randomized choices and password generation
- **String Module** — Password character sets
- **Python Standard Library** — Core application functionality

## ⟡ Requirements

- Python 3.8 or higher
- Terminal or command prompt

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_PYTHON.git
cd CODSOFT_taskno_PYTHON
```

**2. Run individual applications**

To-Do List:

```bash
python TO_DO_LIST.py
```

Calculator:

```bash
python CALCULATOR.py
```

Password Generator:

```bash
python PASSWORD_GENERATOR.py
```

Rock Paper Scissors:

```bash
python ROCK_PAPER_SCISSOR.py
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)


A collection of independently implemented Python applications developed to practice programming fundamentals and problem-solving during the CodSoft internship.
