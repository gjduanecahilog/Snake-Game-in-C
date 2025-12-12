# 🐍 Simplified C Console Snake Game

This is a turn-based implementation of the classic Snake game, written in the C programming language for console environments (Terminal/Command Prompt).

### ⚠️ Important Note on Gameplay

This version uses standard C input (`scanf`), which means the game **will wait for you to press the Enter key** after typing a direction (W, A, S, or D) before the snake moves. This makes it turn-based rather than a smooth, real-time experience, but ensures cross-platform compatibility without external libraries.

## 🚀 Setup and Compilation

To compile and run this game, you need a C compiler (like **GCC**) installed on your system.

### Step 1: Save the Code

Save the C source code for the Snake game into a file named `snake.c`.

### Step 2: Compile the Program

Open your terminal and use the following command to compile the source code:

```bash
gcc snake.c -o snake
