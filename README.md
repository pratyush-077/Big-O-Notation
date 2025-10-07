# Big-O-Notation
# Aim

To learn how to measure the efficiency of algorithms using Big O Notation and to understand how execution time and memory requirements change with respect to input size.
# Objectives

   - To explore why algorithm analysis is important in software development.
   - To study time and space complexity of algorithms.
   - To learn about asymptotic notations (Big O, Big Ω, Big Θ).
    -To examine algorithms under best-case, worst-case, and average-case performance.
    -To compare how algorithms scale when input size increases.
   - To understand how complexity affects performance on practical applications.

# Theory

  -  An algorithm is a systematic method to solve a problem.
   - Multiple algorithms can solve the same problem, but their efficiency differs.
  -  Algorithm analysis considers:
   -  Time Complexity – growth of execution time.
 -    Space Complexity – memory usage.
   - Big O Notation generalizes performance independent of hardware.
  -  Growth classes include O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ), O(n!).
   - Best case → Ω, Average case → Θ, Worst case → O.

# Growth of Functions

  -  O(1): Constant → Accessing an array element.
  -  O(log n): Logarithmic → Binary Search.
  -  O(n): Linear → Linear Search.
  -  O(n log n): Linearithmic → Merge Sort.
  -  O(n²): Quadratic → Bubble Sort.
   - O(2ⁿ): Exponential → Recursive Fibonacci.
   - O(n!): Factorial → Traveling Salesman Problem.
# Program Summary

   - Linear Search → O(n)
    - Binary Search → O(log n)
    - Bubble Sort → O(n²)
    - Quick Sort → O(n log n) average, O(n²) worst case

# Steps in Big O Analysis

-   1. Define input size n.
-   2. Identify basic operation(s).
-   3. Count operation frequency.
-   4. Express as function of n.
-   5. Drop constants and lower terms.
-   6. Represent using asymptotic notation.

Conclusion
- 1.Big O notation provides a standard way to evaluate algorithms.
- 2.It focuses on growth rate, not actual runtime.
- 3.Efficient algorithms scale better for large inputs.
- 4.Algorithm analysis is critical for real-world applications.
