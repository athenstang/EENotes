---
title: KIE1003 Mid Test (Dec 2023)
tags:
  - digital-system
  - past-year
---

# KIE1003 Digital System: Mid Test (Dec 2023)

Topics: number systems, binary addition, logic diagrams, Karnaugh maps, logic devices.

## Question 1

### 1(a) Decimal equivalent of $(645)_8$ (2 marks)

$$6(8^2) + 4(8^1) + 5(8^0) = 384 + 32 + 5 = 421$$

$$\boxed{421}$$

### 1(b) Decimal equivalent of $(1E2)_{16}$ (2 marks)

$$1(16^2) + 14(16^1) + 2(16^0) = 256 + 224 + 2 = 482$$

$$\boxed{482}$$

### 1(c) $11011011010_2 + 010100101_2$ (2 marks)

Align the numbers on the right, padding the shorter one to 11 bits: $00010100101_2$.

| Carry | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| B | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 1 |
| Sum | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

$$\boxed{11011011010_2 + 010100101_2 = 11101111111_2}$$

Check: $1754 + 165 = 1919 = 11101111111_2$.

### 2 Logic expression of Fig. 1 (3 marks)

$$F = A\overline{B}C + \overline{A}BC + \overline{B}\,\overline{C}$$

## Question 3

Simplify $f(A,B,C,D) = \sum m(0,2,4,5,6,7,8,10,15)$ with a K-map. $A$ is the MSB and $D$ is the LSB (8 marks).

### K-map

Rows are $AB$, columns are $CD$ (Gray code order). Each cell is the value of $f$.

| AB \ CD | 00      | 01      | 11      | 10      |
| ------- | ------- | ------- | ------- | ------- |
| **00**  | 1 (m0)  | 0 (m1)  | 0 (m3)  | 1 (m2)  |
| **01**  | 1 (m4)  | 1 (m5)  | 1 (m7)  | 1 (m6)  |
| **11**  | 0 (m12) | 0 (m13) | 1 (m15) | 0 (m14) |
| **10**  | 1 (m8)  | 0 (m9)  | 0 (m11) | 1 (m10) |

Groups:
- $\overline{B}\,\overline{D}$ covers m0, m2, m8, m10 (corners, essential).
- $\overline{A}B$ covers m4, m5, m6, m7 (the 4-cell row, essential because m4 has no other group).
- $BCD$ covers m7, m15 (essential because m15 has no other group).

$$\boxed{f = \overline{B}\,\overline{D} + \overline{A}B + BCD}$$

### Logic circuit

```mermaid
flowchart LR
  B1[B] --> N1["NOT"] --> AND1["AND"]
  D1[D] --> N2["NOT"] --> AND1
  A1[A] --> N3["NOT"] --> AND2["AND"]
  B2[B] --> AND2
  B3[B] --> AND3["AND"]
  C3[C] --> AND3
  D3[D] --> AND3
  AND1 --> OR["OR"]
  AND2 --> OR
  AND3 --> OR
  OR --> F
```

## Question 4

Fig. 2 is a 1-to-4 demultiplexer (decoder) with data input $D$, select inputs $S_1 S_0$, and an active-low enable $\overline{EN}$. All outputs are active-low.

- When $\overline{EN} = 1$, the device is disabled and all outputs $\overline{Y}_0$ to $\overline{Y}_3$ are 1.
- When $\overline{EN} = 0$, the select lines choose one output. That output carries the complement of $D$, and the other outputs stay at 1.

| $S_1$ | $S_0$ | Selected output |
|---|---|---|
| 0 | 0 | $\overline{Y}_0 = \overline{D}$ |
| 0 | 1 | $\overline{Y}_1 = \overline{D}$ |
| 1 | 0 | $\overline{Y}_2 = \overline{D}$ |
| 1 | 1 | $\overline{Y}_3 = \overline{D}$ |
