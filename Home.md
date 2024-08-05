# BissantiSort

BissantiSort is an innovative sorting algorithm that combines the benefits of PowerSort and TimSort to optimize the sorting of partially ordered arrays. This algorithm was developed by Roberto Bissanti.

## Key Features

- **Time Complexity**: O(n) in the best case, O(n log n) in the worst and average cases.
- **Space Complexity**: O(n).
- **Stability**: Maintains the relative order of equal elements.
- **Adaptability**: Excellent with partially ordered data.

For more details on the functioning and implementation, refer to the sections below.

# BissantiSort

BissantiSort is an innovative sorting algorithm that combines the benefits of PowerSort and TimSort to optimize the sorting of partially ordered arrays. This algorithm was developed by Roberto Bissanti.

## Key Features

- **Time Complexity**: O(n) in the best case, O(n log n) in the worst and average cases.
- **Space Complexity**: O(n).
- **Stability**: Maintains the relative order of equal elements.
- **Adaptability**: Excellent with partially ordered data.

For more details on the functioning and implementation, refer to the sections below.

## Project Structure

```plaintext
BissantiSort/
├── include/
│   └── bissanti_sort.h
├── src/
│   └── bissanti_sort.c
├── test/
│   └── test_bissanti_sort.c
├── README.md
└── LICENSE
```
---

## Implementation

### Description

BissantiSort detects runs (ordered sequences) within the array and uses a combination of PowerSort and TimSort to efficiently sort and merge these runs. The algorithm leverages the efficiency of PowerSort in detecting and sorting runs, combined with the optimization of TimSort for partially ordered data.

### Project Files

1. **include/bissanti_sort.h**: Header file for the BissantiSort algorithm.
2. **src/bissanti_sort.c**: Implementation file for the BissantiSort algorithm.
3. **test/test_bissanti_sort.c**: Test file for verifying the correctness and performance of the BissantiSort algorithm.

---

## Usage

### Compilation

To compile the algorithm, use the following commands:

```sh
gcc -o test_bissanti_sort test/test_bissanti_sort.c src/bissanti_sort.c
```

### Execution

To run the algorithm, use the following commands:

```sh
./bissanti_sort
./test_bissanti_sort
```

### Code Example

```c
#include <stdio.h>
#include "include/bissanti_sort.h"

int main() {
    int array[] = {9, 10, 12, 14, 27, 4, 3, 1, 7, 5, 6, 2, 8};
    int length = sizeof(array) / sizeof(array[0]);

    printf("Original Array: ");
    for (int i = 0; i < length; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");

    bissantiSort(array, length);

    printf("Sorted Array: ");
    for (int i = 0; i < length; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");

    return 0;
}
```

### API

```c
void bissantiSort(int* array, int length);
```

### Testing

We have included some test files to verify the effectiveness of the algorithm. To run the tests, use the following command:

```sh
./test_bissanti_sort
```

### Contribution

Contributions are welcome! Feel free to fork the project, open issues, and submit pull requests.

### License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for more details.

### Author

Roberto Bissanti  
roberto.bissanti@gmail.com

Alessandro Bissanti
alessandro.bissanti@gmail.com

---

## Advanced Details

### Detailed Algorithm Steps

**1. Detecting Runs**:
- The algorithm starts by detecting runs within the array using the `detectRuns` function.

**2. Sorting Runs**:
- Each detected run is sorted using Insertion Sort to prepare for merging.

**3. Merging Runs**:
- Runs are merged using a modified version of Merge Sort, with special conditions to optimize for partially ordered data.

### Functions

- `RunList detectRuns(int* array, int length)`: Identifies runs in the given array.
- `void insertionSort(int* array, int left, int right)`: Sorts a segment of the array using Insertion Sort.
- `void merge(int* array, int start, int mid, int end)`: Merges two sorted segments of the array.
- `int calculatePower(Run run)`: Calculates the power (length) of a run.
- `int shouldMerge(Run run1, Run run2, int totalRuns)`: Determines whether two runs should be merged based on their power.
- `void mergeRuns(int* array, RunList* runList)`: Merges all detected runs in the array.
- `void bissantiSort(int* array, int length)`: Main function to sort the array using BissantiSort.

### Example

Below is an example of the BissantiSort algorithm in action:

```c
#include <stdio.h>
#include "include/bissanti_sort.h"

int main() {
    int array[] = {9, 10, 12, 14, 27, 4, 3, 1, 7, 5, 6, 2, 8};
    int length = sizeof(array) / sizeof(array[0]);

    printf("Original Array: ");
    for (int i = 0; i < length; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");

    bissantiSort(array, length);

    printf("Sorted Array: ");
    for (int i = 0; i < length; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");

    return 0;
}
```

---

## FAQ

**What is the main advantage of BissantiSort?**

BissantiSort leverages the strengths of PowerSort and TimSort to handle partially ordered data efficiently, making it very adaptable for various datasets.

**Is BissantiSort stable?**

Yes, BissantiSort is a stable sorting algorithm, meaning it maintains the relative order of equal elements.

**How can I contribute to BissantiSort?**

Contributions are welcome! Fork the repository, create a new branch, make your changes, and submit a pull request. For any questions or issues, feel free to open an issue on GitHub.

**What license is BissantiSort distributed under?**

BissantiSort is distributed under the GNU General Public License v3.0. For more details, see the [LICENSE](LICENSE) file in the repository.

---

## References

- [Timsort: A very fast, O(n log n), stable sorting algorithm built for the real world](https://svn.python.org/projects/python/trunk/Objects/listsort.txt)
- [PowerSort: A sorting algorithm that merges powers](https://arxiv.org/abs/1701.08334)
- [Merge Sort: A detailed tutorial with implementation in C/C++](https://www.geeksforgeeks.org/merge-sort/)

By following these steps, you can successfully document and publicize your algorithm, ensuring that it is well-documented and tested.
