# ⚔️ Battleship Game

<div align="center">

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.java.com/)
[![OOP](https://img.shields.io/badge/OOP-Programming-blue?style=for-the-badge)](https://en.wikipedia.org/wiki/Object-oriented_programming)

**A Java implementation of the classic Battleship strategy game. Two-player, grid-based naval combat simulation.**

[Features](#-features) • [Setup](#-setup--running) • [How to Play](#-how-to-play) • [Project Structure](#-project-structure)

</div>

---

## 📋 About

This project is a simple yet educational implementation developed to practice **Object-Oriented Programming (OOP)** concepts learned in university software development courses.

**Battleship** is a classic strategy game where two players place their warships on a grid and attempt to sink their opponent's fleet through strategic targeting.

---

## ✨ Features

- ✅ **2-Player Mode** - Two players can play on the same computer
- ✅ **10x10 Grid System** - Classic game board dimensions
- ✅ **Ship Placement** - Players position their ships before the game starts
- ✅ **Turn-Based Gameplay** - Players take turns firing shots
- ✅ **Hit Tracking** - Previous shots are remembered, collision detection enabled
- ✅ **Simple CLI UI** - Command-line based user interface
- ✅ **OOP Design** - Clean code and SOLID principles

---

## 🎮 How to Play

### Game Rules:

1. **Ship Placement (Setup Phase)**
   - Each player places 4-5 ships on their grid
   - Ships can be placed horizontally or vertically
   - Coordinate system: (row, column) e.g., A5, C3

2. **Attacking**
   - Players take turns entering coordinates on opponent's board
   - Hit: `H` (successful strike)
   - Miss: `M` (no ship struck)

3. **Winning Condition**
   - The player who sinks ALL of opponent's ships wins

### Example Gameplay:

```
Player 1's Board:
  A B C D E F G H I J
1 . . . . . . . . . .
2 . S S S . . . . . .  (Battleship - 4 units)
3 . . . . . . . . . .
4 . . . D D . . . . .  (Destroyer - 2 units)
5 . . . . . . . . . .
6 . . . . . . . . . .
7 . . . . . . . . . .
8 . . . . . . . . . .
9 . . . . . . . . . .
10. . . . . . . . . .

Player 2: A1
Result: Miss!

Player 1: B2
Result: Hit! 🎯
```

---

## 🛠️ Setup & Running

### Requirements:
- **Java 8+** (JDK)
- **IDE** (Eclipse, IntelliJ IDEA) or command line

### 1. Clone the Repository:
```bash
git clone https://github.com/cago8/BattleshipGame.git
cd BattleshipGame
```

### 2. Compile:

**Using IDE:**
- Import the project → It will compile automatically

**Using Command Line:**
```bash
# Compile all Java files in src directory
javac -d bin src/*.java

# Or compile specific files
javac -d bin src/Main.java src/Game.java src/Board.java src/Ship.java
```

### 3. Run:
```bash
# Run from bin directory
java -cp bin Main

# Or click Run button in IDE
```

---

## 📁 Project Structure

```
BattleshipGame/
├── src/
│   ├── Main.java           # Main entry point
│   ├── Game.java           # Game logic and control
│   ├── Board.java          # Grid and board management
│   ├── Ship.java           # Ship class and properties
│   ├── Player.java         # Player information
│   └── Coordinate.java     # Coordinate operations
├── bin/                    # Compiled .class files
├── README.md               # This file
└── .gitignore

```

### File Descriptions:

| File | Purpose |
|------|---------|
| `Main.java` | Program launcher, main menu |
| `Game.java` | Game loop, turn management |
| `Board.java` | 10x10 grid, ship placement |
| `Ship.java` | Ship properties (length, position, status) |
| `Player.java` | Player information and statistics |
| `Coordinate.java` | Coordinate conversion and validation |

---

## 💻 Technical Details

### Concepts Used:
- **OOP (Object-Oriented Programming)**
  - Inheritance
  - Encapsulation
  - Polymorphism
  
- **Java Collections**
  - ArrayList - Storing ships
  - HashMap - Recording shots

- **Exception Handling**
  - Catching invalid coordinates
  - Boundary validation

### Class Diagram:

```
Game
├── Player[] (2 players)
│   └── Board
│       └── Ship[] (Ships)
└── Coordinate (Attack coordinates)
```

---

## 🎯 Learning Concepts

This project demonstrates practical examples of:

1. **Class Design** - Separate classes for each entity (Ship, Player, Board)
2. **Encapsulation** - Private/Public access control
3. **Array & List** - Storing ship and shot data
4. **Exception Handling** - Managing invalid input
5. **Game Loop** - Turn-based game loop implementation
6. **State Management** - Tracking game state

---

## 🚀 Future Enhancements (TODOs)

- [ ] **GUI (Graphical User Interface)** - Using Swing or JavaFX
- [ ] **AI Opponent** - Computer player implementation
- [ ] **Difficulty Levels** - Easy/Medium/Hard modes
- [ ] **Multiplayer Network** - Network play using Socket programming
- [ ] **Game Statistics** - Track win/loss ratio
- [ ] **Save/Load Game** - Game persistence
- [ ] **Sound Effects** - Audio feedback
- [ ] **Unit Tests** - JUnit test suite

---

## 📸 Screenshots

```
===== BATTLESHIP GAME =====

SETUP PHASE:
Player 1 enter ship positions:
Ship 1 (4 units):
  Row: 2
  Column: B
  Direction (H/V): H

===== GAME STARTED =====
Player 1's Turn
Enter attack coordinate: A5
Result: Miss!

Player 2's Turn
Enter attack coordinate: C3
Result: Hit! 🎯
```

---

## 🤝 Contributing

This is an educational project created for personal learning. However, suggestions and improvements are welcome:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the **MIT License** - see LICENSE file for details.

---

## 👨‍💻 Author

**cago8** - [GitHub Profile](https://github.com/cago8)

---

## ❓ FAQ (Frequently Asked Questions)

**Q: Can I play this game over the network?**  
A: Not in the current version, but it could be added using Socket programming.

**Q: How many ships are there?**  
A: Standard 4-5 ships (Battleship, Cruiser, Destroyer, Submarine, etc.)

**Q: Do ships need spacing between them?**  
A: Yes, ships should not be adjacent to each other.

---

<div align="center">

**If this project helped you, don't forget to ⭐ star it!**

[⬆ Back to Top](#-battleship-game)

</div>
