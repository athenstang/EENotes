---
title: KIE1005 Mid Semester Test (Dec 2023)
tags:
  - circuit-analysis
  - past-year
---

# KIE1005 Circuit Analysis 1: Mid Semester Test 2023

University of Malaya, Academic Session 2023/2024 Semester I, December 2023 (1 hour, limited open book).

---

## Question 1

**(a)** Figure Q1a shows the power consumption of a certain household in 1 day. Calculate the total energy consumed (in kWh) and the average power consumption. *(4 marks)*

![[kie1005-mt23-fig1a.png]]

> [!note]- Solution (a)
>
> **Energy**
>
> $$W = 6(200) + 10(200) + 2(800) + 4(1200) + 2(200)$$
>
> $$W = 1200 + 2000 + 1600 + 4800 + 400 = 10000\ \text{Wh}$$
>
> $$\boxed{W = 10\ \text{kWh}}$$
>
> **Average power**
>
> $$P_{avg} = \frac{10\ \text{kWh}}{24\ \text{h}} = 0.4167\ \text{kW}$$
>
> $$\boxed{P_{avg} = 416.7\ \text{W}}$$

**(b)** Figure Q1b shows the charge entering a certain element, find the current at 6 ms and 10 ms. *(4 marks)*

![[kie1005-mt23-fig1b.png]]

> [!note]- Solution (b)
>
> $$i = \frac{dq}{dt} = \text{slope of the graph}$$
>
> **At 6 ms** (flat part, 2 ms to 8 ms)
>
> $$i = 0\ \text{A}$$
>
> **At 10 ms** (falling part, 8 ms to 12 ms)
>
> $$i = \frac{0 - 30\ \text{mC}}{12 - 8\ \text{ms}} = -7.5\ \text{A}$$
>
> $$\boxed{i(6\ \text{ms}) = 0\ \text{A},\quad i(10\ \text{ms}) = -7.5\ \text{A}}$$

**(c)** Prove that the equivalent resistance for the circuit given in Figure Q1c is $7.5\ \Omega$. *(6 marks)*

![[kie1005-mt23-fig1c.png]]

> [!note]- Solution (c)
>
> ![[kie1005-mt23-fig1c-step0.png]]
>
> **$12\ \Omega \parallel 6\ \Omega$**
>
> $$\frac{12 \times 6}{12 + 6} = 4\ \Omega$$
>
> ![[kie1005-mt23-fig1c-step1.png]]
>
> **$\Delta$ to Y** ($4\ \Omega$, $60\ \Omega$, $80\ \Omega$)
>
> ![[kie1005-mt23-fig1c-step2.png]]
>
> $$R_1 = \frac{4 \times 60}{4 + 60 + 80} = \frac{5}{3}\ \Omega$$
>
> $$R_2 = \frac{60 \times 80}{4 + 60 + 80} = \frac{100}{3}\ \Omega$$
>
> $$R_3 = \frac{4 \times 80}{4 + 60 + 80} = \frac{20}{9}\ \Omega$$
>
> ![[kie1005-mt23-fig1c-step3.png]]
>
> **$R_3$ in series with $20\ \Omega$**
>
> $$\frac{20}{9} + 20 = \frac{200}{9}\ \Omega$$
>
> ![[kie1005-mt23-fig1c-step4.png]]
>
> **$\frac{200}{9} \parallel \frac{100}{3}$**
>
> $$\frac{\frac{200}{9} \times \frac{100}{3}}{\frac{200}{9} + \frac{100}{3}} = \frac{40}{3}\ \Omega$$
>
> ![[kie1005-mt23-fig1c-step5.png]]
>
> **Add $R_1$**
>
> $$\frac{5}{3} + \frac{40}{3} = 15\ \Omega$$
>
> ![[kie1005-mt23-fig1c-step6.png]]
>
> **Parallel with $15\ \Omega$**
>
> $$\frac{1}{R_{eq}} = \frac{1}{15} + \frac{1}{15}$$
>
> $$\boxed{R_{eq} = 7.5\ \Omega}$$
>
> ![[kie1005-mt23-fig1c-step7.png]]
>
> **Check:** $20 \parallel 80 = 16$, $4 + 16 = 20$, $15 \parallel 60 \parallel 20 = 7.5\ \Omega$

**(d)** For the circuit shown in Figure Q1d.

![[kie1005-mt23-fig1d.png]]

**(i)** Apply Kirchhoff's Current Law at node a to derive an equation that relates all the currents. *(2 marks)*

> [!note]- Solution (i)
>
> $$4 = i_1 + i_2 + i_3$$

**(ii)** Apply Ohm's Law and Kirchhoff's Voltage Law at loop b to derive an equation that relates $i_1$ and $i_3$. *(4 marks)*

> [!note]- Solution (ii)
>
> **Loop b** (clockwise: $5\ \Omega$, $15\ \Omega$, top wire, $3\ \Omega$, $4\ \Omega$)
>
> $$-5i_1 - 15i_1 + 3i_3 + 4i_3 = 0$$
>
> $$-20i_1 + 7i_3 = 0$$
>
> $$7i_3 = 20i_1$$
>
> $$\boxed{i_3 = \frac{20}{7}i_1}$$

---

## Question 2

For the circuit shown in Figure Q2.

![[kie1005-mt23-fig2.png]]

**(a)** By using the mesh-current method, show that the voltage dropped across nodes a, b and c are $35.8\ \text{V}$, $-6.8\ \text{V}$ and $-37.8\ \text{V}$, respectively. *(8 marks)*

> [!note]- Solution (a)
>
> **Mesh currents** (all counter-clockwise)
>
> - $5\ \text{A}$ loop: $i = 5\ \text{A}$ through $15\ \Omega$ and $10\ \Omega$
> - $i_b$: left mesh
> - $i_c$: right mesh
>
> **Left mesh**
>
> $$15(i_b - 5) + 5i_b + 25 + 25(i_b - i_c) = 0$$
>
> $$45i_b - 25i_c = 50 \quad (1)$$
>
> **Right mesh**
>
> $$20i_c + 10(i_c - 5) + 25(i_c - i_b) = 0$$
>
> $$-25i_b + 55i_c = 50 \quad (2)$$
>
> $$i_b = 2.16\ \text{A},\qquad i_c = 1.89\ \text{A}$$
>
> **Node a**
>
> $$\frac{V_a - 25}{5} = i_b = 2.16$$
>
> $$\boxed{V_a = 35.8\ \text{V}}$$
>
> **Node b**
>
> $$\frac{V_b}{25} = i_c - i_b = 1.89 - 2.16$$
>
> $$\boxed{V_b = -6.8\ \text{V}}$$
>
> **Node c**
>
> $$\frac{-V_c}{20} = i_c = 1.89$$
>
> $$\boxed{V_c = -37.8\ \text{V}}$$

**(b)** Determine $i_1$, $i_2$ and $i_3$ using the node-voltage method. Then, prove the conservation of power. *(12 marks)*

> [!note]- Solution (b)
>
> **Node a**
>
> $$5 + \frac{25 - V_a}{5} + \frac{V_b - V_a}{15} = 0$$
>
> $$-\frac{4}{15}V_a + \frac{1}{15}V_b = -10 \quad (1)$$
>
> **Node b**
>
> $$\frac{V_b - V_a}{15} + \frac{V_b - V_c}{10} + \frac{V_b}{25} = 0$$
>
> $$-\frac{1}{15}V_a + \frac{31}{150}V_b - \frac{1}{10}V_c = 0 \quad (2)$$
>
> **Node c**
>
> $$\frac{V_b - V_c}{10} = \frac{V_c}{20} + 5$$
>
> $$\frac{1}{10}V_b - \frac{3}{20}V_c = 5 \quad (3)$$
>
> $$V_a = 35.81\ \text{V},\qquad V_b = -6.76\ \text{V},\qquad V_c = -37.84\ \text{V}$$
>
> **Currents**
>
> $$i_1 = \frac{V_b - V_a}{15} = \frac{-6.76 - 35.81}{15} = -2.84\ \text{A}$$
>
> $$i_2 = \frac{V_b}{25} = \frac{-6.76}{25} = -0.270\ \text{A}$$
>
> $$i_3 = \frac{V_b - V_c}{10} = \frac{-6.76 + 37.84}{10} = 3.11\ \text{A}$$
>
> **Conservation of power**
>
> $25\ \text{V}$ source: current through the $5\ \Omega$ is $\frac{35.81 - 25}{5} = 2.16\ \text{A}$, entering the + terminal
>
> $$P_{25V} = 25(2.16) = 54.05\ \text{W (absorbed)}$$
>
> $5\ \text{A}$ source: $V = V_a - V_c = 35.81 + 37.84 = 73.65\ \text{V}$, current leaves the + terminal
>
> $$P_{5A} = 5(73.65) = 368.24\ \text{W (delivered)}$$
>
> **Resistors**
>
> $$P_{5\Omega} = 2.16^2(5) = 23.37\ \text{W}$$
>
> $$P_{15\Omega} = 2.84^2(15) = 120.79\ \text{W}$$
>
> $$P_{25\Omega} = 0.270^2(25) = 1.83\ \text{W}$$
>
> $$P_{10\Omega} = 3.11^2(10) = 96.60\ \text{W}$$
>
> $$P_{20\Omega} = \frac{37.84^2}{20} = 71.59\ \text{W}$$
>
> **Total absorbed**
>
> $$54.05 + 23.37 + 120.79 + 1.83 + 96.60 + 71.59 = 368.23\ \text{W}$$
>
> $$\boxed{P_{delivered} = 368.24\ \text{W} = P_{absorbed}}$$
