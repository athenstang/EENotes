---
title: Tutorial 1 - Node Voltage Method
tags:
  - circuit-analysis
  - node-voltage
---

# Tutorial 1 (Node Voltage Method)

KIE1005: Circuit Analysis 1

Answer all questions using the node-voltage method. Click a solution to expand it.

---

## Question 1

Find branch currents $i_1 - i_6$.

![[node-q1.png]]

---

## Question 2

Find $i_o$.

![[node-q2.png]]

> [!note]- Solution
>
> Reference: bottom node, top node $= 20\ \text{V}$
>
> **Node 1**
>
> $$\frac{20 - V_1}{2000} = \frac{V_1 - V_2}{5000} + \frac{V_1}{30000}$$
>
> $$\frac{20}{2000} = \frac{11}{15000}V_1 - \frac{1}{5000}V_2 \quad (1)$$
>
> **Node 2**
>
> $$\frac{20 - V_2}{5000} + \frac{V_1 - V_2}{5000} = \frac{V_2}{1000}$$
>
> $$\frac{1}{5000}V_1 - \frac{7}{5000}V_2 = -\frac{1}{250} \quad (2)$$
>
> $$V_1 = 15\ \text{V},\qquad V_2 = 5\ \text{V}$$
>
> $$i_o = \frac{V_1 - V_2}{5000} = \frac{15 - 5}{5000} = 2\times10^{-3}\ \text{A}$$
>
> $$\boxed{i_o = 2\ \text{mA}}$$

---

## Question 3

Find $i_1$, $i_2$ and $i_3$.

![[node-q3.png]]

> [!note]- Solution
>
> Reference: bottom node, left source node $= -30\ \text{V}$, right node $= 80\ \text{V}$
>
> **Node $V_o$**
>
> $$\frac{-30 - V_o}{5000} + \frac{80 - V_o}{1000} = \frac{V_o}{500} + 10\times10^{-3}$$
>
> $$-\frac{2}{625}V_o = -0.064$$
>
> $$\boxed{V_o = 20\ \text{V}}$$
>
> $$i_1 = \frac{-30 - 20}{5000} = -10\ \text{mA}$$
>
> $$i_2 = \frac{20}{500} = 40\ \text{mA}$$
>
> **KCL at the 80 V node**
>
> $$10\ \text{mA} = \frac{80 - 20}{1000} + \frac{80}{4000} + i_3$$
>
> $$10\ \text{mA} = 60\ \text{mA} + 20\ \text{mA} + i_3$$
>
> $$i_3 = -70\ \text{mA}$$
>
> $$\boxed{i_1 = -10\ \text{mA},\quad i_2 = 40\ \text{mA},\quad i_3 = -70\ \text{mA}}$$

---

## Question 4

(a) Find $v_o$ and the power delivered by the $2\,\text{A}$ current source. Use node 'a' as a reference node.

(b) Repeat part (a), but use node 'b' as a reference node.

![[node-q4.png]]

**(a)**

> [!note]- Solution (a)
>
> Reference: node a. Nodes $V_o$ (node b) and $V_1$
>
> **Constraint**
>
> $$V_o - V_1 = 25$$
>
> **Supermesh**
>
> $$2 + \frac{V_o}{50} + \frac{V_1}{150} + \frac{V_1}{75} = 0$$
>
> $$\frac{V_o}{50} + \frac{1}{50}V_1 = -2$$
>
> $$V_o + V_1 = -100$$
>
> $$V_o = -37.5\ \text{V},\qquad V_1 = -62.5\ \text{V}$$
>
> $$P = V_o\,i = (-37.5)(2) = -75\ \text{W}$$
>
> $$\boxed{v_o = -37.5\ \text{V},\quad P_{\text{delivered}} = 75\ \text{W}}$$

**(b)**

> [!note]- Solution (b)
>
> Reference: node b, $V_b = 0$. Nodes $V_a$ and $V_1$
>
> **Constraint**
>
> $$V_b - V_1 = 25 \;\Rightarrow\; V_1 = -25$$
>
> **KCL at node a**
>
> $$2 + \frac{0 - V_a}{50} + \frac{-25 - V_a}{150} + \frac{-25 - V_a}{75} = 0$$
>
> $$300 - 3V_a - (25 + V_a) - 2(25 + V_a) = 0$$
>
> $$225 - 6V_a = 0$$
>
> $$V_a = 37.5\ \text{V}$$
>
> $$v_o = V_b - V_a = -37.5\ \text{V}$$
>
> $$P = (2)(V_a - V_b) = (2)(37.5)$$
>
> $$\boxed{v_o = -37.5\ \text{V},\quad P_{\text{delivered}} = 75\ \text{W}}$$

---

## Question 5

Find $v_o$.

![[node-q5.png]]

> [!note]- Solution
>
> **Constraint**
>
> $$V_\Delta - V_o = 5V_\Delta$$
>
> $$-4V_\Delta - V_o = 0 \;\Rightarrow\; V_o = -4V_\Delta$$
>
> **Supermesh**
>
> $$\frac{15 - V_\Delta}{10} = \frac{V_\Delta}{2} + \frac{V_o}{20} + \frac{V_o}{40}$$
>
> $$\frac{15 - V_\Delta}{10} = \frac{V_\Delta}{2} - \frac{V_\Delta}{5} - \frac{V_\Delta}{10}$$
>
> $$15 - V_\Delta = 2V_\Delta$$
>
> $$V_\Delta = 5\ \text{V}$$
>
> $$\boxed{V_o = -20\ \text{V}}$$

---

## Question 6

Find $v_o$.

![[node-q6.png]]

---

## Question 7

Find $i_o$.

![[node-q7.png]]

---

## Question 8

Find node-voltages $v_1$, $v_2$ and $v_3$.

![[node-q8.png]]

---

## Question 9

Find $v_o$ and $I_o$.

![[node-q9.png]]

---

## Question 10

Find node-voltages $v_1$, $v_2$ and $v_3$.

![[node-q10.png]]
