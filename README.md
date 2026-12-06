
# Data Structures and Algorithms

This repository contains my implementations of data structures and algorithms in Python as part of my university coursework and self-study.

The main goal of this repository is to strengthen my understanding of fundamental computer science concepts, improve my problem-solving skills, and practice implementing algorithms from scratch.

## Sorting Algorithms

Currently, this repository focuses on sorting algorithms.

The following algorithms have been implemented:

| Algorithm | Best Time | Average Time | Worst Time | Space Complexity |
|---|---|---|---|---|
| Counting Sort | O(n + k) | O(n + k) | O(n + k) | O(n + k) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |

Where:
- `n` is the number of elements.
- `k` is the maximum value in the input plus one (for Counting Sort).

## Usage

All algorithms are implemented in Python and can be used without installing any external libraries.

Example:

```python
from sorting_algorithms import insertion_sort

numbers = [5, 2, 8, 1, 9, 3]

sorted_numbers = insertion_sort(numbers)

print(sorted_numbers)
# Output: [1, 2, 3, 5, 8, 9]
```

**Note:** Insertion Sort, Bubble Sort, and Selection Sort modify the original list in place. Counting Sort and Merge Sort return a new sorted list.

Counting Sort currently supports non-negative integers and requires a non-empty input list. Merge Sort also currently expects a non-empty input list.

## Project Structure

- `sorting_algorithms.py`: Contains the Python implementations of sorting algorithms.
- `sorting_algorithms.ipynb`: Jupyter Notebook for experimenting with and exploring sorting algorithms.

## Technologies

- Python
- Jupyter Notebook

## Future Plans

This repository is an ongoing learning project. More topics and implementations will be added over time, including:

- Additional Sorting Algorithms
- Searching Algorithms
- Linked Lists
- Stacks and Queues
- Trees and Binary Search Trees
- Graphs
- Other fundamental Data Structures and Algorithms

## About

This project is part of my journey to build a stronger foundation in Computer Science, particularly in Data Structures and Algorithms.
