# Tic-Tac-Toe CLI | KodingUp

An industry-grade, terminal-based Tic-Tac-Toe engine built for the **KodingUp** curriculum. This project serves as a reference implementation for the **Model-View-Controller (MVC)** architectural pattern and follows JSDoc documentation standards.

---

## 🎓 Pedagogical Note

To ensure alignment with the current course modules, this project is implemented using **Constructor Functions** and direct property assignment.

> **IMPORTANT**
>
> **Prototype-based inheritance has been intentionally omitted** as this material has not yet been covered in the curriculum. The focus of this repository is on **Separation of Concerns (MVC)** and **State Management**.

---

## 🏗️ Architectural Design

The application is strictly decoupled to ensure maintainability. By separating the logic from the presentation, students can see how the engine functions independently of the interface.



### 1. The Model (`TicTacToeBoard`)
The **Model** is the single source of truth for the game state. It manages a dynamic $N \times N$ grid and focuses purely on data integrity, providing methods for coordinate validation and occupancy tracking.

### 2. The View (`TicTacToeBoardView` & `PromptView`)
The **View** layer is responsible for the user interface.
- **BoardView**: A pure functional-style renderer that transforms the Model's state into a formatted string.
- **PromptView**: An I/O handler that manages terminal interaction and handles error messaging.

### 3. The Controller (`TicTacToeController`)
The **Controller** acts as the orchestrator. It manages the game lifecycle, toggles player turns, and executes the win-loss algorithms.



---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v20.0.0+)
- **npm** (Package Manager)

### Installation
```bash
npm install
```
