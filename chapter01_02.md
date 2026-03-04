# Part 1.2: Conductance-based Models of Single Neurons
## Part 1.2.1: Hodgkin-Huxley Model (Hodgkin-Huxley Formalism of Action Potential)
* In **Hodgkin-Huxley model**, an action potential is produced by **an interplay of voltage-gated $Na^{+}$ and $K^{+}$ ion currents ($I_{Na}$ and $I_K$)**
    * **$I_{Na}$: Inward | depolarize**
    * **$I_{K}$: Outward | hyperpolarize**
$$
\boxed{
\begin{aligned}
I_{Na} &= g_{Na}(V - V_{Na}) \\
I_K &= g_K(V - V_K)
\end{aligned}
} \quad 
$$
with reversal potentials $V_{Na}$ and $V_K$

Unlike passive leak conductance, ***the conductances $g_{Na}$ and $g_K$ are not constant but "gated" by membrane potential V***

---

* Specifically, **the $K^+$ conductance $g_K$ becomes $\boxed{g_Kn^4}$**, where $n$ is the activation gating variable 

$\hookrightarrow$ ***$K^{+}$ ion channel is controlled by 4 independent and same gates***
> The idea is that $n$ represents the "fraction" of "gates" in an open state, and $1-n$ is the fraction of gates in a closed state
* The gating variable $n$ obeys a dynamical equation according to **a first-order chemical kinetics**:

$$
\boxed{ \frac{dn}{dt} = \alpha_n (1-n) - \beta_n n } \quad 
$$

$$
\begin{cases}
\alpha_n \text{: opening rates} \\
\beta_n \text{: closing rates}
\end{cases}
\Rightarrow \star \text{ dependent on V}
$$

**rewrite equation (2):**
$$
\boxed{ \frac{dn}{dt} = \frac{n_{\infty} - n}{\tau_n} } \quad 
$$

$$
\boxed{
\begin{aligned}
\text{with the steady-state } n_{\infty} &= \frac{\alpha_n}{\alpha_n + \beta_n} \\
\\
\text{and constant } \tau_n &= \frac{1}{\alpha_n + \beta_n}
\end{aligned}
}
$$

---
**Derivation: (from equation (2) to (4))**
$$
\begin{aligned}
\frac{dn}{dt} &= \frac{n_{\infty} - n}{\tau_n} \\
\\
&= \frac{\frac{\alpha_n}{\alpha_n + \beta_n} - n}{\frac{1}{\alpha_n + \beta_n}} \\
\\
&= \alpha_n - n(\alpha_n + \beta_n) \\
\\
&= \alpha_n(1 - n) - \beta_n n
\end{aligned}
$$

---

$$
g_{Na} \text{ has } 
\begin{cases} 
\text{an activation gating variable } m \\ 
\text{an inactivation gating variable } h 
\end{cases} 
\longrightarrow 
\boxed{ g_{Na} \text{ becomes } g_{Na} m^3 h }
$$
$\hookrightarrow$ ***$Na^{+}$ ion channel controlled by 3 activation gates + 1 inactivation gate***

---

**$\boxed{\text{Supplied Knowledge}}$ chemical kinetic equation**

| Reaction order | Differential Rate Law | Integrated Rate Law | |
| :--- | :--- | :--- | :--- |
| zero | $\frac{-d[A]}{dt} = k$ | $[A] = [A_0] - kt$ | $[A_0] - [A] = kt$ |
| first $\star$ | $\boxed{ \frac{-d[A]}{dt} = k[A] }$ | $[A] = [A_0] e^{-kt}$ | $\ln[A_0] - \ln[A] = kt$ |
| second | $\frac{-d[A]}{dt} = k[A]^2$ | $[A] = \frac{[A_0]}{1 + kt[A_0]}$ | $\frac{1}{[A]} - \frac{1}{[A_0]} = kt$ |

---

### Hodgkin-Huxley Model:
Four differential equations in Hodgkin-Huxley model:

$$
\boxed{
\begin{aligned}
C_m \frac{dV}{dt} &= -g_L(V-V_L) - g_{Na}m^3h(V-V_{Na}) - g_K n^4(V-V_K) + I_{app} &\quad  \\
\\
\frac{dm}{dt} &= \Phi_m (\alpha_m(V)(1-m) - \beta_m(V)m) = \frac{(m_{\infty}(V) - m)}{\tau_m(V)} &\quad  \\
\\
\frac{dh}{dt} &= \Phi_h (\alpha_h(V)(1-h) - \beta_h(V)h) = \frac{(h_{\infty}(V) - h)}{\tau_h(V)} &\quad  \\
\\
\frac{dn}{dt} &= \Phi_n (\alpha_n(V)(1-n) - \beta_n(V)n) = \frac{(n_{\infty}(V) - n)}{\tau_n(V)} &\quad 
\end{aligned}
}
$$

where:
   * $I_{app}$ is the injected current (unit: $\mu\text{A/cm}^2$)
   * $\Phi_x$ are the **temperature factors** (equals to 1 in the original Hodgkin-Huxley model)
   
   $\hookrightarrow$ ***Higher temperature, higher $\Phi_x$***

* Hodgkin-Huxley model is **a highly nonlinear coupled system**

---

**Quantitative Dependence of rates on V:**

$\hookrightarrow$ ***Relationship between $\alpha_m, \beta_m, \alpha_h, \beta_h, \alpha_n, \beta_n$ and $V$***

* **Idea:** ***"voltage-clamp"*** $\rightarrow$ hold $V$ at a constant level in time $\rightarrow$ $\alpha$ and $\beta$ are mere numbers $\rightarrow$ measure $I_{Na}$ and $I_K \rightarrow$ calculate conductance $\frac{I}{V-V_{Na}}$, $\frac{I}{V-V_K}$ with a fixed $V \Rightarrow$ deduce $\alpha$ and $\beta$ values for each $V$

* **Equations:**
$$
\boxed{
\begin{aligned}
\alpha_m(V) &= -0.1(V+40) / (\exp(-0.1(V+40)) - 1) &\quad  \\
\\
\beta_m(V) &= 4\exp(-(V+65)/18) &\quad  \\
\\
\alpha_h(V) &= 0.07\exp(-0.05(V+65)) &\quad  \\
\\
\beta_h(V) &= 1 / (1+\exp(-0.1(V+35))) &\quad  \\
\\
\alpha_n(V) &= -0.01(V+55) / (\exp(-0.1(V+55)) - 1) &\quad  \\
\\
\beta_n(V) &= 0.125\exp(-(V+65)/80) &\quad 
\end{aligned}
}
$$

* **Other important parameter values of classic Hodgkin-Huxley model:**

$$
\boxed{
\begin{aligned}
&C_m = 1 \, \mu\text{F/cm}^2 \\
\\
&\underline{\text{the maximum conductance:}} \quad g_{Na} = 120, \; g_K = 36, \; g_L = 0.3 \quad \text{(unit: mS/cm}^2\text{)} \\
\\
&\underline{\text{the reversal potentials:}} \quad V_{Na} = +50, \; V_K = -77, \; V_L = -54.4 \quad \text{(unit: mV)} \\
\\
&\underline{\text{the passive time constant:}} \quad \tau_m = C_m / g_L \approx 3.3 \text{ ms}
\end{aligned}
}
$$




## Part 1.2.2: Type I and Type II Neurons