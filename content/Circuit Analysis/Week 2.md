---
tags: [circuit-analysis, week-2]
---

# Week 2: Circuit Analysis

Previous: [[Week 1]]

## Voltage Divider

Two resistors $R_1$ and $R_2$ in series across source $V$, with output $V_o$ taken across $R_2$.

$$V_o = V\left(\frac{R_2}{R_1 + R_2}\right)$$

## Current Divider

Current source $I$ feeding $R_1$ and $R_2$ in parallel, with $i_1$ the current through $R_1$.

$$i_1 = \left(\frac{R_2}{R_1 + R_2}\right) I$$

---

## Delta-Wye and Wye-Delta Equivalents

![[delta-wye.png]]


**Delta ($\Delta$):** $R_a$ between b and c, $R_b$ between a and c, $R_c$ between a and b.
**Wye (Y):** $R_1$ at node b, $R_2$ at node a, $R_3$ at node c.

### Wye to Delta

$$R_a = \frac{R_1R_2 + R_2R_3 + R_1R_3}{R_1}$$

$$R_b = \frac{R_1R_2 + R_2R_3 + R_1R_3}{R_2}$$

$$R_c = \frac{R_1R_2 + R_2R_3 + R_1R_3}{R_3}$$

### Delta to Wye

$$R_1 = \frac{R_cR_b}{R_a + R_b + R_c}$$

$$R_2 = \frac{R_aR_c}{R_a + R_b + R_c}$$

$$R_3 = \frac{R_aR_b}{R_a + R_b + R_c}$$

---

## Example 4.7

> [!question] Find the current and power supplied by the 40 V source
>
>
> ![[example-circuit.png]]

> [!success]- Click to show solution
> **Step 1: Pick the delta.** The 100 Ω, 125 Ω and 25 Ω resistors form a delta. Convert it to a wye ($R_1$ at the top node, $R_2$ at the left node, $R_3$ at the right node).
>
> **Step 2: Delta to wye.** The sum is $R_a + R_b + R_c = 100 + 25 + 125 = 250\,\Omega$.
>
> $$R_1 = \frac{100(125)}{250} = 50\,\Omega$$
>
> $$R_2 = \frac{100(25)}{250} = 10\,\Omega$$
>
> $$R_3 = \frac{25(125)}{250} = 12.5\,\Omega$$
>
> **Step 3: Redraw.** The circuit is now the 5 Ω and $R_1 = 50\,\Omega$ in series, followed by two parallel branches:
> - Left branch: $10 + 40 = 50\,\Omega$
> - Right branch: $12.5 + 37.5 = 50\,\Omega$
>
> **Step 4: Equivalent resistance.**
>
> $$R_{eq} = 5 + 50 + (50 \parallel 50) = 5 + 50 + 25 = 80\,\Omega$$
>
> **Step 5: Current from the source.**
>
> $$I = \frac{40\,\text{V}}{80\,\Omega} = 0.5\,\text{A}$$
>
> **Step 6: Power.** The source is delivering power, so its power is negative.
>
> $$P = -VI = -(40)(0.5) = -20\,\text{W}$$
>
> **Answer:** $I = 0.5\,\text{A}$, and the source supplies **20 W**.

Next: [[Week 3]]