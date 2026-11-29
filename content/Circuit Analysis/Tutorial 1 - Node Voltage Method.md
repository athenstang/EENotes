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

> [!note]- Solution
>
> **Node labels**
> - $V_1$: top-left, top of the upper $125\ \text{V}$ source (left end of the top $1\,\Omega$)
> - $V_2$: between the two $125\ \text{V}$ sources (left end of the $2\,\Omega$)
> - $V_3$: bottom-left, bottom of the lower $125\ \text{V}$ source (left end of the bottom $1\,\Omega$)
> - $V_4$: middle-right, junction of the $2\,\Omega$, $6\,\Omega$ and $12\,\Omega$
> - $V_5$: top-right, junction of the top $1\,\Omega$, $6\,\Omega$ and $24\,\Omega$
> - Reference ($0\ \text{V}$): bottom-right node (bottom of $12\,\Omega$ and $24\,\Omega$, right end of the bottom $1\,\Omega$)
>
> **Constraints**
>
> $$V_2 - V_3 = 125 \quad (1)$$
>
> $$V_1 - V_2 = 125 \quad (2)$$
>
> **Supermesh ($V_1$, $V_2$, $V_3$)**
>
> $$\frac{0 - V_3}{1} + \frac{V_4 - V_2}{2} = \frac{V_1 - V_5}{1}$$
>
> $$-(V_2 - 125) + \frac{V_4 - V_2}{2} = 125 + V_2 - V_5$$
>
> $$-V_2 + 125 + \frac{V_4}{2} - \frac{V_2}{2} = 125 + V_2 - V_5$$
>
> $$-\frac{5}{2}V_2 + \frac{V_4}{2} + V_5 = 0 \quad (3)$$
>
> **Node $V_4$**
>
> $$\frac{V_5 - V_4}{6} = \frac{V_4 - V_2}{2} + \frac{V_4}{12}$$
>
> $$-\frac{V_2}{2} + \frac{3}{4}V_4 - \frac{1}{6}V_5 = 0 \quad (4)$$
>
> **Node $V_5$**
>
> $$\frac{V_1 - V_5}{1} = \frac{V_5 - V_4}{6} + \frac{V_5}{24}$$
>
> $$125 + V_2 - V_5 = \frac{V_5 - V_4}{6} + \frac{V_5}{24}$$
>
> $$125 = -V_2 - \frac{1}{6}V_4 + \frac{29}{24}V_5 \quad (5)$$
>
> **Solve (3), (4), (5)**
>
> $$V_2 = 106.572\ \text{V},\qquad V_4 = 117.229\ \text{V},\qquad V_5 = 207.815\ \text{V}$$
>
> $$V_1 = V_2 + 125 = 231.572\ \text{V}$$
>
> $$V_3 = V_2 - 125 = -18.428\ \text{V}$$
>
> **Branch currents**
>
> $$i_1 = \frac{V_1 - V_5}{1} = \frac{231.572 - 207.815}{1} = 23.76\ \text{A}$$
>
> $$i_2 = \frac{V_4 - V_2}{2} = \frac{117.229 - 106.572}{2} = 5.33\ \text{A}$$
>
> $$i_3 = \frac{0 - V_3}{1} = \frac{0 - (-18.428)}{1} = 18.43\ \text{A}$$
>
> $$i_4 = \frac{V_5 - V_4}{6} = \frac{207.815 - 117.229}{6} = 15.10\ \text{A}$$
>
> $$i_5 = \frac{V_4}{12} = \frac{117.229}{12} = 9.77\ \text{A}$$
>
> $$i_6 = \frac{V_5}{24} = \frac{207.815}{24} = 8.66\ \text{A}$$
>
> $$\boxed{i_1 = 23.76\ \text{A},\; i_2 = 5.33\ \text{A},\; i_3 = 18.43\ \text{A},\; i_4 = 15.10\ \text{A},\; i_5 = 9.77\ \text{A},\; i_6 = 8.66\ \text{A}}$$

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

> [!note]- Solution
>
> Nodes: $V_1$ top-left (top of the $1\,\Omega$, left end of the $2\,\Omega$ and $5\,\text{A}$ source), $V_o$ top of the $4\,\Omega$. Source nodes: $40\ \text{V}$ (left), $-20\ \text{V}$ (right)
>
> **Node $V_o$**
>
> $$5 + \frac{V_1 - V_o}{2} = \frac{V_o - (-20)}{8} + \frac{V_o}{4}$$
>
> $$5 + \frac{V_1}{2} - \frac{7}{8}V_o = \frac{20}{8}$$
>
> $$\frac{V_1}{2} - \frac{7}{8}V_o = -\frac{5}{2} \quad (1)$$
>
> **Node $V_1$**
>
> $$\frac{40 - V_1}{1} = \frac{V_1 - V_o}{2} + 5$$
>
> $$40 - 5 = \frac{3}{2}V_1 - \frac{V_o}{2}$$
>
> $$35 = \frac{3}{2}V_1 - \frac{V_o}{2} \quad (2)$$
>
> $$V_1 = 30\ \text{V}$$
>
> $$\boxed{V_o = 20\ \text{V}}$$

---

## Question 7

Find $i_o$.

![[node-q7.png]]

> [!note]- Solution
>
> Nodes: $V_o$ top rail (right end of the $4\,\Omega$, top of the $2\,\Omega$ and $8\,\Omega$), $V_1$ junction of the $10\,\Omega$, $2\,\Omega$ and $3i_o$ source. Left node $= 60\ \text{V}$
>
> $$i_o = \frac{60 - V_o}{4}$$
>
> **Node $V_o$**
>
> $$\frac{60 - V_o}{4} = \frac{V_o - V_1}{2} + \frac{V_o}{8}$$
>
> $$15 = \frac{7}{8}V_o - \frac{V_1}{2}$$
>
> **Node $V_1$**
>
> $$3i_o + \frac{60 - V_1}{10} + \frac{V_o - V_1}{2} = 0$$
>
> $$3\left(\frac{60 - V_o}{4}\right) + \frac{60 - V_1}{10} + \frac{V_o - V_1}{2} = 0$$
>
> $$45 - \frac{3}{4}V_o + 6 - \frac{V_1}{10} + \frac{V_o}{2} - \frac{V_1}{2} = 0$$
>
> $$\frac{1}{4}V_o + \frac{3}{5}V_1 = 51$$
>
> $$V_o = 53.08\ \text{V},\qquad V_1 = 62.88\ \text{V}$$
>
> $$i_o = \frac{60 - 53.08}{4}$$
>
> $$\boxed{i_o = 1.73\ \text{A}}$$

---

## Question 8

Find node-voltages $v_1$, $v_2$ and $v_3$.

![[node-q8.png]]

> [!note]- Solution
>
> Nodes: $V_1$ left (top of the left $4\,\Omega$), $V_2$ middle (junction of dependent source, $2\,\Omega$ and $1\,\Omega$), $V_3$ right (top of the right $4\,\Omega$)
>
> **Constraints**
>
> $$V_1 - V_3 = 12 \quad (1)$$
>
> $$i = \frac{V_3}{4}$$
>
> $$V_1 - V_2 = 2i = 2\left(\frac{V_3}{4}\right)$$
>
> $$V_1 - V_2 - \frac{1}{2}V_3 = 0 \quad (2)$$
>
> **Supermesh ($V_1$, $V_2$, $V_3$)**
>
> $$\frac{V_1}{4} + \frac{V_2}{1} + \frac{V_3}{4} = 0 \quad (3)$$
>
> **Substitute**
>
> $$V_1 = V_3 + 12,\qquad V_2 = \frac{V_3}{2} + 12$$
>
> $$\frac{V_3 + 12}{4} + \frac{V_3}{2} + 12 + \frac{V_3}{4} = 0$$
>
> $$V_3 + 15 = 0$$
>
> $$\boxed{V_1 = -3\ \text{V},\quad V_2 = 4.5\ \text{V},\quad V_3 = -15\ \text{V}}$$

---

## Question 9

Find $v_o$ and $I_o$.

![[node-q9.png]]

> [!note]- Solution
>
> Nodes: $V_1$ top-left (junction of the $10\,\Omega$, $40\,\Omega$ and $20\,\Omega$), $V_2$ between the $40\,\Omega$ and the $120\ \text{V}$ source, $V_3$ right (top of the $80\,\Omega$ and $2I_o$ source)
>
> $$v_o = V_3,\qquad I_o = \frac{V_1 - V_2}{40}$$
>
> **Constraint**
>
> $$V_3 - V_2 = 120 \quad (1)$$
>
> **Node $V_1$**
>
> $$\frac{100 - V_1}{10} + \frac{4V_3 - V_1}{20} = \frac{V_1 - V_2}{40}$$
>
> $$-\frac{7}{40}V_1 + \frac{1}{40}V_2 + \frac{4}{20}V_3 = -10 \quad (2)$$
>
> **Supermesh ($V_2$, $V_3$)**
>
> $$2I_o + \frac{V_1 - V_2}{40} = \frac{V_3}{80}$$
>
> $$\frac{V_1 - V_2}{20} + \frac{V_1 - V_2}{40} - \frac{V_3}{80} = 0$$
>
> $$\frac{3}{40}V_1 - \frac{3}{40}V_2 - \frac{V_3}{80} = 0 \quad (3)$$
>
> **Solve (1), (2), (3)**
>
> $$V_1 = -1688\ \text{V},\qquad V_2 = -1464\ \text{V},\qquad V_3 = -1344\ \text{V}$$
>
> $$I_o = \frac{V_1 - V_2}{40} = \frac{-1688 - (-1464)}{40} = -5.6\ \text{A}$$
>
> $$\boxed{v_o = -1344\ \text{V},\quad I_o = -5.6\ \text{A}}$$

---

## Question 10

Find node-voltages $v_1$, $v_2$ and $v_3$.

![[node-q10.png]]

> [!note]- Solution
>
> **Constraints**
>
> $$V_2 = 12\ \text{V}$$
>
> $$V_2 - V_1 = 10 \quad (1)$$
>
> $$12 - V_1 = 10 \;\Rightarrow\; -V_1 = -2$$
>
> $$V_2 - V_3 = 20 \quad (2)$$
>
> $$12 - V_3 = 20 \;\Rightarrow\; -V_3 = 8$$
>
> $$\boxed{V_1 = 2\ \text{V},\quad V_2 = 12\ \text{V},\quad V_3 = -8\ \text{V}}$$
