# what is bubblesort:

> Bubble Sort is a simple sorting algorithm that works by repeatedly swapping adjacent elements if they are in the wrong order

# algorithm
1. Here’s the step-by-step process for implementing bubble sort in C:
2. Run two nested loops:
3. The outer loop runs from i = 0 to i < n - 1, where n is the number of elements in the list.
4. The inner loop runs from j = 0 to j < n - i - 1.
5. Compare arr[j] and arr[j + 1]:
6. If arr[j] is greater than arr[j + 1], swap their positions.
7. Otherwise, continue to the next iteration.
8. Repeat this process until the entire list is sorted.