# 🎮 Tic Tac Toe Game (Python)

A simple **console-based Tic Tac Toe game** built using Python. The player competes against the computer in the classic 3x3 grid game. The project demonstrates fundamental Python programming concepts including functions, loops, conditional logic, lists, tuples, and basic game logic.

---

## 📌 Project Overview

This project implements a fully playable Tic Tac Toe game where:

- The user plays as **O**
- The computer plays as **X**
- The computer makes random valid moves
- The game automatically detects wins, losses, and draws

The game runs entirely in the terminal and provides an interactive experience through user input.

---

## 🎯 Features

✅ Interactive terminal gameplay  
✅ Player vs Computer mode  
✅ Automatic move validation  
✅ Prevents moves on occupied spaces  
✅ Random computer decision-making  
✅ Win detection for rows, columns, and diagonals  
✅ Draw detection when all spaces are filled  
✅ Clean modular function structure  

---

## 🛠️ Technologies Used

- **Python 3**
- Python built-in modules:
  - `random`

---

## 📂 Project Structure

```
tic_tac_toe/
│
├── tictactoe.py     # main game implementation
└── README.md        # this file
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/tic_tac_toe.git
```

### 2. Navigate into the project folder

```bash
cd tic_tac_toe
```

### 3. Run the game

```bash
python3 tictactoe.py
```

---

## 🎮 How to Play

The game board uses numbers from **1 to 9** to represent available positions.

Example:

```
+-------+-------+-------+
|       |       |       |
|   1   |   2   |   3   |
|       |       |       |
+-------+-------+-------+
|       |       |       |
|   4   |   5   |   6   |
|       |       |       |
+-------+-------+-------+
|       |       |       |
|   7   |   8   |   9   |
|       |       |       |
+-------+-------+-------+
```

Enter the number of the position where you want to place your move.

Example:

```
Enter your move: 5
```

The player uses:

```
O
```

The computer uses:

```
X
```

The first player to get three symbols in a row wins.

---

## 🧠 Program Concepts Demonstrated

This project applies important Python fundamentals:

### Functions
The game is divided into reusable functions:

- `display_board()`  
  Displays the current game board.

- `enter_move()`  
  Handles and validates player input.

- `draw_move()`  
  Generates the computer's move.

- `victory_for()`  
  Checks if either player has won.

- `make_list_of_free_fields()`  
  Tracks available spaces.

---

### Data Structures

The project uses:

- **Lists**
  - Representing the game board
  - Storing available moves

- **Tuples**
  - Representing row and column positions

Example:

```python
free.append((row, col))
```

---

### Control Flow

The game uses:

- `while` loops for continuous gameplay
- `if/elif/else` statements for decisions
- Boolean conditions for validation

---

## 🔄 Game Flow

```
Start Game
    |
Display Board
    |
Player Makes Move
    |
Check Winner
    |
Computer Makes Move
    |
Check Winner
    |
Repeat Until Win or Draw
    |
Display Result
```

---

## 🚀 Future Improvements

Possible improvements for future versions:

- Add difficulty levels
- Implement smarter AI using the minimax algorithm
- Add score tracking
- Create a graphical interface using Tkinter
- Add multiplayer mode
- Improve computer decision-making

---

## 👨‍💻 Author

**Ian**

---
