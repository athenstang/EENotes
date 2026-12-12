---
tags: [digital-systems, integrated-circuits, karnaugh-map, week-4]
---

# Week 4: Integrated Circuits, Circuit Optimization & Karnaugh Maps

## Integrated Circuits (IC)

### Types of ICs
1. **Fixed-function logic:** Logic functions are permanently set by the manufacturer and cannot be altered.
2. **Programmable Logic Device (PLD):** Logic functions can be programmed and reconfigured by the user.

### IC Packages
1. **Dual In-line Package (DIP):** Through-hole mounting.
2. **Small-Outline Integrated Circuit (SOIC):** Surface-mount technology (SMT).

> [!todo] Diagram Placeholder
> *Insert diagrams comparing DIP (through-hole) and SOIC (surface-mount) IC packages.*

### IC Technologies
1. **Complementary MOS (CMOS):** Uses MOSFETs.
2. **Transistor-Transistor Logic (TTL):** Uses BJTs.
3. **BiCMOS:** Combines both CMOS and BJT technologies.

#### Advantages
- **CMOS:** Low power consumption and larger supply voltage tolerances.
- **TTL:** Faster switching speeds and insensitive to electrostatic discharge (ESD).

### Component Nomenclature
- **Prefix:**
  - `74`: Commercial grade
  - `54`: Military grade
- **Format:** `74 xx yy`
  - `74` $\rightarrow$ Prefix
  - `xx` $\rightarrow$ Specific logic family
  - `yy` $\rightarrow$ Type of logic function

> [!todo] Diagram Placeholder
> *Insert breakdown diagram of IC part number format (`74 xx yy`).*

---

## Sum-of-Products (SOP) Form

- **Sum-of-Products (SOP):** Two or more product terms summed together (e.g., $AB + ABC$).
- **Standard SOP form:** Every product term in the expression must contain **every variable** of the domain.

> [!example] Converting to Standard SOP Form
> Convert $A\bar{B}C + \bar{A}\bar{B} + ABC\bar{D}$ into standard SOP form (Domain: $A, B, C, D$).

> [!success]- Click to show solution
> $$\begin{aligned}
> X &= A\bar{B}C(D + \bar{D}) + \bar{A}\bar{B}(C + \bar{C})(D + \bar{D}) + ABC\bar{D} \\
> &= A\bar{B}CD + A\bar{B}C\bar{D} + \bar{A}\bar{B}CD + \bar{A}\bar{B}C\bar{D} + \bar{A}\bar{B}\bar{C}D + \bar{A}\bar{B}\bar{C}\bar{D} + ABC\bar{D}
> \end{aligned}$$

### Minterms
- **Minterm:** A product term that consists of all variables of a Boolean function (in either complemented or uncomplemented form).
- **Compact minterm notation:**

$$f(A,B,C) = \sum m(0, 1, 7)$$

---

## Product-of-Sums (POS) Form

- **Product-of-Sums (POS):** Two or more sum terms multiplied together (e.g., $(A + B)(A + \bar{B} + C)$).
- **Standard POS form:** Every sum term in the expression must contain **every variable** of the domain.

> [!example] Converting to Standard POS Form
> Convert $(A + \bar{B} + C)(\bar{B} + C + \bar{D})(A + \bar{B} + \bar{C} + D)$ into standard POS form (Domain: $A, B, C, D$).

> [!success]- Click to show solution
> $$\begin{aligned}
> X &= (A + \bar{B} + C + D\bar{D})(A\bar{A} + \bar{B} + C + \bar{D})(A + \bar{B} + \bar{C} + D) \\
> &= (A + \bar{B} + C + D)(A + \bar{B} + C + \bar{D})(A + \bar{B} + C + \bar{D})(\bar{A} + \bar{B} + C + \bar{D})(A + \bar{B} + \bar{C} + D)
> \end{aligned}$$

### Maxterms
- **Maxterm:** A sum term that contains all the variables of a Boolean function.
- **Compact maxterm notation:**

$$f(A,B,C) = \prod M(0, 1, 5)$$

---

## Karnaugh Map (K-Map)

A **Karnaugh Map (K-Map)** is a graphical tool used to simplify Boolean logic equations systematically.

> [!todo] Diagram Placeholder
> *Insert 3-variable and 4-variable Karnaugh Map grid templates showing Gray code cell ordering.*

### Steps to Solve K-Map Questions
1. Identify the minterms or maxterms from the truth table or Boolean expression.
2. Draw the appropriate K-Map grid based on the number of variables.
3. For **SOP**, place $1$'s in the cells corresponding to the minterms.
4. For **POS**, place $0$'s in the cells corresponding to the maxterms.
5. Group adjacent cells in powers of two ($1, 2, 4, 8, \dots$), ensuring the **minimum number of groups** to cover the **maximum number of cells**.
6. Derive the simplified product terms (for SOP) or sum terms (for POS) from each group.

---

Previous: [[Week 3]]