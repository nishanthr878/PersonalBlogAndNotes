---
title: Print in Order
date: 2027-01-01
description: Print in Order using concurrency
tags:
  - leetcode
  - threads
  - concurrency
problem: Print in Order
difficulty: easy
topics:
  - threads
  - concurrency
language: java, python
time: N A
space: N A
sourceUrl: https://leetcode.com/problems/print-in-order/description/
draft: false
---

Two gates that start closed: each thread waits at its gate until the previous one opens it. I'll stress-test both versions before giving them to you.

```bash
Thread A:  first() ──opens──┐
                          [gate 1]
Thread B:  ....waits......──┴─> second() ──opens──┐
                                                [gate 2]
Thread C:  ....waits............................──┴─> third()
```


```java
import java.util.concurrent.CountDownLatch;

class Foo {

    private final CountDownLatch firstDone = new CountDownLatch(1);
    private final CountDownLatch secondDone = new CountDownLatch(1);

    public void first(Runnable printFirst) throws InterruptedException {
        // printFirst.run() outputs "first". Do not change or remove this line.
        printFirst.run();
        firstDone.countDown();
    }

    public void second(Runnable printSecond) throws InterruptedException {
        firstDone.await();
        // printSecond.run() outputs "second". Do not change or remove this line.
        printSecond.run();
        secondDone.countDown();
    }

    public void third(Runnable printThird) throws InterruptedException {
        secondDone.await();
        // printThird.run() outputs "third". Do not change or remove this line.
        printThird.run();
    }
}
```

```python
import threading

class Foo:
    def __init__(self):
        self.first_done = threading.Event()
        self.second_done = threading.Event()


    def first(self, printFirst: 'Callable[[], None]') -> None:
        # printFirst() outputs "first". Do not change or remove this line.
        printFirst()
        self.first_done.set()


    def second(self, printSecond: 'Callable[[], None]') -> None:
        self.first_done.wait()
        # printSecond() outputs "second". Do not change or remove this line.
        printSecond()
        self.second_done.set()


    def third(self, printThird: 'Callable[[], None]') -> None:
        self.second_done.wait()
        # printThird() outputs "third". Do not change or remove this line.
        printThird()
```

CountDownLatch is a gate with a counter on it. Threads calling await() are stuck while the counter is above 0. At 0 the gate opens.

new CountDownLatch(1) sets the counter to 1, so one signal opens it.

firstDone.countDown() lowers the counter by 1. Here that takes it from 1 to 0 and wakes every thread waiting on firstDone.

```bash
new CountDownLatch(1)    count = 1   [ CLOSED ]
B: firstDone.await()     count = 1   B sleeps at the gate
A: print "first"
A: firstDone.countDown() count = 0   [ OPEN ] → B wakes
anyone: await() later    count = 0   passes immediately
```