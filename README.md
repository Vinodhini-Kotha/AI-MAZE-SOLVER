# AI Maze Solver using Reinforcement Learning

This repository features an autonomous agent designed to solve grid-based mazes using **Q-Learning**, a fundamental Reinforcement Learning (RL) algorithm. Developed as a core project for my Computer Science and Engineering portfolio, this system demonstrates how an agent can learn optimal pathfinding strategies through trial, error, and reward engineering.

## 🚀 Overview
The project implements a **QLearningAgent** that interacts with a custom **Maze Environment**. The agent's goal is to navigate from a starting point (S) to a goal point (G) while avoiding walls and minimizing the number of steps taken.

### Key Technical Concepts
* **Q-Learning Algorithm**: Updates Q-values in a table based on the Bellman Equation to estimate the quality of actions in specific states.
* **Exploration vs. Exploitation**: Uses a decaying exploration rate (epsilon) to ensure the agent discovers the maze layout early on before focusing on the best-known paths.
* **Reward Engineering**: Utilizes a fine-tuned reward system (Goal: +100, Wall: -10, Step: -1) to shape the agent's behavior.
* **Grid-World Modeling**: Built using **NumPy** for efficient state-space representation and **Matplotlib** for visual trajectory tracking.

## 🛠️ Tech Stack
* **Language**: Python
* **Libraries**: 
    * **NumPy**: For matrix-based maze representation and Q-table management.
    * **Matplotlib**: For rendering the maze and plotting training performance metrics.
    * **Time**: To simulate the agent's progression through the environment.

## 📈 Performance Analysis
The project includes automated training and evaluation loops that track:
1.  **Reward per Episode**: Visualizes how the agent learns to maximize its gains over time.
2.  **Steps per Episode**: Shows the agent's convergence toward the shortest possible path.

## 📂 Project Structure
* `maze.ipynb`: The primary Jupyter Notebook containing the environment class, agent logic, and training simulations.
* `requirements.txt`: List of dependencies required to run the project.

## 🏁 Getting Started

1. **Clone the repo**:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/AI-Maze-Solver.git](https://github.com/YOUR_USERNAME/AI-Maze-Solver.git)
