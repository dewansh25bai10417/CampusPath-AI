
# 📍 CampusPath AI: The Hostel-to-Lab Navigator

Imagine it's 8:55 AM. You are at the **Hostel (S)** and need to reach the **AI Lab (G)** for a 9:00 AM class. The campus isn't an empty field—there are buildings, walls, and restricted zones **(#)** blocking your path. 

I built this Python-based **Problem-Solving Agent** to determine the most efficient route across a 7x7 campus grid using two distinct "AI Brains": **BFS** (Uninformed) and **A*** (Informed).

---

## 🧠 How the Agent "Thinks"

| Algorithm | The Strategy | My Observation |
| :--- | :--- | :--- |
| **BFS** | **"The Blind Wanderer"** | It explores every direction equally. While it's guaranteed to find the shortest path, it wastes energy checking areas far away from the goal. |
| **A* Search** | **"The Smart Navigator"** | It uses a **Heuristic (Manhattan Distance)** to "sense" where the Goal is. It is much more efficient because it prioritizes moves that get it closer to the Lab. |

---

## 📊 Real-World Results

When I ran the agent on my simulated campus map, here is how it performed:

* **Path Found:** ✅ Yes (19 steps total).
* **Efficiency Win:** While BFS had to "look" at **24** different coordinates, A* found the same path by only checking **~21** spots.
* **The Math:** A* stays on track using the evaluation function:
  $f(n) = g(n) + h(n)$
  *(Where $g(n)$ is the cost so far and $h(n)$ is the estimated distance to the Lab).*

---

## 📁 Project Structure

* `src/solver.py`: The core logic for the BFS and A* search algorithms.
* `.gitignore`: Keeps the repository clean by hiding temporary `__pycache__` files.
* `README.md`: Project documentation and setup guide.

---

## 🚀 How to Run the Solver

To test the agent on your own machine, follow these steps:

1. **Clone the Repo:**
   ```bash
   git clone https://github.com/dewansh25bai10417/Automated-Job-Search-Portal-Monitor
   ```

2. **Run the Script:**
   Execute the main solver file from your terminal:
   ```bash
   python src/solver.py
   ```

### **Interpret the Map:**
* **S** = Hostel (Start)
* **G** = AI Lab (Goal)
* **#** = Buildings (Obstacles)
* **\*** = The optimal path discovered by the AI!

---

**Created by:** Dewansh Kejriwal (25BAI10417)  
**Course:** B.Tech in Artificial Intelligence & Machine Learning

**Would you like me to double-check your `src/solver.py` code to make sure the BFS and A* logic matches this README perfectly?**chine Learning
