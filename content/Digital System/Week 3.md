---
tags: [digital-systems, logic-gates, boolean-algebra, week-3]
---

# Week 3: Logic Gates and Boolean Algebra

## Introduction

- **Boolean algebra:** A mathematical means of expressing the relationship between a logic circuit's inputs and outputs.
- **Truth table:** A table listing all possible combinations of input logic levels and the corresponding output level.
- **Timing diagram:** A graphical representation showing the relationship between input and output logic waveforms over time.

> [!todo] Diagram Placeholder
> *Insert example Truth Table and Timing Diagram waveform illustration.*

---

## Basic Logic Gates

### 1. Inverter (NOT Gate)
Produces an output opposite to the input ($X = \bar{A}$).

> [!todo] Diagram Placeholder
> *Insert Inverter (NOT gate) logic symbol.*

| $A$ | $X$ |
| :---: | :---: |
| $0$ | $1$ |
| $1$ | $0$ |

### 2. AND Gate
Produces a HIGH ($1$) output only when all inputs are HIGH ($X = A \cdot B$).

> [!todo] Diagram Placeholder
> *Insert 2-input AND gate logic symbol.*

| $A$ | $B$ | $X$ |
| :---: | :---: | :---: |
| $0$ | $0$ | $0$ |
| $0$ | $1$ | $0$ |
| $1$ | $0$ | $0$ |
| $1$ | $1$ | $1$ |

### 3. OR Gate
Produces a HIGH ($1$) output when at least one input is HIGH ($X = A + B$).

> [!todo] Diagram Placeholder
> *Insert 2-input OR gate logic symbol.*

| $A$ | $B$ | $X$ |
| :---: | :---: | :---: |
| $0$ | $0$ | $0$ |
| $0$ | $1$ | $1$ |
| $1$ | $0$ | $1$ |
| $1$ | $1$ | $1$ |

### 4. NAND Gate
Equivalent to an AND gate followed by an Inverter ($X = \overline{A \cdot B}$).

> [!todo] Diagram Placeholder
> *Insert 2-input NAND gate logic symbol.*

| $A$ | $B$ | $X$ |
| :---: | :---: | :---: |
| $0$ | $0$ | $1$ |
| $0$ | $1$ | $1$ |
| $1$ | $0$ | $1$ |
| $1$ | $1$ | $0$ |

### 5. NOR Gate
Equivalent to an OR gate followed by an Inverter ($X = \overline{A + B}$).

> [!todo] Diagram Placeholder
> *Insert 2-input NOR gate logic symbol.*

| $A$ | $B$ | $X$ |
| :---: | :---: | :---: |
| $0$ | $0$ | $1$ |
| $0$ | $1$ | $0$ |
| $1$ | $0$ | $0$ |
| $1$ | $1$ | $0$ |

### 6. Exclusive-OR (XOR) Gate
Produces a HIGH ($1$) output only when the two inputs are at opposite logic levels ($X = A \oplus B$).

> [!todo] Diagram Placeholder
> *Insert 2-input XOR gate logic symbol.*

| $A$ | $B$ | $X$ |
| :---: | :---: | :---: |
| $0$ | $0$ | $0$ |
| $0$ | $1$ | $1$ |
| $1$ | $0$ | $1$ |
| $1$ | $1$ | $0$ |

---

## De Morgan's Theorems

> [!note] Theorem 1
> The complement of a product of variables is equal to the sum of the complements of the variables.
>
> $$\overline{X \cdot Y} = \bar{X} + \bar{Y}$$

> [!note] Theorem 2
> The complement of a sum of variables is equal to the product of the complements of the variables.
>
> $$\overline{X + Y} = \bar{X} \cdot \bar{Y}$$

> [!example] Applying De Morgan's Theorems
> Apply De Morgan's Theorems to simplify the following expression:
>
> $$\overline{(A + B\bar{C}) \cdot (D + \bar{E}F)}$$

> [!success]- Click to show solution
> $$\begin{aligned}
> \overline{(A + B\bar{C}) \cdot (D + \bar{E}F)} &= \overline{(A + B\bar{C})} + \overline{(D + \bar{E}F)} \\
> &= (\bar{A} \cdot \overline{B\bar{C}}) + (\bar{D} \cdot \overline{\bar{E}F}) \\
> &= \bar{A}(\bar{B} + C) + \bar{D}(E + \bar{F})
> \end{aligned}$$

---

## Universal Gates

Both **NAND** and **NOR** gates are universal gates because each can be used to implement any basic Boolean logic function (Inverter, AND, OR, etc.).

### NAND Gate as a Universal Gate
- **Inverter:** 1 NAND gate with inputs tied together.
- **AND gate:** 2 NAND gates (NAND followed by a NAND-inverter).
- **OR gate:** 3 NAND gates (two NAND-inverters feeding into a third NAND gate).
- **NOR gate:** 4 NAND gates (NAND-OR implementation followed by a NAND-inverter).

> [!todo] Diagram Placeholder
> *Insert circuit diagrams showing Inverter, AND, OR, and NOR gates constructed solely using NAND gates.*

### NOR Gate as a Universal Gate
- **Inverter:** 1 NOR gate with inputs tied together.
- **OR gate:** 2 NOR gates (NOR followed by a NOR-inverter).
- **AND gate:** 3 NOR gates (two NOR-inverters feeding into a third NOR gate).
- **NAND gate:** 4 NOR gates (NOR-AND implementation followed by a NOR-inverter).

> [!todo] Diagram Placeholder
> *Insert circuit diagrams showing Inverter, OR, AND, and NAND gates constructed solely using NOR gates.*

---

## Fan-In vs. Fan-Out

> [!info] Gate Loading Parameters
> - **Fan-in:** The maximum number of inputs a logic gate can accept.
> - **Fan-out:** The maximum number of gate inputs that can be connected to the output of a single gate without degrading normal operation. Fan-out is calculated from the amount of current available in the output of a driving gate and the amount of current needed in each input of the connecting gates. It is also called the **loading factor**.

---

Previous: [[Week 1 & 2]] | Next: [[Week 4]]