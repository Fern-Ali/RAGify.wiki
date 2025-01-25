### **Introduction to Greedy Best-First Search (GBF)**

Greedy Best-First Search (GBF) is an **informed search algorithm** that focuses on exploring paths that appear to be closest to the goal state based on a heuristic function. Unlike uninformed algorithms (e.g., BFS or DFS), GBF uses a heuristic to guide its search, which makes it faster and more efficient in some scenarios.

### **Key Features of GBF**
1. **Priority-Based Exploration**: GBF prioritizes nodes in the frontier with the **lowest heuristic value**, assuming those nodes are closer to the goal.
2. **Heuristic Function**: The heuristic is a problem-specific function that estimates the cost of reaching the goal state from a given state.
3. **Non-Optimal**: GBF does **not guarantee optimal solutions**. It focuses on speed rather than correctness in finding the lowest-cost path.
4. **Efficiency**: GBF is fast and memory-efficient compared to other algorithms, especially in large or complex environments.

---

### **GBF Search Algorithm Implementation**
The implementation of GBF closely resembles Uniform-Cost Search (UCS). The difference lies in **how priorities are assigned** when adding nodes to the frontier.

#### **Algorithm Framework**
1. Initialize the frontier as a priority queue.
2. Set the priority of each node in the frontier to its **heuristic value**.
3. Expand the node with the **smallest heuristic value**.
4. If a node is tied for the smallest heuristic value, any of the tied nodes can be chosen.
5. Repeat until the goal is found or the frontier is empty.

---

#### **Python Implementation**

Here’s an implementation of the GBF algorithm using a wrapper function for `general_search`:

```python
def greedy_best_first(env, time_limit=120, display_results=True, update_rate=None):
    """
    Perform Greedy Best-First Search.
    :param env: The environment representing the search space.
    :param time_limit: The time allowed for the search (in seconds).
    :param display_results: Whether to display the search results.
    :param update_rate: The rate at which results are updated (optional).
    :return: The result of the search from general_search.
    """
    return general_search(env, 'GBF', time_limit, display_results, update_rate)
```

This function uses the `general_search` framework to explore nodes based on their heuristic values.

---

### **Comparison of GBF and UCS**

| **Feature**                   | **GBF**                                       | **UCS**                                      |
|--------------------------------|-----------------------------------------------|----------------------------------------------|
| **Priority**                  | Heuristic value (closeness to the goal).       | Current path cost (distance from the start). |
| **Optimality**                | Not guaranteed.                               | Guaranteed to find the lowest-cost path.     |
| **Speed**                     | Faster due to focus on the heuristic.          | Slower due to exhaustive exploration.        |
| **Use Case**                  | When optimal solutions are not critical.       | When optimal solutions are required.         |

#### **Intuition**
- **GBF**: Attempts to "greedily" move toward the goal.
- **UCS**: Expands the cheapest paths step by step, ensuring all possibilities are considered.

---

### **Properties of GBF**
1. **Speed and Efficiency**: GBF is fast and uses less memory since it prioritizes exploration based on the heuristic.
2. **Heuristic Dependency**: The quality of the solution depends heavily on the heuristic's design.
3. **Non-Optimal Solutions**: GBF may miss the optimal solution, especially when the heuristic is misleading.
4. **Obstacle Navigation**: GBF can sometimes get stuck exploring suboptimal paths if it follows a heuristic that leads to unnecessary detours.

---

### **Advantages and Disadvantages**

#### **Advantages**
- Fast exploration in large environments.
- Memory-efficient compared to UCS or A*.
- Produces reasonably good solutions when the heuristic is well-designed.

#### **Disadvantages**
- Can be misled by an inaccurate heuristic.
- No guarantee of finding the optimal path.
- May explore expensive paths unnecessarily if the heuristic is not globally accurate.

---

### **When to Use GBF**
- **Complex Environments**: GBF is suitable for large and complex problems where exhaustive exploration is infeasible.
- **Approximate Solutions**: Use GBF when optimality is not critical but a reasonably good solution is needed quickly.
- **Good Heuristic Available**: It is ideal if you have a heuristic that reliably estimates the cost to the goal.

---

### **Next Steps**
In the next lesson, you will explore **A***, a search algorithm that combines the strengths of UCS and GBF. A* uses both the path cost from UCS and the heuristic from GBF to guarantee optimality while still being efficient.