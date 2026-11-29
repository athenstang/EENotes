---
title: KIE1003 Test 2425 (Same as Tutorial)
tags:
  - digital-logic
  - boolean-algebra
  - past-year
---

# KIE1003 Test 2425

Topics: number representations, Boolean algebra, truth tables, maxterm and minterm forms, NOR-only implementation.

## Question 1

### 1(a) Why solve basic arithmetic with number representations and code conversions? (5 marks)

1. Digital systems store and process everything in binary, so arithmetic has to be carried out on binary representations.
2. Humans work in decimal while hardware works in binary, so conversions between decimal, binary, octal and hexadecimal are needed to communicate with machines.
3. Signed representations (sign-magnitude, 1's complement, 2's complement) let subtraction be done with the same adder hardware, which keeps the ALU simple.
4. Codes such as BCD, Gray and ASCII are needed at input/output devices (keypads, displays, encoders). Gray code changes only one bit at a time, which reduces errors.
5. A fixed word length limits range and precision, so overflow and truncation must be understood to get correct results.

### 1(b) Simplify using DeMorgan's theorem (3 marks)

Given (the inner bar covers $B+\overline{C}$):

$$\overline{A\,\overline{(B+\overline{C})}\,D}$$

Apply DeMorgan to the outer bar, turning the ANDs into ORs and complementing each factor:

$$= \overline{A} + \overline{\overline{(B+\overline{C})}} + \overline{D}$$

The double bar cancels:

$$= \overline{A} + (B+\overline{C}) + \overline{D}$$

Result:

$$\overline{A} + B + \overline{C} + \overline{D}$$

This is already minimal, so it cannot be reduced further.

## Question 2

### 2(a) Truth table, maxterm and minterm compact forms (8 marks)

Given:

$$F = (A+B+\overline{C})(A+\overline{B}+\overline{C})(\overline{A}+B+\overline{C})(\overline{A}+\overline{B}+\overline{C})$$

Each sum term is a maxterm and is 0 for exactly one input row. For a maxterm, an uncomplemented variable stands for 0 and a complemented variable stands for 1.

| Term | A | B | C | Index |
|---|---|---|---|---|
| $A+B+\overline{C}$ | 0 | 0 | 1 | $M_1$ |
| $A+\overline{B}+\overline{C}$ | 0 | 1 | 1 | $M_3$ |
| $\overline{A}+B+\overline{C}$ | 1 | 0 | 1 | $M_5$ |
| $\overline{A}+\overline{B}+\overline{C}$ | 1 | 1 | 1 | $M_7$ |

Truth table, with $F=0$ on those four rows and $F=1$ on all the others:

| Row | A | B | C | F |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 2 | 0 | 1 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 1 |
| 5 | 1 | 0 | 1 | 0 |
| 6 | 1 | 1 | 0 | 1 |
| 7 | 1 | 1 | 1 | 0 |

Maxterm compact form (rows where $F=0$):

$$F(A,B,C) = \prod M(1,3,5,7)$$

Minterm compact form (rows where $F=1$):

$$F(A,B,C) = \sum m(0,2,4,6)$$

K-map (1s at the minterms where $F=1$):

| AB \ C | 0 | 1 |
|---|---|---|
| 00 | 1 (m0) | 0 (m1) |
| 01 | 1 (m2) | 0 (m3) |
| 11 | 1 (m6) | 0 (m7) |
| 10 | 1 (m4) | 0 (m5) |

The whole C = 0 column forms one group of 4, so:

$$F = \overline{C}$$

### 2(b) NOR-only implementation of $x=(A+B)(C+D)$, uncomplemented inputs (4 marks)

Use $PQ = \overline{\overline{P}+\overline{Q}}$ with $P=A+B$ and $Q=C+D$. Then $\overline{P}=\overline{A+B}$ is just a NOR gate of $A$ and $B$, so no complemented inputs are needed:

$$x = \overline{\;\overline{A+B} + \overline{C+D}\;}$$

Gate-level result, 3 NOR gates in total:

- Gate 1: $G_1 = \overline{A+B}$
- Gate 2: $G_2 = \overline{C+D}$
- Gate 3: $x = \overline{G_1+G_2}$

```mermaid
flowchart LR
  A --> G1["NOR"]
  B --> G1
  C --> G2["NOR"]
  D --> G2
  G1 --> G3["NOR"]
  G2 --> G3
  G3 --> X
```
