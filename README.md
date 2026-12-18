# Altair recruitment task

My submission for the Altair recruitment task: a logic problem in C++ plus written answers to the theory section.

## Contents

| File | What it is |
|---|---|
| `220041137_Sheikh_Mosheul_Akbar_LogicalTask2.cpp` | Logical task 2: builds a directed graph of letters from word pairs, then runs a depth-first search from each letter to find the largest set reachable from one start and check whether it covers `n` nodes. |
| `LogicalTask2partB_220041137.pdf` | Write-up for part B of the logical task. |
| `Theoretical Section Task 1.pdf` | Answers to the theory section. |
| `Miscalllenous.docx` | Supporting notes. |

## Running the solution

The code calls a `dbg(...)` debugging macro from my local template. To compile it on its own, add this line after the includes:

```cpp
#define dbg(...)
```

Then build and run it:

```sh
g++ -std=c++17 -O2 220041137_Sheikh_Mosheul_Akbar_LogicalTask2.cpp -o task2
./task2 < input.txt
```

The input is `n` followed by pairs of words. Each pair adds an edge from the first word's first letter to the second word's first letter.
