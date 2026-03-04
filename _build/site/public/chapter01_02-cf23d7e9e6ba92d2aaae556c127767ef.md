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

* Specifically, **the $K^+$ conductance $g_K$ becomes $\g_K n^4$**, where $n$ is the activation gating variable (***$K_{+} ion channel is controlled by 4 independent and same gates$***)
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

**rewrite equation ()**
$$
\boxed{ \frac{dn}{dt} = \frac{n_{\infty} - n}{\tau_n} } \quad \text{Equ 2.22}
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

## Part 1.2.2: Type I and Type II Neurons