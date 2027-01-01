---
title: Design add and search words Data structure
date: 2027-01-01
description: Design a data structure that supports adding new words and finding if a string matches any previously added string.
tags:
  - leetcode
  - recursion
  - dfs
  - trie
problem: Design add and search words Data structure
difficulty: medium
topics:
  - recursion
  - backtracking
language: java, python
time: O(26^d · L)
space: O(total characters stored × 26)
sourceUrl: https://leetcode.com/problems/design-add-and-search-words-data-structure/description/
draft: false
---

# A trie, with a DS for . wildchard
Intuition. Store words as paths in a letter tree. bad, dad and mad share no prefix, so they make three branches, each ending in ad.

```bash
root ─ b ─ a ─ d*
     ├ d ─ a ─ d*
     └ m ─ a ─ d*      (* = a word ends here)
```

## Python and Java implementation

```python
class WordDictionary:

    def __init__(self):
        self.root = {}
        

    def addWord(self, word: str) -> None:
        node = self.root
        for c in word:
            node = node.setdefault(c, {})

        node['$'] = True 
        

    def search(self, word: str) -> bool:
        def dfs(i, node):
            if i == len(word):
                return '$' in node

            c = word[i]
            if c == '.':
                return any(dfs(i + 1, ch) for k, ch in node.items() if k != '$')

            return c in node and dfs(i + 1, node[c])

        return dfs(0, self.root)
        


# Your WordDictionary object will be instantiated and called as such:
# obj = WordDictionary()
# obj.addWord(word)
# param_2 = obj.search(word)
```

```java
class WordDictionary {

    private static class Node {
        Node[] next = new Node[26];
        boolean end;
    }

    private final Node root = new Node();

    
    
    public void addWord(String word) {
        Node n = root;
        for (char c : word.toCharArray()) {
            if (n.next[c - 'a'] == null) {
                n.next[c - 'a'] = new Node();
            }
            n = n.next[c - 'a'];
        }
        n.end = true;
    }
    
    public boolean search(String word) {
        return dfs(word, 0, root);
    }

    private boolean dfs(String w, int i, Node n) {
        if (i == w.length()) {
            return n.end;
        }

        char c = w.charAt(i);
        if (c == '.') {
            for (Node ch : n.next) {
                if (ch != null && dfs(w, i + 1, ch)) {
                    return true;
                }
            }
            return false;
        }
        Node ch = n.next[c - 'a'];
        return ch != null && dfs(w, i + 1, ch);
    }
}

/**
 * Your WordDictionary object will be instantiated and called as such:
 * WordDictionary obj = new WordDictionary();
 * obj.addWord(word);
 * boolean param_2 = obj.search(word);
 */
```

Complexity

addWord is O(L).
search is O(L) with no dots. With dots, the worst case is O(26^d · L) for d dots, and in practice it is bounded by the number of nodes in the trie. LeetCode caps the pattern at 2 dots, so it's fine.
Space is O(total characters stored × 26) with the array children.