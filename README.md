# C++ Rubik's Cube Solver

A C++ implementation of a Rubik's Cube solver demonstrating object-oriented design, optimized cube state representations, and multiple search algorithms. This project explores efficient modeling of Rubik's Cube states along with various solving strategies and serves as a platform for studying advanced algorithms and software design principles.

---

## Features

* Object-oriented implementation of Rubik's Cube data structures.
* Multiple cube state representations, including 1D Array, 3D Array, and Bitboard implementations.
* Multiple solving algorithms, including BFS, DFS, IDDFS, and IDA*.
* Pattern Database support for efficient heuristic search.
* Modular project structure for experimenting with different solving techniques.

---

## Technologies Used

* C++
* Standard Template Library (STL)
* CMake

---

## Project Structure

```text
Model/
├── Cube Representations
├── Cube Operations

Solver/
├── BFS Solver
├── DFS Solver
├── IDDFS Solver
└── IDA* Solver

PatternDatabases/
├── Pattern Database Generation
├── Corner Database
└── Supporting Utilities
```

---

## Learning Objectives

This project has helped me explore:

* Object-Oriented Programming (OOP)
* Advanced C++ programming
* Search algorithms
* Heuristic search
* Pattern Databases
* Efficient state representation
* Software architecture and modular design

---

## Future Improvements

* Implement an interactive command-line interface for easier cube manipulation and solving.
* Add a random scramble generator with configurable scramble lengths.
* Integrate benchmark mode to compare the execution time and performance of different solving algorithms.
* Add colored cube visualization for improved readability and debugging.
* Refactor the project architecture to improve modularity, maintainability, and code readability.
* Expand documentation with implementation details, algorithm explanations, and usage examples.


---

## Acknowledgment

This repository is based on the Rubik's Cube Solver introduced as part of the AlgoZenith C++ and Object-Oriented Programming curriculum. The original implementation served as the foundation for learning advanced C++ concepts, object-oriented design, and search algorithms.

This repository documents my continued work on the project through code exploration, documentation improvements, feature additions, refactoring, and further enhancements as I continue learning and developing the project.
