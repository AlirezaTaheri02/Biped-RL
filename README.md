# 🤖 Learning to Walk: PPO-based RL for a 4-DOF Biped Robot

This repository contains my implementation of a **Proximal Policy Optimization (PPO) reinforcement learning framework** for enabling a 4-DOF biped robot to learn stable walking behaviors. Developed as an *independent research project — supplementary to my Bachelor's Thesis (2025)*.

##  Overview
Key aspects of the project:
- Implemented **PPO algorithm** in the Gymnasium environment 🧠
- Designed and tuned **reward functions and learning parameters** for stable and energy-efficient gait cycles ⚡
- Evaluated training performance via **reward convergence** and **motion stability analysis** 📊

The project demonstrates how a simulated biped robot can learn to walk autonomously through trial-and-error interactions.

## 📷 Visual Demonstrations (images + tags)

| Image file (assets/) | Tags | Caption |
|---|---:|---|
| `training_curve.png` | `PPO`, `reward`, `convergence` | Reward convergence during training — shows learning progress. |
| `walking_simulation.png` | `biped`, `gait`, `simulation`, `stable-walk` | Learned stable walking behavior of the 4-DOF biped robot. |
| `motion_analysis.png` | `kinematics`, `motion`, `stability` | Analysis of gait cycles and motion stability. |

---

### 🧠 PPO Training
Reinforcement learning using trial-and-error interactions to optimize gait.

<figure>
  <img src="assets/training_curve.png" alt="PPO Training Reward Curve" />
  <figcaption><strong>Training Reward Curve</strong> · Tags: <code>PPO</code>, <code>reward</code>, <code>convergence</code></figcaption>
</figure>

---

### ⚡ Learned Walking Behavior
Simulated robot demonstrates stable gait.

<figure>
  <img src="assets/walking_simulation.png" alt="Biped Walking Simulation" />
  <figcaption><strong>Walking Simulation</strong> · Tags: <code>biped</code>, <code>gait</code>, <code>simulation</code>, <code>stable-walk</code></figcaption>
</figure>

---

### 📊 Motion Stability Analysis

<figure>
  <img src="assets/motion_analysis.png" alt="Motion Stability Analysis" />
  <figcaption><strong>Motion Analysis</strong> · Tags: <code>kinematics</code>, <code>motion</code>, <code>stability</code></figcaption>
</figure>

---

## ⚙️ How to Run
```bash
# Install dependencies
pip install -r requirements.txt

# Run PPO training in Gymnasium environment
python train_biped.py

# Visualize learned gait
python simulate_biped.py
