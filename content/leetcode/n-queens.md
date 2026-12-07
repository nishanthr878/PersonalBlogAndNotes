---
title: N - Queens
date: 2026-12-07
description: The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other. Given an integer n, return all distinct solutions to the n-queens puzzle. You may return the answer in any order. Each solution contains a distinct board configuration of the n-queens' placement, where 'Q' and '.' both indicate a queen and an empty space, respectively.

tags:
  - leetcode
  - recursion
  - backtracking
problem: N - Queens
difficulty: hard
topics:
  - recursion
  - backtracking
language: java, python
time: O(n.n!)
space: O(n²)
sourceUrl: https://leetcode.com/problems/n-queens/description/
draft: false
---

### Intuition (ELI5)

Two queens can never share a row, so put exactly one queen in each row. The only question per row is which column?

Go row by row and try each column. If a square is safe, place a queen and move down. If a row has no safe square, go back up, remove the last queen, and try its next column. That is backtracking.

For n=4, with 0-indexed columns:

```bash
start
├─ row0=col0
│   ├─ row1=col2 → row2 has no safe square ✗
│   └─ row1=col3
│       └─ row2=col1 → row3 has no safe square ✗
└─ row0=col1
    └─ row1=col3
        └─ row2=col0
            └─ row3=col2  ✓ solution
```

The key trick: O(1) safety check
A queen attacks a column and two diagonals. Each diagonal has a constant ID:

```bash
   r - c   (↘ diagonals)        r + c   (↙ diagonals)

     0  -1  -2  -3               0   1   2   3
     1   0  -1  -2               1   2   3   4
     2   1   0  -1               2   3   4   5
     3   2   1   0               3   4   5   6
```

```python
class Solution:
    def solveNQueens(self, n: int) -> list[list[str]]:
        board = [["."] * n for _ in range(n)]
        cols = set()
        diag = set()
        anti = set()
        res = []

        def backtrack(r):
            if r == n:
                res.append(["".join(row) for row in board])
                return

            for c in range(n):
                if c in cols or r - c in diag or r + c in anti:
                    continue

                board[r][c] = "Q"
                cols.add(c)
                diag.add(r - c)
                anti.add(r + c)

                backtrack(r + 1)

                board[r][c] = "."
                cols.remove(c)
                diag.remove(r - c)
                anti.remove(r + c)

        backtrack(0)
        return res

```

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> res = new ArrayList<>();
        char[][] board = new char[n][n];
        for (char[] row : board) Arrays.fill(row, '.');

        backtrack(0, n, board, new boolean[n], new boolean[2 * n - 1], new boolean[2 * n - 1], res);
        return res;
    }

    private void backtrack(int r, int n, char[][] board, boolean[] cols, boolean[] diag, boolean[] anti, List<List<String>> res) {

        if (r == n) {
            List<String> snapshot = new ArrayList<>();
            for (char[] row : board) snapshot.add(new String(row));
            res.add(snapshot);
            return;
        }

        for (int c = 0; c < n; c++) {
            int d = r - c + n -1;
            int a = r + c;

            if (cols[c] || diag[d] || anti[a]) continue;

            board[r][c] = 'Q';
            cols[c] = diag[d] = anti[a] = true;

            backtrack(r + 1, n, board, cols, diag, anti, res);

            board[r][c] = '.';
            cols[c] = diag[d] = anti[a] = false;

        }
    }
}
```

### Complexity
**Search time**: commonly bounded as O(n!), since each row has fewer column choices than the one before. Counting the loop over all n columns, a looser bound is O(n · n!). Diagonal pruning makes the actual search much smaller.
**Output cost**: O(S · n²) to build S solutions.
**Extra space**: O(n²) for the board, excluding the output. The sets or arrays and recursion stack are O(n). Storing only each row's queen column would bring the total down to O(n).