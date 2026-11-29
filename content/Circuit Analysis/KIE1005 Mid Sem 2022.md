---
title: KIE1005 Test (Dec 2022)
tags:
  - circuit-analysis
  - past-year
---

# KIE1005 Circuit Analysis 1: Test

University of Malaya, Academic Session 2022/2023 Semester I, December 2022 (1 hour). Click a solution to expand it.

---

## Question 1

For the circuit shown in Figure Q1.

![[kie1005-test22-fig1.png]]

**(a)** Write all the mesh equations. *(5 marks)*

> [!note]- Solution (a)
>
> **Mesh 1**
>
> $$-12 + 50I_1 + 40(I_1 - I_2) + 24 + 50I_1 = 0$$
>
> $$140I_1 - 40I_2 = -12 \quad (1)$$
>
> **Mesh 2**
>
> $$40(I_2 - I_1) + 30(I_2 - I_3) + 10(I_2 - I_4) = 0$$
>
> $$-40I_1 + 80I_2 - 30I_3 - 10I_4 = 0 \quad (2)$$
>
> **Mesh 3**
>
> $$50I_3 + 20(I_3 - I_5) + 30(I_3 - I_2) = 0$$
>
> $$-30I_2 + 100I_3 - 20I_5 = 0 \quad (3)$$
>
> **Mesh 4**
>
> $$-24 + 10(I_4 - I_2) + 60(I_4 - I_5) = 0$$
>
> $$-10I_2 + 70I_4 - 60I_5 = 24 \quad (4)$$
>
> **Mesh 5**
>
> $$-10 + 60(I_5 - I_4) + 20(I_5 - I_3) = 0$$
>
> $$-20I_3 - 60I_4 + 80I_5 = 10 \quad (5)$$

**(b)** Explain one method to solve these equations to obtain all the mesh currents. *(2 marks)*

> [!note]- Solution (b)
>
> **Elimination**
>
> 1. Write in matrix form $\mathbf{R}\mathbf{I} = \mathbf{V}$
> 2. Eliminate one variable at a time by substitution, e.g. $I_1$ from (1), $I_5$ from (3)
> 3. Reduce to one equation in one unknown, solve it
> 4. Back-substitute to get the other mesh currents
>
> $$I_1 = 0.019\ \text{A},\; I_2 = 0.366\ \text{A},\; I_3 = 0.402\ \text{A},\; I_4 = 1.648\ \text{A},\; I_5 = 1.461\ \text{A}$$

**(c)** Assume all mesh currents $I_1$ to $I_5$ are positive. Determine whether each voltage source is supplying or absorbing power. *(3 marks)*

> [!note]- Solution (c)
>
> **12 V:** $I_1$ leaves the + terminal
>
> $$\boxed{\text{Supplying}}$$
>
> **10 V:** $I_5$ leaves the + terminal
>
> $$\boxed{\text{Supplying}}$$
>
> **24 V:** the current entering + is $I_1 - I_4$
>
> $$I_1 - I_4 = 0.019 - 1.648 = -1.629\ \text{A}$$
>
> $I_4 > I_1$, so the net current leaves the + terminal
>
> $$\boxed{\text{Supplying}}$$

---

## Question 2

**(a)** For the circuit shown in Figure Q2a, find $R$ if the equivalent resistance $R_{ab}$ is $50\ \Omega$. What conclusion can be made if the wire connecting nodes c and d is removed? *(4 marks)*

![[kie1005-test22-fig2a.png]]

> [!note]- Solution (a)
>
> **Wire c-d shorts c and d**
>
> ![[kie1005-test22-fig2a-step1.png]]
>
> $$R_{ab} = 10 + \frac{20R}{20 + R} + \frac{40 \times 40}{40 + 40} + 10$$
>
> ![[kie1005-test22-fig2a-step2.png]]
>
> $$40 + \frac{20R}{20 + R} = 50$$
>
> $$20R = 10(20 + R)$$
>
> $$20R = 200 + 10R$$
>
> $$10R = 200$$
>
> $$\boxed{R = 20\ \Omega}$$
>
> **Wire c-d removed**
>
> $$\frac{20}{40} = \frac{R}{40}$$
>
> The bridge is balanced, so $V_c = V_d$ and no current flows in the wire
>
> $$R_{ab} = 10 + (20 + 40) \parallel (20 + 40) + 10 = 50\ \Omega$$
>
> $$\boxed{R_{ab}\ \text{is unchanged}}$$

**(b)** For the circuit shown in Figure Q2b.

![[kie1005-test22-fig2b.png]]

**(i)** Find $V$ using the node-voltage method. *(4 marks)*

> [!note]- Solution (i)
>
> **Node $V_1$**
>
> $$\frac{30 - V_1}{2} = \frac{V_1}{1} + \frac{V_1 - V_2}{1}$$
>
> $$15 = \frac{5}{2}V_1 - V_2 \quad (1)$$
>
> **Node $V_2$**
>
> $$4i + \frac{V_1 - V_2}{1} = \frac{V_2}{2}, \qquad i = V_1$$
>
> $$5V_1 - \frac{3}{2}V_2 = 0 \quad (2)$$
>
> $$V_1 = -18\ \text{V},\qquad V_2 = -60\ \text{V}$$
>
> $$\boxed{V = V_2 = -60\ \text{V}}$$

**(ii)** Calculate the power delivered by the dependent source. *(2 marks)*

> [!note]- Solution (ii)
>
> $$4i = 4V_1 = 4(-18) = -72\ \text{A}$$
>
> $$P = V_2(4i) = (-60)(4)(-18)$$
>
> $$\boxed{P = 4.32\ \text{kW (delivered)}}$$
>
> Current leaves the + terminal
