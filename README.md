# KBD_Task-4

# AI-Based Rock, Paper, Scissors Game

A smart, data-driven Rock, Paper, Scissors game built in Python and hosted on Google Colab.

Instead of relying purely on random choices, this AI uses a **Markov Chain (Transition Matrix)** to analyze human behavioral patterns in real time, predict the player's next move, and counter it.

---

## 🚀 Features
* **Pattern Recognition AI:** The system tracks how frequently you shift between moves (e.g., Rock → Paper) and uses the historical probability to outsmart you.
* **Dynamic Score Tracking:** Keeps a live tally of User Wins, AI Wins, and Ties.
* **Google Colab Compatible:** Run it entirely in the cloud without needing to configure complex local Python environments.

---

## 🧠 How the AI Works

Humans struggle to generate truly random sequences. This project implements a $3 \times 3$ transition matrix that dynamically counts the user's consecutive choices:




Every round, the AI looks at your last move, references the matrix to see which next move you have chosen most often in the past, predicts it using `np.argmax()`, and selects the winning counter-move.

---

## 🛠️ Step-by-Step Guide to Run

### 1. Open in Google Colab
1. Navigate to [Google Colab](https://colab.research.google.com/).
2. Create a **New Notebook**.

### 2. Add and Execute the Code
Copy the project script into a code cell and run it:

```python
import random
import numpy as np

# Core logic and game loops are executed here...
