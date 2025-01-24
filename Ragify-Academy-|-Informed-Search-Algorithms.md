### Informed Search Algorithms: A Guided Introduction

In this lesson, we'll explore **informed search algorithms**, focusing on how they leverage global information about the environment to guide searches efficiently toward a goal. We'll also introduce **heuristics**, the key tool that makes informed search possible.

---

### **Limitations of Uninformed Search**
Uninformed search algorithms (e.g., Breadth-First Search (BFS), Depth-First Search (DFS), and Uniform-Cost Search (UCS)) are general-purpose methods that explore the search space without leveraging knowledge about the goal. Here's why this limits their performance:

1. **High Memory and Time Costs**:
   - BFS explores all paths of increasing length and can consume large amounts of memory to store the search frontier.
   - UCS finds the optimal path but can take an impractical amount of time for problems with many states or high branching factors.

2. **No Direction Toward the Goal**:
   - These algorithms only consider the current state and possible actions, ignoring information about the goal state.
   - BFS, for example, may waste time exploring paths that move further from the goal.

**Key Insight**: Without guidance, uninformed search lacks efficiency. What if we could prioritize paths leading toward the goal?

---

### **Introduction to Informed Search**
Informed search algorithms overcome these limitations by using **global knowledge** about the environment. They incorporate:
- **Goal Awareness**: Knowledge of the goal state or location.
- **Heuristic Function**: A function that estimates the cost to reach the goal from a given state.

This allows the algorithm to focus on paths that are **likely to lead to the goal**, improving efficiency.

#### **Two Popular Informed Search Algorithms**:
1. **Greedy Best-First Search**:
   - Prioritizes states that appear closest to the goal (based solely on the heuristic value).
   - Fast but may not find the optimal solution.
   
2. **A* Search (A-Star)**:
   - Combines heuristic estimates with the cost to reach the current state, balancing exploration and exploitation.
   - Guaranteed to find the optimal solution if the heuristic is admissible.

---

### **Developing Heuristics**
A **heuristic** is a method of estimating the cost to reach the goal from a given state. Key properties of heuristics include:

1. **Admissibility**:
   - A heuristic is admissible if it **never overestimates** the true cost to reach the goal.
   - Example: In a grid-based pathfinding problem, the straight-line (Euclidean) distance is an admissible heuristic.

2. **Custom Design**:
   - Heuristics must be tailored to the specific problem.
   - For example:
     - **Route Planning**: Use straight-line distance to the goal.
     - **N-Puzzle**: Use the number of misplaced tiles or Manhattan distance.

3. **Quality of Heuristic**:
   - Better heuristics lead to faster searches.
   - Developing good heuristics often requires domain expertise and intuition.

---

### **Informed vs. Uninformed Search**

| Feature                      | Uninformed Search               | Informed Search                    |
|------------------------------|----------------------------------|-------------------------------------|
| **Knowledge**                | No global knowledge of the goal | Incorporates goal information       |
| **Efficiency**               | Explores all possibilities      | Prioritizes paths likely to succeed |
| **Optimality**               | BFS/UCS guarantees optimality   | A* guarantees optimality            |
| **Heuristic Requirement**    | Not needed                     | Requires a heuristic                |

#### When to Use Uninformed Search:
- No heuristic is available or feasible.
- Limited information about the environment (e.g., a robot navigating a maze with only local sensor data).

#### When to Use Informed Search:
- A heuristic can be developed.
- The problem allows access to global information (e.g., solving a maze with a bird’s-eye view).

---

### **Why A* is Powerful**
The **A* search algorithm** combines:
- **g(n)**: The cost to reach the current state from the start state.
- **h(n)**: The heuristic estimate to the goal.

It evaluates states based on **f(n) = g(n) + h(n)**, ensuring that it balances exploring low-cost paths and paths that lead toward the goal.

If the heuristic is **admissible**, A* guarantees finding an optimal solution. This makes it one of the most widely used search algorithms in AI.

---

### Example: Pathfinding in a Maze

1. **Uninformed Search**:
   - BFS explores every possible path from start to finish.
   - UCS finds the shortest-cost path but evaluates all paths with the same cost incrementally.

2. **Informed Search**:
   - Greedy best-first search prioritizes states closest to the goal (e.g., based on Manhattan distance).
   - A* search uses both path cost and heuristic distance to systematically find the optimal path.

---

### **Conclusion**
Informed search algorithms like Greedy Best-First Search and A* offer significant advantages over uninformed algorithms, provided that a good heuristic is available. They are faster, more efficient, and often necessary for solving complex problems. However, informed search relies heavily on the quality of the heuristic and the availability of global knowledge.

Next steps:
- Dive deeper into A*'s mechanics.
- Learn how to implement heuristics for specific problems like the N-Puzzle or Traveling Salesman Problem.