---
title: Letter combinations of phone number
date: 2026-11-27
description: Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order. A mapping of digits to letters (just like on the telephone buttons) is given below. Note that 1 does not map to any letters.
tags:
  - leetcode
  - recursion
  - backtracking
problem: Letter combinations of phone number
difficulty: medium
topics:
  - recursion
  - backtracking
language: java, python
time: O(4ⁿ · n)
space: O(n)
sourceUrl: https://leetcode.com/problems/letter-combinations-of-a-phone-number/
draft: false
---

Intuition: Each digit is a slot, and each slot has 3 or 4 letters you can put in it. You fill slots left to right. At each slot you try every letter, go deeper, and when you reach the end you write down the word. Then you step back and try the next letter. That's backtracking.

```bash
digits = "23"
                 ""
        /         |         \
      "a"        "b"        "c"       ← digit 2: abc
     / | \      / | \      / | \
   ad ae af   bd be bf   cd ce cf     ← digit 3: def  (leaves = answers)
```

The tree is len(digits) levels deep, and each level branches by 3 or 4. So the answer count is the product of the letter counts, e.g. "7979" gives 4·4·4·4 = 256.

### Python and Java Implementation

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if len(digits) == 0:
            return []

        phone = {
            "2" : "abc",
            "3" : "def",
            "4" : "ghi",
            "5" : "jkl",
            "6" : "mno",
            "7" : "pqrs",
            "8" : "tuv",
            "9" : "wxyz"
        }

        res, path = [], []

        def backtrack(i):
            if i == len(digits):
                res.append("".join(path[:]))
                return

            for ch in phone[digits[i]]:
                path.append(ch)
                backtrack(i + 1)
                path.pop()

        backtrack(0)
        return res
```

```java
class Solution {
    List<String> res = new ArrayList<>();
    List<Character> path = new ArrayList<>();

    public List<String> letterCombinations(String digits) {
        if (digits.length() == 0) {
            return res;
        }

        HashMap<Character, String> phone = new HashMap<>(Map.of(
            '2', "abc",
            '3', "def",
            '4', "ghi",
            '5', "jkl",
            '6', "mno",
            '7', "pqrs",
            '8', "tuv",
            '9', "wxyz"));
       


        backtrack( 0,  digits, res, path, phone);
        return res;
    }

    public void backtrack(int i, String digits, List<String> res, List<Character> path, HashMap<Character, String> phone) {
        if (i == digits.length()) {
            StringBuilder sb = new StringBuilder();
            for (char c : path) {
                sb.append(c);
            }
            res.add(sb.toString());
            return;
        }

        for (char ch : phone.get(digits.charAt(i)).toCharArray()) {
            path.add(ch);
            backtrack(i+1, digits, res, path, phone);
            path.remove(path.size() -1);
        }

    }
}
```

Complexity: Time is O(4ⁿ · n), where n is the number of digits. There are up to 4ⁿ outputs and each costs O(n) to build as a string. Extra space is O(n) for the recursion stack and path, not counting the output.

### goths

In the above java solution, the string builder can be rewritter using java streams.

```java
StringBuilder sb = new StringBuilder();
    for (char c : path) {
        sb.append(c);
    }
    res.add(sb.toString());
```

```java
if (i == digits.length()) {
    res.add(path.stream().map(String::valueOf).collect(Collectors.joining()));
    return;
}
```
The above code breakdown
```java
// 1. Convert the ArrayList<Character> into a Stream of Characters
Stream<Character> charStream = path.stream();

// 2. Transform each Character ('a', 'd') into a String ("a", "d")
Stream<String> stringStream = charStream.map(c -> String.valueOf(c));

// 3. Glue all the Strings together into one single String ("ad")
String combined = stringStream.collect(Collectors.joining());

// 4. Add the final String ("ad") to your result list
res.add(combined);
```