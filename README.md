🧠 Dholes-Inspired Optimization for Frequent Itemset Mining

📌 Overview
This project explores the use of a bio-inspired metaheuristic, Dholes-Inspired Optimization (DIO), to solve the Frequent Itemset Mining (FIM) problem.

The goal is to efficiently identify the most frequent itemsets in large transactional datasets without exhaustive search.

🚀 Key Idea
Traditional algorithms like Apriori suffer from combinatorial explosion.

This project reformulates the problem as a combinatorial optimization task and applies DIO to:

Explore the search space efficiently
Balance exploration vs exploitation
Find near-optimal solutions faster

🧬 About DIO
DIO is inspired by the cooperative hunting behavior of dholes (wild dogs):

Leadership dynamics
Communication strategies
Group hunting behavior

These mechanisms guide the search towards optimal regions.

⚙️ Methodology
Binary representation of itemsets
Fitness function based on support maximization
Boundary control + binarization
Exploration & exploitation phases

📊 Datasets
Chess dataset
RecordLink dataset

📈 Results
| Dataset    | DIO Support | Apriori Support | DIO Time | Apriori Time |
| ---------- | ----------- | --------------- | -------- | ------------ |
| RecordLink | 0.9996      | 1.0000          | 0.3s     | 10s          |
| Chess      | 0.9997      | 1.0000          | 0.6s     | 7s           |

✅ DIO achieves near-optimal results
⚡ Much faster than Apriori
📉 Stable performance across different settings

📉 Visual Analysis
Convergence curve
Execution time vs min support
DIO vs Apriori comparison
3D behavior visualization

🛠️ Tech Stack
Python
NumPy
Data Mining concepts
Metaheuristic Optimization

🎯 Conclusion
This project demonstrates that metaheuristics like DIO can:

Handle exponential search spaces
Provide efficient alternatives to classical algorithms
Scale better for large datasets

