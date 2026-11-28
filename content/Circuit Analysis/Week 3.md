---
tags: [circuit-analysis, week-3, nodal-analysis]
---

# Week 3: Nodal Analysis

Previous: [[Week 2]]

## Steps 

1. Select a **reference node** as the ground (usually the one with the most branches).
2. Define the **node voltages**.
3. Generate the node-voltage equations using **KCL**.
4. Solve the simultaneous equations.

---

## Supernode

When a voltage source is between 2 essential nodes, we can combine those nodes to form a **supernode**.

![[supernode.svg]]

---

## Example 1

> [!question] Find $v_1$
> ![[week3-example1.png]]

> [!success]- Click to show solution
> **Step 1: Define the nodes.** Take the bottom node as ground (0 V). The top-left node is held at 60 V by the source. Call the node between the 2 Ω, 3 Ω and 24 Ω resistors $v_1$, and the top-right node (3 Ω, 3 Ω and the dependent source) $v_2$.
>
> **Step 2: Dependent source constraint.** The dependent source sits between the 60 V node and $v_2$ (− on the left, + on the right):
>
> $$v_2 - 60 = 6i_\phi \quad \text{①}$$
>
> **Step 3: Express $i_\phi$ in terms of the node voltages.** It flows through the 3 Ω resistor from $v_2$ to $v_1$:
>
> $$i_\phi = \frac{v_2 - v_1}{3}$$
>
> **Step 4: Substitute into ①.**
>
> $$v_2 - 60 = 6\left(\frac{v_2 - v_1}{3}\right) = 2v_2 - 2v_1$$
>
> $$-60 = v_2 - 2v_1$$
>
> **Step 5: KCL at node $v_1$.** Currents in from the 2 Ω and the 3 Ω equal the current down through the 24 Ω:
>
> $$\frac{60 - v_1}{2} + \frac{v_2 - v_1}{3} = \frac{v_1}{24}$$
>
> $$30 = \frac{7}{8}v_1 - \frac{1}{3}v_2$$
>
> **Step 6: Solve the two equations.** From step 4, $v_2 = 2v_1 - 60$. Substituting into step 5:
>
> $$30 = \frac{7}{8}v_1 - \frac{1}{3}(2v_1 - 60) \;\Rightarrow\; 10 = \frac{5}{24}v_1$$
>
> **Answer:** $v_1 = 48\,\text{V}$, and $v_2 = 36\,\text{V}$.

---

## Example 2

> [!question] 4.5 Find $v$
> ![[week3-example2.png]]

> [!success]- Click to show solution
> **Step 1: Define the nodes.** Take the bottom node as ground. Let $v_2$ be the top-left node (4.8 A source, 2.5 Ω and 7.5 Ω), $v$ the node across the 10 Ω, and $v_1$ the node on the right side of the dependent source. The node at the 12 V source is known to be 12 V.
>
> **Step 2: Dependent source constraint.** The dependent source sits between $v$ and $v_1$ (− on the left, + on the right), and $i_x$ flows down through the 7.5 Ω:
>
> $$i_x = \frac{v_2}{7.5}$$
>
> $$v_1 - v = i_x = \frac{v_2}{7.5} \quad \text{①}$$
>
> **Step 3: KCL at node $v_2$.** The 4.8 A source feeds the 7.5 Ω and the 2.5 Ω:
>
> $$4.8 = \frac{v_2}{7.5} + \frac{v_2 - v}{2.5}$$
>
> $$4.8 = \frac{8}{15}v_2 - \frac{2}{5}v \quad \text{②}$$
>
> **Step 4: KCL at the supernode.** The dependent source is between $v$ and $v_1$, so combine them into one supernode. Current in from the 2.5 Ω and the 1 Ω equals current out through the 10 Ω and the 2.5 Ω to ground:
>
> $$\frac{v_2 - v}{2.5} + \frac{12 - v_1}{1} = \frac{v}{10} + \frac{v_1}{2.5}$$
>
> $$-\frac{1}{2}v - \frac{7}{5}v_1 + \frac{2}{5}v_2 = -12 \quad \text{③}$$
>
> **Step 5: Solve.** From ①, $v_2 = 7.5v_1 - 7.5v$. Substituting into ② and ③:
>
> $$4v_1 - 4.4v = 4.8$$
>
> $$1.6v_1 - 3.5v = -12$$
>
> From the first, $v_1 = 1.1v + 1.2$. Substituting into the second gives $-1.74v = -13.92$.
>
> **Answer:** $v = 8\,\text{V}$, with $v_1 = 10\,\text{V}$ and $v_2 = 15\,\text{V}$.
