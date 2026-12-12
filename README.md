# DSA_CODES

C++ solutions to classic Data Structures & Algorithms problems, along with a few files used for practicing Git (commits, branches, renames).

## Problems

| File | Problem | Approach | Time | Space |
|------|---------|----------|------|-------|
| [`0_1_sort.cpp`](0_1_sort.cpp) | Sort an array of 0s and 1s | Two pointers from both ends, swapping misplaced elements | O(n) | O(1) |
| [`0_1_2.cpp`](0_1_2.cpp) | Sort an array of 0s, 1s and 2s | Dutch National Flag algorithm (three pointers: low, mid, high) | O(n) | O(1) |

### Sort 0s and 1s

Pointer `i` starts at the left and pointer `j` at the right. Move `i` forward while it points to `0`, move `j` backward while it points to `1`, and swap when both are out of place.

### Sort 0s, 1s and 2s (Dutch National Flag)

Three pointers split the array into regions:
- `[0, i)` holds 0s
- `[i, j)` holds 1s
- `(k, end]` holds 2s

Each element is placed in a single pass.

## How to Run

You need a C++ compiler such as `g++`.

```bash
git clone https://github.com/Al-Amin14/DSA_CODES.git
cd DSA_CODES

g++ 0_1_2.cpp -o sort012
./sort012

g++ 0_1_sort.cpp -o sort01
./sort01
```

## Other Files

- `index.html`: a Bootstrap practice page ("Code with Al Amin")
- `statci/`, `first_rename.txt`, `added_this.txt`: files used while practicing Git commands
