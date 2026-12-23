# Battleship Simulation

A console Battleship simulation in Java, written for a university lab in 2023. Nobody plays it: the program places the ships, fires at random and keeps going until every ship has sunk.

- The arena is 30 x 30 and the program tries to place one to five ships of random size.
- Ships that overlap another one or stick out of the arena are rejected.
- Each hit removes health in proportion to the ship's size, and the map is redrawn.

`BattleshipSimulationEngine` runs the loop, `BattleshipArena` handles placement and hits, and `Ship` keeps its own health.

## Run

Needs JDK 8 or newer.

```bash
git clone https://github.com/cagribilginer/BattleshipGame.git
cd BattleshipGame
javac -d out src/*/*.java
java -cp out main.Main
```
