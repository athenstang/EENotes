---
tags: [circuit-analysis, week-1]
---

# Week 1: Circuit Analysis

## Basic Quantities

**Voltage** is the change of energy per unit charge.

$$v = \frac{dw}{dq}$$

**Current** is the rate of charge flow.

$$i = \frac{dq}{dt}$$

**Power** is the rate of absorbing or expending energy.

$$p = vi$$

- Power is **positive** if power is being delivered to the circuit (absorbed).
- Power is **negative** if power is being extracted from the circuit (supplied).

| Example | Equation | Sign of power |
|---|---|---|
| Current out of a dry cell | $p = vi$ | Negative (supplying power) |
| Current through a resistor | $v = iR$ | Positive (absorbing power) |

> [!note] Resistance and conductance
> **Resistance** is the capacity of materials to impede the flow of current.
> The reciprocal of resistance is **conductance**, with unit siemens (S, or ℧).
>
> $$G = \frac{1}{R}$$

---

## Kirchhoff's Laws

### 1. Kirchhoff's Current Law (KCL)

The sum of currents entering and exiting a node is zero.

$$i_1 + i_2 + i_3 + i_4 = 0$$

> [!info] Node
> A node is a point where 2 or more circuit elements meet.

### 2. Kirchhoff's Voltage Law (KVL)

The sum of voltages around a loop is zero.

For a loop with source $V_s$ and three elements:

$$-V_s + v_1 + v_2 + v_3 = 0$$

> [!info] Loop
> A loop is a path that starts from an arbitrary node, passes through some circuit elements, and returns to its original node without passing through any intermediate node more than once.

---

Next: [[Week 2]]
