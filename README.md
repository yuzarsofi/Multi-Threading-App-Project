# Multithreaded Game Engine (C++ / Windows API)

**Course:** Operating Systems  
**Project:** Multithreaded Game Loop & Engine  
**Language:** C++ (MinGW)

## 📖 Project Overview
This project is a high-performance terminal-based game engine built from scratch using the **Windows API**. It demonstrates core Operating System concepts including **Multithreading, Synchronization (Mutexes), Race Condition Handling, and Shared Memory Management**.

Unlike a standard single-threaded program, this engine splits tasks into 4 concurrent threads, ensuring that the rendering speed (FPS) is independent of the game logic and input processing.

## 🎮 How to Play

* **Objective:** Collect all Gold (`$`) to advance to the next level.
* **Enemies:**
    * `C`: **Chasers** (Smart AI) - They hunt you down.
    * `e`: **Wanderers** (Random AI) - They move unpredictably.
* **Items:**
    * `+`: **Shield** - Grants temporary invincibility.
    * `?`: **Time Freeze** - Freezes enemies for 3 seconds.
* **Controls:**
    * `W`, `A`, `S`, `D`: Move Player (`P`)
    * `Q`: Quit Game

## ⚙️ Compilation & Running

This project uses standard C++ libraries and the Windows API (`<windows.h>`). It requires a Windows environment.

### Using MinGW (g++):
1.  Open your terminal in the project folder.
2.  Run the compile command:
    ```bash
    g++ GAME_LOOP.cpp -o game.exe
    ```
3.  Run the executable:
    ```bash
    .\game.exe
    ```

## 🏗️ System Architecture

The engine uses a **Shared Memory Model** guarded by a `CRITICAL_SECTION` to prevent Race Conditions.

| Thread ID | Name | Function | Frequency |
| :--- | :--- | :--- | :--- |
| **Thread 1** | `inputThread` | Captures non-blocking user input (WASD). | Interrupt-based |
| **Thread 2** | `physicsThread` | Updates positions, checks collisions, manages timers. | ~60 Hz |
| **Thread 3** | `aiThread` | Calculates enemy pathfinding logic. | Variable |
| **Thread 4** | `renderThread` | Draws the frame buffer to the console & calculates FPS. | ~30 Hz |

## 🚀 Key OS Concepts Implemented

1.  **Concurrency:** 4 independent threads running simultaneously via `CreateThread`.
2.  **Synchronization:** Used `CRITICAL_SECTION` to ensure **Mutual Exclusion**. This prevents the Renderer from reading the map while the Physics thread is modifying it (solving the Race Condition).
3.  **Deadlock Avoidance:** implemented a **Coarse-Grained Locking** strategy (single Global State lock) to ensure no circular wait conditions can occur.
4.  **Performance Measurement:** The Render thread includes a real-time **FPS Counter** to measure throughput.
5.  **I/O Optimization:** Implemented **Double Buffering** (building the frame in a string buffer) and used `SetConsoleCursorPosition` instead of `system("cls")` for flicker-free rendering.

## 📸 Screenshots

    
![alt text](<Ekran görüntüsü 2026-01-12 183102-1.png>)
![alt text](<Ekran görüntüsü 2026-01-12 223218-1.png>)
![alt text](<Ekran görüntüsü 2026-01-12 223322-1.png>)

## 📝 License
This project is for educational purposes.