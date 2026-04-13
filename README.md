# Snake Game 🐍

A classic, console-based Snake game written entirely in C++. 

## 📋 Table of Contents
- [About the Project](#about-the-project)
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Compilation](#compilation)
  - [Running the Game](#running-the-game)
- [Controls](#controls)
- [Contributing](#contributing)

## 📖 About the Project
This repository contains a simple, lightweight implementation of the classic retro Snake game. The entire game logic, console rendering, and input handling are bundled into a single C++ source file (`snake.cpp`), making it easy to read, compile, and learn from.

## ✨ Features
* **Classic Gameplay**: Navigate the grid, eat the fruit to grow longer, and try to beat your highest score!
* **Console-Based**: Runs natively directly in your terminal or command prompt.
* **Lightweight**: Single-file execution with no heavy external game engines required.
* **Educational**: Great for beginners looking to understand basic game loops, state management, and keyboard input in C++.

## 🚀 Getting Started

### Prerequisites
To run this game, you will need a C++ compiler installed on your system. 
* **Windows**: [MinGW](https://www.mingw-w64.org/) (GCC) or MSVC via Visual Studio.
* **Linux**: `g++` (usually pre-installed or available via `sudo apt install build-essential`).
* **Mac**: Clang (available via Xcode Command Line Tools: `xcode-select --install`).

### Compilation
Open your terminal or command prompt, navigate to the directory where you cloned or downloaded the repository, and run the following command to compile the code:

```bash
g++ snake.cpp -o snake