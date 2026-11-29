---
title: KIE1005 Mid Semester Test (Dec 2020)
tags:
  - circuit-analysis
  - past-year
---

# KIE1005 Circuit Analysis 1: Mid Semester Test

University of Malaya, Academic Session 2020/2021 Semester I, December 2020 (1 hour). Click a solution to expand it.

---

## Question 1

For the circuit shown in Figure 1.

![[kie1005-mst-fig1.png]]

**(a)** If you are asked to solve the power associated with the $2i_o$ A dependent current source, which method of circuit analysis would you recommend? Explain why. *(3 marks)*

> [!note]- Solution (a)
>
> **Nodal analysis**
>
> Only two node equations are needed, for $V_o$ and $V_1$
>
> The voltage across the dependent source is the node voltage $V_1$ and its current is $2i_o$
>
> $$p = V_1(2i_o)$$

**(b)** Use your recommended method of analysis in (a) to solve the power associated with the $2i_o$ A dependent current source. Is the power developed or absorbed by this source? *(5 marks)*

> [!note]- Solution (b)
>
> **Node labels**
> - $V_o$: left node, where the left end of the $3\,\Omega$, the left end of the $1\,\Omega$ and the top of the left $2\,\Omega$ meet
> - $V_1$: middle node, between the $1\,\Omega$ and the right $2\,\Omega$, at the top of the $2i_o$ source
> - Right node $= 16\ \text{V}$ (top of the $16\ \text{V}$ source, right ends of the $3\,\Omega$ and $2\,\Omega$)
> - Reference ($0\ \text{V}$): the bottom wire
>
> $$i_o = \frac{V_o}{2}$$
>
> **Node $V_o$**
>
> $$\frac{16 - V_o}{3} = \frac{V_o - V_1}{1} + \frac{V_o}{2}$$
>
> $$\frac{16}{3} = \frac{11}{6}V_o - V_1 \quad (1)$$
>
> **Node $V_1$**
>
> $$2i_o + \frac{V_o - V_1}{1} + \frac{16 - V_1}{2} = 0$$
>
> $$V_o + V_o - V_1 + 8 - \frac{V_1}{2} = 0$$
>
> $$2V_o - \frac{3}{2}V_1 = -8 \quad (2)$$
>
> **Solve (1), (2)**
>
> $$V_o = \frac{64}{3}\ \text{V},\qquad V_1 = \frac{304}{9}\ \text{V}$$
>
> **Power of the $2i_o$ source**
>
> $$2i_o = V_o = \frac{64}{3}\ \text{A}$$
>
> $$P = V_1(2i_o) = \frac{304}{9}\left(\frac{64}{3}\right) = \frac{19456}{27}$$
>
> $$\boxed{P = 720.59\ \text{W (developed)}}$$
>
> Current $2i_o$ flows up through the source from $0\ \text{V}$ to $V_1$, leaving the positive terminal

**(c)** Would you change your recommendation in (a) if the problem is to solve the power associated with the 16 V voltage source? Explain. *(2 marks)*

> [!note]- Solution (c)
>
> **Yes, mesh analysis**
>
> $$P_V = VI$$
>
> $V = 16\ \text{V}$ is known and the current through the $16\ \text{V}$ source is a mesh current, so mesh analysis finds the current directly

---

## Question 2

For the circuit shown in Figure 2.

![[kie1005-mst-fig2.png]]

**(a)** If the load resistor $R_L = 12\,\Omega$ is connected to the terminal a-b, determine the voltage drops across the terminal by using the principle of superposition. If we want to obtain a bigger voltage drops across this terminal a-b, suggest a suitable value of $R_L$. *(5 marks)*

> [!note]- Solution (a)
>
> **Node labels**
> - $V_o$: node a, where the $6\,\Omega$, $4\,\Omega$ and $3\,\Omega$ meet
> - $V_1$: node b, where the $4\,\Omega$, the $6\ \text{A}$ source and the $2\,\Omega$ meet
> - Reference ($0\ \text{V}$): the bottom wire
> - $R_L = 12\,\Omega$ connected between a and b, in parallel with the $4\,\Omega$
>
> **120 V source only** (6 A source open-circuited)
>
> **Node $V_o$**
>
> $$\frac{120 - V_o}{6} = \frac{V_o - V_1}{12} + \frac{V_o - V_1}{4} + \frac{V_o}{3}$$
>
> $$\frac{120}{6} = \frac{5}{6}V_o - \frac{1}{3}V_1$$
>
> $$20 = \frac{5}{6}V_o - \frac{1}{3}V_1 \quad (1)$$
>
> **Node $V_1$**
>
> $$\frac{V_o - V_1}{12} + \frac{V_o - V_1}{4} = \frac{V_1}{2}$$
>
> $$\frac{1}{3}V_o - \frac{5}{6}V_1 = 0 \quad (2)$$
>
> $$V_o = \frac{200}{7}\ \text{V},\qquad V_1 = \frac{80}{7}\ \text{V}$$
>
> $$V_{ab}' = V_o - V_1 = \frac{120}{7}\ \text{V}$$
>
> **6 A source only** (120 V source short-circuited)
>
> **Node $V_o$**
>
> $$\frac{V_1 - V_o}{12} + \frac{V_1 - V_o}{4} = \frac{V_o}{3} + \frac{V_o}{6}$$
>
> $$-\frac{5}{6}V_o + \frac{1}{3}V_1 = 0$$
>
> **Node $V_1$**
>
> $$6 = \frac{V_1}{2} + \frac{V_1 - V_o}{4} + \frac{V_1 - V_o}{12}$$
>
> $$6 = -\frac{1}{3}V_o + \frac{5}{6}V_1$$
>
> $$V_o = \frac{24}{7}\ \text{V},\qquad V_1 = \frac{60}{7}\ \text{V}$$
>
> $$V_{ab}'' = V_o - V_1 = -\frac{36}{7}\ \text{V}$$
>
> **Superposition**
>
> $$V_{ab} = V_{ab}' + V_{ab}'' = \frac{120}{7} - \frac{36}{7} = \frac{84}{7}$$
>
> $$\boxed{V_{ab} = 12\ \text{V}}$$
>
> **Bigger $V_{ab}$**
>
> $$R_L > 12\,\Omega,\qquad R_L \to \infty:\; V_{ab} = V_{TH} = 14\ \text{V}$$

**(b)** If the load resistor $R_L = \infty$ is connected to the terminal a-b, determine the Thevenin equivalent circuit with respect to the terminal. *(3 marks)*

> [!note]- Solution (b)
>
> Node labels as in (a), with $R_L$ removed (open circuit between a and b)
>
> **$V_{TH}$: node $V_o$**
>
> $$\frac{120 - V_o}{6} = \frac{V_o - V_1}{4} + \frac{V_o}{3}$$
>
> $$20 = \frac{3}{4}V_o - \frac{1}{4}V_1 \quad (1)$$
>
> **$V_{TH}$: node $V_1$**
>
> $$6 + \frac{V_o - V_1}{4} = \frac{V_1}{2}$$
>
> $$\frac{V_o}{4} - \frac{3}{4}V_1 = -6 \quad (2)$$
>
> $$V_o = 33\ \text{V},\qquad V_1 = 19\ \text{V}$$
>
> $$V_{TH} = V_o - V_1 = 33 - 19 = 14\ \text{V}$$
>
> **$R_{TH}$** (120 V source short-circuited, 6 A source open-circuited)
>
> $$R_{TH} = 4 \parallel \left[(6 \parallel 3) + 2\right] = 4 \parallel 4$$
>
> $$R_{TH} = 2\ \Omega$$
>
> **Thevenin equivalent**
>
> $$\boxed{V_{TH} = 14\ \text{V in series with } R_{TH} = 2\ \Omega}$$
>
> Terminal a on the positive side of the $14\ \text{V}$ source

**(c)** Determine the value of $R_L$ that must be connected to the terminal a-b for maximum power transfer in the circuit and that maximum power. *(2 marks)*

> [!note]- Solution (c)
>
> $$R_L = R_{TH} = 2\ \Omega$$
>
> $$P_{max} = \frac{V_{TH}^2}{4R_{TH}} = \frac{14^2}{4(2)}$$
>
> $$\boxed{R_L = 2\ \Omega,\quad P_{max} = 24.5\ \text{W}}$$
