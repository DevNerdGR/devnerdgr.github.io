---
title: "Cool stuff to try with your badge"
date: 2026-11-16 +0800
categories: [BlahajCTF2026 Hardware Badge]
tags: [hardware, blahaj-ctf]
---

> For purposes of the CTF, the information contained here may help you become more familiar with using the badge. However, it will not aid directly in solving the challenges. 

![The hardware badge](/assets/blahajctf-26-hardware-badge/stuffToTry/badge-physical.jpg)

## Introduction
This page introduces some fundamental/interesting circuits you can try building on your badge!

<details markdown="1">
<summary><b>A primer on digital logic</b></summary>

### A primer on digital logic

In digital logic, information is represented using discrete binary signals (i.e. `1` or `0`, low or high, true or false). Each unit of information is called a 'bit'. Logic gates take in bits and perform logical operations to produce a single output bit. For example, the behaviour of the `AND` gate is shown below, represented as a truth table.

| `A` | `B` | `A AND B` |
|:-:|:-:|:-------:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Truth tables of `OR`:

| `A` | `B` | `A OR B` |
|:-:|:-:|:-:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Truth tables of `NOT`:

| `A` | `NOT A` |
|:-:|:-:|
| 0 | 1 |
| 1 | 0 |

</details>

<details markdown="1">
<summary><b>Conventions</b></summary>

### Conventions
The following conventions will be used throughout this article:
- `.` to represent `AND`. For example `A.B` represents `A AND B`
- `+` to represent `OR`. For example `A+B` represents `A OR B`
- `'` to represent `NOT`. For example `A'` represents `NOT A`
- `^` to represent `XOR`. For example `A^B` represents `A XOR B`
- The order of operations is `NOT` (highest priority) > `AND` > `XOR` > `OR`
- Similar to arithmetic, brackets can be used to denote order of operations

A logic circuit may be expressed as an equation using the above conventions: `W = (A+B)' + C'.D'`. In this case `W` is the output while `A`, `B`, `C`, `D` are inputs.

</details>

## Basics
In digital logic, a **complete set** refers to a set of logic gates that can be combined to build any possible Boolean function. One such example is the set of {`AND`, `OR`, `NOT`}.

### 1. `XOR` using only {`AND`, `OR`, `NOT`} gates
The exclusive or function, or `XOR`, is a Boolean function that takes two inputs `A` and `B` and operates based on the following truth table:

| `A` | `B` | `A XOR B` |
|:-:|:-:|:-------:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Can you implement an `XOR` gate using only {`AND`, `OR`, `NOT`} gates?

<details markdown="1">
<summary><i>Solution</i></summary>
<hr>


Let `W` = `A` `XOR` `B`. By inspecting the truth table, we can see that there are two cases where `W` is `1` (aka "true" or "high" or "on") - the first case being when `A` is `1` and `B` is `0`, and the second case being when `A` is `0` and `B` is `1`.

Based on this observation, we can formulate a set of conditionals to "check" when the condition is met. Intuitively, we can say that `W` is `1` when (`A` = `1` and `B` = `0`) or when (`A` = `0` and `B` = `1`).

To check for the first case, we can express it in terms of a **Boolean expression**: `A . B'` (`A AND NOT(B)`). Take a moment to make sure you understand why this expression checks for `A` = `1` and `B` = `0`! Similarly, `A' . B` checks for `A` = `0` and `B` = `1`.

The next step is rather simple, you just need to combine your two cases together into one expression, yielding `W = (A.B') + (A'.B)`. Yay! This is an expression of the `XOR` function using only {`AND`, `OR`, `NOT`} gates! _Note: this expression is in a form known as "sum-of-products", or "SOP" for short._ 

The final step is to wire up the circuit in your hardware badge and test it!

<hr>

</details>

### 2. Fun with `NAND` and `NOR`
Apart from the complete set introduced above, there are also some logic gates which form a complete set on their own (they are also known as universal gates). An example is the `NAND` gate, which is just an `AND` gate with `NOT` applied to its output. Similarly, a `NOR` gate is an `OR` gate with `NOT` applied to its output.

To build a `NAND`/`NOR` gate, connect the output of an `AND`/`OR` gate to a `NOT` gate.

Can you prove that {`NAND`} is a complete set? Since we know that {`AND`, `OR`, `NOT`} is a complete set, if we can implement {`AND`, `OR`, `NOT`} using only `NAND` gate(s), we can show that {`NAND`} is indeed a complete set. 

This might be tricky but take some time to think it through before revealing the solution! You can build the circuits and tinker with them as well to get an intuition for the behaviour of different circuits!

<details markdown="1">
<summary><i>Solution</i></summary>

<hr>


<img src="/assets/blahajctf-26-hardware-badge/stuffToTry/nand_universal_gates.png" alt="NAND exercise solution" style="background-image: linear-gradient(to right, #e3e9f0, #c3cfdc); padding: 12px; border-radius: 8px;">

<hr>

</details>

What about `NOR`? Try the same exercise but using only `NOR` gates.

<details markdown="1">
<summary><i>Solution</i></summary>

<hr>


<img src="/assets/blahajctf-26-hardware-badge/stuffToTry/nor_universal_gates.png" alt="NOR exercise solution" style="background-image: linear-gradient(to right, #e3e9f0, #c3cfdc); padding: 12px; border-radius: 8px;">

<hr>


</details>

## Slightly more complicated circuits
Since we have a complete set available on the hardware badge, we should in theory be able to implement **any** Boolean function. We are however limited by the fact that there is only a finite number of each gate on the board (8 `AND`, 8 `OR`, 8 `NOT` gates).

### 3. 3-input majority circuit
A 3-input majority circuit outputs `1` whenever at least two of its 3 inputs (`A`, `B`, `C`) are `1`. Otherwise, the circuit outputs `0`.

Can you implement the 3-input majority function on your badge?

<details markdown="1">
<summary><i>Solution</i></summary>
<hr>


Let the output of the 3-input majority circuit be `W`. The SOP expression for `W` is `A'.B.C + A.B'.C + A.B.C' + A.B.C`. Intuitively, it is "bruteforce" checking for each case where `W` should equal `1`.

However, we can simplify this SOP expression to yield `W` = `A.B + B.C + A.C`. Simplification has the advantage of using less (physical) gates to achieve the same outcome. You may read up more on different kinds of simplification techniques, such as using [Karnaugh Maps](https://en.wikipedia.org/wiki/Karnaugh_map) or algorithms such as the [Quine-McCluskey method](https://en.wikipedia.org/wiki/Quine%E2%80%93McCluskey_algorithm).

We can assemble the circuit based on the above simplified SOP expression.

<hr>

</details>