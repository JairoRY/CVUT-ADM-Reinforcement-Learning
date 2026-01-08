# Reinforcement Learning: Multi-Armed Bandits

This repository contains materials for the study and simulation of the Multi-Armed Bandit (MAB) problem. This project was developed as part of the Data Mining Algorithms (ADM) course at the Czech Technical University (CVUT) in Prague, during an academic exchange from the Universitat Politècnica de Catalunya (UPC).

The primary focus of this tutorial is to simulate the classic exploration-exploitation trade-off using online reinforcement learning methods. Unlike typical offline data mining tasks, this project utilizes simulations to observe how an agent learns to maximize rewards over time.

## Project Structure

The repository consists of the following file:

* **10_multi_armed_bandit_en.ipynb**: The main Jupyter Notebook containing the simulation environment, implementation of selection strategies, and visualization of the agent's performance.

## Getting Started

### Prerequisites

To run the simulation, you will need a Python environment with the following libraries:

```bash
pip install numpy matplotlib jupyter

```

### Usage

1. **Clone the repository:**
```bash
git clone https://github.com/JairoRY/CVUT-ADM-Reinforcement-Learning.git
cd CVUT-ADM-Reinforcement-Learning

```


2. **Launch the Jupyter Notebook:**
```bash
jupyter notebook 10_multi_armed_bandit_en.ipynb

```



## Simulation Overview

The project simulates a scenario where an agent must choose between  different actions (arms), each providing a reward from a hidden probability distribution.

Key concepts implemented in the notebook include:

* **The MAB Environment**: A class-based simulation of a slot machine where each arm has a true value () sampled from a normal distribution.
* **Exploration vs. Exploitation**: Implementing strategies to balance trying new actions to gather information (exploration) and choosing the best-known action to maximize immediate reward (exploitation).
* **Action-Value Estimation**: Tracking the estimated value of each arm based on the rewards received during the simulation.
* **Online Learning**: Observing the agent's behavior as it interacts with the environment in real-time, rather than learning from a pre-existing static dataset.
