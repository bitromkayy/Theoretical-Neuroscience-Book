# 1.5: Single Synapse Models
## 1.5.1: Basic concepts and computational formulas in single synapse models
* Neuronal communication requires a combination of ***electrical signals*** and ***chemical substances***

* In CNN, a given neuron only synthesizes ***either glutamate or GABA***
* Therefore, its action on all its connected postsynaptic neurons is uniformly ***depolarizing*** or ***hyperpolarizing***

* ***"Dale's Law"***
```{prf:definition} Dale's Law
:label: def-sra

a neuron is either "excitatory" or "inhibitory". ***not both***
```
* **The focus of synapse model:** the impact of a presynaptic spike onto a postsynaptic neuronal membrane

* **Transmission latency $\Delta_L$** -> the time taken by all the intermediate step of synapse transmission

---

**Two major respects differentiate various models of single synapses:**

**1. A distinction must be made between *current-based* and *conductance-based* synapse models**

* describe a synaptic current similarly to any other ionic current:
$$
\boxed{ I_{syn} = g_{syn} s (V - V_{syn}) } \quad 
$$
where:
* $g_{syn}$: the maximum conductance
* $s$: a synaptic gating variable that is not activated unless a presynaptic spike

* $V_{syn}$: the reversal potential determines whether a current is depolarizing or hyperpolarizing

   * $V_E = 0\text{ mV}$ for synaptic excitatory mediated by AMPA and NMDA receptors of the transmitter glutamate
   * $V_I = -70\text{ mV}$ and $-80\text{ mV}$ for synaptic inhibition mediated by the GABA$_A$ and GABA$_B$ receptors of the transmitter GABA

* For a neuron that receives synaptic inputs from $M$ presynaptic neurons, each with a weight $w_i$ and gating variable $s_i$

    $\hookrightarrow$ **the summated synaptic current:**

$$
\boxed{ I_{syn} = \sum_{i=1}^M w_i s_i (V - V_{syn}) } \quad 
$$

* A current-based model neglects the dependence on the postsynaptic voltage:

$$
\boxed{ I_{syn} = \sum_{i=1}^M J_i s_i } \quad 
$$

where: $J_i$: synaptic weight (with a different unit from $w_i$)

**2. choose how to model the synaptic gating variable $s$** involves a ***tradeoff*** between the desire for ***Mathematical simplicity*** and ***the need for details to capture the synaptic dynamics***

---


## 1.5.2: Kick synapses

Start from the **simplest description** of synaptic interaction: **each presynaptic spike causes an instantaneous change ("a kick") in the postsynaptic neurons**

**A presynaptic neuron with a train of spikes at time $t_j, j=1, 2, 3, \dots$ then:**

---

### ***Current-based***
$$
\boxed{
\begin{aligned}
\text{the synaptic current: } & I_{syn} = J s &  \\
& s = \sum_j \delta(t-t_j) & 
\end{aligned}
}
$$

* unit of $J$: electric charge

**If an LIF neuron is initially at rest, and a presynaptic cell fires a single spike at time $t=0$:**

$$
\boxed{ V(t) = V_L + \frac{J}{C_m} \exp\left(-\frac{t}{\tau_m}\right) H(t) } \quad 
$$
where:
* $H(t)$: Heaviside function $H(t) = \begin{cases} 0 & t<0 \\ 1 & t>0 \end{cases}$
* $\bar{J} = \frac{J}{C_m}$: an instantaneous kick's size

$\star$ **The impacts of M neuron synapses are *additive*:**

$$
\boxed{
\begin{aligned}
& I_{syn} = \sum_{i=1}^M J_i s_i &  \\
& s_i = \sum_j \delta(t-t_j^i)
\end{aligned}
}
$$

---

### ***Conductance-based***
$$
\boxed{ I_{syn} = \sum_{i=1}^M w_i s_i (V - V_{syn}) } \quad 
$$

**if synaptic inputs have an average conductance $G_{syn}$**

$$
\boxed{
\begin{aligned}
\text{average } & I_{syn} \sim G_{syn} (V - V_{syn}) &  \\
\text{effective time constant } & \tau_{m,eff} = \frac{C_m}{G_L + G_{syn}} & 
\end{aligned}
}
$$

* $\tau_{m,eff}$ is much **shorter** than $\tau_m = \frac{C_m}{G_L}$ without synaptic inputs
* With increased synaptic inputs, the neuron becomes **leakier** -> less capable of temporal integration
* Its firing is determined by the **coincidence** of multiple synaptic inputs within **a very brief period of time**
    * -> behave as a **"coincidence detector"** rather than an "integrator".

---

## 1.5.3: Filter and kinetic models of synaptic transmission
### 1.5.3.1 Understand the temporal synaptic dynamics:

---

**1. assume a temporal filter $h(t)$**
* the synaptic variable s(t) is given by:
$$
\boxed{
\begin{aligned}
s(t) = \sum_j h(t-t_j)
\end{aligned}
} \quad 
$$
   * the kick synapse model is a special case with $h(t-t_j) = \delta(t-t_j)$
   * A commonly used filter **$h(t) = (t/\alpha) \exp(-t/\alpha)$**
   * this **"alpha-function $\alpha$"**:
        * rise from 0
        * reach a maximum at time $t_{peak} = \frac{1}{\alpha}$
        * decays exponentially with a time constant $\tau_{syn} = \frac{1}{\alpha}$

* **to describe the rise time and decay time**
$$
\boxed{ h(t) = A \left( \exp(-t/\tau_1) - \exp(-t/\tau_2) \right) } \quad 
$$

where:
* $\tau_1 > \tau_2 \Rightarrow h(t) > 0$
* $t_{peak} = \ln(\tau_1/\tau_2) / (1/\tau_2 - 1/\tau_1)$
* decays as $\sim \exp(-t/\tau_1)$

---

**2. describe synapses by a kinetic equation:**
**assuming channels obey first-order chemical reaction**
* For a presynaptic spike train $t_j$ :
$$
\boxed{
\begin{aligned}
\frac{ds}{dt} = \alpha_s \sum_j \delta(t-t_j)(1-s) - \beta_s s
\end{aligned}
} \quad 
$$
where:
* $\alpha_s \sum_j \delta(t-t_j)$: opening rate ($=0$ except when there is presynaptic spiking activity)
* $\beta_s$: the rate of "unbinding" with the receptor leading to "channel closing"
* $s(t)$ decays exponentially with a time constant $\tau_s = \frac{1}{\beta_s}$
* $s \rightarrow 1$, $\frac{ds}{dt}$ $\rightarrow 0 \Rightarrow s$ **cannot exceed 1** -> reflecting that there is only a **finite amount of receptor-channel complex available** at a synapse

* This equation can be extended to two or more chemical reactions $\rightarrow$ **Saturation properties**

---

### 1.5.3.2 Understand synaptic saturation:

**approximate the pre-synaptic spike train by its average rate:**

$$
\boxed{r = (1/T) \int_0^T \sum_j \delta(t-t_j) \quad }
$$


$$
\boxed{ \frac{ds}{dt} = \alpha_s r (1-s) - \beta_s s } \quad 
$$

**with repetitive simulation, $s \uparrow$ and eventually reaches a *steady-state*:**
$$
\boxed{ s_{ss} = \frac{\alpha_s \tau_s r}{\alpha_s \tau_s r + 1} } \quad 
$$

* $\alpha_s \tau_s r \ll 1 \rightarrow$ the level of synaptic activation increases roughly linearly with presynaptic firing rate
* consider $\alpha_s \approx 1 \Rightarrow r \ll 1/\tau_s \rightarrow$ when firing rate is tens of Hz


* **we often can **neglect the factor** $(1-s)$:**
$$
\boxed{ \frac{ds}{dt} = \alpha_s \sum_j \delta(t-t_j) - \beta_s s } \quad 
$$
* especially for **AMPA** and **GABA$_A$** receptor-mediated synaptic current
* equivalent to a linear filter with the time constant $\tau_s$
* **the summated inputs:**
$$
\boxed{
\begin{aligned}
& S_{tot} = \sum_{i=0}^M S_i \\
& \Downarrow \\
& \frac{dS_{tot}}{dt} = \alpha_s \sum_i \sum_j \delta(t-t_j^i) - \beta_s S_{tot} & 
\end{aligned}
}
$$

* **Note:** the approximation $(1-s) \sim 1$ is **no longer valid for NMDA** ($\tau_s \sim 50-100\text{ms}$)

---


## 1.5.4: NMDA receptor-mediated synaptic excitation
**A distinguishing feature of the NMDA synaptic conductance** $\Rightarrow$ **nonlinear dependence on the postsynaptic voltage**

**the current:**
$$
\boxed{ I_{NMDA} = g_{NMDA} F(V) s (V - V_E) } \quad 
$$
where:

$$
\begin{aligned}
& F(V) = 1 / (1 + [Mg^{2+}] \exp(-0.062V)/3.57) \\
& [Mg^{2+}]: \text{extracellular } Mg^{2+} \text{ concentration}
\end{aligned}
$$

* The NMDA conductance is **Sigmoid-shaped dependent on the postsynaptic membrane potential**
    * The NMDA channel opening is **negligible** if the membrane potential is close to the resting state ($\sim -70\text{ mV}$) and becomes large **only when depolarization**
    * NMDA conductance activation requires a **coincidence** of pre- and post-synaptic activity
    * NMDARs have a crucial role in **Hebbian synaptic plasticity** that relies on pre- and post-synaptic co-activation
    * **Potential Research Topic：** ***NMDARs play an important role in online neural computations, especially in brain structures of importance to higher cognition***
    * NMDA-mediated excitation is much **\underline{slower}** than AMPA -> **Saturation cannot be neglected** even for firing rates within common observed physiological range ($10-50\text{ Hz}$)