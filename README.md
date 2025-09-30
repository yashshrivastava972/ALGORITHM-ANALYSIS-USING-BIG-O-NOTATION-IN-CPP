# Aim: Algorithm Analysis using Big O Notation.

# Tool: VS CODE.

# Theory: 

## Objective:

To understand how to analyze the efficiency of algorithms using Big O notation.

To compare the time complexity of different algorithms.

## Algorithm Analysis:

Algorithm analysis measures the efficiency of an algorithm in terms of time and space.

Helps in predicting performance for large inputs.

## Big O Notation:

Big O notation expresses the upper bound of an algorithm’s growth rate.

Focuses on how the execution time or memory usage scales with input size n.

Ignores constant factors and lower-order terms.

## Common Time Complexities:

| Complexity | Example Algorithm           | Description                            |
| ---------- | --------------------------- | -------------------------------------- |
| O(1)       | Accessing array element     | Constant time regardless of input size |
| O(log n)   | Binary Search               | Reduces problem size by half each step |
| O(n)       | Linear Search               | Checks each element once               |
| O(n log n) | Quick Sort, Merge Sort      | Divide-and-conquer sorting             |
| O(n²)      | Bubble Sort, Insertion Sort | Nested loops over input                |
| O(2^n)     | Recursive Fibonacci (naive) | Exponential growth                     |

## Analysis Steps:

Identify basic operations (comparisons, swaps, arithmetic operations).

Count the number of operations relative to input size n.

Express the growth rate using Big O notation.

## Practical Example:

### Linear Search (Array of size n):

for(int i=0; i<n; i++){
    if(arr[i] == key)
        return i;
}

Analysis:

Best case: O(1) (first element matches)

Worst case: O(n) (element not found or last element)

### Bubble Sort (Array of size n):

for(int i=0; i<n-1; i++){
    for(int j=0; j<n-i-1; j++){
        if(arr[j]>arr[j+1])
            swap(arr[j], arr[j+1]);
    }
}

Analysis:

Nested loops → O(n²)

Inefficient for large arrays

# Conclusion:

Big O notation provides a standard way to compare algorithms based on time and space efficiency.

Helps in selecting the most suitable algorithm for a given problem and dataset size.

Understanding algorithm complexity is crucial for optimizing programs and handling large datasets efficiently.
