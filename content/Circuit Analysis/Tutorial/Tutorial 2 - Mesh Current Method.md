---
title: Tutorial 2 - Mesh Current Method
tags:
  - circuit-analysis
  - mesh-current
---

# Tutorial 2 (Mesh Current Method)

KIE1005: Circuit Analysis 1

Answer all questions using the mesh current method. Click a solution to expand it.

---

## Question 1

Use the mesh-current method to find the mesh current, $i_a$, in the circuit below.

![[mesh-q1.png]]

> [!note]- Solution
>
> Meshes $i_a, i_b, i_c$ clockwise
>
> $$i_c = -10$$
>
> $$v_\phi = 5(i_a - i_b)$$
>
> $$i_b = \frac{2v_\phi}{5} = 2(i_a - i_b) \;\Rightarrow\; i_b = \frac{2}{3}i_a$$
>
> **Mesh a**
>
> $$-75 + 2(i_a - i_c) + 5(i_a - i_b) = 0$$
>
> $$-75 + 2(i_a + 10) + 5\left(i_a - \tfrac{2}{3}i_a\right) = 0$$
>
> $$2i_a + 20 + \tfrac{5}{3}i_a = 75$$
>
> $$\tfrac{11}{3}i_a = 55$$
>
> $$\boxed{i_a = 15\ \text{A}}$$

---

## Question 2

Use the mesh-current method to find the power dissipated in the $1\,\Omega$ resistor in the circuit shown below.

![[mesh-q2.png]]

> [!note]- Solution
>
> Meshes $i_1, i_2, i_3$ clockwise (left, top, bottom-right)
>
> **Current source**
>
> $$i_1 - i_2 = 2$$
>
> **Supermesh ($i_1$, $i_2$)**
>
> $$-10 + 2i_2 + 2(i_2 - i_3) + 2(i_1 - i_3) = 0$$
>
> $$i_1 + 2i_2 - 2i_3 = 5$$
>
> **Mesh 3**
>
> $$2(i_3 - i_2) - 6 + 1(i_3) + 2(i_3 - i_1) = 0$$
>
> $$-2i_1 - 2i_2 + 5i_3 = 6$$
>
> **Substitute** $i_1 = i_2 + 2$
>
> $$3i_2 - 2i_3 = 3$$
>
> $$-4i_2 + 5i_3 = 10$$
>
> $$i_2 = 5,\quad i_3 = 6,\quad i_1 = 7$$
>
> $$P_{1\Omega} = i_3^2(1) = 6^2(1)$$
>
> $$\boxed{P = 36\ \text{W}}$$

---

## Question 3

Use the mesh-current method to determine $i_b$ and $V_b$.

![[mesh-q3.png]]

> [!note]- Solution
>
> Meshes $i_1, i_2, i_3$ clockwise (left, middle, right)
>
> $$v_\Delta = 2i_1,\qquad i_\Delta = i_2$$
>
> $$i_3 = -1.7v_\Delta = -3.4i_1$$
>
> **Mesh 1**
>
> $$-50 + 2i_1 + 4(i_1 - i_2) + 9i_2 = 0$$
>
> $$6i_1 + 5i_2 = 50$$
>
> **Mesh 2**
>
> $$5i_2 + 20(i_2 - i_3) - 9i_2 + 4(i_2 - i_1) = 0$$
>
> $$-i_1 + 5i_2 - 5i_3 = 0$$
>
> $$16i_1 + 5i_2 = 0 \;\Rightarrow\; i_2 = -3.2i_1$$
>
> **Substitute**
>
> $$6i_1 - 16i_1 = 50$$
>
> $$i_1 = -5,\quad i_2 = 16,\quad i_3 = 17$$
>
> $$i_b = i_2 - i_3 = 16 - 17$$
>
> $$\boxed{i_b = -1\ \text{A}}$$
>
> $$V_b = 20\,i_b$$
>
> $$\boxed{V_b = -20\ \text{V}}$$

---

## Question 4

Find the branch currents $i_a - i_e$ for the circuit.

![[mesh-q4.png]]

> [!note]- Solution
>
> Meshes $i_1, i_2, i_3, i_4$ clockwise (19 A mesh, lower left, top, lower right)
>
> $$i_1 = 19$$
>
> $$i_b = i_3 - i_2,\qquad i_d = i_4$$
>
> **Current source**
>
> $$i_4 - i_2 = 2i_b = 2(i_3 - i_2)$$
>
> $$i_2 + i_4 - 2i_3 = 0$$
>
> **Supermesh ($i_2$, $i_4$)**
>
> $$40(i_2 - i_1) + 5(i_2 - i_3) + 10(i_4 - i_3) - 240 = 0$$
>
> $$9i_2 - 3i_3 + 2i_4 = 200$$
>
> **Mesh 3**
>
> $$-4i_d + 10(i_3 - i_4) + 5(i_3 - i_2) = 0$$
>
> $$-5i_2 + 15i_3 - 14i_4 = 0$$
>
> **Substitute** $i_4 = 2i_3 - i_2$
>
> $$7i_2 + i_3 = 200$$
>
> $$9i_2 - 13i_3 = 0 \;\Rightarrow\; i_2 = \tfrac{13}{9}i_3$$
>
> $$\tfrac{100}{9}i_3 = 200$$
>
> $$i_3 = 18,\quad i_2 = 26,\quad i_4 = 10$$
>
> $$i_a = i_1 - i_2 = 19 - 26 = -7\ \text{A}$$
>
> $$i_b = i_3 - i_2 = 18 - 26 = -8\ \text{A}$$
>
> $$i_c = i_3 - i_4 = 18 - 10 = 8\ \text{A}$$
>
> $$i_d = i_4 = 10\ \text{A}$$
>
> $$i_e = i_3 = 18\ \text{A}$$

---

## Question 5

Find the power delivered by the $4\,\text{A}$ current source using the mesh current method.

![[mesh-q5.png]]

> [!note]- Solution
>
> Meshes $i_1, i_2, i_3$ clockwise (left, right, top)
>
> $$i_3 = 4$$
>
> $$i_x = i_1 - i_3 = i_1 - 4$$
>
> **Mesh 1**
>
> $$-128 + 4(i_1 - 4) + 6(i_1 - i_2) + 2i_1 = 0$$
>
> $$2i_1 - i_2 = 24$$
>
> **Mesh 2**
>
> $$6(i_2 - i_1) + 3(i_2 - 4) + 30(i_1 - 4) + 5i_2 = 0$$
>
> $$12i_1 + 7i_2 = 66$$
>
> **Substitute** $i_2 = 2i_1 - 24$
>
> $$26i_1 = 234$$
>
> $$i_1 = 9,\quad i_2 = -6,\quad i_x = 5$$
>
> **Mesh 3** (voltage $v$ across the 4 A source)
>
> $$-v + 3(i_3 - i_2) + 4(i_3 - i_1) = 0$$
>
> $$v = 3(10) + 4(-5) = 10\ \text{V}$$
>
> $$P = vi = (10)(4)$$
>
> $$\boxed{P = 40\ \text{W (delivered)}}$$

---

## Question 6

For the bridge network in the circuit below, find $I_o$ using mesh analysis.

![[mesh-q6.png]]

> [!note]- Solution
>
> Meshes $i_1, i_2, i_3$ clockwise (source loop, upper triangle, lower triangle), units: $\text{k}\Omega$, mA
>
> $$i_o = i_1$$
>
> **Mesh 1**
>
> $$-30 + 2i_1 + 6(i_1 - i_2) + 4(i_1 - i_3) = 0$$
>
> $$12i_1 - 6i_2 - 4i_3 = 30$$
>
> **Mesh 2**
>
> $$6i_2 + 2(i_2 - i_3) + 6(i_2 - i_1) = 0$$
>
> $$-3i_1 + 7i_2 - i_3 = 0$$
>
> **Mesh 3**
>
> $$2(i_3 - i_2) + 4i_3 + 4(i_3 - i_1) = 0$$
>
> $$-2i_1 - i_2 + 5i_3 = 0$$
>
> **Substitute**
>
> $$i_3 = 7i_2 - 3i_1$$
>
> $$-2i_1 - i_2 + 35i_2 - 15i_1 = 0 \;\Rightarrow\; i_1 = 2i_2,\quad i_3 = i_2$$
>
> $$12(2i_2) - 6i_2 - 4i_2 = 30$$
>
> $$14i_2 = 30 \;\Rightarrow\; i_2 = \tfrac{15}{7}$$
>
> $$i_1 = \tfrac{30}{7}$$
>
> $$\boxed{I_o = 4.286\ \text{mA}}$$

---

## Question 7

Using mesh analysis, find $i_1$, $i_2$, and $i_3$.

![[mesh-q7.png]]

> [!note]- Solution
>
> Meshes $i_a, i_b, i_c, i_d$ clockwise (top, right, bottom, left triangles)
>
> $$i_1 = i_a - i_d,\qquad i_2 = i_d - i_c,\qquad i_3 = i_c - i_b$$
>
> $$i_d = 4$$
>
> **Current source**
>
> $$i_a - i_b = 1$$
>
> **Supermesh ($i_a$, $i_b$)**
>
> $$10 + 2i_b + 4(i_b - i_c) + 6(i_a - i_d) = 0$$
>
> $$6i_a + 6i_b - 4i_c = 14$$
>
> $$3i_a + 3i_b - 2i_c = 7$$
>
> **Mesh c**
>
> $$-8 + 12(i_c - i_d) + 4(i_c - i_b) = 0$$
>
> $$4i_c - i_b = 14$$
>
> **Substitute** $i_a = i_b + 1$
>
> $$6i_b - 2i_c = 4 \;\Rightarrow\; i_c = 3i_b - 2$$
>
> $$4(3i_b - 2) - i_b = 14$$
>
> $$11i_b = 22$$
>
> $$i_b = 2,\quad i_c = 4,\quad i_a = 3$$
>
> $$\boxed{i_1 = 3 - 4 = -1\ \text{A}}$$
>
> $$\boxed{i_2 = 4 - 4 = 0\ \text{A}}$$
>
> $$\boxed{i_3 = 4 - 2 = 2\ \text{A}}$$

---

## Question 8

Find $i_o$ and $V_o$ using mesh analysis.

![[mesh-q8.png]]

> [!note]- Solution
>
> Meshes $i_1, i_2, i_3$ clockwise (left, middle, right)
>
> $$i_o = i_2,\qquad v_o = 80i_3$$
>
> **Current source**
>
> $$i_3 - i_2 = 2i_o = 2i_2 \;\Rightarrow\; i_3 = 3i_2$$
>
> **Mesh 1**
>
> $$-100 + 10i_1 + 20(i_1 - i_2) + 4v_o = 0$$
>
> $$30i_1 - 20i_2 + 320i_3 = 100$$
>
> $$3i_1 + 94i_2 = 10$$
>
> **Supermesh ($i_2$, $i_3$)**
>
> $$40i_2 - 120 + 80i_3 - 4v_o + 20(i_2 - i_1) = 0$$
>
> $$-20i_1 + 60i_2 - 240i_3 = 120$$
>
> $$-i_1 - 33i_2 = 6 \;\Rightarrow\; i_1 = -33i_2 - 6$$
>
> **Substitute**
>
> $$3(-33i_2 - 6) + 94i_2 = 10$$
>
> $$-5i_2 = 28$$
>
> $$\boxed{i_o = i_2 = -5.6\ \text{A}}$$
>
> $$i_3 = 3(-5.6) = -16.8$$
>
> $$v_o = 80(-16.8)$$
>
> $$\boxed{V_o = -1344\ \text{V}}$$
