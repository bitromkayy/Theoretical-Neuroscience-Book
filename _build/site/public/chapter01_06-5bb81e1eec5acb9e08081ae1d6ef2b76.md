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
* $U(1-u)\delta(t-t_j) \Rightarrow U(1-u^-) \Rightarrow$ evaluated immediately before the delta functions at $t_j$.
