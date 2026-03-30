# 🧠 Q-Learning on Cliff Walking (Reinforcement Learning)

## 📌 Overview

This project implements **Q-Learning**, a model-free reinforcement learning algorithm, on the **Cliff Walking environment** using the `gymnasium` library.

The agent learns to navigate from the start position to the goal while avoiding the cliff and minimizing penalties.

---

## 🎯 Objective

* Learn optimal policy using **Q-learning**
* Maximize cumulative reward
* Find the shortest and safest path to the goal

---

## 🏞️ Environment: CliffWalking-v0

* Grid size: **4 × 12 (48 states)**
* Actions: **4 (Up, Down, Left, Right)**
* Start: Bottom-left
* Goal: Bottom-right
* Cliff: Bottom row (falling gives large penalty)

---

## ⚙️ Algorithm: Q-Learning

Update rule:

Q(s, a) ← Q(s, a) + α [ r + γ max Q(s', a') − Q(s, a) ]

Where:

* α (alpha): Learning rate
* γ (gamma): Discount factor
* r: Reward
* s': Next state

---

## 🔧 Hyperparameters

| Parameter           | Value |
| ------------------- | ----- |
| Learning Rate (α)   | 0.5   |
| Discount Factor (γ) | 0.99  |
| Epsilon (ε)         | 0.1   |
| Episodes            | 500   |

---

## 🎮 Exploration Strategy

Uses **ε-greedy policy**:

* With probability ε → random action (exploration)
* Otherwise → best action from Q-table (exploitation)

---

## 🏃 Training Process

1. Initialize Q-table with zeros
2. For each episode:

   * Reset environment
   * Select action using ε-greedy
   * Take action → observe reward & next state
   * Update Q-value
3. Repeat until convergence

---

## 📊 Results

* Agent learns optimal path over time
* Episode rewards improve as training progresses
* Final policy avoids cliff and reaches goal efficiently

---

## 🎥 Visualization

The trained agent is visualized using:

* `render_mode="rgb_array"`
* Matplotlib animation

---

## 🧪 Requirements

Install dependencies:

```bash
pip install gymnasium matplotlib numpy
```

---

## 🚀 How to Run

1. Open the notebook in **Google Colab**
2. Run all cells step-by-step
3. Observe training logs
4. Watch final agent animation

---

## 📁 Project Structure

* Q-learning implementation
* Training loop
* Visualization module

---

## 💡 Key Concepts Learned

* Reinforcement Learning basics
* Q-Learning algorithm
* Exploration vs Exploitation
* Value updates using Bellman equation

---

## ⚠️ Notes

* Uses `CliffWalking-v0` (v1 may not exist in some versions)
* Rendering uses `rgb_array` for compatibility with Colab

## ⭐ Future Improvements

* Compare with SARSA
* Add reward plotting graph
* Tune hyperparameters
* Extend to Deep Q-Learning (DQN)

---
