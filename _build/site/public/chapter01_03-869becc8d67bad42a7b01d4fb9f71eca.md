# Part 1.3: Time-dependent Neural Firing Pattern
## Part 1.3.1: Resonance in response to time-dependent noisy inputs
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

## Part 1.3.2: Spike rate adaption
***Spike Rate Adaption (SRA):*** commonly observed in a majority of excitatory pyramidal cells and some inhibitory cells in mammalian cortex.
```{prf:definition} Spike Rate Adaption
:label: def-sra

A phenomenon of gradual decrease of spiking discharges of a neuron in response to a long-lasting stimulus. It acts as a form of neuronal dynamics that renders a single neuron to be more sensitive to changes in the input rather than the steady-state, in order to achieve efficient coding of inputs.
```

---

**Computational model of spike rate adaption:**
* Both in vitro and in vivo:

$$
\boxed{ r(t) = r_{ss} + (r_0 - r_{ss}) \exp(-t/\tau_{adpt}) } \quad 
$$

***The degree of adaption:**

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


## Part 1.3.3: