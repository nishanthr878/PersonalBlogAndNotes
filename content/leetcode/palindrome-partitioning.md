---
title: Palindrome partitioning
date: 2026-11-22
description: Given a string s, partition s such that every substring of the partition is a palindrome. Return all possible palindrome partitioning of s.
tags:
  - leetcode
  - recursion
  - backtracking
  - depth first search
problem: Palindrome partitioning
difficulty: medium
topics:
  - recursion
  - backtracking
  - depth first search
language: java, python
time: O(n.2^n)
space: O(n)
sourceUrl: https://leetcode.com/problems/palindrome-partitioning/description/
draft: false
---

Intuition (ELI5): You're cutting a string with scissors. At each position you ask "where do I make the next cut?" You may only cut off a piece if that piece reads the same backwards. Take a piece, then repeat on what's left. When nothing is left, you've found one valid partition. If you hit a dead end, undo the last cut and try a different one. That is backtracking.

```bash
"aab"
├─ cut "a"  → rest "ab"
│   ├─ cut "a"  → rest "b"
│   │   └─ cut "b" → done ✔ [a,a,b]
│   └─ cut "ab" ✗ not a palindrome
├─ cut "aa" → rest "b"
│   └─ cut "b" → done ✔ [aa,b]
└─ cut "aab" ✗ not a palindrome
```

Two subsystems:

Palindrome table: dp[i][j] is true if s[i..j] is a palindrome. That holds when s[i]==s[j] and the inside dp[i+1][j-1] is also a palindrome (or the length is ≤ 2). Building it takes O(n²) once, so each check during backtracking is O(1) instead of O(n).


ELI5: You want a cheat sheet that answers "is s[i..j] a palindrome?" instantly. A word is a palindrome if its two end letters match and the middle is also a palindrome. So you build the sheet from small substrings up to bigger ones, and each bigger answer reuses a smaller one you already wrote down.

What dp[i][j] means: it is True if the substring from index i to j (inclusive) is a palindrome.

The rule

dp[i][j] = s[i] == s[j]  AND  (length ≤ 2  OR  dp[i+1][j-1])
s[i] == s[j] checks the two ends.
dp[i+1][j-1] is the middle, with both ends shaved off. It is already computed.
j - i < 2 covers length 1 ("a") and length 2 ("aa"). There is no real middle, so the ends alone decide. It also avoids reading an invalid cell, since dp[i+1][j-1] would be the empty "lower triangle", which defaults to False.

Why the loop order is i descending: dp[i][j] needs dp[i+1][j-1], which is one row down and one column left. Rows below must be finished first, so i goes from n-1 to 0.

Trace for "aab" (. = unused, j >= i only):

        j=0   j=1   j=2
        'a'   'a'   'b'
i=2 b    .     .     T     "b"  → length 1
i=1 a    .     T     F     "a" T; "ab" ends differ → F
i=0 a    T     T     F     "a" T; "aa" len 2, ends match → T; "aab" ends differ → F

The T cells are your valid cuts: a, a, b, aa. That is why the DFS only ever tries those pieces.

Longer case where the reuse shows ("abcba"): dp[0][4] asks whether a == a is true, and then looks up dp[1][3] ("bcb"). That cell asked b == b, then looked up dp[2][2] ("c"). No letters are re-scanned.

Why bother: without the table, every is_palindrome(s[start:end+1]) inside the DFS costs O(n), and the same substrings get re-checked across many branches. The table costs O(n²) once, then each check is O(1). The result is still correct either way, only slower.




DFS: from start, try every end where dp[start][end] is true, push the piece, recurse on end+1, then pop.


## Python and Java implementation
```python
class Solution:
    def partiton(self, s: str) -> list[list[str]]:
        n = len(s)
        dp = [[False] * n for _ in range(n)]

        for i in range(n-1, -1, -1):
            for j in range(i, n):
                if (s[i]==s[j] and (j -1 <  2 or dp[i+1][j-1])):
                    dp[i][j] = True


        res, path = [], []
        def dfs(start):
            if start == n:
                res.append(path[:])
                return

            for end in range(start, n):
                if dp[start][end]:
                    path.add(s[start:end+1])
                    dfs(end+1)
                    path.pop()

        dfs(0)

        return res
```

```java
class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> res = new ArrayList<>();
        List<String> path = new ArrayList<>();
        int n = s.length();
        boolean[][] dp = new boolean[n][n];

        for (int i = n -1; i >= 0; i--) {
            for (int j = i; j < n ; j++) {
                if((s.charAt(i) == s.charAt(j)) && ((j - i < 2) || (dp[i+1][j -1] == true))) {
                    dp[i][j] = true;
                }
            }
        }


        dfs(0, res, path, n, dp, s);
        return res;
    }

    public void dfs(int start, List<List<String>> res, List<String> path, int n, boolean[][]dp, String s) {
        if (start == n) {
            res.add(new ArrayList<>(path));
            return;
        }

        for(int end = start; end < n; end++) {
            if(dp[start][end] == true) {
                path.add(s.substring(start, end + 1));
                dfs(end+1, res, path, n, dp, s);
                path.remove(path.size() - 1);
            }
        }
    }


}
```

**Complexity**: Worst case is O(n · 2ⁿ). A string like "aaaa" has 2ⁿ⁻¹ partitions (8 for n=4), and each one costs O(n) to copy into the result. You can't beat that, because the output itself is that big.