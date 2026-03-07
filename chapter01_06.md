# 1.6: Short-Term Synaptic Plasticity
```{prf:definition} Synaptic Plasticity
:label: def-sra

**refer to the phenomenon that synaptic transmission between two neurons is *not static*, but can either *decrease* or *increase* depending on the history of the presynaptic neuron's firing activity**
```

## 1.6.1: Short-term synaptic depression
* **sensitive to input but not its steady-state**

$N$: readily releasable vesicles of neurotransmitters

$N_0$: total releasable vesicles of neurotransmitters

* **Let** $\displaystyle D = \frac{N}{N_0}$ **after each release in average** $\rightarrow$ **release probability** $(1-P_{rel})D$
$$
\boxed{ \frac{dD}{dt} = -P_{rel} D \sum_j \delta(t-t_j) + \frac{(1-D)}{\tau_D} } \quad
$$
where $D$ multiplying $\delta(t-t_j) \rightarrow$ take the value $D^-$ evaluated immediately before the spikes at $t_j$

* **the update by a spike:**
$$
\boxed{
\begin{aligned}
& D^+ - D^- = -P_{rel}D^- \\
& D^+ = (1-P_{rel})D^-
\end{aligned}
} \quad 
$$

* **For a Poisson spike train at rate $r$** -> approximate the presynaptic spike train $\sum_j \delta(t-t_j)$ by its rate $r$:
$$
\boxed{ \frac{dD}{dt} = -P_{rel} r D + \frac{1-D}{\tau_D} } \quad 
$$

* **The steady-state** $\Rightarrow \frac{dD}{dt} = 0$:
$$
\boxed{ D_{ss} = \frac{1}{1 + P_{rel} r \tau_D} } \quad 
$$

---

Derivation:
$$
\begin{aligned}
-P_{rel} r D + \frac{1-D}{\tau_D} &= 0 \\
1 &= (\tau_D P_{rel} r + 1)D_{ss} \\
D_{ss} &= \frac{1}{1 + r P_{rel} \tau_D}
\end{aligned}
$$

---

* **For** $\displaystyle r \gg \frac{1}{P_{rel}\tau_D} \Rightarrow r P_{rel}\tau_D \gg 1$ :

$$
\boxed{ D_{ss} \cong \frac{1}{r P_{rel} \tau_D} \propto \frac{1}{r} }
$$

* r increases -> saturation (independent of r)
   * means that the impact on the postsynaptic cell is **not sensitive** to the steady-state level of presynaptic activity
   * when there is a sudden change in the input $\Rightarrow$ the synapse can detect it by a **$\boxed{\text{transient response}}$** before the slow depression has the time to react

* **the time constant governing the decay process toward a steady-state:**

$$
\boxed{ \tau_{decay} = \frac{\tau_D}{1 + P_{rel}r\tau_D} } \quad 
$$

---

## 1.6.2: Short-term synaptic facilitation

**A presynaptic pyramidal cell connects to:**
* another pyramidal cell $\Rightarrow$ **short-term depression**
* an inhibitory neuron $\Rightarrow$ **short-term facilitation**

---

***An Important Rule***

* Whether an **$\boxed{\text{excitatory}}$** synaptic connection displays predominantly short-term depression or facilitation is determined by **the presynaptic (excitatory or inhibitory) cell types**

* Short-term dynamics of an **$\boxed{\text{inhibitory}}$** connection depends on **$\boxed{\text{the presynaptic cell subclass}}$**

$$
\star \quad
\begin{cases}
\text{Excitatory} & \Rightarrow \text{Postsynaptic} \\
\text{Inhibitory} & \Rightarrow \text{Presynaptic}
\end{cases}
$$

* **$P_{rel}$ depends on the intracellular calcium concentration at a $\boxed{\text{presynaptic}}$ terminal**
    * $\hookrightarrow$ may accumulate over repetitive simulation due to slow residual calcium.
    * $P_{rel}$ increases in time $\Rightarrow$ gradually larger synaptic response (on average $\propto P_{rel}$)

---

**Computational model:**
* Assume $P_{rel} = u(t)$ is activity-dependent and obeys:
$$
\boxed{ \frac{du}{dt} = U \sum_j \delta(t-t_j)(1-u) + \frac{U-u}{\tau_F} } \quad 
$$
where: 
* $U$ (U < 1): the baseline value of $u$ or release probability.
* $U(1-u)\delta(t-t_j) \Rightarrow U(1-u^-) \Rightarrow$ evaluated immediately before the delta functions at $t_j$

* **The update from before to after a spike:**

$$
\boxed{
\begin{aligned}
& u^+ - u^- = U(1-u^-) \\
& u^+ = u^- + U(1-u^-)
\end{aligned}
} \quad 
$$

* **When absence of presynaptic firing** $\Rightarrow U \sum_j \delta(t-t_j)(1-u) = 0 \Rightarrow \frac{du}{dt} = \frac{U-u}{\tau_F}$
   * $u$ decays exponentially towards **$\underline{U}$** with a time constant $\tau_F$

---

Prove:
$$
\begin{aligned}
\text{When steady-state: } \frac{du}{dt}=0 \Rightarrow \frac{U-u}{\tau_F}=0 \Rightarrow u_{ss}=U \\
\\
\frac{du}{dt} = \frac{U}{\tau_F} - \frac{1}{\tau_F} u \quad \Rightarrow \quad \frac{du}{U-u} = \frac{dt}{\tau_F} \\
\int \frac{1}{u-U} du = - \int \frac{1}{\tau_F} dt \quad (\text{Note: } u > U \text{ usually}) \\
\ln(u-U) = -\frac{t}{\tau_F} + C \\
u(t) = U + C e^{-t/\tau_F}
\end{aligned}
$$

---

* **Replace $\sum_j \delta(t-t_j)$ by firing rate $r$:**

$$
\boxed{ u_{ss} \simeq \frac{U(1+\tau_F r)}{1+U\tau_F r} } \quad 
$$

---

Derivation:
$$
\begin{aligned}
\frac{du}{dt} = U(1-u)r + \frac{U-u}{\tau_F} &= 0 \\
Ur + \frac{U}{\tau_F} &= u(Ur + \frac{1}{\tau_F}) \\
u &= \frac{Ur + U/\tau_F}{Ur + 1/\tau_F} = \frac{U(1+\tau_F r)}{1+U\tau_F r}
\end{aligned}
$$

---

* **At low firing rates** $r \le \frac{1}{U\tau_F} \Rightarrow Ur\tau_F \ll 1 \Rightarrow$ $u_{ss}$ increases linearly with $r$
* $r \rightarrow \frac{1}{U\tau_F}, u_{ss} \rightarrow 1$

---

* **For a synapse can display \underline{both short-term depression and facilitation}:**

$$
\boxed{
\begin{aligned}
\frac{du}{dt} &= U \sum_j \delta(t-t_j)(1-u) + \frac{U-u}{\tau_F}  \\
\frac{dD}{dt} &= -uD \sum_j \delta(t-t_j) + \frac{1-D}{\tau_D} 
\end{aligned}
}
$$

* the change of synaptic variable $s$ induced by a presynaptic spike $\underline{\alpha_s}$ is $\propto uD$

* and more precisely $u^+ D^-$ $\rightarrow$ subtlety in differentiating a variable before and after a spike

---

#### ***Final computational model for short-term synaptic plasticity (depression + facilitation)***
**By a spike input:**
* $u^+ = u^- + U(1-u^-)$
* $D^+ = (1-u^+)D^-$
* -> The synaptic variable $s$ is updated using $\boxed{ \alpha_s = \alpha_0 u^+ D^- }$

* **Replace by r:**
$$
\boxed{
\begin{aligned}
\frac{du}{dt} &= U r (1-u) + \frac{U-u}{\tau_F}  \\
\\
\frac{dD}{dt} &= -u D r + \frac{1-D}{\tau_D}  \\
\\
\frac{ds}{dt} &= \alpha_s u D r (1-s) - \frac{s}{\tau_s} 
\end{aligned}
}
$$