# 1.3: Time-dependent Neural Firing Pattern
## 1.3.1: Resonance in response to time-dependent noisy inputs
* Synchronous network rhythm $\Rightarrow$ reflect as frequency $f$. **Consider an input:**

$$
\boxed{ I_{app} = I_0 + I_1 \cos(2\pi ft) + I_{noise} } \quad 
$$

$$
\begin{cases}
I_0: \text{overall firing rate above } 0 \\
I_1: \text{amplitude of the sinusoidal input} \\
I_{noise}: \text{white noise}
\end{cases}
$$

* PSTH: Post-stimulus time histogram $\Rightarrow$ trial-averaged firing rate $r(t)$

$$
\boxed{ r(t) = \frac{\text{the number of spikes within a time window}}{\text{the time window size}} } \quad 
$$

* **Under the condition: $I_1 \ll I_0$**

$$
\boxed{ r(t) = r_0 + r_1(f) \cos(2\pi ft + \Phi(t)) } \quad 
$$

where,
$\Phi(t)$: phase shift relative to the input current

* **At low $f$:** the neuronal response can "keep up" with input oscillation
  * $\hookrightarrow$ $r_1(f)$ is **roughly independent** with $f$
* **$f > f_c$** ($f_c$: "cutoff" value): 
  * $\hookrightarrow$ $r_1(f)$ **decrease** with $f$ $\rightarrow$ **reflect that neuron dynamics cannot follow effectively more rapid changes in input**

---

* **Both the type I and its reduced EIF model predict:**
  * **1.** $r_1(f)$ decays with $f$ as $\frac{1}{f}$
  * **2.** The phase shift $\Phi(f)$ reaches an asymptotic level of $90^\circ$ at high frequency.$\rightarrow$ Neural firing activities **lags** input current by up to a quarter of a circle.

* **For classic LIF model driven by a sinusoidal input and white noise:**
  * **1.** $r_1(f) \sim \frac{1}{\sqrt{f}}$
  * **2.** $\Phi(f)$ plateaus at $45^\circ$

* Some types of neurons show a **resonance phenomenon** $\Rightarrow r_1(f)$ shows a peak at "preferred" $f$.

  * **At low noise** : the resonance frequency = the mean firing rate $r_0$
  * **At high noise**: the resonance frequency is determined by damped oscillations of subthreshold membrane potential

---

## 1.3.2: Spike rate adaption
***Spike Rate Adaption (SRA):*** commonly observed in a majority of excitatory pyramidal cells and some inhibitory cells in mammalian cortex.
```{prf:definition} Spike Rate Adaption
:label: def-sra

A phenomenon of gradual decrease of spiking discharges of a neuron in response to a long-lasting stimulus. It acts as a form of neuronal dynamics that renders a single neuron to be more sensitive to changes in the input rather than the steady-state, in order to achieve efficient coding of inputs.
```

---

### **Quantifying SPA and SRA in the LIF model:**
* **Both in vitro and in vivo:**

$$
\boxed{ r(t) = r_{ss} + (r_0 - r_{ss}) \exp(-t/\tau_{adpt}) } \quad 
$$

* **The degree of adaption:**

$$
\boxed{ F_{adpt} = \frac{r_0 - r_{ss}}{r_0} } \quad 
$$

$$
\begin{cases}
\text{Without adaption:} & F_{adpt} = 0 \\
\\
\text{Maximum adaption (in case that } r_{ss}=0 \text{):} & F_{adpt} = 1
\end{cases}
$$

* **SRA can be **fully** described with:**

$$
\begin{cases}
\text{1. } F_{adpt} \\
\\
\text{2. } \tau_{adpt}
\end{cases}
$$

* In cortical pyramidal neurons $\Rightarrow$ SRA is primarily mediated by a calcium-activated potassium ion current $I_{KCa}$

* **SRA in the LIF model**
   * assuming $I_{KCa} = G_{KCa}[Ca^{2+}](V-V_K)$ 
   where, $V_K = -80\text{ mV}$ is the reversal potential
   * **The modified LIF:**

$$
\boxed{ C_m \frac{dV}{dt} = -G_L(V-V_L) - G_{KCa}[Ca^{2+}](V-V_K) + I_{app} } \quad 
$$

$$
\boxed{ \frac{d[Ca^{2+}]}{dt} = \alpha \sum_j \delta(t-t_j) - \frac{[Ca^{2+}]}{\tau_{Ca}} } \quad 
$$

where:
$$
\begin{aligned}
\begin{cases}
\{t_j\} : \text{presynaptic spike train} \\
\\
I_{Ca-L} : \text{mediated calcium influx per spike } \Rightarrow \text{described by a delta-function } \delta(\cdot) \\
\\
\alpha : \text{the amount of calcium influx per spike } (\sim 200\text{ nM}) \\
\\
\tau_{Ca} : \text{decay time constant } (\sim 100\text{ ms})
\end{cases}
\end{aligned}
$$

* SRA can be quantified by:
$$
\boxed{r(t) = \frac{1}{ISI(t)}}
$$
***Review: ISI -> Inter-Spike Interval***

---
Derivation:

$$
\begin{aligned}
\text{from LIF: } \quad C_m \frac{dV}{dt} &= -G_L(V-V_L) - I_{KCa} + I_{app} \quad &(1) \\
\\
I_{KCa} &= G_{KCa}[Ca^{2+}](V-V_K) \quad &(2) \\
\\
(1) + (2) \Rightarrow \quad C_m \frac{dV}{dt} &= -G_L(V-V_L) - G_{KCa}[Ca^{2+}](V-V_K) + I_{app}
\end{aligned}
$$

---

### **A theoretical analysis framework for SRA**
***Step 1: assuming that the firing rate is:***
$$
\boxed{ r(t) = F(I_{tot}) \simeq \beta I_{tot} } \quad 
$$
* approximately linear with the total current above the firing threshold

---

***Step 2: replace $V$ by a constant average $\langle V \rangle$ in $I_{KCa}$:***

$$
\boxed{ r(t) \simeq \beta \left[ I_{app} - G_{KCa}[Ca^{2+}](\langle V \rangle - V_K) \right] \simeq r_0 - J_{KCa}[Ca^{2+}] } \quad 
$$

where:
$$
\begin{aligned}
\begin{cases}
r_0 = \beta I_{app} & \text{(initial firing rate)} \\
\\
J_{KCa} = \beta G_{KCa}(\langle V \rangle - V_K) & \text{(quantify the effective strength of the adaption current)}
\end{cases}
\end{aligned}
$$

---
Derivation:
$$
\begin{aligned}
I_{tot} &= I_{app} - I_{KCa} \quad  \\
I_{KCa} &= G_{KCa}[Ca^{2+}](V-V_K) \quad  \\
\\
r(t) &\simeq \beta I_{tot} = \beta [I_{app} - I_{KCa}] \\
&= \beta \left[ I_{app} - G_{KCa}[Ca^{2+}](\langle V \rangle - V_K) \right] \\
&= \underbrace{\beta I_{app}}_{r_0} - \underbrace{\beta G_{KCa}(\langle V \rangle - V_K)}_{J_{KCa}} [Ca^{2+}] \\
&= r_0 - J_{KCa}[Ca^{2+}]
\end{aligned}
$$

---

***Step 3: assume that electrical activity is faster than calcium signal -> which thus averages spikes over time***
So the spike train in $[Ca^{2+}]$ equation can be approximately replaced by firing rate $r$:

$$
\boxed{ \frac{d[Ca^{2+}]}{dt} = \alpha \sum_j \delta(t-t_j) - \frac{[Ca^{2+}]}{\tau_{Ca}} \simeq \alpha r - \frac{[Ca^{2+}]}{\tau_{Ca}} = \alpha r_0 - \frac{[Ca^{2+}]}{\tau_{adpt}} } \quad 
$$

$$
\boxed{ \frac{1}{\tau_{adpt}} = \alpha J_{KCa} + \frac{1}{\tau_{Ca}} } \quad 
$$

---
Derivation:
$$
\begin{aligned}
\alpha r - \frac{[Ca^{2+}]}{\tau_{Ca}} &= \alpha (r_0 - J_{KCa}[Ca^{2+}]) - \frac{[Ca^{2+}]}{\tau_{Ca}} \\
&= \alpha r_0 - [Ca^{2+}] \left( \frac{1}{\tau_{Ca}} + \alpha J_{KCa} \right) \\
&= \alpha r_0 - [Ca^{2+}] \frac{1}{\tau_{adpt}}
\end{aligned} \notag
$$

$$
\Rightarrow \frac{1}{\tau_{adpt}} = \alpha J_{KCa} + \frac{1}{\tau_{Ca}} \notag
$$




---

$$
\boxed{ [Ca^{2+}](t) = [Ca^{2+}]_{ss} \left( 1 - \exp(-t/\tau_{adpt}) \right) } \quad 
$$

$$
\boxed{ [Ca^{2+}]_{ss} = \alpha \tau_{adpt} r_0 } \quad 
$$

Combine with Equ (15):
$$
\boxed{ r(t) = r_{ss} + (r_0 - r_{ss}) \exp(-t/\tau_{adpt}) } \quad 
$$
with $\boxed{ r_{ss} = r_0 - J_{KCa}[Ca^{2+}]_{ss} }$

$\hookrightarrow$ Predict a **linear relationship** between $F_{adpt}$ and $\tau_{adpt}$.


---
Derivation (equ (22)(23)):
$$
\begin{aligned}
\frac{d[Ca^{2+}]}{dt} &= \alpha r_0 - \frac{[Ca^{2+}]}{\tau_{adpt}} \\
\\
\frac{d[Ca^{2+}]}{dt} + \frac{[Ca^{2+}]}{\tau_{adpt}} &= \alpha r_0
\end{aligned}
$$
Using the integrating factor $\mu(t) = \exp \left( \int \frac{1}{\tau_{adpt}} dt \right) = e^{t/\tau_{adpt}}$ :
$$
\begin{aligned}
\frac{d[Ca^{2+}]}{dt} \cdot e^{t/\tau_{adpt}} + \frac{e^{t/\tau_{adpt}}}{\tau_{adpt}} [Ca^{2+}] &= e^{t/\tau_{adpt}} \alpha r_0 \\
\\
\frac{d}{dt} \left[ e^{t/\tau_{adpt}} [Ca^{2+}] \right] &= e^{t/\tau_{adpt}} \alpha r_0 \\
\\
e^{t/\tau_{adpt}} [Ca^{2+}](t) &= \int e^{t/\tau_{adpt}} \alpha r_0 dt \\
&= \alpha \tau_{adpt} r_0 e^{t/\tau_{adpt}} + C \\
\\
[Ca^{2+}](t) &= \alpha \tau_{adpt} r_0 + C e^{-t/\tau_{adpt}}
\end{aligned}
$$
At initial state $t=0$, $[Ca^{2+}](t)=0 \Rightarrow C = -\alpha \tau_{adpt} r_0$ :
$$
[Ca^{2+}](t) = \alpha \tau_{adpt} r_0 (1 - e^{-t/\tau_{adpt}})
$$

---



***Step 4: write $[Ca^{2+}]_{ss}$ in two ways:***
$$
\boxed{ \alpha r_{ss} - [Ca^{2+}]_{ss} / \tau_{Ca} = \alpha r_0 - [Ca^{2+}]_{ss} / \tau_{adpt} = 0 } \quad 
$$

$$
\boxed{ F_{adpt} = 1 - \frac{\tau_{adpt}}{\tau_{Ca}} } \quad 
$$

---

Derivation:
$$
\begin{aligned}
\alpha r_{ss} - [Ca^{2+}]_{ss} / \tau_{Ca} = 0 \quad &\Rightarrow \quad [Ca^{2+}]_{ss} = \alpha \tau_{Ca} r_{ss} \\
\alpha r_0 - [Ca^{2+}]_{ss} / \tau_{adpt} = 0 \quad &\Rightarrow \quad [Ca^{2+}]_{ss} = \alpha \tau_{adpt} r_0 \\
\\
\text{Hence: } \alpha \tau_{Ca} r_{ss} &= \alpha \tau_{adpt} r_0 \\
\\
F_{adpt} = \frac{r_0 - r_{ss}}{r_0} &= 1 - \frac{r_{ss}}{r_0} = 1 - \frac{\tau_{adpt}}{\tau_{Ca}}
\end{aligned}
$$

---

## 1.3.3: Input decorrelation
* **Decorrelation** is due to the negative feedback mediated by $I_{KNa}$ - *a higher firing activity leads to a larger $I_{KNa}$ - > a stronger nagative signal to subtractively counterbalance the external input drive*
* Decorrelation takes place on a timescale of a second or longer -> whitening of the power spectrum below 1 Hz (**act as a highpass filter**)